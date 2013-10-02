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
    |    Event Tap    |   to the Event Hub. The Tap performs pre-filtering
    + --------------- +   of unwanted events to avoid flooding the Event Hub.

    + --------------- +   The EventHub is the router for all TIBET signals.
    |    Event Hub    |   Handler matching is primarily convention/reflection
    + --------------- +   driven to avoid explicit subscription overhead.

# The Event Tap

The Event Tap is a container-specific layer of logic designed to hook TIBET
into each container's event ecosystem. The goal of the Tap is to ensure
any operation which triggers events of interest transmits those events to
the container's Event Hub.

Since TIBET can potentially run on both client and server there are
two versions of the Tap, a Client Tap and a Server Tap. 

### The Client Tap

The Client Tap is specific to web browsers. Events of interest in a client
context relate primarily to the UI DOM, but may include server push events, web
worker notifications, and any other asychronous notification.

The client-side Tap is split between a hook file and device-specific types.

    + --------------- +   An optional script loaded in TIBET-enabled pages.
    |    Hook File    |   Hooks all events at the document level and forwards
    + --------------- +   them to the appropriate primitives/device types.

    + --------------- +   Primitives and types for Mouse, Keyboard, etc.
    |   Device Types  |   Responds to raw events by throttling, debouncing,
    + --------------- +   partially-normalizing, and queuing with the Hub.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all pages
render in a UI canvas, an iframe which is independent of the TIBET code
frame. Pages you want to TIBET-enable must include a tiny hook file
whose purpose is to connect the potentially short-lived JavaScript context of
the current page to the long-lived JavaScript context of the code-frame.

The hook file logic you load in a TIBET page also connects that page's
low-level events to the appropriate device primitives/types in the kernel.

Note that, by making the hook file optional, TIBET lets you integrate your
application with TIBET on a per-page basis. This means you can TIBET-enable
subsets of your applications. If you have pre-existing applications you can
transition them to TIBET one page at a time.

##### UI Device Primitives/Types

The TIBET UI kernel or TUK includes a set of primitives and types specific to
client-side user interface devices. In TIBET a ui device is an EventGenerator
such as a mouse, keyboard, trackpad, pen, or any other source of raw UI events.

Once a device type is notified of a specific low-level event it runs built-in
throttle/debounce logic for the event type. This logic isn't intended to be
application level, rather it's specific to the event types and container in
question. For example, resize events, whose firing varies by container, have
configurable throttle and debounce settings, as does mousemove, etc.

If an event makes it past the raw event throttle and debounce filter the event
origin, name, and type are normalized and the event is queued with the Event Hub
by writing it to the Hub's input Event Stream.

### The Server Tap

Although the low-level approach differs, the purpose of the server-side Tap is
identical to that of the client Tap, namely to ensure than any activity which
triggers an event of interest results in that event finding its way to the Hub.

On the server, where events are often triggered upon completion of an
asynchronous API call, TIBET provides encapsulating APIs which ensure those
events are passed to the Hub. Events which can be triggered without direct
invocation of an API are hooked in a manner similar to that used in the client.


# The Event Hub

Events hooked by the Event Tap are ultimately queued with the Event Hub. In
architectural terms the Event Hub provides a boundary layer which isolates the
interactors and entities in your application from the container in which they
are operating.

By unifying how events are managed, and how code is written and organized to
process them, the Hub is a key player in making TIBET more maintainable and
flexible. Moving a component from client to server or vice versa is far easier
when it's all just event handling, regardless of where code might be executing.

### Hub Components

Each Event Hub has several key components:

    + --------------- +   Input queue for events coming from the Tap. Each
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
stream. These virtual event streams are really just the result set you'd see if
you applied an EventFilter to the input stream that filtered by type.

### Event Filter(s)

Hub event filters serve a key purpose in TIBET, namely that of determining
which events make it out of the Event Stream and into the Signal Processor.

You can associate one or more event filters with the Hub, allowing you to apply
application-level logic to the event filtering process. Filters can be chained
to create complex filtering logic, or used individually.

An EventFilter is, in essence, just a smart iterator, one that knows how to skip
objects in the stream it isn't interested in. Reading from the iterator makes it
appear that there are multiple streams, but there's no underlying overhead used
creating, copying, or moving objects between arrays. There's only one array.

Zero-interest Filtering

A key pre-filter in the filter pipeline is the zero-interest filter whose
purpose is to boost performance by skipping events for which no event handler
registrations exist. If a mouse clicks in the browser but nobody's listening,
well, it might as well have never happened :).

The two pieces of data needed by this filter are event target and event name.
This data is normalized by the Event Tap before the event is queued. 

If potential handlers are found during the zero-interest filter's search they're
cached with the signal (and potentially the signal's Type) to minimize future
filtering overhead and the event is passed to the Signal Processor. 

### The Signal Processor

The final component of each Event Hub is the Signal Processor (SP). The SP
is responsible for matching events with handlers and invoking any matched
handlers that are found. It performs this task any time it is notified that 
events have been queued with the Event Hub which make it past the filters.

Events are matched with handlers by leveraging several components:

    + --------------- +   Metadata about available handlers in the system.
    | Event Interests |   Unlike other frameworks, TIBET interests are managed
    + --------------- +   through reflection rather than direct subscription. 

    + --------------- +   Strategy pattern functionality which lets different
    |  Event Policies |   events use different lookup and dispatch models i.e.:
    + --------------- +   Controller, DOM, Inheritance, & Exception.

    + --------------- +   State-machine-aware handler activation. Handlers
    |   Event States  |   are active (hence invocable) only when they match
    + --------------- +   the current application state or are stateless.

    + --------------- +   Performs handler lookup and dispatch using methods
    |  Event Router   |   on the specific event/Signal type and its related
    + --------------- +   policy object(s).

<a id="interests" href="#"></a>
##### Event Interests

Historically TIBET Signal observation was explicit via observe() and
ignore() methods. As of TIBET 5.0 explicit observation is unneccesary.

Observe is now implicit and happens any time you define a method whose name
matches TIBET's handler naming convention. For example, to respond to a Click
event simply implement an onClick method in the target's "responder chain" (more
on this shortly). TIBET will handle the rest.

Ignore is now implicit and happens any time you remove a method whose name
matches TIBET's handler naming convention OR the handler function's
state indicates it should be ignored. Methods on Function instances let
you adjust the ignore settings on a handler-by-handler basis.

Metadata for handlers is maintained in an "interest map", the same map used
by the zero-interest filter to scan for interests related to raw events. This
map can be viewed and manipulated to assist in development and debugging. In
TIBET you can quickly see all handlers for a specific origin or signal type.


<a id="policies" href="#"></a>
##### Event Policies

TIBET signaling isn't specific to UI events, and hence, isn't limited to a 
DOM-centric approach. TIBET signaling also isn't limited by inheritance.

You can signal in TIBET using nothing but a string; no DOM element, emitter,
or event supertype is ever necessary:

    "MyCoolSignal".fire();

As mentioned in [Event Interests](#interests), creation of an 'onMyCoolSignal'
method implicitly observes that signal and the event will find its way
to the Event Router. The question is, which handlers should be invoked
for a specific fire() call? The answer lies in how the particular signal's
responder chain is computed.

A responder chain is a list of objects which are appropriate observers for a
particular signal. To use an example from the DOM, the responder chain for a
mouse click is effectively the containment hierarchy for the target element. So
a button contained in a form, contained in a div, contained in the body element
would have a responder chain of button -> form -> div -> body. 

Responder-chain construction in TIBET is policy-driven, where policy is our
concrete term for Strategy pattern use. Policies are applied by looking at the
signal type, signal origin (target or srcElement from the DOM world), and
signaling context to determine which computation function(s) to utilize.

There are a number of common TIBET policies used:

- DOM - Uses DOM Level 2 semantics (DOM containment) to define the responder
  chain. The origin is the target/srcElement. Typical for low-level UI events.
  Unifies inconsistent capture and bubble semantics across all browsers.
- Controller - A controller-centric form of UI containment responder lookup.
  The responder chain is built of controllers, not DOM elements. This includes
  widget, page (aka url), and application controller instances.
- Inheritance - Uses the inheritance chain, not containment chain for response.
  Often used when signaling outside of the DOM. For example, a LastNameChange
  event would typically use inheritance firing so that, if no handlers are
  found, lookup would continue through StateChange handlers and so on.
- Exception - Use inheritance, but with error-handling-specific stop propagation
  logic. For example, a FileReadException isa FileIOException isa IOException
  isa Exception...but lookup should stop as soon as any handler is invoked.
  The most-specialized subtype handler is invoked to handle exceptions, just as
  in Java, Ruby, et. al. 

<a id="states" href="#"></a>
##### Event States

As mentioned in [Event Policies](#policies), handler lookup is driven by a
combination of origin, event type, and policy. Final invocation however, is
gated by additional criteria: application and handler state.

A common problem in large applications is that certain handlers should only be
active when the application is in a particular state. For example, when the Help
panel is open the application may respond differently to mouse clicks on UI
elements since the goal in the help state is to provide help on the control,
not activate the control.

TIBET provides a shared state management subsystem which any object can use to
help define when certain handlers are active. Each handler can be associated
with one or more states and it will only be invoked when the states match.

By providing a state-driven means of gating handler invocation TIBET keeps you
from clouding event handler logic with state checking logic, a practice which
can lead to very difficult-to-maintain code.

While it can lead to cumbersome method names, one approach is to include the
state for a single-state handler in the method name itself:

    MyType.addInstMethod('whenHelpActiveOnHelpClick', function(signal) {
        ...
    });

In the example here our HelpClick handler will only match if the current
application state is HelpActive.

Since a common handler might be viable for multiple states you can also use
methods directly on handler functions to associate them with states and state
machines as needed, or associate them with negative states when most states
would be valid for the handler but one or two exceptions exist.

In addition to application-level states there are simple flags you can set for
a handler using common API calls. For example, you can suspend a handler, tell
it to resume invocations, tell it to fire only once and then suspend, etc. You
can also assign before and after hooks to an individual handler if desired.

##### Event Router

The Event Router leverages the interest map, application state, and event
policies to find, validate, and invoke the proper handlers for each event.
Naming conventions play a particularly key role in this process since they
determine the content of the interest map.

Event handlers you can register from anywhere do, in fact, get registered from
anywhere. In a large application you eventually end up with handlers everywhere
and no clear sense of how the system works or where key handlers might reside.
By making explicit observation impossible TIBET forces you to organize and name
your handler code so your applications are maintainable regardless of scale.

In TIBET the combination of signal origin, signal type, and state combine to
give the router keys into the interest map. Matching handlers are invoked while
adhering to the lookup and dispatch policies currently in effect.

Lookup Policies

A lookup policy determines which handlers will match a particular event.
Examples here include those policies which define different responder chains.
Only handlers owned by objects in the responder chain are valid for matching.

One aspect of the responder chain process that might not be apparent is
that it leverages a high-level form of late-binding. As each handler is found it
is queried for the next responder. This approach means the responder chain can
be modified on the fly by logic in the responders themselves.

In essense a lookup policy really only determines how to find the first
responder in the chain. This responder is then typically queried to acquire
remaining responders (the lookup policy defines which method to invoke).

Dispatch Policies

A dispatch policy determines how the actual firing process for a signal will
occur. Examples of dispatch policies are the Exception firing policy, which will
stop traversing the potential responder chain as soon as any handler is invoked.
This is in contrast to a DOM firing policy which traverses until the signal
instance's stopPropogation method is invoked.

Signal Instances

By default the components of the Signal Processor, including the Event Router,
work with low-level Event objects until the first matching handler is going to
be invoked. At that moment the low-level Event object is wrapped in a Signal
instance of the appropriate type and the Signal instance is passed to the
handler. This lazy approach minimizes signal-related object creation overhead.

Once a signal instance has been created the firing process leverages methods on
that instance. As a result a lot of type-specific customization is possible,
including being able to define before and after hooks for specific types.

# Handler Naming

As mentioned earlier,

### Simple Events

TIBET uses a prefix of 'on' to define simple event handler methods. To
assist with parsing the third character MUST be an uppercase letter or a
digit. For example, you can implement a handler for click events using
onClick, or a handler for an HTTP 404 using on404.

A special event name, Any, is used to subscribe to all events regardless
of name. 

In TIBET you can further refine handler definition using two additional
naming conventions.

### Event Origins


### Event States




# Resource Requests

Resource requests are a specific example of how TIBET uses event handling to
unify seemingly different processes and to normalize logic across the wire so
that code is more transportable and maintainable.

### Client-side Resource Requests

In the client ResourceRequest events are triggered via an onhashchange hook
installed by the Event Tap. A ResourceRequest is also fired from TIBET's go2()
function, often installed on link elements during tag processing as in:

    <a href="TP.go2(...)"></a>

For both these cases no explicit routing is necessary. This is accomplished by
applying a universal pattern to the location hash. The built-in patterns use
non-alpha characters as separators to split the hash string, and then camelCase
the resulting parts to construct an event name.

    http://foo.corp.com/index.html#help             => Help
    http://foo.corp.com/index.html#admin.refund     => AdminRefund
    http://foo.corp.com/index.html#admin:refund     => AdminRefund
    http://foo.corp.com/index.html#admin-refund     => AdminRefund
    http://foo.corp.com/index.html#admin[refund]    => AdminRefund

Event parameters (aka payload data) are provided by adding ? behind the fragment
specifier, as if building a standard set of server-side parameters.

    http://foo.corp.com/index.html#help?t=foo       => Help params: {t: 'foo'}

Once an event has been constructed the system then performs normal Event Hub
processing to locate and invoke matching handlers.

### Server-side Resource Requests

NOTE: THIS SECTION ONLY APPLIES TO THE TIBET SERVER.

On the server every incoming HTTP request is a resource request. By asking for a
URL the client is asking for a resource, that's the definition of URL after all.

When a URL arrives at the server TIBET parses the URL using the same logic it
uses in the client, albeit without the need to split off the fragment (since
fragment content is never passed to a server). In the server-side case TIBET
uses the elements of the path component of the URL to define an event name.

    http://foo.corp.com/help             => Help
    http://foo.corp.com/admin/refund     => AdminRefund
    http://foo.corp.com/admin[refund]    => AdminRefund

Parameters (aka payload data) are provided by adding ? and the desired key/value
pairs to the URL in normal fashion.

    http://foo.corp.com/help?t=foo       => Help params: {t: 'foo'}

Once an event has been constructed the system then performs normal Event Hub
processing to locate and invoke matching handlers.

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
are powerful, but they lack any kind of semantic meaning with respect to
applications. A 'click' is a 'click' is a 'click'. A key-up is a key-up. Etc.

Unfortunately, a one event fits all approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like HelpClick not Click.

### Default Signal Mapping

As mentioned in earlier sections TIBET makes heavy use of types to specialize
how various subsystems operate. Another area where this capability is leveraged
is in signal name mapping.

When an event is triggered from an element both the element and the event type
are queried to determine how things should proceed. One of these queries is:
What signal name should be used?. For example, many TIBET UI elements convert
low-level focus events into TIBET UIFocus signals. These translations are
provided by methods whose default behavior is to look in a map of event names to
signal names. Of course, since they are methods each element is free to override
the default mapping and provide alternative signal names specific to that
element or tag.

### Markup Signal Mapping

Within markup TIBET addresses the question of semantic events, via the on:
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

We discuss an event grid, but what is that grid composed of? XMPP endpoints.

Every object in a TIBET context has a unique ID, a URN, which can optionally
include a JID (JabberID) which identifies that endpoint to an XMPP server. Why
XMPP? Because it's an open, markup-driven, event bus. That makes XMPP a perfect
transport protocol for TIBET to use for event distribution across machines.

If you're running a server other than the TIBET server you can leverage a
separate XMPP server such as ejabberd to provide your XMPP services. If you're
using a TIBET server and simply want to route signals between clients you can
avoid running a separate XMPP server. The TIBET server is _not_ a full XMPP
server but it is smart enough to route events between JID-identified clients.

Of course, you don't need to use JIDs or XMPP if your application has no need to
route events across client boundaries. Your TIBET clients will work just fine.
