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
  <input type="checkbox" exist:checked="`completed`"/>
  <label on:dblclick="EditItem">`title`</label>
  <input type="text" value="`title`" on:change="ItemEdited">
  <button on:activate="DeleteItem"></button>
</li>
```

The todo:item template contains a single 'li' element which holds the
controls specific to a single todo item.

The checkbox has its checked attribute bound to the completed property
of the current $SCOPE (which will effectively be $ITEM based on the
bind:repeat attribute which is automatically copied to the 'li' from the
todo:item element in our todo:list template).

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
        <input type="checkbox" exist:checked="`completed`"/>
        <label on:dblclick="EditItem">`title`</label>
        <input type="text" value="`title`" on:change="ItemEdited">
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
application. In our case we need to attach our controller to the
Application as a delegate. 

```
Application.addHandler('onAppStart', function(signal) {
  this.addDelegate('todo:app');
});
```

Making todo:app an Application delegate means it will be in the
responder chain for every event which isn't handled by some lower-level
component.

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
the specification: title, completed. We dispense with the
specification-recommended 'id' key since unique ids aren't necessary,
the index in the todo list is sufficient for all the operations we
support. The filter key is used to store the current filtering state of
the model (per the spec).

```
// ---
// Type Definition
// ---

/**
 * Create a type specific to managing todo:list/todo:item data. 
 */
TP.JSONContent.addSubtype('todo:model');

// Tell the type what key is used to access the item array.
'todo:model'.setItemKey('todos');

// Tell the type what object to clone as an item template.
'todo:model'.setItemTemplate({
  title: 'title',
  completed: false
}); 

/**
 * Provide type-specific filtering constants. These should be used
 * by any callers who want to update the filter property.
 * @type {Enum}
 */
'todo:model'.addTypeConstant('FILTER', {
  ALL: 'all',
  ACTIVE: 'active',
  COMPLETE: 'complete'
});

// ---
// Instance Definition
// ---

/**
 * Clear all todos from the list which have been completed.
 */
'todo:model'.addInstMethod('clearCompleted', function() {
  this.$get('todos').compact(function(todo) {
    return todo.get('completed'); 
  });
});

/**
 * Return the count of active items still todo.
 * @return {Number}
 */
'todo:model'.addInstMethod('getActiveCount', function() {
  return this.$get('todos').select(function(todo) {
    return !todo.get('completed');
  }).getSize();
})

/**
 * Returns the count of completed items in the list.
 * @return {Number}
 */
'todo:model'.addInstMethod('getCompleteCount', function() {
  return this.$get('todos').select(function(todo) {
    return todo.get('completed');
  }).getSize();
});

/**
 * Returns the current filter value.
 * @return {String}
 */
'todo:model'.addInstMethod('getFilter', function() {
  return this.get('filter')
}); 

/**
 * Return the todo items which are appropriate for the current
 * filter state.
 */
'todo:model'.addInstMethod('getTodos', function() {
  var filter = this.get('filter');

  switch (filter) {
    case type.FILTER.ACTIVE:
      return this.$get('todos').select(function(todo) {
        return !todo.get('completed');
      });
      break;
    case type.FILTER.COMPLETE:
      return this.$get('todos').select(function(todo) {
        return todo.get('completed');
      });
    default:
      return this.$get('todos');
  }
});

/**
 * Return true if all items in the list are complete.
 * @return {Boolean}
 */
'todo:model'.addInstMethod('isComplete', function() {
  return this.getActiveCount() === 0;
});

/**
 * Set the completed state on all todos to the value provided.
 * @param {Boolean} flag The new completed state to be set.
 */
'todo:model'.addInstMethod('setComplete', function(flag) {
  var todos = this.get('todos');
  todos.perform(function(todo) {
    todo.set('completed', flag);
  });
  this.changed(todos);
});

/**
 * Sets the current filter for Todo items.
 * @param {String} filter A filter string from the FILTER constants.
 */
'todo:model'.addInstMethod('setFilter', function(filter) {
  var filters = this.getType().FILTER;
  if (!filters.hasKey(filter)) {
    this.raise('InvalidFilter', filter);
  }
  this.set('filter', filter);
});

```

##### todo\_app.js

Each custom tag we want to use needs a type to go with it. Typically
when encapsulating pre-existing HTML as we're doing in this case you'd
just subtype off of the original markup. This approach means that by
default when the tag renders it will get the behavior found in that
supertype. In particular, if we didn't alter the template or rendering
for our todo:app tag we'd see it render as an html:section.

```
'html:section'.addSubtype('todo:app');

// ---
// Event handlers
// --- 

/**
 * Respond to notifications of activation of the todo:clear control.
 */
'todo:app'.addHandler('onClearCompleted', function(signal) {
  this.clearCompleted();
});

/**
 * Respond to notification of a new todo item title in the input
 * cell. The result is creation of a new item.
 * @param {Signal} signal The CreateItem signal being handled.
 */
'todo:app'.addHandler('onCreateItem', function(signal) {
  // Invoke the default TP.Content addItem call. NB: it will signal
  // change for us.
  this.addItem(signal.getPayload());
});

/**
 * Respond to notifications to remove a todo item. The index should
   be provided in the payload.
 */ 
'todo:app'.addHandler('onDeleteItem', function(signal) {
  var index = signal.getPayload().get('index');
  if (TP.isNumber(index)) {
    this.$get('todos').removeAt(index);
    this.changed();
  }
});

/**
 */
'todo:app'.addHandler('onSelectFilter', function(signal) {
  this.set('filter', signal.getValue());
});

/**
 * Respond to notifications of activation of the todo:toggle
 * control. Our goal is to set all items in the todo list to have
 * a completed state matching the checked state of the checkbox.
 */
'todo:app'.addHandler('onToggleAll', function(signal) {
  var checkbox = signal.getOrigin();
  this.getTodos().setComplete(checkbox.isChecked());
});

/**
 * Respond to notifications to toggle (actually just set) the
 * completion state of a particular item. The index and complete
 * state should be in the signal payload.
 */
'todo:app'.addHandler('onToggleComplete', function(signal) {
  var payload = signal.getPayload();
  var index = payload.get('index');
  if (TP.isNumber(index)) {
    var todo = this.$get('todos').at(index);
    todo.set('completed', payload.get('completed'));
    this.changed(todo);
  }
});

/**
 * Respond to notifications that an item has been updated. The index
 * of the item and the new title should be in the signal.
 */
'todo:app'.addHandler('onUpdateItem', function(signal) {
  var payload = signal.getPayload();
  var index = payload.get('index');
  if (TP.isNumber(index)) {
    var todo = this.$get('todos').at(payload.get('index'));
    todo.set('title', payload.get('title'));
    this.changed(todo);
  }
});

// ---
// Routes
// ---

'todo:app'.addHandler('onRetrieve', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.ALL);
});

'todo:app'.addHandler('onRetrieveActive', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.ACTIVE);
});

'todo:app'.addHandler('onRetrieveCompleted', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.COMPLETE);
});
```

##### todo\_input.js

The input tag contains the former #new-todo input cell. The container
itself was an html:header so we subtype from that.

```
'html:header'.addSubtype('todo:input');

/**
 * Respond to notifications of new todo input.
 * @param {CreateItem} signal The signal instance containing our
 *     input cell and data.
 */
'todo:input'.addHandler('onCreateItem', function(signal) {

  var elem = signal.getOrigin();
  var value = elem.getValue();

  // Verify field isn't empty. If our markup is working properly we
  // shouldn't be notified of input when it's empty since we're
  // using an input formatter with 'trim'. But if the markup were to
  // change we'd still want to verify things here in the handler.
  if (value === '') {
    return;
  }

  // Trigger a signal with the value of the new todo. This should be
  // picked up by a controller on the responder chain to update the
  // model.
  this.signal('CreateItem', {title: value});

  // Clear the input cell.
  elem.clear();
});
```

##### todo\_toggle.js

The former `#toggle-all` checkbox is now part of the todo:toggle tag.
The tag itself outputs a DIV element to encapsulate the input and label
elements which made up the former toggle.

```
'html:div'.addSubtype('todo:toggle');
```

One thing to point out is there's no "click handler" for this control.

The checkbox markup includes on:activate="ToggleAll". The result is
that our control will automatically trigger a semantic event without the
need for a click handler.

##### todo\_list.js

```
'html:ul'.addSubtype('todo:list');
```

Yep, that's it for the list. There's no functionality specific to the
list itself which isn't default behavior for lists in general. We only
use a custom subtype because we want custom items in the form of
todo:item.

##### todo\_item.js

```
'html:li'.addSubtype('todo:item');

/**
 * Respond to notification that an item should toggle its
 * completion state.
'todo:item'.addHandler('onToggleComplete', function(signal) {
  this.signal('ToggleTodoComplete', {
    index: this.getIndex(),
    completed: signal.getOrigin().getValue()
  });
});

/**
 * Respond to notification that the delete button has been pressed.
 * This should notify the model to delete the time. The change
 * notice triggered by that should cause the list to re-render.
 */
'todo:item'.addHandler('onDeleteItem', function(signal) {
  this.signal('DeleteItem', { index: this.getIndex() });
});

/**
 * Respond to requests to edit a todo item's title.
 */
'todo:item'.addHandler('onEditItem', function(signal) {

  // Set the value of the input cell to the value of the label/item.
  this.getComponent('input[type="text"]').setValue(
    this.getComponent('label').getValue());

  // Update the class so our CSS will show/hide the right subelements.
  this.addClass('edit');
});

/**
 * Respond to notifications that an editing sequence has finished.
 */
'todo:item'.addHandler('onItemEdited', function(signal) {
  
  var input = signal.getOrigin();

  // If the input cell is empty that's a delete.
  if (input.getValue() === '') {
    this.signal('DeleteItem', { index: this.getIndex() });
    return;
  }

  // If the input cell has a new title from our current title we update
  // the model appropriately.
  this.signal('ItemEdited', {
    index: this.getIndex(),
    title: input.getValue()
  });

  // Clear the value of the input cell.
  input.clear();

  // Remove the editor class so we go back to displaying normally.
  this.removeClass('edit');
});
```

##### todo\_status.js

```
'html:footer'.addSubtype('todo:status');
```

That's it for the status bar. There's no specific functionality, just a
simple tag type with a custom template.

##### todo\_count.js

```
'html:span'.addSubtype('todo:count');

/**
 * Pluralize (0 items, 1 item, 2 items)
 * @param {Number} count The item count to determine the text for.
 */
'todo:count'.addTypeMethod('pluralize', function(count) {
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

##### todo\_filters.js

```
'html:ul'.addSubtype('todo:filters');

/**
 * Respond to notification of a click on one of the filters.
 * @param {Signal} signal The signal containing selection data.
 */
'todo:filters'.addHandler('onSetFilter', function(signal) {
  var origin = signal.getOrigin();

  // Find the appropriate link element.
  if (origin.getTagType() === 'html:a') {
    link = origin;
  } else {
    link = origin.getComponent('a');
  } 

  this.signal('SelectFilter', link.getAttribute('title'));
});

/**
 * When the tag renders we need to update the proper item to have
 * the selected class and ensure it isn't left on any other items. Note
 * that render is called any time a binding updates, so this also
 * handles cases where the filter value changes outside of this
 * particular widget.
 */
'todo:filters'.addInstMethod('render', function(node) {
  
  // Do the normal rendering work.
  this.callNextMethod('render', node);

  // Make sure we reflect the proper link as selected.
  this.refreshSelected();
});

/**
 * Set the proper link to selected based on the current filter
 * value.
 */
'todo:filters'.addInstMethod('refreshSelected', function() {
  // Update to display the proper style for the current filter
  // state.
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

##### todo\_clear.js

```
'html:button'.addSubtype('todo:clear');
```

The bindings on our todo:clear element handle all the behavior we care
about. No custom JavaScript is necessary.

### All Together...

We've provided pretty heavily commented code to this point. Let's take a
look at it without all the comments and commentary.

```
//  main.js

Application.addDelegate('todo:app');

//  todo\_model.js

TP.JSONContent.addSubtype('todo:model');

'todo:model'.setItemKey('todos');
'todo:model'.setItemTemplate({
  title: 'title',
  completed: false
}); 

'todo:model'.addTypeConstant('FILTER', {
  ALL: 'all',
  ACTIVE: 'active',
  COMPLETE: 'complete'
});

'todo:model'.addInstMethod('clearCompleted', function() {
  this.$get('todos').compact(function(todo) {
    return todo.get('completed'); 
  });
});

'todo:model'.addInstMethod('getActiveCount', function() {
  return this.$get('todos').select(function(todo) {
    return !todo.get('completed');
  }).getSize();
})

'todo:model'.addInstMethod('getCompleteCount', function() {
  return this.$get('todos').select(function(todo) {
    return todo.get('completed');
  }).getSize();
})

'todo:model'.addInstMethod('getTodos', function() {
  var filter = this.get('filter');

  switch (filter) {
    case type.FILTER.ACTIVE:
      return this.$get('todos').select(function(todo) {
        return !todo.get('completed');
      });
      break;
    case type.FILTER.COMPLETE:
      return this.$get('todos').select(function(todo) {
        return todo.get('completed');
      });
    default:
      return this.$get('todos');
  }
});

'todo:model'.addInstMethod('isComplete', function() {
  return this.getActiveCount() === 0;
});

'todo:model'.addInstMethod('setComplete', function(flag) {
  var todos = this.get('todos');
  todos.perform(function(todo) {
    todo.set('completed', flag);
  });
  this.changed(todos);
});

'todo:model'.addInstMethod('setFilter', function(filter) {
  var filters = this.getType().FILTER;
  if (!filters.hasKey(filter)) {
    this.raise('InvalidFilter', filter);
  }
  this.set('filter', filter);
});

// todo\_app.js

'html:section'.addSubtype('todo:app');

'todo:app'.addHandler('onClearCompleted', function(signal) {
  this.clearCompleted();
});

'todo:app'.addHandler('onCreateItem', function(signal) {
  // Invoke the default TP.Content addItem call. NB: it will signal
  // change for us.
  this.addItem(signal.getPayload());
});

'todo:app'.addHandler('onDeleteItem', function(signal) {
  var index = signal.getPayload().get('index');
  if (TP.isNumber(index)) {
    this.$get('todos').removeAt(index);
    this.changed();
  }
});

'todo:app'.addHandler('onToggleAll', function(signal) {
  var checkbox = signal.getOrigin();
  this.getTodos().setComplete(checkbox.isChecked());
});

'todo:app'.addHandler('onToggleComplete', function(signal) {
  var payload = signal.getPayload();
  var index = payload.get('index');
  if (TP.isNumber(index)) {
    var todo = this.$get('todos').at(index);
    todo.set('completed', payload.get('completed'));
    this.changed(todo);
  }
});

'todo:app'.addHandler('onUpdateItem', function(signal) {
  var payload = signal.getPayload();
  var index = payload.get('index');
  if (TP.isNumber(index)) {
    var todo = this.$get('todos').at(payload.get('index'));
    todo.set('title', payload.get('title'));
    this.changed(todo);
  }
});

'todo:app'.addHandler('onRetrieve', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.ALL);
});

'todo:app'.addHandler('onRetrieveActive', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.ACTIVE);
});

'todo:app'.addHandler('onRetrieveCompleted', function(signal) {
  this.getTodos().set('filter', 'todo:model'.FILTER.COMPLETE);
});

// todo\_input.js

'html:header'.addSubtype('todo:input');

'todo:input'.addHandler('onCreateItem', function(signal) {
  var elem = signal.getOrigin();
  var value = elem.getValue();

  if (value === '') {
    return;
  }

  this.signal('CreateItem', {title: value});
  elem.clear();
});

// todo\_toggle.js

'html:div'.addSubtype('todo:toggle');

// todo\_list.js

'html:ul'.addSubtype('todo:list');

// todo\_item.js

'html:li'.addSubtype('todo:item');

'todo:item'.addHandler('onToggleComplete', function(signal) {
  this.signal('ToggleTodoComplete', {
    index: this.getIndex(),
    completed: signal.getOrigin().getValue()
  });
});

'todo:item'.addHandler('onDeleteItem', function(signal) {
  this.signal('DeleteItem', { index: this.getIndex() });
});

'todo:item'.addHandler('onEditItem', function(signal) {
  this.getComponent('input[type="text"]').setValue(
    this.getComponent('label').getValue());
  this.addClass('edit');
});

'todo:item'.addHandler('onItemEdited', function(signal) {
  var input = signal.getOrigin();

  if (input.getValue() === '') {
    this.signal('DeleteItem', { index: this.getIndex() });
    return;
  }

  this.signal('ItemEdited', {
    index: this.getIndex(),
    title: input.getValue()
  });

  input.clear();
  this.removeClass('edit');
});

// todo\_status.js

'html:footer'.addSubtype('todo:status');

// todo\_count.js

'html:span'.addSubtype('todo:count');

'todo:count'.addTypeMethod('pluralize', function(count) {
    if (count === 1) {
      return 'item';
    } else {
      return 'items';
    }
});

// todo\_filters.js

'html:ul'.addSubtype('todo:filters');

'todo:filters'.addHandler('onSetFilter', function(signal) {
  var origin = signal.getOrigin();

  if (origin.getTagType() === 'html:a') {
    link = origin;
  } else {
    link = origin.getComponent('a');
  } 

  this.signal('SelectFilter', link.getAttribute('title'));
});

'todo:filters'.addInstMethod('render', function(node) {
  this.callNextMethod('render', node);
  this.refreshSelected();
});

'todo:filters'.addInstMethod('refreshSelected', function() {
  var filter = this.getAttribute('data-filter');
  this.getComponents('a').perform(function(link) {
    if (link.getAttribute('title') === filter) {
      link.addClass('selected'); 
    } else {
      link.removeClass('selected'); 
    }
  });
});

// todo\_clear.js

'html:button'.addSubtype('todo:clear');
```

### Summary

All told, and depending on your particular formatting preferences, we're
looking at roughly 200 lines of code, half of which are focused on the
reusable todo:model type.

The bulk of the remaining logic is in two places, the todo:app tag and
the todo:item tag. This makes sense since the items are what we're
really interacting with and the todo:app tag is the controller which
bridges between our loosely-coupled components and our model. Most
importantly in our minds is that each chunk of functionality is bound
tightly to the tags it operates on via the tag type system. None of
these components have direct connections to each other, all can be
swapped out, upgraded, removed, etc. without impacting the overall
application or the code in the other components.

# Functionality (Item-By-Item)

### No todos

_When there are no todos, `#main` and `#footer` should be hidden._

The following CSS rule, coupled with logic in the various tag types,
ensures any element flagged as irrelevant will not be shown.

    todo|app *[pclass:irrelevant] {
    }

The tags which rely on this behavior typically do it via the use of the
exist:irrelevant attribute.

### New todo

_New todos are entered in the input at the top of the app. Pressing Enter
creates the todo, appends it to the todo list and clears the input. Make
sure to `.trim()` the input and then check that it's not empty before
creating a new todo._


### Mark all as complete

_This checkbox toggles all the todos to the same state as itself. Make
sure to clear the checked state after the the "Clear completed" button
is clicked. The "Mark all as complete" checkbox should also be updated
when single todo items are checked/unchecked. Eg. When all the todos are
checked it should also get checked._

_\<input id="toggle-all" type="checkbox" /\>_


### Item

_A todo item has three possible interactions:_

_1. Clicking the checkbox marks the todo as complete by updating it's
   `completed` value and toggling the class `completed` on it's parent
`<li>`_

_2. Double-clicking the `<label>` activates editing mode, by toggling the
   `.editing` class on it's `<li>`_

_3. Hovering over the todo shows the remove button (`.destroy`)_



### Editing

_When editing mode is activated it will hide the other controls and bring
forward an input that contains the todo title, which should be focused
(`.focus()`). The edit should be saved on both blur and enter, and the
`editing` class should be removed. Make sure to `.trim()` the input and
then check that it's not empty. If it's empty the todo should instead be
destroyed. If escape is pressed during the edit, the edit state should
be left and any changes be discarded._



### Counter

_Displays the number of active todos in a pluralized form. Make sure the
number is wrapped by a `<strong>` tag. Also make sure to pluralize the
`item` word correctly: `0 items`, `1 item`, `2 items`. Example: **2**
items left_




### Clear completed button

_Displays the number of completed todos, and when clicked, removes them.
Should be hidden when there are no completed todos._



### Persistence

_Your app should dynamically persist the todos to localStorage. If the
framework has capabilities for persisting data (i.e. Backbone.sync), use
that, otherwise vanilla localStorage. If possible, use the keys `id`,
`title`, `completed` for each item. Make sure to use this format for the
localStorage name: `todos-[framework]`. Editing mode should not be
persisted._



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




