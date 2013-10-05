Signaling in TIBET is central to how everything works. The infrastructure to
make signaling efficient is provided by [The Grid](The-TIBET-Grid), a subset of
signal-related functionality woven into the various layers of the TIBET kernel.

Everything presented in this document assumes you're familiar with the basic
components of the Grid and how they work to provide a solid foundation for
signal-based application development. If you're not you should take a few
minutes to read over that wiki content before continuing.

In this document we focus on higher-level aspects of signaling, specifically
those which relate to how you write code to leverage the Grid and its features.

Two things are central to understanding TIBET signaling and development:
responders and handlers.

# Responders

One of the primary goals of TIBET's approach to web development is to force a
convention-over-configuration model which keeps your code organized for both
large-scale applications and easy reuse across multiple applications.

A key aspect of this approach is what we refer to as the "responder chain".

As described in the Grid documentation, when a low-level event is triggered the
event name and event origin are used to determine which policy should be used
to compute responders, objects whose handlers may be appropriate for the event.

Assume we have the following simple HTML and the user clicks the button:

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

With the typical DOM responder policy (which follows the containment hierarchy)
objects which can potentially respond to that event are:

    button -> form -> div.content -> body -> html (aka document)

In particular, with capture/bubble your responder chain would actually be:

    document -> body -> div.content -> form -> button
    button -> form -> div.content -> body -> document

This is the mechanism we're all most familiar with, but since tags don't map to
anything in particular in most frameworks the question where to look for event
handlers is an open-ended one. The handlers could literally be anywhere. As a
result application code becomes disorganized and hard to maintain or reuse.

### Tags are Responders

TIBET's first change to the status quo is that every tag, including the built-in
HTML tags, has a matching type. As a result of TIBET's tags-are-types model and
responder chain enforcement there are 5 obvious places you might find a handler
for our button click event:

    html:document
    html:body
    html:div
    html:form
    html:button

We don't really want to add methods to those elements simply to handle button
clicks and doing so wouldn't really reflect good factoring practices. We could
create custom tags to solve this problem (and we'll get to that shortly) but for
now we should be able to do something even quicker.

### Application is a Responder

TIBET's second change to the status quo is the addition of an ever-present
Application type. This type is always given the first and last opportunity to
handle any events for your application.

A simple application with very little complexity could have an event handler for
our Help button click registered via:

    Application.addHandler('onClickOfHelpButton', function(s) {...});

This is adequate to provide a handler for our help button. If we want to reuse
that functionality all we need to do is reuse our Application extension. We
don't have code mixed into the UI or scattered into some page-specific file.

For slightly more complex situations we can place the handler on a separate
controller type and assign that type as a responder for the application:

    // Define the controller and handler.
    Controller.addSubtype('HelpAppController');
    HelpAppController.addHandler('onClickOfHelpButton', function(s) {...});

    // Make the controller a responder delegate for the application.
    Application.addResponder(HelpAppController);

What if our Application isn't quite so simple and we need to organize our logic
by "screen" rather than by application? We can use our knowledge of the Grid's
ResourceRequest processing to help.

### URI is a Responder

TIBET's third change to the status quo is the conversion of routing into event
handling. This final shift is accomplished by using the URI type as part of
every responder-chain computation.

We already saw how TIBET makes sure that your application controller is at the
end of both the capture and bubble phases of dispatch for all events. There's a
second object in TIBET which is also effectively hard-coded into the responder
chain computation: TIBET's URI type.

With TIBET the default DOM responder chain is actually:

    Application -> URI -> document -> body -> div.content -> form -> button
    button -> form -> div.content -> body -> document -> URI -> Application 

As discussed in the Grid documentation, if we assume our page is being vended
from http://tibet.technicalpursuit.com/help we know in that case our URI
responder chain (as computed with the help of the URI type) is really:

    Application -> TibetTechnicalpursuitCom -> TechnicalpursuitCom -> 
        HelpController -> document -> body -> div.content -> form -> button

With this knowledge we can put our help button handler where it belongs:

    HelpController.addHandler('onClickOfHelpButton', function(s) {...});

Note that while we've refined the organization and reusability of our code we
haven't changed the markup. We can move code around in ways that make the most
sense for how we want to reuse and maintain it. That's the power of TIBET's
approach in a nutshell.

# Custom Tags are Responders

Let's say our simple html:button isn't good enough. We want special CSS styling,
localized content for the 'Help' text, custom event handling, etc. And we want
to be able to reuse that functionality across multiple screens and applications.

The simple answer is to create a custom tag.

In our case we want a button, but a special one. So we subclass html:button via:

    'html:button'.addSubtype('help:button');

Instead of \<button id="help_button" class="help"\>Help\</button\> you can now
put the following custom tag in your pages:

    <help:button/>

You don't need to provide the id, class, or button content since your tag type
can handle all those for you when it renders.

You create a simple onClick handler for the help:button tag using:

    'help:button'.addHandler('onClick', function(s) {
      s.stopPropagation();
      console.log('Help button clicked!');
    });

Thanks to responder-chain filtering TIBET will never trigger that handler for
clicks on other elements in the DOM. Likewise, it won't trigger other onClick
handlers for the button's event since the handler ensures the signal will not
propagate up the responder chain.

Also note that TIBET doesn't need you to register that function as a handler for
the button. If you put a dozen help:button tags in your page none of them need
you to do anything else, and yet every one of them will trigger the proper
handler. TIBET automatically matches tags to their types for events of any type.

Create a subtype of help:button with unique style or content and the inherited
handler will still be invoked just as you'd imagine. Override it and you'll see
the variation specific to your subtype execute instead. It all "just works".

Best of all you now have a modular package you can share across applications or
with others via the [TIBET Tag Store&trade;](The-TIBET-Tag-Store).

### Explicit Responders

What if we want to reuse responder logic but don't want to create a custom
tag? Or we want to use the responder logic across tags? 

Easy enough. We can assign a specific responder in the markup to override the
default of using the tag type. In the example below the button will delegate
responder operations to a 'HelpController' rather than html:button:

    <button t:respond="HelpController"/>

By giving the button an attribute we can tell TIBET's responder computation
logic to take a different direction and route to the HelpController type when it
sees events arrive at, or originate with, this element.

# Signal Handlers

As mentioned in the Grid documentation, TIBET 5.0 uses naming conventions rather
than explicit observe and ignore methods as in older versions. These conventions
have been adopted because experience shows us that for large applications doing
ad-hoc registration ultimately leads to unmaintainable code.

A second consideration for working with TIBET is that handlers are not invoked
with the native event object, instead they're invoked with a TIBET Signal
instance which encapsulates the original native event (if there is one).

This latter consideration is why we typically refer to handler methods as
"signal handlers", not "event handlers". This might seem like semantics but it's
an important distinction if you recall that a true JavaScript Event object is
not a requirement for signaling in TIBET. 

Once a responder chain is identified TIBET is going to rely on handler names
to help it decide which handlers to actually invoke. The question then becomes
"How do I name my handlers?"

### Handler Naming

There are essentially three keys for a signal handler name: signal name, signal
origin, and state. By default each of these is assigned a prefix (on, Of, and In
respectively) so that the verbose form of every handler method name is:

    on{signal}[Of{origin}][In{state}]

That might be a bit hard to take in all at once so let's look at a few examples:

    onClick                     => Any click which finds this responder.
    onClickOfHelpButton         => Any click of id HelpButton for responder.
    onClickInHelp               => Any click in Help state for responder.
    onClickOfHelpButtonInHelp   => Clicks in Help state of HelpButton....

The 'on' prefix is required for all handlers. Both the origin and state portions
are optional but they should follow the order given when they are both present
(Of before In). Origin is typically more specific than state so we focus on that
first to help keep filtering a bit faster.

As you might imagine, depending on your signal names, origin names, and state
names this can lead to some potentially cumbersome method names. 

Our flip answer is "So?". Verbose, but explicit, method names aren't a bad thing
in our mind. The longer answer is to simplify by leveraging the responder chain.

As the section on responder-chain filtering discussed the reality is that simple
handler names are usually sufficient since only handlers on valid responders are
ever considered for potential invocation.

That's fine for simple cases, but what if you want to observe every event from a
particular origin? Or every Click regardless of origin? Or Click events for
multiple states?

All of these are possible by using regular expression syntax in your handler
names along with a few other optional parameters as needed.

### Handling Multiple Events

Handler names require use of the various prefixes but the individual 'key'
values can be regular expressions. For example you can observe all events
which reach a help:button responder by using:

    'help:button'.addHandler('on*', function(s) {
        console.log('help:button event: s.getName());
    });

In this case the handler will match any signal name. As a result the console
will log the specific signal names for every help:button event. (This isn't a
recommended practice for UI elements since mouse events are in that list ;)).

One thing that might throw you off is that the string 'on*' isn't a valid
JavaScript "name". That's fine. As you may have learned from other TIBET API
examples (like using 'help:button' as a type name) TIBET handles string
parameters in a way that allows you to use pretty much anything you like.

A standalone '*' is TIBETan for 'Any', so a synonym for this handler is 'onAny'.

You can also filter by more restrictive names such as:

    'help:button'.addHandler('onKey*', function(s) {
        console.log('Got a key event!');
    });

or perhaps simple alternatives via:

    'help:button'.addHandler('on(Hover|Focus)', function(s) {
        console.log('Got a hover or focus event!');
    });

The only caveat to this approach is that you must escape any characters which
would cause TIBET to fail to parse the 'Of' or 'In' prefix portions correctly.

### Handling Multiple Origins

Observing events from any origin is equally easy as long as you keep 
responder chain implications in mind.

Here we're observing Click events from any origin in the DOM but we have to make
a couple minor changes to our earlier example:

    Application.addHandler('onClickOf*', function(s) {
        console.log('click event at: s.getOrigin());
    }, true);

First, notice that we assign the handler to an object which is in the overall
responder chain but outside of the DOM hierarchy. Since _responder chain
filtering is always active_ you can't observe clicks from every object in the
DOM from an object _in_ the DOM itself (other than the document object).
 
Second, we provide 'true' as a final parameter value to define this as a
capturing handler. The capture flag is required in certain cases because, as
mentioned earlier, _responder chain filtering is always active_. If the
individual controls choose to stop propagation of their click events our
Application-level handler would never see them if it relied on bubbling.

As with signal name, you can filter using more descriptive regular expressions:

    Application.addHandler('onClickOfHelp*', function(s) {
        console.log('Got a click on a help-related control!');
    }, true);

The key to all handler regexp matching is to remember that a) _responder
chain filtering is always active_ and b) on, Of, and In are "special" and your
handler names must escape as needed to ensure they are parsed as you intend.

### Handling Multiple States

State-specific filtering follows the patterns outlined for signal name and
origin. For example we can implement application-wide click processing while in
the Help state with:

    Application.addHandler('onClickOfAnyInHelp', function(s) {
      todo('Show help for the control as s.getOrigin()');
      return;
    }, true);

The thing is, state-specific filtering doesn't always lend itself quite as
easily to regular-expression filtering. We might have a small set of states that
should reuse a handler but for which no easy regular expression would match. In
that case a variation of syntax points TIBET to a set of conditions rather than 
a specific state name.

    // add 'InSome' to our handler name to signify 'state machine dependency'.
    MyApplication.addHandler('onClickOfAnyInSome', function(s) {
      todo('Show state-specific output for s.getOrigin()');
      return;
    }, true, ['HELP', 'BLAME'], stateMachine);

Assuming we've previously built a stateMachine instance with HELP and BLAME
states we've now defined a handler which will only be invoked when the
stateMachine confirms one of those states is currently active. The states come
before the state machine reference so that the state machine can default to the
application-wide state machine.

### Reusing Handlers

If you find that the regular expression or state machine approach isn't working
out that well you have one other option. Just reuse the handler by assigning it
to more than one name. Here we assign the same handler to Foo and Bar origins:

    var handler = function(s) {...};
    MyApplication.addHandler('onClickOfFoo', handler);
    MyApplication.addHandler('onClickOfBar', handler);

If you don't have access to the initial declaration you can use the alternative:

    var handler = MyApplication.getHandler('onClickOfBar');
    MyApplication.addHandler('onClickOfFoo', handler);

In this latter case we add the handler returned via getHandler, effectively
registering it under both names.

# Semantic Signaling

As you can see, names are very important to TIBET. How things are named can
dramatically affect whether your application works as you expect. Event names in
particular can make a big difference on both functionality and maintainability.

The Event objects created by the native environments of both client and server
are powerful, but they lack any kind of semantic meaning with respect to
applications. A 'click' is a 'click' is a 'click'. A key-up is a key-up. Etc.

Unfortunately, a one-event-fits-all approach for clicks, or mousemove events,
or key presses, rarely scales well to widgets and applications. What you often
want is a semantically meaningful event, something like HelpRequest not Click.

### Default Signal Mapping

As mentioned in other contexts, TIBET makes heavy use of types to specialize
how various subsystems operate. Another area where this capability is leveraged
is in signal name mapping.

When an event is triggered from an element both the element's tag type and the
event type are queried to determine how things should proceed. One of these
queries is: What signal name should be used?

Signal name translations are provided by methods whose default behavior is to
look in a map of event names to signal names. Of course, since they are methods
each element is free to override the default mapping and provide alternative
signal names specific to that element or tag.

An example of where this kind of mapping is extremely valuable is in dealing
with accessibility. TIBET's "Activate" signal is a translation of any event
which can cause a control to activate (in particular click and certain keyboard
events). Mapping to more semantic events provides a lot of power for very little
effort by making things more accessible and maintainable.

### Markup Signal Mapping

In markup TIBET addresses the question of semantic events via a custom 'on:'
namespace. When an on:{event} attribute is used on any of your tags the value of
the attribute is used as the event/signal name rather than the low-level name.
For example, on:click="HelpRequest" translates a native click to a HelpRequest
whose payload is the original click event.

For example, the following markup tells TIBET you want to allow click events
from the Help button to pass through the event filter as HelpRequest events.

    <button id="Help" on:click="HelpRequest">Help</button>

By implementing an onHelpRequest method on any object in the button's responder
chain you can process that event without special registration overhead.

By translating events into semantic events you optimize not only event dispatch
but you dramatically improve the readability and maintainability of your code.
Instead of onClick methods everywhere you have onHelpRequest, onAboutRequest,
and similar events which could be triggered by a wide variety of means other
than via a mouse click. The result is code that's far more granular, literate,
and easy to maintain. 

This feature intersects nicely with our previous discussion of responder chains.

For example, in our original example regarding a click on a simple html:button
element we might have altered that to:

    <button class="help" id="help-button" on:click="HelpRequest">Help</button>

With this change we could implement:

    Application.addHandler('onHelpRequest', function(s) {...});

By mapping native events over to semantic events within the markup we keep
things reusable without adding specialized logic to the markup (which would
clearly violate the separation of concerns we've all worked so hard to recover
over the past few years via MVC).

# Change Notification

So far the majority of our discussion has focused on what we might call "top
down events", i.e. events which are coming from the UI downward through the
application layers toward a responder. As important as these events are,
they're only one half of the equation.

Some of the most interesting events are those which work their way "bottom up"
from a socket, server push, worker thread, or other source that causes one or
more objects to undergo some form of state change.

Change events are woven into the fabric of TIBET at a very low level. Every
object, including native Array and Object instances, triggers Change events in
TIBET when any of TIBET's mutation APIs are used.

The classic name for such objects would be "models" but we don't normally bother
with that term in TIBET since every object is capable of signaling Change. As
with other aspects of TIBET's signaling infrastructure it's not necessary for an
object to inherit from a particular type to serve as a "model". As a result we
normally refer simply to an event or signal's "origin". We'll use models in this
document primarily because it's a more familiar term for most developers.

### AspectChange

When an object's set() method is invoked TIBET performs simple checks to see if
the inbound value matches the existing value. If so the operation is ignored. If
the value is going to change however, TIBET will capture the old value, the new
value, and the 'aspect' which is changing and construct an AspectChange signal. 

AspectChange signals are fired using TIBET's standard Event Hub processing.

The implication of the previous statement is that there is a responder chain
computation performed for every origin, including origins serving as "models".

As with the UI discussion, the Application and URI types are _always_ a part of
the responder chain computation. This means that regardless of whether an object
is part of the UI of a page or not its Change events can be managed by the
current application controller or the current page/screen controller.

All of the rules regarding signaling still stand. Each AspectChange signal has a
signal name (built from the aspect of the object which is changing), an origin
identifier (built from the object's unique ID), and the ability to be filtered
by state.

As a result you might handle changes to JSON data via:

    Application.addHandler('onJSONContentChange', function(s) {
        var data = s.getPayload();
        // Do something with the data....
    });

The previous handler isn't particularly fine-grained. In effect any JSON change
notification will trigger it. If we want to refine that handler so it only
handles changes from a particular origin we need to use a specific origin when
we name our handler.

### URNs as Signal Origins

While there's no way to observe direct object references you _can_ observe
specific objects indirectly using URIs and TIBET object IDs. This ID-driven
approach is simple, scalable, and keeps things decoupled to maximize reuse.

Let's say we want to build a simple master/detail screen that lets us view
details on employee records. The master portion of the screen is a simple table
of employee rows. When the user selects one of the rows we want to update the
details to reflect data from the currently selected employee record.

We can accomplish this using a URN to mirror the common Smalltalk idiom of a
ValueHolder, an object whose value changes over time which triggers a Change
event when it does. Views observe ValueHolders to avoid holding hard references
to objects which for obvious reasons are not going to remain constant.

We start by registering a simple URN to serve as our ValueHolder via:

    var ce = URN.construct('CurrentEmployee');

A URN's name and ID are synonymous which makes them particularly well-suited to
serving as references to local JavaScript objects.

Now any time we want to set the current employee to a different instance
(presumably in the master table's onClick handler) we use:

    ce.setContent(emp);   // point our URN at whatever's in emp

URI's setContent method works just like set(), and signals ContentChange. The
result is that any handler in the responder chain that is watching for
ContentChange with 'CurrentEmployee' as an origin will be invoked:

    Application.addHandler('onContentChangeOfCurrentEmployee', function(s) {
      // Update the detail form...
    });

You can easily connect UI controllers to their underlying data sources
using URI instances to maintain a level of indirection and isolation since no
direct object references ever exist between components.

### UI Data Binding

As the discussion on responder-chain processing shows, changes to the UI are
automatically conveyed "downward" to responder chain objects (tags, controllers,
application) allowing a "model" to be updated in response to user events
provided you handle those events in your controller(s).

Likewise, changes in "model" objects always utilize the current Application
and URI responder chain computation. As a result you can always put Change
handler logic on any of the controllers which are in force for the current
application and screen to update your views.

Given the automatic use of the application and screen controller chains for
events in both directions you could argue UI data binding isn't necessary. It's
certainly true that smaller applications can probably rely entirely on methods
you place in well-factored controller objects.

The thing about using controller methods for all UI-related updates is that it
can introduce a certain amount of overhead, particularly for methods which are
simply reflecting the data in a model to one or more UI controls.

If a large percentage of state change handlers end up as repetitive boilerplate
methods which simply set/get values between your model and UI elements then
using UI data binding can make things a lot simpler and more efficient.

##### UI Binding Syntax

UI Binding in TIBET is a simple sugar for pushing one or more objects into the
standard responder chain being computed for non-UI signal origins. Those objects
are "binding objects" which are a form of specialized controller object that is
optimized to manage simple data transfer between a model and a view.

The essence of UI data binding in TIBET is to reference a view's data source
via URI. If the data at the end of that URI changes the view will update. If the
user changes the UI value the data at the end of that URI is updated to match.

Here's a simple bi-directional binding from a text field to the lastname slot of
the urn:CurrentEmployee object from our earlier example:

    <input type="text" t:io="urn:CurrentEmployee#lastname"/>

This is all that's necessary to bind this text field to the URN containing the
current employee's lastname. 

There are binding syntax variations for "inbound" (t:in), "outbound" (t:out),
and two-way (t:io) bindings. This allows you to have read-only, write-only, and
read-write binds. The "direction" of the bind is always considered relative to
the view, not the data source. So "in" means "in to the view", "out" means "out
of the view", and "io" means both in and out (by far the most common form).

Note that while it's tempting to add additional processing, data filtering, or
other sugars to the binding syntax it leads to mixing model and view logic.
As a result TIBET only allows URI syntax, not expression syntax, in binds. If
you need special processing of the model data for a view the proper approach is
to factor that into either a "view model" or into an appropriate controller.

The previous admonition does not affect input or output formatting. TIBET treats
both input and output formatters for UI controls independently of binds. Binds
only affect the source data, not its format for individual controls.

# Formatters

It's a common requirement for UI elements to display data in a user-friendly
form which differs from the data validation requirements of their data source.

An example might be a currency value where the display includes a currency
symbol, thousands separator, and 2 digits of decimal precision while the
underlying data source simply holds a Number.

Since the data can flow both in and out there are two types of formatters in
TIBET: input formatters and output formatters.

### Input Formatters

An input formatter is technically a chain of one or more types whose goal is to
transform an inbound data value into a display value. In conjunction with data
binding which defines a UI element's data source an input formatter definition
allows you to refine how the source data is displayed.

The syntax for an input formatter is identical to that of a TIBET Shell pipe:

    <input type="text" t:in="urn:CurrentEmployee#salary .| Salary"/>

In the example here the syntax implies piping the salary data value through a
Salary type to format the result. In binds the Shell is not actually being used,
but we retain the syntax for consistency with other areas of TIBET.

### Output Formatters

An output formatter is technically a chain of one or more types whose goal is to
transform a user's input value into something a model object can accept. An
example might be a phone number formatter which strips parentheses, dashes,
dots, and other common syntactic sugars from phone number input before
passing the data to the endpoint of a bind.
 
    <input type="text" t:out="Phone .| urn:CurrentEmployee#mobile"/>

### I/O Formatters

Because it's a pipe-style syntax you can combine input and output for a two-way
bind using a simple variation:

    <input type="text" t:io="Phone .| urn:CurrentEmployee#mobile .| Phone"/>

The formatter's position in the pipe causes TIBET to invoke slightly different
methods so a single type (Phone in this example) can process both input and
output formatting requests.

