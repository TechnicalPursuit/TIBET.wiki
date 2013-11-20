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
the TIBET solution. In places where we removed content from the original
specification we've added `...snipped...` text to point that out.
Usually this was some aspect of the original which we felt was
overspecified given the goal of comparing _different_ approaches. We
consider the `Functionality` section inviolate, nothing more.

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

# TODO: Add sample content for TIBET TodoMVC manifest here.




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

## Functionality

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
library of tags. We could have done the entire application using nothing
but markup and a single application controller, instead we used a set of
custom tags to help demonstrate how a larger application might be built.

# Markup

### index.html

Here's the TIBET version:

    <!doctype html>
    <html lang="en" xmlns="http://www.w3.org/1999/xhtml">
      <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <title>TIBET TodoMVC</title>
      </head>
      <body>
        <todo:app/>
        <t:strings>{
          "todo-app-author": "Team TIBET",
          "todo-app-instructions": "Double-click to edit a todo,
          "todo-app-url": "http://www.technicalpursuit.com",
          "todo-clear-label": "Clear completed",
          "todo-filter-active": "Active",
          "todo-filter-all": "All",
          "todo-filter-completed": "Completed",
          "todo-input-title": "todos",
          "todo-input-placeholder": "What needs to be done?",
          "todo-match-label": "Mark all as complete"
        }</t:strings>
      </body>
    </html>

In TIBET a utility like this should be built to be embeddable in a
larger application context. As a result we factor the entire thing into
a top-level tag, todo:app in this case. The remaining content here is
essentially an inline string table. This contains the key/value pairs
for the various strings which are used in the application's tag set.
These could alternatively be loaded via a src="" attribute to load a
localized set of strings for the same keys.

The basic hierarchy of semantic tags which expand from todo:app is:

    todo:app
      todo:input
      todo:match
      todo:list
        todo:item
      todo:status
          todo:count
          todo:filters
          todo:clear

### todo\_app.xml

    <section t:tag={{@@typename}} bind:scope="`todos`">
      <todo:input/>
      <section>
        <todo:match/>
        <todo:list/>
      <section>
      <todo:status/>
    <section>
    <footer>
      <p>{{@@@instructions}}</p>
      <p>Created by <a href="{{@@@url}}">{{@@@author}}</a></p>
      <p>Part of <a href="http://todomvc.com">TodoMVC</a></p>
    </footer>

### todo\_input.xml

    <header t:tag="{{@@typename}}"/>
      <h1>{{@@@title}}</h1>
      <input placeholder="{{@@@placeholder}}" autofocus on:change="TodoInput" />
    </header>

### todo\_match.xml

    <div t:tag="{{@@typename}}">
      <input id="{{@@oid}}-match" type="checkbox" on:activate="MatchTodoState">
      <label for="{{@@oid}}-match">Mark all as complete</label>
    </div>

### todo\_list.xml

    <ul t:tag="{{@@typename}}" bind:repeat="`model`">
    </ul>

### todo\_item.xml

    <li t:tag="{{@@typename}}">
      <div>
        <input type="checkbox">
        <label>`title`</label>
        <button></button>
      </div>
      <input value="`title`">
    </li>

### todo\_status.xml

    <footer t:tag="{{@@typename}}">
      <todo:count/>
      <todo:filters/>
      <todo:clear/>
    </footer>


### todo\_count.xml

      <span t:tag="{{@@typename}}"><strong>`itemCount`</strong>`itemText`</span>

### todo\_filters.xml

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

### todo\_clear.xml

      <button t:tag="{{@@typename}}">{{@@@label}} (`itemCount`)</button>

### All Together Now...

Here it is fully expanded but with the variables still in place:

    <section t:tag={{@@typename}} bind:scope="`todos`">
      <header t:tag="{{@@typename}}"/>
        <h1>{{@@@title}}</h1>
        <input placeholder="{{@@@placeholder}}" autofocus on:change="TodoInput" />
      </header>
      <section>
        <div t:tag="{{@@typename}}">
          <input id="{{@@oid}}-match" type="checkbox" on:activate="MatchTodoState">
          <label for="{{@@oid}}-match">Mark all as complete</label>
        </div>
        <ul t:tag="{{@@typename}}" bind:repeat="`model`">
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

# CSS

One of the issues with larger web applications is the tendency for
everything to become qualified via CSS ids and class names. This often
ends up a lot like the HTML "div-itis" problem. Before you know it
you have CSS files with dozens of IDs and hundreds of classnames which
are essentially lousy encodings of tag names and states. That's just
plain wrong. Still, it's understandable when you don't have semantic
markup. Which is where TIBET comes in.

TIBET automatically associates CSS with your tags. When you use a tag in
your markup TIBET will query the tag type for CSS information and then
ensure that the proper CSS content is loaded for those tags. Also, TIBET
makes use of CSS's standard support for namespace-qualified elements via
the vertical bar symbol as in:

    prefix|localname {
    }

Below we've provided a quick overview of the default CSS arrangement
TIBET would expect given our custom tag development to this point. One
thing you'll note is the almost complete lack of ID and class selectors.
This dramatically increases the reusability of the CSS without tedious
copy/paste and editing of IDs.

For clarity we've left out the actual declarations and focused purely on
the file and rule organization here.

### todo\_app.css

Top-level `#todoapp` and `#main` rules go here.

    /* general "background" styling */
    todo|app {
    }

    /* common styles for placeholder formatting */
    todo|app input::{{@browser}}-placeholder
    }

    /* formerly #main. The tag only has one child section element. */
    todo|app > section {
    }

    /* formerly #info. The info footer lives inside our app tag. */
    todo|app > footer {
    }

### todo\_input.css

Existing `#todoapp h1`, and `#header` rules go here.

    /* formerly #header */
    todo|input {
    }

    todo|input:before {
    }

    /* style the h1 */
    todo|input h1 {
    }

    /* formerly #new-todo */
    todo|input input {
    }

### todo\_match.css

Existing `#toggle-all` variants and `label[for="toggle-all"]` rules go here.

    /* formerly #toggle-all */
    todo|match input {
    }

    /* formerly label[for="toggle-all"] */
    todo|match label {
    }

### todo\_list.css

Most `#todo-list` variants do not go here since they're actually styles
for the items in the list, not the list itself. Variants of `#todo-list
li` are more appropriately `todo|item` rules.

    /* formerly #todo-list */
    todo|list {
    }

If you did want to override the default style for a list item within our
particular container type you could do it via:

    todo|list todo|item {
    }

If you wanted to change it for a specific instance of list you could
fall back to an ID or other qualifier as in:

    todo|list#urgent-todos todo|item {
    }

### todo\_item.css

Most importantly we move all `#todo-list li` rules here and update them
to be item-related.

    /* formerly #todo-list li */
    todo|item {
    }

    /* formerly #todo-list li:last-child */
    todo|item:last-child {
    }

    ...

Note that since we've got the ability to specialize via the outer tag we
can get rid of the rampant classitis and stick to elements and simple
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

We can certainly further quality the button or other sub-component
elements in the previous examples but we don't really need to. The
selectors provided here are sufficient for the current markup and travel
with it automatically.

### todo\_status.css

Rules for `#footer` go here.

    /* formerly #footer */
    todo|status {
    }

### todo\_count.css

Any `#todo-count` rules should go here.

    todo|count {
    }

### todo\_filters.css

Anything formerly qualified via `#filters` would go here.

    todo|filters {
    }

    todo|filters li {
    }

    ...

Other than swapping a less-maintainable ID selector for an element
selector the rules for #filters map over pretty directly since the final
markup content of the tag matches the original markup pretty closely.

### todo\_clear.css

Previous rules for `#clear-completed` go here.

    /* formerly #clear-completed */
    todo|clear {
    }

### All together...

TIBET automatically merges CSS files for the tags you use into the page
for you. In this particular case, since all these tags reside in the
`todo` namespace, it's likely that a namespace-wide CSS file would exist
(or could be built via concatenation and compression into LESS) which
all tags in the todo namespace would defer to. This would allow TIBET to
load the single CSS file for `todo:` as soon as it saw that namespace
in a page.

# JavaScript

With our markup and CSS in place it's time to examine the JavaScript we
need to write to support our application behaviors. It's important to
keep in mind how TIBET handles [Signaling](TIBET-Signaling) and
[Routing](TIBET-Routing) as you move forward.


### Application.js

    // Tie our root tag into the Application responder chain.
    Application.addDelegate('todo:app');


### todo_model.js

    /**
     * Create a new subtype specific to managing JSON-formatted content.
     */
    TP.JSONContent.addSubtype('todo:model');


### todo\_app.js

    'html:section'.addSubtype('todo:app');

    'todo:app'.addTypeMethod('activate', function() {
    });

    /**
     * Each todo:app tag manages a todos list which serves as the model for
     * the embedded controls etc.
     * @type {Array}
     */
    'todo:app'.addInstAttribute('todos');

    /**
     */
    'todo:app'.addTypeConstant('localStorageId', 'todos-tibet');


    /**
     * TIBET signals AppStart when it launches so this is our entry
     * point into the application startup sequence. Screw DOMContentLoaded.
     */
    'todo:app'.addHandler('onAppStart', function(signal) {

this.createModel();

    });


    /**
     * Handle notification of a TodoInput signal. These are sent by the
     * todo:input tag any time the content of the cell is altered.
     * @param {TodoInput} signal The signal instance containing input
     *  data.
     */
    'todo:app'.addHandler('onTodoInput', function(signal) {

!!! TODO !!! Add functionality :)

    });


### todo\_input.js

    'html:header'.addSubtype('todo:input');


### todo\_status.js

    'html:footer'.addSubtype('todo:status');


### todo\_list.js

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

    'todo:list'.addHandler('onCreateItem', function(s) {
    });

    'todo:list'.addHandler('onDeleteItem', function(s) {
    });

    'todo:list'.addHandler('onUpdateItem', function(s) {
    });


    // ---
    // Completion
    // ---

    'todo:list'.addHandler('onMatchTodoState', function(s) {
      this.setItemValues(signal.getOrigin().getValue());
    });

    'todo:list'.addInstMethod('setItemValues', function(flag) {
    });

    // ---
    // Display
    // ---

    'todo:list'.addHandler('onFilterItems', function(s) {
    });



### todo\_item.js

    'html:li'.addSubtype('todo:item');


    'todo:item'.addHandler('onComplete', function(s) {
    });

    'todo:item'.addHandler('onDelete', function(s) {
    });

    'todo:item'.addHandler('onEdit', function(s) {
    });

    'todo:item'.addHandler('onHover', function(s) {
    });


### todo\_count.js


    // Pluralize (0 items, 1 item, 2 items)


### todo\_filters.js


Implement routes for:

- \#/          all - default
- \#/active    
- \#/completed  

Also support #!/ as a prefix


## Summary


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


### No todos

_When there are no todos, `#main` and `#footer` should be hidden._

    <section id="main" bind:id="no-todos">
    <footer id="footer" bind:id="no-todos">

    <bind:info id="no-todos" in="`todos.size?` value="pclass:relevant" />

In the code above we share a bind:info element which accesses todos.size
to determine if there are todos. The result of size? (true if non-zero)
is placed on the #main and #footer elements in the pclass:relevant
attribute. Default CSS for pclass:relevant will show/hide as needed.

### New todo

_New todos are entered in the input at the top of the app. Pressing Enter
creates the todo, appends it to the todo list and clears the input. Make
sure to `.trim()` the input and then check that it's not empty before
creating a new todo._

    <input id="new-todo" placeholder="What needs to be done?" autofocus
        on:change="CreateTodo" ui:format="$_.trim()" />

Two additions to the input tag are made. The on:change attribute
triggers a CreateTodo signal which supports the Enter operation. The
ui:format attribute associates an input formatter with the field which
trims the value of $\_ (TIBET's handle to the current input).


    // Create a smart todos list tag.
    'html:ul'.addSubtype('demo:todos');
    'demo:todos'.addTypeMethod('onCreateTodo', function(s) {
    });

    // Create a smart todo item tag.
    'html:li'.addSubtype('demo:todo');
    'demo:todo'.addMethod('render', function(n) {
        // li, div, input, label, button....
    });

    // This lets default $SCOPE find 'todos' without extra bind:scope.
    Application.addTypeAttribute('todos', []);

    // Be ready for input of new todo items.
    Application.addHandler('onCreateTodo', function(s) {

        // clear the input field. the signal's origin should be the
        // input field, wrapped for easy messaging.
        s.getOrigin().clear();

        // create a new todo item from the signal value (title). This 
        // should cause a change notification which triggers the list to
        // update with the new item.
        this.get('todos').add('demo:todo'.construct(s.getValue()));
    });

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




