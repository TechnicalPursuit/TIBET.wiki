# Overview

The TIBET Event Grid (TEG) is a powerful event-centric layer of functionality
build on top of the TCK. The goals of the TEG are to focus development around
event handling and to put convention ahead of configuration in event processing.

The TEG or "grid" simplifies development in part by eliminating the concept of
routing per-se and creating a unified event management and dispatch mechanism
which all nodes in the grid share.

### Grid Nodes

The grid's "nodes" are any TIBET-enabled containers which are currently visible.

The core of the grid is found on the server and is provided by hook.io, a highly
scalable event hub in its own right. Server-side nodes which have active TIBET
clients make those clients part of the grid indirectly through their Event Hubs.

Within each client or server node in the grid there are two key elements:

    + --------------- +   The EventTap hooks native events and handles them.
    |    Event Tap    |   - tap handlers simply forward to the Hub so all
    + --------------- +   event handling is unified via TIBET components.

    + --------------- +   The EventHub is the router for all TIBET signals.
    |    Event Hub    |   Handler lookup is convention/reflection driven so
    + --------------- +   there is no explicit subscription overhead.

# The Event Tap

The Event Tap is a container-specific layer of logic designed to hook TIBET
into each container's event ecosystem.

The goal of the Tap is to ensure that any operation you perform which involves
events will transmit those events to the container's Event Hub input stream.

### The Client Tap

In the client the Tap is split between a "hook file" and device primitives in
the UI kernel.

    + --------------- +   Optional script file loaded in TIBET-enabled pages.
    |    Hook File    |   Hooks all events at the document level and forwards
    + --------------- +   them to the appropriate portions of the UI Kernel.

    + --------------- +   Primitives and types for Mouse, Keyboard, etc.
    |   Device Types  |   Responds to low-level events by normalizing them 
    + --------------- +   and ensuring they find their way to the Event Hub.

##### The Hook File

TIBET's architecture leverages a multi-iframe design in which all UI pages
render independently from the core TIBET "code frame". As a result, each page
loaded in the client has the option of being a TIBET page or not.

The "hook file" is a lightweight JavaScript file included in any page vended to
a TIBET client which desires to connect to TIBET. By making the hook file
optional TIBET lets you integrate TIBET incrementally on a per-page basis.

##### UI Device Primitives

The TIBET UI kernel or TUK includes a set of primitives and types specific to
user interface devices. In TIBET terminology a "device" is an event-generator
such as a mouse, keyboard, trackpad, pen, or any other source of UI events.

The optional hook file logic you load in a TIBET page connects that page's
low-level events to the appropriate device primitives/types in the UI kernel.

Once a device type is notified of a specific low-level event it can make any
adjustments to that event to "normalize" it for container differences and then
queue it with the Event Hub by writing it to the Hub's event input stream.

### The Server Tap

Since Node.js has a number of APIs which can generate events, the server event
TAP is a more "virtual" concept on the server than in the client. Still, the
ultimate result of the TAP concept on the server is the same -- all low-level
events which your activity could produce through it's use of Node.js APIs are
normalized and queued with the Event Hub.

Unlike the client, there's no need for a "hook file" on the server. All event
capture is managed via APIs you can optionally choose to leverage when you want
to normalized these events and channel them into TIBET's Event Hub.

# The Event Hub

Normalized events are managed by the Event Hub, a TIBET component whose goal is
to unify event processing across all nodes in the grid. By unifying how events
are managed, and how code is written and organized to process them, the Hub is a
key player in making TIBET more maintainable and flexible. Moving a component
from client to server or vice versa is far easier when event handling is event
handling, regardless of where the code might be executing.

Within each container the Event Hub has several key components:

    + --------------- +   Input "queue" for events coming from the Tap. Each
    | Event Stream(s) |   hub has a single input stream but exposes multiple
    + --------------- +   virtual event streams to its internal components.

    + --------------- +   Optional filtering functions on the event stream(s).
    |  Event Filters  |   Can debounce, throttle, & filter raw events before
    + --------------- +   incurring the overhead of translation to a Signal.

    + --------------- +   A component whose job is to convert raw events which
    | EventTranslator |   make it past any filters into Signals. TIBET signals
    + --------------- +   are queued by writing them to an input signal stream.

    + --------------- +   The component which observes the input signal stream 
    | SignalProcessor |   and dispatches those signals. Dispatch involves a 
    + --------------- +   number of cooperating elements throughout TIBET.

### Event Stream(s)

In TIBET an event stream is a simple abstraction on an Array containing event
objects. The primary purpose of this abstraction and the related Type which
provides it, is to give TIBET a single location for managing event processing.

Note that while there's only one true input stream, which at some point contains
every event, there are a conceptually unlimited number of virtual event streams
emerging from the Event Filter subsystem. For example, you can think of all
mouse events as forming an input event stream for the MouseEvent type, or
all keyboard events as forming an input event stream for the KeyboardEvent type.

### Event Filter(s)

Event filters serve a key purpose in TIBET, namely that of determining which
events make it out of the raw event input stream and into the Event Translator.

A common example of filtering would be resize events from the user interface.
Depending on the container in question these events can often come with such
rapidity that it can overwhelm the system. By throttling these events before we
attempt to turn them into TIBET signals we dramatically increase performance.

Event filters can be placed on any event stream, concrete or virtual, but they
are specific to event streams, not Signal streams.

##### In The DOM

DOM-based event handling in TIBET leverages the Event Tap to handle low-level
event processing. But for performance reasons we don't want to queue everything
-- we want to filter all events by default.

Via XML Events, a tag can choose to add an ev:event="{name}" attribute signifing
that events of type {name} should be passed through the default event filter.

The ev: attributes work with low-level events such as Click. Unfortunately, this
"single event type" approach for all clicks, or all mouse move events, or all
keyboard presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like "HelpClick" not Click.

TIBET addresses the question of "semantic events" via its "on:" namespace.
When an on:{event} attribute is used the value of the attribute is the new
signal name. 

Use of an on: automatically implies the event will route, in other words it
implies a document-level ev:event="{event}" for whatever value was in the
on:{event}="{value}" which lets those events pass through the filter.

For example, the following markup tells TIBET you want to allow click events
from the Help button to pass through the event filter as HelpClick events.

    <button id="Help" on:click="HelpClick">Help</button>

By implementing an onHelpClick method on any object in the responder chain
(defined shortly) you can process that event, without registration overhead.

### The Event Translator

The Event Translator is a subtype of SignalGenerator where the trigger for
generating a signal is a native event in the translator's input event queue
For comparison, other SignalGenerators are time driven, state-machine driven, or
driven by other criteria.

Each EventTranslator processes an event stream in conjunction with the various
Signal types to convert low-level events into TIBET signals, the only thing
which the rest of TIBET's event processing infrastructure understands.

### The Signal Processor

The final component of each Event Hub is the Signal Processor. This component
makes use of a number of sub-components and helpers within TIBET to make signal
handling more efficient and maintainable.

Key components of the Signal Processor include:

    + --------------- +   Metadata about available handlers in the system.
    | Event Interests |   Unlike other systems, TIBET interests are managed
    + --------------- +   through TIBET's method definition/destruction APIs.

    + --------------- +   "Strategy" pattern functionality which lets different
    |  Event Policies |   events leverage different lookup and dispatch models.
    + --------------- +   - "Responder", "DOM", "Inheritance", "Exception", etc.

    + --------------- +   State-machine driven handler activation. Handlers
    |   Event States  |   are active (hence invocable) only when they match
    + --------------- +   the current application state.

    + --------------- +   Performs handler lookup and dispatch using methods
    |  Event Router   |   on the specific Signal type and its related policy
    + --------------- +   object(s).

<a id="interests" href="#"></a>
##### Event Interests

Historically TIBET Signal observation was explicit via observe() and
ignore(). As of TIBET 5.0 neither of these methods exist.

Observe is now implicit, and happens any time you define a method whose name
begins with 'on' followed by an Uppercase letter.

Ignore is now implicit, and happens any time you undefine a method whose name
begins with 'on' followed by an Uppercase letter.

In both scenarios you can provide a set of states during which the handler is
either active or inactive. A handler will only be invoked when it is active, and
when the handler is found as part of the handler lookup process.

<a id="policies" href="#"></a>
##### Event Policies

TIBET signaling isn't specific to UI events, and hence, isn't compatible with
DOM-centric thinking. You can signal in TIBET using nothing but a string (no DOM
element or specific "emitter" or "event" supertype necessary): 

    "MyCoolSignal".fire();

As mentioned in [Event Interests](#interests), any definition of an
'onMyCoolSignal' method is an implicit observation of that signal. The question
is, which implementations should be invoked for a specific fire() call?

To help answer that question TIBET handler lookup is "policy-driven", where
"policy" is our concrete term for using the Strategy pattern during handler
lookup. Policies are applied by looking at the signal type and the signal
"origin" (think 'target' or 'srcElement' from the DOM world).

There are a number of common TIBET policies used depending on signal type:

- DOM Firing - Use DOM Level 2 semantics (DOM containment) to search for
  handlers. The origin is the target/srcElement. Typical for low-level UI
  events but often superceded by "Responder" firing.
- Responder - A more "controller-centric" form of containment-driven handler
  lookup. The search chain is built of controllers, not DOM elements. This
  chain includes widget, page (aka url), and application controllers.
- Inheritance - Uses the inheritance chain, not containment chain to search.
  Often used when signaling outside of the DOM. For example, a "LastNameChange"
  event would typically use inheritance firing so that, if no handlers are
  found, the search would continue for "StateChange" handlers and so on.
- Exception - Use inheritance, but with error-handling specific stop propagation
  logic. For example, a FileReadException isa FileIOException isa IOException
  isa Exception...but search should stop as soon as any handler is invoked.

<a id="states" href="#"></a>
##### Event States

As mentioned in [Event Policies](#policies), Signal handler lookup is driven by
a combination of origin and event type. Invocation however, is gated by at least
one additional criteria: state.

A common problem in large applications is that certain handlers should only be
active when the application is in a particular state. For example, when the Help
panel is open the application may respond diffently to mouse clicks on elements
of UI since the goal in the "help state" is to provide help on the control, not
activate the control.

TIBET provides a common state management subsystem which any object can use to
help define when certain handlers are active. Each handler can be associated
with one or more states and it will only be invoked when the states match.

By providing a state-driven means of gating handler invocation TIBET keeps you
from writing handlers which embed state checking logic, which can lead to very
difficult-to-maintain code.

##### Event Router

The Event Router leverages the metadata in the event interest map, the current
application state, and the various event policies to find and invoke the right
handlers for the current Signal instance.

Part of the router's effort involves leveraging strict naming conventions.

Prior versions of TIBET, and most current frameworks, use explicit registration
APIs. Over time we found this practice inevitably leads to "handler hell".
Event handlers you can register from anywhere do, in fact, get registered
from anywhere. Ultimately you end up with handlers everywhere and no clear sense
of how the system works or where key handlers might reside in your codebase. 

In TIBET the combination of signal origin, signal type, and state combine to
give the router keys into the interest map. Matching handlers are invoked while
adhering to the propagation and default handling policies currently in effect.

# LocationRequest

Location changes are a specific example of how TIBET uses event handling to
eliminate routing in a traditional sense. It's also a good example of the
power of events to normalize logic across the wire so that code is more
transportable and maintainable.

### Client-side Location Requests

In the client LocationRequest events are triggered via an onhashchange hook
provided by the Event Tap. A LocationRequest is also fired from the go2()
function, often associated with link elements during tag processing as in:

    <a href="T.go2(...)"></a>

No explicit routing is necessary. This is accomplished by applying a universal
pattern to the location hash. The built-in patterns use non-alpha characters as
separators, split the hash, and then camelCase the resulting parts to construct
an implied "target" aka "origin" for the event.

http://foo.corp.com/index.html#help             => "Help"
http://foo.corp.com/index.html#admin.refund     => "AdminRefund"
http://foo.corp.com/index.html#admin:refund     => "AdminRefund"
http://foo.corp.com/index.html#admin-refund     => "AdminRefund"
http://foo.corp.com/index.html#admin[refund]    => "AdminRefund"

Event parameters (aka payload data) are provided by adding ? behind the fragment
specifier, as if building a standard set of server parameters.

http://foo.corp.com/index.html#help?t=foo       => "Help" params: {t: 'foo'}

Once an event has been constructed the system then follows normal Event Hub
semantics to locate a suitable handler. 

### Server-side Location Requests

On the server you can think of every incoming HTTP request as being a request
for a "new location" by the requesting client. By asking for a new page the
client is explicitly asking for a new location.

When a URL arrives at the server TIBET parses the URL using the same logic it
uses in the client, albeit without the need to split off the fragment (since
fragment content is never passed to a server).

http://foo.corp.com/help             => "Help"
http://foo.corp.com/admin/refund     => "AdminRefund"
http://foo.corp.com/admin[refund]    => "AdminRefund"

Event parameters (aka payload data) are provided by adding ? and the parameters.

http://foo.corp.com/help?t=foo       => "Help" params: {t: 'foo'}

Once an event has been constructed the system then follows normal Event Hub
semantics to locate a suitable handler. 

