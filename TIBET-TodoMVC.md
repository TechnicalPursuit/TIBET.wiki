[TodoMVC](http://todomvc.com) is a web Todo application specification
whose solutions can be used to compare JavaScript frameworks. Solutions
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

# TODO: Add sample content for TIBETTodo manifest here.




### Code

_Please try to keep the HTML as close to the template as possible._

_...snipped..._

    TIBET's value proposition centers around using semantic markup tied to
    underlying types. As a result we've chosen to replace the default HTML
    template with what we believe is cleaner, more maintainable markup
    which embodies how a typical TIBET solution would be constructed.

Here's the TIBET version:

    <html leng="en">
      <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <title>TIBET TodoMVC</title>
      </head>
      <body>
        <!-- Here's the app, CSS for this tag auto-inserts via TIBET -->
        <todo:app/>
      </body>
    </html>

## Functionality

We consider this to be the "non-negotiable" part of the TodoMVC spec.

Below is the top-level code which implements the application tag and
associated elements. The specific functionality requirement
additions to this baseline are covered in their individual sections.

todo\_app.js

    Application.addSubtype('todo:app');
    
todo\_app.xml

    <section t:tag={{@@typename}}>
      <todo:header title="todos"/>
      <todo:content/>
      <todo:footer/>
    <section>

todo\_header.js

    'html:header'.addSubtype('todo:header');

todo\_header.xml

    <header t:tag="{{@@typename}}"/>
      <h1>{{@title}}</h1>
      <input placeholder="What needs to be done?" autofocus
        on:change="CreateItem" />
    </header>

todo\_content.js


todo\_content.xml


todo\_footer.js
    ...

todo\_footer.xml
    ...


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

_Routing is required for all frameworks. Use the built-in capabilities if
supported, otherwise use the  [Flatiron
Director](https://github.com/flatiron/director) routing library located
in the `/assets` folder. The following routes should be implemented:
`#/` (all - default), `#/active` and `#/completed` (`#!/` is also
allowed). When the route changes the todo list should be filtered on a
model level and the `selected` class on the filter links should be
toggled. When an item is updated while in a filtered state, it should be
updated accordingly. E.g. if the filter is `Active` and the item is
checked, it should be hidden. Make sure the active filter is persisted
on reload._




