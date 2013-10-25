Signaling is central to how everything works in TIBET. 

This document drills deeper into the signaling functionality provided by
[The Grid](The-TIBET-Grid), TIBET's core signaling subsystem. If you're not
familar with The Grid take a few minutes to read that documentation now.

TIBET uses a strict convention-over-configuration approach to event handling
rather than explicit registration. In TIBET, raw events are trapped by an Event
Tap, forwarded to an Event Hub, and ultimately dispatched by the Signal
Processor to one or more handlers on one or more responders.

To develop effectively in TIBET you need to fully understand two things:
- how [responders](#responders) and responder chains are computed, and
- how [handlers](#handlers) are named, matched, and invoked.


<a id="responders" href="#"></a>
# Responders

Responders are the objects whose methods make up the set of potential handlers
for an event.

Assume the following HTML:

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

Now imagine a user clicks the button using the mouse.

With normal event handling the objects which can respond to that click are:

    button -> form -> div.content -> body -> html (aka document)

We call the objects in this chain responders.

Given capture/at-target/bubble behavior the full responder chain would be: 

    document -> body -> div.content -> form     (the capture phase)
    button                                      (the 'at target' phase)
    form -> div.content -> body -> document     (the bubble phase)

This is the mechanism we're all most familiar with, but it has a number of
issues.

### Registration Issues

The first problem with typical event handling is that handlers must be
registered directly on the DOM elements in question. That means the handlers
can't be installed until the element(s) exist. In addition, it means handlers
should be dismantled and reinstalled if the DOM is being rebuilt dynamically.

You can work around explicit registration problems using event futures but that
approach can create its own issues. With futures you have to manage IDs and
ensure that the futures are appropriate to the current DOM content.

Whether you use futures or explicit registrations there's no standard or pattern
to either handler naming or the location of handler registration which would
help ensure that all handlers for a particular element are managed consistently.

In short, maintaining event handlers in a complex page effectively becomes a
burdensome yet largely boilerplate task that distracts from doing the real work
the application requires.

TIBET takes a different approach.

### Hijacking The Responder Chain

In the client TIBET's Event Tap, which manages all low-level event capture, is
installed once, on the document, eliminating the need to ever install or
uninstall handlers as portions of the page (or the entire page) are rebuilt. 

As The Grid documentation discusses, the Event Tap essentially captures all
events of interest and, with a little pre-filtering along the way, feeds them
into the Event Hub. The Hub's components then use information from the event
including its origin and type to determine a responder policy which computes the
responder chain.

For standard HTML elements the responder policy defaults to DOM so the behavior
is consistent with how native signaling works. Still, by taking over the process
of DOM computation and dispatch TIBET is able to simulate precise capture/bubble
semantics even in browsers that don't support it natively.

There are other, more efficient, responder policies used when custom tags are
involved. Custom tags often want portions of their child content to appear
opaque (this is sometimes referred to as the shadow DOM in other contexts). In
these cases TIBET defaults to a policy we call Controller, which relies not on
DOM containment but on Controller-level containment.

### Tags are Responders

In TIBET every element, including the native HTML elements, has a matching type.
Knowing that each native element maps to a type allows TIBET to dispatch events
to tag types, not native elements. Handler functions are often tag type methods.

For example, there are 5 obvious types where you might find a handler for our
previous example's button click: 

    html:document
    html:body
    html:div
    html:form
    html:button

These native tag types are built in to TIBET and they provide consistent API for
interacting with the underlying native elements they wrap. One useful aspect of
these tag types is that they provide default event handling logic.

It turns out there's a sixth, less obvious place, to find our click handler:

    TP.Mouse

This latter type is checked due to the event type rather than the event origin.

When TIBET computes responders it considers not only the origin (in this case
our button element) but the event type (in this case a mouse click). For mouse
events TIBET has a special type, TP.Mouse, which can house common handlers.

For our simple button click we don't really want to add a handler method to the
default elements we've listed here. Doing so wouldn't reflect good factoring. We
could create custom tags to solve this problem (and we'll get to that shortly)
but for something this simple we should do something quicker and easier, yet
still reusable.

### Application is a Responder

TIBET's next change to typical responder chain handling is the addition of an
ever-present Application type. This type is always given an opportunity to 
handle any signals for your application, regardless of their source or type. 

A simple application with very little complexity could have an signal handler
for our Help button click registered via:

    Application.addHandler('onClickOfHelpButton', function(s) {...});

If we want to reuse that handler all we need to do is reuse our Application
extension. We don't have to rely on the HelpButton object existing, nor do we
care if it ceases to exist. Likewise we don't have code mixed into the UI or
placed, unnamed, into some random source file. Any application with a
'HelpButton' origin can reuse this handler.

What if our Application isn't quite so simple and we need to organize our logic
by screen (or more accurately by URL)? In that case, we can use our knowledge of
the Grid's [Routing](TIBET-Routing) process to help.

### URI is a Responder

TIBET's final change to responder processing is the unification of [URL
routing](TIBET-Routing) with event handling.

We already mentioned that TIBET ensures your application controller is at the
end of any capture or bubble phases of event dispatch. There's a second object
in TIBET which is also a part of responder chain computation: TIBET's URI type.

With TIBET the DOM-related capture/bubble chain for our example is actually:

    Application -> URI -> document -> body -> div.content -> form
    button
    form -> div.content -> body -> document -> URI -> Application 

The specific ways in which a URI is mapped to a responder (aka routed) is
described in [TIBET Routing](TIBET-Routing). In essense a URI will typically
contribute an action controller as well as optional subdomain and domain
controllers to the responder chain.

From most-specific to least-specific, Application and URI end up contributing
the following responders:

    ActionController -> Application -> SubdomainController -> DomainController

With this in mind, and assuming our action controller for a Help action is the
HelpController, we can put our help button handler where it probably belongs:

    HelpController.addHandler('onClickOfHelpButton', function(s) {...});

Note that while we've refined the organization and reusability of our code we
haven't changed the markup, a routing table, or any other code. We can move our
handlers between responders and their delegates in ways that make the most
sense for reuse with a minimum of maintenance overhead.

### Explicit Responders

Let's say we want to reuse a controller which wouldn't normally be in the
responder chain for an event. For example, our general purpose HelpController
might not be active if the current URI isn't pointing to the 'help' action.

We have at least two options: map the controller in markup, or make it a
responder delegate.

##### Markup-Driven Responders

If we want to use a controller with respect to a small subset of markup we can
just say so on the elements in question. In the example below the button will
redirect responder operations to a 'HelpController' rather than to the default
html:button tag type:

    <button t:respond="HelpController"/>

Using the t:respond attribute we can tell TIBET's responder computation logic to
compute a different responder when it sees events arrive at, or originate with,
this element.

##### Responder Delegates

What if we have a reusable controller we want to use as a backstop for all kinds
of events? In that case the solution is to make the controller a responder
delegate. In other words, tell any responder on the normal chain to check
with our controller before assuming it can't handle a particular event:

    // Define the controller subtype for Help and a signal handler.
    Controller.addSubtype('HelpAppController');
    HelpAppController.addHandler('onClickOfHelpButton', function(s) {...});

    // Make the controller a responder delegate for the application.
    Application.addResponder(HelpAppController);

Any object which implements the ResponderAPI (addResponder, removeResponder) can
have one or more delegates which give it additional functionality without
impacting direct inheritance.

### State-specific Responders

The responder delegate approach can be used to support state-specific
responders.

TIBET includes a general purpose signal-driven state machine subsystem. Using
this system your application components can signal state changes which are
picked up by the system and forwarded to the current responder chain.

When your application controller sees a StateChange event one option is to
respond by swapping its current delegate set for one specific to the new
state. This approach allows you to maintain separate controller objects for
different states.

### Custom Tags as Responders

There's another way to get handler reuse that we haven't discussed, and it's
actually the approach you should typically consider first since it has the most
impact on long-term reuse, ease-of-development, and maintainance: Create a
custom tag.

Let's say our simple html:button isn't good enough. We want special CSS styling,
localized content for the 'Help' text, custom event handling, etc. And we want
to be able to reuse that functionality across multiple screens and applications.

We want a button, but a special one.

In TIBET you can subclass html:button using the addSubtype call: 

    'html:button'.addSubtype('help:button');

That one line means you can now replace html:button elements with help:button
elements. Without additional work they'll behave identically to html:button. Our
help:button _isa_ html:button:

    <help:button>Help</help:button>

We don't need to define an ID since we don't need to directly access this
button by ID to register event handlers. Likewise we don't need to specify a
class because all custom tags are easily addressable in CSS via namespaced
element rules: 

    help|button {
      background-color: orange;
    }

We can create a reusable click handler for our help:button tag using:

    'help:button'.addHandler('onClick', function(signal) {
      signal.stopPropagation();
      console.log('Help button clicked!');
    });

Thanks to responder-chain filtering TIBET will never trigger our handler for
clicks on other elements. More to the point, TIBET doesn't need us to register
our handler. Any events on our element are automatically routed to the tag type.

If you put a dozen help:button tags in your page none of them need individual
IDs and yet every one of them will trigger the proper handler. TIBET
automatically matches elements to their tag types regardless of the specific
event in question.

This process of creating a new tag subtype can be done to any level or degree.

Create a subtype of help:button with unique style or content and the inherited
handler will still be invoked just as you'd imagine. Override it and you'll see
the variation specific to your subtype execute. It 'just works' thanks to
TIBET's OO layer. 

Best of all you now have a modular package you can share across applications or
with others via the [TIBET Tag Store&trade;](The-TIBET-Tag-Store). If you bundle
up your tag's JavaScript, template (not used in this example), and CSS you can
publish your extension so anyone can leverage your tag in their applications.

# Responder Recap

Here are the key points to keep in mind relative to responders:

1. Responders are the objects whose methods make up the set of potential
   handlers for an event.
2. Responder chains are ordered sequences of responders.
3. Responder policies, Strategy-pattern functions, compute the chains.
3. Responder policies are selected based on both signal origin and signal type.
5. Application and URI are in _every_ responder chain result set.


<a id="handlers" href="#"></a>
# Handlers

Handlers are functions which respond to events in the form of a Signal instance.
 
As we've been showing, TIBET 5.0 uses naming conventions rather than explicit
observe and ignore methods. This change has been adopted because experience
shows that for large applications ad-hoc registration ultimately leads to
unmaintainable code...and all interesting applications become large eventually.

Handler names serve multiple purposes:

- make the code more self-documenting than a bucket of anonymous functions,
- provide filtering metadata such as which states the handler supports,
- support automated tooling both for searching and generating handlers.

With these goals in mind the obvious question is "What is the naming
convention?"

### Handler Naming

There are three keys for any signal handler name:
- signal name,
- signal origin, and
- application state.

These three keys define the axes along which handler lookup/filtering is done.

Each of our keys is assigned a prefix (on, Of, and In respectively) so
the verbose form of every handler method name is:

    on{signal}[Of{origin}][In{state}]

That might be a bit hard to process so let's look at a few concrete examples:

    onClick                     => Any click which finds this responder.
    onClickOfHelpButton         => Any click of id HelpButton for responder.
    onClickInHelp               => Any click in Help state for responder.
    onClickOfHelpButtonInHelp   => Clicks in Help state of HelpButton....

The 'on' prefix is required for all handlers. Both the origin and state portions
are optional but they should follow the order given when they are both present
(Of before In). The keys themselves are always title-cased as needed.

As you might imagine, depending on your signal names, origin names, and state
names TIBET's naming convention can lead to some long handler names. Our flip
answer is "So? Verbose, but explicit, method names are actually the point in our
mind." The longer answer is keep reading, they can be shorter, particularly when
you're leveraging the responder chain properly.

There's another obvious concern though.

The naming convention as discussed so far works fine for single events, single
origins, and single states, but what if you want to observe every event from a
particular origin? Or every click regardless of origin? Or click events for
multiple states?

### Synthetic Handler Names

Before we look at specific examples of how to deal with more advanced handler
mappings let's take a moment to discuss how TIBET treats an incoming signal.

As we've mentioned earlier each signal has a type and an origin. In addition,
the application has a current state. The result is that for every inbound signal
TIBET can manufacture a synthetic handler name using our general form:

    on{signal}[Of{origin}][In{state}]

For our help button click, assuming we're in the Help state, that would be:

    onClickOfHelpButtonInHelp

This handler name represents the most specific name possible for a handler
suited to process our HelpButton Click event.

Keeping this synthetic handler name in mind, let's look at how TIBET manages
advanced handler naming and matching.

### Handling Multiple Events

Handler names require use of the filter prefixes (on, Of, In) but the individual
values can be regular expressions. For example you can observe all events which
reach a help:button responder by using:

    'help:button'.addHandler('on*', function(s) {
        console.log('help:button event: s.getName());
    });

In this case the handler will explicitly match any signal name (and implicitly
match all origins and states). As a result the console will log the specific
signal names for every event which has help:button as a responder.

You can also filter by more restrictive names such as:

    // Observe all key events: keyup, keydown, keypress.
    'help:button'.addHandler('onKey*', function(s) {
        console.log('Got a key event!');
    });

or perhaps simple alternatives for the signal via:

    // If the user Hovers or Focuses run this handler.
    'help:button'.addHandler('on(Hover|Focus)', function(s) {
        console.log('Got a hover or focus event!');
    });

The only caveat is you should use a valid regex for matching the synthetic
handler name built for the event. 

What does that mean exactly?

##### Handler Name Expansion

During registration TIBET takes each handler name and fully expands it. In other
words, TIBET breaks it apart by filter prefix, and fills in wildcards for any
missing pieces. So an 'onClick' handler really becomes 'onClickOf*In*'.

TIBET uses the fully-expanded handler names (which are regular expressions) and
runs them against the synthetic handler name (onClickOfHelpButtonInHelp). If the
handler name regex matches then the handler is potentially valid for the event.

The fact that TIBET handler names are ultimately regular expressions means that
TIBET has a list of all potential handler names which it can run against the
current event's synthetic handler name. If that search returns no matches the
event has no handlers. This check is essentially what the zero-interest
pre-filter portion of the Event Tap does prior to queuing events with the Hub.

The only issue is that if any of your signal names, origins, or states use
'Of' or 'In' you may have to escape them to ensure proper matching occurs.

### Handling Multiple Origins

Observing events from any origin is equally easy as long as you keep the
responder chain implications in mind.

Here we're observing Click events from any origin in the DOM but we have to make
a couple minor changes to our earlier example:

    Application.addHandler('onClickOf*', function(s) {
        console.log('click event at: s.getOrigin());
    }, true);

First, notice that we assign the handler to an object which is in the overall
responder chain but outside of the DOM hierarchy. Since responder chain
filtering is always active you can't observe clicks from every object in the
DOM from an object in the DOM itself.
 
Second, we provide true as a final parameter to define this as a capturing
handler. The capture flag is required in these cases. If controls choose to stop
propagation of their click events our Application-level handler might never see
them otherwise.

As with signal name, you can filter using more descriptive regular expressions:

    Application.addHandler('onClickOfHelp*', function(s) {
        console.log('Got a click on a help-related control!');
    }, true);

The key to handler naming/matching is to remember:
- responder chain filtering is always active,
- on is a required prefix in all cases, and
- Of and In are special and may require escaping.

### Handling Multiple States

State-specific filtering follows the patterns outlined for signal name and
origin. For example we can implement application-wide click processing while in
a hypothetical Help or Blame state with:

    Application.addHandler('onClickIn(Help|Blame)', function(s) {
      todo('Show help/blame for the control as s.getOrigin()');
      return;
    }, true);

As with all handler matching just be aware of the necessity to create a valid
regular expression as the overall handler name, one which can properly escape
any overlap with the 'Of', and 'In' prefixes used by TIBET.

### Reusing Handlers

If you find that the regular expression approach isn't adequate for your needs
you have one other option: reuse the handler by assigning it to more than one
name.

Here we assign the same handler function to clicks in the Help and Blame states:

    var handler = function(s) {...};
    MyApplication.addHandler('onClickInHelp', handler);
    MyApplication.addHandler('onClickInBlame', handler);

If you don't have access to the initial function handle you can look it up:

    var handler = MyApplication.getHandler('onClickInHelp');
    MyApplication.addHandler('onClickInBlame', handler);

In this latter case we add the handler returned via getHandler, effectively
registering it under both names.

# Handler Recap

Here are the key points to keep in mind relative to handlers:

1. Handlers are functions which respond to events in the form of Signal
   instances.
2. Handler names matter. A lot. 
3. 'on' is required. Of and In are special, but optional.
4. Handlers are always invoked with the triggering Signal instance.
5. Handlers must reside on a responder or delegate in the responder chain.

# Semantic Signaling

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

    Application.addHandler('onActivateOfHelpButton', function(s) {...});

This is a far more accessible handler since it's not tied to how the control
activated, just the fact that it was activated in some fashion. 

Some transformations from low-level event names to higher-level semantic names
are built-in. Activate is an example. But what about more application-level
events? How do we get our various controls to signal what we want semantically
rather than Click, or MouseMove, etc?

### Markup-Based Signal Mapping

Since semantic events are just as important to maintainability in our mind as
semantic markup we wanted to be able to quickly and easily map native events to
more semantic names directly from within markup.

We accomplish this using a custom 'on:' namespace. When an on:{event} attribute 
is used, events with the attribute name are remapped to the attribute value.

The following markup tells TIBET you want to allow click events from the Help
button to pass through the event filter as HelpRequest events:

    <button id="Help" on:click="HelpRequest">Help</button>

By translating events into semantic events you not only optimize event dispatch
you dramatically improve the readability and maintainability of your code.

Instead of dozens of onClick methods which are harder to disambiguate you can
have onHelpRequest, onAboutRequest, and other more semantic events which could
be triggered by a wide variety of means other than via a mouse click. The result
is code that's far more granular, literate, and easy to maintain. 

# Change Notification

So far the majority of our discussion has focused on what we might call top-down
events, i.e. events which originate in the UI layer and are sent downward
through the application layers toward a responder. As important as these events
are however, they're only one half of the equation.

Some of the most interesting events are those which work their way bottom up
from a socket, worker thread, or other source; events that cause one or more
objects to undergo a state change that needs to be reflected elsewhere.

The classic name for such objects would be models. 

We don't normally refer to models in TIBET since every object is capable of
signaling Change. As with other aspects of TIBET's signaling infrastructure it's
not necessary for an object to inherit from a particular type to serve as a
data source. Also, we don't restrict observance of state change to the UI.

We'll use the term model in the discussion which follows primarily because it's
a familiar term for most developers. Just keep in mind there's nothing special
about the inheritance hierarchy or any other aspect of the objects being used as
sources and handlers of Change notifications within TIBET.

### AspectChange Notifications

When an object's set() method is invoked TIBET performs simple checks to see if
the inbound value matches the existing value. If so the operation is ignored. If
the value is going to change however, TIBET will capture the old value, the new
value, and the 'aspect' which is changing and trigger an AspectChange signal. 

As with UI signals, TIBET's Application and URI types are _always_ a part of
the responder chain for Change signals. This means that regardless of the nature
of the object undergoing a state change its Change events can be managed by
the current application controller or the current page/screen controller (as
well as any responder delegates they may have configured).

In a simple application TIBET's automatic use of the responder chain coupled
with automatic handler registration implies you are able to handle all change
notifications directly in your controllers if you wish.

##### Inheritance-Based Dispatch

Change events are typically dispatched using an Inheritance policy. This means
that the inheritance hierarchy of the signal is used to compute a signal name
that changes as the dispatch process unfolds. An example helps to illustrate.

Let's assume we update the phone number of an employee instance. The result of
that change is an AspectChange signal specific to the 'phoneNumber' aspect. From
a TIBET perspective the signal's inheritance hierarchy is computed as:

    PhoneNumberChange -> AspectChange -> Change

As the signal is dispatched TIBET looks for 'onPhoneNumberChange' handlers,
followed by 'onAspectChange' handlers, followed by 'onChange' handlers. The
first handler to successfully handle the event wins and lookup is terminated.
This approach allows you to manage change at whatever granularity makes sense.

### URNs as Origins

Without an explicit way to register a handler there's effectively no way to
create an observation which relies on a direct object reference. This is by
design since such references are a source of memory leaks and overhead.

While there's no way to observe direct object references you _can_ observe
specific objects indirectly using URIs and TIBET object IDs. This ID-driven
approach is simple, scalable, and keeps things decoupled to maximize reuse.

Let's say we want to build a simple master/detail screen that lets us view
details on employee records. The master portion of the screen is a simple table
of employee rows. When the user selects one of the rows we want to update the
details to reflect data from the currently selected employee record.

We can accomplish this using a TIBET URN (Uniform Resource Name).

##### URN Syntax Refresher

If you're not familiar with URN syntax is the standard form is:

    urn:<NID>:<NSS>

In the specification the NID is the "namespace identifier" and the NSS is the
"namespace-specific string". When we create a URN in TIBET the default NID is
'tibet' and the NSS is set to whatever ID you provide. The result is that our
earlier constructions create a URN whose full value is:

    urn:tibet:currentEmployee

In many places within TIBET we sugar this (which is a bit of a violation of the
standard) so that using urn::currentEmployee will effectively default the NID to
'tibet'. You'll see us use urn::\* in most documentation and source code.

### URNs as ValueHolders

URN instances provide an easy way to mirror the common Smalltalk idiom of a
ValueHolder, an object whose value changes over time which triggers a Change
event when it does. This is a common pattern for master-detail and other related
situations where the focal point for updates needs to change dynamically.

We start by registering a simple URN to serve as our ValueHolder via:

    var ce = URN.construct('currentEmployee');

A URN's name and ID are synonymous which makes them particularly well-suited to
serving as references to local JavaScript objects. If the URN provided already
exists the construct() call will return the existing instance. This latter
feature means that if you know the public name by which things are registered
you can access them from anywhere via the URN construct() call.

Any time we want to set the current employee to a different object (such as
in our master table's onClick handler) we get a handle to that URN and use:

    // Shorthand version of TP.URI.construct() to acquire our URN.
    var ce = TP.uc('currentEmployee');

    // Update content to be the latest emp record from the master table.
    ce.setContent(emp);

URI's setContent method works just like set(), and signals ContentChange (since
the aspect being changed is the 'content'). The result is that any handler in
the responder chain that is watching for ContentChange with 'currentEmployee' as
an origin will be invoked:

    Application.addHandler('onContentChangeOfCurrentEmployee', function(s) {
      // Update the detail form with data from s.getPayload().
    });

Using URN instances with well-known names you can easily connect observers
to their data sources. This approach maintains a key level of indirection
and isolation since no direct object references ever exist between components.

### Data Binding

There's one particularly interesting aspect of Change notification which we
haven't covered in this document, namely [Data Binding](TIBET-Data-Binding).

TIBET's view of data binding is that it's sugar for change notification. If you
want to get the most out of TIBET's binding syntax be sure you're comfortable
with the discussion of change notification and signaling in this document.

