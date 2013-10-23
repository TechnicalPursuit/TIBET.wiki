The TIBET Grid (Grid) is a powerful event-centric layer of functionality
woven into every layer of the [TIBET Kernel](The-TIBET-Kernel).

The goals of the Grid are:

- To focus your application development around event handling, 
- To put convention before configuration in organizing handler logic, and
- Support workflow-driven application models through event distribution.

The Grid streamlines development in part by unifying the concept of routing
with a standard event handler lookup/dispatch mechanism. Thanks to the Grid
you rarely need to define a route or subscribe to an event of interest; add
an event handler conforming to the naming convention and TIBET will call it.

Event handlers you can register from anywhere do, in fact, get registered from
anywhere. In a large application you eventually end up with handlers everywhere
and no clear sense of how the system works or where key handlers might reside.

A key difference between TIBET and other frameworks is that in TIBET the API
for adding event handlers is an API for adding methods. Controller types and
their methods are the central focus for handler execution. By enforcing this
approach TIBET ensures your code remains organized to maximize the separation 
of concerns for MVC layers and minimize limits on reuse.

By making explicit observation impossible TIBET forces you to organize and name
your handler code so your applications are maintainable regardless of scale.

### Grid Nodes

We call it "the Grid" but a grid of what? What are the individual nodes
and how do we distinguish one from the other? The answer lies in XMPP, the
technology behind Google Hangouts, HipChat, and a number of other tools.

Every object in a TIBET context has a unique ID which can be expressed via URL.
These TIBET URLs optionally include a JabberID (JID), an XMPP identifier which
uniquely represents that endpoint to an XMPP server. Why XMPP? Because it's an
open, scalable, markup-driven, event bus. That makes XMPP a perfect transport
protocol to use for signal distribution in an XML-friendly framework like TIBET.

If you're running a server other than the TIBET server you can leverage a
separate XMPP server such as ejabberd to provide your XMPP services. If you're
using a TIBET server and simply want to route signals between clients you can
avoid running a separate XMPP server. The TIBET server is not a full XMPP
server but it is smart enough to route events between JID-identified clients.

You don't need to consider JIDs or XMPP if your application has no need to
route events across node boundaries. Your TIBET clients will work just fine.
But if you want to enable workflow between end users, say an employee and a
manager, or an employee and an HR rep, interal travel agent, or other party,
you can use TIBET's Grid to trigger those workflows across one or more client
devices without plugins of any kind using a single, consistent event API.

### Grid Components

Each TIBET Client or TIBET Server endpoint in the Grid has two key components:

    + --------------- +   The Event Tap hooks native events and forwards them
    |    Event Tap    |   to the Event Hub. The Tap performs pre-filtering
    + --------------- +   of unwanted events to avoid flooding the Event Hub.

    + --------------- +   The Event Hub is the nexus for all TIBET signals.
    |    Event Hub    |   Handler matching is primarily convention/reflection
    + --------------- +   driven to avoid explicit subscription overhead.

# The Event Tap

The Event Tap is a container-specific layer of logic designed to hook TIBET
into each container's event ecosystem. The goal of the Tap is to ensure
any native container operation which triggers events of interest transmits those
events to the container's Event Hub _without requiring explicit registration_.

Since TIBET can run on both client and server there are two versions of the Tap,
a Client Tap and a Server Tap. 

### The Client Tap

The Client Tap is specific to web browsers. Events of interest in a client
context relate primarily to the UI DOM, but may also include server push events,
hash change events, web worker notifications, and other event notifications.

The goal of the client-side Tap is to avoid cluttering pages or script files
with random event registration boilerplate. To accomplish this the Tap hooks
into the event chain for each Window object in your application, at least, those
you signify should be part of your event grid.

The client-side Tap is split between a hook file and device-specific types.

    + --------------- +   An optional script loaded in TIBET-enabled pages.
    |    Hook File    |   Hooks all events at the document level and forwards
    + --------------- +   them to the appropriate primitives/device types.

    + --------------- +   Primitives and types for Mouse, Keyboard, etc.
    |   Device Types  |   Responds to raw events by throttling, debouncing,
    + --------------- +   partially-normalizing, and queuing with the Hub.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all pages render
in a UI canvas, an iframe which is independent of the TIBET code frame. Pages
you want to TIBET-enable must include a tiny hook file whose purpose is to
connect the potentially short-lived JavaScript context of the current page to
the long-lived JavaScript context of the code-frame.

    +-----------------------------+
     \                             \
      \                             \
    +--\                             \
     \  \                             \
      \  \                             \
       \  \                             \ < - - - - - - - - +
        \  \                             \                  |
         \  \   ui frame (100% x 100%)    \                 | hook file
          \  +-----------------------------+                | connection
           \                             \                  |
            \  code frame (kernel + app)  \ < - - - - - - - +
             +-----------------------------+
 
The hook file logic you load in a TIBET page connects that page's low-level
events to the appropriate device primitives/types in the kernel. Every event for
which an interest has been expressed is automatically tracked by the Tap and
processed. No explicit registration of low-level handlers is necessary.

Note that, by making the hook file optional, TIBET lets you integrate your
application with TIBET on a per-page basis. This means you can TIBET-enable
subsets of your applications. If you have pre-existing applications you can
transition them to TIBET one page at a time provided you update your index.html
to load the initial TIBET framing and kernel components.

##### UI Device Primitives/Types

The TIBET UI kernel or TUK includes a set of primitives and types specific to
client-side user interface devices. In TIBET a UI device is an EventSource
such as a mouse, keyboard, trackpad, pen, or any other source of raw UI events.

When an event of interest is intercepted by the Tap preliminary filtering is
done to see if the event should be passed to the kernel's device logic or
discarded. This prefiltering is based primarily on the event type and container.
For example, resize events, whose firing varies by container, have configurable
throttle and debounce settings to normalize for container-specific variations.

If an event makes it past the raw throttle and debounce filter the event origin,
name, and type are normalized and the event is queued with the Event Hub.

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

By unifying how events are managed the Hub is a key player in making TIBET more
maintainable and flexible. Moving a component from client to server or vice
versa is far easier when it's all just event handling, regardless of where code
might be executing.

### Hub Components

Each Event Hub is composed of a kind of "pipeline" of components:

    + --------------- +   Input queue for events coming from the Tap. Each
    |  Event Streams  |   Hub has one input stream but can expose multiple
    + --------------- +   virtual event streams to its internal components.

    + --------------- +   Optional filtering functions on the event stream.
    |  Event Filters  |   Can debounce, throttle, & filter raw events before
    + --------------- +   incurring the overhead of translation to a Signal.

    + --------------- +   The component which observes the input signal stream 
    | SignalProcessor |   and dispatches those signals. Dispatch involves a 
    + --------------- +   number of cooperating elements throughout TIBET.

Events flow into the Event Streams, are filtered, and ultimately read by the
SignalProcessor which handles matching and dispatching to apprpriate handlers.

### Event Streams

In TIBET an event stream is a simple abstraction on an Array containing event
objects. The primary purpose of this abstraction, and the related Type which
provides it, is to give TIBET a single location for managing event processing.

While there's only one true input stream per Hub there are a conceptually
unlimited number of virtual event streams emerging from the Event Filter
subsystem. For example, you can think of all mouse events as forming a
MouseEvent input stream, or all keyboard events as forming a KeyboardEvent input
stream. These virtual event streams are really just the result set you'd see if
you applied an EventFilter to the input stream that filtered by type.

### Event Filters

Hub event filters serve a key purpose in TIBET, namely that of determining
which events make it out of the Event Stream and into the Signal Processor (SP).

An EventFilter is, in essence, just a smart iterator, one that knows how to skip
objects in the stream it isn't interested in. Reading from the iterator makes it
appear that there are multiple streams, but there's no underlying overhead used
creating, copying, or moving objects between arrays. There's only one array.

##### Zero-interest Filtering

A key pre-filter in the filtering pipeline is the zero-interest filter whose
purpose is to boost performance by skipping events for which no event handler
registrations exist. If a mouse clicks in the browser but nobody's listening,
well, it might as well have never happened :).

The matching logic used by the zero-interest filter is based purely on signal
name, origin, and state which are sufficient to filter handlers by name. 

If potential handlers are found during the zero-interest filter's search they're
cached to minimize redundant filtering overhead and the event is passed to the
Signal Processor. 

Note that passing an event to the Signal Processor still does not guarantee that
it will become a Signal instance which will fire. Making that determination is
a function of the Signal Processor itself.

### The Signal Processor (SP)

The final component in each Event Hub is the Signal Processor (SP). The SP
is responsible for matching events with handlers and invoking any matched
handlers that are appropriate. It performs this task any time it is notified
that events have been queued with the Event Hub.

Events are matched with handlers using a combination of data sources and
components: 

    + --------------- +   Metadata about available handlers in the system.
    | Event Interests |   Unlike other frameworks, TIBET interests are managed
    + --------------- +   through reflection rather than direct subscription. 

    + --------------- +   Strategy pattern functionality which lets different
    |  Event Policies |   events use different lookup and dispatch models i.e.:
    + --------------- +   Controller, DOM, Inheritance, & Exception.

    + --------------- +   Signal-driven state-machine functionality. Handlers
    |   Event States  |   are active (hence invocable) only when they match
    + --------------- +   the current application state or are stateless.

    + --------------- +   Performs handler lookup and dispatch using methods
    |   Dispatcher    |   on the specific event/Signal type and its related
    + --------------- +   policy object(s).

In some ways only the Dispatcher is an active player in the SignalProcessor. The
interests, policies, and states are resources which the Dispatcher relies upon
to help it do intelligent matching and invocation of signal handlers.

<a id="interests" href="#"></a>
##### Event Interests

Historically TIBET Signal observation was explicit via observe() and ignore()
methods available on every object. As of TIBET 5.0 explicit observation is
unneccesary and considered harmful. Large-scale applications using explicit
observation patterns have proven to inevitably become hard to maintain.

Observe is implicit and happens any time you define a method whose name
matches TIBET's handler convention. For example, to respond to a Click event
simply implement an onClick method in the target's responder chain (more on
this shortly). TIBET will handle the rest.

Ignore is implicit and happens any time you remove a method whose name
matches TIBET's handler naming convention OR the combination of application and
handler state indicates it should be ignored for this invocation cycle.

Reflection provides the means to view either the entire set of interests or any
subset of interests which might be relevant. The resulting "interest map"
may be cached for performance in either centralized or distributed form.
Different components such as the Tap and Dispatcher may cache different slices
of the interest map to optimize their performance. These caches are cleared any
time `addHandler` or `removeHandler` are invoked.

<a id="policies" href="#"></a>
##### Event Policies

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

A responder chain is a list of objects which are appropriate observers for a
particular signal. To use a familiar example from the DOM, the responder chain
for a mouse click is effectively the containment hierarchy for the target
element. So a button contained in a form, contained in a div, contained in the
body would have a responder chain of button -> form -> div -> body -> document.

Responder-chain construction in TIBET is policy-driven, where policy is our
concrete term for Strategy pattern use. Policies are applied by looking at the
signal type, signal origin (target or srcElement from the DOM world), and
signaling context to determine which computation function(s) to utilize.

There are a number of common policies in TIBET signaling:

- DOM - Uses DOM Level 2 semantics (DOM containment) to define the responder
  chain. The origin is the target/srcElement. Typical for low-level UI events.
  Unifies inconsistent capture and bubble semantics across all browsers.
- Controller - A controller-centric form of UI containment responder lookup.
  The responder chain is built of controllers, not DOM elements. This includes
  widget, page (aka url), and application controller instances.
- Inheritance - Uses the inheritance chain, not containment chain for response.
  Often used when signaling outside of the DOM. For example, a LastNameChange
  event would typically use inheritance firing so that, if no handlers are
  found, lookup would continue through ValueChange, StateChange and so on.
- Exception - Use inheritance, but with error-handling-specific propagation
  logic. For example, a FileReadException isa FileIOException isa IOException
  isa Exception...but lookup should stop as soon as any handler is invoked.
  Just as in Java, Ruby, et. al. the most-specialized subtype handler is invoked
  to handle exceptions.

The Exception example above blurs a distinction that's important to be aware of.

In TIBET there are really two distinct types of event policies: lookup policies
and firing policies. Lookup policies are concerned with responder-chain
computation. Firing policies are concerned with propagation and default
processing once a responder has been found. More on that in just a moment.

<a id="states" href="#"></a>
##### Event States

As mentioned in [Event Policies](#policies), handler lookup is driven by a
combination of origin, event type, and lookup policy. Final invocation however,
is gated by firing policies as well as application and handler state.

A common problem in large applications is that certain handlers should only be
active when the application is in a particular state. For example, when the Help
panel is open the application may respond differently to mouse clicks on UI
elements since the goal in the help state is to provide help on the control,
not activate the control.

TIBET provides a shared state management subsystem which any object can use to
help define what the current application or component state is. This state
information can also be used to define when certain handlers are active. Each
handler can be associated with one or more states and it will only be invoked
when the states match.

By providing a state-driven means of gating handler invocation TIBET keeps you
from clouding event handler logic with state-checking logic, a practice which
can lead to very difficult-to-maintain code.

##### Event Dispatcher

The component making use of the interests, policies, and states to actually
process events is the The Event Dispatcher. It's the real "signal processor".

Handler naming conventions play a central role in this process since they
determine the content of the interest map.

In TIBET the combination of signal origin, signal type, and state combine to
give the dispatcher keys into the interest map. Matching handlers are invoked
while adhering to the lookup and dispatch policies currently in effect.

Lookup Policies<br/>
...............

As mentioned earlier, a lookup policy determines which objects make up the
responder chain for a particular event.

The two most common lookup policies for UI events are DOM and Controller. These
use DOM containment and "controller hierarchy" respectively to determine the set
of objects whose handlers can potentially be invoked for an event. When you use
widgets as opposed to raw markup the widget controller hierarchy is a much more
relevant and efficient responder chain than the raw DOM chain. As a result the
default lookup policy for UI events for custom tags is Controller, not DOM.

One aspect of the responder chain process that might not be apparent is that 
in many cases it leverages a high-level form of late-binding. Depending on the
lookup policy as each responder is found and activated it may be queried for the
"next responder". In effect, the policy only locates the "first responder".

Using a dynamic "query as we go" approach means the responder chain can be
modified on the fly by logic in the responders themselves. The Controller 
policy leveraged by most custom tag types uses this approach.

Dispatch Policies<br/>
.................

A dispatch policy determines how the actual firing process for a signal will
occur. Specific concerns here focus largely on signal propagation and default
processing. The dispatch policy can also impact pre and post-processing hooks.

An example of a unique dispatch policy is TIBET's Exception firing policy.

The Exception dispatch policy will stop traversing the potential responder chain
as soon as any handler is invoked i.e as soon as the signal/exception is
"handled". If no handler is found which fully handles the exception then the
final step in the Exception policy is to throw a native JavaScript exception. Up
until that point the error can be handled and execution could potentially
continue. Only when an error has no viable handlers does TIBET trigger `throw`.

Signal Instances<br/>
................

For most native events the components of the Signal Processor, including the
Dispatcher, work with low-level Event objects until the first matching
handler is going to be invoked. At that moment the low-level Event object is
wrapped in a Signal instance of the appropriate type and the Signal instance is
passed to the handler. This lazy approach minimizes signal-related object
creation. Signal types further optimize by often using singleton instances.

Once a Signal instance has been created the firing process leverages methods on
that instance. As a result a lot of type-specific customization is possible,
including being able to define before and after hooks for specific types.

# More...

There's a lot more to signaling in TIBET but at this point we've covered the key
components and design of the Grid itself. Each "node" in the Grid is a
potentially unique XMPP endpoint containing an Event Tap and an Event Hub. Those
two components provide the infrastructure necessary to meet the primary goals of
the Grid.

For more details of handler registration, policy operation, and a host of other
signaling-related topics check out [TIBET Signaling](TIBET-Signaling).

To learn about TIBET's handling of URL requests and how it leverages the Grid
and signaling infrastructure see [TIBET Routing](TIBET-Routing).

