The TIBET Event Grid (Grid) is a powerful event-centric layer of functionality
woven into the TMK & TCK. The goals of the Grid are to focus development around
event handling and to put convention ahead of configuration in event processing.

The Grid streamlines development in part by replacing the concept of routing
with a unified event handler lookup/dispatch mechanism. Thanks to the Grid
you rarely need to define a route or subscribe to an event of interest; add
an event handler conforming to the naming convention and TIBET will call it.

### Grid Components

Each TIBET client or server in the Grid has two key components:

    + --------------- +   The Event Tap hooks native events and forwards them
    |    Event Tap    |   to the Event Hub. The Tap may perform pre-filtering
    + --------------- +   of unwanted events to avoid flooding the Event Hub.

    + --------------- +   The EventHub is the router for all TIBET signals.
    |    Event Hub    |   Handler matching is primarily convention/reflection
    + --------------- +   driven to avoid explicit subscription overhead.

# The Event Tap

The Event Tap is a container-specific layer of logic designed to hook TIBET
into each container's unique event ecosystem.

The goal of the Tap is to ensure that any operation which triggers events
of interest transmits those events to the container's Event Hub.

### The Client Tap

The client-side Tap is split between a "hook file" and device types in the UI
kernel.

    + --------------- +   An optional script loaded in TIBET-enabled pages.
    |    Hook File    |   Hooks all events at the document level and forwards
    + --------------- +   them to the appropriate portions of the UI Kernel.

    + --------------- +   Primitives and types for Mouse, Keyboard, etc.
    |   Device Types  |   Responds to raw events by throttling, debouncing,
    + --------------- +   partially-normalizing, and queuing with the Hub.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all UI pages
render in a "UI canvas", an iframe which is independent of the TIBET "code
frame". Pages you want to TIBET-enable must include an optional "hook file", a
tiny file whose purpose is to connect the potentially short-lived JavaScript
context of the current page to the long-lived JavaScript context of the
code-frame.

The hook file logic you load in a TIBET page also connects that page's
low-level events to the appropriate device primitives/types in the UI kernel.

Note that by making the hook file optional TIBET lets you integrate your
application with TIBET on a per-page basis. This means you can TIBET-enable
subsets of your applications. If you have pre-existing applications you can
transition them to TIBET one page at a time.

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
origin, name, and type are normalized and the event is queued with the Event Hub
by writing it to the Hub's event input stream.

### The Server Tap

Although the low-level approach differs, the purpose of the server-side Tap is
identical to that of the client Tap, namely to ensure than any activity which
triggers an event of interest results in that event finding its way to the Hub.

Unlike the client, there's no need for a "hook file" on the server. Instead,
all event capture is managed via APIs you can choose to leverage when you want
to normalized these events and channel them into TIBET's Event Hub.


# The Event Hub

Events hooked by the Event Tap are ultimately queued with the Event Hub, a
component whose goal is to unify event processing across all nodes in the Grid.

In architectural terms the Event Hub provides a boundary layer which isolates
the interactors and entities in your application from the container in which
they are operating.

By unifying how events are managed and how code is written and organized to
process them, the Hub is a key player in making TIBET more maintainable and
flexible. Moving a component from client to server or vice versa is far easier
when it's all just event handling, regardless of where code might be executing.

### Hub Components

Within each container the Event Hub has several key components:

    + --------------- +   Input "queue" for events coming from the Tap. Each
    | Event Stream(s) |   Hub has one input stream but can expose multiple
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

While there's only one true input stream per Hub there are a conceptually
unlimited number of virtual event streams emerging from the Event Filter
subsystem. For example, you can think of all mouse events as forming a
MouseEvent input stream, or all keyboard events as forming a KeyboardEvent input
stream. Handles to virtual streams can be acquired via query.

### Event Filter(s)

Hub event filters serve a key purpose in TIBET, namely that of determining
which events make it out of the input stream and into the Signal Processor.

You can associate one or more event filters with the Hub, allowing you to apply
application-level logic to the event filtering process.

Event filters can be placed on any event stream, concrete or virtual. (Note that
Streams are core TIBET data types, as are StreamFilters).

##### Zero-interest Filtering

A key "pre-filter" which is hardcoded into the filter pipeline is the "zero-
interest filter" whose purpose is to boost performance by skipping events
for which no handler registrations exist. If a mouse clicks in the browser but
nobody's listening, well, it might as well have never happened :).

The two pieces of information needed by this filter are event target and event
name. This data is normalized by the Event Tap before the event is queued.

If potential handlers are found during the zero-interest filter's search they're
attached to the signal (and potentially the signal's Type) to avoid repeating
the filtering process and the event is passed to the Signal Processor. 

Note that the handler list at this stage contains _all_ possible handlers with
no concern for whether they will actually be invoked. Also note the low-level
event is only partially-normalized and will require conversion to a Signal if
it is ultimately matched to a handler for invocation.

### The Signal Processor

The final component of each Event Hub is the Signal Processor (SP). The SP
is responsible for matching events with handlers and invoking any matched
handlers that are found.

Events are matched with handlers by leveraging several components:

    + --------------- +   Metadata about available handlers in the system.
    | Event Interests |   Unlike other systems TIBET interests are managed
    + --------------- +   through reflection rather than direct subscription. 

    + --------------- +   "Strategy" pattern functionality which lets different
    |  Event Policies |   events use different lookup and dispatch models like:
    + --------------- +   "Controller", "DOM", "Inheritance", & "Exception".

    + --------------- +   State-machine-aware handler activation. Handlers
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
begins with 'on' followed by an Uppercase letter. To respond to a Click event
implement an onClick method in the target's responder chain (more on this
shortly) and TIBET will handle the rest.

Ignore is now implicit and happens any time you remove a method whose name
begins with 'on' followed by an Uppercase letter OR turn if off via flags OR 
the current application state indicates the handler should not be invoked.

Metadata for handlers is maintained in an "interest map", the same map used
by the zero-interest filter to scan for interests related to raw events. The
data in the interest map is also leveraged by other Hub components during
event/signal processing and can be viewed for debugging your event handlers.

<a id="policies" href="#"></a>
##### Event Policies

TIBET signaling isn't specific to UI events, and hence, isn't compatible with
purely DOM-centric thinking. You can signal in TIBET using nothing but a string;
no DOM element, "emitter", or "event" supertype is ever necessary:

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

# Grid Nodes

The Grid's "nodes" are TIBET-enabled containers which are currently visible to
each other or to a common server. Visibility in Grid terms means that the nodes
have unique JabberId (JID) values an XMPP server such as ejabberd could use to
route a signal packet. The TIBET Server is also capable of routing event packets
to a JID although it is not a fully-functional XMPP server.




