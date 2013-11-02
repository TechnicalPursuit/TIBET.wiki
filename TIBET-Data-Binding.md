Data binding is the common term used to describe mapping fields in a model to
various aspects of a user interface.

In TIBET data binding is primarily syntactic sugar for a common set of Change
notifications, specifically notifications between a controller and a view or a
model. If you're not familiar with Change notification as described in [TIBET
Signaling](TIBET-Signaling) you should take a few minutes to read over that
document before proceeding.

Everything you can do via binding syntax can be done using signaling however,
TIBET's binding sugars:

- eliminate boilerplate Change nofification handlers,
- support one-way and two-way observation and update, and
- integrate with TIBET Shell for formatting and validation.

Before we dive into data binding proper, let's quickly review how you can use
TIBET's signaling infrastructure to provide MVC behavior via automatic binding.

# Auto-binding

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
We use the on:change attribute to trigger LnameChange when the field value
changes:

    <input type="text" id="lname" on:change="LnameChange"/>

We implement onLnameChange in our Application controller to handle the signal:

    Application.addHandler('onLnameChange', function(s) {
      var value = s.getNewValue();
      var model = TP.uc('currentEmployee');
      model.set('lname', value);
    });

Note that we didn't need to use any kind of binding syntax in the UI. We did
remap the signal name to make it more semantic and easier to create a unique
handler for, but that's all. The connection itself is completely automatic.

### Auto-Binding (Model to Controller)

Assuming we have a model with an ID of CurrentEmployee, if we change the model
using any mutator such as set(), setSalary(), etc. a Change signal will be
triggered. Since the Application and URI controllers are in every signal
responder chain we can implement a handler to reflect these changes in the UI:

    Application.addHandler('onLnameChangeOfCurrentEmployee', function(s) {
        var value = s.getNewValue();
        var field = TP.documentGetElementById(TP.UICANVAS, 'lname');
        field.setValue(value); 
    });

For this example we didn't need to edit the UI or do anything special to the
model object. We just implement the proper handler and the connection is made
automatically by the signaling infrastructure when the model signals Change.

### Auto-binding (Bi-Directional)

Our first example used a handler name of 'onLnameChange'. It turns out that
depending on configuration that handler could be called from both the UI and the
model. Both signal LnameChange so our first handler could be bi-directional:

    Application.addHandler('onLnameChange', function(s) {
        var value = s.getNewValue();
        var field = TP.documentGetElementById(TP.UICANVAS, 'lname');
        var model = TP.uc('currentEmployee');
        
        // Pass false as the final parameter, turning off notifications.
        model.set('lname', value, false);
        field.setValue(value, false); 
    });

Here we've implemented a handler which automatically updates both the model and
the UI any time a change to lname occurs, regardless of its source.

TIBET's change notification machinery won't signal unless a true change takes
place so we don't have to worry about recursive notification. Even so, we
can keep things more efficient by passing false to the set() calls to skip
notification checks.

# Simple Binding 

If you look at the code in the previous examples you start to see a common
pattern of getting a value, getting an object, and setting one of the object's
properties to that value. This pattern is so common that it's more maintainable
in many cases to use data binding syntax as sugar to replace all that
boilerplate code.

In TIBET the character used to signal an expression to be processed is the
&grave; symbol (\`). This symbol represents inline command expansion in the
TIBET Shell (and in many UNIX shells) and is a natural fit for binding.

Note that TIBET's binding syntax doesn't conflict with your use of templating
syntax for pages using handlebars ({{var}}) or similar bracketed syntax.
That's by design so you can mix both templating and binding in your page.

Expressions processed by the binding subsystem are simplified TIBET Shell
expressions, which means you have a fair amount of flexibility in specifying
your data sources. One common approach is to refer to a URN holding the data:

    <input type="text" value="`urn::currentEmployee#lname`"/>

You can also place the binding syntax outside of an element as in:

    <span>`urn::currentEmployee#lname`</span>

In this latter case we've effectively created a read-only bind since there's no
means by which the user can edit the span's content. Nevertheless, if the value
of urn::currentEmployee#name were to change the span content would be updated. 

You should bind scalar controls to scalar data sources and collection-oriented
controls to collections. For example, the typical bind for an input field should
be to a scalar while the typical bind for a select control's option set should
be to a collection.

TIBET's tag type wrappers will automatically process their data sources in the
appropriate fashion without the need for special repeat syntax provided you bind
them to the right source data.

# Binding Scopes

A binding scope is a resolution context for relative binding expressions on an
element or its descendants.

In the form below we use TIBET's bind:scope attribute to reference our previous
currentEmployee URN. Within the form we can then use simple property names to
access individual fields:

    <form bind:scope="urn::currentEmployee">
      <input type="text" value="`fname`"/>
      <input type="text" value="`lname`"/>
      <input type="text" value="`phone`"/>
      <input type="text" value="`dob`"/>
      <input type="text" value="`salary`"/>
    </form>

You can nest scopes to any degree, the only caveat is that each relative path
segment must make sense as input to a series of get() calls. In the previous
example the 'fname' bind is equivalent to urn::currentEmployee.get('fname'). 

Let's look at a more complex example involving nested scopes:

    <body bind:scope="EmployeeController">

      <bind:scope="currentEmployee">
        <header>
          <h1>`fname` `lname`</h1>
        </header>

        <form>
          <input type="text" value="`fname`"/>
          <input type="text" value="`lname`"/>
          <input type="text" value="`phone`"/>
          <input type="text" value="`dob`"/>
          <input type="text" value="`salary`"/>
        </form>
      </bind:scope>

      <footer>...</footer>

    </body>

Here we've replaced our absolute URN with a reference to an EmployeeController
type (on the body) and a currentEmployee aspect (on a bind:scope element) to
create a nested bind structure.

The following code implements what's needed to support the updated markup:

    Controller.addSubtype('EmployeeController');

    EmployeeController.addTypeAttribute('currentEmployee', 
      TP.uc('urn::currentEmployee'));

    EmployeeController.addTypeMethod('getCurrentEmployee', function() {
      return this.$get('currentEmployee');
    });

Implementing 'getCurrentEmployee' allows our binding expression,
EmployeeController.get('currentEmployee'), to be successful. The object returned
can then be accessed via get() to acquire individual field data.

### Automatic Scopes

In addition to their role in signal responder chains your Application and URI
controllers also serve as implicit binding scopes. In other words binds can
automatically rely on these controllers to provide their data.

We could have implemented our previous page without an EmployeeController:

    <body>

      <bind:scope="currentEmployee">
        <header>
          <h1>`fname` `lname`</h1>
        </header>

        <form>
          <input type="text" value="`fname`"/>
          <input type="text" value="`lname`"/>
          <input type="text" value="`phone`"/>
          <input type="text" value="`dob`"/>
          <input type="text" value="`salary`"/>
        </form>
      </bind:scope>

      <footer>...</footer>

    </body>

As long as we implement the following code our binds work as expected:

    Application.addTypeAttribute('currentEmployee', 
        TP.uc('urn::currentEmployee'));

    Application.addHandler('getCurrentEmployee', function(s) {
        return this.$get('currentEmployee');
    });

Why does this work? Because Application and URI are part of every binding scope,
just as they are part of every signal responder chain. TIBET will automatically
check Application and URI-routed controllers to resolve binding expressions.

Keep in mind that automatic scopes are only leveraged when the binding
expression is a relative expression. When the binding expression refers to an
absolute object (such as a URN) the top-level scope is implicit in the path.

# Repeating Binds

Our discussion so far has focused on detail fields in a master/detail scenario.
What about the master portion? How do we go about generating a set of repeating
elements from a data model? The answer is you use the bind:repeat attribute.

Below we've got a simple table with default header values and a single \<tr\>
which contains a set of \<td\> elements, one per column. The row element also
includes a bind:repeat attribute referencing 'employees' as a model object.

    <table>

      <tr>
        <th>Lastname</th>
        <th>Firstname</th>
        <th>Phone</th>
        <th>Date Of Birth</th>
        <th>Salary</th>
      </tr>

      <tr bind:repeat="employees">
        <td><input type="text" value="`$_.fname`"/></td>
        <td><input type="text" value="`$_.lname`"/></td>
        <td><input type="text" value="`$_.phone`"/></td>
        <td><input type="text" value="`$_.dob`"/></td>
        <td><input type="text" value="`$_.salary`"/></td>
      </tr>

    </table>

In this example TIBET will locate the 'employees' object and iterate across it.
For each iteration the entire row and its descendent elements will be cloned to
produce a new row for each item in the employee collection.

As TIBET iterates in response to the bind:repeat attribute value it places the
current item from the model into the TIBET shell variable $\_. We reference
this variable to access the individual slots we need for each \<td\> element.

A variation on repeat is simplified range iteration:

    <tr bind:repeat="1 to 10">
      ...
    </tr>

When you have a fixed range for your iteration you can use this N-to-M syntax to
avoid an extra bind. In this case the $SCOPE for templated content will be taken
from any bind:scope in context.

Repeats can be nested. TIBET will update $\_ and other binding variables within
each nested scope to ensure that the appropriate variable resolution occurs for
each iteration context.

# CRUD Support

When dealing with the master portion of a master/detail application one
of the central questions is how to support the various CRUD methods
(Create, Retrieve, Update, Delete) which allow modifying the collection?

The short answer is through a combination of signaling and binding syntax. The
slightly longer answer is that TIBET expects a certain set of signals which are
specific to item manipulation within a collection. By ensuring that you trigger
these signals and target them at the proper model containers you can easily
process CRUD updates to your model objects.

### Create

Creating a new record and ensuring it is properly added to the model is
the first requirement for CRUD support. The tricky part of Create is that there
are so many alternatives for the UI control which might trigger it.

Whether it's an input field triggering Create on change, an empty table row that
triggers Create on entry, or an Add button which triggers Create on Activate,
our task is the same: bind activation of the control to the CreateItem operation
of a model.

    <input type="text" on:change="CreateItem" bind:scope="employees"/>

In the example shown above we configure the input field such that any time its
value changes it triggers a CreateItem signal containing an optional payload
with data to initialize a new employee record.

To ensure our CreateItem signal targets the right model we name the model in
a bind:scope attribute. This step is critical to ensure our CreateItem signal
reaches its intended target. We'll discuss model targeting in depth a bit later.

CreateItem signals can include payload data describing the position for the new
item and whether it should be placed before or after that insertion point in
addition to field data for the new record.

##### Clone (Create from Existing)

A common operation in many tabular data sets is the creation of a new item using
an existing item as a template. TIBET supports this through special payload
parameters on the CreateItem signal.

If you provide a reference to an existing item as the template property of
your CreateItem signal TIBET will clone that item to create the new item. If
your signal also includes field data that field data will overlay the template
values.

### Retrieve (aka Read)

Retrieve operations are what most binds do by default. In our examples thus far
we've identified a model and the resulting record(s) are read and processed
by whatever logic our tags and attributes imply. 

Retrieve expressions are processed by TIBET as access paths, paths which
essentially define a sequence of get() calls. The get() calls are rooted at
$SCOPE, a variable maintained by TIBET and adjusted to reference the current
binding scope.

While they're usually triggered implicitly, retrieve operations can also be
triggered using a RetrieveItem signal containing the record identifier being
requested (or the access path). If you want an entire collection you can use a
record identifier of '*'.

### Update

Update operations require existing record identifier(s) and a new set of
values. In most cases these values are implied directly from the binding
context and no additional effort is required on your part.

In a repeating context TIBET uses $SELECTION to determine the record identifiers
to be updated. Since model data is dynamic and the various elements may be
reordered these ID computations are typically done on the fly.

      <tr bind:repeat="employees">
        <td><input type="text" value="`$_.fname`"/></td>
        <td><input type="text" value="`$_.lname`"/></td>
        <td><input type="text" value="`$_.phone`"/></td>
        <td><input type="text" value="`$_.dob`"/></td>
        <td><input type="text" value="`$_.salary`"/></td>
      </tr>

In a non-repeating context the current item's bind implicitly defines the
target:

    <form bind:scope="currentEmployee">
      <input type="text" value="`fname`" />
      <input type="text" value="`lname`" />
      <input type="text" value="`phone`" />
      <input type="text" value="`dob`" />
      <input type="text" value="`salary`" />
    </form>

As with Retrieve, you can directly trigger an item update on a model using an
UpdateItem signal. If you provide a set of record IDs then the update values are
applied to all the records identified. Use '*' to update all records.

### Delete

Delete is similar to update in that an existing record identifier is required,
however no payload is necessary since no data is being altered. A DeleteItem
signal is all that's needed.

    <button on:activate="DeleteItem" bind:scope="employees">Delete Item</button>

This example shows a Delete button which will remove the current $SELECTION (a
list of selected items) from our model. Note that the $SELECTION variable
reference is implicit. When a DeleteItem signal is triggered the record
specifier defaults to $SELECTION. You can target individual items using any
value which specifies the records to delete. Use '*' to delete all records.

### CRUD Handlers

To support CRUD signal processing it's important that your model objects
implement one or more of:

    onCreateItem
    onRetrieveItem
    onUpdateItem
    onDeleteItem

TIBET includes Content types which can wrap JSON and/or XML data to provide
support for the various \*Item signals used for CRUD operations. This allows you
to quickly wrap raw JSON or XML and use it to drive your UI.

The Content hierarchy not only includes support for CRUD methods but support for
associating a schema (either XMLSchema or JSONSchema) with the content being
managed. This allows you to create smart data with a minimum of code.

### Model Targeting

The CRUD signals we've just discussed have to target a model to be effective. In
other words, the model has to be part of the responder chain computed for the
various \*Item signals so that its handler methods will be invoked properly.

To target a specific model we need to ensure that we tell TIBET it belongs in
the responder chain. The simplest way to do that is by adding a bind:scope
attribute to the element in question:

    <input type="text" on:change="CreateItem" bind:scope="employees"/>

Here we've added the bind:scope attribute to our new item input field. Now when
the CreateItem signal is fired TIBET will include whatever object is returned by
$SCOPE.get('employees') on the front of the responder chain.

Why does bind:scope affect your responder chain? In this case the answer is
because we're talking about \*Item signals. Recall that TIBET uses both the
signal origin and signal type to determine responder and dispatch policies. The
CRUD signals point to a responder policy which relies on binding scopes rather
than other objects to define its responder chain.

### Scoped Variables

The $\_ variable is an alias for $INPUT, a TIBET Shell variable which is always
set to the current input data. Any time the shell is iterating $\_ redirects to
$ITEM, the current value of $INPUT[$INDEX]. For iteration data $INPUT refers to
the collection.

TIBET also maintains variables for $INDEX ($#), $FOCUS ($@), and $SELECTION
($\*) which allow you to access the current iteration index, the currently
focused item(s), and the currently selected item(s) respectively.

A special variable, $SCOPE, is maintained by the shell which contains the
current binding scope for variable resolution.

The [TIBET Shell](The-TIBET-Shell) documentation contains more information on
shell variables and syntax.


# Binds Impact The Responder Chain

As implied by our discussion of the bind:scope attribute, binding attributes
can alter the responder chain. 

In the absence of binding attributes only your Application and URI controller
objects are in the responder chain for Change or \*Item signals. If you think
about it that makes sense since a Change signal from an object outside the DOM
can't easily be mapped to any particular UI control. As a result TIBET defaults
the responder chain to the objects it's sure of, Application and URI.

By adding binding attributes you're telling TIBET which parts of the UI need to
be in the responder chain for Change signals.

When a Change signal happens any elements with binding references which are
currently visible will be pushed into the responder chain. As a result the
Change signal is ultimately delivered to the types in question for handling. The
mix of types includes each tag type for any elements in the chain as well as any
controller types which may be referenced in bind:scope declarations.

The nice thing about dispatching the Change signal to the various tag types is
that, regardless of how complex a particular widget might be, the tag type is
always the smartest component regarding the proper response to state changes.

There's a lot to consider when updating a UI control or a model that goes beyond
simply setting or getting a value property. TIBET's tags-are-types approach lets
each tag manage its requirements in a comprehensive yet encapsulated fashion.


# Binding Variations

In our examples so far we've leveraged two variations of binding syntax without
really defining what your options are. It turns out binds can be expressed in
one of three forms: bind attributes, embedded syntax, or external elements.

### Bind Attributes

A large number of binds relate to the 'value' property of an element or tag.
When that's the case you can use simple attributes in the bind: namespace to
define how you want the element's value to be bound.

All elements in TIBET will respond appropriately to setValue and getValue
(including \<select\>) so you don't have to worry about the details. For
example, setValue on an html:span will set the span's content while setValue
on an html:select will select the appropriate matching option. If you bind to
the value property most elements will simply do the right thing.

There are three forms of value binding attribute, one for each type of bind.

##### Two-Way Binds

A two-way bind to the element's value uses the bind:io attribute:

    <input type="text" bind:io="urn::currentEmployee#lname"/>

With this syntax you can quickly do common binds for form elements where the
primary goal is to manipulate their value or content in and out of the model.

##### Read-Only Binds

A read-only bind, i.e. a bind which reads but does not update the model, can be
accomplished using the bind:in attribute:

    <span bind:in="urn::currentEmployee#lname"/>

Here we've set up a read-only binding which ensures that if the currentEmployee
lname value changes the span updates. This is slightly more efficient than using
the bind:io attribute since only one set of observations/handlers is configured.

##### Write-Only Binds

You might wonder what a write-only bind would be good for. It turns out
they're useful for controls which need to trigger activity on the model without
setting a value. Examples include add or delete buttons related to CRUD
operations:

    <button id="add-item" bind:out="urn::employees">Add Item</button>

The bind:out attribute defines a target for the bind but doesn't set up any
observations since the control itself isn't actually reflecting any data from
the model (i.e. there's no implied RetrieveItem signal here). The binding
attribute is being used in this case purely to ensure that our model is on the
responder chain for the signals triggered by this button.

### Embedded Binds

As we just mentioned, the attribute impacted by bind:\* attributes is the
value attribute of the element. Binds can target other attributes but to do so
you have to embed the binding syntax within the target attribute in question.

For example, if we want to update the class attribute of an element using a
bind we'd need to use something like this:

    <span class="`bind:in=messageClass`">`bind:in=message`</span>

In the example above our span is holding a message. It might be a warning, an
error, or a status message. The content of the message is bound to the 'message'
aspect of $SCOPE but the class is bound to the 'messageClass' aspect.

The 'bind:in=' prefixes tell TIBET these are read-only bindings so no change
handlers from the UI are necessary. Depending on the tag bind:in can often
be inferred and left off:

    <span class="`messageClass`">`message`</span>

You can embed any bind:\* prefix content using this approach and use it on any
attribute whose value you want to affect.

### Existence Binds

There's one special case that can't easily be handled using the syntax we've
shown so far.

HTML and HTML5 include some attributes whose mere existence affects your UI.
Examples are 'checked', 'disabled', 'readonly', and 'required'. For these
attributes existence alone causes them to have a value of 'true' regardless of
their actual content. Setting disabled="false" still results in the browser
treating disabled as true.

There are a couple of ways of dealing with these attributes, all of which
require that you externalize the binding specification since you can't use the
attribute itself. Which leads us to our next topic.

### Binding Elements

A third way to specify a bind is to use a separate bind element linked to the
target element through a bind:id attribute:

    <bind:info id="message-bind" in="messageClass" target="@class" />

    <span bind:id="message-bind">`message`</span>
    <button bind:id="message-bind">Dismiss</button>

Above we've recast our message example to use an external bind element to handle
setting the class attribute of our span. We've also reused the bind to update a
Dismiss button. Using a shared bind:info element ensures the two controls use
synchronized CSS.

As alluded to re: existence binds, external binding elements also offer a
solution for existence attributes:

    <bind:info id="ssn-bind" in="ssnRequired" exist="@required" />

    <input type="text" bind:id="ssn-bind" name="ssn" id="ssn-field" />

In this case we've externalized the binding data for an existence attribute
we want to manage based on the value of a bind expression. Using 'exist' rather
than 'target' we control whether @required exists, not its attribute value.

For a full discussion of bind:info elements see the tag type documentation.


<a id="formatters" href="#"></a>
# Formatters

All our uses of binding syntax so far have been simple model references relative
to some base URN or controller.

In general you should avoid putting logic in your UI since it's a slippery
slope. You start with a tweak here, a tweak there. Pretty soon you're writing
JavaScript in your page (or some watered down variant which amounts to the same
thing).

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
is processed by any input formatter and the result is placed in the UI. 

If you visualize user-to-control data flow in UNIX pipe form you'd have:

    User | InputFormatter > Control

Translating into the shell's contextual variables gives us this form:

    $INPUT | InputFormatter > $FOCUS

In concrete terms this might translate into an input formatter which trims
whitespace and converts to uppercase:

    <input type="text" ui:format="$_.trim().uppercase()" />

When a control has a binding the input formatter logic is processed prior to any
storage formatter logic. From the point of view of the binding it appears as if
the user actually entered what the input formatter outputs.

An input formatter converts user input. A display formatter converts model data.
While their output may be identical their logic requirements can vary
independently given natural differences between model and user-generated data.

### Display Formatters

Display formatters transform data flowing from the model to the control. A
display formatter allows you to perform lightweight adaptation of model data to
the needs of a UI control without using a view model, adapter, or custom tag.

If you visualize model-to-control data flow in UNIX pipe form you'd have:

    Model | DisplayFormatter > Control

Translating into the shell's contextual variables gives us this form:

    $BINDIN | DisplayFormatter > $BINDOUT

NOTE that unlike an input formatter the variables here are binding variables,
$BINDIN and $BINDOUT in particular. These variables are bind-specific variants
of $STDIN and $STDOUT which provide stdio support for binds in TIBET.

In concrete terms our pipe might translate into a formatter which takes salary
data in numerical form an adds currency and thousands/decimal separators:

    <input type="text" id="salary-field" value="`salary | SalaryDisplay`"/>

Display formatter's are independent of $FOCUS since the change events which
trigger a display formatter originate with the model and can occur at any time,
regardless of the current $FOCUS.
 
### Storage Formatters

Storage formatters transform control values into something a model can accept.
In this context by 'control values' we mean the value or values stored in a UI
control _after_ any input formatter processing has occurred.

As before, you can visualize the data flow in UNIX pipe form as:

    Control | StorageFormatter > Model

The transformation into TSH variables results in the same shell expression as a
display formatter, however $BINDIN is the control and $BINDOUT is the model:

    $BINDIN | StorageFormatter > $BINDOUT

Construction of the pipe is driven by the origin of the Change signal which
triggers the bind to update. The origin of the bind is set to $BINDIN, the
target of the bind is set to $BINDOUT.

### Error Formatters

Errors happen. And when they happen relative to a control or binding you need a
way to process them as efficiently as you can process standard data. Error
formatters give you a way to format and redirect error content as needed.

    $ERROR | ErrorFormatter > $STDERR

Note that error formatters, like input formatters, don't rely on $BIND\*
variables since they are independent of binds. If a binding does throw an error
for some reason $ERROR and $STDERR will be used as with any form of error.

### Formatter Syntax

Formatters can be simple or complex, but in all cases they are specified as one
or more types in a pipeline configuration. For example, we can express our
earlier input formatter example as:

    <input type="text" ui:format="trim() | uppercase()" />

In this case $\_ is implied (as it is in all TIBET shell processes) and the
individual trim() and uppercase() steps are applied to that data. The same
approach can be used for any of the various formatter types.


# Validators

Unlike formatters, validators simply check a data value and return a boolean
result signifying whether the value conforms to some type specification.

<img src="./images/validators.jpg" height="50%" width="50%"/>

As shown here, there are a number of validation options focused on either
validating the data in the UI, or the data in the model.

### UI Validation

Simple UI validation is supported via HTML5 through either the standard `type`
attribute or via a new `pattern` attribute.

TIBET also allows you to use the standard xsi:type attribute to map a field to
an XMLSchema datatype, or the custom TIBET ui:type attribute to map to either a
TIBET type or an XMLSchema type.

    <input type="phone" ui:type="Phone" id="phone-field" value="`phone`"/>

In the example above we've added type-checking to a phone number field. The
type="phone" attribute ensures we get a phone-number input control, but we use
ui:type to ensure if the user types in a value we explicitly type-check it.

As with input formatters, type checks imposed by xsi:type an/or ui:type operate
on the tag value prior to any bind processing.

### Model Validation

The best way to define type checks on a model is through the use of a schema.

TIBET's Content types let you associate an XMLSchema or JSONSchema with raw XML
or JSON respectively. You can also define attribute-level type checks when you
create your model object attribute definitions via add\*Attribute().

If your model has interdependent checks it's recommended that you create a
custom Content subtype to ensure that your model conforms to its data integrity
requirements at the appropriate points in time (prior to storage for example).

TIBET always performs a lookup for setters and getters when accessing bind data
so a final option is to implement setters which ensure data integrity.


# Model Item Properties

The XForms specification has generally fallen out of favor but it provides some
valuable use cases to consider when dealing with data binding, models, and
submission of model data to a server or other persistent store.

One area of interest is what XForms refers to as Model Item Properties or MIPs,
external metadata for individual fields within the model. In XForms this model
property metadata includes the following aspects:

- type
- constraint
- p3ptype
- calculate
- readonly
- required
- relevant

XForms 1.x relies entirely on XML for model data making many of these MIPs seem 
kludgey. However, the core use cases remain valid with respect to how model data
should interact with your display and submission processes.

### Type & Constraint

The type and constraint MIPs relate to data validation. Via type and constraint
you are able to specify either an XMLSchema type or a constraint function to be
used to validate model data. Validation can be immediate or prior to submission.

Hopefully our discussion of formatters and validators shows you how to address
these MIPs in TIBET. To recap, you can use xsi:type to manage a control's value
or you can use a Content type plus an XML or JSON schema to manage model data
integrity.

### Calculate

The calculate MIP provided XForms with a means by which model values could be
computed. This was challenging in XML but is trivial in JavaScript. As a
result you can usually rely on simple setter/getter logic to compute values.

As you might infer, since binding expression are TSH expressions you can perform
*limited* computation in binds. If you need more complex computation logic we
recommend implementing a setter or a lazy getter on a view model, adapter, or
custom tag.

### P3PType

The P3P (Platform for Privacy Preferences Project) type MIP was intended as a
means for protecting user data which might be of a private nature. This MIP has
since been deprecated in XForms 2.0 and is unsupported.

### Readonly and Required

In HTML5 readonly and required are existence attributes which affect display of
the control.

As discussed earlier, you can manage existence attributes in TIBET using a
bind:info element or by using TIBET's pclass:-prefixed attributes
pclass:readonly and pclass:required. (The pclass: prefix refers to the fact that
these are pseudo-classes).

We generally recommend using pclass: attributes since they provide more control
and will toggle the associated existence attributes for you as needed. Note that
custom tags rarely make use of the built-in readonly/required UI attributes.

### Relevant (aka Show/Hide)

The HTML5 specification failed to bring across the 'relevant' attribute from
XForms, which is a shame since it's such a common behavior in modern web UI.
When a control isn't relevant it's typically hidden. When it's relevant it's
shown.

In TIBET you can use pclass:relevant coupled with a bind to drive relevancy from
an underlying model. TIBET's built-in CSS styles leverage pclass|relevant to
properly show/hide the affected elements automatically.

# Binding Expressions Revisited

Binding expressions are actually TIBET Shell expressions. When you specify
urn::currentEmployee#lname that expression is evaluated by the shell and the
result is returned. That means you can expand your binding expressions to
include pipes and other TSH-isms. The one exception is raw JavaScript is
not allowed for security reasons. (You can't use the \<tsh:cmd\> tag.)

When using more complex TSH syntax in your binding expressions you typically
have to specify separate expressions for the bind:in and bind:out aspects. A
simple bind:io rarely works as you'd expect since pipes and redirects aren't
symmetrical operations. Still, being able to use TSH pipes to refine your
binding operations gives you a lot of power.

For bind-namespaced attributes or external bind:info elements there's no extra
syntactic overhead since you can easily use separate attributes to define
each of the pipe segments independently:

    <input type="text"
        bind:in="salary | SalaryDisplay" 
        bind:out="$_ | SalaryStorage" />

In this example we've defined our input binding as a pipe where we take the
salary aspect of the current $SCOPE and pipe it through a SalaryDisplay type.
Presumably this will produce a localized string displaying the salary value.

Our output binding takes the current value (always found in $_) and pipes it
through a SalaryStorage type. In this case we can assume the SalaryStorage type 
removes any currency symbols, thousands separators, etc. and checks whether
the remaining input is a valid value for a salary (non-negative Number etc).

Replacing the element-based bind attributes with an external bind:info element
is straightforward:

    <input type="text" bind:id="salary-bind"/>

    <bind:info id="salary-bind"
        in="salary | SalaryDisplay" 
        out="$_ | SalaryStorage" />

In this example we've leveraged a bind:info element to externalize the binding
metadata. We then reference that binding specification from our input field via
the bind:id attribute. This approach lets you share common binding data across
fields.

### Binding Attributes

Binding elements have a number of attributes which can be used to describe
different types of binds. We've already seen some of these in use as standalone
attributes such as bind:in, bind:out, bind:scope, etc. Here's the full list:

- bind:id     - ID value for a bind:info element.
- bind:scope  - Binding scope expression defining $SCOPE.
- bind:in     - Inbound binding expression (model -> control).
- bind:out    - Outbound binding expression (control -> model).
- bind:io     - Bi-directional binding expression.
- bind:err    - Binding error expression (stderr -> expression).
- bind:exist  - Existence attribute to target + expression.
- bind:repeat - Repeating template $INPUT specifier.
- bind:target - Expression resolving to $BIND, the bind's target.

For a full breakdown of the bind:info element and bind attributes see
documentation on TIBET's bind namespace.


# TIBET TodoMVC

TIBET's data binding, in conjunction with signaling and routing, provide you
with the infrastructure you need to create complex web applications with a
minimum of time, effort, and maintenance overhead.

To help demonstrate how you might leverage TIBET in your development we've
documented [TIBET TodoMVC](TIBET-TodoMVC) in the form of a concrete design
blueprint describing how you can implement the TodoMVC application with TIBET.

