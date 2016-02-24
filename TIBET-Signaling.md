The three things a web application needs to communicate with most: the user, the
window, and the server, all operate asynchronously.

To unify interactions with these elements while maintaining loose coupling
between application components TIBET relies on an integrated signaling subsystem.

Via TIBET signaling you can trigger semantic events, respond to UI events,
handle data from a web socket, communicate with a worker thread, `Request`
services from a TIBET `Service`, handle TIBET `Exception` signals, respond to
Route, State, or object change notifications, leverage data binding, and much
more, all using a single approach.

<a name="wins" href="#"></a>
## wins

- Single unified approach to dealing with async interfaces of various types.
- Simple semantic event firing from DOM elements via `on:` attributes.
- Boilerplate-free responder signaling with integrated controller stack.
- Change notification via TIBET `set`, fully-integrated with [Data
  Binding](TIBET-Data-Binding).
- Recoverable error handling via TIBET `Exception` signal types.

<a name="tldr" href="#"></a>
## tl;dr

TIBET signaling focuses on finding/invoking handlers for `TP.sig.Signal`
instances.

Explicit handler registrations via `TP.observe` are kept in
`TP.sig.SignalMap.INTERESTS`. Component registrations via `defineHandler` are
stored as `handle*` methods.

When a signal triggers via `TP.signal()` or `TP.raise()` a signal-specific
firing policy is used to find and invoke handlers. All policies check the
explicit interest map, non-DOM policies also check for handlers along the
signal origin's responder chain.

#### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

---
<img alt="TIBET Signaling" src="./images/signaling_overview.png"/>
---
<div width="100%" align="center">Signaling Overview</div><br/>

##### Unified Approach

TIBET provides APIs that allow you to register handlers explicitly
(`TP.observe`) or by component (`defineHandler`). Once registered your
handler will be invoked in response to signals based on each signal's
firing policy. For W3C compatibility TIBET `DOM*` signals only check explicit
registrations. We recommend using `ResponderSignal` observations instead as
these signals also check component and controller registrations.

##### Semantic DOM Firing

DOM Events are generic, providing little or no semantic value; a click
is a click is a click. TIBET allows you to change this via `on:` attributes. For
example, you can alter a native DOM click to be a `SaveEmployee` signal using
`on:click` as shown here:

```html
<button on:click="SaveEmployee">Save</button>
```

Rather than registering a handler, the `on:*` approach allows you to remap any
native event to one that has semantic meaning for your application. The result
is that you can code for events like `SaveEmployee` rather than common DOM
events.

##### Responder Firing

Events remapped via `on:` as well as most signal instances generated
by TIBET use what we call responder firing. This approach checks a signal's
potential responders such as tag types and controllers. Responder signal
handlers are often registered once via `defineHandler` and by component,
eliminating the need for repetitive `observe` calls.

##### Change Notification

All TIBET types as well as native Array objects can signal `Change` in
response to updates via `set` or other mutators. Observing `Change` is
a central aspect of `MVC` and a central feature of TIBET. Change notification
from URIs/URNs drives [TIBET Data Binding](TIBET-Data-Binding).

##### Recoverable Exceptions

Native `try/catch` logic can be too final for many application errors since it
alters the call stack. TIBET's `TP.sig.Exception` is a Signal type used by
`TP.raise()` to signal a potentially recoverable error. Signaling does not
flush the call stack like `try/catch`.

<a name="toc" href="#"></a>
## toc

#### [Signals](#)
- [Event Signals](#)
- [DOM Signals](#)
- [Responder Signals](#)
- [Generic Signals](#)
- [Exception Signals](#)

#### [Signal Data](#)

#### [Origins](#)
- [URNs as Origins](#)

#### [Responders](#)
- [DOM Responders](#)
- [Tag Responders](#)
- [The Controller Stack](#)
    - [pushController/popController](#)
- [Responder Recap](#)

#### [Handlers](#)
- [Handler Naming](#)
- [Synthetic Handler Names](#)
- [Handling Multiple Events](#)
- [Handling Multiple Origins](#)
- [Handling Multiple States](#)
- [Handler Recap](#)

#### [Signal Mapping](#)
- [Default Mapping](#)
- [Markup-based Signal Mapping](#)

#### [Change Notification](#)
- [AspectChange Signals](#)
- [Inheritance-Based Dispatch](#)
- [ValueHolders](#)
- [Change Notification Recap](#)

<a name="signals" href="#"></a>
## Signals

Signals are TIBET's answer to Events in native JavaScript. In TIBET when you
want to notify observers something has happened you trigger a `Signal`. When
a native event has occurred TIBET automatically wraps it in a `Signal` and
triggers it for you.

All native event-handling in TIBET is ultimately transformed into `Signal`
handling. Handlers invoked by TIBET take a `Signal` as their first
parameter, even handlers whose ultimate goal is to process a native `Event`.

In response to a signal TIBET computes what we call a responder chain, a list
of objects that should be searched for matching handlers. Once computed,
each signal's responder chain is scanned and any matching handlers are
invoked and passed the `Signal`.

There are five primary categories of TIBET Signal to be aware of:

- Event signals
- DOM signals
- Responder signals
- Generic signals
- Exceptions

#### Event Signals

Event signals are the subset of TIBET `Signal` types which wrap native `Event`
instances. There's an event-specific subtype in TIBET for each Event type and
the methods on these signal types ensure cross-container Event differences are
handled properly.

You don't normally create and fire Event signals, they're created by the
signaling system after the low-level Event is captured by TIBET. This is
particularly true with respect to DOM signals which TIBET handles through a
single document-level handler.

When working with a native object such as a worker thread, web socket, or
other component which might normally rely on `onmessage` or other callback
interfaces you can use one of TIBET's types to interface with that component
instead. These types provide Promise and/or signaling interfaces which eliminate
the need for low-level callbacks.

If you must you can create and fire low-level event signals for unit tests,
automation scripts, or other purposes. Doing so will cause a synthetic event to
be constructed and wrapped. Any handlers that are invoked will be unaware of the
difference.

For non-DOM interfaces see the documentation on each individual TIBET type for
the specific Promise interfaces and/or signals used to interface with that
component. For DOM-specific signals read on.

#### DOM Signals

TIBET's `DOM*` signal types are Event signals specific to standard browser DOM
Events like `click`, `keyup`, `change`, etc. Each of the low-level DOM events
has a counterpart (such as `DOMClick` for `click`) which is fired by TIBET
automatically.

You never have to use `addListener` or other low-level DOM APIs
to observe DOM events in TIBET. Instead, TIBET uses a single document-level
handler on each window or iframe which routes events into the
signaling system for processing. In addition, objects you wish to observe
do not need to exist provided you know a public ID you can observe.

To register a handler for a `DOMClick` event you use TIBET's `observe` API,
either `TP.observe` or `obj.observe` as your application requires. These APIs
create explicit handler registrations in TIBET's `TP.sig.SignalMap.INSTANCES`
dictionary. Registrations done in this fashion use string IDs rather than hard
object references, avoiding problems with memory leaks, handler re-registration
upon redraw, and many other issues.

In the example below we define an observation for a low-level DOM `click`
via TIBET's native event wrapper `DOMClick` and then trigger it by signaling one
directly:

```js
//  NOTE we need to use `observe` for DOM signals, not `defineHandler`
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
incorporate the TIBET controller stack, nor do they leverage TIBET's
`defineHandler` API. You must use `observe()` to express interest in a DOM
signal.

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
use a TIBET-specific firing policy. Responder signals are tag-aware, can
delegate to a tag-level controller, and include TIBET's controller stack in
their responder chain.

As a concrete example, our earlier `DOMClick` event could have been observed via
a `UIActivate` handler on a hypothetical `hello:app` tag using:

```js
//  Assume the 'app' tag for a `hello` project, we can define a handler as:
APP.hello.app.Inst.defineHandler('UIActivate', function(aSignal) {
    console.log('UIActivate');
});
```

With the previous handler definition you can now activate any `hello:app` tag
via mouse or keyboard and the console will log. All `defineHandler`
registrations are component level registrations, eliminating the need for
`addListener` or `observe` entirely.

Interactions with TIBET's custom tags are best handled via responder signals and
TIBET automatically triggers most of these in response to standard operations
such as focusing, blurring, valid data, invalid data, changes in required state,
etc.

Here's the current list:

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

#### Generic Signals

In TIBET a generic signal is a signal that doesn't fit into a specific category
such as Event, responder signal, or Exception. Generic signals are often fired
using strings.

You can trigger a generic signal easily by using a string with the signal name:

```js
'Foo'.fire();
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
'Foo'.fire();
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

To fire a signal from a specific origin use `signal` instead:

```js
arr = [1,3,5];
arr.signal('Change');
```

The `signal` method is used when triggering a signal from a specific origin and
also takes parameters for payload, policy, etc. See TIBET's API documention for
more.

#### Exception Signals

JavaScript incorporates `try/catch` error handling triggered by the `throw()`
call. This standard error-handling mechanism is extremely useful but
limited in that you can't recover and continue from a `throw`. TIBET
`Exception` is different.

TIBET includes a signal-based Exception subsystem that relies on a hierarchy of
Signal subtypes rooted at `TP.sig.Exception`. When you encounter a problem in
your TIBET code you should `raise()` an Exception instead of throwing an Error:

```js
this.raise('FileAccessException', ...);
```

The `raise()` call is a variation of the `signal()` call specific to exception
signals. Handlers in your code are automatically invoked to process the
Exception as with any Signal type. If any handler invokes `preventDefault()` the
exception is considered handled, otherwise after all handlers have run a
`throw()` call is made for you.

Exception types in TIBET are often constructed in hierarchies to support
handling at different levels of abstraction, just as you might expect. For
example, you might define `FileAccessException` as a subtype of `IOException`
which is a subtype of `Exception`. Using `defineHandler` with any of these types
will cause your handler to be invoked since TIBET dispatches exception signals
using an inheritance-aware firing policy.

If there are handlers for the Exception's supertypes and you want to avoid
having them invoked you can call `stopPropagation` in any handler and the
exception will stop propagating through the inheritance chain and any additional
handlers.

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

By using signaling to support exception handling TIBET gives you a way to
perform comprehensive and recoverable error handing. Exceptions don't
imply the call sequence will be terminated and the call stack altered as with
`try/catch`.

## Signal Data

Generic signals are typically triggered using `signal` or `fire`. Event signals
trigger in response to native Events. Exceptions are triggered via `raise()`.

In all three cases TIBET uses a twist on "Who, What, Where, When,
Why, How?" with respect to the information it likes to have regarding
a particular signal:

- Who:   The origin of the signal in TIBET terms. For DOM signals the target.
- What:  The signal name/type: a string, Signal type or Signal instance.
- Where: Optional identifier for distributed signaling. XMPP signals only.
- When:  Timestamp for the signal. Created automatically, not a parameter.
- Why:   Payload information (often a dictionary or Error instance).
- How:   Responder/Dispatch policy specification. Literally how to process.

Since Where and When are more internal you typically use origin, signal,
payload, and policy. These are the parameters you'll see in some form
in all TIBET signaling.

Generic signals are often fired with a simple combination of origin and signal
type. If the signal needs to communicate other data that can be passed to the
`fire()` or `signal()` call as a payload parameter:

```js
//  Signal `Foo` from an object and include payload data.
this.signal('Foo', TP.hc('bar', 1, 'baz', 2 ));
```

Event signals typically contain a normalized Event object as their payload.
The origin is set to the DOM `target` if there is one. Otherwise any
information from the Event which might provide a meaningful origin is used.

Exceptions raised outside of a `try/catch` typically contain a payload with an
error message and contextual information on the error. Exceptions raised within
a `try/catch` typically contain an `Error` instance as their payload.

```js
// NOTE: Strings for Exceptions are automatically localized.
this.raise('InvalidParameter', TP.hc('msg', 'Age cannot be negative.'));
```

Whether it's a generic signal, a DOM event wrapper, a UI signal, or an
Exception, the API for accessing meaningful signal instance data can be
summarized as:

```js
//  Get the origin, the object that originated the signal:
signal.getOrigin();

//  Get the signal name, the actual (current) name of the instance:
signal.getSignalName();

//  Get the payload, error, or other content of the signal:
signal.getPayload();
```

<a name="origins" href="#"></a>
## Origins

There is no way to create an observation which relies on a direct memory
reference in TIBET. This is by design since such references are a source of
memory leaks and maintenance overhead. Instead, all explicit observations are
based on IDs.

Every object in TIBET has a unique OID which is auto-generated. Objects can also
be assigned a public ID which is independent of the internal OID. For element
wrappers this public ID is a normalized form of the element's `id` attribute if
present.

You can access an object's ID via `getID`, which will return the internal OID if
no public ID has been set. Once you set an ID that value is returned:

```js
arr = [1,2,3];

//  Get the ID (defaults to OID):
arr.getID();
"Array$1ac8in81dhnv4rnehqv8"

//  Set and output a public ID:
arr.setID('123');
arr.getID();
"123"

//  Access the internal OID:
arr.$getOID();
"Array$1ac8in81dhnv4rnehqv8"
```

For non-DOM signal types the signaling system's approach to responder chain and
handler processing means instance IDs are rarely required. Still, when
signaling, all objects will provide their ID as the signal origin.

If you want to use a public name rather than the internal OID for signal
origin the best approach is to leverage a TIBET URN, essentially a registered
public name.

##### URNs as Origins

If you're not familiar with URN syntax the standard form is:

```js
urn:<NID>:<NSS>
```

According to the URN specification the NID is a namespace identifier and the NSS
is a namespace-specific string. When we create a URN in TIBET the default NID is
`tibet` and the NSS is set to whatever string you provide, essentially the name.

In TIBET we sugar our URN constructors so that using `urn::currentEmployee` will
effectively default the NID to `tibet`. You'll see us use `urn::*` in most of
our documentation, just be aware the standard requires `urn:tibet:`.

In the following snippet we create a hypothetical instance of Employee and
assign it to the URN `urn::currentEmployee`. Using `TP.uc` (TIBET's URI
construct primitive), we can then access that instance from anywhere in TIBET:

```js
var employeeInst = Employee.construct();
TP.uc('urn::currentEmployee', employeeInst);
```

URNs of this form are used extensively in [TIBET Data
Binding](TIBET-Data-Binding) (which requires all data sources to be expressed as
URIs of some form).

<a name="responders" href="#"></a>
## Responders

Put simply, responders are objects which make up the set of potential
handlers for a signal. The ordered list of responders makes
up what we call a responder chain.

Responder chain computation in TIBET depends on at least two key factors:

- The *type* of the signal
- The *origin* of the signal

Let's take a look at a familiar DOM signal to see how this works in practice.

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

Now, many of these elements not have a `click` handler installed, but the point
is that any of them could and hence the list is what we call the responder chain.

Adjusting for DOM capture/at-target/bubble behavior the full responder chain is:

```js
document -> html -> body -> div.content -> form     (capture phase)
button                                              (at-target phase)
form -> div.content -> body -> html -> document     (bubble phase)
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
  <div tibet:ctrl="help:panel" class="content">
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

In responder firing the fully-computed responder chain for our signal will be:

```js
ControllerStack -> help:panel -> help:button    (capture phase)
help:button                                     (at-target phase)
help:button -> help:panel -> ControllerStack    (bubbling phase)
```

Notice that in this case the responder chain is sparse, focusing
entirely on elements that have `tibet:tag` (tag type) or `tibet:ctrl`
(controller) attributes. This list is augmented by what we refer to as the
controller stack (which we'll cover momentarily).

Let's recap.

For DOM signals the responder chain is always the target element's ancestor
chain (adjusted for capture/bubble obviously). And of course, DOM signals do not
traverse to entities outside the DOM.

Responder signals on the other hand focus on tag type and controller mappings
which imply handler. Responder signals also explicitly incorporate the TIBET
controller stack during both capture and bubbling phases.

#### The Controller Stack

As you may know, all TIBET applications include an `Application` object. You can
get a handle to this object via `TP.sys.getApplication()` or
`APP.getApplication()`.

When computing responder chains for the majority of Signal types (`DOM*` signals
are an exception) TIBET accesses the application instance and queries it to get
the current list of controllers via `getControllers()`. The application
itself is always in this list.

During the capturing phase the controller stack is traversed from the
application instance in; during bubbling the order is inverted and
traversed from the top-most controller to the application instance.
This approach allows your application instance the first chance to capture a
signal and the final opportunity to handle a bubbling signal.

##### pushController/popController

While your application runs you can use the `pushController`, `popController`,
and `setControllers` API on the application instance to manipulate the
list of controller objects. By doing so you alter signal handling via
the responder chain.

Say your application opens a help panel. You might `pushController`
a HelpController while the panel is open, then `popController` when the panel is
closed.

While the help panel is open TIBET's responder chain computation
will include the HelpController, allowing handlers on the HelpController to
respond to signals.

Manipulating the controller stack in response to Route or State signals is
another common way to keep application logic factored across controllers in
TIBET.

#### Responder Recap

Here are the key points to keep in mind relative to responders:

1. Responders are the objects which provide potential handlers for a signal.
2. Responder chains are ordered sequences of responders.
3. Signal-specific policies are used to compute the chains.
3. Policies are selected based on both signal origin and signal type.
5. The application instance and its controllers are often responders.

With that recap in mind let's move on to the last piece of the puzzle: Handlers.

<a name="handlers" href="#"></a>
## Handlers

Handlers are functions invoked in response to signals.

When a signal is triggered the responder chain for that signal is computed
(either directly or by component) and those objects are then checked for
matching signal handlers.

In older versions of TIBET all handlers were registered using a common
`observe()` call and de-registered using a parallel `ignore()` call. This is no
longer necessary unless you are trying to handle a low-level `DOM*` signal
(instead of the more powerful UI signals).

In TIBET 5.x you express interest in a signal by using the `defineHandler` call
on an appropriate tag or controller type. These handlers will automatically be
found during responder chain processing, eliminating repetitive sequences of
`observe/ignore`.

The new TIBET 5.x API for defining handlers serves multiple purposes:

- makes the code more self-documenting than anonymous handler functions
- provides filtering metadata such as which states the handler supports
- supports automated tooling for both searching and generating handlers

Using the `defineHandler` API ultimately calls `defineMethod` after
normalizing the handler name to match strict naming conventions that are
necessary for handler invocation.

#### Handler Naming

There are three main keys used in the definition of any signal handler name:

- signal name
- signal origin
- application state

These keys define the axes along which handler lookup/filtering is done.

Each of our keys is assigned a prefix (`handle`, `From`, and `When`
respectively). An optional 'Capture' can be included so the verbose form of
every handler method name matches:

```js
/^handle([A-Z0-9$][a-zA-Z0-9_]*?)(Capture)*(From([A-Z][a-zA-Z0-9_]*?))*?(When([A-Z][a-zA-Z0-9_]*?))*?$/;
```

That might be a bit hard to parse visually so let's look at a few concrete
examples:

```js
handleUIActivate                       => Any UIActivate signal
handleUIActivateCapture                => Capture UIActivate
handleUIActivateFromHelpButton         => UIActivate from id HelpButton
handleUIActivateWhenHelp               => UIActivate in Help state
handleUIActivateFromHelpButtonWhenHelp => UIActivate of HelpButton in Help state
```

Thanks to `defineHandler` you don't have to remember all this. You just sparsely
provide the signal name, phase, origin, and state your handler cares about along
with the actual handler function and TIBET ensures your handler method is
named properly.

#### Handling Multiple Events

You can leverage TIBET's inheritance-aware signaling to observe
branches of the signal hierarchy, or observe 'Signal' to see signals of
all types. For example you can observe all Signals which reach the application
by using:

```js
TP.hello.Application.Inst.defineHandler('Signal', function(signal) {
    console.log('Application handled: ' + signal.getSignalName());
});
```

In this case the handler will explicitly match all signals (and implicitly
match all origins and states). As a result the console will log the specific
signal names for every event which has Application in the responder chain which
isn't stopped before it bubbles.

Alternatively you can use TIBET's `observe` API to observe a list of potentially
unrelated signals (at least in terms of inheritance):

```js
TP.sys.getApplication().observe(TP.ANY, ['Fluffy', 'Fuzzy'],
function(signal) {
    console.log('Application handled: ' + signal.getSignalName());
});
```

In the code above we've registered interest in two hypothetical generic signals,
`Fluffy` and `Fuzzy`, coming from any origin.

We can verify this observation using the following triggering code in a console:

```js
> TP.signal(TP.ANY, 'Fluffy');
Application handled: Fluffy
> TP.signal(TP.ANY, 'Fuzzy');
Application handled: Fuzzy
>
```

#### Handling Multiple Origins

Observing events from any origin is easy as long as you keep responder chain
implications in mind (handlers only fire for valid responders).

Below we're observing UIActivate events from any origin:

```js
APP.core.Application.Inst.defineHandler('UIActivate', function(signal) {
    console.log('click event at: ' + signal.getOrigin());
}, true);
```

First, notice that we assign the handler to an object which is in the responder
chain for UIActivate. Since we're trying to handle events from any origin we
need to place this on either a document-level handler or in the controller
stack.

Second, we provide `true` as a third parameter to define this as a capturing
handler. The capture flag is helpful for our demo. If elements chose to stop
propagation of their activation events our handler might never see them.

As with signals we can use TIBET's `observe` API to observe a list of origins:

```js
//  Define an array of origins and mark it as being an origin set. This is
//  necessary so we don't simply observe the array instance as the origin.
origins = ['Foo', 'Bar'];
origins.isOriginSet(true)

//  Use `observe` with the origins list as the origin to observe:
TP.sys.getApplication().observe(origins, 'Fluffy',
function(signal) {
    console.log('Application handled: ' + signal.getSignalName() + ' from: ' +
        signal.getOrigin());
});

//  Signal from 'Foo'
'Foo'.signal('Fluffy')
Application handled: Fluffy from: Foo

//  Signal from 'Bar'
'Bar'.signal('Fluffy')
Application handled: Fluffy from: Bar``js
```

#### Handling States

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

In this case we're taking advantage of a descriptor as the first parameter to
`defineHandler` which allows us to specify both a signal name and application
state which much match for our handler to trigger. Additional options include
phase and origin to support filtering based on capture/bubble/at-target or by
signal source.

#### Handler Recap

Here are the key points to keep in mind relative to handlers:

- Handlers are functions invoked in response to signal triggers.
- Handler names use 'handle', 'From', and 'When' for type, origin, and state.
- Handlers declared via `defineHandler` result in `handle*` methods.
- Handlers declared via `observe` reside in `TP.sig.SignalMap.INTERESTS`.

## Signal Mapping

As mentioned earlier, the Event objects created by the native environments of
both client and server are powerful, but they lack any kind of semantic meaning
with respect to applications. A 'click' is a 'click' is a 'click'. A key-up is a
key-up. Etc.

Unfortunately, a one-event-fits-all approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like HelpRequest not click.

#### Default Mapping

When an event is triggered from an element both the element's type and the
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
