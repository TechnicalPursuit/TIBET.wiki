The TIBET Event Grid (TEG) is a powerful event-centric layer of functionality
woven into the TMK & TCK. The goals of the Grid are to focus development around
event handling and to put convention ahead of configuration in event processing.

The Grid simplifies development in part by replacing the traditional concept
of routing with a unified handler lookup/dispatch mechanism. In the same
fashion, you rarely need to manually subscribe to an event of interest. Simply
implementing a handler with the proper naming convention conveys your intent.

### Grid Nodes

The Grid's "nodes" are any TIBET-enabled containers which are currently
visible to each other, directly or indirectly. For example, server-side
containers with active TIBET clients may make those clients part of the Grid
indirectly through their Event Hubs.

Within each client or server node in the Grid there are two key elements:

    + --------------- +   The EventTap hooks native events and handles them.
    |    Event Tap    |   Tap handlers simply forward to the Hub so all
    + --------------- +   event handling is unified via TIBET components.

    + --------------- +   The EventHub is the router for all TIBET signals.
    |    Event Hub    |   Handler matching is convention/reflection driven to
    + --------------- +   limit explicit subscription overhead.


# The Event Tap

The Event Tap is a container-specific layer of logic designed to hook TIBET
into each container's event ecosystem.

The goal of the Tap is to ensure that any operation you perform which involves
events of interest transmits those events to the container's Event Hub.

### The Client Tap

The client-side Tap is split between a "hook file" and device types in the UI
kernel.

    + --------------- +   Optional script file loaded in TIBET-enabled pages.
    |    Hook File    |   Hooks all events at the document level and forwards
    + --------------- +   them to the appropriate portions of the UI Kernel.

    + --------------- +   Primitives and types for Mouse, Keyboard, etc.
    |   Device Types  |   Responds to raw events by throttling, debouncing,
    + --------------- +   partially-normalizing, and queuing with the Hub.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all UI pages
render independently from a single shared "code frame". Pages you want to
TIBET-enable must include an optional "hook file", a tiny JavaScript file whose
purpose is to connect the potentially short-lived JavaScript context of the
current page to the long-lived JavaScript context of the code-frame.

The optional hook file logic you load in a TIBET page connects that page's
low-level events to the appropriate device primitives/types in the UI kernel.
Event observation relies on reflection, aka 'zero-interest' filtering, which
ensures no listeners are installed for events with no handlers.

Note that by making the hook file optional TIBET lets you integrate your
application with TIBET on a per-page basis. This means you can TIBET-enable
subsets of your applications. If you have pre-existing applications you can
transition them to TIBET literally one page at a time.

##### UI Device Primitives/Types

The TIBET UI kernel or TUK includes a set of primitives and types specific to
user interface devices. In TIBET terminology a "device" is an EventGenerator
such as a mouse, keyboard, trackpad, pen, or any other source of raw events.

Once a device type is notified of a specific low-level event it runs built-in
throttle/debounce logic for the event type. This logic isn't intended to be
application level, rather it's specific to the event types and container in
question. For example, resize events, whose firing varies by container, have
configurable throttle and debounce settings, as do mousemove, and others.

If an event makes it past the raw event throttle and debounce filter the event
origin and name/type are normalized and the partially-normalized event is 
queued with the Event Hub by writing it to the Hub's event input stream.

### The Server Tap

Since Node.js has a number of APIs which can generate events the server-side
Event Tap is a more "virtual" concept than in the client. Still, the ultimate
result of the Tap concept on the server is the same -- all events which your
activity could trigger are potentially observed. If reflection shows there are
handlers the observed events are normalized and queued with the Event Hub.

Like the client, the server-side Tap also makes use of special types and their
raw event filtering capabilities to avoid flooding the Event Hub input stream.

Unlike the client, there's no need for a "hook file" on the server. All event
capture is managed via APIs you can optionally choose to leverage when you want
to normalized these events and channel them into TIBET's Event Hub. If you use
the raw Node.js APIs TIBET doesn't get in your way, but it also won't help you
if the number of anonymous handlers you use starts to grow unwieldy.


# The Event Hub

Partially-normalized events are managed by the Event Hub, a TIBET component
whose goal is to unify event processing across all nodes in the Grid.

By unifying how events are managed and how code is written and organized to
process them the Hub is a key player in making TIBET more maintainable and
flexible. Moving a component from client to server or vice versa is far easier
when it's all just event handling, regardless of where code might be executing.

In architectural terms the Event Hub provides a boundary layer which isolates
the interactors and entities in your application from the container in which
they are operating.

Within each container the Event Hub has several key components:

    + --------------- +   Input "queue" for events coming from the Tap. Each
    | Event Stream(s) |   hub has one input stream but can expose multiple
    + --------------- +   virtual event streams to its internal components.

    + --------------- +   Optional filtering functions on the event stream(s).
    |  Event Filters  |   Can debounce, throttle, & filter raw events before
    + --------------- +   incurring the overhead of translation to a Signal.

    + --------------- +   The component which observes the input signal stream 
    | SignalProcessor |   and dispatches those signals. Dispatch involves a 
    + --------------- +   number of cooperating elements throughout TIBET.

### Event Stream(s)

In TIBET an event stream is a simple abstraction on an Array containing event
objects. The primary purpose of this abstraction, and the related Type which
provides it, is to give TIBET a single location for managing event processing.

Note that while there's only one true input stream, which every event passes
through at some point, there are a conceptually unlimited number of virtual
event streams emerging from the Event Filter subsystem. For example, you can
think of all mouse events as forming an input stream for the MouseEvent type, 
or all keyboard events as forming an input stream for the KeyboardEvent type.
These event streams are considered virtual but you can query to acquire them.

### Event Filter(s)

Hub event filters serve a key purpose in TIBET, namely that of determining
which events make it out of the input stream and into the Signal Processor.

You can associate one or more event filters with the Hub, allowing you to apply
application-level logic to the event filtering process.

Event filters can be placed on any event stream, concrete or virtual. (Note that
Streams are core TIBET data types, as are StreamFilters).

##### Zero-interest Filtering

A key "pre-filter" which is hardcoded into the filter pipeline is the "zero-
interest filter" whose primary purpose is to optimize signaling performance by
eliminating unnecessary processing of raw events with no downstream handlers.

The two pieces of information needed by this filter are event target and event
name. This data is normalized by the Event Tap before the event is queued. Using
the data in the "interests" dictionary the zero-interest filter can skip events
with no handlers. If a mouse clicks in the browser but nobody's listening, well,
it might as well have never happened :).

If potential handlers are found during the zero-interest filter's search they're
attached to the signal to avoid repeating the filtering process and the event is
passed to the Signal Processor. (NOTE: A performance optimization here may be to
distribute the interest map to the signal types, allowing each signal type to
hold on to the list of potential handlers for that signal.)

Note that the handler list at this stage contains _all_ possible handlers, with
no concern for whether they will actually be invoked. Also note that the
low-level event is only partially-normalized and will require additional work
if it ultimately is matched to a handler for invocation.

### The Signal Processor

The final component of each Event Hub is the Signal Processor. This component
makes use of a number of sub-components and helpers within TIBET to make signal
handling more efficient and maintainable.

Key components of the Signal Processor include:

    + --------------- +   Metadata about available handlers in the system.
    | Event Interests |   Unlike other systems, TIBET interests are managed
    + --------------- +   through TIBET's method definition/destruction APIs.

    + --------------- +   "Strategy" pattern functionality which lets different
    |  Event Policies |   events leverage different lookup and dispatch models:
    + --------------- +   "Controller", "DOM", "Inheritance", "Exception", etc.

    + --------------- +   State-machine driven handler activation. Handlers
    |   Event States  |   are active (hence invocable) only when they match
    + --------------- +   the current application state or are "stateless".

    + --------------- +   Performs handler lookup and dispatch using methods
    |  Event Router   |   on the specific event/Signal type and its related
    + --------------- +   policy object(s).

<a id="interests" href="#"></a>
##### Event Interests

Historically TIBET Signal observation was explicit via observe() and
ignore(). As of TIBET 5.0 neither of these methods exist in the public API.

Observe is now implicit and happens any time you define a method whose name
begins with 'on' followed by an Uppercase letter. To listen to a Click
event simply implement an onClick method anywhere in TIBET and let the
system handle the rest.

Ignore is now implicit and happens any time you remove a method whose name
begins with 'on' followed by an Uppercase letter OR state flags indicate the
method should not be invoked for the current application state.

Metadata about handlers is maintained in an "interest map", the same map used
by the zero-interest filter to scan for interests related to raw events. The
data in the interest map is also leveraged by other Hub components during
event/signal processing.

If an event handler is registered, but cannot be located when a matching event
is fired, that registration is "auto-pruned". In other words, the system will
automatically remove interests which appear to match but for which no concrete
object to message can be found. This behavior is configurable.

<a id="policies" href="#"></a>
##### Event Policies

TIBET signaling isn't specific to UI events, and hence, isn't compatible with
purely DOM-centric thinking. You can signal in TIBET using nothing but a string
-- no DOM element, "emitter", or "event" supertype is ever necessary:

    "MyCoolSignal".fire();

As mentioned in [Event Interests](#interests), creation of an 'onMyCoolSignal'
method is an implicit observation of that signal and the event will find its way
to the Event Router. The question is, which implementations should be invoked
for a specific fire() call? The answer lies largely in how the particular
signal's "responder chain", the list of appropriate observers, is computed.

Responder-chain construction in TIBET is policy-driven, where policy is our
concrete term for Strategy pattern use. Policies are applied by looking at the
signal type, signal "origin" (target or srcElement from the DOM world), and
signaling context to determine which computation function(s) to utilize.

There are a number of common TIBET policies used depending on signal type:

- DOM Firing - Use DOM Level 2 semantics (DOM containment) to define the
  responder chain. The origin is the target/srcElement. Typical for low-level
  UI events but often superceded by "Controller" firing.
- Controller - A "controller-centric" form of containment-driven responder
  lookup. The responder chain is built of controllers, not DOM elements. This
  chain includes widget, page (aka url), and application controllers.
- Inheritance - Uses the inheritance chain, not containment chain for response.
  Often used when signaling outside of the DOM. For example, a "LastNameChange"
  event would typically use inheritance firing so that, if no handlers are
  found, the chain would continue through "StateChange" handlers and so on.
- Exception - Use inheritance, but with error-handling-specific stop propagation
  logic. For example, a FileReadException isa FileIOException isa IOException
  isa Exception...but lookup should stop as soon as any handler is invoked, just
  as you'd expect in Java, Ruby, etc. (Most-specialized subtype handler wins).

One aspect of the responder chain process that might not be immediately apparent
is that it happens at runtime. As each handler is found and invoked it is
queried for the "next responder". This approach means that the chain can be
modified on the fly by logic in the handlers themselves.

Before and after event hooks for handlers can also be provided.

<a id="states" href="#"></a>
##### Event States

As mentioned in [Event Policies](#policies), Signal handler lookup is driven by
a combination of origin and event type. Event responder-chain construction is
driven largely by signaling context and policy. Final invocation however, is
gated by an additional criteria: application state.

A common problem in large applications is that certain handlers should only be
active when the application is in a particular state. For example, when the Help
panel is open the application may respond differently to mouse clicks on
elements of UI since the goal in the "help state" is to provide help on
the control, not activate the control.

TIBET provides a common state management subsystem which any object can use to
help define when certain handlers are active. Each handler can be associated
with one or more states and it will only be invoked when the states match.

By providing a state-driven means of gating handler invocation TIBET keeps you
from clouding event handler logic with state checking logic, a practice which
can lead to very difficult-to-maintain code.

While it can lead to cumbersome method names it's possible to include the
state for a single-state handler in the method name itself:

    MyType.addInstMethod('whenHelpActiveOnHelpClick', function(signal) {
        ...
    });

In the example here the HelpClick handler will only match if the current
application state is "HelpActive".

Since a common handler might be viable for multiple states you can also
use methods directly on handler functions to associate them with states
and state machines as needed.

##### Event Router

The Event Router leverages the metadata in the event interest map, the current
application state, and the various event policies to find, validate, and invoke
the right handlers for the current event.

Event handlers you can register from anywhere do, in fact, get registered from
anywhere. Over time you end up with handlers everywhere and no clear sense of
how the system works or where key handlers might reside.

Part of the router's effort involves leveraging strict naming conventions.

In TIBET the combination of signal origin, signal type, and state combine to
give the router keys into the interest map. Matching handlers are invoked while
adhering to the lookup and dispatch policies currently in effect.

By default the components of the Signal Processor, including the Event Router,
work with low-level Event objects until the first matching handler is going to
be invoked. At that moment the low-level Event object is wrapped in a Signal
instance of the appropriate type and the Signal instance is passed to the
handler. This lazy approach minimizes signal-related object creation overhead.


# Resource Requests

Resource requests are a specific example of how TIBET uses event handling to
eliminate routing in a traditional sense. It's also a good example of the
power of events to normalize logic across the wire so that code is more
transportable and maintainable.

### Client-side Resource Requests

In the client ResourceRequest events are triggered via an onhashchange hook
provided by the Event Tap. A ResourceRequest is also fired from the go2()
function, often associated with link elements during tag processing as in:

    <a href="TP.go2(...)"></a>

No explicit routing is necessary. This is accomplished by applying a universal
pattern to the location hash. The built-in patterns use non-alpha characters as
separators to split the hash string, and then camelCase the resulting parts to
construct an event name.

    http://foo.corp.com/index.html#help             => "Help"
    http://foo.corp.com/index.html#admin.refund     => "AdminRefund"
    http://foo.corp.com/index.html#admin:refund     => "AdminRefund"
    http://foo.corp.com/index.html#admin-refund     => "AdminRefund"
    http://foo.corp.com/index.html#admin[refund]    => "AdminRefund"

Event parameters (aka payload data) are provided by adding ? behind the fragment
specifier, as if building a standard set of server-side parameters.

    http://foo.corp.com/index.html#help?t=foo       => "Help" params: {t: 'foo'}

Once an event has been constructed the system then follows normal Event Hub
semantics to locate a suitable handler. 

### Server-side Resource Requests

On the server you can think of every incoming HTTP request as being a request
for a new resource. By asking for a new page the client is explicitly asking for
a new resource, that's the definition of URL after all.

When a URL arrives at the server TIBET parses the URL using the same logic it
uses in the client, albeit without the need to split off the fragment (since
fragment content is never passed to a server). In the server-side case TIBET
uses the elements of the "path" component of the URL to define an event name.

    http://foo.corp.com/help             => "Help"
    http://foo.corp.com/admin/refund     => "AdminRefund"
    http://foo.corp.com/admin[refund]    => "AdminRefund"

Parameters (aka payload data) are provided by adding ? and the desired key/value
pairs to the URL in normal fashion.

    http://foo.corp.com/help?t=foo       => "Help" params: {t: 'foo'}

Once an event has been constructed the system then follows normal Event Hub
semantics to locate a suitable handler. 

### Common Request Patterns

As the previous sections point out, there's a common pattern to how TIBET views
a resource request.

    scheme://host[:port]/{path}[?{params}]                            // Server
    scheme://host[:port]/path[?params][#{fragment_path}[?{params}]]   // Client

On the server the event name is derived from the {path} component.
On the client the event name is derived from the {fragment\_path} component.
In both cases the parameters follow any optional '?' symbol behind the path.


# Semantic Signaling

The Event objects created by the native environments of both client and server
are powerful, but they lack any kind of "semantic meaning" with respect to
applications. A 'click' is a 'click' is a 'click'.

Unfortunately, a "one event fits all" approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like "HelpClick" not Click.

### Client-side Semantic Signaling

In the client, TIBET addresses the question of "semantic events", via the "on:"
namespace. When an on:{event} attribute is used on any of your tags the value of
the attribute is used as the event/signal name rather than the low-level name.
For example, on:click="HelpClick" translates a native 'click' to a HelpClick
whose payload is the original click event.

For example, the following markup tells TIBET you want to allow click events
from the Help button to pass through the event filter as HelpClick events.

    <button id="Help" on:click="HelpClick">Help</button>

By implementing an onHelpClick method on any object in the button's responder
chain you can process that event, without registration overhead.

By translating events into semantic events you optimize not only event dispatch
but you dramatically improve the readability and maintainability of your code.
Instead of onClick methods everywhere you have onHelpClick, onAboutClick, etc.
The result is code that's far more granular, literate, and easy to maintain.

