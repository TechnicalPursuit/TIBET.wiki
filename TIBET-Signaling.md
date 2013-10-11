Signaling in TIBET is central to how everything works. The infrastructure to
make signaling efficient is provided by [The Grid](The-TIBET-Grid), a subset of
signal-related functionality woven into the various layers of the TIBET kernel.

Everything presented in this document assumes you're familiar with the basic
components of the Grid and how they work to provide a solid foundation for
signal-based application development. If you're not familiar with the Grid you
should take a few minutes to read over that wiki content before continuing.

In this document we focus on higher-level aspects of signaling, specifically
those which relate to how you write code to leverage the Grid and its features.

Two things are central to understanding TIBET's signal-based development model:
[responders](#responders) and [handlers](#handlers).

<a id="responders" href="#"></a>
# Responders

One of the primary goals of TIBET's approach to web development is to force a
convention-over-configuration model which keeps your code organized for both
large-scale applications and ease-of-reuse across multiple applications.

A key aspect of TIBET's approach is what we refer to as the "responder chain".

Assume the following HTML. Further assume the user clicks the button via mouse:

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

With the typical DOM approach (which follows the containment hierarchy) objects
which can potentially respond to that event are:

    button -> form -> div.content -> body -> html (aka document)

In particular, with capture/bubble your responder chain would actually be:

    document -> body -> div.content -> form -> button
    button -> form -> div.content -> body -> document

This is the mechanism we're all most familiar with, but it has a number of
issues.

The first problem with typical event handling is that handlers must be
registered directly on the DOM elements in question. That means the handlers
can't be installed until the element(s) exist. In addition, it means handlers
should be dismantled and reinstalled any time a portion of the DOM is rebuilt.

Maintaining event handlers in a complex page suddenly becomes a source of effort
that frankly distracts from doing the real work the application requires.

In addition, handlers may be registered anywhere, there's no convention or
pattern to either naming or location which helps to ensure that all handlers for
a particular element are managed consistently. 

TIBET fixes these problems and many more by changing the entire approach,
effectively by taking control of every aspect of the responder chain from how
it's computed to how dispatching to objects in the chain is performed.

### Hijacking The Responder Chain

The Event Tap, which manages all low-level event forwarding, is installed once,
at the document, eliminating the need to ever install or uninstall handlers as
portions of the page (or the entire page) are rebuilt. The Event Hub then does
the work to provide optimized signal dispatching based on the responder chain.

As [The Grid](The-TIBET-Grid) documentation discusses, the Event Tap essentially
captures all events of interest and, with a little pre-filtering along the way,
feeds them into the Event Hub. The Hub's components then use information from
the event including its origin and type to determine a lookup policy which
computes the responder chain.

For standard HTML elements the lookup policy defaults to DOM so the behavior is
consistent with how native signaling work. Still, by taking over the process of
DOM computation and dispatch TIBET is able to simulate perfect capture/bubble
semantics in browsers that don't support it natively.

There are other, more appropriate, lookup policies used when custom tags are
involved since custom tags often want portions of their child content to appear
opaque (this is sometimes referred to as "the shadow DOM" in other contexts). In
these cases TIBET defaults to a policy we call Controller, which relies not on
DOM containment but on Controller-level containment. So a custom widget holding
a custom child widget would simply have two controllers in the responder chain
regardless of how many interveneing HTML elements might be present.

Regardless of the policy in question, when there's a UI event involved TIBET
will always be searching through a list of tag types for responders.

### Tags are Responders

TIBET's first change to responder chain handling (other than hijacking it in the
first place) is that handlers dispatch to tags, not to native elements.

In TIBET every tag, including the built-in HTML tags, has a matching type. As a
result of TIBET's responder-chain lookup model and tags-are-types concept there
are 5 obvious places you might find a handler for our previous button click:

    html:document
    html:body
    html:div
    html:form
    html:button

There's a sixth, less obvious place that's unique to TIBET:

    Mouse

This latter location is based on the event type rather than the event origin.
Since it's a mouse-initiated click event the Mouse object in TIBET is another
potential handler for the event.

For our simple button click we don't really want to add methods to these
elements. Doing so wouldn't really reflect good factoring practices. We could
create custom tags to solve this problem (and we'll get to that shortly) but for
something this simple we should do something even quicker and easier, yet still
reusable.

### Application is a Responder

TIBET's second change to typical responder chain handling is the addition of an
ever-present Application type. This type is always given an opportunity to 
handle any signals for your application, regardless of their source or type.

A simple application with very little complexity could have an signal handler
for our Help button click registered via:

    Application.addHandler('onClickOfHelpButton', function(s) {...});

This is adequate to provide a handler for our help button. If we want to reuse
that functionality all we need to do is reuse our Application extension. We
don't have code mixed into the UI or scattered into some page-specific file. Any
application with a 'HelpButton' origin can reuse this handler.

What if our Application isn't quite so simple and we need to organize our logic
by screen (or more accurately by URL)? In that case, we can use our knowledge of
the Grid's [Routing](TIBET-Routing) process to help.

### URI is a Responder

TIBET's third change to responder processing is the unification of routing with
event handling. This final adjustment is accomplished by using the URI type as
part of every responder-chain computation.

We already saw how TIBET makes sure that your application controller is at the
end of any capture and bubble phases of dispatch for events. There's a second
object in TIBET which is also effectively hard-coded into the responder chain
computation: TIBET's URI type.

With TIBET the default DOM capture/bubble chain is actually:

    Application -> URI -> document -> body -> div.content -> form -> button
    button -> form -> div.content -> body -> document -> URI -> Application 

The URI type's contributions to the responder chain computation are sometimes
referred to as "page controllers" since they often function at the page level,
between Window.document and your Application controller. Strictly speaking
however, "URI controller" is more accurate since subsets of pages can be driven
by unique URIs (for example via embedded IFRAME elements).

The specific ways in which a URI is mapped to a potential responder chain is
described in [TIBET Routing](TIBET-Routing). The essense of that discussion
shows that a URI will typically contribute an "action controller" as well as a
"subdomain controller" and a "domain controller" to the responder chain. This
updated chain allows events to be managed by a common controller for the
specific action, or for the specific subdomain, or the specific domain.

    Application -> ActionController -> SubdomainController -> DomainController
        -> document -> body -> div.content -> form -> button

With this in mind we can put our help button handler where it probably belongs:

    HelpController.addHandler('onClickOfHelpButton', function(s) {...});

Note that while we've refined the organization and reusability of our code we
haven't changed the markup or a routing table. We can move code around in ways
that make the most sense with a minimum of extraneous operations.

### Explicit Responders

Let's say we want to reuse a controller which wouldn't normally be in the
responder chain for an event. For example, our general purpose HelpController
might not be active if the current URI isn't pointing to /help.

We have at least two options: map the controller in markup, or make it an
application delegate.

##### Markup-Driven Responders

If we just want to use the controller specific to a small subset of markup we
can just say so on the elements in question. In the example below the button
will delegate responder operations to a 'HelpController' rather than to the 
default html:button tag type:

    <button t:respond="HelpController"/>

Using the t:respond attribute we can tell TIBET's responder computation logic to
take a different direction and route to the HelpController type when it sees
events arrive at, or originate with, this element.

##### Application Delegates

What if we have a reusable controller we want to use as a backstop for all kinds
of events? In that case the solution is to make the controller an application
delegate. In other words, tell the application to check with our controller
before assuming it can't handle a particular event:

    // Define the controller subtype for Help and a signal handler.
    Controller.addSubtype('HelpAppController');
    HelpAppController.addHandler('onClickOfHelpButton', function(s) {...});

    // Make the controller a responder delegate for the application.
    Application.addResponder(HelpAppController);

We still have one other way to get controller reuse that we haven't discussed.
And it's actually the approach you should typically consider first since it has
the most impact on long-term reuse, ease-of-development, and maintainance:
Create a custom tag.

### Custom Tags as Responders

Let's say our simple html:button isn't good enough. We want special CSS styling,
localized content for the 'Help' text, custom event handling, etc. And we want
to be able to reuse that functionality across multiple screens and applications.

In TIBET the simple answer is to create a custom tag.

In our case we want a button, but a special one. So we subclass html:button via:

    'html:button'.addSubtype('help:button');

Now, instead of \<button id="help_button" class="help"\>Help\</button\> you can
put the following tag in your pages:

    <help:button/>

You don't need to provide the id, class, or button content since your tag type
can handle all those for you when it renders.

You can create a simple onClick handler for the help:button tag using:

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

This process of creating a new tag subtype can be done to any level or degree.
Create a subtype of help:button with unique style or content and the inherited
handler will still be invoked just as you'd imagine. Override it and you'll see
the variation specific to your subtype execute instead. It all "just works"
thanks to TIBET's extensive support for class-based OO development.

Best of all you now have a modular package you can share across applications or
with others via the [TIBET Tag Store&trade;](The-TIBET-Tag-Store).

<a id="handlers" href="#"></a>
# Handlers

As we've been showing, TIBET 5.0 uses naming conventions rather than explicit
observe and ignore methods as in older versions.These conventions have been
adopted because experience shows us that for large applications doing ad-hoc
registration ultimately leads to unmaintainable code...and all applications
become large over time.

TIBET relies on handler naming conventions very early in the event cycle,
filtering handler names almost immediately to see if any potential matches exist
for the current event type, origin, and state. Provided at least one handler is
a match the event will be passed from the Event Tap to the Event Hub.

The obvious question then becomes "What is the naming convention?"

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

Our flip answer is "So? Verbose, but explicit, method names aren't a bad thing
in our mind." The longer answer is keep in mind the responder chain. Names only
have to be specific enough to match within the event's responder chain.

There's another obvious concern though. The naming convention as discussed so
far works fine for single events, single origins, and single states, but what if
you want to observe every event from a particular origin? Or every Click
regardless of origin? Or Click events for multiple states?

### Synthetic Handler Names

Before we look at specific examples of how to deal with more advanced cases
let's take a moment to discuss how TIBET treats an incoming signal.

As we've mentioned earlier each signal has a type and an origin. In addition,
the application has a current state. The result is that for every inbound signal
TIBET can manufacture a "synthetic handler name" using our general form:

    on{signal}[Of{origin}][In{state}]

For our help button click, assuming we're in the Help state, that would be:

    onClickOfHelpButtonInHelp

Keeping this synthetic handler name in mind, we can now look at how TIBET
manages advanced handler naming and matching. The simple answer is by leveraging
regular expressions in handler names.

### Handling Multiple Events

Handler names require use of the various prefixes (on, Of, In) but individual
'key' values can be regular expressions. For example you can observe all events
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

You can also filter by more restrictive names such as:

    'help:button'.addHandler('onKey*', function(s) {
        console.log('Got a key event!');
    });

or perhaps simple alternatives via:

    'help:button'.addHandler('on(Hover|Focus)', function(s) {
        console.log('Got a hover or focus event!');
    });

The only caveat to this approach is that you should use a name that is a valid
regex for matching the "synthetic handler name" built for the event. This might
imply having to escape parts of your handler name to ensure the prefixes are
found correctly during the matching process.

How does all this work exactly?

In short, TIBET takes your handler name, breaks it apart by prefix chunk, and
fills in wildcards for any missing pieces. So an 'onClick' handler really
becomes 'onClickOf*In*'. TIBET then runs the name as a regular expression
against the synthetic handler name (onClickOfHelpButtonInHelp). If the handler
name regex matches then the handler is potentially valid for the event.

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
a hypothetical Help or Blame state with:

    Application.addHandler('onClickIn(Help|Blame)', function(s) {
      todo('Show help/blame for the control as s.getOrigin()');
      return;
    }, true);

As with all handler matching just be aware of the necessity to create a valid
regular expression as the overall handler name, one which can properly escape
the 'on', 'Of', and 'In' prefixes used by TIBET.

### Reusing Handlers

If you find that the regular expression approach isn't adequate for your needs
you always have one other option. Just reuse the handler by assigning it
to more than one name. Here we assign the same handler to Help and Blame states:

    var handler = function(s) {...};
    MyApplication.addHandler('onClickInHelp', handler);
    MyApplication.addHandler('onClickInBlame', handler);

If you don't have access to the initial function handle you can look it up:

    var handler = MyApplication.getHandler('onClickInHelp');
    MyApplication.addHandler('onClickInBlame', handler);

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
heavily is in signal name mapping.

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

Going back to our previous example of a click on a Help button we could
alternatively register:

    Application.addHandler('onActivateOfHelpButton', function(s) {...});

This is a far more accessible handler since it's not tied to how the control
activated, just the fact that it was activated in some fashion. 

The question is, how do we get our various controls to signal what we want
semantically rather than Click, or MouseMove, etc?

### Markup-Based Signal Mapping

Since semantic events are just as important to maintainability in our mind as
semantic markup we wanted to be able to quickly and easily map native events to
more semantic names directly from within markup.

We accomplish this using a custom 'on:' namespace. When an on:{event} attribute 
is used, events with the attribute name are remapped to the attribute value.

The following markup tells TIBET you want to allow click events from the Help
button to pass through the event filter as HelpRequest events.

    <button id="Help" on:click="HelpRequest">Help</button>

By implementing an onHelpRequest method on any object in the button's responder
chain you can process that event without additional registration overhead.

By translating events into semantic events you optimize not only event dispatch
but you dramatically improve the readability and maintainability of your code.

Instead of dozens of onClick methods you can have onHelpRequest, onAboutRequest,
and other more semantic events which could be triggered by a wide variety of
means other than via a mouse click. The result is code that's far more granular,
literate, and easy to maintain. 

# Change Notification

So far the majority of our discussion has focused on what we might call "top
down events", i.e. events which are coming from the UI "downward" through the
application layers toward a responder. As important as these events are however,
they're only one half of the equation.

Some of the most interesting events are those which work their way "bottom up"
from a socket, server push, worker thread, or other source that causes one or
more objects to undergo some form of state change.

The classic name for such objects would be "models". 

We don't normally refer to models in TIBET since every object is capable of
signaling Change. As with other aspects of TIBET's signaling infrastructure it's
not necessary for an object to inherit from a particular type to serve as a
data source. 

We'll use the term model in the discussion which follows primarily because it's
a more familiar term for most developers. Just remember that there's nothing
special about the inheritance hierarchy or any other aspect of the objects being
used as sources of Change notification within TIBET.

### AspectChange Notifications

When an object's set() method is invoked TIBET performs simple checks to see if
the inbound value matches the existing value. If so the operation is ignored. If
the value is going to change however, TIBET will capture the old value, the new
value, and the 'aspect' which is changing and construct an AspectChange signal. 

AspectChange signals are fired using TIBET's standard Event Hub sequence.

The implication of the previous statement is that there is a responder chain
computation performed for every origin, including origins serving as models.

As with UI signals, the Application and URI types are _always_ a part of
the responder chain for Change signals. This means that regardless of whether an
object is part of the UI of a page or not its Change events can be managed by
the current application controller or the current page/screen controller as well
as any delegated responders they may have configured.

All of the rules regarding signaling still stand. Each AspectChange signal has a
signal name (built from the property being changed), an origin identifier (built
from the source object's unique ID), and a payload with relevant event data.

##### Inheritance-Based Dispatch

Handlers for Change events of any form are typically dispatched using an
Inheritance policy. This means that the inheritance hierarchy of the signal is
used to compute a signal name that may change as the search proceeds.

Let's assume we update the phone number of an employee. The result of that
change is an AspectChange signal specific to the 'phoneNumber' aspect. From a
TIBET perspective the signal's inheritance hierarchy is computed as:

    PhoneNumberChange -> AspectChange -> Change

As the signal is dispatched TIBET looks for 'onPhoneNumberChange' handlers,
followed by 'onAspectChange' handlers, followed by 'onChange' handlers. The
first handler to successfully handle the event "wins" and lookup is terminated.
This approach allows you to manage change at whatever granularity makes sense.

### URNs as Value Holders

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

We can accomplish this using a TIBET URN.

URN instances provide an easy way to mirror the common Smalltalk idiom of a
ValueHolder, an object whose value changes over time which triggers a Change
event when it does. This is a common pattern for master-detail and other related
situations where the focal point for a bind needs to change consistently.

We start by registering a simple URN to serve as our ValueHolder via:

    var ce = URN.construct('currentEmployee');

A URN's name and ID are synonymous which makes them particularly well-suited to
serving as references to local JavaScript objects. In addition, if the URN
provided already exists the construct() call will return the existing instance.
This latter feature means that if you know the public name by which things are
registered you can access them from anywhere via the URN construct() call.

Any time we want to set the current employee to a different object (presumably
in the master table's onClick handler) we get a handle to that URN and use:

    ce.setContent(emp);   // point our URN at whatever's in emp

URI's setContent method works just like set(), and signals ContentChange (since
the aspect being changed is the 'content'). The result is that any handler in
the responder chain that is watching for ContentChange with 'currentEmployee' as
an origin will be invoked:

    Application.addHandler('onContentChangeOfCurrentEmployee', function(s) {
      // Update the detail form...
    });

Using URI instances with well-known names you can easily connect UI controllers
to their underlying data sources. This approach maintains a level of indirection
and isolation since no direct object references ever exist between components.

Because everything is signal based and independent of any specific references
you can unit test and/or functional test every handler. The Signal instance you
pass in effectively provides a form of dependency-injection for every handler.

# Data Binding

As our discussion of responder-chain processing outlined, changes to the UI are
automatically conveyed "downward" to responder chain objects including the tags,
URI controllers, and the application controller. This process inherently allows
a model's data to be updated in response to user events provided you handle
those events in either your tags, URI controllers, or application controller.

Likewise, changes in model objects always utilize the current Application and
URI controllers in the responder chain. As a result you can always put Change
handler logic on any of the controllers which are in force for the current
application and URI subset to update your views.

Given TIBET's automatic use of the application and URI controller chains for
events in both directions you could argue explicit UI binding isn't necessary,
at least for trivial applications. It is more efficient in many cases though.

A large percentage of state change handlers end up as repetitive boilerplate
methods which simply set/get values between your model and UI elements. As a
result using UI data binding can make things a lot simpler and more efficient
by eliminating the need for such boilerplate and directly leveraging the power
of URNs, Change events, and the rest of TIBET's infrastructure.

### Binding Syntax

Ultimately the binding syntax resembles a templating syntax in that you are
identifying the locations on the page which will receive dynamic data. The
difference is simply that binding syntax sets up an ongoing observation of the
data source while templating syntax provides a one-time splicing operation.

In TIBET the character used to signal an expression to be processed is the
&grave; symbol (\`). This symbol represents inline command expansion in the
TIBET Shell (and in many UNIX shells) and is a natural fit for binding
independently of your use of templating syntax such as {{handlebars}}.

The expressions processed by the binding process are TIBET Shell expressions,
which means you have a fair amount of flexibility in specifying your data
sources. One common approach is to refer to a URN containing the data.

Using a URN, a simple bind of the current employee's last name might be:

    <input type="text" value="`currentEmployee#lname`"/>

You can also place the binding syntax outside of an element as in:

    <span>`currentEmployee#lname`</span>

In this latter case we've effectively created a "read-only binding" since
there's no means by which the user can edit the span's content. Nevertheless, if
the value of currentEmployee#name were to change the span would be updated.

The examples we've used so far effectively bind to an "absolute path" in some
sense since our URN contains everything we need to know to find the data. We can
also bind in a more "relative path" sense using binding scopes.

##### Binding Scopes

In our previous master/detail example we probably have an entire suite of
fields, all of which are displaying a different property of the current
employee. It would be nice if we didn't have to repeat the currentEmployee
portion of the bind for every field in the detail form. That's one of the
features of using a binding scope.

TIBET lets you scope a set of binding expressions using a simple syntax:
 
    <form bind:scope="urn:tibet:currentEmployee">
      <input type="text" value="`fname`"/>
      <input type="text" value="`lname`"/>
      <input type="text" value="`phone`"/>
      <input type="text" value="`dob`"/>
      <input type="text" value="`salary`"/>
    </form>

In this case TIBET will evaluate each binding expression against the object
referenced as the bind:scope for the enclosing form. You can nest scopes to any
degree necessary, the only caveat is that each segment must make sense if you
were to build them up as a series of get() calls. So for our example here we
have "currentEmployee.get('fname')" etc.

In addition to their role in event responder chains, TIBET also leverages the
current URI controllers and the Application controller as binding scopes. In
other words your binds can rely on a set of default objects which can serve as
the root of your binding expressions:

    urn:tibet:ActionController -> urn:tibet:Application ->
        urn:tibet:SubdomainController -> urn:tibet:DomainController

By making your controllers part of the binding scope equation TIBET lets you
handle simple data-source management entirely within your controllers, without
the need for additional registration or scoping definitions.

##### Repeating Binds

So far we've focused on the detail portion of our master/detail example. What
about the master portion? How do we go about generating a table of repeating
rows from a data model?

Assuming we've put our data in an easily-accessible URN such as 'employeeJson'
we can generate a set of repeating fields using the following syntax:

    <!-- build out the table, leveraging repeat and TIBET's $_ 'item' variable.
    <table>
      <tr>
        <th>Lastname</th>
        <th>Firstname</th>
        <th>Phone</th>
        <th>Date Of Birth</th>
        <th>Salary</th>
      </tr>
      <tr bind:repeat="employeeJson.records">
        <td><input type="text" value="`$_.fname`"/></td>
        <td><input type="text" value="`$_.lname`"/></td>
        <td><input type="text" value="`$_.phone`"/></td>
        <td><input type="text" value="`$_.dob`"/></td>
        <td><input type="text" value="`$_.salary`"/></td>
      </tr>
    </table>

As TIBET iterates in response to the bind:repeat attribute value it places the
current "item" into the standard variable $_. We can reference this variable to
access the individual slots we need for each \<td\> element.

##### Binds As Responder Chain Updates

So what's really happening with TIBET binding?

In simple terms all TIBET does with a bind is to make sure that when a model
Change event is triggered any element(s) with binding attributes are part of the
responder chain.

In the absence of binding attributes only the URI controller and application
objects are in the chain. If you think about it that makes some sense given that
a Change event from a random object outside the DOM can't easily be mapped to
a particular UI control. TIBET defaults to simply the subset of the responder
chain that's a given in all cases: Application and URI controllers. And it turns
out that if you've handled all your Change events in these controllers you don't
have to do anything else, your views will update based on those handlers.

By adding binding attributes you're telling TIBET that there are specific parts
of the UI which _do_ need to be part of the responder chain for Change events.

By adding the tag to the chain the handlers for each tag type are given the
chance to update their state using data from the Change event. The result is
that regardless of how complex the logic might be to update child elements etc.
the tag type performs the work. This ensures that binding to complex widgets
works consistently and controllably.

# Formatters

It's a common requirement for UI elements to display data in a user-friendly
form which differs from the data representation of their model/source.

An example might be a currency value where the display includes a currency
symbol, thousands separator, and 2 digits of decimal precision while the
underlying data source simply holds a Number.

Likewise, it's common to want to offer users a wide variety of input formats
while ensuring that the data ultimately meets a specific set of requirements so
that it can be applied to the model in the correct format.

These input and output formatters as we refer to them in TIBET are forms of
"adapters" which allow you to match potentially incompatible models with
controls by adjusting the data formats so they are compatible.

Obviously you can (and often should) place this kind of data-adaptation logic in
either a "view model" or in your controllers. When that approach isn't
acceptable you can use formatters instead.

### Output Formatters

Output formatters are technically a chain of one or more types whose goal is to
transform data flowing from the model to the control into a display value. In
conjunction with data binding, an output formatter definition allows you to
adapt your model data to the specific needs of a control object.

If you were to visualize the data flow in "pipe" form you'd have:

    Model.data | OutputFormatter > Control

Since the control is implied by the bound attribute's element we simplify to:

    Model.data | OutputFormatter 

In concrete terms this translates into:

    <input type="text" value="`   `"/>

In the example here we're literally piping the salary data value through a
Salary type to format the result. This piping operation uses the [TIBET
Shell](The-TIBET-Shell) to perform the transformation. You can create a more
complex series of formatting operations by simply adding more formatters.

### Input Formatters

An input formatter is technically a chain of one or more types whose goal is to
transform the user-provided input value(s) into something a model object can
accept. An example might be a phone number formatter which strips parentheses,
dashes, dots, and other common syntactic sugars from phone number input before
passing the data to the endpoint of a bind.

As before, if you visualize the data flow in pipe form you have:

    Control | InputFormatter > Model

Since the control is implied by the bound attribute's element we simplify to:
 
    <input type="text" value="`{url=urn::currentEmployee#mobile, in=Phone}`"/>

Here we're taking the data from the field, piping it through the Phone type's
parse() routine and redirecting the result to the URN containing our model data.

### I/O Formatters

When you have a single attribute with both input and output formatting
requirements you need a way to describe both. This requires a little more syntax
to accomplish since we're now defining two separate pipes.

When you need to use two different types or filter chains for input and output
processing you should use the form:

    <input type="text" value="`{url="...", in="...", out="..."}`"/>


# Validators







