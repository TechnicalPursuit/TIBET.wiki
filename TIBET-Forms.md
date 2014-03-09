## Introduction

TIBET's forms capability builds on top of the TIBET templating, signaling and
data binding.

## Model Item Properties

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

Note that it is completely up to the control in question to utilize these any
way it wants to. The TIBET framework comes with matching types for all of the
HTML controls that implement behavior that makes sense for those controls.


### Type

Hopefully our discussion of formatters and validators shows you how to address
the 'type' MIP in TIBET both for models and controls.

To recap, you can use an `xsi:type` attribute to map to an XMLSchema type,
a `ui:type` attribute to reference a TIBET type for validation, or a Content
type wrapper plus an XML or JSON schema to manage model data integrity.

```xhtml
<!-- Using xsi:type -->
<input type="text" xsi:type="xs:decimal"/>

<!-- Using ui:type -->
<input type="text" ui:type="APP.SalaryType"/>
```

### Constraint

There are a number of constraints which can make more complex forms easier to
construct. These constraints tend to fall into a small set of common categories.
Some are limits, like the min/max-length attributes from HTML. Others involve
comparisons between fields (or by inference their underlying models).

TODO: Talk about how these are 'user-interface' level constraints which work
with the storage formatter (maybe?) - not 'model' level constraints which
operate afterwards.

##### Limits

Common limit constraints which can make forms more functional include:

- `ui:min-length`: control value (usually text)'s length must be at least be N

```xhtml
<!-- A static value -->
<input type="text" ui:min-length="25"/>
<textarea ui:min-length="25">Some content</textarea>

<!-- A templated value -->
<input type="text" ui:min-length="{{commonUI.fieldMinLength}}"/>
<textarea ui:min-length="{{commonUI.fieldMinLength}}">Some content</textarea>

<!-- A bound value -->
<input type="text" ui:min-length="{{{fieldMinLength}}}"/>
<textarea ui:min-length="{{{fieldMinLength}}}">Some content</textarea>

<!-- A custom control -->
<xctrls:input ui:min-length="25"/>
```

- `ui:max-length`: control value (usually text)'s length may not exceed N

```xhtml
<!-- A static value -->
<input type="text" ui:max-length="25"/>
<textarea ui:max-length="25">Some content</textarea>

<!-- A templated value -->
<input type="text" ui:max-length="{{commonUI.fieldMaxLength}}"/>
<textarea ui:max-length="{{commonUI.fieldMaxLength}}">Some content</textarea>

<!-- A bound value -->
<input type="text" ui:max-length="{{{fieldMaxLength}}}"/>
<textarea ui:max-length="{{{fieldMaxLength}}}">Some content</textarea>

<!-- A custom control -->
<xctrls:input ui:max-length="25"/>
```

- `min-selected`: control or group must have at least N selected items

```xhtml
<!-- A static value -->
<label for="alphabetSelect">Select at least 2</label>
<select id="alphabetSelect" size="5" multiple="multiple" ui:min-selected="2">
    <option value="A">This is option A</option>
    ...
</select>

<!-- A templated value -->
...
<select id="alphabetSelect" size="5" multiple="multiple" ui:min-selected="{{commonUI.selectMinSelected}}">
...

<!-- A bound value -->
...
<select id="alphabetSelect" size="5" multiple="multiple" ui:min-selected="{{{selectMinSelected}}}">
...

```
- `ui:min-selected`: control or group must have at least N selected items
- `ui:max-selected`: control or group may have no more than N selected items
- `ui:min-value`: control value must be equal-to-or-greater-than N
- `ui:max-value`: control value must be less-than-or-equal-to N

Note that value-related min/max constraints should work for all ordinal data
types which includes numbers, dates, times, durations, etc).

##### Comparisons

There are a number of interesting use cases found in common web forms. For
example, email addresses are often entered twice, leading to a requirement that
two fields share a value (even though they're not bound to the same model).
Common comparisons include:

- `ui:equal-to`: value of a control is equal to value of another control
- `ui:nequal-to`: values of a control is not equal to value of another control
- `ui:unique`: value of a control is unique across values on the page. 
- `ui:more-than`: value of a control is 'more than' the the value of another
  control
- `ui:less-than`: value of a control is 'less than' the the value of another
  control

Note that these values can be applied to a variety of ordinal values such as:

- Number
- Date
- Time
- Duration

##### Conditions

A few special "matchers" relate to particular control types and their common
usage. For example, file pickers often need constraints such as "pick an image
(jpg, gif, png)" or "must be a pdf". The platform file selection controls have
no means by which to enforce such constraints so they must be placed on the
field tied to the picker. The HTML5 `pattern` attribute is one way to provide
this. It's likely that shorthand for common patterns will need to be added over
time to minimize the chance for errors in specifying patterns however.

### Calculate

The calculate MIP provided XForms with a means by which model values could be
computed. As you might infer since binding expression are TSH expressions you
can perform limited amounts computation in binds:

```xhtml
<input type="text" id="tax-field" value="`subtotal * tax_rate`"/>
```

TSH, at least the new/improved TSH 5.0, can process basic math and boolean
operations along with parenthesis for specifying precedence:

- addition (+)
- subtraction (-)
- multiplication (*)
- division (/)
- modulo (%)
- not, or, and, xor
- eq, ne, gt, lt, ge, le
- empty?
- true?
- false?
- undef?
- null?

If you need more complex computation logic we recommend implementing a setter or
a lazy getter on a view model, adapter, or custom tag so you can take advantage
of the full compute power available via JavaScript.

### P3PType

The P3P (Platform for Privacy Preferences Project) type MIP was intended as a
means for protecting user data which might be of a private nature. This MIP has
since been deprecated in XForms 2.0 and is unsupported.

### Readonly

Controls which are readonly often rely on CSS provided by the user-agent (aka
Browser) which causes them to render in a way which communicates that they
cannot be updated. This often takes the form of a grayed-out appearance.

The `readonly` state itself is an existence attribute in HTML5 so we need to
manage that particular property via external binds. When the native UI
rendering is insufficient you may want to rely on TIBET's `pclass:readonly`
attribute instead. This latter attribute provides you with a way to tell a TIBET
control that it's readonly without any built-in CSS implications.

In more advanced forms controls may require a completely different collection
of markup to be rendered when the control is read-only. This scenario can be
managed through the use of custom tags which are aware of the `readonly` state
and implement `renderReadonly()` coupled with state-specific CSS for the
control.

### Required

The `required` attribute of HTML5 is an existence attribute, meaning it's best
to manage it via an external binding element or by using TIBET's
`pclass:required` attribute instead.

In advanced forms the logic behind whether a particular control's value is
required can be extremely complex. To make matters worse, advanced forms are
often 'advanced' because they coordinate multiple controls in just such a
fashion.

Some examples of variations on required state are:

##### require a particular control to have a value

```xhtml
<!-- A static value -->
<input type="text" ui:required="true"/>
<textarea ui:required="true">Some content</textarea>

<!-- A templated value -->
<input type="text" ui:required="{{commonUI.isRequired}}"/>
<textarea ui:required="{{commonUI.isRequired}}">Some content</textarea>

<!-- A bound value -->
<input type="text" ui:required="{{{isRequired}}}"/>
<textarea ui:required="{{{isRequired}}}">Some content</textarea>

<!-- A custom control -->
<xctrls:input ui:required="true"/>
```

- require all controls in a group to have a value
```xhtml
<span ui:required="all">
    <input type="text"/>
    <input type="text"/>
</span>
```

- require all visible controls to have a value

```xhtml
<span ui:required="all-visible">
    <input type="text"/>
    <input type="text"/>
</span>
```

- require one from a set of discrete values (think 'radio' or checkboxes)

```xhtml
<span ui:required="any">
    <input type="radio"/>
    <input type="radio"/>
    <input type="radio"/>
</span>
```

```xhtml
<!-- At least one is required, but only 3 can be selected -->
<span ui:required="any" ui:max-selected="3">
    <input type="checkbox"/>
    <input type="checkbox"/>
    <input type="checkbox"/>
    <input type="checkbox"/>
</span>
```

- require either no fields, or all fields to have a value

```xhtml
<!-- None are required but if one in the group has a value, then they all must -->
<tr ui:required="none-or-all">
    <td><input type="text"/></td>
    <td><input type="text"/></td>
    <td><input type="text"/></td>
    <td><input type="text"/></td>
</tr>
```

With multiple groups of controls we may also see cases which:

- require a selection (or value) from group 'a' or group 'b'
- require a selection (or value) from group 'a' and group 'b'

More cases are clearly possible.

Attributes leveraging the `ui:` namespace/prefix support most of the common
cases you're likely to encounter. When those are insufficient you can delegate
to a controller type instead.

### Relevant

The HTML5 specification failed to bring across the `relevant` attribute from
XForms, which is a shame since it's such a common behavior in modern web UI.

When a control isn't relevant a typical design choice is to hide that control.
Alternatively, some UI designers choose to enable/disable controls when they're
relevant/irrelevant. Either way, reflecting relevancy is central to a lot of
modern UI design.

Relevancy can be driven by virtually any combination of comparison, calculation,
and field value. A common example is whether an SSN field is needed based on
whether the user checks that they are a U.S. Citizen. Similar examples abound.

You can use binding expressions coupled with TIBET's `pclass:irrelevant`
attribute to manage most of the simple cases. Note that, like `disabled` and
`readonly`, the attribute is actually describing the 'inverse case' from the
default. By default we assume elements are relevant. We only add the attribute
when they are clearly not relevant.

For more complex cases the best approach is to leverage TIBET's
`pclass:relevant` attribute and bind it to an underlying computation engine,
preferably one which includes state-machine awareness to keep your form logic
modularized and reusable.

### Enabled/Disabled

Not strictly a MIP, a control's enabled/disabled state is typically related to
whether the control is a) relevant, b) readonly. There are a wide variety of use
cases here. Just be aware that TIBET treats enabled/disabled as a unique state,
not as something immediately implied by `relevancy`, `readonly`, or a
combination of the two.

### Valid/Invalid

Any circumstance in which a type or constraint MIP fails will cause a field to
be considered 'invalid'. This state can also occur if data feeding a calculate
or similar expression raises an exception. 

As with the other HTML5 existence attributes you can choose to use TIBET's
`pclass:invalid` attribute rather than the built-in attribute so you retain a
bit more control over how you handle invalid control values.

-------------------

ui:equal-to, ui:nequal-to -> takes a list of ids to either be equal to or not
equal to

tibet:group

    - Any element can belong to one or more groups:
        <... tibet:group="foofy fluffy"...>

    - Groups 'override' definitions given via hierarchy of:

        - tibet:required,
        etc etc

tsh:uri

