Data binding is the common term used to describe mapping fields in a model to
fields in a user interface. In TIBET this functionality builds heavily on Change
notification as described in [TIBET Signaling](TIBET-Signaling). You should be
familiar with that subsystem to get the most out of the discussion that follows.

# Auto-binding via Responders

As the signaling discussion of responder-chain processing outlined, changes to
the UI are automatically conveyed to responder chain objects including tags,
URI controllers, and application controllers. This process inherently allows
a model's data to be updated in response to user events provided you handle
those events in either your tags, URI controllers, or application controller.

Likewise, changes in model objects always utilize the current Application and
URI controllers in the responder chain. As a result you can always put Change
handler logic on any of the controllers which are in force for the current
application and URI subset to update your views.

For simple applications manual data binding is unnecessary. It's automatic.

### Auto-Binding (UI to Controller)

Here's a simple example of observing a change notification from an input field
and updating our currentEmployee model with the new value from the field.

In the markup:

    <input type="text" id="lname" on:change="LNameChange"/>

In the code:

    Application.addHandler('onLNameChange', function(s) {
      var value = s.getNewValue();
      var model = TP.uc('currentEmployee');
      model.set('lname', value);
    });

Note that we didn't need to use any kind of binding syntax in the UI. We did
remap the signal name to make it more semantic and easier to create a unique
handler for, but that's all. The connection itself is completely automatic.

### Auto-Binding (Model to Controller)

Handling change notifications coming from a model is just as easy.

Assuming our Employee instance is tucked away in urn::currentEmployee if we
change that object using any mutator such as set(), setSalary(), etc. a Change
signal will be triggered. Since the Application and URI controllers are in every
responder chain we can implement a handler to reflect these changes to the UI:

    Application.addHandler('onLNameChangeOfCurrentEmployee', function(s) {
        var value = s.getNewValue();
        var field = TP.documentGetElementById(TP.UICANVAS, 'lname');
        field.setValue(value); 
    });

As with our previous example, we didn't need to edit the UI or do anything
special to the model object. We just implement the proper handler and the
connection is made automatically by the signaling infrastructure. The only
adjustment here is that we added an origin to our handler name to be sure we're
handling events originating in the model rather than the field.

### Auto-binding (Bi-Directional)

In our previous example we used a handler of onLNameChangeOfCurrentEmployee.
That handler defines both the event and origin of interest. What happens if we
didn't have the origin? In that case the handler could be called from either the
model or the UI (given our previous mapping of on:change="LNameChange"). When
that's the case we have a handler which effectively can do both jobs at once:

    Application.addHandler('onLNameChange', function(s) {
        var value = s.getNewValue();
        var field = TP.documentGetElementById(TP.UICANVAS, 'lname');
        var model = TP.uc('currentEmployee');
        
        // Pass false as the final parameter, turning off notifications.
        model.set('lname', value, false);
        field.setValue(value, false); 
    });

In this case we've implemented a handler which automatically updates both the
model and the UI any time a change to LName occurs, regardless of its source.
The notifications won't "cycle" since TIBET's change notification machinery
won't actually signal unless a true change takes place. Even so, we can keep
things a little simpler and more efficient by passing false to the set() calls
to tell them not to bother with change notification.

# Explicit Binding 

If you look at the code in the previous examples you start to see a common
pattern of getting a value, getting an object, and setting the object's value.
This pattern is so common that unless you're going to perform some kind of data
validation and/or data formatting/parsing process in your handlers it's more
efficient to use a lighter-weight binding syntax on your UI fields.

TIBET's binding syntax resembles templating syntax in that you are identifying
the locations on the page which will receive dynamic data. The difference is
that binding syntax sets up an ongoing observation of the data source while
templating performs a one-time splicing operation.

In TIBET the character used to signal an expression to be processed is the
&grave; symbol (\`). This symbol represents inline command expansion in the
TIBET Shell (and in many UNIX shells) and is a natural fit for binding.

Note that TIBET's binding syntax doesn't conflict with your use of templating
syntax for pages using handlebars ({{var}}) or similar bracketed syntax.

Expressions processed by the binding subsystem are simplified TIBET Shell
expressions, which means you have a fair amount of flexibility in specifying
your data sources. One common approach is to refer to a URN containing data.

Using a URN, a simple bind of the current employee's last name might be:

    <input type="text" value="`urn::currentEmployee#lname`"/>

You can also place the binding syntax outside of an element as in:

    <span>`urn::currentEmployee#lname`</span>

In this latter case we've effectively created a read-only bind since there's no
means by which the user can edit the span's content. Nevertheless, if the value
of urn::currentEmployee#name were to change the span would be updated. 

The examples we've used so far effectively bind to an absolute path since our
URN contains everything we need to know to find the data. We can also bind in
a more relative fashion using binding scopes.

# Binding Scopes

In our previous master/detail example we'd likely have an entire suite of
fields, all of which are displaying a different property of our current
employee. It would be nice if we didn't have to repeat the currentEmployee
portion of the bind for every field in the detail form. That's one of the
features of using a binding scope.

TIBET lets you scope a set of binding expressions using a simple attribute:
 
    <form bind:scope="urn::currentEmployee">
      <input type="text" value="`fname`"/>
      <input type="text" value="`lname`"/>
      <input type="text" value="`phone`"/>
      <input type="text" value="`dob`"/>
      <input type="text" value="`salary`"/>
    </form>

In this case TIBET will evaluate each binding expression against the object
referenced as the bind:scope for the enclosing form. You can nest scopes to any
degree necessary, the only caveat is that each partial (aka relative) path
segment must make sense if you were to build them up as a series of get() calls.
For our example we're effectively combining urn::currentEmployee and 'fname' to
arrive at a fully-expanded form of urn::currentEmployee.get('fname'). 

### Automatic Scopes

In addition to their role in event responder chains, TIBET also leverages the
current URI controllers and the Application controller as binding scopes. In
other words binds can automatically rely on controllers to provide their data.

Let's assume we want an input field which takes a currentScreen identifier (a
name or number for a screen the user wants to display). We can configure this
easily with a simple combination of UI and controller syntax.

In the UI:

    <input type="text" value="`currentScreen`"/>

In our code:

    Application.addTypeMethod('getCurrentScreen', function() {
      return this.computeCurrentScreen();
    });

Note that the bind in the UI merely mentions the value 'currentScreen'. TIBET
responds to this by looking on the responder chain for any object which can
provide that data.

The URI type typically checks for a URN when asked for data relative to a bind.
In this case 'currentScreen' isn't referencing a URN (or ID) so that check
fails and the process continues on to the next controller in the chain.

When processing binds the various Controller types, of which Application is one,
are checked for matching getters. If one is found the binding is resolved and
from that point forward any Change signals related to the currentScreen value
will trigger invocation of the getter and a corresponding UI update. It's key to
note that TIBET _does not_ check properties, only encapsulating getters.

# Repeating Binds

So far we've focused on the detail portion of our master/detail example. What
about the master portion? How do we go about generating a set of repeating
elements from a data model?

You mark a set of repeating fields using the bind:repeat attribute:

    <table>
      <tr>
        <th>Lastname</th>
        <th>Firstname</th>
        <th>Phone</th>
        <th>Date Of Birth</th>
        <th>Salary</th>
      </tr>
      <!-- bound TR element (and children) will be cloned once per item -->
      <tr bind:repeat="employeeJson.records">
        <td><input type="text" value="`$_.fname`"/></td>
        <td><input type="text" value="`$_.lname`"/></td>
        <td><input type="text" value="`$_.phone`"/></td>
        <td><input type="text" value="`$_.dob`"/></td>
        <td><input type="text" value="`$_.salary`"/></td>
      </tr>
    </table>

As TIBET iterates in response to the bind:repeat attribute value it places the
current item into the TIBET shell variable $_. We can reference this variable to
access the individual slots we need for each \<td\> element.

# Binds Are Responder Chain Updates

In the absence of binding attributes only your Application and URI controller
objects are in the responder chain for Change events. If you think about it that
makes some sense given that a Change event from a random object outside the DOM
can't easily be mapped to any particular UI control. As a result TIBET simply
defaults the responder chain to the objects it's sure of, Application and URI.

By adding binding attributes you're telling TIBET that there are specific parts
of the UI which _do_ need to be part of the responder chain for Change events.

When a Change event happens any elements with binding references which are
currently visible will be pushed into the responder chain. As a result the
Change event is ultimately delivered to the tag types in question for handling.

The nice thing about dispatching the Change event to the various tag types is
that, regardless of how complex a particular widget might be, the tag type is
always the smartest component regarding the proper response to state changes.

There's a lot to consider when updating a UI control or a model that goes beyond
simply setting or getting a value property. TIBET's tags-are-types approach lets
each tag manage its requirements in a comprehensive yet encapsulated fashion.

# Full Binding Syntax

All our uses of binding syntax so far have been simple model object references,
either absolute or relative to some base URN or controller. The main reason for
that is we believe for the majority of cases you should avoid putting any more
logic in your UI since it becomes a slippery slope. You start with a tweak here,
a tweak there, and pretty soon you're back to writing JavaScript into your page
(or some watered down variant which amounts to the same thing).

All that said, there are times when being limited to just defining an object
reference or URN as a data source simply isn't enough.

When nothing else will suffice you can use TIBET's full binding syntax which is
essentially embedded JSON describing various aspects of the bind. Common keys in
the full syntax include: in, out, src, and type.

    {
      "in": "a TIBET Shell expression defining input formatting pipeline",
      "out": "a TIBET Shell expression defining output formatting pipe",
      "src": "a data source name, URL, or other specifier in scope",
      "type": "an XML Schema or TIBET type to use for UI type checking"
    }

To utilize this syntax you embed it as in:

    <input type="text" id="salary-field"
      value='`{
                "src" : "urn::currentEmployee",
                "type" : "Currency",
                "out" : "#salary | Salary",
                "in" : "Salary > #salary"
      }`'/>

Note that to avoid problems with embedded double-quotes required by JSON when
you use the full binding syntax you typically use single-quoted attributes.

### Binding Elements

If embedded JSON isn't appealing you can also use an external bind:info element:

    <bind:info id="bind1" src="urn::currentEmployee" type="Currency"
        in="..." out="..."/>

    <input type="text" id="salary-field" bind:id="bind1"/>

This is a nice alternative which avoids messy attribute syntax and which also
allows common binds to be reused across a set of fields. As you might note, this
makes use of TIBET's built in custom 'bind' namespace and its related info tag.

# Formatters

It's a common requirement for UI elements to display data in a user-friendly
form which may differ from the data representation of their model/source.

An example might be a currency value where the display includes a currency
symbol, thousands separator, and 2 digits of decimal precision while the
underlying data source simply holds a Number.

Likewise, it's common to want to offer users a wide variety of input formats
while ensuring that the data ultimately meets a specific set of requirements so
that it can be applied to the model in the correct format.

The approach we'd normally suggest for these cases is to combine custom tags
which can perform precise data adaptation and formatting operations with the
right "view model" objects. This approach results in the creation of logic
that's reusable across multiple applications.

When custom tags and view models don't match your needs you can use formatters.

### Output Formatters

Output formatters are technically a chain of one or more types whose goal is to
transform data flowing from the model to the control into a display value. In
conjunction with data binding, an output formatter definition allows you to
adapt your model data to the specific needs of a control object.

If you were to visualize the data flow in UNIX pipe form you'd have:

    Model.data | OutputFormatter > Control

The control is implied by the bound attribute's element so we can simplify to:

    Model.data | OutputFormatter 

In concrete terms this translates into:

    <input type="text" id="salary-field" value="`#salary | Salary`"/>

In the example here we're piping the salary data value through a Salary type to
format the result. This piping operation uses the [TIBET Shell](The-TIBET-Shell)
to perform the transformation. You can create more complex formatting operations
by adding more formatters or by using other aspects of TSH syntax.

After our discussion of TIBET's full binding syntax you probably noticed that
this particular example doesn't use {"out":"#salary | Salary"} as you might
expect. That's because output formatters are considered common enough that we
treat them as the default behavior and sugar accordingly.

### Input Formatters

An input formatter is technically a chain of one or more types whose goal is to
transform the user-provided input value(s) into something a model can accept.

As before, if you visualize the data flow in UNIX pipe form you have:

    Control | InputFormatter > Model.data

Since the control is implied by the bound attribute's element we simplify to:

    InputFormatter > Model.data

TIBET optimizes and sugars for the output formatter case but as soon as we start
to use an input formatter we have to use the full binding syntax:

    <input type="text" id="salary-field"
      value='`{"out":"#salary | Salary", "in":"Salary > #salary"}`'/>

The emphasis on output formatters rather than input formatters in terms of
syntactic sugar is driven in large part by our feeling that an input formatter
is easy to abuse as a form of model data validation. The better way to handle
such validation is to place the actual logic in the model itself, or perhaps in
a custom tag built specifically to process data for a particular type of model.

# Validators

Every bind has two endpoints, one in the model and one in the UI. The data at
each of these endpoints can be constrained to a type as desired but only the UI
endpoint has sugaring. We assume that if your model needs to ensure fields match
certain values it has appropriate setters to provide such type checking.

For UI endpoints you can use a couple of approaches to define a type. If the
type applies to the value attribute of the tag you can use the xsi:type
attribute from XMLSchema to point to either an XMLSchema type or TIBET Type:

    <input type="phone" xsi:type="Phone" id="phone-field" value="`#phone`"/>

In the example above we've added type-checking to a phone number field. The
type="phone" attribute ensures we get a phone-number input control, but we can
ensure if the user types in a value we explicitly type-check it as well.

If the UI endpoint you're trying to type-check isn't the value attribute you
must use a bind.

Via pipe through a formatter/validator type:

    <t:sometag count='`#counter | Number`'/>

Via explicit type-check specification: 

    <t:sometag count='`{"src": "#counter", "type": "Number"}`'/>

Note that in the first example we're leveraging pipe syntax. This works because
TIBET's response to piping in this fashion is to invoke a method on Number which
takes the #counter value as input. If that method fails to parse the inbound
value then we can infer the inbound value is not a viable Number representation.

As mentioned earlier, TIBET makes no attempt to sugar type validations from the
UI toward the model. This is by design since we want to encourage the use of
intelligent models rather than dumb data. While there's an appeal to mapping
directly from JSON or XML to a UI control once you have true formatting and
validation requirements TIBET pushes you toward putting that in your model, not
in random areas of your user interface where it's difficult to test and reuse.

