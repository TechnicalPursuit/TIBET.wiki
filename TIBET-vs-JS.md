TIBET isn't JavaScript, it's just written in it. That sounds extreme but in
some sense it's better to start with this extreme standpoint and work our way
back to reality.

In reality, TIBET _is_ just JavaScript, there's no TIBET compiler or
interpreter. TIBET isn't like CoffeeScript. TIBET is pure JavaScript which runs
in any modern JavaScript engine. It just doesn't look like typical JavaScript.

There are coding patterns in TIBET which aren't optional and which aren't
compatible with using JavaScript "as is".

TIBET requires you to make some changes to your programming approach but we
believe asking you to make these changes requires you to give up very little in
return for a significant increase in power, control, and maintainability.

The extreme summary of these changes is:

- Never use functions as types.
- Never use `typeof` or `instanceof`.
- Never use `new`.
- Never access a property directly.
- Never use `{}` as a hash.
- Never use for/in.

That's the extreme version. Reality is a bit softer, but not much. We have our
reasons. Read on.

# Type Operations

How you define your types and their attributes and methods has a huge impact on
your results. Because it's such a critical part of the coding process and has
such a dramatic impact on functionality TIBET takes control of this process.

### Use addSubtype(), not Function.

Typical JavaScript development creates new types as function instances:

```
// DON'T DO THIS IN TIBET
function NewSubtype() { ... }

// DON'T DO THIS EITHER
var NewType = function() { ... };
```

In TIBET you use the `addSubtype()` call. Just pick the desired supertype and
message it, you know, like it was an object with behavior and stuff ;).

```
Supertype.addSubtype('NewSubtype');
```

The top-level object typically used in TIBET is `TP.lang.Object`, a special
root object which provides significantly more API than the default Object in
JavaScript. To create a simple subtype we'd use:

```
TP.lang.Object.addSubtype('NewType');
```

By default the `addSubtype()` call puts your new subtype on the namespace of the
supertype. You can change this by simply adding a namespace:

```
TP.lang.Object.addSubtype('example.NewType');
```

### Use init() not the function body.

If you're used to using functions as constructors you're probably used to
putting constructor logic in the function body:

```
// NOT IN TIBET!
var NewType = function(a, b) {
  this.x = a;
  this.y = b;
};
```

In TIBET you override `init` instead:

```
TP.example.NewType.addTypeMethod('init', function(a, b) {
  this.callNextMethod();
  this.set('x', a);
  this.set('y', b);
});
```

If you want to return a completely different object for use as the new instance
simply return it:

```
TP.example.NewType.addTypeMethod('init', function(a, b) {
  this.callNextMethod();
  // Ugly example...
  return { x: a, y: b };
});
```

### Use add\*Attribute(), not this.x = something.

To add attributes to instances most native JavaScript approaches rely on
function syntax:

```
// NOT IN TIBET!
var NewType = function() {
  this.x = 1;
  this.y = false;
}
```

As with type construction you don't do that in TIBET. Instead
you again simply message the type you're constructing.

To add a type attribute which this type and all subtypes can leverage use:

```
NewSubtype.addTypeAttribute('x');
```

To add an instance attribute which all instances will receive use:

```
NewType.addInstAttribute('z');
```

If you want to provide default values make them the second parameter:

```
NewType.addInstAttribute('z', false);
```

Note that TIBET will automatically set any variable you've defined to be 'null'
rather than undefined. This allows the system to quickly tell the difference
between defined attribute names and slot names which are not valid attributes.

You can also add visibility and other constraints. See the add\*Attribute call
API documentation for more. While some constraints are enforced more by
convention than by strict syntax TIBET's tooling helps enforce them.

### Use add\*Method(), not this.y = function() {...}.

TIBET method definition is just like attribute definition. We use what Douglas
Crockford calls "method methods".

Type method (inherited by subtypes):

```
NewType.addTypeMethod('getFoo', function() { return this.$get('foo') });
```

Instance method (inherited by subtype instances):

```
NewType.addInstMethod('getBar', function() { return this.$get('bar') });
```

Local method (not inherited):

```
NewType.addLocalMethod('getBaz', function() { return 'baz' });
```

### Use callNextMethod(), not HardCodedSupertype.method.call().

One of the more powerful aspects of TIBET is the support for overriding and
invoking supertype methods. In TIBET this process is trivial, and doesn't
result in hardcoded references to base classes.

```
// DON'T DO THIS
NewInst.prototype.doX = function () {
  // Maintainance headache ahead....
  Supertype.prototype.doX.call(this, arguments);
}
```

Assume we create two types one of which inherits from the other:

```
TP.lang.Object.addSubtype('example.Foo');
TP.example.Foo.addSubtype('Bar');
```

We've created Foo and Bar, where Bar inherits from Foo. Now we add a little
logic:

```
TP.example.Foo.addTypeMethod('doX', function() { console.log('X') });

TP.example.Bar.addTypeMethod('doX', function() {
  this.callNextMethod();
  console.log('Y');
});
```

When we invoke Bar.doX() we'll see:

```
X
Y
```

There are several pretty cool things to note here.

First, those are _type_ methods. And Bar is inheriting the behavior of its
supertype Foo. This is powerful stuff which provides the foundation for much of
how TIBET operates.

Second, we don't specify Foo anywhere in Bar's implementation of doX. We don't
have to. It just works. Adding parameters to the call also "just works".

Third, if we need to refactor with a type between Foo and Bar we change
one line of code, the `addSubtype()` call which created Bar. We don't have to
look in Bar's methods for hard-coded references to Foo. There won't be any.

Not bad for just asking you to stop using functions as types.

### Use isType(), not typeof === 'function'.

Using typeof === 'function' doesn't answer the real question since any
function could be used as a constructor if you put `new` in front if it.
While you might combine `typeof` with a name check to see if the
function's name starts with an uppercase letter there's effectively _no
way_ in JavaScript to be sure a function instance is a type per se.

```
// DON'T WASTE YOUR TIME
if (typeof(NewType) === 'function') {
  // Test the name for Titlecase...if it has one...useless.
}
```

In TIBET you should always use the `isType()` call:

```
TP.isType(obj);
```

This method will return true if the `obj` serves as a native or TIBET type.

### Summary

We could go on. In the end, inheritance and reflection in JavaScript are either
limited or broken depending on your viewpoint. Trying to use native reflection
with TIBET's multi-track inheritance system only makes things worse. As you'll
discover, TIBET provides methods for virtually every operation you'll need and
they give you the right answers.

# Instance Operations

We've already seen some of the implications of not using functions for types as
they relate to the type objects themselves. When it comes to instances there
are similar restrictions on what you should use and similar benefits.

### Use construct(), not new.

Since TIBET types are _not_ functions you can't use the `new` operator on a
TIBET type. You have to message the type using `construct()` to create new
instances.

Do this:

```
//  CORRECT
var newInst = NewType.construct();
```

NOT this:

```
// INCORRECT
var newInst = new NewType();
```

In fact, if you try the latter approach with TIBET you'll get an error message.

As discussed earlier regarding `init()` if you need to pass parameters simply
put them in your `construct()` call:

```
var newInst = NewType.construct(3, false);
```

As an aside, the default implementation of `construct()` calls on an allocation
method and `init()`. You rarely need to override it, but you can if you need to
do something particularly interesting.

### Use get() not "return this.x".

For the longest time the JavaScript language didn't support common
getter/setter syntax. That was unfortunate since method interfaces to
properties are essential to encapsulation and encapsulation is essential to OO.

TIBET worked around this limitation by implementing `set()` and `get()`
functions. Of course, being who we are we couldn't leave them as simple
wrappers for direct property access. That would be boring ;).

TIBET's `get()` function has key features including method lookup and access
path traversal which make it much more powerful and useful than direct property
access or even the finally-emerging setter/getter syntax in JavaScript.

```
// DO THIS
var foo = newInst.get('foo');

// NOT THIS!
var foo = newInst.foo;
```

The `get` call first checks the path for various characters. You might have
said foo.bar, or foo[1,3], or any number of things which signify an "access
path" to TIBET. Access paths give you a way to limit boilerplate accessor
creation.

Assuming you're just looking for a simple path TIBET uses reflection to see if a
getter exists. If so it forwards to it. Using our previous 'foo' slot as an
example as soon as we implement `getFoo()` TIBET's `get()` call will
begin using it:

```
// Roughly...
if (TP.isMethod(this.getFoo)) { 
  return this.getFoo.apply(this, arguments);
}
```

If you were to use `get('foo.bar')` TIBET effectively converts that into
`get('foo').get('bar')` and runs the same lookup process for each step. As a
result you get chained getters if you implemented `getFoo` and `getBar`.

If all that sounds like native getter support you're right. It's very similar.
But TIBET's get() calls take parameters and that can make a huge
difference. We've already mentioned access paths but others cases come up.

Imagine the following, which we think is pretty nice API:

```
newInst.get('phone', '999-999-9999');
```

Methods simply offer more power, without the restrictions implicit with using
native getters.

### Use set() not "this.x = y".

```
// DO THIS:
newInst.set('foo', 2);

// NOT THIS:
newInst.foo = 2;    // Change notification?
```

As with TIBET's `get()` call you can see how this is very similar on the
surface to the functionality of native setters, but TIBET's level of control
and ability to seamlessly inherit behavior trumps most of their features.

##### Automatic Change Notification

As you may have read elsewhere, TIBET is a _heavily_ signal-oriented system.
And one of the key aspects of signaling in TIBET is change notification.
Through the `set()` call every object can be a "model" in an MVC pattern.

When you `set()` a value TIBET checks to ensure the value is actually changing.
If so it automatically creates a Change signal of the proper form and triggers
it. 

The thing about Change notification is that sometimes you need to set multiple
values in a sequence and you really only want to trigger Change notification
when you're done with them all. You need control. You need a flag. Which means
you can't use a native setter since you can't pass anything but a value to one
of them. Having a real method is better.

```
// THIS:
newInst.set('foo', 2, false);

// NOT THIS:
newInst.foo = 2;  // Where does the other parameter go?
```

### Use isKindOf(), not instanceof.

The implications of TIBET's type system extend beyond not using `new`. The
`instanceof` operator won't work either. That's ok though. A simple method call
works just fine:

```
// DON'T TRY THIS
if (obj instanceof NewType) { ... }; // Won't work.
```

TIBET's `isKindOf()` call is used for full ancestor-chain checking. The object
can be anywhere below the type:

```
TP.isKindOf(obj, TypeOrTypeName);
```

### Use isMemberOf(), not constructor checks.

Just like `instanceof` checks, constructor checks won't work since the
constructor chain for TIBET isn't build in standard fashion. If you know TIBET
internals you might make it work -- until we change them.

```
// NEVER DO THIS!!!
if (obj.constructor === NewType) { ... }; // Won't work.
```

Use the isMemberOf() check instead. TIBET's `isMemberOf()` is a 'direct
instance' check.

```
TP.isMemberOf(obj, TypeOrTypeName);
```

### Use getTypeName(), not typeof.

The native JavaScript `typeof` function doesn't do what you want if what you
want is to know what type of object you have in OO terms. Instead it tells you
what the primitive JavaScript type is: object, number, string, boolean,
or function.

That's not what we want 95% of the time and the other 5% of cases are
questionable practice.

If you must know the name of the current type you can ask via `getTypeName()`.

Use:

```
//  CORRECT
newInst.getTypeName();
```

NOT:

```
//  INCORRECT
typeof(newInst);    // => 'object' => useless.
```

Note that if you use getTypeName() on a type itself you'll get back an answer
that might initially surprise you.

TIBET types are instances of a special set of objects called metatypes. These
metatype objects are arranged in a parallel hierarchy to the standard type
hierarchy and found under the `TP.meta` namespace.

If we use `getTypeName()` on a type (a TIBET type anyway) we'll get back the name of the metatype:

```
TP.example.NewType.getTypeName(); // => TP.meta.example.NewType
```

All of this may seem strange/wrong until you remember that if you ask a native
type what its type is it will tell you 'function' which is a similar way of
pointing out that types aren't instances of themselves.

If you want to know the name of the current type just use `getName()` instead:

```
TP.example.NewType.getName(); // => TP.example.NewType
```

# Collections

One of the more unfortunate oversights in the original design of JavaScript is
the absence of a true Hash or Dictionary type. As a result it's become common
practice to use raw object instances as dictionaries. STOP!

Using a raw object as a dictionary "works" in the same rough fashion that
copying slots onto objects "works" for inheritance. It seems ok at the time,
but it severely limits you and creates a lot of landmines to dodge at scale.

### Use TP.hc(), not {}.

The TP.hc() function creates an instance of TP.lang.Hash, a true dictionary
type whose keys are not mixed with those of Object.prototype. With a
TP.lang.Hash you don't need to use `hasOwnProperty` to be sure of your
key/value pairs.

This:

```
// DO THIS IN TIBET
var dict = TP.hc('a', 1, 'b', 2);
```

NOT:

```
// NOT IN TIBET!
var dict = { a: 1, b: 2 };
```

By using TP.hc() you can message a true Hash type via a number of other useful
methods to get keys, values, pairs, counts, etc.

### Parameter Lists

A common practice in JavaScript is to pass raw objects as parameter lists.
Unfortunately, while most JS developers have learned that you need to use
`hasOwnProperty` when iterating they almost _never_ use it with parameters.

```
// Assume somewhere this happened...
Object.prototype.remove = function() { ... };
```

OUCH:

```
// DON'T DO THIS!
var bar = function(params) {
  if (params.remove) {
    // Delete stuff...
  }
};

bar({x: 1});
...stuff deletes thanks to 'remove' being a real slot...
```

You might argue extending Object.prototype is a horrible idea. Whether
you're right or not the fact remains some frameworks do it (TIBET is one) and
your code should be written defensively. For our part we'd argue the language
was _specifically designed_ to support expanding the "meta-object protocol" via
Object.prototype. Hence `hasOwnProperty`.

```
// BETTER!
var bar = function(params) {
  if (params.at('remove')) {
    // Delete stuff...
  }
};

bar(TP.hc('x', 1));
```

We'll make one more argument for using `TP.hc()` rather than `{}` for
dictionaries. It's future-proof/future-enhancing.

If you write all your code using {} then when new types such as Set, WeakSet,
etc arrive you won't be able to leverage them. If you use `TP.hc()` it's highly
likely that when a native Hash arrives that's what you'll get back.

Encapsulation rocks, whether it's at the property or API level.

### Use perform(), not for/in.

The `for/in` construct is a great way to iterate over an object, provided you
verify all the keys are local keys:

```
var obj = {};

// NO!!!
for (i in obj) {
  // do stuff with i
}

// BETTER, BUT STILL NO!
for (i in obj) {
  if (obj.hasOwnProperty(i)) {
    // do stuff with i
  }
}
```

Unfortunately too much code has been written without such checks and it
inevitably leads to problems.

Since you're not going to be using `{}` for your dictionaries, and TIBET
extends Array to provide a common collection API, you can use TIBET's iteration
methods or an Iterator.

```
obj.perform(function(item, index) {
  // Do something with item and/or index...
  
  // Return TP.BREAK for an early exit.
});
```

TIBET's `perform()` method and its cousins are implemented on Number, String,
Array, TP.lang.Hash, and other collections. When run on Number it works like a
for-loop, treating the number as a form of Range.

### Use remove\*(), not delete.

The `delete` operator shouldn't be used with TIBET collections. And you're not
going to be using raw objects as hashes, right? ;) Since TIBET's collections manage their data independently the `delete` operation will fail.

```
//  CORRECT
dict.removeKey(‘age’);
```

Rather than:

```
//  INCORRECT
delete(dict[‘age’]);
```

In addition to handling deletion of a key, TIBET's hash type can also remove by
value, remove all values, remove only particular key/value pairs, etc. It's a
true collection, not an Object pressed into servitude as a poor substitute.

# Comparisions

Object comparisons in JavaScript are subject to a number of unpredictable
quirks. Some are a natural side-effect of how JavaScript treats certain values
or performs type conversion. But the real point is you need clear semantics.
Enter TIBET.

### Use equal(), not ==.

The `==` comparison is subject to a number of quirks and there's no way to
specialize the comparison across types.

Do this:

```
// CORRECT
if (TP.equal(a, b)) { ... };
```

NOT this:

```
// INCORRECT
if (a == b) { ... };
```

TIBET's `equal()` function leverages the types of the objects as well as
knowledge of various quirks to provide a semantically clean answer to the
question of whether two objects are "equal". As new types are added to the
system methods invoked by 'equal' can ensure they compare appropriately.

### Use identical(), not ===.

Using `===` is usually acceptable. Still, to keep your options open we suggest
using `identical()` instead.

Do this:

```
// CORRECT
if (TP.identical(a, b)) { ... };
```

NOT this:

```
// INCORRECT
if (a === b) { ... };
```

If for nothing else the `identical()` call gives you a way to slip in a proxy
now and then ;)

### Use isValid(), not !== null and !== undefined.

The `isValid()` call does what you want the majority of times when you express
tests for null and undefined. Essentially it's shorthand for the more complex
expression required to make sure a value you can message exists.

Do this:

```
// YES!
if (TP.isValid(params)) {
  // Use params...
}
```

Not this:

```
// NO!
if (params) {
}
```

Or this:

```
// NO!
if (params != null) {
}
```

### Use isNull(), not == null or === null.

If you want to be sure something's `null` you can do that with ===
or by using TIBET's `isNull()` call.

### Use notDefined(), not === undefined.

If you want to be sure something's `undefined` you can do that
with === or by using TIBET's `notDefined()` call.

# Summary

As you may have noticed, TIBET essentially removes `new`, `delete`, `typeof`,
`instanceof`, and `for/in` from your JavaScript lexicon. It also makes it
virtually impossible to work with `{}` as a substitute for a true collection.

We don't miss the keywords/operators a bit. They weren't particularly useful in
most cases and what we got in return is so much more powerful. We think they
fall in the 'good riddance' category. Heck, they _lied_ sometimes.

There are times when yes, it'd be nice to have sugar for hash as nice as `{}`.

Unfortuntely overloading poor Object with both root-of-hierarchy and "hash"
responsibilities turned out to be a stellar way to end up having it perform
both jobs poorly.

If you use `{}` as a hash you effectively eliminate Object.prototype as a
viable means of extending the platform. 

If you extend the platform via Object.prototype you make writing code using
`{}` painful and error-prone.

Since our priority is on the overall platform and not sugar for a single type
we went with extending Object.prototype and providing a real Hash type. We
think the loss of sugar in a few places is worth it given what we get in
return.

We believe you'll find the same thing is true once you start using TIBET.
