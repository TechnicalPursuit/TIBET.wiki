[TodoMVC](http://todomvc.com) is a web Todo application specification
whose solutions provide a way to compare JavaScript frameworks. Solutions
for TodoMVC have been created in Backbone, Angular, and dozens of other
competing JavaScript frameworks. This document represents a design
blueprint for implementing TodoMVC in TIBET.

The [specification](https://github.com/tastejs/todomvc/blob/gh-pages/app-spec.md)
is relatively simple but its functional requirements span the most
common operations found in modern web applications such as data binding
and routing.

In the sections below we'll take each heading from the original
specification and describe how a TIBET solution would be implemented to
meet the spirit and intent of that section.

For clarity we've italicized the original specification text segments
and placed our response in standard text and/or code blocks to highlight
the TIBET solution.

In places we've removed content from the original specification and
noted them as `...snipped...` to point that out. Usually this was some
aspect of the original which we felt was overspecified given the goal of
comparing different approaches. Anything which specified "how" we've
essentially ignored in favor of "what".

Let's get started.


# Application Specification

_We have created this short spec to help you create awesome and
consistent todo apps. Make sure to not only read it, but also
understand._

    Our goal is to recreate the functionality requirements of the
    specification. We feel a proper assessment of the differences between
    TIBET and other options implies that everything else is optional.
    We've kept to best practices for TIBET in non-functionality areas.

## Template Application

_Our template should be used as the base when implementing a todo app.
Before implementing, we recommend you interact with some of the other
apps to see how they're built and how they behave. Check out the
Backbone app if you need a reference implementation. If something is
unclear or could be improved, let us know._

    TIBET defines its own templates in a `dna` directory. For this example
    we've chose to implement a zero-server version of TodoMVC based on the
    'zero' dna template.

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
    The structure of the 'zero' template is what is found here.

### README

_All examples should include a README describing the framework, the
general implementation and the build process if required. There is an
example readme included in the template._

    You're reading it :)

### Dependency Management

_Unless it conflicts with the project's best practices, your example
should use bower for package management._

 _...snipped..._

    TIBET provides package management via the TIBET Loader.

### Code

_Please try to keep the HTML as close to the template as possible._

_...snipped..._

    TIBET's value proposition centers around using semantic markup tied to
    underlying types. As a result we've chosen to replace the default HTML
    template with what we believe is cleaner, more maintainable markup
    which embodies how a typical TIBET solution would be constructed.

    That said, most of the original template file content can still be
    found, it's just been refactored into separate component tags.

For reference, here's the original, minus the HTML comments:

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

We'll get to the TIBET version in just a moment...

## Functionality (Overview)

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
library of tags. We could have done the entire application using a
standard HTML5 markup and a single application controller, instead we
used a set of custom tags to help demonstrate how a larger application
should be built to maximize reuse across your entire development team.

### Markup

##### index.html

Here's the TIBET version of index.html. Note that there are effectively
two tags, a todo:app tag which encapsulates the entire application and a
t:strings tag which provides a localizable string table for the tag and
its descendants. One final point is that TIBET is an _X_HTML5 platform.
All TIBET template files must be well-formed XHTML. We've used the extension
`.xml` below to reinforce that point.

    <!doctype html>
    <html lang="en" xmlns="http://www.w3.org/1999/xhtml">
      <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <title>TIBET TodoMVC</title>
      </head>
      <body>
        <todo:app t:strings="todo-strings"/>
        <t:strings id="todo-strings">{
          "todo-app-author": "Team TIBET",
          "todo-app-instructions": "Double-click to edit a todo,
          "todo-app-url": "http://www.technicalpursuit.com",
          "todo-clear-label": "Clear completed",
          "todo-filter-active": "Active",
          "todo-filter-all": "All",
          "todo-filter-completed": "Completed",
          "todo-input-title": "todos",
          "todo-input-placeholder": "What needs to be done?",
          "todo-toggle-label": "Mark all as complete"
        }</t:strings>
      </body>
    </html>

The basic hierarchy of semantic tags which expand below todo:app is:

    todo:app
      todo:input            // the input cell
      todo:toggle           // the complete-all checkbox
      todo:list             // the todo list itself
        todo:item           // an individual todo list item.
      todo:status           // the application 'status bar'
          todo:count        // current todo list counter
          todo:filters      // filter control (all, active, completed)
          todo:clear        // the clear-completed control

Each of these tag templates is outlined in the sections below.

##### todo\_app.xml

    <section t:tag="{{@@typename}}" bind:scope="`todos`">
      <todo:input/>
      <section bind:irrelevant="`!size?`">
        <todo:toggle bind:checked="`complete?`"/>
        <todo:list bind:in="`todos`"/>
      <section>
      <todo:status bind:irrelevant="`!size?`"/>
    <section>
    <footer>
      <p>{{@@@instructions}}</p>
      <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
      <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
    </footer>

There's a lot going on in this template.

We've created a bind:scope which points to 'todos'. This is essentially
the same as saying Application.get('todos') which in our case will
ultimately result in our todo:app delegate being accessed for the model.

We've added bind:irrelevant to the section and footer (formerly #main
and #footer) and bound their value to !$SCOPE.get('size').asBoolean();
Since 0 is false, when the list is empty irrelevant will be set to true.

We've added a bind:checked to the toggle, mapping it to
$SCOPE.get('complete').asBoolean(); When all items in the model are
complete this will return true and the toggle will be checked. Otherwise
it'll remain unchecked.

Finally, we've added a bind:in to the todo:list and pointed it at
$SCOPE.get('todos'). This ultimately invokes todo:model.getTodos() which
returns a filtered list of todos based on the current filter settings.

References to @@something refer to 'system attributes' such at typename
which TIBET automatically maintains. Use of the @@@ prefix points TIBET
to a key in the current string table, so these references are to
localizable strings.

##### todo\_input.xml

    <header t:tag="{{@@typename}}"/>
      <h1>{{@@@title}}</h1>
      <input type="text" placeholder="{{@@@placeholder}}" autofocus
        on:change="TodoInput" ui:format="trim"/>
    </header>

Here we're using many of the @@ and @@@ items from the previous
template. We've added two new things however, an on:change and a
ui:format.

The on:change setting tells TIBET that when a low-level Change event
happens it should be signaled as a TodoInput, a semantically meaningful
event our controller will be watching for rather than onChange.

The ui:format attribute defines an input formatter which ensures that
the users input is filtered through a 'trim' call before being
displayed. This ensures that whitespace does not make it into the input
cell.

##### todo\_toggle.xml

    <div t:tag="{{@@typename}}">
      <input id="{{@@oid}}-toggle" type="checkbox" bind:checked="@">
      <label for="{{@@oid}}-toggle">Mark all as complete</label>
    </div>

By now the t:tag="{{@@typename}}}" idiom should be apparent. This small
snippet is used on virtually every custom tag template to ensure that
the original tag type is preserved on the HTML5 actually being rendered.

In this template we've introduced the @@oid variable reference as well.
This reference is to the current instance's unique OID, a value which
can be used by all subcomponents to help them identify their peers
and/or container.

Perhaps the most interesting part here is the bind:checked="@"
reference. The bind:checked attribute itself we've seen before. But what
does "@" mean? This is shorthand in TIBET for "copy down the same
attribute from the original tag. In other words, the value of
bind:checked on our input tag should be whatever was found in
bind:checked on the original todo:toggle tag. This shorthand makes it
easy to use outer tag attributes as parameters for internal tags.

While we're on the subject we should point out that all attributes on
the outer tag are automatically copied onto the template's outer tag. So
regardless of which attributes we use they'll automatically be on our
DIV in this case.

##### todo\_list.xml

    <ul t:tag="{{@@typename}}" bind:repeat="$SCOPE">
      <todo:item bind:in="$ITEM"/>
    </ul>

On the surface this one's pretty simple. In fact, it's a pretty simple
UL element. The bind:repeat is new. That tells the tag it should iterate
on whatever value is in $SCOPE at render time. The inner todo:item is
then bound to $ITEM.

##### todo\_item.xml

    <li t:tag="{{@@typename}}">
      <input type="checkbox" bind:checked="`completed`"/>
      <label on:dblclick="EditTodo">`title`</label>
      <input type="text" value="`title`" on:change="TodoEdited">
      <button on:activate="DeleteTodo"></button>
    </li>

The todo:list container provides the binding scope, $ITEM, which should
point us to a wrapper around an object with id, title, and completed
values. We bind to those as needed within the individual controls here.

As mentioned earlier, you don't see bind:in="$ITEM" on the todo\_item
tag template here, but it will be copied over automatically when the tag
and template are rendered and expanded.

Our checkbox is bound to the completed state of the item. Our label and
input cell are bound to the title of the item. 

Finally, we've got a couple of on:\* attributes which map the low-level
events from our controls into more semantic events to help make our
controller more self-documenting, maintainable, reusable, and testable.

##### todo\_status.xml

    <footer t:tag="{{@@typename}}">
      <todo:count/>
      <todo:filters/>
      <todo:clear/>
    </footer>

The todo:status tag is a simple wrapper around our counter, filter, and
clear completed controls. It doesn't require anything special itself.

##### todo\_count.xml

    <span t:tag="{{@@typename}}"><strong>`activeCount`</strong>
      `@@pluralize(activeCount)` left</span>

Most of what you see here should be familiar by now.

We've got a simple span with our t:tag idiom. And we've got a bind to
`activeCount` which ultimately expands to $SCOPE.get('activeCount') which
should resolve to todo:app.get('todos').get('activeCount');

The new portion here is our reference to a method on the current
element type to pluralize the string portion of our output. This latter
portion uses the familiar @@ prefix, but this time it's inside a
binding. How does that work?

When TIBET sees '@@' it looks for a method on the current tag. In
previous examples that means we've been looking for 'typename' and
'oid' as methods. When those lookups fail (and they do in those two
cases) TIBET looks for a getter instead. For typename and oid that works
since all objects support getTypename and getOid. In the case of
pluralize it works on the first check since that's a method on the
current tag.

The one limitation to the @@ syntax is that it only accepts either
unqualified @@ usage, or usage of the form @@name(...). You can't chain
or do anything else with the @@ prefix, at least not at this time.
Still, it's a powerful way to refer back to the current tag type's
method set from without your templates.

##### todo\_filters.xml

    <ul t:tag="{{@@typename}}" on:click="SetFilter" data-filter="`filter`">
      <li>
        <a href="#/" title="all">{{@@@all}}</a>
      </li>
      <li>
        <a href="#/active" title="active">{{@@@active}}</a>
      </li>
      <li>
        <a href="#/completed" title="complete">{{@@@completed}}</a>
      </li>
    </ul>

For the filter controls we've kept the original markup largely intact
but we've made a few key additions.

We added title="\*" attributes to make it easier to adjust the selected
attribute to the proper link. We've also added an on:activate to catch any
activations on the links so we can use them to set the proper filter.
Finally we've added a data-filter attribute bound to the 'filter'
property of the current $SCOPE (aka the model). This latter binding
gives us a way to access the value from our tag type at runtime so we
can update our display appropriately.

##### todo\_clear.xml

    <button t:tag="{{@@typename}}" bind:irrelevant="`!completeCount?`"
      on:activate="ClearCompleted">{{@@@label}} (`completeCount`)</button> 

There's not much to our todo:clear control which we haven't already
covered. We're again using our t:tag idiom. We've also got a
bind:irrelevant which sets the irrelevant existence attribute if the
value is true. We're translating activation into ClearCompleted to make
our controller logic more literate. And we're binding the completeCount
value of our model into the text of the button.

##### All Together...

For comparision, if you fully expand the individual templates into a
single top-level index.html style form (with tagnames in place) you'd have:

    <section t:tag="todo:app" bind:scope="`todos`">
      <header t:tag="todo:input"/>
        <h1>{{@@@title}}</h1>
        <input type="text" placeholder="{{@@@placeholder}}" autofocus
          on:change="TodoInput" ui:format="trim"/>
      </header>
      <section bind:irrelevant="`!size?`">
        <div t:tag="todo:complete" bind:checked="`complete?`">
          <input id="{{@@oid}}-toggle" type="checkbox" bind:checked="@">
          <label for="{{@@oid}}-toggle">Mark all as complete</label>
        </div>
        <ul t:tag="todo:list" bind:repeat="$SCOPE" bind:in="`todos`">
          <li t:tag="todo:item" bind:in="$ITEM">
            <input type="checkbox" bind:checked="`completed`"/>
            <label on:dblclick="EditTodo">`title`</label>
            <input type="text" value="`title`" on:change="TodoEdited">
            <button on:activate="DeleteTodo"></button>
          </li>
        </ul>
      <section>
      <footer t:tag="todo:status" bind:irrelevant="`!size?`">
        <span t:tag="todo:count"><strong>`activeCount`</strong>
          `@@pluralize(activeCount)` left</span>
        <ul t:tag="todo:filters" on:click="SetFilter" data-filter="`filter`">
          <li>
            <a href="#/" title="all">{{@@@all}}</a>
          </li>
          <li>
            <a href="#/active" title="active">{{@@@active}}</a>
          </li>
          <li>
            <a href="#/completed" title="completed">{{@@@completed}}</a>
          </li>
        </ul>
        <button t:tag="todo:clear" bind:irrelevant="`!completeCount?`"
          on:activate="ClearCompleted">{{@@@label}} (`completeCount`)</button> 
      </footer>
    <section>
    <footer>
      <p>{{@@@instructions}}</p>
      <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
      <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
    </footer>

With the markup in place let's take a look at the changes to the CSS.

### CSS

One of the big issues with larger web applications is the tendency for
everything to become qualified via CSS ids and class names. This often
ends up as "class-itis", a variation on the HTML "div-itis" problem.

It's unfortunatly all too common to have CSS files with dozens of IDs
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

    prefix|localname {
    }

This is standard CSS for associating a rule with an XML element. The
prefix must be defined in an @namespace rule, but TIBET handles much of
that for you provided that you're using the canonical prefixes for each
namespace URL.

In the sections below we've left out the individual declarations except
where they vary from those found in base.css. The focus here is on how
TIBET would reorganize the base.css rules to improve clarity and
long-term maintainability.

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

##### todo\_toggle.css

Existing `#toggle-all` variants and `label[for="toggle-all"]` rules go here. The original toggle-all element was the pure input cell. In our case we've created a DIV wrapper which holds the input and label elements so the rules reflect that change via child selectors.

    /* formerly #toggle-all */
    todo|toggle > input {
    }

    /* formerly label[for="toggle-all"] */
    todo|toggle > label {
    }

##### todo\_list.css

All `#todo-list li` variants go elsewhere since they're actually styles
for the items in the list, not the list itself. Variants of `#todo-list
li` are more appropriately `todo|item` rules. What's left is a single
rule.

    /* formerly #todo-list */
    todo|list {
    }

If you did want to override the default style for a list item within
this particular container type you could do it via:

    todo|list todo|item {
    }

If you wanted to change it for a specific instance of list you could
fall back to an ID or other qualifier as in:

    todo|list#urgent-todos todo|item {
    }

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

    /* formerly #todo-list li */
    todo|item {
    }

    /* formerly #todo-list li:last-child */
    todo|item:last-child {
    }

    ...snipped...

Note that since we've got the ability to specialize via the outer tag we
can get rid of the rampant classitis and stick to todo|item with simple
child or descendant selectors.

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

We could further quality the button or other sub-component elements in
the previous rules but we don't really need to. The selectors provided
here are sufficient for the current markup and are easiest to maintain.

##### todo\_status.css

Rules for the former `#footer` go here. 

    /* formerly #footer */
    todo|status {
    }

    ...snipped...

##### todo\_count.css

Any `#todo-count` rules go here.

    todo|count {
    }

##### todo\_filters.css

Anything formerly qualified via `#filters` goes here. Other than swapping
a less-maintainable ID selector for an element selector the rules for
\#filters map over pretty directly since the markup of todo:filter
matches the original markup.

    /* formerly #filters */
    todo|filters {
    }

    ...snipped...

##### todo\_clear.css

Previous rules for `#clear-completed` go here.

    /* formerly #clear-completed */
    todo|clear {
    }

    todo|clear:hover {
    }

##### All together...

TIBET automatically merges CSS files for the tags you use into the page
for you. In this particular case, since all these tags reside in the
`todo` namespace, a namespace-wide CSS file would exist in the form of
@import rules referencing each element in the namespace. This file can
be pre-processed into a single contatenated and compressed (into LESS)
file which is loaded for the namespace if desired.

    @namespace todo "http://www.technicalpursuit.com/2013/todomvc"

    @import ("todo_app.css")
    @import ("todo_input.css")
    @import ("todo_toggle.css")
    @import ("todo_list.css")
    @import ("todo_item.css")
    @import ("todo_status.css")
    @import ("todo_count.css")
    @import ("todo_filters.css")
    @import ("todo_clear.css")


### JavaScript

With our markup and CSS in place it's time to examine the JavaScript we
need to write to support our application behaviors.

The goal of TIBET's [Signaling](TIBET-Signaling),
[Routing](TIBET-Routing), and [Data Binding](TIBET-Data-Binding)
support is to minimize the need for JavaScript, particularly any kind of
repetitive boilerplate. Our goal is to focus code where it provides the
most leverage, namely on creating intelligent reusable model objects and
controllers.

##### main.js

The main.js file is the bootstrap file for all TIBET applications. This
is the logical place to put any startup code for your application. In
our case we need to attach our controller to the Application as a
delegate. 

Making todo:app an Application delegate means it will be in the
responder chain for every event which isn't handled by some lower-level
component.

    /*
     * Tie our root tag into the Application responder chain. Doing this
     * allows us to keep all our "Todo-as-an-application" controller
     * logic centralized in the todo:app tag.
     */
    Application.addDelegate('todo:app');


##### todo\_model.js

Since we have a specific data model which includes a number of
behavioral rules the best approach is to create a Content subtype which
lets us leverage built-in support for loading, storing, validating, and
otherwise managing our model.

The code here assumes our model is JSON-based and has the following
general form:

    {
      "todos": [
        {
          "id": <number>,
          "title": <string>,
          "completed": <string.boolean>
        }
      ],
      "filter": <string.constant>
    }

The todos array contains entries for each todo item. Keys are those
provided by the specification: id, title, completed. The filter key is
used to store the current filtering state of the model (per the spec).

    // ---
    // Type Definition
    // ---

    /**
     * Create a type specific to managing todo:list/todo:item data. 
     */
    TP.JSONContent.addSubtype('todo:model');

    // Tell the type what key is used to access the item array.
    'todo:model'.setItemKey('todos');

    // The the type what object to clone as an item template.
    'todo:model'.setItemTemplate({
      title: 'title',
      completed: false
    }); 

    // The this model type to snapshot with every change. This will
    // cause the data to be saved any time the model changes.
    'todo:model'.setStorageCycle(TP.CONTENT.STORAGE.SNAPSHOT);

    // Tell this type it should default load() and save() calls to
    // localStorage. This is an inherited behavior from TP.Content.
    'todo:model'.setStorageType(TP.CONTENT.STORAGE.LOCAL);

    /**
     * Provide type-specific filtering constants. These should be used
     * by any callers who want to update the filter property.
     */
    'todo:model'.addTypeConstant('FILTER', {
      ALL: 'all',
      ACTIVE: 'active',
      COMPLETE: 'complete'
    });

    /**
     * Define the ID used when storing the content in local storage. The
     *  built-in TP.Content save() and load() operations will look for this.
     * @type {String}
     */
    'todo:model'.setTypeConstant('LOCAL_STORAGE_ID', 'todos-tibet');

    // ---
    // Instance Definition
    // ---

One thing of note here. In TIBET the get() call will automatically look
for a full getter and call it if found. If you call this.get('todos')
and there's a getTodos method it will be called. If not, the value of the
todos slot is accessed by calling upon this.$get('todos'). As a result
when you want to access a slot without triggering a get() wrapper you
often call this.$get(). In fact, you _must_ use this.$get() in any
getter itself or you'll trigger a recursion. 

The reason for pointing all this out is that in many of the calls below
we use this.$get('todos') because the getTodos call returns _filtered_
results and many of the other methods need to work on the full list.

    /**
     * Clear all todos from the list which have been completed.
     */
    'todo:model'.addInstMethod('clearCompleted', function() {
      this.$get('todos').compact(function(todo) {
        return todo.get('completed'); 
      });
    });

    /**
     * Return true if all items in the list are complete.
     * @return {Boolean}
     */
    'todo:model'.addInstMethod('complete', function() {
      return this.getActiveCount() === 0;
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
    })

    /**
     * Returns the current filter value.
     * @return {String}
     */
    'todo:model'.addInstMethod('getFilter', function() {
      return this.get('filter')
    }); 

 
    /**
     * Returns the size, aka length, of the current todo list.
     * @return {Number}
     */
    'todo:model'.addInstMethod('getSize', function() {
      return this.$get('todos').getSize();
    })

    /**
     * Return the todo items which are appropriate for the current
       filter state.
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

    // ---
    // Event Handlers
    // ---

    /**
     * Respond to notifications of activation of the todo:clear control.
     */
    'todo:model'.addHandler('onClearCompleted', function(signal) {
      this.clearCompleted();
    });

    /**
     * Respond to notification of a new todo item title in the input
     * cell. The result is creation of a new item.
     * @param {Signal} signal The CreateTodo signal being handled.
     */
    'todo:model'.addHandler('onCreateTodo', function(signal) {
      // Invoke the default TP.Content addItem call. NB: it will signal
      // change for us.
      this.addItem(signal.getPayload());
    });
 
    /**
     * Respond to notifications to remove a todo item. The index should
       be provided in the payload.
     */ 
    'todo:model'.addHandler('onDeleteTodo', function(signal) {
      var index = signal.getPayload().get('index');
      if (TP.isNumber(index)) {
        this.$get('todos').removeAt(index);
        this.changed();
      }
    });

    /**
     */
    'todo:model'.addHandler('onSelectFilter', function(signal) {
      this.set('filter', signal.getValue());
    });

    /**
     * Respond to notifications to toggle (actually just set) the
     * completion state of a particular item. The index and complete
     * state should be in the signal payload.
     */
    'todo:model'.addHandler('onToggleComplete', function(signal) {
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
    'todo:model'.addHandler('onUpdateTodo', function(signal) {
      var payload = signal.getPayload();
      var index = payload.get('index');
      if (TP.isNumber(index)) {
        var todo = this.$get('todos').at(payload.get('index'));
        todo.set('title', payload.get('title'));
        this.changed(todo);
      }
    });

##### todo\_app.js

Each custom tag we want to use needs a type to go with it. Typically
when encapsulating pre-existing HTML as we're doing in this case you'd
just subtype off of the original markup. This approach means that by
default when the tag renders it will get the behavior found in that
supertype. In particular, if we didn't alter the template or rendering
for our todo:app tag we'd see it render as an html:section.

    'html:section'.addSubtype('todo:app');

    /**
     * Define the default model type to use. This gives us a variation
     * on dependency injection which allows us to alter model type use.
     * @type {TP.Content}
     */
    'todo:app'.addTypeAttribute('modelType', 'todo:model');

    // ---
    // Instance Definition
    // --- 

    /**
     * Each todo:app tag manages a todos list which serves as the model for
     * the embedded controls etc. That list is stored as 'todos'.
     * @type {Array}
     */
    'todo:app'.addInstAttribute('todos');

    /**
     * Do lazy model construction for each unique todo:app instance.
     */
    'todo:app'.addInstMethod('getTodos', function(signal) {
  
      // Use the low-level getter to access the attribute. We do
      // this since we're currently in getTodos and calling
      // this.get('todos') would trigger recursion.
      var model = this.$get('todos');

      if (TP.notValid(model)) {
        model = this.get('modelType').construct();
        model.load();
        this.set('todos', model);

        // This is key. Make the model a delegate so it can handle
        // events which are specific to the model without us having to
        // write boilerplate methods to forward to it.
        this.addDelegate(model);
      }

      return model;
    });

    // ---
    // Event handlers
    // --- 

    /**
     * Respond to notifications of activation of the todo:toggle
     * control. Our goal is to set all items in the todo list to have
     * a completed state matching the checked state of the checkbox.
     */
    'todo:app'.addHandler('onToggleAll', function(signal) {
      var checkbox = signal.getOrigin();
      this.getTodos().setComplete(checkbox.isChecked());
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

##### todo\_input.js

The input tag contains the former #new-todo input cell. The container
itself was an html:header so we subtype from that.

    'html:header'.addSubtype('todo:input');

    /**
     * Respond to notifications of new todo input.
     * @param {TodoInput} signal The signal instance containing our
     *     input cell and data.
     */
    'todo:input'.addHandler('onTodoInput', function(signal) {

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
      this.signal('CreateTodo', {title: value});

      // Clear the input cell.
      elem.clear();
    });


##### todo\_toggle.js

The former `#toggle-all` checkbox is now part of the todo:toggle tag.
The tag itself outputs a DIV element to encapsulate the input and label
elements which made up the former toggle.

    'html:div'.addSubtype('todo:toggle');

    /**
     * Observe any changes to overall list completion state. This
     * lets us update when all items are completed.
     */
    'todo:toggle'.addHandler('onRefreshToggle', function(signal) {
      var model = signal.getOrigin();
      this.getElement().setChecked(!model.hasActiveTodos());
    });

One thing to point out is there's no "click handler" for this control.
The checkbox markup includes on:activate="ToggleAll". The result is
that our control will automatically trigger a semantic event without the
need for a click handler.

##### todo\_list.js

    'html:ul'.addSubtype('todo:list');

Yep, that's it for the list. There's no functionality specific to the
list itself which isn't default behavior for lists in general. We only
use a custom subtype because we want custom items in the form of
todo:item.

##### todo\_item.js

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
    'todo:item'.addHandler('onDeleteTodo', function(signal) {
      this.signal('DeleteTodo', { index: this.getIndex() });
    });

    /**
     * Respond to requests to edit a todo item's title.
     */
    'todo:item'.addHandler('onEditTodo', function(signal) {

      // Set the value of the input cell to the value of the label/item.
      this.getComponent('input[type="text"]').setValue(
        this.getComponent('label').getValue());

      // Update the class so our CSS will show/hide the right subelements.
      this.addClass('edit');
    });

    /**
     * Respond to notifications that an editing sequence has finished.
     */
    'todo:item'.addHandler('onTodoEdited', function(signal) {
      
      var input = signal.getOrigin();

      // If the input cell is empty that's a delete.
      if (input.getValue() === '') {
        this.signal('DeleteTodo', { index: this.getIndex() });
        return;
      }
    
      // If the input cell has a new title from our current title we update
      // the model appropriately.
      this.signal('TodoEdited', {
        index: this.getIndex(),
        title: input.getValue()
      });

      // Clear the value of the input cell.
      input.clear();

      // Remove the editor class so we go back to displaying normally.
      this.removeClass('edit');
    });


##### todo\_status.js

    'html:footer'.addSubtype('todo:status');

That's it for the status bar. There's no specific functionality, just a
simple tag type with a custom template.

##### todo\_count.js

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

The todo:count tag is bound such that any change to the model will cause
it to update its display. The only thing we need to do is supply a
helper method in the form of pluralize() which can return the proper
form of 'item' or 'items'.

##### todo\_filters.js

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
     * the selected class and ensure it isn't left on any other items.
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

##### todo\_clear.js

    'html:button'.addSubtype('todo:clear');

The bindings on our todo:clear element handle all the behavior we care
about. No custom JavaScript is necessary.

### All Together...

We've provided pretty heavily commented code to this point. Let's take a
look at it without all the comments and commentary.

##### main.js

    Application.addDelegate('todo:app');

##### todo\_model.js

    TP.JSONContent.addSubtype('todo:model');

    'todo:model'.setItemKey('todos');
    'todo:model'.setItemTemplate({
      title: 'title',
      completed: false
    }); 

    'todo:model'.setStorageCycle(TP.CONTENT.STORAGE.SNAPSHOT);
    'todo:model'.setStorageType(TP.CONTENT.STORAGE.LOCAL);

    'todo:model'.addTypeConstant('FILTER', {
      ALL: 'all',
      ACTIVE: 'active',
      COMPLETE: 'complete'
    });

    'todo:model'.setTypeConstant('LOCAL_STORAGE_ID', 'todos-tibet');

    'todo:model'.addInstMethod('clearCompleted', function() {
      this.$get('todos').compact(function(todo) {
        return todo.get('completed'); 
      });
    });

    'todo:model'.addInstMethod('complete', function() {
      return this.getActiveCount() === 0;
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

    'todo:model'.addInstMethod('getFilter', function() {
      return this.get('filter')
    }); 

    'todo:model'.addInstMethod('getSize', function() {
      return this.$get('todos').getSize();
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

    'todo:model'.addHandler('onClearCompleted', function(signal) {
      this.clearCompleted();
    });

    'todo:model'.addHandler('onCreateTodo', function(signal) {
      // Invoke the default TP.Content addItem call. NB: it will signal
      // change for us.
      this.addItem(signal.getPayload());
    });

    'todo:model'.addHandler('onDeleteTodo', function(signal) {
      var index = signal.getPayload().get('index');
      if (TP.isNumber(index)) {
        this.$get('todos').removeAt(index);
        this.changed();
      }
    });

    'todo:model'.addHandler('onToggleComplete', function(signal) {
      var payload = signal.getPayload();
      var index = payload.get('index');
      if (TP.isNumber(index)) {
        var todo = this.$get('todos').at(index);
        todo.set('completed', payload.get('completed'));
        this.changed(todo);
      }
    });

    'todo:model'.addHandler('onUpdateTodo', function(signal) {
      var payload = signal.getPayload();
      var index = payload.get('index');
      if (TP.isNumber(index)) {
        var todo = this.$get('todos').at(payload.get('index'));
        todo.set('title', payload.get('title'));
        this.changed(todo);
      }
    });

##### todo\_app.js

    'html:section'.addSubtype('todo:app');

    'todo:app'.addTypeAttribute('modelType', 'todo:model');

    'todo:app'.addInstAttribute('todos');

    'todo:app'.addInstMethod('getTodos', function(signal) {
      var model = this.$get('todos');

      if (TP.notValid(model)) {
        model = this.get('modelType').construct();
        model.load();
        this.set('todos', model);

        this.addDelegate(model);
      }

      return model;
    });

    'todo:app'.addHandler('onToggleAll', function(signal) {
      var checkbox = signal.getOrigin();
      this.getTodos().setComplete(checkbox.isChecked());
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

##### todo\_input.js

    'html:header'.addSubtype('todo:input');

    'todo:input'.addHandler('onTodoInput', function(signal) {
      var elem = signal.getOrigin();
      var value = elem.getValue();

      if (value === '') {
        return;
      }

      this.signal('CreateTodo', {title: value});
      elem.clear();
    });

##### todo\_toggle.js

    'html:div'.addSubtype('todo:toggle');

    'todo:toggle'.addHandler('onRefreshToggle', function(signal) {
      var model = signal.getOrigin();
      this.getElement().setChecked(!model.hasActiveTodos());
    });

##### todo\_list.js

    'html:ul'.addSubtype('todo:list');

##### todo\_item.js

    'html:li'.addSubtype('todo:item');

    'todo:item'.addHandler('onToggleComplete', function(signal) {
      this.signal('ToggleTodoComplete', {
        index: this.getIndex(),
        completed: signal.getOrigin().getValue()
      });
    });

    'todo:item'.addHandler('onDeleteTodo', function(signal) {
      this.signal('DeleteTodo', { index: this.getIndex() });
    });

    'todo:item'.addHandler('onEditTodo', function(signal) {
      this.getComponent('input[type="text"]').setValue(
        this.getComponent('label').getValue());
      this.addClass('edit');
    });

    'todo:item'.addHandler('onTodoEdited', function(signal) {
      var input = signal.getOrigin();

      if (input.getValue() === '') {
        this.signal('DeleteTodo', { index: this.getIndex() });
        return;
      }

      this.signal('TodoEdited', {
        index: this.getIndex(),
        title: input.getValue()
      });

      input.clear();
      this.removeClass('edit');
    });

##### todo\_status.js

    'html:footer'.addSubtype('todo:status');

##### todo\_count.js

    'html:span'.addSubtype('todo:count');

    'todo:count'.addTypeMethod('pluralize', function(count) {
        if (count === 1) {
          return 'item';
        } else {
          return 'items';
        }
    });

##### todo\_filters.js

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

##### todo\_clear.js

    'html:button'.addSubtype('todo:clear');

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
bind:irrelevant attribute.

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




