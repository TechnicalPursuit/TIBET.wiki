## Introduction

TIBET isn't JavaScript, it's just written in it. That sounds extreme but in
some sense it's better to start with this extreme standpoint and work our way
back to reality.

In reality, TIBET _is_ just JavaScript, there's no TIBET compiler or
interpreter. TIBET isn't like CoffeeScript. TIBET is pure JavaScript which runs
in any modern JavaScript engine. It just doesn't look like typical JavaScript
because of certain programming patterns which we consider to be 'best practice'.

These are coding patterns in TIBET which aren't optional and which aren't
compatible with using JavaScript 'as is'.

TIBET requires you to make some changes to your programming approach but we
believe asking you to make these changes requires you to give up very little in
return for a significant increase in power, control, and maintainability.

The quick summary of these changes is:

- Never use functions as types.
- Never use `typeof` or `instanceof`.
- Never use `new`.
- Never access a property directly.
- Never use `{}` as a hash.
- Never use for/in.

That's the extreme version. Reality is a bit softer, but not much. We have our
reasons. Read on.

## Type Operations

How you define your types and their attributes and methods has a huge impact on
your results. Because it's such a critical part of the coding process and has
such a dramatic impact on functionality TIBET takes control of this process.

### Use defineSubtype(), not Function.

Typical JavaScript development creates new types as function instances:

```js
//  DON'T DO THIS IN TIBET
function NewSubtype() { ... }

//  DON'T DO THIS EITHER
var NewType = function() { ... };
```

In TIBET you use the `defineSubtype()` call. Just pick the desired supertype object
and message it. You know, like it was an object with behavior and stuff ;).

```js
Supertype.defineSubtype('NewSubtype');
```

The top-level object typically used in TIBET is `TP.lang.Object`, a special
root object which provides significantly more API than the default Object in
JavaScript. To create a simple subtype we'd use:

```js
TP.lang.Object.defineSubtype('NewType');
```

By default the `defineSubtype()` call puts your new subtype on the namespace of the
supertype.

```js
//  'MySubtype' will be placed into the 'lang' namespace.
TP.lang.Object.defineSubtype('MySubtype');

//  Construct one thusly:
myInstance = TP.lang.MySubtype.construct();
```

You can change this by simply adding a namespace (separated from the
type name by a dot - `.` or a colon - `:`):

```js
TP.lang.Object.defineSubtype('NewNamespace.NewType');
//  OR
TP.lang.Object.defineSubtype('NewNamespace:NewType');

//  Construct one thusly:
myInstance = TP.NewNamespace.NewType.construct();
```

Note that it is *not* recommended to put your own classes in the `TP` global or
in any of it's namespaces. Use the `APP` global instead:

```js
TP.lang.Object.defineSubtype('APP.MySubtype');
myInstance = APP.MySubtype.construct();
```

### Use init() not the function body.

If you're used to using functions as constructors you're probably used to putting
constructor logic in the function body:

```js
//  NOT IN TIBET!
var NewType = function(a, b) {
    this.x = a;
    this.y = b;
};
```

In TIBET you override `init` instead:

```js
TP.example.NewType.Type.defineMethod('init', function(a, b) {
    //  Make sure to 'call up' to our supertype
    this.callNextMethod();

    this.set('x', a);
    this.set('y', b);
});
```

If you want to return a completely different object for use as the new instance
simply return it (this should be used sparingly and is not recommended):

```js
TP.example.NewType.Type.defineMethod('init', function(a, b) {
    //  Make sure to 'call up' to our supertype
    this.callNextMethod();

    //  Ugly example... this returns a TP.lang.Hash when the author making the
    //  `.construct()` call is expecting an instance of `TP.example.NewType`.
    return TP.hc('lastName', 'Smith', 'firstName', 'Joe');
});
```

### Use defineAttribute(), not 'this.x = something' in a constructor.

To add attributes to instances most native JavaScript approaches rely on
function syntax:

```js
//  NOT IN TIBET!
var NewType = function() {
    this.x = 1;
    this.y = false;
}
```

As with type construction you don't do that in TIBET. Instead you again simply
message the type you're constructing.

To add a type attribute which this type and all subtypes can leverage use:

```js
NewSubtype.Type.defineAttribute('x');
```

To add an instance attribute which all instances will receive use:

```js
NewType.Inst.defineAttribute('z');
```

If you want to provide default values make them the second parameter:

```js
NewType.Inst.defineAttribute('z', false);
```

Note that TIBET will automatically set any variable you've defined to be `null`
rather than `undefined`. This allows the system to quickly tell the difference
between defined attribute names and slot names which are not valid attributes.

You can also add visibility and other constraints. See the `defineAttribute`
call API documentation for more information. While some constraints are
enforced more by convention than by strict syntax, TIBET's tooling helps enforce
them.

### Use add\*Method(), not this.y = function() {...}.

TIBET method definition is just like attribute definition. We use what Douglas
Crockford calls 'method methods'.

Type method (inherited by subtypes):

```js
NewType.Type.defineMethod('getFoo', function() { return this.$get('foo') });
```

Instance method (inherited by subtype instances):

```js
NewType.Inst.defineMethod('getBar', function() { return this.$get('bar') });
```

Local method (not inherited):

```js
anInstance.defineMethod('getBaz', function() { return 'baz' });
```

### Use callNextMethod(), not \<HardCodedSupertype>.method.call().

One of the more powerful aspects of TIBET is the support for overriding and
invoking supertype methods. In TIBET this process is trivial, and doesn't
result in hardcoded references to base classes.

```js
//  DON'T DO THIS
NewInst.prototype.doX = function () {
    //  Maintenance headache ahead....
    Supertype.prototype.doX.call(this, arguments);
}
```

Assume we create two types one of which inherits from the other:

```js
TP.lang.Object.defineSubtype('example.Foo');
TP.example.Foo.defineSubtype('Bar');
```

We've created Foo and Bar, where Bar inherits from Foo. Now we add a little
logic:

```js
TP.example.Foo.Type.defineMethod('doX', function() { console.log('X') });

TP.example.Bar.Type.defineMethod('doX', function() {
    this.callNextMethod();
    console.log('Y');
});
```

When we invoke Bar.doX() we'll see:

```js
X
Y
```

There are several pretty cool things to note here.

* First, those are _type_ methods. And `Bar` is inheriting the behavior of its
supertype `Foo`. This is powerful stuff which provides the foundation for much
of how TIBET operates.
* Second, we don't specify `Foo` anywhere in `Bar`'s implementation of `doX`. We
don't have to. It just works. Adding parameters to the call also 'just works'.
* Third, if we need to refactor with a type between `Foo` and `Bar` we change
one line of code, the `defineSubtype()` call which created `Bar`. We don't have to
look in `Bar`'s methods for hard-coded references to `Foo`. There won't be any.

Not bad for just asking you to not use Functions as types :-D.

### Use TP.isType(), not typeof === 'function'.

Using typeof === 'function' doesn't answer the real question since any function
could be used as a constructor if you put `new` in front if it. While you might
combine `typeof` with a name check to see if the function's name starts with an
uppercase letter there's effectively _no way_ in JavaScript to be sure a function
instance is a type per se.

```js
//  DON'T WASTE YOUR TIME
if (typeof(NewType) === 'function') {
  // Test the name for Titlecase...if it has one...useless.
}
```

In TIBET you should always use the `TP.isType()` call:

```js
TP.isType(obj);
```

This method will return true if the `obj` serves as a TIBET ***or*** native type.

### Summary

We could go on (multiple inheritance, traits, etc. - the TIBET type system is
quite expansive). In the end, inheritance and reflection in JavaScript are either
limited or broken depending on your viewpoint. Trying to use native reflection
with TIBET's multi-track inheritance system only makes things worse. As you'll
discover, TIBET provides methods for virtually every operation you'll need and
they give you the right answers.

## Instance Operations

We've already seen some of the implications of not using functions for types as
they relate to the type objects themselves. When it comes to instances there are
similar restrictions on what you should use and similar benefits.

### Use construct(), not new.

Since TIBET types are _not_ functions you can't use the `new` operator on a TIBET
type. You have to message the type using `construct()` to create new instances.

Do this:

```js
//  CORRECT
var newInst = NewType.construct();
```

NOT this:

```js
//  INCORRECT
var newInst = new NewType();
```

In fact, if you try the latter approach with TIBET you'll get an error message.

As discussed earlier regarding `init()` if you need to pass parameters simply
put them in your `construct()` call:

```js
var newInst = NewType.construct(3, false);
```

As an aside, the default implementation of `construct()` calls on an allocation
method and `init()`. You rarely need to override it, but you can if you need to
do something particularly interesting.

### Use get() not 'return this.x'.

For the longest time the JavaScript language didn't support common
getter/setter syntax. That was unfortunate since method interfaces to
properties are essential to encapsulation and encapsulation is essential to OO.

TIBET worked around this limitation by implementing `set()` and `get()`
functions. Of course, to really leverage this syntax, we couldn't leave them as
simple wrappers for direct property access. That would be boring ;).

TIBET's `get()` function has key features including method lookup and access
path traversal which make it much more powerful and useful than direct property
access or even the newly-emerged setter/getter syntax in ECMAScript edition 5.

```js
//  DO THIS
var foo = newInst.get('foo');

//  NOT THIS!
var foo = newInst.foo;
```

The `get` call first checks the path for various characters. You might have said
`get('foo.bar')`, or `get('foo[1,3]')`, or any number of things which signify an
'access path' to TIBET. Access paths give you a way to limit boilerplate
accessor creation.

Assuming you're just looking for a simple path TIBET uses reflection to see if a
getter exists. If so it forwards to it. Using our previous `foo` slot as an
example, as soon as we implement `getFoo()` TIBET's `get()` call will begin using
it.

If you were to use `get('foo.bar')` TIBET effectively converts that into
`get('foo').get('bar')` and runs the same lookup process for each step. As a
result you get chained getters if you implemented `getFoo` and `getBar`.

If all that sounds like native getter support you're right. It's very similar.
But TIBET's `get()` calls take parameters and that can make a huge difference.
We've already mentioned access paths but others cases come up.

Methods simply offer more power, without the restrictions implicit with using
native getters.

### Use set() not 'this.x = y'.

```js
//  DO THIS:
newInst.set('foo', 2);

//  NOT THIS:
newInst.foo = 2;    //  Change notification?
```

As with TIBET's `get()` call you can see how this is very similar on the
surface to the functionality of native setters, but TIBET's level of control
and ability to seamlessly inherit behavior trumps most of their features.

##### Automatic Change Notification

As you may have read elsewhere, TIBET is a _heavily_ signal (event) oriented
system. And one of the key aspects of signaling in TIBET is change notification.
Through the `set()` call every object (well, those that inherit from
`TP.lang.Object`) can be a 'model' in an MVC pattern. This is one of the reasons
that TIBET doesn't have a special 'Model' type.

When you `set()` a value TIBET checks to ensure the value is actually changing.
If so it automatically creates a Change signal of the proper form and triggers
it.

The thing about Change notification is that sometimes you need to set multiple
values in a sequence and you really only want to trigger Change notification
when you're done with them all. You need control. You need a flag. Which means
you can't use a native setter since you can't pass anything but a value to one
of them. Having a real method is better.

```js
//  THIS:
//  It gives us a way to have a flag to tell Change notification not to fire -
//  the 'false' third parameter.
newInst.set('foo', 2, false);

//  NOT THIS:
newInst.foo = 2;  //    Where does the other parameter go?
```

If you need to set a lot of values in sequence and don't want to have to pass
'false' for the third parameter each time, you can temporarily switch off change
notification from just that object by using the `.shouldSignalChange()` method
that all objects inherit:

```js
//  Turn it off
newInst.shouldSignalChange(false);

//  Do a lot of 'set's
newInst.set('foo', 2, false);
...
...
...
//  Turn it back on
newInst.shouldSignalChange(true);
```


### Use TP.isKindOf(), not instanceof.

The implications of TIBET's type system extend beyond not using `new`. The
`instanceof` operator won't work either. That's ok though. A simple method call
works just fine:

```js
//  DON'T TRY THIS
if (obj instanceof NewType) { ... }; // Won't work.
```

TIBET's `TP.isKindOf()` call is used for full ancestor type-chain checking. The
object can be anywhere below the type:

```js
TP.isKindOf(obj, TypeOrTypeName);
```

Note that you can use `TP.isKindOf()` on native objects too and TIBET works hard
to use the constructor/prototype chains to determine 'inheritance' (as much as
native JS actually has inheritance).

### Use TP.isMemberOf(), not constructor checks.

Just like `instanceof` checks, constructor checks won't work since the
constructor chain for TIBET isn't build in standard fashion. If you know TIBET
internals you might make it work -- until we change them.

```js
//  NEVER, NEVER DO THIS!!!
if (obj.constructor === NewType) { ... }; //    Won't work.
```

Use the isMemberOf() check instead. TIBET's `isMemberOf()` is a 'direct instance'
check.

```js
TP.isMemberOf(obj, TypeOrTypeName);
```

Just like `TP.isKindOf()`, you can use `TP.isMemberOf()` on native JS objects as
well and TIBET will try to 'do the right thing'.

### Use TP.tname(), not typeof.

The native JavaScript `typeof` operator doesn't do what you want if what you
want is to know what type of object you have in OO terms. Instead it tells you
what the primitive JavaScript type is: 'object', 'number', 'string', 'boolean',
or 'function'.

That's not what we want 95% of the time and the other 5% of cases are
questionable practice.

If you must know the name of the current type you can ask via `TP.tname()`.

Use:

```js
//  CORRECT
TP.tname(newInst);
```

NOT:

```js
//  INCORRECT
typeof(newInst);    //   => 'object' => useless.
```

Note that if you use `TP.tname()` on a TIBET type itself you'll get back an
answer that might initially surprise you.

TIBET types are instances of a special set of objects called metatypes. These
metatype objects are arranged in a parallel hierarchy to the standard type
hierarchy and found under the `TP.meta` namespace.

If we use `TP.tname()` on a type (a TIBET type anyway) we'll get back the name
of the metatype:

```js
TP.tname(TP.example.NewType); //     => TP.meta.example.NewType
```

All of this may seem strange/wrong until you remember that if you ask a native
type what its type is it will tell you 'Function' which is a similar way of
pointing out that types aren't instances of themselves.

```js
TP.tname(Array); //     => Function
```

If you want to know the name of the current type just use `TP.name()` instead:

```js
TP.name(TP.example.NewType); //  => TP.example.NewType
```

Just like `TP.isKindOf()` and `TP.isMemberOf()`, you can use `TP.tname()` on
native JS objects and TIBET will try to 'do the right thing'.

# Collections

One of the more unfortunate oversights in the original design of JavaScript is
the absence of a true Hash or Dictionary type. As a result it's become common
practice to use raw object instances as dictionaries. STOP!

Using a raw object as a dictionary 'works' in the same rough fashion that
copying slots onto objects 'works' for inheritance. It seems ok at the time,
but it severely limits you and creates a lot of landmines to dodge at scale.

### Use TP.hc(), not {}.

The `TP.hc()` function creates an instance of `TP.lang.Hash`, a true dictionary
type whose keys are not mixed with those of `Object.prototype`. With a
`TP.lang.Hash` you don't need to use `hasOwnProperty` to be sure of your
key/value pairs.

This:

```js
//  DO THIS IN TIBET
var dict = TP.hc('a', 1, 'b', 2);
```

NOT:

```js
//  NOT IN TIBET!
var dict = { a: 1, b: 2 };
```

By using `TP.hc()` you can message a true Hash type via a number of other useful
methods to get keys, values, pairs, counts, etc. Note that `TP.hc()` is just a
shorthand for `TP.lang.Hash.construct()`... you didn't want to do all that
typing anyway, right? ;-)

Note that it is possible to use `TP.hc()` along with a literal object as a
shortcut to creating a hash:

```js
//  SHORTCUT
var dict = TP.hc({ a: 1, b: 2 });
```

### Parameter Lists

A common practice in JavaScript is to pass raw objects as parameter lists.
Unfortunately, while most JS developers have learned that you need to use
`hasOwnProperty()` when iterating, they almost _never_ use it with parameters.

```js
//  Assume somewhere this happened...
Object.prototype.remove = function() { ... };
```

OUCH:

```js
//  DON'T DO THIS!
var bar = function(params) {
    if (params.remove) {
        //  Delete stuff...
    }
};

bar({x: 1});
...stuff deletes thanks to 'remove' being a real slot...
```

You might argue extending `Object.prototype` is a horrible idea. Whether you're
right or not the fact remains some frameworks do it (TIBET does not) and your code
should be written defensively.

```js
//  BETTER - TIBET only exposes 'remove' as a key in the hash.
var bar = function(params) {
    if (params.at('remove')) {
        //  Delete stuff...
    }
};

bar(TP.hc('x', 1));
```

We'll make one more argument for using `TP.hc()` rather than `{}` for
dictionaries. It's future-proof/future-enhancing.

If you write all your code using `{}` then when new types such as Set, Map,
WeakMap, etc arrive in ECMAScript edition 6 you won't be able to leverage them.
If you use `TP.hc()` it's highly likely that when a native hash-like arrives
that's what you'll get back.

Encapsulation rocks, whether it's at the property or API level.

### Use perform(), not for/in.

The `for/in` construct is a great way to iterate over an object, provided you
verify all the keys are local keys:

```js
var obj = {};

//  NO!!!
for (i in obj) {
    //  do stuff with i
}

//  BETTER, BUT STILL NO!
for (i in obj) {
    if (obj.hasOwnProperty(i)) {
        //  do stuff with i
    }
}
```

Unfortunately too much code has been written without such checks and it
inevitably leads to problems.

Since you're not going to be using `{}` for your dictionaries, and TIBET extends
Array to provide a common collection API, you can use TIBET's iteration methods
or an Iterator.

```js
obj.perform(function(item, index) {
    //  Do something with item and/or index...

    //  Return TP.BREAK for an early exit.
});
```

TIBET's `perform()` method and its cousins are implemented on `Number`,
`String`, `Array`, `TP.lang.Hash`, and other collections. When run on `Number`
it works like a for-loop, treating the number as a form of Range.

### Use remove\*(), not delete.

The `delete` operator shouldn't be used with TIBET collections. And you're not
going to be using raw objects as hashes, right? ;) Since TIBET's collections
manage their data independently under the covers the `delete` operation will
fail.

```js
//  CORRECT
dict.removeKey('age');
```

Rather than:

```js
//  INCORRECT
delete(dict['age']);
```

In addition to handling deletion of a key, TIBET's hash type can also remove by
value, remove all values, remove only particular key/value pairs, etc. It's a
true collection, not an Object pressed into servitude as a poor substitute.

# Comparisons

Object comparisons in JavaScript are subject to a number of unpredictable
quirks. Some are a natural side-effect of how JavaScript treats certain values
or performs type conversion. But the real point is you need clear semantics.
Enter TIBET.

### Use TP.equal(), not ==.

The `==` comparison is subject to a number of quirks and there's no way to
specialize the comparison across types.

Do this:

```js
//  CORRECT
if (TP.equal(a, b)) { ... };
```

NOT this:

```js
//  INCORRECT
if (a == b) { ... };
```

TIBET's `TP.equal()` function leverages the types of the objects as well as
knowledge of various quirks to provide a semantically clean answer to the
question of whether two objects are 'equal'. As new types are added to the
system methods invoked by 'equal' can ensure they compare appropriately.

### Use TP.identical(), not ===.

Using `===` is usually acceptable. Still, to keep your options open we suggest
using `TP.identical()` instead.

Do this:

```js
//  CORRECT
if (TP.identical(a, b)) { ... };
```

NOT this:

```js
//  INCORRECT
if (a === b) { ... };
```

If for nothing else the `TP.identical()` call gives you a way to slip in a proxy
now and then ;)

### Use TP.isValid(), not !== null and !== undefined.

The `TP.isValid()` call does what you want the majority of times when you express
tests for null and undefined. Essentially it's shorthand for the more complex
expression required to make sure a value you can message exists.

Do this:

```js
//  YES!
if (TP.isValid(params)) {
    //  Use params...
}
```

Not this:

```
//  NO!
if (params) {
}
```

Or this:

```
//  NO!
if (params != null) {
}
```

### Use TP.isNull(), not == null or === null.

If you want to be sure something's `null` you can do that with `===` or by using
TIBET's `TP.isNull()` call.

### Use TP.notDefined(), not === undefined.

If you want to be sure something's `undefined` you can do that with `===` or by
using TIBET's `TP.notDefined()` call.

# Summary

As you may have noticed, TIBET essentially removes `new`, `delete`, `typeof`,
`instanceof`, and `for/in` from your JavaScript lexicon. It also makes it
virtually impossible to work with `{}` as a substitute for a true collection.

We don't miss the keywords/operators a bit. They weren't particularly useful in
most cases and what we got in return is so much more powerful. We think they
fall in the 'good riddance' category. Heck, they _lied_ sometimes.

There are times when, yes, it'd be nice to have sugar for hash as nice as `{}`.

Unfortunately overloading poor Object with both root-of-hierarchy and 'hash'
responsibilities turned out to be a stellar way to end up having it perform
both jobs poorly.

Since our priority is on the overall platform and not sugar for a single type
we went with providing a real Hash type. We think the loss of sugar in a few
places is worth it given what we get in return.

We believe you'll find the same thing is true once you start using TIBET.
