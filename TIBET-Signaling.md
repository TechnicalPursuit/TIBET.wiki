The three things a web application needs to communicate with most: the user, the
window, and the server, all operate asynchronously.

To unify interactions with these elements while maintaining loose coupling
between application components TIBET relies on an integrated signaling subsystem.

Via TIBET signaling you can trigger application events, respond to UI events,
handle data from a web socket, communicate with a worker thread, `Request`
services from a TIBET `Service`, handle TIBET `Exception` signals, respond to
Route, State, or object change notifications, leverage data binding, and much
more, all using a single approach.

<a name="wins" href="#"></a>
## wins

- Single unified approach to dealing with async interfaces of various types.
- Simple semantic event firing from DOM elements via `on:` attributes.
- Boilerplate-free "responder" signaling with integrated controller stack.
- Change signaling via TIBET `get`, `set`; integrated with [Data Binding](TIBET-Data-Binding).
- Recoverable error handling via TIBET `Exception` signal types.

<a name="tldr" href="#"></a>
## tl;dr

TIBET signaling focuses on finding/invoking handlers for `TP.sig.Signal`
instances.

Explicit handler registrations via `TP.observe` are kept in
`TP.sig.SignalMap.INTERESTS`. Implicit registrations via `defineHandler` are
stored as `handle*` methods.

When a signal triggers via `TP.signal()` or `TP.raise()` a signal-specific
"firing policy" is used to find and invoke handlers. Policies allow different
signal types to dispatch differently, a powerful feature that TIBET leverages
extensively.

#### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

---
<img alt="TIBET Signaling" src="./images/signaling_overview.png"/>
---
<div width="100%" align="center">Signaling Overview</div><br/>

##### Unified Approach

TIBET provides APIs that allow you to register handlers either explicitly
(`TP.observe` - legacy) or implicitly (`defineHandler`). Once registered your
handler will be invoked in response to async notification from the browser based
on extensible firing policies.

##### Semantic DOM Firing

Most DOM events are generic, providing little or no semantic value. TIBET allows
you to change this via `on:` attributes. For example, you can alter a native DOM
click to be a `SaveEmployee` signal as easily as:

```html
<button on:click="SaveEmployee">Save</button>
```

This approach allows you to register handlers for `SaveEmployee` and similar
events rather than dozens of simple "click handlers", improving maintainability
and modularity.

##### Responder Firing

Events transformed via `on:` as well as `ResponderSignal` instances generated
by TIBET use what we call "responder firing". This approach checks a signal's
potential responders (types and controllers), not just the DOM. Responder signal
handlers can be registered once via `defineHandler`. No repetitive observe
boilerplate is needed in these cases.

##### Change Notification

All TIBET types as well as native Array objects can signal `Change` in
response to updates via `set` or other mutators. Observing `Change` is
a central aspect of `MVC` and a central feature of TIBET. Change notification
from URIs/URNs drives [TIBET Data Binding](TIBET-Data-Binding).

##### Recoverable Exceptions

Native `try/catch` logic can be too "final" for many application errors since it
alters the call stack. TIBET's `TP.sig.Exception` is a Signal type used by
`TP.raise()` to signal a potentially recoverable error. Signaling does not
flush the call stack like `try/catch`.

<a name="toc" href="#"></a>
## toc




<a name="signals" href="#"></a>
## Signals

Signals are TIBET's answer to Events in native JavaScript. In TIBET when you
want to notify observers something has happened you trigger a signal. When
a native event has occurred TIBET automatically wraps it in a Signal and
triggers it for you.

All low-level Event-handling in TIBET is ultimately transformed into Signal
handling. All handlers invoked by TIBET take a Signal as their first parameter,
even handlers whose ultimate goal is to process a native Event.

In response to a signal TIBET computes what we call the "responder chain",
the list of objects that should be searched for matching handlers. This list is
checked and any matching handlers are then invoked with the Signal instance as
their parameter.

There are four primary categories of TIBET Signal to be aware of:

- Generic signals
- Event signals
- Responder signals
- Exceptions

#### Generic Signals

In TIBET a generic signal is a signal that doesn't fit into a specific category
such as Event notification, UI signal, or Exception. Generic signals are often
fired as simple strings.

You can trigger a generic signal easily by using a string with the signal name:

```js
"Foo".fire();
```

That's it. Using the `fire()` method on a string converts that string into a
Signal instance with a `signalName` matching the string. The `fire` method then
queues the signal and any matching handlers in the signal's responder chain
will be invoked.

For generic signals TIBET normally includes the current controller stack in the
responder chain, meaning you can see generic signaling in action by
defining a handler for your application instance (always at the top of the
stack) and then triggering the signal.

```js
//  Assume a 'hello' app with default application type...
APP.hello.Application.Inst.defineHandler('Foo', function(signal) {
    alert('Foo!');
});

//  Trigger the signal and we should see an alert();
"Foo".fire();
```

If your signal needs custom behavior or needs to inherit from a specific
`Signal` supertype you can use `defineSubtype()` to create a specific signal
type, then `fire` from that:

```js
//  Define a handler to help us see when the signal is handled.
APP.hello.Application.Inst.defineHandler('FancySignal', function(signal) {
    alert('Fancy!');
});

//  Create a new signal subtype and fire an instance of that via the type:
TP.sig.Signal.defineSubtype('FancySignal');
TP.sig.FancySignal.fire();
```

If you need to define a specific payload or other instance data you can
`construct` the signal instance first, then `fire` it:

```js
//  Assume we have the FancySignal type from the prior example:
var sig = TP.sig.FancySignal.construct(TP.hc('foo', 'bar'));
sig.fire();
```

This simple set of examples shows how easily you can define a signal handler and
trigger it via the `fire` API on strings, signal types, and signal instances.

#### Event Signals

Event signals are the subset of TIBET `Signal` types which wrap native `Event`
instances. There's an event-specific subtype for each Event type and the methods
on these signal types ensure cross-container Event differences are handled
properly.

You don't normally create and fire an Event signal yourself, they're created by
the signaling system after the low-level Event is captured by TIBET.

That said, you can create and fire low-level event signals for unit tests
or automation scripts. Doing so will cause a synthetic event to be
constructed and wrapped. Any handlers you've created will be unaware of the
difference.

In the example below we define an observation for a low-level DOM `click`
via TIBET's native event wrapper `DOMClick` and trigger it with x and
y data.

```js
//  NOTE we need to use `observe` for low level events, not `defineHandler`
TP.sys.getApplication().observe(TP.ANY, 'DOMClick', function(signal) {
    console.log('Got a click event: ' + TP.dump(signal.getEvent()));
});

TP.sig.DOMClick.construct(TP.hc('x', 123, 'y', 456)).fire();
```

In response to our `DOMClick` the JavaScript console should print something
like:

```js
Got a click event: TP.core.Hash :: (x => 123, y => 456)
```

Note that for consistency with native DOM event firing all of TIBET's `DOM*`
signals use DOM-centric responder chains. This implies that DOM events do not
inherently incorporate the TIBET controller stack, nor do they leverage TIBET's
`defineHandler` API. You must use `observe()` with a DOM signal to express
interest.

Not all Event signals are DOM signals. Things like worker threads and other
interfaces which use `onmessage` and operate more "globally" may incorporate the
controller stack in their responder chains. When they do you can define
handlers for the resulting signals via `defineHandler` rather than `observe`.

#### Responder Signals

As mentioned in the previous section TIBET maintains consistency with standard
DOM dispatch logic for all `DOM*` signals. Unfortunately, adhering to the DOM
standard limits UI event dispatch in ways that can negatively impact application
development.

For more control and flexibility TIBET triggers what we call responder
signals in addition to DOM signals. These signals include things like
`UIActivate`, `UIDeactivate`, `UIFocus`, `UIBlur`, `UIFocusNext`,
`UIFocusPrevious`, `UIOpen`, `UIClose`, and many others.

The key difference between responder and DOM signals is that responder signals
use a different firing policy. Responder signals are tag-aware, can delegate to
a tag-level controller, and include TIBET's controller stack in their responder
chain. Responder signals also leverage `defineHandler` observations, reducing
boilerplate code.

As a concrete example, our earlier `DOMClick` event could have been observed via
a `UIActivate` handler on a sample 'hello:app' tag using:

```js
//  Assume the 'app' tag for a `hello` project, we can define a handler as:
APP.hello.app.Inst.defineHandler('UIActivate', function(aSignal) {
    console.log('UIActivate');
});
```

With that simple handler definition you can now click into the UI such that the
event reaches the hello:app element and the console will log; it's that easy.

Interactions with TIBET's custom tags are best handled via responder signals and
TIBET automatically triggers most of these in response to standard operations
such as focusing, blurring, valid data, invalid data, changes in required state,
etc.

Here's the current list of responder signals:

```js
TP.sig.ResponderSignal.getSubtypeNames(true).sort().join('\n')

"TP.sig.ResponderInteractionSignal
TP.sig.ResponderNotificationSignal
TP.sig.UIActivate
TP.sig.UIAlert
TP.sig.UIBlur
TP.sig.UIBusy
TP.sig.UIClose
TP.sig.UICollapse
TP.sig.UIDataConstruct
TP.sig.UIDataDestruct
TP.sig.UIDataFailed
TP.sig.UIDataReceived
TP.sig.UIDataSent
TP.sig.UIDataSerialize
TP.sig.UIDataSignal
TP.sig.UIDataWillSend
TP.sig.UIDeactivate
TP.sig.UIDelete
TP.sig.UIDeselect
TP.sig.UIDidActivate
TP.sig.UIDidAlert
TP.sig.UIDidBlur
TP.sig.UIDidBusy
TP.sig.UIDidClose
TP.sig.UIDidCollapse
TP.sig.UIDidDeactivate
TP.sig.UIDidDelete
TP.sig.UIDidDeselect
TP.sig.UIDidDuplicate
TP.sig.UIDidEndEffect
TP.sig.UIDidExpand
TP.sig.UIDidFocus
TP.sig.UIDidHelp
TP.sig.UIDidHide
TP.sig.UIDidHint
TP.sig.UIDidIdle
TP.sig.UIDidInsert
TP.sig.UIDidOpen
TP.sig.UIDidPopFocus
TP.sig.UIDidPushFocus
TP.sig.UIDidScroll
TP.sig.UIDidSelect
TP.sig.UIDidShow
TP.sig.UIDisabled
TP.sig.UIDuplicate
TP.sig.UIEdit
TP.sig.UIEnabled
TP.sig.UIExpand
TP.sig.UIFocus
TP.sig.UIFocusAndSelect
TP.sig.UIFocusChange
TP.sig.UIFocusComputation
TP.sig.UIFocusFirst
TP.sig.UIFocusFirstInGroup
TP.sig.UIFocusFirstInNextGroup
TP.sig.UIFocusFirstInPreviousGroup
TP.sig.UIFocusFollowing
TP.sig.UIFocusLast
TP.sig.UIFocusLastInGroup
TP.sig.UIFocusNext
TP.sig.UIFocusPreceding
TP.sig.UIFocusPrevious
TP.sig.UIHelp
TP.sig.UIHide
TP.sig.UIHint
TP.sig.UIIdle
TP.sig.UIInRange
TP.sig.UIInsert
TP.sig.UIInvalid
TP.sig.UIOpen
TP.sig.UIOptional
TP.sig.UIOutOfRange
TP.sig.UIReadonly
TP.sig.UIReadwrite
TP.sig.UIRefresh
TP.sig.UIRequired
TP.sig.UIScroll
TP.sig.UISelect
TP.sig.UIShow
TP.sig.UIStateChange
TP.sig.UIValid
TP.sig.UIValueChange"
```

#### Exception Signals

JavaScript incorporates `try/catch` error handling triggered by the `throw()`
call. This low-level error-handling mechanism is extremely useful but it is
limited in that you can't recover and continue from a throw call. TIBET
`Exception` is different.

TIBET includes a signal-based Exception subsystem that relies on a hierarchy of
Signal subtypes rooted at `TP.sig.Exception`. When you encounter a problem in
your TIBET code you should `raise()` an Exception instead of throwing an Error:

```js
this.raise('FileAccessException', ...);
```

The `raise()` call is a wrapper which fires exception signals. Handlers in your
code are automatically invoked to handle the Exception as with any Signal type.
If any handler invokes `preventDefault()` the exception is considered handled,
otherwise a `throw()` call is made and the Exception becomes an Error.

If there are handlers for the various supertypes and you want to avoid having
them all invoked you can call `stopPropagation` at any level and the exception
will stop propagating through the inheritance chain and any matching handlers.

```js
APP.hello.Application.Inst.defineHandler('FileAccessException', function(signal) {
    var payload = signal.getPayload();

    console.log(signal.getSignalName() + ': ' + TP.dump(payload));

    //  Exceptions fire via inheritance-aware processing. If we leave this out
    //  we'll continue looking for a handler for supertypes etc.
    signal.stopPropagation();

    //  Consider this exception handled so don't `throw` at the end of the
    //  exception firing process.
    signal.preventDefault();
});
```

Exception types in TIBET are often constructed in hierarchies to support
handling at different levels of abstraction, just as you might expect. For
example, you might define `FileAccessException` as a subtype of `IOException`
which is a subtype of `Exception`. Using `defineHandler` with any of these types
will cause your handler to be invoked since TIBET dispatches exception signals
using an "inheritance aware" firing policy.

By using signaling to support exception handling TIBET gives you a way to
perform comprehensive and recoverable error handing. Exceptions don't
immediately imply the call sequence will be terminated and the call stack
'blown' as with `try/catch`.

## Signal Data

Generic signals are typically triggered using `signal` or `fire`. Event signals
typically trigger in response to native Events. Exceptions are typically
triggered via `raise()`.

In all three cases TIBET uses a twist on "Who, What, Where, When,
Why, How?" with respect to the information it likes to have regarding
a particular signal:

- Who:   The origin of the signal in TIBET terms. For DOM signals the target.
- What:  The signal name/type (and potentially an underlying Event or Error).
- Where: Optional identifier (JID - explained below) for distributed signaling.
- When:  Timestamp for the signal. Created automatically.
- Why:   Payload information. Metaphor collapse imminent ;).
- How:   Responder/Dispatch policy specification. Literally how to process.

Generic signals are typically a simple combination of origin and signal type.
If the signal needs to communicate other data that can be passed to the
`fire()` or `signal()` call, whose parameters support defining a signal payload:

```js
//  Signal from an object ('who') and include payload data. Notice the
//  parameters here are 'what' and 'why'.
this.signal('Foo', TP.hc('bar', 1, 'baz', 2 ));
```

Event signals normally contain a normalized Event object as their payload.
The origin is set to the DOM `target` if there is one. Otherwise any
information from the Event which might provide a meaningful origin is used.

Exceptions raised outside of a `try/catch` typically contain a payload with an
error message and contextual data on the error. Exceptions raised within a
`try/catch` typically contain an `Error` instance as their payload.

```js
// NOTE: Strings for Exceptions are automatically localized.
this.raise('InvalidParameter', TP.hc('msg', 'Age cannot be negative.'));
```

Whether it's a generic signal, a DOM event wrapper, a UI signal, or an
Exception, the meaningful API for accessing signal instance data can be
summarized as:

```js
//  Get the origin, the object that originated the signal:
signal.getOrigin();

//  Get the signal name, the actual (current) name of the instance:
signal.getSignalName();

//  Get the payload, error, or other content of the signal:
signal.getPayload();
```

Note that the signal payload is almost always either a normalized `Event`, a
normalized `Error`, or a `TP.core.Hash` (a dictionary of key/value pairs).

<a name="origins" href="#"></a>
## Origins

There is no way to create an observation which relies on a direct memory
reference in TIBET. This is by design since such references are a source of
memory leaks and maintenance overhead. Instead, all observations are based on
TIBET IDs.

Every object in TIBET has a unique ID which is auto-generated. Objects can also
be assigned a more "public" ID which is independent of the internal OID.

For most situations an object's ID isn't relevant, the signaling system's
approach to responder chain and handler processing means that instance IDs are
rarely required. Still, when signaling all objects will provide their ID as the
origin of the signal.

If you want to use a "public" name rather than the typical object ID for signal
origins the best approach is to register the object with TIBET.

Registering an object is typically done by assigning it to a TIBET URN instance
which allows it to be retrieved via a public name at any time.

##### URNs as Origins

If you're not familiar with URN syntax the standard form is:

```js
urn:<NID>:<NSS>
```

In the specification the NID is the "namespace identifier" and the NSS is the
"namespace-specific string". When we create a URN in TIBET the default NID is
'tibet' and the NSS is set to whatever string you provide.

In many places within TIBET we sugar this (which is a bit of a violation of the
standard) so that using `urn::currentEmployee` will effectively default the NID
to 'tibet'. You'll see us use `urn::*` in most of our documentation.

In this snippet we create a hypothetical instance of Employee and assign it to
the URN `urn::currentEmployee`. We can access that instance from anywhere in
TIBET using the `TP.uc('urn::currentEmployee')` syntax.

```js
var employeeInst = Employee.construct();
TP.uc('urn::currentEmployee', employeeInst);
```

URNs of this form are used extensively in TIBET Data Binding (which requires all
data sources to be expressed as URIs of some form).

<a name="responders" href="#"></a>
## Responders

Put simply, responders are objects which make up the set of potential
handlers for a signal. The ordered list of responders makes
up what we call a responder chain.

Responder chain computation in TIBET depends on at least two key factors:

- The *type* of the signal
- The *origin* of the signal

Let's take a look at a DOM signal to see how this works in practice.

#### DOM Responders

Assume the following HTML5:

```html
<html>
<head>
  ...
</head>
<body>
  <header>...</header>
  <div class="content">
    <form>
      <button class="help" id="help-button">Help</button>
    </form>
  <div>
  <footer>...</footer>
</body>
</html>
```

Now, imagine a user clicks on the `help-button` element.

Using DOM bubbling semantics we can think of the `click` responder chain as:

```js
button -> form -> div.content -> body -> html -> document
```

Now, many of these elements not have a 'click' handler installed, but the point
is that any of them could and hence the list is what we call the responder chain.

Adjusting for DOM capture/at-target/bubble behavior the full responder chain is:

```js
document -> html -> body -> div.content -> form     (the capture phase)
button                                              (the 'at target' phase)
form -> div.content -> body -> html -> document     (the bubble phase)
```

This expanded list of elements (or more accurately their TIBET wrapper types)
makes up the responder chain for this particular instance of `click`. A similar
computation is done for any Event signal in TIBET that is DOM-based.

#### Tag Responders

As mentioned earlier, the DOM firing policy can be restrictive when it comes to
factoring and reusing signal handling logic. For improved control TIBET
typically triggers one or more responder signals based on actions in the UI.

While responder signaling looks similar to DOM signaling on the surface, the
computation of the responder chain is significantly different.

Let's look at a slightly modified version of our earlier DOM:

```html
<html>
<head>
  ...
</head>
<body>
  <header>...</header>
  <div tibet:ctrl="help:panel">
    <form>
      <button tibet:tag="help:button" id="help-button">Help</button>
    </form>
  <div>
  <footer>...</footer>
</body>
</html>
```

In the variation above we've got a `tibet:tag` reference for our
`help:button` and a `tibet:ctrl` attribute on our `div` referring to `help:panel`.

Again, let's imagine a user clicks on the `help-button` element.

In responder firing the computed responder chain for our signal will be:

```js
ControllerStack -> help:panel -> help:button
help:button
help:button -> help:panel -> ControllerStack
```

Notice that in this case the responder chain is sparse, focusing
entirely on elements that have `tibet:tag` (tag type) or `tibet:ctrl`
(controller) attributes. This list is augmented by what we refer to as the
controller stack (which we'll cover momentarily).

This summarizes the key differences between DOM and responder signals:

- DOM signals are unaware of attributes, they use ancestors
- DOM signals do not incorporate entities outside the DOM

Responder signals on the other hand _focus_ on attributes (looking for tag types
or controller mappings which imply potential handler logic) and they explicitly
incorporate the controller stack during both capture and bubbling phases.

#### The Controller Stack

We've seen that `DOM*` signals use a responder chain computation that
uses the origin element as a reference point to compute a V based on that
element and its ancestors.

And we've seen that responder signals (aka UI signals) use a sparse computation
which traverses the DOM but focuses on `tibet:tag` and `tibet:ctrl` attributes
to determine which objects should be checked for handlers.

Signals like generic signals and Exceptions don't have a DOM, so what is their
"responder chain" when there's no DOM? The answer is "the controller stack".

As you may know, all TIBET applications include an `Application` object. You can
get a handle to this object via `TP.sys.getApplication()`.

When computing responder chains for generic signals, Exceptions, and other
non-DOM signals TIBET accesses the application instance and queries it to get
the current list of controllers via `getControllers()`. The application
itself is always in the list.

During the capturing phase the controller stack is traversed from the
application instance "in", while during bubbling the list is inverted and
traversed from the most specific controller out to the application instance.

While your application runs you can use the `pushController`, `popController`,
and `setControllers` API on `TP.core.Application` instances to manipulate the
current list of controller objects and by doing so affect signal handling via
the responder chain.

Say your application opens a help panel. You might `pushController`
a HelpController while the panel is open, then `popController` when the panel is
closed.

While the help panel is open TIBET's responder chain computation
will include the HelpController, allowing handlers defined using `defineHandler`
on the help controller to respond to signals from the help panel, but only while
it's open.

Manipulating the controller stack in response to routing or state machine
signals is another common way to keep application logic factored across modular
controllers.

#### Responder Recap

Here are the key points to keep in mind relative to responders:

1. Responders are the objects which provide potential handlers for a signal.
2. Responder chains are ordered sequences of responders.
3. Responder policies (strategy-pattern) functions are used to compute the
chains.
3. Responder policies are selected based on both signal origin and signal type.
5. The application instance is in all non-DOM responder chain result sets.

With that recap in mind let's move on to the last piece of the puzzle: Handlers.

<a name="handlers" href="#"></a>
## Handlers

Handlers are functions invoked in response to signals.

When a signal is triggered the responder chain for that signal is computed
(either directly or implicitly) and those objects are then checked for matching
signal handlers.

In older versions of TIBET all handlers were registered using a common
`observe()` call and de-registered using a parallel `ignore()` call. This is no
longer necessary unless you are trying to handle a low-level `DOM*` signal
(instead of the more powerful UI signals).

In TIBET 5.x you express interest in a signal by using the `defineHandler` call
on an appropriate tag or controller type. These handlers will automatically be
found during responder chain processing, eliminating repetitive sequences of
`observe/ignore`.

The new TIBET 5.x API for defining handlers serves multiple purposes:

- make the code more self-documenting than a bucket of anonymous functions
- provide filtering metadata such as which states the handler supports
- support automated tooling for both searching and generating handlers

Using the `defineHandler` API ultimately calls `defineMethod` after
normalizing the handler name to match strict naming conventions that are
necessary for handler invocation.

#### Handler Naming

There are three main keys for any signal handler name:

- signal name
- signal origin
- application state

These keys define the axes along which handler lookup/filtering is done.

Each of our keys is assigned a prefix (`handle`, `From`, and `When`
respectively) along with an optional 'phase' so the verbose form of every
handler method name must match:

```js
/^handle([A-Z0-9$][a-zA-Z0-9_]*?)(Capture)*(From([A-Z][a-zA-Z0-9_]*?))*?(When([A-Z][a-zA-Z0-9_]*?))*?$/;
```

That might be a bit hard to process so let's look at a few concrete examples:

```js
handleUIActivate                       => Any click which finds this responder.
handleUIActivateCapture                => Capture clicks which find this responder.
handleUIActivateFromHelpButton         => Any click of id HelpButton for responder.
handleUIActivateWhenHelp               => Any click in Help state for responder.
handleUIActivateFromHelpButtonWhenHelp => Clicks in Help state of HelpButton....
```

Note that thanks to `defineHandler` you don't have to remember all this. You
just sparsely define the signal name, phase, origin, and state your handler
cares about along with the actual function and TIBET ensures that your handler
method will be named properly.

#### Synthetic Handler Names

As we've mentioned earlier each signal has a type and an origin. In addition,
the application has a current state. The result is that for every inbound signal
TIBET can manufacture a synthetic handler name using our general form:

```js
handle{signal}[Capture][From{origin}][When{state}]
```

For our help button click, assuming we're in the Help state, that would be:

```js
handleUIActivateFromHelpButtonWhenHelp
```

This handler name represents the most specific name possible for a handler
suited to process our HelpButton Click event. Variations of this name which
replace each portion with wildcards provide TIBET with a set of regular
expressions it can match extremely quickly to determine if a handler is
available.

#### Handling Multiple Events

You can leverage TIBET's inheritance-aware signaling to observe signals within
certain branches of the signal hierarchy, or observe 'Signal' to see signals of
all types. For example you can observe all events which reach a help:button
responder by using:

```js
TP.hello.Application.Inst.defineHandler('Signal', function(signal) {
    console.log('Application handled: ' + signal.getSignalName());
});
```

In this case the handler will explicitly match all signals (and implicitly
match all origins and states). As a result the console will log the specific
signal names for every event which has Application as a responder.


#### Handling Multiple Origins

Observing events from any origin is equally easy as long as you keep
responder chain implications in mind (handlers only fire for valid responders).

Below we're observing UIActivate events from any origin but we have
to make a couple minor changes to ensure success:

```js
APP.core.Application.Inst.defineHandler('UIActivate', function(signal) {
    console.log('click event at: ' + signal.getOrigin());
}, true);
```

First, notice that we assign the handler to an object which is in the responder
chain for UIActivate. Since responder chain filtering is always active only the
document or one of our Application controllers will suffice.

Second, we provide `true` as a final parameter to define this as a capturing
handler. The capture flag is required in this case. If elements chose to stop
propagation of their click events, our high-level handler might never see them.

#### Handling Multiple States

State-specific filtering follows the patterns outlined for signal name and
origin. For example we can implement application click processing while in
a Help state via:

```js
APP.hello.Application.Inst.defineHandler({signal: 'UIActivate', state: 'Help'},
function(signal) {
    TP.todo('Show help for the control as: ' + signal.getOrigin());
    return;
}, true);
```

In this case we're taking advantage of a 'descriptor' as the first parameter to
allow us to specify both a signal name and application state which much match
for our handler to trigger. Additional options include phase and origin to
support filtering based on capture/bubble/at-target or by signal source.

#### Handler Recap

Here are the key points to keep in mind relative to handlers:

1. Handlers are functions invoked in response to signal triggers.
2. Handler names use 'handle', 'From', and 'When' for type, origin, and state.
5. Handlers must reside on a responder or controller in the responder chain.

So far we've used very explicit event names, basically those provided by the
container itself. There's a better way to construct your applications for reuse
and maintainability though. In particular, by using better event names.

## Signal Mapping

The Event objects created by the native environments of both client and server
are powerful, but they lack any kind of semantic meaning with respect to
applications. A 'click' is a 'click' is a 'click'. A key-up is a key-up. Etc.

Unfortunately, a one-event-fits-all approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like HelpRequest not Click.

#### Default Mapping

When an event is triggered from an element both the element's tag type and the
event's signal type are queried to determine how things should proceed. One of
these queries is "What signal name should be used?"

Signal name translations are provided by methods whose default behavior is to
look in a map of event names to signal names. For each tag/signal pair it's
possible to either update the map or to simply override the query method to
provide the information that's correct for your circumstances.

TIBET's UIActivate signal is a translation of any event which can cause a
control to activate (click and certain keyboard events). Mapping to semantic
events provides a lot of power for very little effort by making things more
accessible and maintainable.

Some transformations from low-level event names to higher-level semantic names
are built-in. UIActivate is an example. But what about more application-level
events? How do we get our various controls to signal what we want semantically?

#### Markup-based Signal Mapping

Since semantic events are just as important to maintainability as semantic
markup we wanted to be able to quickly and easily map native events to more
semantic names directly from within markup.

We accomplish this using a custom `on:` namespace. When an `on:{event}`
attribute is used, events with the attribute name are remapped to the
attribute value.

The following markup tells TIBET you want to allow click events from the Help
button to pass through the signaling system as HelpRequest events:

```xhtml
<button id="Help" on:click="HelpRequest">Help</button>
```

By translating events into semantic events you not only optimize event dispatch
you dramatically improve the readability and maintainability of your code.

Instead of dozens of `onClick` methods which are harder to disambiguate you can
have `handleHelpRequest`, `handleAboutRequest`, and other semantic events which
could be triggered by a wide variety of means other than via a mouse click. The
result is code that's far more granular, literate, and easy to maintain.

One additional benefit of using the `on:` namespace attribute to remap a signal
is that signals mapped in this fashion are fired as responder signals, meaning
the pick up the ability to leverage tag types, tag controllers, and the overall
controller stack.

## Change Notification

The majority of our discussion to this point has focused on what we might call
top-down signals, i.e. signals which originate as events in the UI layer and are
sent downward through the application layers toward a responder.

Some of the most interesting signals are those which work their way bottom up
from a socket, worker thread, or other source; signals that cause one or more
objects to undergo a state change that needs to be reflected elsewhere.

The classic name for such objects would be models.

Change notification is a core functional characteristic of Model/View/Controller
(MVC) designs as well as virtually all of their alternatives. Unfortunately most
implementations rely on inheritance from one or more types to leverage MVC (i.e.
you have to inherit from a 'Model' type in order to be notified of state
changes).

In TIBET every object is capable of signaling `Change`. It's not necessary to
inherit from a particular type to serve as a data source, nor are change
notifications restricted to the UI or special types. Any object can observe any
other object for `Change`.

#### AspectChange Signals

When an object's `set()` method is invoked TIBET performs simple checks to see
if the inbound value matches the existing value. If so the operation is ignored.
If the value is going to change however, TIBET will capture the old value, the
new value, and the 'aspect' which is changing and trigger an `AspectChange`
signal.

As with UI signals the controller stack is a part of the responder chain for
`Change` signals. This means, regardless of the nature of the object undergoing
a state change, the object's Change events can be managed by the Application or
other controller.

##### Inheritance-Based Dispatch

Change events are typically dispatched using an inheritance-aware policy. This
means that the inheritance hierarchy of the signal is used to compute a signal
name that changes as the dispatch process unfolds. An example helps to
illustrate.

Let's assume we update the phone number of an employee instance. The result of
that change is an `AspectChange` signal specific to the 'phoneNumber' aspect.
From a TIBET perspective the signal's inheritance hierarchy is computed as:

```js
TP.sig.PhoneNumberChange -> TP.sig.AspectChange -> TP.sig.Change
```

As the signal is dispatched TIBET looks for `PhoneNumberChange` handlers,
followed by `AspectChange` handlers, followed by `Change` handlers. This
approach allows you to manage change at whatever granularity makes sense.

#### ValueHolders

Smalltalk, which is arguably the origin of the MVC pattern, relied on a common
idiom of a 'ValueHolder', an object whose value changes over time which triggers
a `Change` event when it does. This is a common pattern for master/detail and
other related situations where the observation needs to remain stable while the
content changes.

Let's say we want to build a simple master/detail screen that lets us view
details on employee records. The master portion of the screen is a simple table
of employee rows. When the user selects one of the rows we want to update the
details to reflect data from the currently selected employee record.

We start by registering a simple URN to serve as our ValueHolder via:

```js
var currentEmp = TP.uc('urn::currentEmployee');
```

A URN's name and ID are synonymous which makes them particularly well-suited to
serving as references to local JavaScript objects. If the URN provided already
exists the `TP.uc()` call will return the existing instance. This latter
feature means that if you know the public name by which things are registered
you can access them from anywhere.

With our value holder URN in place, any time we want to set the current employee
to a different object (such as in our master table's `Click` handler) we get a
handle to that URN and set its content:

```js
var currentEmp = TP.uc('urn::currentEmployee');

// Update content to be the latest emp record from the master table.
currentEmp.setContent(emp);
```

URI's `setContent()` method works just like `set()`, and signals `ContentChange`
(the aspect changing is the 'content'). The result is that any handler in the
responder chain watching for `ContentChange` from 'currentEmployee' will be
invoked. If we've implemented the following handler we'll be notified every time
the user clicks a new row:

```js
APP.hello.Application.Inst.defineHandler({
    signal: 'ContentChange',
    origin: 'urn:tibet:currentEmployee'     //  use full NID here
}, function(signal) {
    // Update the detail form with data from signal.getPayload().
    ...
});
```

By using URN instances with well-known names you can easily connect observers
to their data sources. This approach maintains a key level of indirection
and isolation since no direct object references ever exist between components.

#### Change Notification Recap

- Any object is capable of signaling `Change` (no special 'Model' type is
  needed).
- Change notification leverages TIBET responder chains and inheritance.
- Change notifications are triggered in TIBET by using the `.set()` method.
- Change signals are generated based on the 'aspect' of the object that changed
  (i.e. <obj>.set('lastName', 'Smith') would trigger a 'lastNameChange' signal).
  These signals inherit from `TP.sig.AspectChange`, which inherits from
  `TP.sig.Change`.
- URNs are useful as 'value holders' - objects which allow their contents to
  change and will, in fact, signal `TP.sig.ContentChange` when they do. These
  objects are available throughout the system using the TP.core.URN type.
