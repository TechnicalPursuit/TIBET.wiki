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

    <section t:tag={{@@typename}} bind:scope="`todos`">
      <todo:input/>
      <section pclass:irrelevant="`size?`">
        <todo:toggle checked="`isComplete?`"/>
        <todo:list bind:in="`getTodos`"/>
      <section>
      <todo:status pclass:irrelevant="`size?`"/>
    <section>
    <footer>
      <p>{{@@@instructions}}</p>
      <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
      <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
    </footer>

##### todo\_input.xml

    <header t:tag="{{@@typename}}"/>
      <h1>{{@@@title}}</h1>
      <input placeholder="{{@@@placeholder}}" autofocus on:change="TodoInput"
        ui:format="trim"/>
    </header>

##### todo\_toggle.xml

    <div t:tag="{{@@typename}}">
      <input id="{{@@oid}}-toggle" type="checkbox" on:activate="ToggleAll">
      <label for="{{@@oid}}-toggle">Mark all as complete</label>
    </div>

##### todo\_list.xml

    <ul t:tag="{{@@typename}}" bind:repeat>
    </ul>

##### todo\_item.xml

    <li t:tag="{{@@typename}}">
      <input type="checkbox" on:activate="ToggleComplete"/>
      <label>`title`</label>
      <input value="`title`">
      <button></button>
    </li>

##### todo\_status.xml

    <footer t:tag="{{@@typename}}">
      <todo:count/>
      <todo:filters/>
      <todo:clear/>
    </footer>

##### todo\_count.xml

      <span t:tag="{{@@typename}}"><strong>`itemCount`</strong>`itemText`</span>

##### todo\_filters.xml

      <ul t:tag="{{@@typename}}">
        <li title="All">
          <a class="selected" href="#/">{{@@@all}}</a>
        </li>
        <li title="Active">
          <a href="#/active">{{@@@active}}</a>
        </li>
        <li title="Completed">
          <a href="#/completed">{{@@@completed}}</a>
        </li>
      </ul>

##### todo\_clear.xml

      <button t:tag="{{@@typename}}">{{@@@label}} (`completedSize`)</button>

##### All Together...

For comparision, if you fully expand the individual templates into a
single top-level index.html style form you'd have:

    <section t:tag={{@@typename}} bind:scope="`todos`">
      <header t:tag="{{@@typename}}"/>
        <h1>{{@@@title}}</h1>
        <input placeholder="{{@@@placeholder}}" autofocus on:change="TodoInput"
          ui:format="trim"/>
      </header>
      <section>
        <div t:tag="{{@@typename}}">
          <input id="{{@@oid}}-toggle" type="checkbox" on:activate="ToggleAll">
          <label for="{{@@oid}}-toggle">Mark all as complete</label>
        </div>
        <ul t:tag="{{@@typename}}" bind:repeat>
          <li t:tag="{{@@typename}}">
            <div>
              <input type="checkbox">
              <label>`title`</label>
              <button></button>
            </div>
            <input value="`title`">
          </li>
        </ul>
      <section>
      <footer t:tag="{{@@typename}}">
        <span t:tag="{{@@typename}}"><strong>`itemCount`</strong>`itemText`</span>
        <ul t:tag="{{@@typename}}">
          <li>
            <a class="selected" href="#/">{{@@@all}}</a>
          </li>
          <li>
            <a href="#/active">{{@@@active}}</a>
          </li>
          <li>
            <a href="#/completed">{{@@@completed}}</a>
          </li>
        </ul>
        <button t:tag="{{@@typename}}">{{@@@label}} (`itemCount`)</button>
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
repetitive boilerplate.


##### main.js

The main.js file is the bootstrap file for all TIBET applications. This
is the logical place to put any startup code for your application.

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
     * Create a type specific to managing todo:list/todo:item data. This
     * gives us a way to add validation and notification logic in the
     * right place, at the model.
     */
    TP.JSONContent.addSubtype('todo:model');

    /**
     * Provide type-specific filtering constants. These should be used
     * by any callers who want to update the filter property.
     */
    'todo:model'.addTypeConstant('FILTER', {
      ALL: 'all',
      ACTIVE: 'active',
      COMPLETE: 'complete'
    });

    // Tell this type it should default load() and save() calls to
    // localStorage.
    'todo:model'.setStorageDefault(TP.CONTENT.STORAGE.LOCAL);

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
and there's a getTodos method it will be called. If not the value of the
todos slot is accessed by calling upon this.$get('todos'). As a result
when you want to access a slot without triggering a method wrapper you
often call this.$get(). In fact, you _must_ use this.$get() in any
getter itself or you'll trigger a recursion. 

The reason for pointing all that out is that in many of the calls below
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
     * Returns the count of completed items in the list.
     * @return {Number}
     */
    'todo:model'.addInstMethod('getCompletedSize', function() {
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
     * Return true if all items in the list are complete.
     * @return {Boolean}
     */
    'todo:model'.addInstMethod('isComplete', function() {
      return this.getSize() === this.getCompletedSize(); 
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
      }

      return model;
    });

    // ---
    // Event handlers
    // --- 

    /**
     * Respond to notifications of activation of the todo:clear control.
     */
    'todo:app'.addHandler('onClearCompleted', function(signal) {
      this.getTodos().clearCompleted();
    });

    /**
     * Respond to notifications of activation of the todo:toggle
     * control. Our goal is to set all items in the todo list to have
     * a completed state matching the checked state of the checkbox.
     */
    'todo:app'.addHandler('onToggleAll', function(signal) {
      var checkbox = signal.getOrigin();
      this.getComponent('todo:list').setItemValues('completed',
        checkbox.isChecked());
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
      this.signal('CreateItem', value);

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

    /**
     * Create a new todo list whose item data can be found in the model
     * object provided.
     * @param {todo:model} model An object conforming to the todo:model format.
     */
    'todo:list'.addTypeMethod('construct', function(model) {
    });


    /**
     * The model whose data drives the item display for the list. This
     * value is typically set in the constructor.
     */
    'todo:list'.addInstAttribute('model');


    // ---
    // CRUD Support
    // ---

    'todo:list'.addHandler('onCreateItem', function(signal) {
    });

    'todo:list'.addHandler('onDeleteItem', function(signal) {
    });

    'todo:list'.addHandler('onUpdateItem', function(signal) {
    });


    // ---
    // Completion
    // ---

    /**
     * Update the value for a particular slot (attribute/property) on
     * all items in the list.
     */
    'todo:list'.addInstMethod('setItemValues', function(slot, value) {
      var items = this.getComponents('todo:item');
      items.map(function(item) {
        item.set(slot, value);
      });
    });

    // ---
    // Display
    // ---

    'todo:list'.addHandler('onFilterItems', function(signal) {

// Iterate over items in the list and update their relevant status so
our CSS can show/hide them.

    });



##### todo\_item.js

    'html:li'.addSubtype('todo:item');

    'todo:item'.addHandler('onChangeOfEditCell', function(signal) {

// Changes in state from the editing cell trigger either a new title or
// deletion of the item if the text is empty.

    });

    'todo:item'.addHandler('onComplete', function(signal) {

// Respond to notifications from the complete checkbox subcomponent.

    });

    'todo:item'.addHandler('onDelete', function(signal) {

// Respond to notifications from the delete button subcomponent.

    });

    'todo:item'.addHandler('onEdit', function(signal) {

// Display the editing input variant.

// This should hide other controls and focus the input editing cell. 

    });


    'todo:item'.addHandler('onHover', function(signal) {

// Update the appropriate hover attribute to drive delete button
// visibility (Template CSS may already do this...);

    });


##### todo\_status.js

    'html:footer'.addSubtype('todo:status');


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


    'todo:count'.addHandler('onCompleteChange', function(signal) {
     
    });


##### todo\_filters.js


Implement routes for:

- \#/          all - default



- \#/active    



- \#/completed  



Also support #!/ as a prefix


##### todo\_clear.js

    'html:button'.addSubtype('todo:clear');

    'todo:clear'.addHandler('onClearCompleted', function(signal) {
    });


    'todo:clear'.addHandler('onCompleteChange', function(signal) {
        
// If the number of completed items is 0 then we hide the control.

// If the number of completed items is > 1 update the button text and
// display the button.

    });    


### All Together...

We've provided pretty heavily commented code to this point. Let's take a
look at it in a bit more typical form:








### Regarding IDs

TIBET makes most explicit ID assignment unnecessary. Whenever you use a
custom tag inside a template TIBET will automatically those child
components ids based on the container's ID.

Assume the following markup:

    <section t:tag="example:hello" id="XYZ">
      <custom:tag/>
    </section>

TIBET will automatically assign custom:tag an ID of "XYZ-custom-tag". If
the current template does not specify an ID (you shouldn't) and isn't
inheriting an ID in this fashion TIBET will generate and OID and assign
it.

The use of automatic IDs helps to support TIBET's getComponent() API by
making it possible to quickly generate an ID which can be used to find
the component in question. For example, if we were in a piece of code
for our example:hello tag above and invoked
this.getComponent('custom:tag') TIBET can use
getElementById(this.getOID() + '-custom-tag') to find it.

### Regarding String Lookup

TIBET will automatically look up strings using the current tag type when
you use a prefix of @@@. For example '@@@who' when used within the
template of a hypothetical example:hello tag would look for a localized
string keyed by 'example-hello-who'. This approach allows you to extract
the strings from essentially all of your tags and place them in a single
string table (or a set of them) which can be managed more effectively.

When a string cannot be found TIBET will simply use the key itself.
Depending on the environment TIBET may also convert the key into a link
to help you quickly add a definition to your current string table.

A TIBET Shell command, :strings, can tell you which strings are needed
for a particular tag (and all it's subtags) with respect to their
templates. Strings accessed via JavaScript should be listed as part of
the documentation for each tag.

### LMU / LOC

We've covered the entire application in quick summary form. To put it
all into context here are some simple statistics for comparison:

                  Markup        Markup-Embedded JS      External JavaScript

    Angular

    Backbone

    TIBET


With that out of the way let's look deeper at the individual functional
requirements and how the TIBET solution addresses them.


# Functionality (Item-By-Item)

### No todos

_When there are no todos, `#main` and `#footer` should be hidden._

The following CSS rule, coupled with logic in the various tag types,
ensures any element flagged as irrelevant will not be shown.

    todo|app *[pclass:irrelevant] {
    }

Setting the attribute value can be done via data binding or as the
result of logic in one or more change notification handlers.

!!! TODO !!! note which approach was finally used.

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




