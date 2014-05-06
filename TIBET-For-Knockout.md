## Introduction

Knockout is a popular data-binding and templating library. This document is
intended for those who have experience with Knockout and are looking to leverage
similar functionality in TIBET.

### Observables

Knockout has the notion of 'observables' - properties (or 'aspects') of an
object that notify observers when they change. This is a key notion in true MV*
frameworks as originally implemented in the early 1980's. In Knockout, you use a
special syntax (function invocation with the aspect name as the function name
`.firstName()` or `.firstName('Bill')`) to get or set the aspect of the object.

TIBET works somewhat similarly except:

-   In TIBET, it's not necessary to create 'observables' as Knockout thinks of
them. This is because, in TIBET, every object is observable.
-   In TIBET, you use `.get()` and `.set()` instead of functions named the same 
as the observable aspect (i.e. `.get('firstName')` or `.set('firstName',
'Bill')`.

#### Simple observables

One key difference from Knockout and TIBET is that in TIBET, you are always
dealing with a type of some sort. Let's define one here:

```js
TP.lang.Object.defineSubtype('APP.Person');
APP.Person.Inst.defineAttribute('firstName');
APP.Person.Inst.defineAttribute('lastName');
```

Assume that you have the following data source object registered as the resource
of a URN (a very typical pattern in TIBET is to use URIs - URNs for local data
and URLs for remote data - to hold observable data sources):

```js
//  Create an instance of APP.Person
var newPerson;
newPerson = APP.Person.construct();
newPerson.set('firstName', 'Bob');
newPerson.set('lastName', 'Smith');

//  NB: TP.uc() is a shortcut for TP.core.URI.construct() and the
//  'urn::myNewPerson' URN syntax is a TIBET-specific shortcut for
//  'urn:tibet:myNewPerson'
TP.uc('urn::myNewPerson').setResource(newPerson);
```

Then, to propagate changes to the data source object, you use the standard
`.set()` method that all objects inherit:

```js
//  This will automatically update any observers of 'tibet::myNewPerson'
newPerson = TP.uc('tibet::myNewPerson').getResource();
newPerson.set('firstName', 'Bill');
```

Note that there is also no need to call a method like `applyBindings`. This is
done automatically for you by the system simply by setting up the proper
observations.

To set up an observation in markup use binding syntax. For more
information on data binding, see [Data Binding](TIBET-Data-Binding).

```xml
The name is <span>{{{urn::myNewPerson#tibet(firstName)}}}</span>
```

To set up the same observation in code, you can do the following:

```js
newPerson = TP.uc('tibet::myNewPerson').getResource();
//  This assumes that myObserver is an instance of a type that has a
//  'handleLastNameChange' method on it.
myObserver.observe(newPerson, 'LastNameChange');
```

Note that it is also possible for myObserver to have a handler for just
'Change' (i.e. a `handleChange()` method) that will be invoked whenever *any*
aspect of `newPerson` changes. Because myObserver has subscribed for
notifications about `lastName`, it will also receive those notifications.

##### Explicit change notification.

It is possible in TIBET to explicitly force a change notification by using the
`.changed(...)` message. If no arguments are supplied, the whole object itself
is assumed to have changed. If one argument is supplied, that will be used as the
aspect that changed and will alter the name of the Change notification used:

```js
//  The 'whole object' changed
newPerson.changed();
//  The 'lastName' aspect of the object changed
newPerson.changed('firstName');
```

##### Setting values without triggering Change notification

It is possible in TIBET to set values on an object without triggering Change
notification. To do this, pass a `false` as the third parameter to the
`.set(...)` call.

```js
newPerson.set('firstName', 'Bill', false);
```

##### Suspending notification

It is possible to suspend Change notification in TIBET by using the
`.shouldSignalChange()` message to an object.

```js
newPerson = TP.uc('tibet::myNewPerson').getResource();

//  Disable notification
newPerson.shouldSignalChange(false);
...
//  Re-enable notification
newPerson.shouldSignalChange(true);
```
### Computed observables

In TIBET, it is also possible to have 'computed observables' like Knockout.
Again, your code will be structured differently in that in TIBET you're always
dealing with a type and methods.

Assume that you have installed a getter for the `fullName` aspect:

```js
APP.Person.defineMethod('getFullName',
function() {
    return this.get('firstName') + ' ' + this.get('lastName');
});
```

Unlike Knockout, TIBET does not build a 'dependency graph' as this method
executes (a dependency graph is an internal data structure that would tell the
system that whenever `firstName` or `lastName` changes, that `fullName` can be
considered to have changed as well). While great for small applications, this
automatic behavior can become problematic to control for larger apps. Therefore,
TIBET gives you more control by using standard Change notification.

Although we could do this using the standard `.observe(...)` method to set up
all of the observations between objects, TIBET provides the `addDependencyTo`
method as 'sugar' to make it easy to set up in your type's `init` method:

```js
APP.Person.Inst.defineMethod('init',
function() {
    this.callNextMethod();
    ...
    this.addDependencyTo('fullName', this, 'firstName');
    this.addDependencyTo('fullName', this, 'lastName');
    ...
    return this;
});
```

Note that by doing it this way, we can supply a different object to depend on
as well (the `this` reference can be replaced with a reference to another
object).

To remove an aspect dependency mapping use `.removeDependencyFrom(...)`:

```js
this.removeDependencyFrom('fullName', this, 'firstName');
```

##### Setting computed observables

It is also possible in TIBET to have 'writeable' computed observables. To do
this, supply an implementation of the necessary 'setter' method:

```js
APP.Person.defineMethod('setFullName',
function(value) {
    var lastSpacePos;

    if (!TP.isString(value)) {
        return this.raise(
            'TP.sig.InvalidParameter', arguments, 'Invalid full name.');
    }

    lastSpacePos = value.lastIndexOf(' ');
    if (lastSpacePos > 0) {
        this.set('firstName', value.substring(0, lastSpacePos));
        this.set('lastName', value.substring(lastSpacePos + 1));
    }

    return this;
});
```

Which is used like this:

```xml
<!-- Note the use of bind:scope to avoid repetition -->
<span bind:scope="urn::myNewPerson">
    <p>First name: <span>{{{firstName}}}</span></p>
    <p>Last name: <span>{{{lastName}}}</span></p>
    <h2>Hello, <input value="{{{fullName}}}"/>!</h2>
</span>
```

Here's an example of a computed observable that converts a value:

```js
APP.Widget.defineMethod('getFormattedPrice',
function() {
    return '$' + this.get('price').toFixed(2);
});

APP.Widget.defineMethod('setFormattedPrice',
function(value) {
    var strippedValue;

    if (!TP.isString(value)) {
        return this.raise(
            'TP.sig.InvalidParameter', arguments, 'Invalid formatted price.');
    }

    strippedValue = parseFloat(value.replace(/[^\.\d]/g, ''));
    this.set('price', TP.isNaN(strippedValue) ? 0 : strippedValue);

    return this;
});
```

Which is used like this:

```xml
<p>Enter bid price: <input value="{{{urn::currentWidget#tibet(formattedPrice)}}}"/></p>
```

And here's one that filters and validates:

```js
APP.Widget.defineMethod('getAttemptedValue',
function() {
    //  NB: Note how we use $get(...) here! Otherwise we recurse back into this
    //  method!
    return this.$get('attemptedValue');
});

APP.Widget.defineMethod('setAttemptedValue',
function(value) {
    if (!TP.isNumber(value)) {
        this.set('lastInputWasValid', false);
    } else {
        this.set('lastInputWasValid', true);
        this.set('acceptedNumericValue', value);
    }

    return this;
});
```

Which is used like this:

```xml
<!-- Note the use of bind:scope to avoid repetition -->
<span bind:scope="urn::currentWidget">
    <p>Enter a numeric value: <input value="{{{attemptedValue}}}"/></p>
    <div pclass:hidden="{{{lastInputWasValid}}}">That's not a number!</div>
</span>
```

#### Observable Array

There is no concept of observable Array in TIBET, since TIBET adds observation /
Change signaling to all types. To facilitate using regular Arrays as
observables, TIBET does not augment built-in methods like `push()`, `pop()`,
`splice()` etc. Although technically doable, we found that there are too many
unintended side effects, especially when loading third party libraries that
expect these methods to be un-augmented. Therefore, TIBET provides some methods that
have equivalent functionality and that do signal a Change when used. For methods
that we decided not to have an equivalent for, you can always signal Change after
the operation is performed.

```js
//  The preferred way to create an Array in TIBET
obsArray = TP.ac();

//  The preferred way to get an Array value in TIBET
myVal = obsArray.at(3);

//  The preferred way to set an Array value in TIBET - this signals Change (in
//  fact, it signals IndexChange...)
obsArray.atPut(3, 'foo');

//  JS Method                       TIBET Method
obsArray.push(args...)      ->      obsArray.add(args...)
obsArray.pop()              ->      obsArray.removeLast()
obsArray.unshift(args...)   ->      obsArray.addFirst(args...)
obsArray.shift()            ->      obsArray.removeFirst()
obsArray.reverse()          ->      obsArray.reverse().changed();
obsArray.sort()             ->      obsArray.sort().changed();
obsArray.splice()           ->      obsArray.splice(); obsArray.changed();
```

TIBET has numerous other semantically consistent convenience methods on Array, but
these form the core.

### Bindings

Rather than have special binding properties like Knockout, TIBET's Data Binding
uses a more 'inline' approach - simply specify the actual X(HT)ML property that
you wish to bind and TIBET will set up the binding for you.

Here are the equivalent TIBET constructs to some of the Knockout bindings:

##### Simple bindings

The `visible` binding:

```xml
<div pclass:hidden="{{{!shouldShowMessage}}}">
    You will see this message only when "shouldShowMessage" holds a true value.
</div>
```

The `text` binding:

```xml
Today's message is: <span>{{{myMessage}}}</span>
```

The `html` binding:

```xml
//  This is the same as the 'text' binding
Today's message is: <span>{{{myMessage}}}</span>

//  To get the 'escaped' HTML, we use a formatting expression
Today's message is: <span>{{{myMessage %% escapedHTML}}}</span>
```

The `class` binding:

```xml
<div class="{{{:if currentProfit < 0}}}profitWarning{{{/:if}}}">Profit Information</div>
```

The `style` binding:

```xml
<div style="color: {{{:if currentProfit < 0}}}red{{{:else}}}black{{{/:if}}}">Profit Information</div>
```

The `attr` binding:

```xml
//  In TIBET - just put the expression on the attribute itself
<a href="{{{url}}}" title="{{{details}}}">Report</a>
```

##### Control structure bindings

TIBET includes a variety of control structures that can be used in markup.
Please refer to the [TIBET-Templating](TIBET-Templating) documentation for more
information.

##### Form field bindings

Given that TIBET supports data binding constructs on any attribute, the
possibilities for markup values is almost endless. For more information on data
binding, see [Data Binding](TIBET-Data-Binding).

##### Template bindings

See the \<tibet:template> tag for more information on how to use templates in a
TIBET environment.

### Conclusion

TIBET provides many of the same capabilities as Knockout, but with a focus on
specialization of functionality via types and loose coupling via signaling.
Change notifications are just one kind of signal.
