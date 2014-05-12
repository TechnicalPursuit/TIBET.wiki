## Introduction

Signaling is central to how everything in TIBET operates, from event handling to
routing, data binding to Exception handling. Fully embracing signaling is one
of the keys to mastering TIBET development.

This document drills deeper into the signaling functionality provided by the
[Grid](The-TIBET-Grid), TIBET's core signaling subsystem. If you're not
familar with the Grid take a few minutes to read that documentation now.

As the Grid discussion outlines, TIBET traps raw events via the Event Tap,
forwards them to an Event Hub, and ultimately dispatches them to handlers on one
or more responders. A similar approach, minus the Tap portion, is used to
process signals you create and `fire()` from within your application.

Regardless of how a signal is initiated, TIBET uses a strict
convention-over-configuration approach to signal handling. To develop
effectively with TIBET signaling you need to know:

- how [signals](#signals) and events are related and triggered,
- how [responders](#responders) and responder chains are computed, and
- how [handlers](#handlers) are named, matched, and invoked.

The rest of this document covers these three elements in detail.

<a id="signals" href="#"></a>
## Signals

Signals are TIBET's answer to Events in native JavaScript. In TIBET when you
want to notify observers that something has happened you trigger a signal. When
a native event has occurred TIBET automatically wraps it in a Signal and
triggers it.

All event-handling in TIBET (other than low-level work done by the Event Tap)
is actually Signal handling. All handlers invoked by TIBET take a Signal as
their first parameter, even handlers whose ultimate goal is to process a native
event.

### Signal Types

The TIBET Signal hierarchy is quite large but there are three branches which
matter most:

- Generic signals
- Event signals
- Exceptions

##### Generic Signals

In TIBET you can create a generic signal from nothing but a string:

```js
"Foo".fire();
```

That's it. Using the `fire()` method on a string converts that string into a
Signal instance with a `signalName` matching the string. The fire method then
queues the signal with the Event Hub. Any matching handlers in the responder
chain will be invoked.

```js
//  This assumes that APP.TestApp has been created as a subtype of
//  TP.core.Application.
APP.TestApp.defineHandler('onFoo', function(signal) {
    console.log('Got a Foo signal: ' + TP.dump(signal));
});
```

Signals created from strings for which no previous Signal type exists leverage
the generic Signal type's `signalName` property to spoof their type. Such
signals are extremely useful since they keep subtype creation to a minimum.

If your signal will have custom behavior, or needs to inherit from a specific
Signal supertype, you can use `defineSubtype()`:

```js
HelpSignal.defineSubtype('HintRequest');
HintRequest.fire();
```

Here we've created a subtype of `HelpSignal` named `HintRequest`. Using the
`fire()` method of the signal type triggers firing of an instance of that type.
Here we're triggering a `HintRequest` instance with an empty origin, payload,
etc.
Still, any matching handlers in the current responder chain for `HintRequest`
will be invoked in response.

Most non-DOM signal types use 'Inheritance' dispatch policies. In our example
handlers for `HintRequest` will be checked first, then handlers for `HelpSignal`.
This chain continues through the top-level `TP.sig.Signal` type (unless a
subtype truncates it):

```js
//  Note that it is possible to omit the 'TP_sig_' prefix for brevity in method
//  names if the signal type exists in the 'TP.sig' namespace.
onHintRequest -> onHelpRequest -> onRequest -> onSignal
```

Inheritance firing allows handlers to be invoked in most-specific to
least-specific order which can be extremely useful in certain design patterns.

##### Event Signals

Event signals are the subset of Signal types which wrap native Events. There's
an EventSignal subtype for each Event type and the methods on these signal types
ensure cross-container Event differences are handled properly.

You don't normally create and fire an Event signal yourself, they're created by
the signaling system after the low-level Event is captured by the Event Tap.

That said, you can create and fire EventSignals for unit tests, functional
tests, or automation scripts. Doing so will cause a synthetic event to be
constructed and wrapped. Any handlers you've created will be unaware of the
difference.

In this example we've triggered a ClickEvent (TIBET's wrapper for a native Click)
providing x and y data for the click.

```js
TP.sig.ClickEvent.fire(TP.hc('x', 123, 'y', 456));
```

We can then provide a handler for that on the Application object, for instance:

```js
//  This assumes that APP.TestApp has been created as a subtype of
//  TP.core.Application.
APP.TestApp.defineHandler('onClickEvent', function(signal) {
    console.log('Got a click event: ' + TP.dump(signal.getEvent()));
});
```

Event signals use DOM-related responder and dispatch policies by default to
maintain consistency with how native events fire.

##### Exception Signals

JavaScript includes a try/catch mechanism triggered by the `throw()` call. This
low-level error-handling mechanism is extremely useful but it is limited in that
you can't recover and continue from a throw call. TIBET Exceptions are
different.

TIBET includes a signal-based Exception subsystem that relies on a hierarchy of
Signal subtypes rooted at Exception. When you encounter a problem in your TIBET
code you should `raise()` an Exception instead of throwing an Error:

```js
this.raise('FileAccessException', ...);
```

The `raise()` call is a wrapper which fires exception signals. Handlers in your
code are invoked to handle the Exception as with any Signal type. If any handler
invokes `preventDefault()` the exception is considered handled, otherwise a
`throw()` call is made.

```js
//  This assumes that APP.TestApp has been created as a subtype of
//  TP.core.Application.
APP.TestApp.defineHandler('onFileAccessException', function(signal) {
    var exception = signal.getException();

    console.log(signal.getSignalName() + ': ' + TP.dump(exception));

    // For demo purposes, consider this exception handled. As a result the
    // system will not throw('FileAccessException');
    signal.preventDefault();
});
```

By using signaling to support exception handling TIBET gives you a way to
perform comprehensive and recoverable error handing. Exceptions don't
immediately imply the call sequence will be terminated and the call stack
'blown' as with try/catch.

### Signal Data

Generic signals are typically triggered using the `fire()` call. Event signals
are typically triggered in response to low-level Event traps in the Grid.
Exceptions are typically triggered via `raise()`.

In all three cases TIBET uses a variation on the old "Who, What, Where, When,
Why, How?" model with respect to the information it likes to have regarding
a particular signal instance:

- Who:   The origin of the signal in TIBET terms. For DOM signals, this is the
target.
- What:  The signal name/type (and potentially an underlying Event or Error).
- Where: Optional grid endpoint identifier (JID - explained below) for
distributed signaling.
- When:  Timestamp for the signal. Created automatically.
- Why:   Payload information. Metaphor collapse imminent ;).
- How:   Responder/Dispatch policy specification. Literally how to process.

Generic signals typically use a combination of origin and signal type, although
origin is usually implied by the method call itself. If the signal needs to
communicate other data that can be passed to the `fire()` call, whose parameters
define the signal payload:

```js
//  Fire a signal from an object ('who', which becomes the origin) and include
//  payload data. Notice the parameters here are 'what' and 'why'. 
this.fire('Foo', TP.hc('bar', 1, 'baz', 2 ));
```

Event signals contain the original Event object in addition to any optional
payload. The origin is set to the DOM `target` if there is one. Otherwise any
information from the Event which might provide a meaningful origin is used.

Exceptions raised outside of a try/catch typically contain a payload with an
error message and contextual data on the error. Exceptions raised within a
try/catch typically contain the Error instance in addition to their payload.

```js
// NOTE: Strings for Exceptions are automatically localized.
this.raise('InvalidParameter', TP.hc('msg', 'Age cannot be negative.'));
```

Once a signal has been triggered the signaling system takes over to find
appropriate responders and handlers.

<a id="responders" href="#"></a>
## Responders

Responders are objects whose methods make up the set of potential 'targeted
queries' for signal dispatch in TIBET.

Responders are organized into 'responder chains'. These chains are dynamically
traversed and queried during application operation and lookups are performed on
them depending on the context of the query (i.e. signal dispatch, data binding,
etc.).

By way of example, let's look at the most common usage of responder chains in
TIBET: determining the handler to execute when an event (signal) is dispatched
from the GUI into the rest of the application logic.

### Responder chains in signal dispatch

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

Now imagine a user clicks the mouse on the `help-button` button.

Using normal W3C DOM event handling the objects which can respond to that click
are:

```js
button -> form -> div.content -> body -> html -> document
```

Now, many of these elements very well might not have a 'click' handler
installed, but the point is that any of them could.

This chain is a simple form of what we would call a 'responder chain'. This
responder chain happens to follow the W3C event model of beginning at the
document, traversing down to the target of the event, and then back out to the
document - and looking for event handlers at each level.

Given DOM capture/at-target/bubble behavior the full responder chain would be:

```js
document -> html -> body -> div.content -> form     (the capture phase)
button                                              (the 'at target' phase)
form -> div.content -> body -> html -> document     (the bubble phase)
```

If you're a Web developer, this is a mechanism you're quite likely familiar
with.

### Computing the responder chain

There are a variety of ways to compute the responder chain in a TIBET
application.

How it gets computed depends on two factors:

- The ***origin*** of the signal
- The ***type*** of the signal

In the example above, you might think of the responder chain as one that
'follows the DOM standard of traversing each element, looking for a handler'.
And, in fact, one of the 'responder policies' in TIBET is indeed `DOM`.

It is important to note that, given how Event Taps work (described in
[Grid](The-TIBET-Grid)), TIBET intercepts all Event dispatch and handles it via
the responder chain mechanism itself. And even though this might seem redundant,
by taking over the process of DOM computation and dispatch, TIBET is able to
simulate precise capture/bubble semantics even in the face of things like
'opaque markup'. Note that, for standard HTML elements, TIBET's responder policy
defaults to `DOM` so behavior is consistent with how native eventing works.

#### Opaque markup

When using custom tags, there are other, more efficient, responder policies used
rather than the `DOM` policy. Custom tags often want portions of their child
content to appear opaque (this is sometimes referred to as the 'shadow DOM'). In
these cases TIBET defaults to a policy we call `Controller`, which relies not on
DOM containment but on Controller-level containment.

Let's look back at that HTML, but this time assume the `div`/`form`/`button`
elements are there because of a custom tag (`help:form`) which renders those as
part of its responsibilities as a widget:

```html
<html>
<head>
  ...
</head>
<body>
  <header>...</header>
  <div t:tag="help:form">
    <form>
      <button class="help" id="help-button">Help</button>
    </form>  
  <div>
  <footer>...</footer>
</body>
</html>
```

Using a `Controller` policy TIBET would compute a responder chain of:

```js
Application -> URI      (the capture phase)
help:form               (the 'at target' phase)
URI -> Application      (the bubble phase)
```

As you can see, this is much more focused on where functionality is most likely
to reside and on where you _want_ it to reside in terms of organizing your
application's components and controllers.

But even when TIBET uses a standard-browser `DOM` responder policy, there's
still a powerful twist.

### Tags are Responders

In TIBET every element, including the native HTML elements, has a matching type.
Knowing that each native element maps to a type allows TIBET to dispatch events
to tag types, not native elements.

For example, there are 5 obvious types where you might find a handler method for
our previous example's button click. Here they are, again in dispatch order:

```js
TP.html.document -> TP.html.html -> TP.html.body -> TP.html.div -> TP.html.form (the capture phase)
TP.html.button                                                                  (the 'at target' phase)
TP.html.form -> TP.html.div -> TP.html.body -> TP.html.html -> TP.html.document (the bubble phase)
```

These native tag types are built-in and they provide consistent API for
interacting with the underlying native elements they wrap. For example, all tags
implement a `getValue()` call which returns their value attribute, their child
content, or some other value depending on the tag type. HTML `select` tags are
an example of a tag which provides custom `getValue()` processing.

As an aside, there's a sixth less obvious place to find our click handler:
`TP.core.Mouse`.

When TIBET computes responders it considers not only the event **origin** (in
this case our button element) but the event **type** (in this case a mouse
click). For mouse events TIBET has a special type, `TP.core.Mouse`, which can
manage common handlers. For keyboard events it is, as you might imagine,
`TP.core.Keyboard`.

Unfortunately, this mechanism still doesn't really tell us where to put our
signal handler. It is unusual to extend a native tag type since their behavior
is relatively fixed by the specification and should remain so (i.e. you wouldn't
want to put handlers for all of your button clicks across the entire application
on the `TP.html.button` type - that would be ridiculous).

Given that we don't want to directly alter a native tag type to install a click
handler what other options do we have?

### Application is a Responder

In order to support customization of a simple application, TIBET adds an
instance of an application-specific subtype of `TP.core.Application` type to the
responder chain. This type is always given an opportunity to handle any signals
for your application regardless of their source or type. 

So you could imagine that, for a DOM-policy capture/bubble, the responder chain
might look like:

```js
Application -> document -> html -> body -> div.content -> form (the capture phase)
button                                                         (the 'at target' phase)
form -> div.content -> body -> html -> document -> Application (the bubble phase)
```

This isn't entirely accurate, but is good enough for our purposes now (see below
for what the responder chain would actually look like in this case).

Imagine that, for our sample application, we have created a subtype of
`TP.core.Application` called `APP.TestApp`:
```js
TP.core.Application.defineSubtype('APP.TestApp');
```

This simple application (which has very little complexity) could have an signal
handler for our Help button click registered like this:

```js
APP.TestApp.defineHandler('onClickOfHelpButton', function(signal) {...});
```

(See the discussion on handler naming below for more information on how this
handler name is formed).

If we want to reuse that handler all we need to do is reuse our Application
extension. We don't have to rely on the `HelpButton` object existing, nor do we
care if it ceases to exist. Likewise we don't have code mixed into the UI or
placed, unnamed, into some random source file. Any application which triggers
`Click` events from a `HelpButton` origin can reuse this handler.

Keep in mind, since everything is string-based in TIBET, you can trigger that
handler using nothing more than:

```js
TP.sig.ClickEvent.fire('HelpButton');
```

or
   
```js
'HelpButton'.fire(TP.sig.ClickEvent);
```

What if our Application isn't quite so simple and we need to organize our logic
by screen (or more accurately by URL)?

### URL is a Responder

For more complex applications, it is often useful to divide the functionality
into 'screens'. In Web applications, these screens are often referenced by a
URL and, therefore, it is logical to leverage this fact when computing responder
chains for larger applications.

TIBET has a mechanism whereby URLs can be 'routed' for when the user is
proceeding from one screen to the next. Therefore, it makes sense to unify these
two mechanisms to provide the overall organizing principle for complex,
multi-screen applications.

We already mentioned above that TIBET ensures your application controller is at
the end of any capture or bubble phases of signal dispatch. There's actually a
second object in TIBET which is also a part of responder chain computation:
TIBET's `TP.core.URI` type.

With TIBET the responder chain for DOM-policy capture/bubble for our example is
actually:

```js
Application -> URI -> document -> html -> body -> div.content -> form (the capture phase)
button                                                                (the 'at target' phase)
form -> div.content -> body -> html -> document -> URI -> Application (the bubble phase)
```

The specific ways in which a URI is mapped to a responder (aka routed) is
described in [TIBET Routing](TIBET-Routing). In essence a URI will typically
contribute the following objects to the responder chain:

- an action controller
- an optional subdomain controller
- an optional domain controller

Therefore, from most-specific to least-specific, the Application and URI types
end up contributing the following portions to the responder sequence:

```js
ActionController -> Application -> SubdomainController -> DomainController
```

In our case, assuming that our simple application did not add domain or
subdomain controllers and that we have one route (`http://localhost/Help`), the
real final chain works out to be:

```js
Application -> HelpController -> document -> html -> body -> div.content -> form (the capture phase)
button                                                                           (the 'at target' phase)
form -> div.content -> body -> html -> document -> HelpController -> Application (the bubble phase)
```

With this in mind, and assuming our action controller for a Help action is the
`APP.HelpController` type, we can put our help button handler where it probably
belongs:

```js
APP.HelpController.defineHandler('onClickOfHelpButton', function(signal) {...});
```

This would give us a 'final type chain' of:

```js
APP.Application -> APP.HelpController -> TP.html.document -> TP.html.html -> TP.html.body -> TP.html.div -> TP.html.form (the capture phase)
TP.html.button                                                                                                           (the 'at target' phase)
TP.html.form -> TP.html.div -> TP.html.body -> TP.html.html -> TP.html.document -> APP.HelpController -> APP.Application (the bubble phase)
```

Note that while we've refined the organization and reusability of our code we
haven't changed the markup, a routing table, or any other code. We can move our
handlers between responders and their delegates in ways that make the most
sense for reuse with a minimum of maintenance overhead.

### Explicit Responders

Let's say we want to reuse a controller which wouldn't normally be in the
responder chain for an event. For example, our general purpose
`APP.HelpController` might not be active if the current URL isn't pointing to
the `help` action.

We have at least two options: map the controller in markup, or make it a
responder 'delegate'.

##### Markup-Driven Responders

If we want to use a controller with respect to a small subset of markup we can
just say so on the elements in question. In the example below the button will
redirect responder operations to a 'HelpController' rather than to the default
`html:button` type:

```xhtml
<button ev:observer="HelpController"/>
```

Using the standardized XMLEvents `ev:observer` attribute we can tell TIBET's
responder computation logic to compute a different responder (aka observer) when
it sees events arrive at, or originate with, this element. 

##### Responder Delegates

What if we have a reusable controller we want to use as a backstop for all kinds
of events? Or we don't have access to the right markup location to add our
`ev:observer` attribute because it's buried in a third-party widget template?

The solution is to make our reusable controller a responder delegate. In other
words, we tell a responder on the normally computed chain to check in with our
controller before assuming it can't handle a particular event:

```js
//  Make a subtype of TP.core.Application
TP.core.Application.defineSubtype('APP.TestApp');

// Define the controller subtype for Help and a signal handler.
TP.core.Controller.defineSubtype('APP.HelpDelegate');

//  Add the handler
APP.HelpDelegate.defineHandler('onClickOfHelpButton', function(signal) {...});

//  Make the controller a responder delegate for the application.
APP.TestApp.addResponder(APP.HelpDelegate);
```

Any object which implements the `TP.core.ResponderAPI` (`addResponder`,
`removeResponder`) can have one or more delegates which give it additional
functionality without impacting inheritance.

### State-specific Responders

The responder delegate approach can be used very effectively to support
state-specific responders. 

TIBET includes a general purpose signal-driven state machine subsystem. Using
this system your application components can signal state changes which are
picked up by the system and forwarded to the current responder chain.

When your application controller sees a StateChange event it can respond by
swapping its current delegate set for one specific to the new state. This
approach allows you to maintain separate controllers for different states.

### Custom Tags as Responders

We touched briefly on the idea of tag types as event responders. We believe
that's the approach you should typically consider first since it has the most
impact on long-term reuse, ease-of-development, and maintainance.

Let's say our simple `html:button` isn't good enough. We want special CSS
styling, localized content for the 'Help' text, custom event handling, etc. And
we want to be able to reuse that functionality across multiple screens and
applications.

So, we want a button - but a special one.

In TIBET you can subtype `html:button` using the `defineSubtype()` call: 

```js
'html:button'.defineSubtype('help:button');
```

That one declaration means you can now replace `html:button` elements with
`help:button` elements. Without any additional work on your part, they'll behave
identically to html:button. Our `help:button` _isa_ `html:button`:

```xhtml
<help:button>Help</help:button>
```

We don't need to define an ID since we don't need to directly access this button
by ID to register event handlers. Likewise we don't need to specify a class
because all custom tags are easily addressable in CSS via 'namespaced element'
rules: 

```css
help|button {
    background-color: orange;
}
```

We can create a reusable click handler for our `help:button` tag using:

```js
'help:button'.defineHandler('onClick', function(signal) {
    signal.stopPropagation();
    console.log('Help button clicked!');
});
```

Thanks to responder chain filtering TIBET will never trigger our handler for
clicks on other elements. More to the point, TIBET doesn't need us to register
our handler. Any events on our element are automatically routed to the tag type.

If you put a dozen `help:button` tags in your page none of them need individual
IDs and yet every one of them will trigger the proper handler. TIBET
automatically matches elements to their tag types regardless of the specific
event in question. Longer handler names containing origin data are rarely needed
when you're leveraging custom tags.

This process of creating a new tag subtype can be done to any level or degree.
Create a subtype of `help:button` with unique style or content and the inherited
handler will still be invoked just as you'd imagine. Override it and you'll see
the variation specific to your subtype execute. It 'just works' thanks to
TIBET's OO layer. 

Best of all you now have a modular package you can share across applications or
with others via the [Tag Store&trade;](The-TIBET-Tag-Store). If you bundle
up your tag's JavaScript, template (not used in this example), and CSS you can
publish your extension so anyone can leverage your tag in their applications.

## Responder Recap

Here are the key points to keep in mind relative to responders:

1. Responders are the objects whose methods make up the set of potential
handlers for an event.
2. Responder chains are ordered sequences of responders.
3. Responder policies (strategy-pattern) functions are used to compute the
chains.
3. Responder policies are selected based on both signal origin and signal type.
5. Application and URI are in _every_ responder chain result set.

With that recap in mind let's move on to the last piece of the puzzle: Handlers.

<a id="handlers" href="#"></a>
# Handlers

Handlers are functions which respond to events in the form of a Signal instance.
 
As we've been showing, TIBET 5.0 uses naming conventions rather than explicit
observe and ignore methods. This change has been adopted because experience
shows that for large applications ad-hoc registration ultimately leads to
unmaintainable code.

Relying on explicit handler naming conventions serve multiple purposes:

- make the code more self-documenting than a bucket of anonymous functions
- provide filtering metadata such as which states the handler supports
- support automated tooling for both searching and generating handlers

With these goals in mind the obvious question is "What is the naming
convention?"

### Handler Naming

There are three keys for any signal handler name:

- signal name
- signal origin
- application state

These three keys define the axes along which handler lookup/filtering is done.

Each of our keys is assigned a prefix (`on`, `Of`, and `When` respectively) so
the verbose form of every handler method name is:

```js
on{signal}[Of{origin}][When{state}]
```

That might be a bit hard to process so let's look at a few concrete examples:

```js
onClick                     => Any click which finds this responder.
onClickOfHelpButton         => Any click of id HelpButton for responder.
onClickWhenHelp             => Any click in Help state for responder.
onClickOfHelpButtonWhenHelp => Clicks in Help state of HelpButton....
```

The 'on' prefix is required for all handlers. Both the origin and state portions
are optional but they should follow the order given when they are both present
(Of before When). The keys themselves are always title-cased as needed.

As you might imagine, depending on your signal names, origin names, and state
names TIBET's naming convention can lead to some long handler names. One might
answer: "So? Explicit method names are actually the point in our mind." The
longer (and less flippant ;-)) answer is keep reading - they can be shorter,
particularly when you're leveraging custom tags and the responder chain
properly.

Before we get to that, though, there's a more pressing concern.

The naming convention as discussed so far works fine for single events, single
origins, and single states. What if you want to observe every event from a
particular origin? Or every click regardless of origin? Or click events for
multiple states?

### Synthetic Handler Names

Before we look at specific examples of how to deal with more advanced handler
mappings let's take a moment to review how TIBET processes signal names.

As we've mentioned earlier each signal has a type and an origin. In addition,
the application has a current state. The result is that for every inbound signal
TIBET can manufacture a synthetic handler name using our general form:

```js
on{signal}[Of{origin}][When{state}]
```

For our help button click, assuming we're in the Help state, that would be:

```js
onClickOfHelpButtonWhenHelp
```

This handler name represents the most specific name possible for a handler
suited to process our HelpButton Click event.

Keeping this synthetic handler name in mind, we can look at how TIBET manages
advanced handler naming and matching.

### Handling Multiple Events

Handler names require use of the filter prefixes (on, Of, When) but the
individual values can be embedded regular expressions. For example you can
observe all events which reach a help:button responder by using:

```js
'help:button'.defineHandler('on*', function(signal) {
    console.log('help:button signal name: ' + signal.getSignalName());
});
```

In this case the handler will explicitly match any signal name (and implicitly
match all origins and states). As a result the console will log the specific
signal names for every event which has `help:button` as a responder.

You can also filter by more restrictive names such as:

```js
// Observe all key events: keyup, keydown, keypress.
'help:button'.defineHandler('onKey*', function(signal) {
    console.log('Got a key event!');
});
```

or perhaps simple alternatives for the signal via:

```js
// If the user Hovers or Focuses run this handler.
'help:button'.defineHandler('on(Hover|Focus)', function(signal) {
    console.log('Got a hover or focus event!');
});
```

The only caveat is your choice of regex should consider matching the synthetic
handler name built for the event. 

What does that mean exactly?

##### Handler Name Expansion

During registration TIBET takes each handler name and fully expands it. In other
words, TIBET breaks it apart by filter prefix, and fills in wildcards for any
missing pieces. So an 'onClick' handler is registered as 'onClickOf*When*'.

TIBET uses the fully-expanded handler names (which are regular expressions) and
runs them against the synthetic handler name (onClickOfHelpButtonWhenHelp). If
the handler name regex matches then the handler is potentially valid for the
event.

The fact that TIBET handler names are ultimately regular expressions means that
TIBET has a list of all patterns which it can run against the current event's
synthetic handler name. If that search returns no matches the event has no
handlers. This check is essentially what the zero-interest pre-filter portion of
the Event Tap does prior to queuing events with the Hub. Since regex matching is
exceptionally fast this check is extremely quick.

### Handling Multiple Origins

Observing events from any origin is equally easy as long as you keep the
responder chain implications in mind.

Here we're observing Click events from any origin in the DOM but we have to make
a couple minor changes:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
APP.TestApp.defineHandler('onClickOf*', function(signal) {
    console.log('click event at: ' + signal.getOrigin());
}, true);
```

First, notice that we assign the handler to an object which is in the responder
chain. Since responder chain filtering is always active only the document or one
of our Application or URI controllers will suffice.
 
Second, we provide `true` as a final parameter to define this as a capturing
handler. The capture flag is required in this case. If elements chose to stop
propagation of their click events, our high-level handler might never see them.

As with signal name, you can filter using more descriptive regular expressions:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
APP.TestApp.defineHandler('onClickOfHelp*', function(signal) {
    console.log('Got a click on a help-related control!');
}, true);
```

### Handling Multiple States

State-specific filtering follows the patterns outlined for signal name and
origin. For example we can implement application-wide click processing while in
a hypothetical Help or Blame state with:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
APP.TestApp.defineHandler('onClickWhen(Help|Blame)', function(signal) {
    TP.todo('Show help/blame for the control as: ' + signal.getOrigin());
    return;
}, true);
```

As with all handler matching just be aware of the necessity to create a valid
regular expression as the overall handler name, one which can properly escape
any overlap with the 'Of', and 'When' prefixes used by TIBET.

### Reusing Handlers

If you find that the regular expression approach isn't adequate for your needs,
or the regular expressions are becoming too unweildy or unmaintainable, you have
one other option: reuse the handler by assigning it to more than one explicit
name.

Here we assign the same handler function to clicks in the Help and Blame states:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
var handler = function(signal) {...};
APP.TestApp.defineHandler('onClickWhenHelp', handler);
APP.TestApp.defineHandler('onClickWhenBlame', handler);
```

If you don't have access to the initial function handle you can look it up:

```js
var handler = MyApplication.getHandler('onClickWhenHelp');
APP.TestApp.defineHandler('onClickWhenBlame', handler);
```

In this latter case we add the handler returned via `getHandler()`, effectively
registering it under both names even though we may have had no hand in it's
initial definition.

## Handler Recap

Here are the key points to keep in mind relative to handlers:

1. Handlers are functions which respond to events in the form of Signal
   instances.
2. Handler names use 'on', 'Of', and 'When' for type, origin, and state.
3. Handler names are regular expressions used to match the current event.
4. Handlers can be mapped to one or more unique names for reusability.
5. Handlers must reside on a responder or delegate in the responder chain.

So far we've used very explicit event names, basically those provided by the
container itself. There's a better way to construct your applications for reuse
and maintainability though. In particular, by using better event names.

# Semantic Events

The Event objects created by the native environments of both client and server
are powerful, but they lack any kind of semantic meaning with respect to
applications. A 'click' is a 'click' is a 'click'. A key-up is a key-up. Etc.

Unfortunately, a one-event-fits-all approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like HelpRequest not Click.

### Default Signal Mapping

When an event is triggered from an element both the element's tag type and the
event's signal type are queried to determine how things should proceed. One of
these queries is "What signal name should be used?"

Signal name translations are provided by methods whose default behavior is to
look in a map of event names to signal names. For each tag/signal pair it's
possible to either update the map or to simply override the query method to
provide the information that's correct for your circumstances. An example of
where this kind of mapping is extremely valuable is accessibility.

TIBET's Activate signal is a translation of any event which can cause a control
to activate (click and certain keyboard events). Mapping to semantic events
provides a lot of power for very little effort by making things more accessible
and maintainable.

Going back to our previous example of a click on a Help button we could use:

```js
Application.defineHandler('onActivateOfHelpButton', function(signal) {...});
```

This is a far more accessible handler since it's not tied to how the control
activated, just the fact that it _was_ activated. On a custom-tag version we'd
have simply `onActivate`.

Some transformations from low-level event names to higher-level semantic names
are built-in. Activate is an example. But what about more application-level
events? How do we get our various controls to signal what we want semantically?

### Markup-Based Signal Mapping

Since semantic events are just as important to maintainability in our mind as
semantic markup we wanted to be able to quickly and easily map native events to
more semantic names directly from within markup.

We accomplish this using a custom `on:` namespace. When an `on:{event}`
attribute is used, events with the attribute name are remapped to the
attribute value.

The following markup tells TIBET you want to allow click events from the Help
button to pass through the event filter as HelpRequest events:

```xhtml
<button id="Help" on:click="HelpRequest">Help</button>
```

By translating events into semantic events you not only optimize event dispatch
you dramatically improve the readability and maintainability of your code.

Instead of dozens of `onClick` methods which are harder to disambiguate you can
have `onHelpRequest`, `onAboutRequest`, and other semantic events which could be
triggered by a wide variety of means other than via a mouse click. The result is
code that's far more granular, literate, and easy to maintain. 

# Change Notification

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

### Responder chains in change notification

Much like how signal dispatch uses responder chains to determine which objects
to query for handlers, TIBET's change notification mechanism uses responder
chains for a feature called 'auto-binding' (one of a number of ways to bind data
from GUI to model objects). While the [TIBET Data Binding](TIBET-Data-Binding)
documentation has much more discussion on this feature, let's take a quick peek
at how it works here.

Since the core of TIBET's data binding mechanism, via change notification,
relies on signaling it is easy to imagine that the auto-binding feature would
work much the same way as the rest of signal handling as described above. The
`TP.sig.Change` signal type is just a subtype of the core `TP.sig.Signal` type
and can be processed by the current responder chain policy as any other signal
would be.

So, to set up a change notification from the markup represented by this GUI:

```xhtml
<input type="text" id="lname" on:change="LnameChange"/>
```

down into the model, we simply add this handler to our subtype of Application
(the Application is serving as the model in this trivial application):

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
//  NB: This method could have also been named 'onChangeOfLNameInput' - see
//  below as to why naming it this (more generic) version is desirable in this
//  case
APP.TestApp.defineHandler('onLNameChange', function(signal) {
    var value;
    //  This gets the new value from the signal
    value = signal.get('value');
    this.set('lname', value);
});
```

Conversely, to set up an auto-binding from the model back to the GUI (for a full
'two way' binding), we can do this (again, we assume here that we're storing
model data right on the Application object for our trivial app):

```js
//  Note that this works because 'lname' is an attribute on the object - in this
//  case the Application object - itself.
APP.TestApp.defineHandler('onLNameChange', function(signal) {
    var value, field;
    //  This gets the new value from the signal
    value = signal.get('value');

    //  TP.sys.uidoc() returns the TIBET wrappered document of the current UI
    //  'canvas' (i.e. active screen) and then 'getElementById' returns a TIBET
    //  wrappered element which implements a TIBET API
    field = TP.sys.uidoc().getElementById('lname');
    field.set('value', value);
});
```

Because both handlers are named 'onLNameChange', it is also possible to use a
shortened form of two-way binding by consolidating these handlers:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
APP.TestApp.defineHandler('onLNameChange', function(signal) {
    var value, field;
    //  This gets the new value from the signal
    value = signal.get('value');

    //  TP.sys.uidoc() returns the TIBET wrappered document of the current UI
    //  'canvas' (i.e. active screen) and then 'getElementById' returns a TIBET
    //  wrappered element which implements a TIBET API
    field = TP.sys.uidoc().getElementById('lname');

    //  We can set both in this handler. And, although TIBET will eventually
    //  'settle out' change notifications by doing value comparison (and thereby
    //  avoiding infinite recursion), we can also pass 'false' as a third
    //  parameter here to avoid signaling 'Change' in the first place.
    field.set('value', value, false);
    this.set('lname', value, false);
});
```

Because the change can come from either 'direction' here (GUI to Model or Model
to GUI), and will always be triggering the `onLNameChange` handler, the same
handler can serve both directions.

That's it. A very easy (if manual) way to establish a two-way binding. The TIBET
data binding documentation has many more examples that show more sophisticated
(and more sugared) mechanisms to bind data in TIBET - bindings that are all done
in markup with no JavaScript, etc. Auto-binding is a useful technique to build
small applications with, though.

### AspectChange Notifications

When an object's `set()` method is invoked TIBET performs simple checks to see
if the inbound value matches the existing value. If so the operation is ignored.
If the value is going to change however, TIBET will capture the old value, the
new value, and the 'aspect' which is changing and trigger an `AspectChange`
signal. 

As with UI signals, Application and URI are a part of the responder chain for
`Change` signals. This means, regardless of the nature of the object undergoing 
a state change, the object's Change events can be managed by the Application or
URI controller.

##### Inheritance-Based Dispatch

Change events are typically dispatched using an Inheritance policy. This means
that the inheritance hierarchy of the signal is used to compute a signal name
that changes as the dispatch process unfolds. An example helps to illustrate.

Let's assume we update the phone number of an employee instance. The result of
that change is an `AspectChange` signal specific to the 'phoneNumber' aspect.
From a TIBET perspective the signal's inheritance hierarchy is computed as:

```js
TP.sig.PhoneNumberChange -> TP.sig.AspectChange -> TP.sig.Change
```

As the signal is dispatched TIBET looks for `onPhoneNumberChange` handlers,
followed by `onAspectChange` handlers, followed by `onChange` handlers. The
first handler to successfully handle the event wins and lookup is terminated.
This approach allows you to manage change at whatever granularity makes sense.

### URNs as Origins

There is no way to create an observation which relies on a direct object
reference in TIBET. This is by design since such references are a source of
memory leaks and maintenance overhead.

While there's no way to observe direct object references, you can observe
specific objects by using TIBET URNs. Every object in TIBET has a unique ID
expressed as a URN. Alternately, you can register an object under a public name
using a URN.

Let's say we want to build a simple master/detail screen that lets us view
details on employee records. The master portion of the screen is a simple table
of employee rows. When the user selects one of the rows we want to update the
details to reflect data from the currently selected employee record.

We can accomplish this using a TIBET URN (Uniform Resource Name).

##### URN Syntax Refresher

If you're not familiar with URN syntax the standard form is:

```js
urn:<NID>:<NSS>
```

In the specification the NID is the "namespace identifier" and the NSS is the
"namespace-specific string". When we create a URN in TIBET the default NID is
'tibet' and the NSS is set to whatever string you provide. The result is that we
can create a URN such as `urn:tibet:currentEmployee`.

In many places within TIBET we sugar this (which is a bit of a violation of the
standard) so that using `urn::currentEmployee` will effectively default the NID
to 'tibet'. You'll see us use `urn::*` in most of our documentation.

### URNs as ValueHolders

URN instances provide an easy way to mirror the common Smalltalk idiom of a
'ValueHolder', an object whose value changes over time which triggers a `Change`
event when it does. This is a common pattern for master/detail and other related
situations where the focal point for observation would normally change.

We start by registering a simple URN to serve as our ValueHolder via:

```js
var currentEmp = TP.core.URN.construct('currentEmployee');
```

A URN's name and ID are synonymous which makes them particularly well-suited to
serving as references to local JavaScript objects. If the URN provided already
exists the `construct()` call will return the existing instance. This latter
feature means that if you know the public name by which things are registered
you can access them from anywhere via the URN `construct()` call.

With our value holder URN in place, any time we want to set the current employee
to a different object (such as in our master table's `onClick` handler) we get a
handle to that URN and set its content:

```js
// Shorthand version of TP.URI.construct() to acquire our URN (note that we are
// *NOT* acquiring the object - the URN's resource).
var currentEmp = TP.uc('currentEmployee');

// Update content to be the latest emp record from the master table.
currentEmp.setContent(emp);
```

URI's `setContent()` method works just like `set()`, and signals `ContentChange`
(the aspect changing is the 'content'). The result is that any handler in the
responder chain watching for `ContentChange` from 'currentEmployee' will be
invoked. If we've implemented the following handler we'll be notified every time
the user clicks a new row and we can update our detail references accordingly:

```js
//  This assumes that 'APP.TestApp' is a subtype of 'TP.core.Application' as
//  created above
APP.TestApp.defineHandler('onContentChangeOfCurrentEmployee', function(signal) {
  // Update the detail form with data from signal.getPayload().
});
```

By using URN instances with well-known names you can easily connect observers
to their data sources. This approach maintains a key level of indirection
and isolation since no direct object references ever exist between components.

## Change Notification Recap

- Any object is capable of signaling `Change` (no special 'Model' type is
  needed).
- Change notification is done in TIBET via Signaling, which means it can
  leverage all of the power of responder chains and inheritance.
- Change notifications are triggered in TIBET by using the `.set()` method on
  any object.
- Change signals are generated based on the 'aspect' of the object that changed
  (i.e. <obj>.set('lastName', 'Smith') would trigger a 'lastNameChange' signal).
  These signals inherit from `TP.sig.AspectChange`, which inherits from
  `TP.sig.Change`.
- URNs are useful as 'value holders' - objects which allow their contents to
  change and will, in fact, signal `TP.sig.ContentChange` when they do. These
  objects are available throughout the system using the TP.core.URN type.
