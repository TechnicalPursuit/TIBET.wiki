The three things a web application needs to communicate with most: the 
user, the window, and the server, are going to respond asynchronously. As a
result JavaScript development makes heavy use of events and callbacks.

The TIBET Grid is a powerful event-handling subsystem provided by the [TIBET
Kernel](The-TIBET-Kernel) which provides a unified model for handling events
originating in both the current JavaScript container and your own application.

The goals of the Grid are to:

- focus your application development efforts around event handling, 
- put convention before configuration in organizing handler logic, and
- support MVC and workflow-driven applications through event handling.

### Convention-Driven Event Handling

Event handlers you can register from anywhere do, in fact, get registered from
anywhere. In a large application you eventually end up with handlers everywhere
and no clear sense of how the system works or where key handlers might reside.

A key difference between TIBET and other frameworks is that in TIBET the
API for adding event handlers adds methods. Controller types and their
methods are the central focus for handler execution. By enforcing this
approach TIBET ensures your code remains organized, maximizes the
separation of concerns for MVC layers, and minimizes limits on reuse.

The Grid further streamlines development by treating URL requests as events
and handling every event via a strict convention-driven lookup/dispatch
mechanism. Thanks to the Grid you rarely need to define a route or
subscribe to an event of interest; add an event handler conforming to
TIBET's naming conventions and it will automatically be invoked.

### Signal Distribution

We call it the Grid but a grid of what? What are the individual nodes
and how do we distinguish one from the other? The answer lies in XMPP, the
technology behind Google Hangouts, HipChat, and a number of other tools.

Every object in a TIBET context has a unique ID expressed via URL. These
TIBET URLs include an optional Jabber ID (JID), an XMPP identifier which
uniquely represents each endpoint. Why XMPP? Because it's an open,
scalable, markup-driven, event bus. That makes XMPP a perfect transport
protocol to use for signal distribution in an XML-friendly framework
like TIBET.

TIBET's distributed event support is optional. You don't need use it
unless you specifically want to support cross-client workflows. Still,
when you're ready to add workflow TIBET is ready to support you.

### Grid Components

Each TIBET Client or TIBET Server node in the Grid has two key components:

- an Event "Tap", responsible for event capture, and
- an Event "Hub" responsible for signal dispatch.

<img src="./images/grid_components.jpg" width="65%" height="65%"/>

As the diagram here shows, for each node in the Grid the node's Tap
handles incoming native events from its container. These may arise due
to user input, system interactions, inbound HTTP calls, etc. The Hub
handles signal distribution both within a single node in the Grid and
between Grid nodes.

By adding an XMPP server such as `ejabberd` to the mix you can support
distribution of events/signals between various nodes in the Grid, both
clients and servers.

# The Event Tap

The Event Tap is a layer of logic designed to hook TIBET into each
container's event ecosystem. The Tap ensures any native operation which
triggers events transmits those events to the container's Event Hub
_without requiring explicit registration_.

Since TIBET can run on both client and server there are two versions of the Tap,
a Client Tap and a Server Tap. 

### Tap Components

Regardless of which side of the wire TIBET is running on each Tap has
three standard components:

- Handlers: Preinstalled event handlers which tie TIBET into native
  events,
- API wrappers: Function alternatives which ensure API callbacks are
  captured,
- Prefilters: Debounce, throttle, and other low-level event
  normalization.

<img src="./images/tap_components.jpg" width="45%" height="45%"/>

### The Client Tap

The Client Tap is specific to web browsers. Events of interest in a client
context relate primarily to the UI DOM, but may also include server push events,
hash change events, web worker notifications, and other event notifications.

The goal of the client-side Tap is to avoid cluttering pages or scripts
with event registration boilerplate. To accomplish this the Tap hooks
into the event chain for each Window object you choose to integrate.

To support TIBET's multi-iframe architecture, the client-side Tap is
split between a hook file you include in your UI frame content and
device-specific types which are loaded in the code frame.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all pages render
in a UI canvas, an iframe which is independent of the TIBET code frame. Pages
you want to TIBET-enable must include a tiny hook file whose purpose is to
connect the potentially short-lived JavaScript context of the current page to
the long-lived JavaScript context of the code-frame.

<img src="./images/hook_file.jpg" width="65%" height="65%"/>
 
The hook file logic you load in a TIBET page connects that page's low-level
events to the appropriate device primitives/types in the kernel. Every event for
which an interest has been expressed is automatically tracked by the Tap and
processed. No explicit registration of low-level handlers is necessary.

Note that, by making the hook file optional, TIBET lets you integrate your
application with TIBET on a per-page basis.

##### UI Device Primitives/Types

The TIBET UI kernel or TUK includes a set of primitives and types specific to
client-side user interface devices. In TIBET a UI device is an EventSource
such as a mouse, keyboard, trackpad, pen, or any other source of raw UI events.

When an event of interest is intercepted by the Tap preliminary filtering is
done to see if the event should be passed to the kernel's device logic or
discarded. This prefiltering is based primarily on the event type and container.
For example, resize events, whose firing varies by container, have configurable
throttle and debounce settings to normalize for container-specific variations.

If an event makes it past the raw throttle and debounce prefilter the
event origin, name, and type are normalized and the event is queued with
the Event Hub.

### The Server Tap

On the server, where events are often triggered upon completion of an
asynchronous API call, TIBET provides encapsulating APIs which ensure those
events are passed to the Hub. Events which can be triggered without direct
invocation of an API are hooked in a manner similar to that used in the client.

The best example of the Server Tap in action is the handling of inbound HTTP
calls as described in [TIBET Routing](TIBET-Routing).

Like the client-side Tap, the purpose of the server-side Tap is to ensure than
any activity which triggers an event of interest results in that event finding
its way to the Hub.

# The Event Hub

Events hooked by a client or server-side Event Tap are ultimately queued with
the Event Hub. Signals which are fired directly from your code are also queued
with the Hub's input stream.

In architectural terms the Event Hub provides a boundary layer which isolates
the interactors and entities in your application from the container in which
they are operating.

### Hub Components

Each Event Hub is composed of a simple pipeline of components:

- Event Queue. The input queue for events from all sources, both the Tap
  and TIBET fire() calls. One per Hub.
- Event Streams. Each Hub has one input queue but can expose multiple
  virtual event streams to its internal components.
<br/><br/>
- Event Filters. Optional filtering functions on the event stream. Can
  debounce, throttle, & filter raw events before incurring the overhead
  of translation to a Signal.
<br/><br/>
- SignalProcessor. The component which observes the input signal stream
  and dispatches those signals. Dispatch involves a number of
  cooperating elements throughout TIBET.

Events flow into the Event Streams, are filtered, and ultimately read by the
SignalProcessor which handles matching and dispatching to appropriate handlers.

<img src="./images/hub_components.jpg" width="45%" height="45%"/>

### The Event Queue

Each Hub maintains a single Event Queue, which is essentially an Array
with a few custom accessor methods. Events picked up by the Tap, or
events which are triggered via TIBET's signaling calls such as fire()
are all placed in the Event Queue.

The Event Queue supports an iterator API which allows you to configure
one or more custom iterators on the Queue. As you iterate across the
Queue each iterator maintains an Array of the objects which it has
returned. These arrays are essentially what we refer to as Event Streams.

### Event Streams

In TIBET an event stream is a simple abstraction on an Array containing
event objects.

While there's only one raw input stream per Hub there are a conceptually
unlimited number of filtered event streams emerging from the Event Queue
iterators. For example, you can think of all mouse events as forming a
MouseEvent input stream, or all keyboard events as forming a KeyboardEvent
input stream.

### Event Filters

An EventFilter is a smart iterator, one that skips objects it isn't interested
in.

You can place an Event Filter on either the Event Queue (thereby creating a
new Event Stream) or on an Event Stream itself, further filtering the objects
returned from that Stream.

##### Zero-interest Filtering

A key Event Queue filter in the filtering pipeline is the zero-interest filter.
This filter boosts performance by skipping events for which no handler
registrations exist. If a mouse clicks in the browser but nobody's listening it
never happened :).

The matching logic used by the zero-interest filter is based on signal
name, origin, and state which are sufficient to filter handlers by name.
See [TIBET Signaling](TIBET-Signaling) for specifics on this filtering.

# The Signal Processor (SP)

The final component in each Event Hub is the Signal Processor (SP). The
SP is responsible for matching events with handlers and invoking any
handlers that are appropriate. It performs this task any time it is
notified events have been queued. 

Events are matched with handlers using a combination of data sources and
components.

<img src="./images/signal_processor.jpg" height="80%" width="80%" />

##### Data Sources:

- Event Interests. Metadata about available handlers in the system.
  Unlike other frameworks, TIBET interests are managed through
  reflection rather than direct subscription APIs.
<br/><br/>
- Event Policies. Strategy pattern functionality which lets different
  events use different lookup and dispatch models. Controller, DOM,
  Inheritance, and Exception policies are built-in examples.
<br/><br/>
- Application State. Handlers are active (hence invocable) only when
  they match the current application state or are stateless. TIBET's
  kernel includes signal-driven state machine support to enable this.

##### Components:

- The Dispatcher. Performs handler lookup and dispatch using methods on
  the specific event/Signal type and its related policy object(s).

In some sense the Dispatcher is the only active component in the SP. The
event interests, policies, and states are resources which the Dispatcher
relies upon to help it do intelligent matching and handler invocation.

<a id="interests" href="#"></a>
### Event Interests

Historically TIBET Signal observation was explicit via observe() and ignore()
methods available on every object. As of TIBET 5.0 explicit observation is
unneccesary and considered harmful. Large-scale applications using explicit
observation patterns have proven to inevitably become hard to maintain.

Observe is implicit and happens any time you define a method whose name
matches TIBET's handler convention. For example, to respond to a Click event
you simply implement an onClick method in the target's responder chain (more on
this shortly).

Ignore is implicit and happens any time you remove a method whose name
matches TIBET's handler naming convention OR the combination of application and
handler state indicates it should be ignored for this invocation cycle.

Reflection provides the means to view either the entire set of interests
or any subset of interests which might be relevant. The `addHandler` and
`removeHandler` methods effectively maintain TIBET's event interest map.

<a id="policies" href="#"></a>
### Event Policies

TIBET signaling isn't specific to UI events, and hence, isn't limited to a 
DOM-centric approach. TIBET signaling also doesn't require inheritance from a
specific type as is the case in many other frameworks.

Every object can serve as an event origin, regardless of type. In fact, you
don't even need an object to serve as a signal origin. You can signal in TIBET
using nothing but a string; no DOM element, emitter, or event supertype needed:

    'MyCoolSignal'.fire();

As mentioned in [Event Interests](#interests), creation of an 'onMyCoolSignal'
method implicitly observes MyCoolSignal events. Assuming such a handler exists
our MyCoolSignal will find its way to the Event Dispatcher.

The question is, which handlers should be invoked for a specific fire() call?
The answer lies in how the particular signal's responder chain is computed.

##### Responder Chains

A responder chain is a list of objects which are appropriate observers for a
signal. To use a familiar example from the DOM, the responder chain for
a mouse click is the containment hierarchy for the target element. So a
button contained in a form, contained in a div, contained in the body
would have a responder chain of button -> form -> div -> body -> document.

Responder-chain construction in TIBET is policy-driven, where policy is our
concrete term for Strategy pattern use. Policies are chosen by looking at the
signal type, signal origin (target or srcElement in the DOM world), and
signaling context.

There are a number of common policies in TIBET signaling:

- *DOM* - Uses DOM Level 2 semantics (DOM containment) to define the responder
  chain. The origin is the target/srcElement. Typical for low-level UI events.
  Unifies inconsistent capture and bubble semantics across all browsers.
<br/><br/>
- *Controller* - A controller-centric form of UI containment responder lookup.
  The responder chain is built of controllers, not DOM elements. This includes
  widget, page (aka url), and application controller instances.
<br/><br/>
- *Inheritance* - Uses the inheritance chain, not containment for response.
  Often used when signaling outside of the DOM. For example, an LnameChange
  event would typically use inheritance dispatch so that, if no handlers are
  found, lookup would continue through AspectChange, Change and so on.
<br/><br/>
- *Exception* - Use inheritance, but with error-handling-specific propagation
  logic. For example, a FileReadException isa FileIOException isa IOException
  isa Exception but lookup stops as soon as the exception is handled.

##### Responder vs. Dispatch Policies

The Exception policy above highlights a distinction that's important to be aware
of.

In TIBET there are two distinct types of event policies: responder and dispatch.
Responder policies are concerned with responder-chain computation.
Dispatch policies are concerned with propagation and default processing
once a responder has been found. More on that in just a moment.

<a id="states" href="#"></a>
### Event States

As mentioned in [Event Policies](#policies), handler lookup is driven by
origin, event type, and responder policy. Final invocation however, is
gated by dispatch policies as well as application state.

A common problem in large applications is that certain handlers should only be
active when the application is in a particular state. For example, when the Help
panel is open the application may respond differently to mouse clicks on UI
elements since the goal in the help state is to provide help on the control,
not activate the control.

TIBET provides a shared state management subsystem which any object can use to
help define what the current application or component state is. This state
information is used to filter handlers by state. Each handler can be
associated with one or more states and will only be invoked when the
states match.

By providing a state-driven means of gating handler invocation TIBET keeps you
from clouding event handler logic with state-checking logic, a practice which
can lead to very difficult-to-maintain code.

# The Dispatcher

The Event Dispatcher is the true signal processor, taking in events and
using their origin, type, state, and other contextual data to compute
responder chains and match the event with appropriate handlers.

The computation of responder chains and the matching and invocation of
handlers are driven by a combination of responder and dispatch policies,
functions whose role is to support configurable signal processing.

### Responder Policies

As mentioned earlier, a responder policy computes which objects make up the
responder chain for a particular event.

The two most common responder policies for UI events are DOM and
Controller. These use DOM containment and controller hierarchy
respectively to determine the set of objects whose handlers can
potentially be invoked for an event.

When you use widgets as opposed to raw markup the controller hierarchy
is a more relevant and efficient responder chain than the DOM chain. As
a result the default responder policy for UI events for widgets is
Controller, not DOM.

In many cases responder policies leverage a high-level form of
late-binding. Depending on the responder policy as each responder is
found and activated it may be queried for the next responder. In
effect, the policy only locates the first responder. From that point
forward the responders are part of the process themselves.

### Dispatch Policies

A dispatch policy determines how the actual dispatch process for a signal will
occur. Specific concerns here focus largely on signal propagation and default
processing. The dispatch policy can also impact pre and post-processing hooks.

An example of a unique dispatch policy is TIBET's Exception dispatch policy.

The Exception dispatch policy will stop traversing the potential responder chain
as soon as any handler is invoked i.e as soon as the signal/exception is
handled. If no handler is found which fully handles the exception then the
final step in the Exception policy is to throw a native JavaScript exception. Up
until that point the error can be handled and execution could potentially
continue. Only when an error has no viable handlers does TIBET trigger `throw`.

### Signal Instances

For most native events the components of the Signal Processor, including the
Dispatcher, work with low-level Event objects until the first matching
handler is going to be invoked. At that moment the low-level Event object is
wrapped in a Signal instance of the appropriate type and the Signal instance is
passed to the handler. This lazy approach minimizes signal-related object
creation. Signal types further optimize by often using singleton instances.

Once a Signal instance has been created the dispatch process leverages
methods on that instance. As a result a lot of type-specific
customization is possible, including being able to define before and
after hooks for specific types.

# Next Steps...

There's a lot more to signaling in TIBET but at this point we've covered the key
components and design of the Grid itself. Each node in the Grid is a
potentially unique XMPP endpoint containing an Event Tap and an Event Hub. Those
two components provide the infrastructure necessary to meet the primary goals of
the Grid.

For more details of handler registration, policy operation, and a host of other
signaling-related topics check out [TIBET Signaling](TIBET-Signaling).

To learn about TIBET's handling of URL requests and how it leverages the Grid
and signaling infrastructure see [TIBET Routing](TIBET-Routing).

