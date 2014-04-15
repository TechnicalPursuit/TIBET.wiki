## Introduction

[TodoMVC](http://todomvc.com) is a web Todo application specification
whose solutions provide a way to compare JavaScript frameworks. Solutions
for TodoMVC have been created in Backbone, Angular, and dozens of other
competing JavaScript frameworks. This document represents a design
blueprint and instructional walkthrough for implementing TodoMVC in TIBET.

The [specification](https://github.com/tastejs/todomvc/blob/gh-pages/app-spec.md)
is relatively simple but its functional requirements span the most
common operations found in modern web applications such as data binding
and routing.

For background on how TIBET deals with these subjects you may want to
read:

- [The TIBET Grid](The-TIBET-Grid)
- [TIBET Signaling](TIBET-Signaling)
- [TIBET Routing](TIBET-Routing)
- [TIBET Templating](TIBET-Templating)
- [TIBET Data Binding](TIBET-Data-Binding)

##### Document Formatting

For clarity we've italicized any original specification text segments
and placed our response in standard text and/or code blocks to highlight
the TIBET solution. If you see italics think "Specification".

In a few places we've removed content from the original specification and
noted them as `...snipped...` to point that out. Sometimes this is
purely to avoid overhead, but on occasion it's due to some aspect of the
original which we felt was overspecified given the goal of comparing
different approaches. Anything which specified "how to do it" we've
essentially ignored in favor of "what should it do".

Let's get started.


# Application Specification

_We have created this short spec to help you create awesome and
consistent todo apps. Make sure to not only read it, but also
understand._

Our goal is to recreate the functional requirements of the
specification. We feel proper assessment of the differences between
alternatives implies everything else is optional. We've kept to best
practices for TIBET in non-functionality areas.

## Template Application

_Our template should be used as the base when implementing a todo app.
Before implementing, we recommend you interact with some of the other
apps to see how they're built and how they behave. Check out the
Backbone app if you need a reference implementation. If something is
unclear or could be improved, let us know._

TIBET defines its own templates in a `dna` directory. For this example
we've chose to implement a zero-server version of TodoMVC based on the
'zero' dna template. This means the TIBET version is built to run
without a server.

## Structure

### Directory Structure

_Recommended file structure:_

_...snipped..._

_Try to follow this structure as close a possible while still keeping to
the framework’s best practices._

_...snipped..._

_Keep in mind that framework best practices on how to structure your app
comes first._

TIBET's directory structure is defined by each unique `dna` template.
The structure of the 'zero' template defines the recommended structure
for an application of this type.

### README

_All examples should include a README describing the framework, the
general implementation and the build process if required. There is an
example readme included in the template._

See the repository for the example itself.

### Dependency Management

_Unless it conflicts with the project's best practices, your example
should use bower for package management._

 _...snipped..._

TIBET provides package management via the [TIBET
Loader](The-TIBET-Loader). The loader uses XML-based manifest files
which describe the resources and dependencies in your application. TIBET
uses XML because the loader leverages the [TIBET Shell](The-TIBET-Shell)
and its tag-processing power, as does the tag system which is leveraged
in the solution we're about to present.

### Code

_Please try to keep the HTML as close to the template as possible._

_...snipped..._

TIBET's value proposition centers around using semantic markup tied to
underlying types. As a result we've chosen to replace the default HTML
template with what we believe is more reusable semantic markup
which embodies how a typical TIBET solution would be constructed.

That said, most of the original template content can still be
found, it's just been refactored into component tags.

For reference, here's the original, minus the HTML comments:

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>Template • TodoMVC</title>
    <link rel="stylesheet" href="bower_components/todomvc-common/base.css">
    <link rel="stylesheet" href="css/app.css">
  </head>
  <body>
    <section id="todoapp">
      <header id="header">
        <h1>todos</h1>
        <input id="new-todo" placeholder="What needs to be done?" autofocus>
      </header>
      <section id="main">
        <input id="toggle-all" type="checkbox">
        <label for="toggle-all">Mark all as complete</label>
        <ul id="todo-list">
          <li class="completed">
            <div class="view">
              <input class="toggle" type="checkbox" checked>
              <label>Create a TodoMVC template</label>
              <button class="destroy"></button>
            </div>
            <input class="edit" value="Create a TodoMVC template">
          </li>
          <li>
            <div class="view">
              <input class="toggle" type="checkbox">
              <label>Rule the web</label>
              <button class="destroy"></button>
            </div>
            <input class="edit" value="Rule the web">
          </li>
        </ul>
      </section>
      <footer id="footer">
        <span id="todo-count"><strong>1</strong> item left</span>
        <ul id="filters">
          <li>
            <a class="selected" href="#/">All</a>
          </li>
          <li>
            <a href="#/active">Active</a>
          </li>
          <li>
            <a href="#/completed">Completed</a>
          </li>
        </ul>
        <button id="clear-completed">Clear completed (1)</button>
      </footer>
    </section>
    <footer id="info">
      <p>Double-click to edit a todo</p>
      <p>Created by <a href="http://todomvc.com">you</a></p>
      <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
    </footer>
    <script src="bower_components/todomvc-common/base.js"></script>
    <script src="js/app.js"></script>
  </body>
</html>
```

We'll get to the TIBET version in just a moment...

## Functionality (Baseline)

We consider this to be the "non-negotiable" part of the TodoMVC spec.

We start out with an overview of the baseline tags and their
implementations. Once this foundation has been covered the individual
sections discuss how their particular functional requirement is
supported by the content here.

One point we should make before going further is that we've purposely
done a "heavy tag" treatment here even though in some sense that's not
necessary for an application this small. Our rationale was simple. TIBET
was designed for applications of much larger scale where a significant
part of the value proposition is the creation of a large reusable
library of tags.

We could have done the application using standard HTML5 markup and a
single application controller, instead we used a set of custom tags to
demonstrate how a larger application should be built to maximize reuse
across your development team.

### Markup

##### index.xhtml

Here's the TIBET version of index.html. Note that there are three
top-level tags: a todo:app tag which encapsulates TodoMVC widgets and
controllers, a t:url tag which defines the data source and storage
parameters, and a t:strings tag which provides a localizable string
table for the todo:app tag and its descendants. Each will be covered in
detail.

One final point before we go any further is that TIBET is an XHTML5 platform.
All TIBET template files must be well-formed XHTML. We've used the extension
`.xhtml` to reinforce that point.

```
<!doctype html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>TIBET TodoMVC</title>
  </head>
  <body>
    <todo:app bind:scope="#todos" t:strings="todo-strings"/>

    <t:url id="todos" href="localdb://todos-tibet"
      content="todo:model"
      save="snapshot" />

    <t:strings id="todo-strings"><![CDATA[{
      "todo:app:author": "Team TIBET",
      "todo:app:instructions": "Double-click to edit a todo",
      "todo:app:url": "http://www.technicalpursuit.com",
      "todo:clear:label": "Clear completed",
      "todo:filter:active": "Active",
      "todo:filter:all": "All",
      "todo:filter:completed": "Completed",
      "todo:input:title": "todos",
      "todo:input:placeholder": "What needs to be done?",
      "todo:toggle:label": "Mark all as complete"
    }]]></t:strings>
  </body>
</html>
```

If you're familiar with XML you probably noticed that the example above
doesn't list the xmlns declarations for the todo: or t: prefixes. This
is an option TIBET provides given that it preprocesses your file
content. If you're going to use an external validator you'd need to
declare the xmlns for any non-HTML namespaces in your document.

##### todo:app Expansion

Where did the rest of the original template markup go? In our version of
TodoMVC we've factored the template into what we believe is the most
modular and potentially resuable set of widgets. In particular the tag
tree resembles:

```
todo:app
  todo:input            // the input cell
  todo:toggle           // the complete-all checkbox
  todo:list             // the todo list itself
    todo:item           // an individual todo list item.
  todo:status           // the application 'status bar'
      todo:count        // current todo list counter
      todo:filters      // filter control (all, active, completed)
      todo:clear        // the clear-completed control
```

Each of these tag templates is outlined in the sections below.

##### todo\_app.xhtml

The top-level todo:app tag's template is perhaps the most important one.
This is where the overall structure of the application is defined, and
where many of the most important bindings are declared.

```
<section t:tag="{{@@typename}}">
  <todo:input/>
  <section exist:irrelevant="`empty`">
    <todo:toggle exist:checked="`isComplete`"/>
    <todo:list bind:in="todos"/>
  </section>
  <todo:status exist:irrelevant="`empty`"/>
</section>
<footer>
  <p>{{@@@instructions}}</p>
  <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
  <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
</footer>
```

Since this is our first template file let's take it line-by-line.

###### Line 1

```
<section t:tag="{{@@typename}}">
```

This is the section element formerly known as #todoapp. The t:tag
attribute is a TIBET attribute which allows the transformed element to
retain a back-reference to the original semantic tag type.

TIBET uses Handlebars syntax, doubled-curly-braces, to delineate where
one-time substitutions should be made.

The @@typename reference in our t:tag attribute is TIBET syntax for a
helper method, a method on the current tag (or elsewhere) whose result
is the value, effectively `this.typename()` or, if that doesn't exist,
`this.get('typename')`.

The resulting `t:tag="{{@@typename}}"` syntax is an idiom you'll see
throughout TIBET templates.

##### Copied attributes

Whenever you use a custom tag and template TIBET will automatically copy
any attributes on the original tag (as authored) onto the first tag it
encounters in your template.

Although you don't see them on the template we authored the tag as:

```
<todo:app bind:scope="#todos" t:strings="todo-strings"/>
```

As a result of how it was authored our outer tag really is:

```
<section t:tag="{{@@typename}}" bind:scope="#todos" t:strings="todo-strings"/>
```

The bind:scope attribute is part of TIBET's [Data
Binding](TIBET-Data-Binding) subsystem. The bind:scope attribute defines
a binding scope, essentially an object which serves as the root for any
descendant binds.

In our case we've bound our todo:app instance to the data represented by
the TIBET URL localdb://todos-tibet, a reference to a localStorage location
whose key is 'todos-tibet'. This is accomplished by referencing
'#todos' in our bind:scope attribute.

In a similar fashion we reference a string table by using the t:strings
attribute and pointing to our inline string table element. Both the
string table and the t:url tag can leverage inline or remote (href) data.

##### TIBET localdb URLs

Without getting too sidetracked, TIBET's URI types include both standard
schemes such as http, https, and webdav: as well as a few non-standard
ones like localdb. The scheme (aka protocol) tells TIBET which specific
type should handle the URL.

Our localdb://todos-tibet URL will be handled by a type which is aware
of what's needed to load and save data to and from localStorage. That
type also understands we may want to snapshot data whenever it changes,
or allow it to be dirty, or support undo, etc. In our case we want
snapshotting and we want to use the todo:model type to serve as our
content interface.

###### Line 2

```
<todo:input/>
```

Simple. We've wrapped all the tags relative to the input cell which
creates new Todo items in a reusable widget named todo:input. We'll see
what's in that template shortly.

###### Line 3

```
<section exist:irrelevant="`empty`">
```

We've introduced a new prefix here, `exist:`. This prefix is a
TIBET extension which is used for binding so-called "existence
attributes". As discussed in [TIBET Binding](TIBET-Data-Binding) these
attributes are a challenge since their mere existence is enough to set
them to 'true' in all cases. Here we only want the irrelevant attribute
if our binding expression `empty` evaluates to true.

Any time you're reading a binding expression you can convert it to an
access path where the path is made up of all the bind references between
your current element and the top of the page. At the top level we're
looking at `resolve('#todos')` while here we're resolving
`#todos.empty`.

Why 'irrelevant' rather than 'relevant'? Because we want an attribute
that defines the exception case not the default case. For example,
'readonly', 'disabled', and 'required' define exception cases. By
default things are relevant, readwrite, enabled, and optional. We only
want to add attributes when the element in question is an exception,
irrelevant rather than relevant.

###### Line 4

```
<todo:toggle exist:checked="`isComplete`"/>
```

Another example of an existence attribute binding. In this case we want
our checked state to be driven by `resolve('#todos.isComplete')`. As we'll
see, `isComplete` is ultimately a method on todo:model which returns true
if all the todo items have been completed. So this binding allows us to
mirror the proper state of the list on the toggle.

###### Line 5

```
<todo:list bind:in="todos"/>
```

Perhaps the most important widget, the todo:list itself. The template
for the list is covered a bit later. For now just note that we're
introducing another bind-prefixed attribute here. Instead of bind:scope
we're using bind:in. 

The bind:in attributes defines STDIN, effectively making this a
read-only binding. The list itself has no ability to update (items do)
so the list uses a read-only binding syntax. Note this means we'll
`resolve('#todos.todos')`. Yeah, that's a thing. The todo:model instance
accessed via #todos has a getTodos method which returns the filtered list
of items. That's what we bind our list to...the filtered item list.

###### Line 6

```
</section>
```

Close the section-formerly-known-as-#main.

###### Line 7

```
<todo:status exist:irrelevant="`empty`"/>
```

Essentially identical to Line 3, but we're marking our todo:status
widget as being irrelevant when there are no active todo items. The
todo:status widget contains our count, filter, and clear controls.

###### Line 8

```
</section>
```

Close the section-formerly-known-as-#todoapp.

###### Line 9

```
<footer>
```

Open the original footer section from the template. In translating the
suggested index.html template into tags we decided to retain the footer
pretty much as-is. Factoring into a tag didn't make a lot of sense for
this demonstration.

###### Line 10

```
<p>{{@@@instructions}}</p>
```

Another of those pesky helper methods...or is it? Actually this is a
string-table lookup. Note the three (3) `@@@` commat symbols. This is a
TIBET convention which allows you to reference localizable string table
keys from directly within your templates.

The key you use in your template can be simple like `instructions` is
here. TIBET will automatically qualify keys with the type associated
with the template. So the real key here is `todo:app:instructions`.

##### String Tables

While we don't show it in this particular example, TIBET integrates
support for the LISA TMX standard which allows you to extract all your
strings into a standard XML file for translation by industry-standard
translation consoles. The content of these files can be used directly or
you can leverage strings in a less formal fashion. In all cases, whether
you choose to use a simple JSON table as we've done here, or to use TMX,
TIBET provides automatic localization lookups from all string
constructors and templates.

###### Lines 11-14

```
<p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
<p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
</footer>
```

More of the same. Primarily static content, with a couple of string
table lookups for author and url.

##### @ vs. @@ vs. @@@

So far we've only seen '@@' and '@@@' but TIBET also uses a single '@'
to denote an attribute reference. We'll see examples as we work through
more templates, but to recap:

```
@   - Attribute reference. Effectively $TAG.getAttribute(X).
@@  - Helper method call. Effectively $TAG[X](). 
@@@ - String reference. Effectively $TAG.getString(@@typename + ':' + X).
```

That's it for the todo:app tag template. Let's move on.

##### todo\_input.xhtml

```
<header t:tag="{{@@typename}}"/>
  <h1>{{@@@title}}</h1>
  <input placeholder="{{@@@placeholder}}" autofocus on:change="CreateItem" ui:format="trim()"/>
</header>
```

###### Line 1

```
<header t:tag="{{@@typename}}"/>
```

Our standard t:tag idiom, applied to the header element our todo:input
maps to. The use of the header tag is based on the original template
choice. In a more reusable widget we'd be unlikely to make todo:input a
header.

###### Line 2

```
<h1>{{@@@title}}</h1>
```

The original template's 'h1' element with a string-table lookup. Recall
the key is really `todo:input:title`.

###### Line 3

```
<input placeholder="{{@@@placeholder}}" autofocus on:change="CreateItem" ui:format="trim()"/>
```

Here we're using @@@ to access a placeholder string. That's nothing new
at this point but we have introduced two new things: an on:change and
a ui:format attribute.

##### on:* (on:star) events

As part of the [TIBET Signaling](TIBET-Signaling) subsystem TIBET uses
the on: attribute prefix to remap low-level events into semantic
signals. The prefix on: is essentially ignored but the portion of the attribute
name after the colon names the low-level event being remapped.

For example, to remap some common HTML5 events you might use:

```
onclick => on:click="Toggle"
onblur => on:blur="Validate"
onplay => on:play="Play"
```

With these mappings we can create signal handlers for Toggle, Validate,
and Play rather than click, blur, and play. This gives our code a much
more readable and accessible feel. It also makes testing easier since
we're no longer relying on low-level events. We can signal Toggle from
our test without having a UI attached if that's useful.

You can use the on: prefix with any standard event for the element in
question, as well as any synthetic event TIBET manufactures for the
element. An example of a manufactured event is 'activate' which TIBET
uses to blend click and key events for certain controls.

##### ui:format

The ui:format attribute defines an input formatter. Input formatters are
discussed in the documentation on [Data Binding](TIBET-Data-Binding) although
they're actually orthoganal to binds.

The ui:format attribute is effectively sugar for:

```
TP.format($INPUT, value);
```

The 'value' in the previous code snippet is whatever the attribute value
is set to. Our specific example here therefore translates to:

```
TP.format($INPUT, 'trim()');
```

This invokes the format call with the trim() function as the format
resulting in all leading and training whitespace being stripped from
the user's input.

###### Line 4

```
</header>
```

Close the header for our todo|input.

##### Recap

This particular widget is named todo:input, but if you take a look at it
you'll see that it actually has no dependencies on Todo items. It's a
generic input control which fires a CreateItem event when it receives
new input, which it trim()'s. 

If we named it something a little more generic, say item:input, and
documented that it took a placeholder string, trim()'d input, and fired
CreateItem, we could reuse it in any application.

That's the point of TIBET's approach. Don't code what you can't reuse.

For the templates which follow we'll skip the line-by-line and provide
summary discussions since we've covered most of the unique aspects and
attributes at this point.

##### todo\_toggle.xhtml

```
<div t:tag="{{@@typename}}">
  <input id="{{@@oid}}-toggle" type="checkbox" exist:checked="@">
  <label for="{{@@oid}}-toggle">Mark all as complete</label>
</div>
```

By now the t:tag="{{@@typename}}}" idiom should be apparent. This small
snippet is used on virtually every custom tag template to ensure that
the original tag type is preserved on the HTML5 actually being rendered.

In this template we introduce the @@oid helper method. As mentioned
earlier the @@ prefix defines a helper method call. TIBET automatically
looks for a method on the current tag type, and failing that will try to
invoke get() using the name. In this case that results in a get('oid')
call which returns the current instance's OID value. This gives your
templates a way to leverage a common root UUID.

###### Attribute copy-down

Perhaps the most interesting part here is the exist:checked="@"
reference. The exist:checked attribute is one we've seen before. What
does "@" mean? The standalone '@' is shorthand in TIBET for the current
attribute name. So exist:checked="@" expands to
exist:checked="@exist:checked". The result is that this ultimately
copies the attribute from the enclosing context down onto the current
tag. This shorthand makes it easy to use outer tag attributes as
parameters for internal tags.

While we're on the subject we should restate that all attributes on
the original outer tag are automatically copied onto the template's
outer tag. So regardless of which attributes we use on the original
todo:toggle they'll automatically be on our 'div' in this case.

##### todo\_list.xhtml

```
<ul t:tag="{{@@typename}}">
  <todo:item bind:repeat="true"/>
</ul>
```

On the surface this one's pretty simple, it's a 'ul' for our todo:list
containing a todo:item as a repeating template. How do we know it
repeats? The bind:repeat attribute on the item tells us.

What makes this a little more interesting than it might first appear is
that the value of a bind:repeat attribute is a condition. The best way to
think of a bind:repeat is to imagine the following pseudocode:

```
$REPEAT = resolve($TAG.getAttribute('bind:repeat'));

for ($ITEM in $SCOPE) {
  if ($REPEAT) { 
    // clone template, render, and append it.
  }
  $REPEAT = resolve($TAG.getAttribute('bind:repeat'));
}
```

What we see here is effectively a `for/in/while` loop. The for/in
portion is `for $ITEM in $SCOPE` where $SCOPE refers to the current
binding scope ('#todos.todos' based on our todo:app template).

The `while` condition is whatever expression is found in bind:repeat. In
our example that expression is set to 'true' which is equivalent to
saying `while(true)` or, iterate across "all the things".

##### todo\_item.xhtml

```
<li t:tag="{{@@typename}}">
  <input type="checkbox" exist:checked="`completed`" on:activate="ToggleComplete"/>
  <label on:dblclick="EditItem">`title`</label>
  <input type="text" on:change="ItemEdited">
  <button on:activate="DeleteItem"></button>
</li>
```

The todo:item template contains a single 'li' element which holds the
controls specific to a single todo item.

The checkbox has its checked attribute bound to the completed property
of the current $SCOPE (which will effectively be $ITEM based on the
bind:repeat attribute which is automatically copied to the 'li' from the
todo:item element in our todo:list template). It also maps any
activation of the control to fire a ToggleComplete signal.

The label has a "content binding" for the title property. It also uses
an on:dblclick attribute to remap dblclick events into EditItem events.
This allows our controller to implement onEditItem rather than
onDblclick.

The text field has an attribute value binding for title. It also uses
on:change to trigger a ItemEdited event. This event tells the controller
that a new title has been provided. Logic for how to process the update
is in the controller.

Finally, the button uses on:activate to trigger a DeleteItem event. The
controller can then access the current item's index and request that the
model remove the item at that index. Change notification from the model
will trigger rendering updates.

##### todo\_status.xhtml

```
<footer t:tag="{{@@typename}}">
  <todo:count/>
  <todo:filters/>
  <todo:clear/>
</footer>
```

The todo:status tag is a simple wrapper around our counter, filter, and
clear completed controls. It doesn't require anything special itself.

##### todo\_count.xhtml

```
<span t:tag="{{@@typename}}"><strong>`activeCount`</strong>
{{@@pluralize(`activeCount`)}} left</span>
```

Most of what you see here should feel pretty familiar by now. We've got
a simple span with our t:tag idiom and we've got a bind to
`activeCount` which ultimately expands to resolve('#todos.activeCount').

We also have a helper method reference to @@pluralize with activeCount
as the parameter value. This requires TIBET to do a little extra work
since we're dealing with a binding inside a template substitution. The
implication here being that TIBET has to handle things in the right
order to properly resolve nested substitutions of this form. Which it
does :).

##### Helper Methods

We've mentioned helper methods briefly already as operations prefixed by
'@@'. The examples in the TodoMVC application here are pretty simple,
but you can make things more complex by adding a Type in front of the
helper function name. 

For example, we could move our pluralize method onto the String type so
it's more accessible to all applications and tags. In that case we might
invoke it via something like:

```
@@String.pluralize(`activeCount`, 'item')
```

Being able to access helpers from other types is a fairly simple
extension but one that lets you factor your code more effectively.

##### todo\_filters.xhtml

```
<ul t:tag="{{@@typename}}" on:click="SetFilter" data-filter="`filter`">
  <li>
    <a href="#/" data-filter="all">{{@@@all}}</a>
  </li>
  <li>
    <a href="#/active" data-filter="active">{{@@@active}}</a>
  </li>
  <li>
    <a href="#/completed" data-filter="complete">{{@@@completed}}</a>
  </li>
</ul>
```

For the filter controls we've kept the original markup largely intact
but we've made a few key additions.

We added data-filter="\*" attributes to make it easier to match the
class="selected" attribute from the original template to the
proper link element. In this case there's a bit of a hidden dependency
in that our values on the link elements must match those in the todo:model
type. This isn't terrible since this widget is built specifically for that
model. Still, to make the widget more reusable we'd want to get the values 
for these filters directly from the model.

On the 'ul' we've added a data-filter attribute bound to the 'filter'
property of the current $SCOPE (aka the model). This binding gives us a
way to access the model's stored filter value at runtime so we can update
our display any time the filter changes.

##### One-time bindings

We mentioned above that a more reusable and maintainable version
wouldn't hardcode the string values of 'all', 'active', and 'complete'.

In the alternative presented below we leverage a one-shot binding to
access the model (it's what's in $SCOPE after all) and then
resolve('type.FILTER.ACTIVE'). This essentially does a
$SCOPE.get('type').get('FILTER').get('ACTIVE') which should return the
current encoding for the constant in question:

```
<a href="#/active" data-filter="``type.FILTER.ACTIVE``">{{@@@active}}</a>
```

If you look closely at the above example you'll see that we've used
doubled backticks for the bind. This syntax tells TIBET this is a
one-time binding, effectively like {{ }}, but for a bind. This is
necessary here since we want to access data through a bind but we're
accessing a constant. Having TIBET maintain binding overhead after the
initial values are set isn't worthwhile.

##### todo\_clear.xhtml

```
<button t:tag="{{@@typename}}" exist:irrelevant="`!completeCount?`"
  on:activate="ClearCompleted">{{@@@label}} (`completeCount`)</button> 
```

There's not much to our todo:clear control which we haven't already
covered. We're again using our t:tag idiom. We've also got an
exist:irrelevant which sets the irrelevant existence attribute if the
value is true. We're translating activation into ClearCompleted to make
our controller logic more literate. And we're binding the completeCount
value of our model into the text of the button.

What's the `!completeCount?` syntax all about?

TIBET uses the '?' suffix much like Ruby, as shorthand for
'asBoolean()'. So 'completeCount?' means take the result of
get('completeCount') and add asBoolean() to it. If completeCount returns
0 we get 'false', otherwise we get 'true'. We then take that value and
negate it via the leading '!'. The result is that we'll get an
irrelevant attribute when the completeCount is 0.

##### All Together...

If you fully expand all our templates into a single top-level index.xhtml
(with tagnames in place) you'd have:

```
<section t:tag="todo:app" bind:scope="#todos">
  <header t:tag="todo:input"/>
    <h1>{{@@@title}}</h1>
    <input type="text" placeholder="{{@@@placeholder}}" autofocus
      on:change="CreateItem" ui:format="trim"/>
  </header>
  <section exist:irrelevant="`empty`">
    <div t:tag="todo:complete" exist:checked="`isComplete`">
      <input id="{{@@oid}}-toggle" type="checkbox" exist:checked="@">
      <label for="{{@@oid}}-toggle">Mark all as complete</label>
    </div>
    <ul t:tag="todo:list" bind:in="`todos`">
      <li t:tag="todo:item" bind:repeat="true">
        <input type="checkbox" exist:checked="`completed`" on:activate="ToggleComplete"/>
        <label on:dblclick="EditItem">`title`</label>
        <input type="text" on:change="ItemEdited">
        <button on:activate="DeleteItem"></button>
      </li>
    </ul>
  </section>
  <footer t:tag="todo:status" exist:irrelevant="`empty`">
    <span t:tag="tod:count"><strong>`activeCount`</strong>
      {{@@pluralize(`activeCount`)}} left</span>
    <ul t:tag="todo:filters" on:click="SetFilter" data-filter="`filter`">
      <li>
        <a href="#/" data-filter="all">{{@@@all}}</a>
      </li>
      <li>
        <a href="#/active" data-filter="active">{{@@@active}}</a>
      </li>
      <li>
        <a href="#/completed" data-filter="completed">{{@@@completed}}</a>
      </li>
    </ul>
    <button t:tag="todo:clear" exist:irrelevant="`!completeCount?`"
      on:activate="ClearCompleted">{{@@@label}} (`completeCount`)</button> 
  </footer>
</section>
<footer>
  <p>{{@@@instructions}}</p>
  <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
  <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
</footer>
```

It's useful to point out you could implement this particular application
using this as your index.html while putting all your logic into a single
application controller. But that doesn't provide a very useful
comparison of how the framework stacks up when trying to build
large-scale applications. Factoring into reusable tags hopefully helps
you see how a large application is much easier to maintain using TIBET
and semantic markup you can reuse as tag bundles.

One additional point we'll make regards MVC. You might have noticed all
the binds point to the model. There are no bindings to a controller.
That's in keeping with the proper separation of concerns for classical
MVC. The views observe the model for state change. The controllers
observe the views for events. As we'll see when we get to the JavaScript
section that's precisely how TIBET organizes your code.

With the markup in place let's take a look at the changes to the CSS.

### CSS

One of the big issues with larger web applications is the tendency for
everything to become qualified via CSS ids and class names. This often
ends up as "class-itis", a variation on the HTML "div-itis" problem.

It's unfortunately all too common to have CSS files with dozens of IDs
and hundreds of classnames which are essentially lousy encodings of tag
names and states. That's just plain wrong and it's due largely to a lack
of semantic markup.

TIBET's approach provides the semantic markup you need to create CSS
that doesn't rely on IDs and classes when it should be relying on tags.

To make things easy, TIBET automatically loads your CSS with your tags.
When you use a tag in your markup TIBET will query the tag type for any
CSS metadata and then ensure that the proper CSS content is loaded for
those tags.

The proper way to refer to a custom tag, since TIBET uses XHTML (the XML
form of HTML) is to use the following rule form:

```
prefix|localname {
}
```

This is standard CSS for associating a rule with an XML element. The
prefix must be defined in an @namespace rule, but TIBET handles much of
that for you provided that you're using the canonical prefixes for each
namespace URL.

In the sections below we've left out the individual declarations except
where they vary from those found in the specification's base.css file.
The focus here is on how TIBET would reorganize the base.css rules to
improve clarity and long-term maintainability.

##### CSS Reset

Before we look at the individual tags we should point out that TIBET
automatically includes a common CSS reset file which sets a baseline for
common elements like html, body, lists, etc. to ensure that the style
sheets set by different user agents don't create an inconsistent
foundation.

##### todo\_app.css

Top-level `#todoapp`, `#main`, and `#info` rules go here, but they get
converted from their current ID-driven model to tag-driven versions. The
`#todoapp h1` rule in the default template is poorly organized since the
h1 element is more relevant to the header section than the overall app.
It should have been `#header h1`, but either way it migrates to the
todo|input tag's CSS file in the TIBET version.

```
/* formerly #todoapp */
todo|app {
}

/* formerly #todoapp input::... */
todo|app input::{{@browser}}-placeholder
}

/* formerly #main. The tag only has one child section element. */
todo|app > section {
}

/* formerly #info. The info footer lives inside our app tag. */
todo|app > footer {
}

/* formerly #info a */
todo|app > footer a {
}
```

One rule we add here is a relevancy-driven rule. With this rule we're
saying that any descendant element of the todo:app tag which is flagged
irrelevant will, by default, be set to diplay:none. The attribute itself
is managed by the types.

    todo|app *[pclass:irrelevant] {
      display: none;
    }

##### todo\_input.css

Existing `#todoapp h1`, and `#header` rules migrate to the todo:input
tag.

```
/* formerly #header */
todo|input {
}

...snipped...

/* formerly #todoapp h1 */
todo|input h1 {
}

/* formerly #new-todo */
todo|input input {
}
```

##### todo\_toggle.css

Existing `#toggle-all` variants and `label[for="toggle-all"]` rules go here. The original toggle-all element was the pure input cell. In our case we've created a DIV wrapper which holds the input and label elements so the rules reflect that change via child selectors.

```
/* formerly #toggle-all */
todo|toggle > input {
}

/* formerly label[for="toggle-all"] */
todo|toggle > label {
}
```

##### todo\_list.css

All `#todo-list li` variants go elsewhere since they're actually styles
for the items in the list, not the list itself. Variants of `#todo-list
li` are more appropriately `todo|item` rules. What's left is a single
rule.

```
/* formerly #todo-list */
todo|list {
}
```

If you did want to override the default style for a list item within
this particular container type you could do it via:

```
todo|list todo|item {
}
```

If you wanted to change it for a specific instance of list you could
fall back to an ID or other qualifier as in:

```
todo|list#urgent-todos todo|item {
}
```

##### todo\_item.css

The bulk of the template CSS rules are `#todo-list li` rules which
we organize as todo|item rules. We don't list them all here but assume
they all migrate to the item's CSS file.

There are a couple of minor changes to the default template structure
here. First, the enclosing \<div class="view"\> element has been
removed. Second, the label and input cell have been placed together. As
a result the rules in the CSS have to be altered to not assume a div and
the layout declarations must be updated to match the original display
format.

```
/* formerly #todo-list li */
todo|item {
}

/* formerly #todo-list li:last-child */
todo|item:last-child {
}

...snipped...
```

Note that since we've got the ability to specialize via the outer tag we
can get rid of the rampant classitis and stick to todo|item with simple
child or descendant selectors.

```
/* formerly #todo-list li .toggle */ 
todo|item input {
}

/* formerly #todo-list li .view */
todo|item > div {
}

/* formerly #todo-list li .edit */
todo|item > input {
}

/* formerly #todo-list li .destroy */
todo|item button {
}
```

We could further quality the button or other sub-component elements in
the previous rules but we don't really need to. The selectors provided
here are sufficient for the current markup and are easiest to maintain.

##### todo\_status.css

Rules for the former `#footer` go here. 

```
/* formerly #footer */
todo|status {
}

...snipped...
```

##### todo\_count.css

The original `#todo-count` rules go here.

```
todo|count {
}
```

##### todo\_filters.css

Anything formerly qualified via `#filters` goes here. Other than swapping
a less-maintainable ID selector for an element selector the rules for
\#filters map over pretty directly since the markup of todo:filter
matches the original markup.

```
/* formerly #filters */
todo|filters {
}

...snipped...
```

##### todo\_clear.css

Previous rules for `#clear-completed` go here.

```
/* formerly #clear-completed */
todo|clear {
}

todo|clear:hover {
}
```

##### All together...

TIBET automatically merges CSS files for the tags you use into the page
for you. In this particular case, since all these tags reside in the
`todo` namespace, a namespace-wide CSS file would exist in the form of
@import rules referencing each element in the namespace. This file can
be pre-processed into a single contatenated and compressed (into LESS)
file which is loaded for the namespace if desired.

##### todo\_.css

Yeah, that's the name. Think of it as 'todo:' converted to something you
can store on a file system. All common CSS for the todo: namespace can
be found in todo\_.css.

```
@namespace todo url("http://www.technicalpursuit.com/2013/todomvc");

@import url("todo_app.css");
@import url("todo_input.css");
@import url("todo_toggle.css");
@import url("todo_list.css");
@import url("todo_item.css");
@import url("todo_status.css");
@import url("todo_count.css");
@import url("todo_filters.css");
@import url("todo_clear.css");
```

### JavaScript

With our markup and CSS in place it's time to examine the JavaScript we
need to write to support our application behaviors.

One key goal of TIBET's [Signaling](TIBET-Signaling),
[Routing](TIBET-Routing), and [Data Binding](TIBET-Data-Binding)
support is to minimize the need any kind of repetitive boilerplate code.

We don't think you can entirely eliminate JavaScript. XForms tried that
and it didn't turn out too well. 

We _do_ think you can try to keep the focus of your code where it
provides the most leverage, namely on creating intelligent, reusable
models and controllers.

##### main.js

The main.js file is a common bootstrap file for all TIBET applications.
This is the logical place to put any startup configuration logic for your
application you don't want in a specific tag type. 

For everything to work properly we need to attach our controller to the
Application as a delegate. This will tie our todo:app tag into the
responder chain so it can serve as a common handler for events.

TIBET sends an AppStart sequence of signals when it begins running your
application so an easy way to tie our controller into place is to
leverage an onAppStart handler.

```
Application.defineHandler('onAppStart', function(signal) {
  this.addDelegate('todo:app');
});
```

##### todo\_model.js

Since we have a specific data model which includes a number of
behavioral rules the best approach is to create a Content subtype which
lets us leverage built-in support for loading, storing, validating, and
otherwise managing our model.

The code here assumes our model is JSON-based and has the following
general form:

```
{
  "todos": [
    {
      "title": <string>,
      "completed": <string.boolean>
    }
  ],
  "filter": <string.constant>
}
```

The todos array contains entries for each todo item. Keys are based on
suggestions from the specification: title, completed. We dispense with the
specification-recommended 'id' key since unique ids aren't necessary.

The filter key is used to store the current filtering state of the model
(per the spec).

Below is the implementation in heavily commented form to help clarify
the purpose of each method in the model. Note that we've commented on
which controls impact/require which methods. This isn't typical for a
model obviously since we don't want the model to be aware of its
consumers. For example purposes it helps clarify things though.

```
// ---
// Type Definition
// ---

TP.JSONContent.defineSubtype('todo:model');

// Tell the type what key is used to access the item array.
// TP.JSONContent provides generic support for collection-oriented JSON.
'todo:model'.setItemKey('todos');

// Tell the type what object to clone as an item template. Along with
// collection-oriented support the TP.JSONContent type provides basic
// CRUD support. We need to tell it what to use during addItem calls.
'todo:model'.setItemTemplate({
  title: 'title',
  completed: false
}); 

/**
 * Provide type-specific filtering constants. Strictly-speaking we could
 * skip these and avoid validating the filter setting. Or we could use a
 * JSON Schema to define them. For this demo we'll do it manually.
 * @type {Enum}
 */
'todo:model'.Type.defineConstant('FILTER', {
  ALL: 'all',
  ACTIVE: 'active',
  COMPLETE: 'complete'
});

// ---
// Instance Definition
// ---

/**
 * Clear all todos from the list which have been completed. The
 * todo:clear control ultimately results in this method being called.
 */
'todo:model'.Inst.defineMethod('clearCompleted', function() {
  this.$get('content').compact(function(todo) {
    return todo.get('completed'); 
  });
  this.changed();
});

/**
 * Return the count of active items still todo. The todo:count control
 * makes use of this information.
 * @return {Number}
 */
'todo:model'.Inst.defineMethod('getActiveCount', function() {
  return this.$get('content').select(function(todo) {
    return !todo.get('completed');
  }).getSize();
})

/**
 * Returns the count of completed items in the list. The todo:clear
 * control displays this number for reference.
 * @return {Number}
 */
'todo:model'.Inst.defineMethod('getCompleteCount', function() {
  return this.$get('content').select(function(todo) {
    return todo.get('completed');
  }).getSize();
});

/**
 * Return the todo items which are appropriate for the current
 * filter state. The todo:list control displays only those items which
 * match the current filter state. This provides that list.
 */
'todo:model'.Inst.defineMethod('getTodos', function() {
  var type = this.get('type');
  var filter = this.get('filter');

  switch (filter) {
    case type.FILTER.ACTIVE:
      return this.$get('content').select(function(todo) {
        return !todo.get('completed');
      });
      break;
    case type.FILTER.COMPLETE:
      return this.$get('content').select(function(todo) {
        return todo.get('completed');
      });
    default:
      return this.$get('content');
  }
});

/**
 * Return true if all items in the list are complete. The todo:toggle
 * control relies on this to ensure it reflects the proper state. If all
 * items are complete then the toggle is checked.
 * @return {Boolean}
 */
'todo:model'.Inst.defineMethod('isComplete', function() {
  return this.getActiveCount() === 0;
});

/**
 * Set the completed state on all todos to the value provided. The
 * todo:toggle control ultimately triggers this method to force all
 * items to reflect whatever state the toggle has.
 * @param {Boolean} flag The new completed state to be set.
 */
'todo:model'.Inst.defineMethod('setComplete', function(flag) {
  var todos = this.get('content');
  todos.perform(function(todo) {
    todo.set('completed', flag, false);   // turn off signaling w/'false'
  });
  this.changed(todos);    // signal once all changes are complete.
});

/**
 * Sets the current filter observed by the getTodos method. The
 * todo:filters control ultimately directs the value here.
 * @param {String} filter A filter string from the FILTER constants.
 */
'todo:model'.Inst.defineMethod('setFilter', function(filter) {
  var filters = this.getType().FILTER;
  if (!filters.hasKey(filter)) {
    this.raise('InvalidFilter', filter);
  }
  this.set('filter', filter);   // This triggers change() for us.
});
```

That's our model.

As you'd expect todo:model is focused on encapsulating the actual data
such that consumers are not aware of whether it's stored as JSON, XML,
random strings, etc. The only thing that consumers need to be concerned
about is the API the model supports and that it trigger the proper
change() notifications when it mutates.

Although we've gone to the trouble to comment on related controls it's
important to note that this model is completely reusable regardless of
the specifics of any particular UI. We can build any Todo UI we'd like
using this model.

On to the primary controller.

##### todo\_app.js

The todo:app tag is an example of what we'd call a "controller tag" in
that its responsibilities focus on managing the events across a set of
subcomponents and tying them to a model. It's an "application
controller" in classical MVC terms.

As we showed in the template overview the todo:app tag is a section
element which renders the various tags which make up the 'real UI'.
Those tags trigger events which trickle up the responder chain through
their encapsulating tags. 

The todo:app tag's role is to provide a common binding scope for the
model, thereby tying that model to the embedded controls, and to provide
a common backstop for the events triggered by those embedded controls.

```
'html:section'.defineSubtype('todo:app');

// ---
// CRUD Handlers
// ---

/**
 * Respond to notifications of new item content in the todo:input cell.
 * @param {Signal} signal The CreateItem signal being handled.
 */
'todo:app'.defineHandler('onCreateItem', function(signal) {
  this.getModel().createItem(signal.getPayload());
});

/**
 * Respond to notifications from the todo:item's delete button.
 * @param {Signal} signal The DeleteItem signal being handled.
 */ 
'todo:app'.defineHandler('onDeleteItem', function(signal) {
  this.getModel().deleteItem(signal.getPayload());
});

/**
 * Respond to notifications that a todo:item input cell has changed value.
 * @param {Signal} signal The UpdateItem signal being handled.
 */
'todo:app'.defineHandler('onUpdateItem', function(signal) {
  this.getModel().updateItem(signal.getPayload());
});

// ---
// Non-CRUD Handlers
// ---

/**
 * Respond to notifications of activation of the todo:clear control.
 * @param {Signal} signal The ClearCompleted signal being handled.
 */
'todo:app'.defineHandler('onClearCompleted', function(signal) {
  this.getModel().clearCompleted();
});

/**
 * Respond to notifications from the todo:filters control of filter change.
 * @param {Signal} signal The SetFilter signal being handled.
 */
'todo:app'.defineHandler('onSetFilter', function(signal) {
  this.getModel().setFilter(signal.getPayload('value'));
});

/**
 * Respond to notifications of activation of the todo:toggle control.
 * @param {Signal} signal The ToggleAll signal being handled.
 */
'todo:app'.defineHandler('onToggleAll', function(signal) {
  this.getModel().setComplete(signal.getPayload('value'));
});

// ---
// Routes
// ---

// Routes of the form '/'
'todo:app'.defineHandler('onRetrieve', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ALL);
});

// Routes of the form '/active'
'todo:app'.defineHandler('onRetrieveActive', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ACTIVE);
});

// Routes of the form '/completed'
'todo:app'.defineHandler('onRetrieveCompleted', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.COMPLETE);
});
```

One thing that should jump out at you right away is how the CRUD methods
look an awful lot like boilerplate code. And you'd be right. Which is
why you don't actually have to implement them. You can remove all that
code and add one line:

```
'todo:app'.addMixin('t:crud');
```

This mixes in default handlers for all CRUD-related methods which
forward to the receiver's model instance.

With that change our todo:app controller is reduced to:

```
'html:section'.defineSubtype('todo:app');

// Add default model CRUD support.
'todo:app'.addMixin('t:crud');

/**
 * Respond to notifications of activation of the todo:clear control.
 * @param {Signal} signal The ClearCompleted signal being handled.
 */
'todo:app'.defineHandler('onClearCompleted', function(signal) {
  this.getModel().clearCompleted();
});

/**
 * Respond to notifications from the todo:filters control of filter change.
 * @param {Signal} signal The SetFilter signal being handled.
 */
'todo:app'.defineHandler('onSetFilter', function(signal) {
  this.getModel().setFilter(signal.getPayload('value'));
});

/**
 * Respond to notifications of activation of the todo:toggle control.
 * @param {Signal} signal The ToggleAll signal being handled.
 */
'todo:app'.defineHandler('onToggleAll', function(signal) {
  this.getModel().setComplete(signal.getPayload('value'));
});

// ---
// Routes
// ---

// Routes of the form '/'
'todo:app'.defineHandler('onRetrieve', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ALL);
});

// Routes of the form '/active'
'todo:app'.defineHandler('onRetrieveActive', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ACTIVE);
});

// Routes of the form '/completed'
'todo:app'.defineHandler('onRetrieveCompleted', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.COMPLETE);
});
```

With that change we're left with a few wrappers for API specific to the
particular model we're using and the routing handlers for our
application's routes.

The remaining files are widget-specific and their construction is one of
the reasons this controller is so simple. As you'll notice, there are no
dependencies in this controller on any particular control elements or
APIs. The entire interface is defined in terms of signals and their
payloads. That's about as loosely-coupled as you can get.

##### todo\_input.js

The input tag contains the former #new-todo input cell. The container
itself was an html:header so we subtype from that.

```
'html:header'.defineSubtype('todo:input');

/**
 * Respond to notifications of new todo input.
 * @param {CreateItem} signal The signal instance containing our
 *     input cell and data.
 */
'todo:input'.defineHandler('onCreateItem', function(signal) {
  var elem = signal.getOrigin();
  var value = elem.getValue();

  // Ensure field has a true value. Otherwise this is a noop per spec.
  if (value.trim() === '') {
    return;
  }

  // Fire a signal containing the title/value pair for the new item.
  this.signal('CreateItem', {title: value});

  // Clear the input cell.
  elem.clear();
});
```

As you'll notice, this control has no direct dependency on a model or
any other component. It operates independently and encapsulates the
specific nature of the elements it contains. Signaling provides the
connection.

##### todo\_toggle.js

The former `#toggle-all` checkbox is now part of the todo:toggle tag.
The tag itself outputs a 'div' element to encapsulate the input and label
elements which made up the former toggle.

```
'html:div'.defineSubtype('todo:toggle');

/**
 * Respond to notifications of activation of the todo:toggle checkbox.
 * @param {Signal} signal The ToggleAll signal being handled.
 */
'todo:app'.defineHandler('onToggleAll', function(signal) {
  var elem = signal.getOrigin();
  var value = elem.isChecked();

  this.signal('ToggleAll', {value: value});
});
```

As with our todo:input cell, the todo:toggle control's logic revolves
around handling events from its specific markup and recasting them into
a public "API" of signals other components can respond to. This approach
allows each control to completely alter its internals without any impact
on components which have embedded it.

##### todo\_list.js

```
'html:ul'.defineSubtype('todo:list');
```

There's no functionality specific to the list itself which isn't default
behavior for lists in general. We only use a custom subtype because we
want custom items in the form of todo:item tags.

##### todo\_item.js

```
'html:li'.defineSubtype('todo:item');

/**
 * Respond to notification that the delete button has been pressed.
 * @param {Signal} signal The DeleteItem signal being handled.
 */
'todo:item'.defineHandler('onDeleteItem', function(signal) {
  var elem = signal.getOrigin();
  var index = elem.getIndex();

  this.signal('DeleteItem', {index: index});
});

/**
 * Respond to requests to edit a todo item's title.
 * @param {Signal} signal The EditItem signal being handled.
 */
'todo:item'.defineHandler('onEditItem', function(signal) {
  // Set editing input text to current title.
  var inputs = this.getComponents('input');
  inputs.last().setValue(inputs.first().getValue());

  // Add edit class to trigger UI updates.
  this.addClass('edit');

  // Fork a focus call to let things reflow, then focus.
  setTimeout(function() {
    this.getComponent('input[type="text"]').focus();
  }.bind(this), 0);
});

/**
 * Respond to notification that the Escape key has been pressed.
 * @param {Signal} signal The EscapePress signal being handled.
 */
'todo:item'.defineHandler('onEscapePress', function(signal) {
  elem.removeClass('edit');
  this.getComponents('input').last().clear();
});

/**
 * Respond to notifications that an editing sequence has finished.
 * @param {Signal} signal The ItemEdited signal being handled.
 */
'todo:item'.defineHandler('onItemEdited', function(signal) {
  var elem = signal.getOrigin(); 
  var index = elem.getIndex();
  var value = input.getValue().trim();

  // If the input cell is empty that's a delete.
  if (value === '') {
    this.signal('DeleteItem', {index: index});
    return;
  }

  // If the input cell has a new title from our current title we update.
  this.signal('UpdateItem', {index: index, title: value});

  // Clear the value of the input cell.
  elem.clear();

  // Remove the editor class so we go back to displaying normally.
  elem.removeClass('edit');
});

/**
 * Respond to notifications from the completion checkbox.
 * @param {Signal} signal The ToggleComplete signal being handled.
 */
'todo:item'.defineHandler('onToggleComplete', function(signal) {
  var elem = signal.getOrigin();
  var index = elem.getIndex();
  var value = elem.isChecked();

  this.signal('UpdateItem', {index: index, completed: value});
});
```

Our todo:input effectively has two means by which you can delete an
item, one by which you can update its completion status, and one by
which you can update its title. These are all managed through the
handlers on this type.

Changes that need to be reflected in the model are signaled using either
a DeleteItem or UpdateItem signal containing the item index and any
additional data necessary. This represents the "model API" which
connects the controls.

##### todo\_status.js

```
'html:footer'.defineSubtype('todo:status');
```

That's it for the status bar. There's no specific functionality, just a
simple tag type with a custom template.

##### todo\_count.js

```
'html:span'.defineSubtype('todo:count');

/**
 * Pluralize (0 items, 1 item, 2 items)
 * @param {Number} count The item count to determine the text for.
 */
'todo:count'.Type.defineMethod('pluralize', function(count) {
    if (count === 1) {
      return 'item';
    } else {
      return 'items';
    }
});
```

The todo:count tag is bound such that any change to the model will cause
it to update its display. The only thing we need to do is supply a
helper method in the form of pluralize() which can return the proper
form of 'item' or 'items'.

In a more reusable implementation we'd probably move the pluralize
function to the String class via an extension and update the binding to
use @@String.pluralize. Over time we'd be able to make pluralize more
generic and powerful.

##### todo\_filters.js

```
'html:ul'.defineSubtype('todo:filters');

/**
 * Respond to notification of a click on one of the filters.
 * @param {Signal} signal The SetFilter signal being handled.
 */
'todo:filters'.defineHandler('onSetFilter', function(signal) {
  var elem = signal.getOrigin();

  // Find the appropriate link element. To be explicit we should be sure
  // we didn't get the click from an 'li'.
  if (elem.getTagType() === 'html:a') {
    link = elem;
  } else {
    link = elem.getComponent('a');
  } 

  this.signal('SetFilter', {value: link.getAttribute('data-filter')});
});

/**
 * When the tag renders we need to update the proper item to have
 * the selected class and ensure it isn't left on any other items. Note
 * that render is called any time a binding updates, so this also
 * handles cases where the filter value changes outside of this
 * particular widget.
 */
'todo:filters'.Inst.defineMethod('render', function(node) {
  // TIBET'an for "callSuper", but smart enough to handle JS quirks.
  this.callNextMethod('render', node);

  this.refreshSelected();
});

/**
 * Set the proper link to selected based on the current filter.
 */
'todo:filters'.Inst.defineMethod('refreshSelected', function() {
  var filter = this.getAttribute('data-filter');
  this.getComponents('a').perform(function(link) {
    if (link.getAttribute('title') === filter) {
      link.addClass('selected'); 
    } else {
      link.removeClass('selected'); 
    }
  });
});
```

There's a little more going on in this widget, largely due to our need
to migrate a class="selected" value to the proper link so it matches
whatever value the model has for 'filter'.

Of special note is that in this widget we override the default 'render'
method so we can add the refreshSelected call. The callNextMethod
invocation is TIBET's way of doing a 'callSuper' but it's smart enough
to handle cases where the object has its own "local" method and to avoid
hard-coded dependencies on supertypes.

##### todo\_clear.js

```
'html:button'.defineSubtype('todo:clear');
```

The bindings on our todo:clear element handle all the behavior we care
about. No custom JavaScript is necessary.

### All Together...

We've provided pretty heavily commented code to this point. Let's take a
look at it without all the comments and commentary.

```
// todo_model.js

TP.JSONContent.defineSubtype('todo:model');

'todo:model'.setItemKey('todos');
'todo:model'.setItemTemplate({
  title: 'title',
  completed: false
}); 

'todo:model'.Type.defineConstant('FILTER', {
  ALL: 'all',
  ACTIVE: 'active',
  COMPLETE: 'complete'
});

'todo:model'.Inst.defineMethod('clearCompleted', function() {
  this.$get('content').compact(function(todo) {
    return todo.get('completed'); 
  });
  this.changed();
});

'todo:model'.Inst.defineMethod('getActiveCount', function() {
  return this.$get('content').select(function(todo) {
    return !todo.get('completed');
  }).getSize();
})

'todo:model'.Inst.defineMethod('getCompleteCount', function() {
  return this.$get('content').select(function(todo) {
    return todo.get('completed');
  }).getSize();
});

'todo:model'.Inst.defineMethod('getTodos', function() {
  var type = this.get('type');
  var filter = this.get('filter');

  switch (filter) {
    case type.FILTER.ACTIVE:
      return this.$get('content').select(function(todo) {
        return !todo.get('completed');
      });
      break;
    case type.FILTER.COMPLETE:
      return this.$get('content').select(function(todo) {
        return todo.get('completed');
      });
    default:
      return this.$get('content');
  }
});

'todo:model'.Inst.defineMethod('isComplete', function() {
  return this.getActiveCount() === 0;
});

'todo:model'.Inst.defineMethod('setComplete', function(flag) {
  var todos = this.get('content');
  todos.perform(function(todo) {
    todo.set('completed', flag, false);
  });
  this.changed(todos);
});

'todo:model'.Inst.defineMethod('setFilter', function(filter) {
  var filters = this.getType().FILTER;
  if (!filters.hasKey(filter)) {
    this.raise('InvalidFilter', filter);
  }
  this.set('filter', filter);
});

// todo_app.js

'html:section'.defineSubtype('todo:app');

'todo:app'.addMixin('t:crud');

'todo:app'.defineHandler('onClearCompleted', function(signal) {
  this.getModel().clearCompleted();
});

'todo:app'.defineHandler('onSetFilter', function(signal) {
  this.getModel().setFilter(signal.getPayload('value'));
});

'todo:app'.defineHandler('onToggleAll', function(signal) {
  this.getModel().setComplete(signal.getPayload('value'));
});

'todo:app'.defineHandler('onRetrieve', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ALL);
});

'todo:app'.defineHandler('onRetrieveActive', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.ACTIVE);
});

'todo:app'.defineHandler('onRetrieveCompleted', function(signal) {
  this.getModel().set('filter', this.getModel().getType().FILTER.COMPLETE);
});

// todo_input.js

'html:header'.defineSubtype('todo:input');

'todo:input'.defineHandler('onCreateItem', function(signal) {
  var elem = signal.getOrigin();
  var value = elem.getValue();

  if (value.trim() === '') {
    return;
  }

  this.signal('CreateItem', {title: value});
  elem.clear();
});

// todo_toggle.js

'html:div'.defineSubtype('todo:toggle');

'todo:app'.defineHandler('onToggleAll', function(signal) {
  var elem = signal.getOrigin();
  var value = elem.isChecked();

  this.signal('ToggleAll', {value: value});
});

// todo_list.js

'html:ul'.defineSubtype('todo:list');

// todo_item.js

'html:li'.defineSubtype('todo:item');

'todo:item'.defineHandler('onDeleteItem', function(signal) {
  var elem = signal.getOrigin();
  var index = elem.getIndex();

  this.signal('DeleteItem', {index: index});
});

'todo:item'.defineHandler('onEditItem', function(signal) {
  var inputs = this.getComponents('input');
  inputs.last().setValue(inputs.first().getValue());
  this.addClass('edit');
  setTimeout(function() {
    this.getComponent('input[type="text"]').focus();
  }.bind(this), 0);
});

'todo:item'.defineHandler('onEscapePress', function(signal) {
  elem.removeClass('edit');
  this.getComponents('input').last().clear();
});

'todo:item'.defineHandler('onItemEdited', function(signal) {
  var elem = signal.getOrigin(); 
  var index = elem.getIndex();
  var value = input.getValue().trim();

  if (value === '') {
    this.signal('DeleteItem', {index: index});
    return;
  }

  this.signal('UpdateItem', {index: index, title: value});

  elem.clear();
  elem.removeClass('edit');
});

'todo:item'.defineHandler('onToggleComplete', function(signal) {
  var elem = signal.getOrigin();
  var index = elem.getIndex();
  var value = elem.isChecked();

  this.signal('UpdateItem', {index: index, completed: value});
});

// todo_status.js

'html:footer'.defineSubtype('todo:status');

// todo_count.js

'html:span'.defineSubtype('todo:count');

'todo:count'.Type.defineMethod('pluralize', function(count) {
    if (count === 1) {
      return 'item';
    } else {
      return 'items';
    }
});

// todo_filters.js

'html:ul'.defineSubtype('todo:filters');

'todo:filters'.defineHandler('onSetFilter', function(signal) {
  var elem = signal.getOrigin();

  if (elem.getTagType() === 'html:a') {
    link = elem;
  } else {
    link = elem.getComponent('a');
  } 

  this.signal('SetFilter', {value: link.getAttribute('data-filter')});
});

'todo:filters'.Inst.defineMethod('render', function(node) {
  this.callNextMethod('render', node);
  this.refreshSelected();
});

'todo:filters'.Inst.defineMethod('refreshSelected', function() {
  var filter = this.getAttribute('data-filter');
  this.getComponents('a').perform(function(link) {
    if (link.getAttribute('title') === filter) {
      link.addClass('selected'); 
    } else {
      link.removeClass('selected'); 
    }
  });
});

// todo_clear.js

'html:button'.defineSubtype('todo:clear');
```

### Summary

All told we're looking at roughly 170 lines of code, virtually all of it reusable.

The model doesn't leak the nature or structure of the data in any way. It
could be JSON. It could be XML. It could be a custom format. It doesn't
matter since all access is through a controlled API. No slot access is
allowed, nor would it work.

Each widget is fully encapsulated. There is no leakage of what specific
elements make up each widget, nor do they manage any state. Each
widget produced is essentially a controller for its particular markup.
Signals connect it to the app.

The todo:app controller doesn't access a single DOM element, nor does it
rely on knowledge of the model other than the public API. It doesn't
create the model, it uses one which could reside in localStorage on the
file system, or in an Amazon bucket.

Finally, you'll notice that there's zero boilerplate code. No
addListener calls. No DOM calls. No classitis. No divitis. Everything is
encapsulated such that the widgets, controllers, and models can all
change independently as long as they maintain their API and signaling
payload interfaces.

# Functionality (Item-By-Item)

### No todos

_When there are no todos, `#main` and `#footer` should be hidden._

Bindings to the exist:irrelevant attribute, coupled with the CSS rule
below, ensure that irrelevant controls aren't shown.

    todo|app *[pclass:irrelevant] {
      display:none;
    }

### New todo

_New todos are entered in the input at the top of the app. Pressing Enter
creates the todo, appends it to the todo list and clears the input. Make
sure to `.trim()` the input and then check that it's not empty before
creating a new todo._

See the todo:item tag and the CreateItem event handlers. This reusable
widget provides support for each of the features listed.

### Mark all as complete

_This checkbox toggles all the todos to the same state as itself. Make
sure to clear the checked state after the the "Clear completed" button
is clicked. The "Mark all as complete" checkbox should also be updated
when single todo items are checked/unchecked. Eg. When all the todos are
checked it should also get checked._

_\<input id="toggle-all" type="checkbox" /\>_

See the todo:toggle tag and the ToggleAll event handlers. The bind shown
here ensures the proper state is displayed:

    <todo:toggle exist:checked="`isComplete`"/>

### Item

_A todo item has three possible interactions:_

_1. Clicking the checkbox marks the todo as complete by updating it's
   `completed` value and toggling the class `completed` on it's parent
`<li>`_

_2. Double-clicking the `<label>` activates editing mode, by toggling the
   `.editing` class on it's `<li>`_

_3. Hovering over the todo shows the remove button (`.destroy`)_

See the todo:item tag and the DeleteItem and UpdateItem event handlers.
CSS handles the hover scenario.

### Editing

_When editing mode is activated it will hide the other controls and bring
forward an input that contains the todo title, which should be focused
(`.focus()`). The edit should be saved on both blur and enter, and the
`editing` class should be removed. Make sure to `.trim()` the input and
then check that it's not empty. If it's empty the todo should instead be
destroyed. If escape is pressed during the edit, the edit state should
be left and any changes be discarded._

See the todo:item tag's onEditItem, onItemEdited, and onEscapePress handlers.

### Counter

_Displays the number of active todos in a pluralized form. Make sure the
number is wrapped by a `<strong>` tag. Also make sure to pluralize the
`item` word correctly: `0 items`, `1 item`, `2 items`. Example: **2**
items left_

See the todo:count tag and its bindings.

### Clear completed button

_Displays the number of completed todos, and when clicked, removes them.
Should be hidden when there are no completed todos._

See the todo:clear tag and the ClearCompleted event handlers.

### Persistence

_Your app should dynamically persist the todos to localStorage. If the
framework has capabilities for persisting data (i.e. Backbone.sync), use
that, otherwise vanilla localStorage. If possible, use the keys `id`,
`title`, `completed` for each item. Make sure to use this format for the
localStorage name: `todos-[framework]`. Editing mode should not be
persisted._

See the t:url tag. It supports this via the localdb: url and save
attributes (as well as a lot of other data access/storage
functionality).

### Routing

_Routing is required for all frameworks. Use the built-in capabilities
if supported, otherwise use the  [Flatiron
Director](https://github.com/flatiron/director) routing library located
in the `/assets` folder. The following routes should be implemented:
`#/` (all - default), `#/active` and `#/completed` (`#!/` is also
allowed). When the route changes the todo list should be filtered on a
model level and the `selected` class on the filter links should be
toggled. When an item is updated while in a filtered state, it should be
updated accordingly. E.g. if the filter is `Active` and the item is
checked, it should be hidden. Make sure the active filter is persisted
on reload._

See the todo:app tag's onRetrieve\* handlers. These are the handlers for
the routes specified. They update the current model filter and the rest
is handled by MVC behaviors.

# Summary

We hope this demo walkthrough has given you a good idea of how TIBET
differs from other frameworks. 

TIBET's focus on semantic markup loosely-coupled through semantic events
means the overwhelming majority of code can be made more reusable and
more maintainable with a minimum of boilerplate.

We believe TIBET's approach maximizes the number of reusable components
and minimizes "use-once" code. The more you work with TIBET the more
reusable components you add to your toolkit and the faster you're able
to tackle new projects.

That increase in leverage is at the core of what TIBET is about.

