## Introduction

Data binding is the common term used to describe mapping fields in a model to
various aspects of a user interface.

In TIBET data binding is primarily syntactic sugar for a common set of Change
notifications, specifically notifications between a controller and a view or a
model. If you're not familiar with Change notification as described in [TIBET
Signaling](TIBET-Signaling) you should take a few minutes to read over that
document before proceeding.

Everything you can do via binding syntax can be done using signaling. However,
TIBET's binding sugars:

- eliminate boilerplate Change notification handlers
- support one-way and two-way observation and update
- integrate with TIBET Shell for formatting and validation

Before we dive into data binding proper, let's quickly review how you can use
TIBET's signaling infrastructure to provide MVC behavior via automatic binding.

## Auto-binding

As TIBET's signaling discussion outlines, changes to the UI are automatically
conveyed to responder chain objects including tags, URI controllers, and
Application controllers. This process inherently allows a model's data to be
updated in response to user actions provided you handle those actions in either
your tags, URI controllers, or Application controller.

Likewise, changes in model objects always utilize the current Application and
URI controllers in the responder chain. As a result you can always put Change
handler logic on any of the controllers which are in force to update your views.

### Auto-Binding (View to Controller)

Here's a simple example of observing a change notification from an input field
and updating a currentEmployee model object with the new value from the field.
We use the `on:change` attribute to trigger the `LnameChange` signal when the
field value changes:

```xhtml
<input type="text" id="lname" on:change="LnameChange"/>
```

We implement `onLnameChange` in our Application controller to handle the signal:

```js
//  This assumes that 'APP.TestApp' has been created as a subtype of
//  'TP.core.Application'
APP.TestApp.defineHandler('onLnameChange', function(signal) {
    var value = signal.getValue();
    var model = TP.uc('urn:tibet:currentEmployee');
    model.set('lname', value);
});
```

Note that we didn't need to use any kind of binding syntax in the UI. We did
remap the signal name to make it more semantic and easier to create a unique
handler for, but that's all. The connection itself is completely automatic.

### Auto-Binding (Model to Controller)

Assuming we have a model with an ID of CurrentEmployee, if we change the model
using any mutator such as `set('salary')`, `setSalary()`, etc. a `Change` signal 
will be triggered. Since the Application and URI controllers are in every signal
responder chain we can implement a handler to reflect these changes in the UI:

```js
//  This assumes that 'APP.TestApp' has been created as a subtype of
//  'TP.core.Application'
APP.TestApp.defineHandler('onLnameChangeOfCurrentEmployee', function(signal) {
    var value = signal.getValue();
    //  TP.sys.uidoc() gives us the document of the current UI 'canvas' and
    //  this call returns a TIBET 'wrapper' around the element
    var field = TP.sys.uidoc().getElementById('lname');
    field.set('value', value); 
});
```

For this example we didn't need to edit the UI or do anything special to the
model object. We just implement the proper handler and the connection is made
automatically by the signaling infrastructure when the model signals `Change`.

### Auto-binding (Bi-Directional)

Our first example used a handler name of `onLnameChange`. It turns out that
depending on configuration that handler could be called from both the UI and the
model. Both signal `LnameChange` so our first handler could be bi-directional,
eliminating the need for the second handler:

```js
//  This assumes that 'APP.TestApp' has been created as a subtype of
//  'TP.core.Application'
APP.TestApp.defineHandler('onLnameChange', function(signal) {
    var value = signal.getValue();
    //  TP.sys.uidoc() gives us the document of the current UI 'canvas' and
    //  this call returns a TIBET 'wrapper' around the element
    var field = TP.sys.uidoc().getElementById('lname');
    var model = TP.uc('currentEmployee');
    
    // Pass false as the final parameter, turning off notifications.
    model.set('lname', value, false);
    field.set('value', value, false); 
});
```

Here we've implemented a handler which automatically updates both the model and
the UI any time a change to `lname` occurs, regardless of its source.

TIBET's change notification machinery won't signal unless a true change takes
place so we don't have to worry about recursive notification. Even so, we
can keep things more efficient by passing false to the `set()` calls to skip
notification checks.

## Simple Binding 

If you look at the code in the previous examples you start to see a common
pattern of getting a value, getting an object, and setting one of the object's
properties to that value. This pattern is so common that it's more maintainable
in many cases to use data binding syntax as sugar to replace all of that
boilerplate code.

In TIBET the characters used to signal an expression to be processed is a
variation on TIBET's templating syntax. In templates, double braces (`'{{'` and
`'}}'`) are used to denote a place for live data in the surrounding static
content. In data binding, we simply use triple braces on each side - `'{{{'`
and `'}}}'`.

Expressions processed by the binding subsystem are [TIBET Shell]
(The-TIBET-Shell) expressions, which means you have a fair amount of flexibility
in specifying your data sources. One common approach is to use TIBET URIs inside
of a `bind:scope` attribute to refer to the data to be processed by your
expressions. Here is an example URN that holds a piece of TIBET data:

```xhtml
<input type="text" bind:scope="urn:tibet:currentEmployee" value="{{{lname}}}"/>
```

You can also place the data path syntax for a binding outside of an element to
set the text content of the element:

```xhtml
<span bind:scope="urn:tibet:currentEmployee">{{{lname}}}</span>
```

In this latter case we've effectively created a read-only bind since there's no
means by which the user can edit the span's content. Nevertheless, if the value
of `lname` were to change the span content would be updated.

As you can imagine, you should bind scalar controls to scalar data sources and
collection-oriented controls to collections. The typical bind for an `<input/>`
field should be to a scalar source while the typical bind for a `<select/>`
option set should be to a collection source.

TIBET's built-in tag types will automatically process their data sources in the
appropriate fashion without the need for special repeat syntax, provided you
bind them to the right source data type.

### Access Paths and XPointers

It should be noted that the data in the example above is accessible via the
XPath/XPointer expression: `urn:tibet:currentEmployee#jpath(lname)`

You may be unfamiliar with this syntax, so a short explanation is in order. To
reference data in URIs, TIBET uses the W3C standard 'XPointer' syntax. This
allows for a simple and extensible syntax to refer to data ***within*** a
resource at the end of a URI.

If you've done HTML development in the past, you are probably familiar with a
link to an anchor being formed like this:

```xhtml
http://www.foo.com/index.html#bar
```

This will link to an anchor element within the `index.html` document with an
`id` of `bar`:

```xhtml
<a id="bar">Some useful stuff here</a>
```

XPointer syntax is an enhancement to this. In addition to supporting this
syntax (what XPointer calls a 'barename' - although in XPointer, barenames can
point to any element with that `id`, not just an anchor element), it also allows
you to put queries at the end of a URL, inside of what XPointer calls a
'scheme'. Here's an XPointer URL that queries the URI's resource - an XML
document - for all of its elements.

```xhtml
//  An alternative scheme for 'xpath1' here would be 'xpointer'
http://www.foo.com/data.xml#xpath1(//*)
```

An alternative to this to reference JSON data would be:

```xhtml
http://www.foo.com/rest/endpoint#jpath(data.results)
```

Here you see usage of TIBET's `#jpath(...)` XPointer scheme. This is a
TIBET-supported scheme that allows you to query JavaScript data using the
popular 'JSONPath' JSON querying language. We'll see more examples of this
below.

By supporting XPointer syntax TIBET allows clean, durable and
standards-compliant access to either local or remote data across the system.

For more information on access paths, see
[TIBET Access Paths](TIBET-Access-Paths).

#### URN shorthand

Because 'TIBET URNs' (i.e. URNs formed by `urn:tibet:`) are so common, TIBET
allows a shorthand form to be used - `urn::`. This means that the
`urn:tibet:currentEmployee` syntax that you see above can be shortened to
`urn::currentEmployee`. The remaining examples in this document will use this
shortened form.

For more information on URIs, including URNs and 'virtual' URIs, see
[TIBET URIs](TIBET-URIs).

## Binding Scopes

A binding scope is a resolution context for relative data path expressions on an
element or its descendants. That resolution context can be determined either by
using a URI or by using a TIBET type. Let's look at both forms.

#### Via TIBET URIs

In the form below we use TIBET's `bind:scope` attribute to reference our
previous `currentEmployee` URN. Within the form we can then use simple property
names to access individual fields without having to use `bind:io` or a similar
attribute on each one (see below for more information on `bind:io` and attendant
attributes):

```xhtml
<form bind:scope="urn::currentEmployee">
    <input type="text" value="{{{fname}}}"/>
    <input type="text" value="{{{lname}}}"/>
    <input type="text" value="{{{phone}}}"/>
    <input type="text" value="{{{dob}}}"/>
    <input type="text" value="{{{salary}}}"/>
</form>
```

You can nest scopes to any degree, the only caveat is that each relative path
segment must make sense as input to a series of `.get()` calls. In the previous
example the `fname` bind is equivalent to
`TP.uc('urn::currentEmployee').get('fname')` (the `TP.uc()` call creates and
uniques instances of TIBET URIs).

Note here that, unlike the previous simple example, there is no `#jpath(...)`
scheme indicator anywhere to be found. This is because it is simply not needed.
The URI has already been formed in the outer scope and, as long as the `get()`
chain can be computed by traversal, the scheme isn't relevant.

Let's look at a more complex example involving nested scopes:

```xhtml
<body bind:scope="urn::currentData">
    <span bind:scope="employee">
        <header>
            <h1>{{{fname}}} {{{lname}}}</h1>
        </header>

        <form>
            <input type="text" value="{{{fname}}}"/>
            <input type="text" value="{{{lname}}}"/>
            <input type="text" value="{{{phone}}}"/>
            <input type="text" value="{{{dob}}}"/>
            <input type="text" value="{{{salary}}}"/>
        </form>
    </span>

    <footer>...</footer>

</body>
```

Note that if you were to 'flatten' one of these expressions (say, the one
referring to the first name) into a standalone URL, you would see the following:

```
urn::currentData#jpath(employee.fname)
```

#### Via TIBET types

In addition to their role in signal responder chains your Application and URI
controllers also serve as implicit binding scopes. In other words binds can
automatically rely on these controllers to provide their data. If you're
unfamiliar with TIBET responder chains, read more about them:
[TIBET-Signaling](TIBET-Signaling).

Let's repeat our last scoping example, this time using a TIBET
`TP.core.URIController` subtype to determine the data source object:

```xhtml
<body bind:scope="EmployeeController">
    <span bind:scope="currentEmployee">
        <header>
            <h1>{{{fname}}} {{{lname}}}</h1>
        </header>

        <form>
            <input type="text" value="{{{fname}}}"/>
            <input type="text" value="{{{lname}}}"/>
            <input type="text" value="{{{phone}}}"/>
            <input type="text" value="{{{dob}}}"/>
            <input type="text" value="{{{salary}}}"/>
        </form>
    </span>

    <footer>...</footer>

</body>
```

Here we've replaced our absolute URN with a reference to an `EmployeeController`
type (on a `bind:scope` attribute on the `<body>` element) and a
`currentEmployee` aspect (on a `<span>` element containing a `bind:scope`
attribute) to create a nested bind structure.

The following code implements what is needed to support the updated markup:

```js
//  This assumes that 'APP.EmployeeController' has been created as a subtype of
//  'TP.core.Controller'
APP.EmployeeController.Type.defineMethod('getCurrentEmployee', function() {
    TP.uc('urn::currentEmployee'));
});
```

Implementing `getCurrentEmployee` allows a binding expression of
`EmployeeController.get('currentEmployee')` to succeed. The object
returned can then be accessed via `get()` to acquire individual field data as
part of a `get()` chain.

#### Automatic Scoping by binding with Types

We could have implemented our previous page without an `EmployeeController`:

```xhtml
<body>
    <span bind:scope="currentEmployee">
        <header>
            <h1>{{{fname}}} {{{lname}}}</h1>
        </header>

        <form>
            <input type="text" value="{{{fname}}}"/>
            <input type="text" value="{{{lname}}}"/>
            <input type="text" value="{{{phone}}}"/>
            <input type="text" value="{{{dob}}}"/>
            <input type="text" value="{{{salary}}}"/>
        </form>
    </span>

    <footer>...</footer>

</body>
```

As long as we implement the following code our binds work as expected:

```js
//  This assumes that 'APP.TestApp' has been created as a subtype of
//  'TP.core.Application'
APP.TestApp.Type.defineAttribute('currentEmployee', 
    TP.uc('urn::currentEmployee'));

APP.TestApp.defineHandler('getCurrentEmployee', function(signal) {
    //  Note how we use $get() here to avoid recursion - get('currentEmployee')
    //  will call us back
    return this.$get('currentEmployee');
});
```

Why does this work? Because Application and URI are part of every binding scope,
just as they are part of every signal responder chain. TIBET will automatically
check Application and URI-routed controllers to resolve binding expressions.

Keep in mind that automatic scopes are only leveraged when the binding
expression is a relative expression. When the binding expression refers to the
'top-level' object (i.e. *start*ing an expression with '//' for XPath or '..'
for JSONPath) the top-level scope is specified in the path and the scoping chain
is ignored for that expression:

```xhtml
<body>
    <span bind:scope="currentEmployee">
        <header>
            <!-- These pay attention to the bind scope as established by the 'bind:scope' attribute -->
            <h1>{{{fname}}} {{{lname}}}</h1>
        </header>

        <form>
            <!-- This does NOT pay attention to the bind scope - '$' denotes a top-level reference in JSONPath -->
            <span>There are: {{{$employeecount}}} employees.</span>

            <!-- These pay attention to the bind scope -->
            <input type="text" value="{{{fname}}}"/>
            <input type="text" value="{{{lname}}}"/>
            <input type="text" value="{{{phone}}}"/>
            <input type="text" value="{{{dob}}}"/>
            <input type="text" value="{{{salary}}}"/>
        </form>
    </span>

    <footer>...</footer>

</body>
```

## Repeating Binds

Our discussion so far has focused on detail fields in a master/detail scenario.
What about the master portion? How do we go about generating a set of repeating
elements from a data model? The answer is you use the `bind:repeat` attribute.

Below we've got a simple table with default header values and a single `<tr>`
which contains a set of `<td>` elements, one per column. The row element also
includes a `bind:repeat` attribute referencing `employees` as a model object.

```xhtml
<table>
    <thead>
        <tr>
            <th>Lastname</th>
            <th>Firstname</th>
            <th>Phone</th>
            <th>Date Of Birth</th>
            <th>Salary</th>
        </tr>
    </thead>

    <tbody>
        <tr bind:repeat="employees">
            <td><input type="text" value="{{{fname}}}"/></td>
            <td><input type="text" value="{{{lname}}}"/></td>
            <td><input type="text" value="{{{phone}}}"/></td>
            <td><input type="text" value="{{{dob}}}"/></td>
            <td><input type="text" value="{{{salary}}}"/></td>
        </tr>
    </tbody>
</table>
```

In this example TIBET will locate the `employees` object and iterate across it.
For each iteration the entire row and its descendent elements will be cloned to
produce a new row for each item in the employee collection.

Remember how we said earlier that TIBET binding expressions are really just
TIBET Shell expressions? Well, you can think of the repeating portion of the
above markup rewritten as:

```xhtml
        <tr bind:repeat="employees">
            <!-- Note that we could have used '$INPUT' here instead of '$_' -->
            <td><input type="text" value="{{{$_.fname}}}"/></td>
            <td><input type="text" value="{{{$_.lname}}}"/></td>
            <td><input type="text" value="{{{$_.phone}}}"/></td>
            <td><input type="text" value="{{{$_.dob}}}"/></td>
            <td><input type="text" value="{{{$_.salary}}}"/></td>
        </tr>
```

As TIBET iterates in response to the `bind:repeat` attribute value it places the
current item from the model into the TIBET shell variable `$_`. We reference
this variable to access the individual slots we need for each `<td>` element.
This can be omitted in simple `bind:repeat`s like this, but officially this is
what is happening.

You can use `bind:repeat` to perform simplified range iteration using TIBET's
JSONPath range/slice syntax for JSON (a similar syntax is available in XPath for
XML data). Let's say we only want the first ten employee records:

```xhtml
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'employees' -->
<tr bind:repeat="employees[1:10]">
  ...
</tr>
```

When you have a fixed range for your iteration you can use this [n:m] syntax to
avoid an extra bind.

TIBET's access path range/slice syntax also allows you to iterate in steps as
needed. Here we're iterating across odd indices from 1 through 10
(1, 3, 5, 7, 9):

```
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'employees' -->
<tr bind:repeat="employees[1:10:2]">
  ...
</tr>
```

Again, because we are using the TIBET Shell for these expressions, note that
when using `bind:repeat` the shell variable `$SCOPE` for your templated content
will be taken from whatever `bind:scope` is in context.

For more information on TIBET's access path capabilities, including range/slice
syntax, see [TIBET Access Paths](TIBET-Access-Paths).

## Nested Binds

Binds can be nested. In the example below we have a table displaying address
information nested within a larger table displaying employee records. (All
discussions of whether lists or other HTML would be more semantic aside). In the
nested table we reference `address` (or `$_.address` if you prefer) as a bind
scope and subsequently access each field from that scope to display the nested
table information.

```xhtml
<table>

    <thead>
        <tr>
            <th>Lastname</th>
            <th>Firstname</th>
            <th>Phone</th>
            <th>Date Of Birth</th>
            <th>Address</th>
        </tr>
    </thead>

    <tbody>
        <tr bind:repeat="employees">

            <td><input type="text" value="{{{fname}}}"/></td>
            <td><input type="text" value="{{{lname}}}"/></td>
            <td><input type="text" value="{{{phone}}}"/></td>
            <td><input type="text" value="{{{dob}}}"/></td>
            <td>
                <table>
                    <thead>
                        <tr>
                            <th>Street</th>
                            <th>City</th>
                            <th>State</th>
                            <th>Zip</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr bind:scope="address">
                            <td><input type="text" value="{{{street}}}"/></td>
                            <td><input type="text" value="{{{city}}}"/></td>
                            <td><input type="text" value="{{{state}}}"/></td>
                            <td><input type="text" value="{{{zip}}}"/></td>
                        </tr>
                    </tbody>
                </table>

            </td>
        </tr>
    </tbody>

</table>
```

Note that you're working with nested repeats TIBET will automatically update the
`$_`, `$INDEX` and other shell variables within each nested scope to ensure
that the appropriate variable resolution occurs for each iteration context.

## Conditional Binds

Sometimes it is necessary to include or exclude a portion of markup based on the
value of an expression. To do this, you use the `bind:if` attribute.

Below we've got a simple form only a portion of which should be included based
on whether or not the user is a U.S. citizen. Note that the checkbox can be
toggled interactively, changing the model value which causes the `bind:if`'s
value to change.

```xhtml
    <span bind:scope="currentEmployee">
        <form>
            <input type="text" value="{{{fname}}}"/>
            <input type="text" value="{{{lname}}}"/>
            <input type="text" value="{{{phone}}}"/>
            <input type="text" value="{{{dob}}}"/>
            <input type="text" value="{{{salary}}}"/>
            <!-- Read below about the 'exist:' namespace -->
            <input type="checkbox" exist:checked="{{{isUSCitizen}}}"/>
            <span bind:if="{{{isUSCitizen}}}">
                <input type="text" value="{{{SSNNumber}}}"/>
            </span>
        </form>
    </span>
```

## CRUD Support

When dealing with the master portion of a master/detail application one of the
central questions is how to support the various CRUD methods (Create, Retrieve,
Update, Delete) which allow modifying the collection?

TIBET is set up to expect a certain set of signals specific to item manipulation
within a collection. By ensuring that you trigger these signals and targeting
them at the proper model containers you can easily process CRUD updates for your
model objects.

### Create

Creating a new record and ensuring it is properly added to the model is the
first requirement for CRUD support. The tricky part of Create is that there are
so many alternatives for the UI control which might trigger it.

Whether it's an input field triggering Create on Change, an empty table row that
triggers Create on Focus, or an Add button which triggers Create on Activate,
our task is the same: bind activation of a control to the 'create item'
operation of a model.

```xhtml
<input type="text" on:change="CreateItem" bind:scope="employees"/>
```

In the example shown above we configure the input field such that any time its
value changes it triggers a `CreateItem` signal containing an optional payload
with data to initialize a new employee record.

To ensure our `CreateItem` signal targets the right model we name the model in
a `bind:scope` attribute. This step is critical to ensure our CreateItem signal
reaches its intended target. We'll discuss model targeting in depth a bit later.

`CreateItem` signals can include payload data describing the position for the
new item and whether it should be placed before or after that insertion point in
addition to field data for the new record.

!!! TODO: Need an example of that here !!!

##### Clone (Create from Existing)

A common operation in many tabular data sets is the creation of a new item using
an existing item as a template. TIBET supports this through special payload
parameters on the CreateItem signal.

If you provide a reference to an existing item as the template property of
your CreateItem signal TIBET will clone that item to create the new item. If
your signal also includes field data that field data will overlay the template
values.

!!! TODO: Example here !!!

### Retrieve (aka Read)

Retrieve operations are what most binds do by default. In our examples thus far
we've identified a model and the resulting record(s) are read and processed by
whatever logic our tags and attributes imply. 

Retrieve expressions are processed by TIBET as access paths, paths which
essentially define a sequence of `get()` calls. The `get()` calls are rooted at
`$SCOPE`, a variable maintained by TIBET and adjusted to reference the current
binding scope.

While they're usually triggered implicitly, retrieve operations can also be
triggered using a `RetrieveItem` signal containing the record identifier being
requested (or an access path). If you want an entire collection you can use a
record identifier of `*`.

!!! TODO: Example here !!!

### Update

Update operations require existing record identifier(s) and a new set of values.
In most cases these values are implied directly from the binding context and no
additional effort is required on your part.

In a repeating context TIBET uses the shell variable `$SELECTION` to determine
the record identifiers to be updated. Since model data is dynamic and the
various elements may be reordered these ID computations are typically done on
the fly.

```xhtml
<tr bind:repeat="employees">
    <td><input type="text" value="{{{$_.fname}}}"/></td>
    <td><input type="text" value="{{{$_.lname}}}"/></td>
    <td><input type="text" value="{{{$_.phone}}}"/></td>
    <td><input type="text" value="{{{$_.dob}}}"/></td>
    <td><input type="text" value="{{{$_.salary}}}"/></td>
</tr>
```

In a non-repeating context the current item's bind implicitly defines the
target:

```xhtml
<form bind:scope="currentEmployee">
    <input type="text" value="{{{fname}}}"/>
    <input type="text" value="{{{lname}}}"/>
    <input type="text" value="{{{phone}}}"/>
    <input type="text" value="{{{dob}}}"/>
    <input type="text" value="{{{salary}}}"/>
</form>
```

As with Retrieve, you can directly trigger an item update on a model using an
`UpdateItem` signal. If you provide a set of record IDs then the update values
are applied to all the records identified. Use `*` to update all records.

!!! TODO: Example here !!!

### Delete

Delete is similar to update in that an existing record identifier is required,
however no payload is necessary since no data is being altered. A `DeleteItem`
signal is all that's needed.

```xhtml
<button on:activate="DeleteItem" bind:scope="employees">Delete Item</button>
```

This example shows a Delete button which will remove the current `$SELECTION` (a
list of selected items) from our model. Note that the `$SELECTION` variable
reference is implicit. When a `DeleteItem` signal is triggered the record
specifier defaults to `$SELECTION`. You can target individual items using any
value which specifies the records to delete. Use `'*'` to delete all records.

!!! TODO: Example here !!!

### CRUD Handlers

To support CRUD signal processing it's important that your model objects
implement one or more of:

```js
onCreateItem
onRetrieveItem
onUpdateItem
onDeleteItem
```

TIBET includes Content types which can wrap JSON and/or XML data to provide
support for the various `*Item` signals used for CRUD operations. This allows
you to quickly wrap raw JSON or XML and use it to drive your UI.

The Content hierarchy not only includes support for CRUD methods but support for
associating a schema (either XML Schema or JSON Schema) with the content being
managed. This allows you to create smart data with a minimum of code. See the
[Defining a content object with a schema] section for more information.

### Model Targeting

The CRUD signals we've just discussed have to target a model to be effective. In
other words, the model has to be part of the responder chain computed for the
various `*Item` signals so that its handler methods will be invoked properly.

To target a specific model we need to ensure that we tell TIBET that it belongs
in the responder chain. The simplest way to do that is by adding a `bind:scope`
attribute to the element in question:

```xhtml
<input type="text" on:change="CreateItem" bind:scope="employees"/>
```

Here we've added the `bind:scope` attribute to our new item input field. Now
when the `CreateItem` signal is fired TIBET will include whatever object is
returned by `$SCOPE.get('employees')` on the front of the responder chain.

Why does `bind:scope` affect your responder chain? In this case the answer is
because we're talking about CRUD `*Item` signals. Recall that TIBET uses both
the signal ***origin*** and signal ***type*** to determine responder and
dispatch policies. The CRUD signals point to a responder policy which relies on
binding scopes rather than other objects to define its responder chain.

### Scoped Variables

The `$_` variable is unique in that the data it points to shifts slightly
depending on whether we're iterating or not. In a non-iterating context (which
is, most of the time) `$_` is an alias for `$INPUT`, a TIBET Shell variable
which is always set to the current input data. However, any time the shell is
iterating, `$INDEX` (`$#`) holds the current index of the iteration, `$_`
redirects to `$ITEM` (the current value of `$INPUT[$INDEX]`) and `$INPUT`
refers to the overall collection.

TIBET also maintains variables for `$FOCUS` (`$@`), and `$SELECTION` (`$*`)
which allow you to access the currently focused item(s), and the currently
selected item(s) respectively.

A special variable, `$SCOPE`, is maintained by the shell which contains the
current binding scope for variable resolution.

So:

```
Variable        Non-Iterating Context           Iterating Context

$INPUT          The current input data          The current collection
$_              Alias for $INPUT                Alias for $ITEM
$INDEX          N/A                             The current numeric index
$#              N/A                             Alias for $INDEX
$ITEM           N/A                             The current item at numeric index
$FOCUS          The currently focused item      The currently focused item
$@              Alias for $FOCUS                Alias for $FOCUS
$SELECTION      The currently selected item     The currently selected item
$*              Alias for $SELECTION            Alias for $SELECTION
```

The [TIBET Shell](The-TIBET-Shell) documentation contains more information on
shell variables and syntax.

## Binds Impact The Responder Chain

As implied by our discussion of the `bind:scope` attribute, binding attributes
can alter the responder chain. 

In the absence of binding attributes only your Application and URI controller
objects are in the responder chain for `Change` or `*Item` signals. If you think
about it that makes sense since a `Change` signal from an object outside the DOM
can't easily be mapped to any particular UI control. As a result TIBET defaults
the responder chain to the objects it's sure of, Application and URI.

By adding binding attributes you're telling TIBET which parts of the UI need to
be in the responder chain for `Change` signals.

When a `Change` signal happens any elements with binding references which are
currently visible will be pushed into the responder chain. As a result the
`Change` signal is ultimately delivered to the types in question for handling.
The mix of types includes each tag type for any elements in the chain as well as
any controller types which may be referenced in `bind:scope` declarations.

The nice thing about dispatching the Change signal to the various tag types is
that, regardless of how complex a particular widget might be, the tag type is
always the smartest component regarding the proper response to state changes.

There's a lot to consider when updating a UI control or a model that goes beyond
simply setting or getting a value property. TIBET's tags-are-types approach lets
each tag manage its requirements in a comprehensive yet encapsulated fashion.

## Binding Variations

In our examples so far we've leveraged two variations of binding syntax without
really defining what your options are. It turns out binds can be expressed in
one of three forms:

* bind attributes
* embedded binds
* binding elements

### Bind Attributes

A large number of binds relate to the `'value'` property of an element or tag.
When that's the case you can use simple attributes in the `bind:` namespace to
define how you want the element's value to be bound.

All types in TIBET that represent DOM Nodes will respond appropriately to
`.set('value', ...)` and `.get('value', ...)`. For some Node types, such as Text
and Comment nodes, the text value of the Node will be set. For Attribute nodes,
the value of the Attribute will be set.

For Element nodes, you can think of the `value` property as being aliased to the
`content` property of the Element. Therefore, calling `.set('value', ...)` on
the Element will set its `content`.

Note that this behavior is overridden for many HTML form elements, such as
`<input/>` fields, `<textarea/>` and `<select/>` elements. Calling
`.set('value', ...)` on them will cause them to set their `'value'` property.

For these form elements, a good example to see the difference between `value`
and `content` is to consider the HTML `<select>` element. Calling
`.set('value', ...)` on an `<select>` will select the appropriate matching
option out of the possible `<option>` elements of the `<select>`. Therefore, to
set the content of a `<select>`, you need to use `set('content', ...)`.

In any case, if you bind to the `'value'` property most elements will simply do
the right thing (i.e. the thing you would expect).

There are three forms of value binding attribute, one for each type of bind.

##### Two-Way Binds

A two-way bind to the element's value uses the `bind:io` attribute:

```xhtml
<!-- Two-way binding using 'bind:io' -->
<!-- This assumes we're binding the 'value' property of the element, as per the discussion above -->
<input type="text" bind:io="urn::currentEmployee#jpath(lname)"/>
```

With this syntax you can quickly do common binds for form elements where the
primary goal is to manipulate their value or content in and out of the model.

##### Read-Only Binds

A read-only bind, i.e. a bind which reads but does not update the model, can be
accomplished using the `bind:in` attribute:

```xhtml
<!-- One-way binding - read only using 'bind:in' -->
<!-- This assumes we're binding the 'value' property of the element, as per the discussion above -->
<span bind:in="urn::currentEmployee#jpath(lname)"/>
```

Here we've set up a read-only binding which ensures that if the
`currentEmployee.lname` value changes, the span updates. This is slightly
more efficient than using the `bind:io` attribute since only one set of
observations/handlers is configured.

##### Write-Only Binds

You might wonder what a write-only bind would be good for. It turns out they're
useful for controls which need to trigger activity on the model without setting 
a value. Examples include add or delete buttons related to CRUD operations:

```xhtml
<!-- One-way binding - write only using 'bind:out' -->
<button id="add-item" bind:out="urn::employees">Add Item</button>
```

The `bind:out` attribute defines a target for the bind but doesn't set up any
observations since the control itself isn't actually reflecting any data from
the model (i.e. there's no implied `RetrieveItem` signal here). The binding
attribute is being used in this case purely to ensure that our model is on the
responder chain for the signals triggered by this button.

### Multi-value Binds

At the beginning of this document, we saw a simplified form of 'embedded
binding' syntax. Let's take a deeper look at its full capabilities.

As we mentioned above, by default the attribute impacted by `bind:*`
attributes is the `value` attribute of the element. But binds can target other
attributes. To do so you have to embed the binding syntax within the target
attribute in question.

For example, if we want to update the class attribute of an element using a
bind we'd need to use something like this:

```xhtml
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'messageClass' and 'message' -->

<!-- One-way bindings up into both the span's 'class' and it's 'value' (i.e. content) -->
<span bind:in="@class: messageClass ; value: message"></span>
```

In the example above our `<span>` is holding a message. It might be a warning,
an error, or a status message. The content (i.e. value) of the message is bound
to the `'message'` aspect of `$SCOPE` and the class attribute is bound to the
`'messageClass'` aspect of `$SCOPE`.

The `bind:in=` prefix in our example tells TIBET these are read-only bindings so
it's not necessary to wire up any change handlers from the UI back to the model.

Depending on the tag and the attribute being bound, `bind:in` and `bind:io` can
often be inferred and left off:

```xhtml
<!-- These assume an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'messageClass' and 'message' -->

<!-- On many occasions, 'bind:in' can be omitted and the expression placed
directly on the attribute or inline -->
<span class="{{{messageClass}}}">{{{message}}}</span>

<!-- As can 'bind:io' -->
<input type="text" value="{{{message}}}"/>
```

This is the simplified syntax we've seen before.

You can embed any `bind:*` prefix content using this approach and use it on any
attribute whose value you want to affect.

### Binding Elements

Another alternate way to specify a bind is to use a separate `<bind:info/>`
element linked to the target element through a `bind:id` attribute:

```xhtml
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'messageClass' and 'message' -->

<!-- Another way to bind to 'messageClass' and use it to set the value of the 'class' attributes of the linked elements. Note the usage of 'value="@class" here - we're binding the 'value' of 'message' to the 'class' attribute of the target element. -->
<bind:info id="message-bind" in="messageClass" value="@class"/>
...
<span bind:id="message-bind">{{{message}}}</span>
<button bind:id="message-bind">Dismiss</button>
```

Above we've recast our message example to use an external bind element to handle
setting the class attribute of our `<span>`. We've also reused the bind to
update a `Dismiss` button. Using a shared `<bind:info/>` element ensures the two
controls use synchronized CSS.

Note how the content of the span is still bound separately to the `message`
aspect of `$SCOPE` via an embedded bind. This shows could multiple binds can
drive different aspects of a single piece of UI.

For a full discussion of `bind:info` elements see the tag type documentation.

### Existence Binds

There's one special case that can't easily be handled using the syntax we've
shown so far.

HTML and HTML5 include some attributes whose mere existence affects your UI.
Examples are `checked`, `disabled`, `readonly`, and `required`. For these
attributes their mere existence causes them to have a value of `true` regardless
of their actual content. For example, setting `disabled="false"` still results
in the browser treating disabled as 'true'.

There are a couple of ways of dealing with these attributes, all of which
require that you externalize the binding specification since you can't use the
attribute itself.

##### exist: attributes

The simplest way to manage existence attributes is to use their `exist:`
variants. The `exist:` namespace provides attributes which map to the existence
attributes. So we can update a checkbox's checked state as follows:

```xhtml
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'isUSCitizen' -->
<input type="checkbox" exist:checked="{{{isUSCitizen}}}"/>
```

In the example above we've used the `exist:checked` attribute to create a
bind-driven `checked` attribute for our checkbox. You can do the same for all
the existence attributes.

External binding elements also offer a solution for existence attributes:

```xhtml
<!-- This assumes an element with a 'bind:scope' or some other scoping attribute above use that can resolve 'ssnRequired' -->
<bind:info id="ssn-bind" in="ssnRequired" exist="@required"/>
...
<input type="text" bind:id="ssn-bind" id="ssn-field"/>
```

In this case we've externalized the binding data for an existence attribute we
want to manage based on the value of a bind expression. Using the `exist`
attribute rather than the `value` attribute we control whether the `required`
attribute exists, not its value.

## Accessing tag values and methods

Sometimes you want to access data on the tag itself. We've seen how the binding
syntax allows various attributes to be bound to values in the data model. What
about if we would like to access the tag itself and use it's data in our data
expressions?

To do this in TIBET's data binding system, we use `&` expressions. We can use
these expression in either TIBET-enhanced JSONPath or XPath data expressions.
You can think of the '&' character as a reference to the tag itself.

#### Tag aspects

Let's look at an example. You have the following markup and you're interested in
having the element's current `height` placed into an attribute named
`myns:currentHeight`. Since `get('height')` is a method inherited by all visible
tag types in TIBET, you can use the `&` 'getter' syntax to obtain the value
inside of a data expression:

```xhtml
<div myns:currentHeight="{{{&height}}}"/>
```

To access data on element, simply use the same data path syntax you can use when
using the `.get(...)` method. Let's say you're interesting in having a copy of
an `<input>` tag's `type` attribute placed in an attribute of your own,
`myns:mytype`. This is easily accomplished:

```xhtml
<input type="checkbox" myns:mytype="{{{&@type}}}"/>
```

Now, the `myns:mytype` attribute will have the same value as the `type`
attribute.

Note that you can use any data path expression with the `&` operator (usually,
because we're dealing with markup, XPath is the data access path type used here,
but you can also use CSS Paths). Here are some more examples:

```js
//  Access parent element's version of 'type' (XPath):
{{{&../@type}}}
//  Access the body element's 'foo' attribute (XPath):
{{{&/html/body@foo}}}
//  Access the body element's 'foo' attribute (CSSPath):
{{{&body@foo}}}
```

#### Tag helper methods

We can also access methods on the tag by using this syntax and adding a simple
`()` behind it. Here is an example where we're calling the `.show()` instance
method of the tag itself:

```xhtml
<span>{{{&show()}}}</span>
```

We can also pass arguments to the helper method call. Here is an example where
we're calling the `.pluralize()` instance method of the tag itself:

```xhtml
<span>We have: {{{&pluralize(activeCount)}}} actives.</span>
```

Note that the 'activeCount' parameter here is coming *from the currently bound
data source*, **not** from the tag itself. If we want to use data from the tag
as the parameter to the helper method call, we can do so by using the same `&`
leading character on the parameter name, like this:

```xhtml
<span>The content of a child element with our same tag name is: {{{&getChildTextContent(&tagName)}}}<span>Hi there!</span></span>
```

#### String table lookup

It is also possible to look up Strings from a string table using the `&`
operator. String tables are used in applications to factor out commonly used
Strings. They are such a common occurrence in applications that TIBET provides a
special syntax just for them.

Assume that you had a string table defined as such (this is a simplified version
of a string table taken from TIBET's version of the TodoMVC application):

```xml
<t:strings id="todo-strings"><![CDATA[{
  "author": "Team TIBET",
  "instructions": "Double-click to edit a todo",
  "url": "http://www.technicalpursuit.com",
  "label": "Clear completed",
  "active": "Active",
  "all": "All",
  "completed": "Completed",
  "title": "todos",
  "placeholder": "What needs to be done?",
  "label": "Mark all as complete"
}]]></t:strings>
```

Assume that this string table had been defined 'further up' in the element
hierarchy from the element we want to use it with. To access a value in it, we
use the `&%%` special syntax, like this:

```xhtml
<input type="text" placeholder="{{{&%%placeholder}}}"/>
```

## Formatters

All our uses of binding syntax so far have been simple model references relative
to some base URN or controller. That's somewhat by design since our feeling is
that in general you should avoid putting logic in your UI.

History in the web shows embedding logic in pages is a slippery slope. You start
with a tweak here, a tweak there. But pretty soon you're writing complex
JavaScript into your page (or some watered down variant which amounts to the
same thing).

That said, there are times when being limited to just defining a data source
isn't sufficient. It's a common requirement for UI elements to display data in a
user-friendly form which differs from the data representation of their
model/source. Likewise, it's common to want to offer users a wide variety of
input formats while ensuring model data conforms to a strict storage format.

You can address these specific cases using formatters.

<img src="./images/formatters.jpg" height="50%" width="50%"/>

As the diagram shows, TIBET supports four distinct types of formatters:

- Input
- Error
- Display
- Storage

The first two formatters operate independently of any model binding. The latter
two provide you with lightweight data adapter capabilities relative to a model.

### Input Formatters

Input formatters transform user input into UI content. As a user enters data it
is processed by any input formatter present and the result is placed in the UI.
This process is entirely independent of whether the control is bound to a model.

If you visualize user-to-control data flow in UNIX pipe form you'd have:

```bash
User | InputFormatter > Control
```

Translating into the TIBET shell and using the shell's contextual variables
gives us this form:

```bash
$INPUT .| InputFormatter .> $FOCUS
```

In concrete terms an example might be an input formatter which formats according
to a simple character substitution:

```xhtml
<!-- The ui:format attribute here is a shortened form of: ui:format="{{%%@{@@@-@@@-@@@@}}}". -->
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'phone'. -->
<input type="phone" id="phone-field" ui:format="@{@@@-@@@-@@@@}" value="{{{phone}}}"/>
```

or a simple number format:

```xhtml
<!-- The ui:format attribute here is a shortened form of: ui:format="{{%%#{00.00}}}" -->
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'total'. -->
<input type="text" id="total-field" ui:format="#{00.00}" value="{{{total}}}"/>
```

You can mix plain text into a format as well (here it's the leading '$' literal
character):

```xhtml
<!-- The ui:format attribute here is a shortened form of: ui:format="${{%%#{#,###.00}}}" -->
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'salary'. -->
<input type="text" id="salary-field" ui:format="$#{#,###.00}" value="{{{salary}}}"/>
```

You can use any TIBET templating expression in the `ui:format` attribute (note
that some templating expressions - for instance those that produce markup or
iterate - will have unpredictable results in this context). Here is an example
that makes any content have its first character be uppercase:

```xhtml
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'fName'. -->
<input type="text" id="fname-field" ui:format="{{%%startUpper}}" value="{{{fName}}}"/>
```

For more information about TIBET format expressions and TIBET Templating, see
[TIBET Templating](TIBET-Templating).

You can also invoke certain TSH expressions in the `ui:format` attribute. This
one trims whitespace and then makes its first character be uppercase:

```xhtml
<!-- Note that we could have used '$_' here instead of '$INPUT' -->
<input type="text" ui:format="$INPUT .| trim .| asStartUpper"/>
```

Note that since input formatting is independent of whether a bind exists, input
formatters don't use binding syntax, instead they make use of TIBET's built-in
`ui:` namespace which is used for general purpose UI customizations.

When a control does have a binding any input formatter logic is processed prior
to any binding logic. From the point of view of the binding it appears as if the
user actually entered what the input formatter outputs.

Note that input formatting does not take effect on the contents of the control
until the control loses focus, _unless_ `ui:incremental` _is set to "control"_.

```xhtml
<!-- Note that we could have used '$_' here instead of '$INPUT' -->
<input type="text" ui:format="$INPUT .| trim .| asStartUpper" ui:incremental="control"/>
```

A related point is that changes to the value of a control do not trigger
`Change` notifications through a bind into the model until the control loses
focus _unless_ `ui:incremental` _is set to "model"_.

```xhtml
<!-- Note that we could have used '$_' here instead of '$INPUT' -->
<input type="text" ui:format="$INPUT .| trim .| asStartUpper" ui:incremental="model"/>
```

With `ui:incremental` set to `model` as soon as the input formatter completes
and a new field value is produced, any associated binding is activated to
update the model. If the formatter doesn't end up changing the UI value, no
update is triggered.

In summary, with `ui:incremental` set to `control`, a formatter on a text field
will reformat the value in the control as the user types. If `ui:incremental` is
set to `model`, a formatter on the text field will *not* reformat the value in
the control as the user types, but the control will send a `Change` notification
to the model with each keystroke. To have both behaviors take effect, set
`ui:incremental` to `both`.

### Error Formatters

When something goes wrong in a formatter its nice to have a controllable way to
manage those errors. Error formatters are essentially "stderr" for any formatter
pipes you've configured for a control.

```bash
$INPUT .| ErrorFormatter
```

Note that error formatters, like input formatters, don't rely on `$BIND*`
variables since they are independent of binds. Essentially an error formatter is
an optional TSH expression defining what to do in case of UI-related errors.

```xhtml
<!-- An ID reference like this in TSH causes the element with that ID in the current UI canvas to be referenced. -->
<input type="text" ui:error="#message-bar"/>
```

Here we're directing any error output to the element whose ID is 'message-bar'.
Presumably that's a styled element on the page we're using for message display
to the user. In the absence of an error formatter any error is handled by the
responder chain per normal signaling and exception handling rules.

### Display Formatters

Display formatters transform data flowing from the model to the control. A
display formatter allows you to perform lightweight adaptation of model data to
the needs of a UI control without using a view model, adapter, or custom tag.

If you visualize model-to-control data flow in UNIX pipe form you'd have:

```bash
Model | DisplayFormatter > Control
```

Translating into the TIBET shell and using the shell's contextual variables
gives us this form:

```bash
$BINDIN .| DisplayFormatter .> $BINDOUT
```

NOTE that unlike an input formatter the variables here are binding variables,
`$BINDIN` and `$BINDOUT` in particular. These variables are bind-specific
variants of `$STDIN` and `$STDOUT` which provide stdio support for binds in
TIBET.

In concrete terms our pipe might translate into a formatter which takes salary
data in numerical form and adds currency and thousands/decimal separators:

```xhtml
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'salary'. -->
<input type="text" id="salary-field" bind:in="value: salary .| SalaryDisplay"/>
```

Display formatters are independent of `$FOCUS` since the change events which
trigger a display formatter originate with the model and can occur at any time,
regardless of the current `$FOCUS`.

Display formatters are by far the most common type so TIBET sugars for those a
little more, allowing you to leave off the `bind:in=` prefix provided there is
no storage formatter present.
 
```xhtml
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'salary'. -->
<input type="text" id="salary-field" value="{{{salary .| SalaryDisplay}}}"/>
```

### Storage Formatters

Storage formatters transform control values into something a model can accept.
In this context by 'control values' we mean the value or values stored in a UI
control _after_ any input formatter processing has occurred.

As before, you can visualize the data flow in UNIX pipe form as:

```bash
Control | StorageFormatter > Model
```

Translating into the TIBET shell and using the shell's contextual variables
results in the same shell expression as a display formatter, however in the case
of a storage formatter chain `$BINDIN` is the control and `$BINDOUT` is the
model:

```
$BINDIN .| StorageFormatter .> $BINDOUT
```

Construction of the pipe is driven by the origin of the `Change` signal which
triggers the bind to update. The origin of the bind is set to `$BINDIN`, the
target of the bind is set to `$BINDOUT`.
    
```xhtml
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'salary'. -->
<input type="text" id="salary-field" bind:in="value: salary .| SalaryDisplay"
bind:out="value: Salary .| salary"/>
```

In the example above we've added an storage formatter to our salary field which
runs the value in the control through the `Salary` type, presumably removing any
formatting such as currency or thousands-separators before targeting the model.

In cases where you have a bidirectional model binding you can leave off the
`bind:` prefixing and TIBET will default to a `bind:io` setting:

```xhtml
<!-- This also assumes an element with a 'bind:scope' or some other scoping attribute that can resolve 'salary'. -->
<input type="text" id="salary-field" value="{{{salary}}}"/>
```

In cases like this the model itself is presumably performing any display or
storage formatting work rather than relying on formatters for adaptation.

### Formatter Syntax

Formatters can be simple or complex, but in all cases they are specified as one
or more types in a pipeline configuration. For example, taking a look at our
earlier input formatter example:

```xhtml
<!-- Note that we could have used '$INPUT' here instead of '$_' -->
<input type="text" ui:format="$_ .| trim .| asStartUpper"/>
```

In this case `$_` is the input data (as it is in all TIBET shell processes) and
the individual `trim` and `asStartUpper` steps are applied to that data. The
same approach can be used for any of the various formatter types.


## Validators

Unlike formatters, validators simply check a data value and return a boolean
result signifying whether the value conforms to some type specification.

<img src="./images/validators.jpg" height="50%" width="50%"/>

As shown here, there are a number of validation options focused on either
validating the data in the UI, or the data in the model.

* Use a custom TIBET type and use it by binding to its aspects.
* Use a custom data type and use it via the `'bind:type'` or `'xsi:type'`
attributes.
* Use a content type and define a schema on it.
* Use individual constraints defined in the GUI.

!!! TODO !!! Need an example here

### Using a custom TIBET type and binding to it's aspects.

TIBET always performs a lookup for setters and getters when accessing bind data
so one option for data binding is simply binding to that object and to implement
setters which ensure data integrity.

To expand on an example which was used at the top of this document, assume that
we have this TIBET type. Note how we define a custom setter for the `'lname'`
aspect:

```js
TP.lang.Object.defineSubtype('MyCorp.Employee');
MyCorp.Employee.Inst.defineAttribute('lname');

MyCorp.Employee.Inst.defineMethod('setLname',
function(val) {
    //  At MyCorp, we only allow employees with a last name of 'Smith'
    if (val !== 'Smith') {
        return this.signal('InvalidValue', arguments, val);
    }

    //  Don't call 'set' here or we'll end up back here - endlessly recursing.
    return this.$set('lname', val);
});

```

And we create an instance and register it as the resource of a URN:

```js
var newEmp = MyCorp.Employee.construct();
TP.uc('urn::currentEmployee').setResource(newEmp);
```

And we bind to it this way (this is showing a very simple inline binding
directly to an object which is the resource of a URN):

```xhtml
<input type="text" value="{{{urn::currentEmployee#jpath(lname)}}}"/>
```

Then, simply by binding to the `'lname'` aspect of the object registered at
`urn::currentEmployee` and providing a custom setter for `'lname'` on the
type of that object, we have a simple way to do validation.


### Defining a custom data type and using it.

For standard HTML5, validation is supported through either the long-standing
HTML `type` attribute or via a new HTML5 `pattern` attribute.

TIBET also allows you to use the standard `xsi:type` attribute to map a field to
an XML Schema datatype, or the TIBET `bind:type` attribute to map to either a
TIBET type or an XML Schema type.

How do you use this? First, define a custom type.

If you're using a TIBET type, simply define a type and implement a type-level
`'validate'` method:

```js
//  A *very* simplistic US phone data type
TP.lang.Object.defineSubtype('core.USPhone');

TP.core.USPhone.Type.defineMethod('validate',
function(aValue) {

    var theValue;

    //  First, strip it of any non-numeric characters
    theValue = aValue.strip(/[^\d+]/g);

    //  Then return a Boolean as to whether its 10 characters long.
    return theValue.length === 10;
});

```

Then use it in your markup like this:

```xhtml
<input type="phone" bind:type="TP.core.USPhone" id="phone-field" value="{{{phone}}}"/>
```

In this way we've added type-checking to a phone number field. Note that the
HTML5 `type="phone"` attribute ensures we get a phone-number input control (on
platforms that support it), but we use `bind:type="TP.core.USPhone"` to ensure
an explicit type-check on the real value no matter how the data got entered.

If you're using an XML Schema type, you can reference a built-in XML Schema data
type:

```xhtml
<!-- Set the 'xsi' namespace on the body -->
<body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
...
...
<input type="type" xsi:type="xs:decimal" id="age-field" value="{{{age}}}"/>
```

Or define a custom data type in the `<head>` of your page:

```xhtml
<!-- Set the 'xs' namespace on the head -->
<head xmlns:xs="http://www.w3.org/2001/XMLSchema">
...
    <xs:schema tibet:redefine="true">
        <xs:simpleType name="CVV">
            <xs:restriction base="xs:integer">
                <xs:pattern value="\d{3}"/>
            </xs:restriction>
        </xs:simpleType>
    </xs:schema>
...
</head>

<!-- Set the 'xsi' namespace on the body -->
<body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
...
...
<!-- Note no prefix for the data type typename here, since it was defined above with none - just 'CVV' -->
<input type="type" xsi:type="CVV" id="cvv-field" value="{{{cvv}}}"/>
```

You can also define XML Schema data types outside of your UI and bring them in
via XInclude (in this case, we have some predefined ones for TIBET in the
`'tibet:'` namespace at the end of the `'~lib_xs/tibet_common_types.xsd'`
virtual URI):

```xhtml
<!-- Set the 'xs' namespace on the head -->
<head xmlns:xs="http://www.w3.org/2001/XMLSchema">
...
    <xs:schema tibet:redefine="true" xmlns:xi="http://www.w3.org/2001/XInclude">
        <!-- Note the use of the virtual URI and the xpointer to suck out all of the elements defining the types -->
        <xi:include href="~lib_xs/tibet_common_types.xsd" xpointer="xpointer(./*)"/>
    </xs:schema>
...
</head>

<!-- Set the 'xsi' namespace on the body -->
<body xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
...
...
<!-- Note the 'tibet:' prefix for the data type typename here, since it was defined in the file using that namespace -->
<input type="type" xsi:type="tibet:ipv4address" id="ip-addr-field" value="{{{ip-addr}}}"/>
```

One final note: As with input formatters, type checks imposed by `xsi:type` or
`bind:type` attributes operate on the data value prior to any bind processing.

### Defining a content object with a schema

Another way to perform validation which is particularly effective when you're
dealing with XML or JSON data that has inter-object dependent checks is to
express your validation constraints in a schema of some sort (using XML Schema
or JSON schema). Then, package your data into a 'content' object and associate
the schema with that. By using this custom content subtype you ensure that your
model conforms to its data integrity requirements at the appropriate points in
time (prior to storage for example).

To do this, create a custom subtype of either TP.core.JSONContent or
TP.core.XMLContent. These types provide a 'validate' method that will execute
their schema against the content and ensure that it passes the schema's
validation checks.

!!! TODO - Discuss subtyping the proper Content type, association of a schema
with that and validating with that object !!!

### Using individual constraints defined in the GUI.

One last mechanism for doing data validation in the TIBET GUI is to express
individual constraints in the markup itself. This topic is quite a large one,
with many possible use cases, and has therefore been broken out into its own
document, [TIBET Forms](TIBET-Forms).

## Binding Expressions Revisited

As stated earlier, binding expressions are TIBET Shell expressions. When you
specify `urn::currentEmployee#jpath(lname)` that expression is evaluated
by the shell and the result is returned. That means you can expand your
binding expressions to include pipes and other TSH-isms. The one exception is
raw JavaScript is not allowed for security reasons (i.e. you can't use the
`<tsh:cmd>` tag.)

When using more complex TSH syntax in your binding expressions you typically
have to specify separate expressions for the `bind:in` and `bind:out`
attributes. A simple `bind:io` rarely works as you'd expect since pipes and
redirects aren't symmetrical operations. Still, being able to use TSH pipes to
refine your binding operations gives you a lot of power.

For `bind:*` namespaced attributes or external `<bind:info>` elements there's no
extra syntactic overhead since you can easily use separate attributes to define
each of the pipe segments independently:

```xhtml
<!-- Note that we could have used '$INPUT' here instead of '$_' -->
<input type="text" bind:in="value: salary .| SalaryDisplay" bind:out="value: $_ .| SalaryStorage"/>
```

In this example we've defined our input binding as a pipe where we take the
`salary` aspect of the current `$SCOPE` and pipe it through a `SalaryDisplay`
type. Presumably this will produce a localized string displaying the salary
value. It then sends that value on to the text field control for display.

Our output binding takes the current value (always found in `$_`) and pipes it
through a `SalaryStorage` type. In this case we can assume the `SalaryStorage`
type removes any currency symbols, thousands separators, etc. and checks whether
the remaining input is a valid value for a salary (non-negative Number etc). It
then sends that value on through the binding for data validation and storage.

Replacing the element-based bind attributes with an external bind:info element
is straightforward:

```xhtml
<input type="text" bind:id="salary-bind"/>

<!-- Note that we could have used '$INPUT' here instead of '$_' -->
<bind:info id="salary-bind" in="value: salary .| SalaryDisplay" out="value: $_ .| SalaryStorage"/>
```

In this example we've leveraged a `bind:info` element to externalize the binding
metadata. We then reference that binding specification from our input field via
the `bind:id` attribute. This approach lets you share common binding data across
fields.

### Binding Attributes

Binding elements have a number of attributes which can be used to describe
different types of binds. We've already seen some of these in use as standalone
attributes such as `bind:in`, `bind:out`, `bind:scope`, etc. Here's the full
list:

```
Attribute       Description

bind:id         ID value for a bind:info element.

bind:scope      Binding scope expression defining `$SCOPE`.
bind:repeat     Repeating template `$INPUT` specifier.
bind:if         Conditional template `$INPUT` specifier.

bind:in         Inbound binding expression (model -> control).
bind:out        Outbound binding expression (control -> model).
bind:io         Bi-directional binding expression.
bind:err        Binding error expression (stderr -> expression).

bind:value      Expression resolving to `$BIND`, the bind's value target.
```

For a full breakdown of the bind:info element and bind attributes see
documentation on TIBET's bind namespace.


# TIBET TodoMVC

TIBET's data binding, in conjunction with signaling and routing, provide you
with the infrastructure you need to create complex web applications with a
minimum of time, effort, and maintenance overhead.

To help demonstrate how you might leverage TIBET in your development we've
documented [TIBET TodoMVC](TIBET-TodoMVC) in the form of a concrete design
blueprint describing how you can implement the TodoMVC application with TIBET.

