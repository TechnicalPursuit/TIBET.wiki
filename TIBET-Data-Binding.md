Data binding is the common term used to describe mapping fields in a model to
fields in a user interface.

In TIBET data binding is syntactic sugar for a common set of Change notification
events, specifically Change notifications between a controller and a view or a
model. If you're not familiar with Change notification as described in [TIBET
Signaling](TIBET-Signaling) you should take a few minutes to read over that
document before proceeding.

Everything you can do via binding syntax can be done using standard signaling.
TIBET's data binding sugars:

- eliminate boilerplate Change nofification handlers,
- support one-way and two-way observation and update, and
- integrate with TIBET Shell for formatting and validation.

Before we dive into data binding proper, let's review how you can use TIBET's
signaling infrastructure to effectively leverage "auto-binding" of objects based
on Change events.

# Auto-binding

As TIBET's signaling discussion outlines, changes to the UI are automatically
conveyed to responder chain objects including tags, URI controllers, and
Application controllers. This process inherently allows a model's data to be
updated in response to user events provided you handle those events in either
your tags, URI controllers, or Application controller.

Likewise, changes in model objects always utilize the current Application and
URI controllers in the responder chain. As a result you can always put Change
handler logic on any of the controllers which are in force to update your views.

For simple applications manual data binding is unnecessary, it's automatic if
you follow TIBET conventions for Change handler definition. A few examples
should help to make this a little clearer.

### Auto-Binding (UI to Controller)

Here's a simple example of observing a change notification from an input field
and updating a currentEmployee model object with the new value from the field.
We use the on:change attribute to trigger LnameChange when the field value
changes:

    <input type="text" id="lname" on:change="LnameChange"/>

We implement onLnameChange in our Application controller to handle the events:

    Application.addHandler('onLnameChange', function(s) {
      var value = s.getNewValue();
      var model = TP.uc('currentEmployee');
      model.set('lname', value);
    });

Note that we didn't need to use any kind of binding syntax in the UI. We did
remap the signal name to make it more semantic and easier to create a unique
handler for, but that's all. The connection itself is completely automatic.

### Auto-Binding (Model to Controller)

Assuming our Employee instance is tucked away in urn::currentEmployee, if we
change the model using any mutator such as set(), setSalary(), etc. a Change
signal will be triggered. Since the Application and URI controllers are in every
Change signal responder chain we can implement a handler to reflect these
changes in the UI:

    Application.addHandler('onLnameChangeOfCurrentEmployee', function(s) {
        var value = s.getNewValue();
        var field = TP.documentGetElementById(TP.UICANVAS, 'lname');
        field.setValue(value); 
    });

For this example we didn't need to edit the UI or do anything special to the
model object. We just implement the proper handler and the connection is made
automatically by the signaling infrastructure when the model signals Change.

### Auto-binding (Bi-Directional)

In our previous example we used a handler of onLnameChangeOfCurrentEmployee.
That handler defines both the event and origin of interest. What if we didn't
have the origin? In that case the handler could be called from either the model
or the UI (given our previous mapping of on:change="LnameChange"). When that's
the case we have a handler which can do both jobs at once:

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

Change notifications don't recurse. TIBET's change notification machinery won't
signal unless a true change takes place. Even so, we can keep things a little
more efficient by passing false to the set() calls to tell them not to bother
with change notification.

# Explicit Binding 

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

# Binding Scopes

A binding scope establishes a root object for any relative binding expressions
found on descendent elements.

In the form below we use TIBET's bind:scope attribute to reference our
currentEmployee value holder. Within the form we can then use just the simple
property names rather than the full URN:

    <form bind:scope="urn::currentEmployee">
      <input type="text" value="`fname`"/>
      <input type="text" value="`lname`"/>
      <input type="text" value="`phone`"/>
      <input type="text" value="`dob`"/>
      <input type="text" value="`salary`"/>
    </form>

You can nest scopes to any degree, the only caveat is that each relative path
segment must make sense as input to a series of get() calls. In the previous
example the 'fname' bind, when expanded, is equivalent to
urn::currentEmployee.get('fname'). 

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

The following code implements what's needed to support the markup:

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

In addition to their role in event responder chains your Application and URI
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
just as they are part of every event responder chain. TIBET will automatically
check Application and URI routed controllers to resolve binding expressions.

It's key to note that TIBET _does not_ check for properties, only matching get\*
methods. This ensures you provide bound data through encapsulated API rather
than through direct property access.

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

In this example TIBET will locate the employees object and iterate across it.
For each iteration the entire row and its descendent elements will be cloned to
produce a new row for each item in the employee collection.

As TIBET iterates in response to the bind:repeat attribute value it places the
current item from the model into the TIBET shell variable $\_. We reference
this variable to access the individual slots we need for each \<td\> element.

### Binding Variables

The $\_ variable is a TIBET Shell variable which is always set to the current
input data. Any time the shell is iterating the current item can be found in
$\_. An alias for $\_ is $ITEM if you prefer to use more readable names.

TIBET also maintains variables for $INDEX ($#), $FOCUS ($@), and $SELECTION
($\*) which allow you to access the current iteration index, the currently
focused item(s), and the currently selected item(s) respectively.


# CRUD Support

When dealing with the master portion of a master/detail application one
of the central questions is how to support the various CRUD methods
(Create, Retrieve, Update, Delete) which allow modifying the collection?

The short answer is through a combination of signaling and binding syntax. The
slightly longer answer is that TIBET expects a certain set of signals which are
specific to item manipulation within a collection. By ensuring that you trigger
these signals and target them at the proper model containers you can easily
process CRUD updates to your model objects.

Let's take a look at each of the four operations, starting with Create.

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

To ensure our CreateItem event targets the right model we name the model in
a bind:scope attribute. This step is critical to ensure our CreateItem event
reaches its intended target. We'll discuss model targeting in depth a bit later.

### Clone (Create From Existing)

A common operation in many tabular data sets is the creation of a new item using
an existing item as a template. TIBET supports this through a slightly different
signal, CloneItem, which takes an existing record/item identifier.

As with other CRUD method signals, you simply need to trigger the signal with
the proper payload and ensure that it targets the desired model object.

### Retrieve (aka Read)

Retrieve operations are what most binds do by default. In our examples thus far
we've identified a model and the resulting record(s) are read and processed
by whatever logic our tags and attributes imply. If the bound data source is a
scalar value its value is used directly. If it's a collection then it is treated
as a potential source for repeating content.

Retrieve expressions are processed by TIBET as access paths, paths which
essentially define a sequence of get() calls. The get() calls are rooted at
$SCOPE, a variable maintained by TIBET and adjusted to reference the current
binding scope.

While they're usually triggered implicitly, retrieve operations can also be
triggered using a RetrieveItem signal containing the record identifier being
requested (or the access path). If you want an entire collection you can use a
RetrieveItems signal.

### Update

Update operations require an existing record identifier and a new set of
values. In most cases these values are implied directly from the binding
context and no additional effort is required on your part.

In a repeating context TIBET will compute the $INDEX and $ITEM values needed to
ensure the proper item in the model is updated if the user changes the value of
a control. Since the underlying model is dynamic and the various elements may be
reordered these computations are typically done on the fly in response to Change
notifications from the repeat context.

      <tr bind:repeat="employees">
        <td><input type="text" value="`$_.fname`"/></td>
        <td><input type="text" value="`$_.lname`"/></td>
        <td><input type="text" value="`$_.phone`"/></td>
        <td><input type="text" value="`$_.dob`"/></td>
        <td><input type="text" value="`$_.salary`"/></td>
      </tr>

For updates to leaf values the $ITEM is implied by the leaf's target as well:

    <form bind:scope="currentEmployee">
      <input type="text" value="`fname`" />
      <input type="text" value="`lname`" />
      <input type="text" value="`phone`" />
      <input type="text" value="`dob`" />
      <input type="text" value="`salary`" />
    </form>

As with Retrieve, you can directly trigger an item update on a model using an
UpdateItem signal.

### Delete

Delete is similar to update in that an existing record identifier is required,
however no payload is necessary since no data is being altered. A DeleteItem
signal is all that's needed.

    <button on:activate="DeleteItem" bind:scope="employees">Delete Item</button>

This example shows a Delete button which will remove the current $SELECTION (a
list of one or more selected $ITEM(s)) from our model. Note that the $SELECTION
variable reference is implicit. When a DeleteItem event is triggered the record
specifier defaults to $SELECTION. You can target individual items using $ITEM or
any other value which specifies the records to delete.

### CRUD Handlers

To support CRUD event processing it's important that your model objects
implement one or more of:

    onCreateItem
    onCloneItem
    onRetrieveItem
    onUpdateItem
    onDeleteItem

TIBET includes a number of pre-built types which can wrap JSON and/or XML data
to provide support for the various \*Item signals used for CRUD operations. This
allows you to quickly wrap raw JSON or XML and use it to drive your UI.

    var employees = JSONContent.construct(employeeJson);

Here we create an employees object of type JSONContent which is initialized with
what is presumably raw JSON. The JSONContent wrapper returned has default
implementations for CRUD methods as well as other useful model operations.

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
"Because we're talking about \*Item signals". Recall that TIBET uses both the
event origin and event type to determine responder and dispatch policies. The
CRUD signals point to a responder policy which relies on binding scopes rather
than other objects to define its responder chain. This makes sense for those
signal types since only a viable model object should be targeted.


# Binds Impact The Responder Chain

As implied by our discussion of the bind:scope attribute, binding attributes
can alter the responder chain. 

In the absence of binding attributes only your Application and URI controller
objects are in the responder chain for Change events. If you think about it that
makes sense since a Change event from an object outside the DOM can't easily be
mapped to any particular UI control. As a result TIBET defaults the responder
chain to the objects it's sure of, Application and URI.

By adding binding attributes you're telling TIBET which parts of the UI need to
be in the responder chain for Change events.

When a Change event happens any elements with binding references which are
currently visible will be pushed into the responder chain. As a result the
Change event is ultimately delivered to the types in question for handling. The
mix of types includes each tag type for any elements in the chain as well as any
controller types which may be referenced in bind:scope declarations.

The nice thing about dispatching the Change event to the various tag types is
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
the value property most elements will simply "do the right thing".

There are three forms of value binding attribute, one for each type of bind.

##### Two-Way Binds

A two-way bind to the element's value uses the bind:io attribute:

    <input type="text" bind:io="urn::currentEmployee#lname"/>

With this syntax you can quickly do common binds for form elements where the
primary goal is to manipulate their value or content in and out of the model.

##### Read-Only Binds

A read-only bind, i.e. a bind which reads from the model but does not update the
model, can be accomplished using the bind:in attribute:

    <span bind:in="urn::currentEmployee#lname"/>

Here we've set up a read-only binding which ensures that if the currentEmployee
lname value changes the span updates. This is slightly more efficient than using
the bind:io attribute since only one set of observations/handlers is configured.

##### Write-Only Binds

You might wonder what a write-only bind would be good for. It turns out
they're useful for controls which need to trigger activity on the model without
actually setting a value. Examples include add or delete buttons which affect
individual records in a set of master records:

    <button id="add-item" bind:out="urn::employees">Add Item</button>

The bind:out attribute defines a target for the bind but doesn't set up any
observations since the control itself isn't actually reflecting any data from
the model (i.e. there's no implied RetrieveItem signal here). The binding
attribute is being used in this case purely to ensure that our model is on the
responder chain for the events triggered by this button.

### Embedded Binds

As we just mentioned, the default attribute impacted by bind:\* attributes is
the 'value' aspect of the element. Binds can also target other attributes of the
element but to do so you have to embed the binding syntax within the target
attribute in question.

For example, if we want to impact the class attribute of an element using a
bind we'd need to use something like this:

    <span class="`bind:in=messageClass`">`message`</span>

In the example above assume our span is holding some form of message. It might
be a warning, or an error, or a simple status message. The content of the
message is driven by a bind against the 'message' aspect of $SCOPE but the class
attribute value is driven by a one-way bind against the 'messageClass' aspect.

You can embed any bind:\* prefix content using this approach.

### Binding Elements

A third way to specify a bind is to use a separate bind element linked to the
target element through a bind:id attribute:

    <bind:info id="message-bind" target="@class" in="messageClass"/>

    <span bind:id="message-bind">`message`</span>

In this case we've externalized the binding information so we could potentially
drive multiple elements on the page from a single binding location. For example,
we might update both the span and a related button to acknowledge the message so
their both use the value of 'messageClass' as their class attribute.

The bind:info element's attributes include in:, out:, io:, type:, and variations
on type specific to in/out direction (in\_type:, out\_type:, io\_type). The same
attributes can be used on any element provided they use the bind: prefix.

# Full Binding Syntax

All our uses of binding syntax so far have been simple model object references,
either absolute or relative to some base URN or controller. The main reason for
that is we believe for the majority of cases you should avoid putting any more
logic in your UI since it becomes a slippery slope. You start with a tweak here,
a tweak there, and pretty soon you're writing JavaScript into your page (or some
watered down variant which amounts to the same thing).

All that said, there are times when being limited to just defining an object
reference or URN as a data source isn't sufficient or appropriate.

When nothing else will suffice you can use TIBET's full binding syntax.

### Binding Expressions are TSH Expressions

Binding expressions are actually TIBET Shell expressions. When you specify
urn::currentEmployee#lname that expression is evaluated by the shell and the
result is returned to the invoking function. That means you can expand the
complexity of your binding expressions to include pipes as well as much 
of the TSH. The one exception is that raw JavaScript sub-expressions are not
allowed for security reasons. (See the TSH discussion re: the \<tsh:cmd\> tag.)

When using more complex TSH syntax in your binding expressions you typically
have to specify separate expressions for the bind:in and bind:out aspects. A
simple bind:io rarely works as you'd expect since pipes and redirects aren't
symmetrical operations. Still, being able to use TSH pipes to refine your
binding operations gives you a lot of power.

For bind-namespaced attributes or external bind:info elements there's no extra
syntactic overhead since you can easily use separate attributes to define
each of the pipe segments independently:

    <input type="text"
        bind:in="#salary | SalaryDisplay" 
        bind:out="$_ | SalaryModel" />

In this example we've defined our input binding as a pipe where we take the
salary aspect of the current $SCOPE and pipe it through a SalaryDisplay type.
Presumably this will produce a localized string displaying the salary value.

Our output binding takes the current value (always found in $_) and pipes it
through a SalaryModel type. In this case we can assume the SalaryModel type 
removes any currency symbols, thousands separators, etc. and checks whether
the remaining input is a valid value for a salary (non-negative Number etc).

As you can see, replacing the element-based bind: attributes with an external
bind:info element containing those attributes is just as straightforward:

    <input type="text" bind:id="salary-bind"/>

    <bind:info id="salary-bind"
        in="#salary | SalaryDisplay" 
        out="$_ | SalaryModel" />

In this example we've simply leveraged a bind:info element to externalize the
binding metadata. We then reference that potentially shared binding data from
our input field via the bind:id attribute.

### Embedded JSON Syntax

When you're dealing with an embedded bind in an attribute you have to use a
slightly different syntax, effectively embedded JSON, to contain the various
attributes and their values.

The specific JSON used resembles:

    {
      "in": "TIBET Shell expression for the bind:in attribute",
      "out": "TIBET Shell expression for the bind:out attribute",
      "scope": "data source name, URL, or other scope specifier",
      "type": "optional validator for inbound pipeline (in:)"
    }

For example:

    <input type="text"
        value='`{
          "in": "#salary | SalaryDisplay",
          "out": "$_ | SalaryModel"
        }`'
    />

Note that to avoid problems with embedded double-quotes required by JSON when
you use the full binding syntax you typically use single-quoted attributes.


<a id="formattersandvalidators" href="#"></a>
# Formatters and Validators

As some of our examples demonstrate, it's a common requirement for UI elements
to display data in a user-friendly form which may differ from the data
representation of their model/source.

Likewise, it's common to want to offer users a wide variety of input formats
while ensuring that the data ultimately meets a specific set of requirements so
that it can be applied to the model in the correct format.

The approach we'd normally suggest for these cases is to combine custom tags
which can perform precise data adaptation and formatting operations with the
right view model objects. This approach results in the creation of logic
that's reusable across multiple applications.

If you require something more lightweight you can specify formatters and
validators in your input and output bindings or via additional attributes.

### Inbound Formatters

Inbound formatters are technically a chain of one or more types whose goal is to
transform data flowing from the model to the control into a display value. In
conjunction with source data binding, an inbound formatter definition allows you
to adapt your model data to the specific needs of a control object.

If you were to visualize the data flow in UNIX pipe form you'd have:

    Model.data | Formatter > Control

The control is implied by the bound attribute's element so we can simplify to:

    Model.data | Formatter 

In concrete terms this translates into:

    <input type="text" id="salary-field" value="`#salary | SalaryDisplay`"/>

After our discussion of the full binding syntax you may have noticed this
example doesn't use value="`bind:in=#salary | SalaryDisplay`". It turns out 
inbound formatters are the most common variant so TIBET assumes bind:in when a
pipe is detected in the binding expression and no prefix is provided. When no
prefix and no pipe symbol are detected bind:io is the default prefix.

### Outbound Formatters

An outbound formatter is technically a chain of one or more types whose goal is
to transform the user-provided data into something a model can accept.

As before, if you visualize the data flow in UNIX pipe form you have:

    Control | Formatter > Model.data

Since the control is implied by the bound attribute's element we simplify to:

    $_ | Formatter > Model.data

TIBET optimizes and sugars for the inbound formatter case but as soon as we need
an outbound formatter we have to use the full binding syntax:

    <input type="text" id="salary-field"
      value='`{
        "in": "#salary | SalaryDisplay",
        "out": "$_ | SalaryModel"
      }`'
    />

The emphasis on inbound formatters rather than outbound formatters in terms of
syntactic sugar is driven in part by our feeling that an outbound formatter
is easy to abuse as a form of model data validation. The better way to handle
such validation is to place the actual logic in the model itself, or perhaps in
a custom tag built specifically to process data for a particular type of model.

### Validators

Every bind has two endpoints, one in the model and one in the UI. The data at
each of these endpoints can be constrained to a type as desired.

If the type applies to the value attribute of the tag you can use the xsi:type
attribute from XMLSchema to point to either an XMLSchema type or TIBET Type:

    <input type="phone" xsi:type="Phone" id="phone-field" value="`#phone`"/>

In the example above we've added type-checking to a phone number field. The
type="phone" attribute ensures we get a phone-number input control, but we use
xsi:type to ensure if the user types in a value we explicitly type-check it.

Type checks driven by xsi:type attributes affect the user input _before_ any
other binding logic is applied. In a sense xsi:type implies a binding expression
similar in effect to:

    Validator | $_

The user's input is run through the type check and if it fails the user's input
is invalid. TIBET signals that fact so your controls can take the appropriate
action. You can choose whether the input should be cleared, flagged, etc.

### Default Formatters and Validators

You can constrain a field to a type without any other binding-related actions.
When you use this approach you get the default formatter and validator behavior
of the type in question.

    <input type="text" id="salary-field" xsi:type="Salary" />

In this case TIBET automatically invokes the Salary type in a generated set of
in: and out: pipes such that the formatInboundValue and formatOutboundValue
methods of the Salary type are invoked. This means you can quickly create smart
fields by creating smart formatter/validator objects you attach via xsi:type.

### Directional Validators

When the attribute being validated isn't the value attribute, or your validation
checks are not symmetrical around a single type, you must use binding syntax.

For example:
 
    <input type="text" id="salary-field"
      value='`{
        "in": "#salary | SalaryDisplay",
        "out": "$_ | SalaryModel",
        "type": "Salary"
      }`'
    />

The 'type' attribute in our embedded JSON is effectively a bind:type attribute.
This attribute impacts both in: and out: pipelines. You can alternatively use
io\_type, in\_type, and out\_type as needed to specify a validator to use.

# Model Item Properties

The XForms specification has generally fallen out of favor but it does
provide some valuable use cases to consider when dealing with data binding,
models, and submission of model data to a server or other persistent store.

One area of interest is what XForms refers to as Model Item Properties or MIPS,
essentially metadata for individual fields within the model. In XForms this
model item metadata includes the following properties:

- type
- constraint
- p3ptype
- calculate
- readonly
- required
- relevant

XForms relied entirely on XML for model data making some of these MIPs seem 
unnecessary in a JavaScript context. However, the underlying use cases remain
valid regarding how model data should interact with your display and submission
processes.

### Type & Constraint

The type and constraint MIPs relate to data validation at the model. In a
JavaScript environment we consider these to be the purview of your model's
setter(s). That's the essence of encapsulation. Don't let your model accept
bad data.

You can use TIBET's [formatters and validators](#formattersandvalidators)
support within binding expressions to provide simplified data validation
however this is not a substitute for ensuring your model does its own checks.

### Calculate

The calculate MIP provided XForms with a means by which properties could have
computed values. As with type and constraint, in JavaScript computed properties
are easy to support through the use of well-designed setters and/or getters.

As with type and constraint you can leverage TIBET's binding expressions,
which are essentially TSH expressions, to perform limited computation. A more
maintainable design should rely on a properly encapsulated model type however.

### P3PType

The P3P (Platform for Privacy Preferences Project) type MIP was intended as a
means for protecting user data which might be of a private nature. We don't
support this property in TIBET since it has effectively been ignored outside of
Internet Explorer.

### Readonly, Required, Relevant

The remaining three MIPS, readonly, required, and relevant, are used extensively
to drive UI in modern web applications.

##### Readonly


##### Required


##### Relevant




# TIBET TodoMVC

TIBET's data binding, in conjunction with signaling and routing, provide you
with the infrastructure you need to create complex web applications with a
minimum of time, effort, and maintenance overhead.

To help demonstrate how you might leverage TIBET in your development we've
documented [TIBET TodoMVC](TIBET-TodoMVC) in the form of a concrete design
blueprint describing how you can implement the TodoMVC application with TIBET.

