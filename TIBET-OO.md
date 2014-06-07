## Introduction

Back in 1997 we built a 50,000 line JavaScript application that ran entirely in
the browser using nothing but JSON on the wire to communicate with an Oracle
database. To organize the code via types we used a `.clone()` method similar to
today's `.extends()`. It worked. But it didn't scale well and it led to a very
brittle inheritance and message-overriding model.

As we continued to develop in JavaScript we found ourselves needing a much
better way of managing inheritance and the things which naturally follow
including reflection, invoking or overriding supertype methods, etc. So we
created it.

TIBET is a classical type-based object-oriented platform with a metaobject
system supporting reflection, delegation, missing methods, and more. Most
importantly it's all implemented as 100% pure JavaScript.

### OO Goals

The primary goals of TIBET's OO subsystem include:

- Supporting full behavior and property inheritance for types and instances,
- Providing low-maintenance ways to override or invoke supertype methods, and
- Supporting encapsulation and late-binding to isolate properties and methods.

### The TIBET Dialect

To support our feature requirements TIBET uses functions rather than several
commonly used JavaScript keywords and idioms. You can think of it as an
opinionated dialect of JavaScript. A strongly opinionated dialect.

For example, TIBET uses a `.construct()` method rather than the `new` keyword to
create new instances. Likewise, TIBET uses `.set()` and `.get()` methods rather
than direct property access for all attribute manipulations.

Our [TIBET vs. JavaScript](TIBET-vs-JS) document gives you the full list
of differences when writing TIBET rather than native JavaScript. It's
not a huge list, but some of the changes aren't optional if you want
your TIBET applications to function properly.

As that document discusses, most of our changes follow from our decision to make
TIBET a classical OO platform.

# OO Definitions

Ask 100 programmers what object-orientation is and you're likely to get 100
distinct answers. It's an unfortunate reality of our industry that terms are
often twisted by marketers until they start to lose their clarity and their
value. Still, we'll venture that OO is defined by three key features: messaging,
polymorphism, and encapsulation. While not strictly required we believe
inheritance's contributions to reuse make it worthwhile as well.

Because we want to be clear about what _we_ mean when we discuss OO we've added
a few paragraphs in each section that follows to define each term as we use it.
You can disagree. Just be aware TIBET uses these definitions.

### Messaging

The operations a particular object can perform to get work done are typically
referred to as methods. Methods associated directly with a type are known as
type methods or, in some languages, static methods. Methods associated with
individual instances of a type are known as instance methods. Certain languages
(VB, Self, JavaScript, etc.) also allow individual instances to have methods
which are local to the instance. We call these local methods.

Invoking a particular method on an object is referred to as messaging the object.

Messaging is perhaps the central feature of OO in that its use directly supports
the other two key features. If you're not using messages you're unlikely to be
leveraging polymorphism and you're probably violating encapsulation.

### Polymorphism

The most misunderstood element of OO has to be <a
href="http://en.wikipedia.org/wiki/Polymorphism_(computer_science"
target="_blank">polymorphism</a>. For our purposes the definition is simple:

***The provision of a single interface to entities of different types.***

In terms of how polymorphism is achieved, whether by subtyping, generics, or some
other means, we try to avoid putting any constraints on the development model.
For what it's worth TIBET supports pretty much all variants.

### Encapsulation

One could argue that without encapsulation you can't possibly have objects.
After all, a defining characteristic of an object is the integration of state
and behavior -- particularly integration such that the state can't be corrupted.
That means using only messaging for access and completely encapsulating the
state.

Encapsulation is what protects programmers from corrupting data by manipulating
it directly. You'd never do that, right? ;-)

### Inheritance

Inheritance is the ability of children to reuse behavior and attributes defined
by their ancestors. In programming terms, the children are referred to as
subclasses or subtypes, while ancestors are referred to as superclasses or
supertypes.

TIBET uses the term type rather than class specifically to avoid confusion with
the reserved `class` keyword in JavaScript.  TIBET types are _not_ JavaScript
classes, nor is it likely they ever will be.

When children can inherit from multiple parents that's known as multiple
inheritance, an extension over the single-parent form referred to as single
inheritance.

Inheritance isn't the only way to achieve reuse but we feel it's the one most
suitable to building large-scale applications. In our experience JavaScript's
functional approach tends to degrade at about 30k lines of code.

# TIBET-an OO

With our definitions in place let's look at how TIBET supports the core tenets of
Object-Oriented development.

### Messaging

Messaging is built in to JavaScript via the `()` operator so to some extent
messaging support is outside of TIBET's scope, it's a natural feature of the
underlying platform.

Unfortunately the JavaScript language doesn't use messaging for some of it's most
critical functionality. Instead JavaScript has taken a "keyword" approach which
robs it of significant power. 

TIBET changes that, replacing most keywords with methods, putting control back
in your hands.

Specific examples of TIBET's methods-first mindset can be found throughout the
sections that follow.

### Inheritance

While inheritance is a bit orthoganal to pure OO we consider it a first-class
citizen in TIBET because it has such a direct impact on how types, their
attributes, and their methods are defined.

There's a good discussion in [TIBET vs. JavaScript](TIBET-vs-JS) about the shift
from keywords to methods as they relate to type construction. We'll simply
summarize the TIBET API here.

#### Inheritance Structure

In TIBET, subtypes are a dynamic structure. They are created dynamically and can
be created on-the-fly. While they leverage the prototypal inheritance of
JavaScript 'under the covers', the API they present imposes a 'classical
inheritance' approach for ease-of-use. That being said, the dynamic nature of
JavaScript allows quite a bit of flexibility here.

##### Define A Subtype: 

This is the general form of defining a subtype of an existing type:

```js
<SupertypeRef>.defineSubtype('<SubtypeName>');
```

The root of the object hierarchy in TIBET applications (except for instances of
built-ins like `Array` and `Date`) is the `TP.lang.Object` type. Let's create a
subtype of it:

```js
TP.lang.Object.defineSubtype('MyType');
```

This now allows us to create subtypes of our type by using the `.construct()`
message to our new type object:

```js
anInstanceOfMyType = MyType.construct();
```

Note the use of a message to a type object to construct instances here. This is
in contrast to JavaScript's `new` keyword. See the
[TIBET vs. JavaScript](TIBET-vs-JS) document about why `new` cannot be used in
conjunction with TIBET's type system.

##### Define A Namespaced Subtype: 

This is the general form of defining a namespaced subtype of an existing type:

```js
// Use a dot ('.') for a JavaScript namespace.
<SupertypeRef>.defineSubtype('<NamespaceName>.<SubtypeName>');

// OR

// Use a colon (':') for an XML namespace.
<SupertypeRef>.defineSubtype('<NamespaceName>:<SubtypeName>');
```

TIBET namespaces are very useful to 'group' a particular set of types together.
While it is not strictly required to create types with namespaces, it is highly
recommended. Namespaces can be nested to provide fine-grained groupings.

There are two namespaces defined at the 'top' of the namespace hierarchy. These
are `TP.` and `APP.`. All Technical Pursuit Inc. related TIBET code has been
placed in the `TP.` namespace and it is intended for you to put all of your
application-specific code in the `APP.` namespace.

Let's create an `APP.`-namespaced subtype of `TP.lang.Object` for use in an
application:

```js
TP.lang.Object.defineSubtype('APP.MyType');
```

Note that, because in TIBET 'custom elements' are modeled via types, subtypes of
the TIBET-defined `TP.core.ElementNode` type can also be defined using a colon
(`:`) separator for readability. TIBET normalizes this to a `.` for when
referring to this type in the rest of the system:

```js
TP.core.Element.defineSubtype('mycorp:header');
```

This can be now referred to in this way:

```js
var newHeadInst = mycorp.header.construct();
```

Note that custom tag types are very seldom used in this way (instances are
created for you when you `TP.wrap()` an element reference or use a call which
returns a wrapped element). As an aside, when using custom tags in your page,
you should also be defining an XML namespace that matches (in this case)
`'mycorp'`: `xmlns:mycorp="http://www.mycorp.com"`.

#### Behavior Definition

TIBET has a very structured way of adding behavior to types. This provides a
robust way of managing the inevitable complexity that comes with managing
'type', 'instance' and 'local' level behavior.

##### Define A Type Method (inherited by subtypes): 

This is the general form of defining a type method on a TIBET type:

```js
<TypeRef>.Type.defineMethod('<methodName>', function() {
    //  type method functionality
    //  Note that 'this.' references in this method refer to the *type*.
});
```

Let's create a type method on our brand new type that we created above,
`APP.MyType`:

```js
APP.MyType.Type.defineMethod('getStuff', function() {
    //  In this method, we 'get something' and return that as 'stuff'...
    return this.get('something');
});
```

Note here how we use the unique `.Type` property of a type to make sure that we
are creating a method that is inherited by types of this type (see below for how
to create type-level methods that are not inherited).

We can use this method by messaging the type directly:

```js
var stuff = APP.MyType.getStuff();
```

Note that instances of this type will ***not*** respond to `doStuff` since it is
a 'type method':

```js
//  NO!!! This will not work - getStuff is a type method!
var newInst = APP.MyType.construct();
newInst.getStuff();
```

Because this method is inherited (we defined the method on the special `.Type`
property of `APP.MyType` above), subtypes of this type can also use this method:

```js
//  Define a subtype of APP.MyType
APP.MyType.defineSubtype('APP.MySubType');

//  This works - true 'type-level' inheritance
var stuff = APP.MySubType.getStuff();
```

##### Define An Instance Method (inherited by subtype instances): 

This is the general form of defining an instance method on a TIBET type:

```js
<TypeRef>.Inst.defineMethod('<methodName>', function() {
    //  inst method functionality
    //  Note that 'this.' references in this method refer to the *instances* of the type.
});
```

Let's create an instance method on our type, `APP.MyType`:

```js
APP.MyType.Inst.defineMethod('getThings', function() {
    //  In this method, we 'get something' and return that as 'things'...
    return this.get('something');
});
```

Note here how we use the unique `.Inst` property of a type to make sure that we
are creating a method that is inherited by **instances** of this type.

We can use this method by messaging **instances** of the type:

```js
var newInst = APP.MyType.construct();
var things = newInst.getThings();
```

Because this method is inherited, subtypes of this type can also use this
method:

```js
//  Define a subtype of APP.MyType
APP.MyType.defineSubtype('APP.MySubType');

//  Create an instance of it
var newInst = APP.MySubType.construct();
var things = newInst.getThings();
```

##### Define A Local Method (not inherited):

This is the general form of defining a local method on any object:

```js
<objectRef>.defineMethod('<methodName>', function() {
    //  method functionality only this object will have.
});
```

To use this, we merely have to have an object of any type which we can message
with `.defineMethod()`:

```js
//  TP.oc() is shorthand for: TP.lang.Object.create();
myInst = TP.oc();
myInst.defineMethod('getLocalStuff', function() {
    //  Stuff that only this object can provide.
});
```

which can then be invoked:

```js
myInst.getLocalStuff();
```

Note that using local methods effectively 'overrides' any methods that the
object inherited. This is standard JavaScript behavior:

```
//  Assume an instance of 'APP.MyType' as defined above
var newInst = APP.MyType.construct();

//  Call the 'getThings' instance method
var things = newInst.getThings();

//  Now define a local method on 'newInst'
newInst.defineMethod('getThings', function() {
    return 'only local things';
});

//  Now 'things' will have the result of the *local* 'getThings method:
things = newInst.getThings();
```

Since any object in JavaScript can have a method placed on it, it is common to
see locally-programmed objects in many other JavaScript libraries. This is
commonly done via assigning the property directly on the object:

```js
//  HIGHLY DISCOURAGED
<objectRef>.<methodName> = function() {...};
```

The TIBET framework discourages local programming as it has a detrimental effect
on code reuse. Should you find the need to do so, however, using the official
`.defineMethod(...)` method is the TIBET-sanctioned way to achieve this effect.
See below for additional capabilities that you pick up (specifically,
`.callNextMethod()` behavior) when you locally program your objects using the
TIBET mechanism.

###### Locally programming types to avoid inheritance

Type objects themselves can also be locally programmed. This is how you can put
methods on a type that will not be inherited.

Here is an example of a method put on `App.MyType` that won't inherit. Note how,
unlike a regular inherited Type method, we are **not** calling `.defineMethod()`
on the `Type` special object, but we are calling it directly on `APP.MyType`:

```js
APP.MyType.defineMethod('getLocalStuff', function() {
    //  Note that this only affects the APP.MyType type - APP.MySubType, being
    //  a subtype of APP.MyType will *not* get this method.
    return this.get('somethingElse');
});
```
#### Attribute Definition

Having defined your type structure and the behavior of the various types and
their instances, you’ll want to define attributes next. As you might imagine, the
methods for attribute definition follow a similar pattern to those for method
definition, with a twist: attribute definition and attribute values are
different.

A bit of explanation is in order. When defining methods, you supply the value
(the Function object) that is to be used as the method. This value isn't
typically changed during the course of the application.

Attributes, on the other hand, are state data meant to be changed as the
application runs. Therefore, defining the existence of an attribute does not
necessarily imply a particular value.

The best way to describe this behavior is to see examples of defining attributes
for both types and instances of a type. Note that all of these examples show how
the `.defineAttribute()` method can actually take a defaultValue. If the
receiver of the `.defineAttribute()` call is the special `.Type` property, that
value will be shared by the type as well as all of its subtypes. Similarly, if
the receiver of the `.defineAttribute()` call is the special `.Inst` property,
that value will be shared by all instances of the type.

Note that you can supply a default value to the `.defineAttribute()` call.
Depending on the object messaged (see below) this is the default value that the
attribute will have for all objects 'shared down the hiearchy'.

##### Define A Type Attribute

This is the general form of defining a type attribute on a TIBET type:

```js
<TypeRef>.Type.defineAttribute('<attributeName>', defaultValue);
```

Let's create a type attribute on `APP.MyType`. Just like a type method created
in this way, by messaging the special `.Type` property of the type, we're able
to create an Attribute **definition** that is inherited by subtypes of
`APP.MyType`.

```js
APP.MyType.Type.defineAttribute('typeStuff');
```

##### Setting A Type Attribute - sharing the value

Setting the value by messaging the `.Type` property causes the value of that
attribute to be shared by all of the subtypes of the type:

```js
APP.MyType.Type.set('sharedStuff', 'This is some shared stuff');

//  This works
APP.MyType.get('sharedStuff'); // This returns 'This is some shared stuff'
//  And so does this
APP.MySubType.get('sharedStuff'); // This returns 'This is some shared stuff'
```

##### Setting a Type Attribute - not sharing the value

It is possible to set a value on a type to **not** be shared to all of its
subtypes. To do this, just message the type directly, **not** the special
`.Type` property.

```js
APP.MyType.set('typeStuff', 'This is some stuff');

//  This works
APP.MyType.get('typeStuff'); // This returns 'This is some stuff'
//  But this doesn't
APP.MySubType.get('typeStuff'); // This returns undefined
```

This means that each 'level' of the type hierarchy will have a different value
for an Attribute of the same definition.

Why is this so? It really has nothing to do with the attribute definition - it
has to do with the object that we messaged to `.set()` the value. In the above
case, we're treating the type object as a regular JavaScript object. Therefore
we are setting 'local' state on that object.

##### Setting A Type Attribute - sharing the value (alternate way)

An alternate way to provide a 'shared down the hierarchy' value for type
attributes is to supply the value as the default value to the
`.defineAttribute()` call:

```js
APP.MyType.Type.defineAttribute('typeStuff', 'This is some stuff');
```

This value can, of course, be changed from it's default during the course of the
application. The same rules apply:

```js
//  This changes the value for just 'APP.MyType'
APP.MyType.set('typeStuff', 'This is other stuff');

//  This has the new value
APP.MyType.get('typeStuff'); // This returns 'This is other stuff'
//  But this still has the default, shared value
APP.MySubType.get('typeStuff'); // This returns 'This is some stuff'

//  Messaging the special '.Type' object here - this will change it for the type
//  and all subtypes
APP.MyType.Type.set('typeStuff', 'This is other stuff');

//  Now this has the new value
APP.MyType.get('typeStuff'); // This returns 'This is other stuff'
//  And so does this one
APP.MySubType.get('typeStuff'); // This returns 'This is other stuff'
```

Note that, for the 'shared down the hierarchy' value, the standard JavaScript
'copy on write' semantics are in effect here. If we overwrite this shared value
at the `APP.MySubType` level using a `.set()` message to the special `.Type`
object, it will change it for `APP.MySubType` and any subtypes of it, but it
will not change the value for `APP.MyType`:

```js
//  Set the value at the APP.MySubType level to a different value
APP.MySubType.Type.set('typeStuff', 'This is actually nothing');

//  This works, but still has it's old value
APP.MyType.get('typeStuff'); // This returns 'This is some stuff'
//  This gets the new value
APP.MySubType.get('typeStuff'); // This returns 'This is actually nothing'

//  Define a new subtype of APP.MySubType
APP.MySubType.defineSubtype('APP.MySubSubType');
//  It already has the new value
APP.MySubSubType.get('typeStuff'); // This returns 'This is actually nothing'

```

##### Define An Instance Attribute (inherited by subtype instances):

This is the general form of defining an instance attribute on a TIBET type:

```js
<TypeRef>.Inst.defineAttribute('<attributeName>', defaultValue);
```

Since instance attributes are, by their very nature, not shared with other
instances, managing values for instance attributes is simpler than that of type
attributes.

Let's create an instance attribute on `APP.MyType`:

```js
APP.MyType.Inst.defineAttribute('instanceStuff');
```

Just like a instance method created in this way, by messaging the special
`.Inst` property of the type, we're able to create an Attribute **definition**
that is inherited by instances of subtypes of `APP.MyType`. Again, though, the
value assigned to each instance for that defined Attribute could be very
different.

Setting the value of an instance attribute is a very common operation:

```js
var newInst = APP.MyType.construct();
newInst.set('instanceStuff', 'This is some instance stuff');
```

Note that we can actually set a shared value for all instances of a type by
either supplying it as the default value when the instance attribute is defined
or by messaging the special `.Inst` object with a `.set()` call:

```js
//  This sets a shared value for all instances of APP.MyType
APP.MyType.Inst.defineAttribute('instanceStuff', 'This is some shared instance stuff');
//  So does this
APP.MyType.Inst.set('instanceStuff', 'This is some shared instance stuff');
```

One thing to note with regards to default instance values is that JavaScript's
copy-on-write semantics don't hold true for reference types (Array and Object in
particular) so you typically won't assign an Array or Dictionary in a
`.defineAttribute()` method. You'll set up the instance's value for reference
type variables in the type's `init()` method (discussed a bit later).

##### Define A Local Attribute (not inherited):

This is the general form of defining a local attribute on any TIBET object (or
'meta programmed' regular JavaScript object - see below for which regular
JavaScript objects are meta programmed in TIBET).

```js
<aRef>.defineAttribute('<attributeName>', defaultValue);
```

Local attributes affect **only the instance they're defined on** and they can be
used with (almost) any object in a running TIBET system:

```js
//  'localStuff' doesn't exist as an instance attribute on APP.MyType
var newInst = APP.MyType.construct();
//  So we define it right on the instance
newInst.defineAttribute('localStuff');
newInst.set('localStuff', 'This is some local stuff');
```

#### The callNextMethod() method

To 'call up' an inheritance chain in TIBET, you use the `.callNextMethod()`
method.

The `.callNextMethod()` name is specifically _not_ called `callSuper*` for a
variety of factors. Because JavaScript, and hence TIBET, can also have local
methods, calling a 'less specific' method (i.e. from a locally programmed method
to a shared method) can't really considered 'calling super'. Also, when you
factor in TIBET's form of multiple inheritance ('trait' inheritance - see
below), the whole notion of 'calling super' becomes a bit specious.

So the way that `.callNextMethod()` works is that when you message an object
that object might have a local method which can respond. If not, it looks at its
type's prototype. From there it moves on to the prototype (aka supertype) chain.

```js
APP.Dog.Inst.defineMethod('makeNoise', function() {
    this.soundOut('arf! arf!');
});

APP.Dog.defineSubtype('SmallDog');

APP.SmallDog.Inst.defineMethod('makeNoise', function() {
    this.increaseVolume();
    //  Call up to APP.Dog's 'makeNoise' instance method
    this.callNextMethod();
});
```

From a TIBETan perspective, since you can also message type objects themselves,
this chaining works for them as well. The type is checked for a local method
and, if one is found, it is executed. Otherwise, the 'type prototype' chain is
consulted and the method is dispatched along that chain.

```js
APP.Dog.Type.defineMethod('computeBreed', function() {
    this.set('breed', 'Plain');
    //  Do other stuff...
});

APP.Dog.defineSubtype('MuttDog');

APP.MuttDog.Type.defineMethod('computeBreed', function() {
    //  Call up to APP.Dog's 'computeBreed' *type* method
    this.callNextMethod();

    this.set('breed', this.get('breeds').join(' ');
});
```

TIBET takes all of this into account when computing the right methods to call.

#### Initializers

In TIBET you can initialize both instances and types. In both cases the object
being initialized is initialized only once.

For types, initialization happens after all types have been loaded but before
the `TP.core.AppStart` signal is dispatched by the TIBET infrastructure.

For instances, initialization happens after allocation but before the instance
is returned for use.

##### Define A Type Initializer:

You can define a one-time initializer for a type by defining an `initialize`
type method:

```js
<TypeRef>.Type.defineMethod('initialize', function() { 
    // DO NOT CALL callNextMethod here!

    // Perform one-time type configuration...
    ...
});
```

Type initializers _must not_ call their supertype initializer. TIBET will do
that automatically.

##### Define An Instance Initializer:

You can control instance initialization by creating an `init` instance method
for the type:

```js
<TypeRef>.Inst.defineMethod('init', function() {
    // Do this first, or right after inbound parameter cleanup.
    this.callNextMethod();

    // Custom initialization work here...
    ...

    // Return an alternative object if you need to here.
});
```

All instance initializers should invoke `.callNextMethod()` to ensure 'top-down'
(i.e. supertype all the way down to subtype) initialization occurs properly.

#### Overrides

Using inheritance implies you'll often need to alter how a subtype responds to
messages. With TIBET you can easily override supertype methods and invoke them
via `.callNextMethod()` as needed in your new implementation.

##### Override (and invoke) A Supertype Method:

The first step to overriding is simply to define the method in a subtype:

```js
<TypeRef>.Inst.defineMethod('doX', function() {
    // Do this to invoke the supertype verion...
    this.callNextMethod();

    // Add your custom stuff here...
});
```

If you need to change the parameters being passed to the supertype call use this
variant:

```js
<TypeRef>.Inst.defineMethod('doX', function() {
    // Adjust parameters as needed...

    // Call super with explicit parameters. 
    this.callNextMethod(a, b, c, ...);

    // More custom stuff here...
});
```
##### Override A Constructor (advanced):

While it's not common to override the actual constructor function for a type you
can do it. The default `construct()` method invokes an allocation function to
get an instance, then invokes the `init()` method of that instance.

Normally you can simply override `init()` and you're all set. But what if you
want your type to manage allocation differently? Perhaps you want to manage a
singleton, or count instance creations, etc. 

In those cases you can override `construct()`, which effectively puts you ahead
of the invocation of the underlying `new` invocation which typically happens in
the allocator.

```js
<TypeRef>.Type.defineMethod('construct', function() {
    //  Manage object creation here. usually via a 
    //  callNextMethod(), but possibly this.$alloc()
    var inst = ....

    //  Be sure to invoke 'init' and return it's value.
    return inst.init(); 
});
```

### Encapsulation

To support encapsulation to the greatest extent possible, TIBET implements a
standard `set()`/`get()` method pair that offers a lot of power without some of
the limitations of native setter/getter functions.

Let's say we want to access the lastname of a new instance of Person:

```js
inst = Person.construct();
lname = inst.get('lastname');
```

When the `get()` method is invoked, TIBET first looks for a method of the name
`getBlah` where `Blah` is the title case version of whatever you've queried for.
So in our example, TIBET would attempt to find a `getLastname()` method to
invoke. If found, that method is run. If not, the `get()` call resorts to
calling a lower-level routine (`$get()`) to access the data. 

The `set()` call operates in precisely the inverse fashion, with the additional
feature that `set()` will signal a state change notification if the new value
differs from the old value.

The nice thing about this approach is:

- consumers don't have to know where the data is to access it,
- you don't have to write hundreds of `setBlah`/`getBlah` methods, and
- consumers of types can use a late-bound and specializable API.

The best part of the TIBET approach is the impact on maintainability. 

As you need to implement smarter setters and getters in your application they
automatically get used, without you having to go back and update the code that
calls them.

If all this sounds similar to the behavior of the setter and getter
functionality which has found its way into modern browsers via ECMAScript
Edition 5, it should. Even still, we believe even in modern environments having 
complete control over the API via methods you can override and extend with
additional parameters is worth it.

### Polymorphism

As defined, polymorphism just means that different objects of random types can
respond to a message.

In TIBET you can provide the implementations which back those messages in a
number of ways:

- Inheritance - Types across the system can inherit their method
  implementations.
- Traits - Traits are a mechanism used to provide a form of multiple
  inheritance. They avoid many of the problems with multiple inheritance by
  providing mechanisms for explict conflict resolution of same-named methods.
- Inference - Objects can perform automatic type conversion to an implementing
  type.

Of these three, two are particularly interesting since they diverge from how
many other systems work.

##### Traits

!!! TODO !!!

##### Inferencing

When methods are defined in TIBET the system keeps track of which objects
implement each method signature as part of the system's metadata. The system
also creates a default implementation as a method backstop. 

The result is a TIBET implementation of something similar to Smalltalk's
`doesNotUnderstand:` (DNU), Objective-C's `forwardInvocation:`, or Ruby's
`method_missing()`. TIBET's handling of a DNU is where things get interesting.

As a trivial example let's say you have a String and you'd like to round the
value. You want to say:

```js
'123.45'.round(); 
```

By default Strings don't respond to `.round()`. But Numbers do and Strings know
how to transform themselves into Numbers. Thanks to its metadata TIBET knows
this and can use it to resolve that unimplemented method for us.

Moreover, TIBET is smart about the transformation and performs this process by
creating a `.round()` method for Strings and storing it on the object/type in
question so the next time you invoke `.round()` there’s no overhead:

Here's a sample of TIBET's log output for that operation: 

```js
1005162316358 INFER: String 123.45 triggered DNU round()
1005162316361 INFER: Checking Guardians for round()
1005162316364 INFER: Checking Guardians for round() failed to produce results.
1005162316366 INFER: Inferring this.asNumber().round()
1005162316369 INFER: Invoking 123.45.asNumber().round();
1005162316372 INFER: Generating method:
var obj, res;
obj = this.asNumber();
res = obj.round.apply(obj, arguments);
return res;
```

In the case of TIBET, running the system actually makes it both faster and
_smarter_. Inferred functionality can be saved for future use. In a sense, you
can write your application more quickly because TIBET is literally writing some
of it for you.

Of course, the implication for polymorphism should also be clear. Objects that
don't respond directly to certain methods can often be treated polymorphically
by TIBET. The inferencer will do the work of writing all those wrapper functions
for you.

# Summary

Our experience shows that while a functional programming model is effective,
particularly for smaller applications, it often fails to stay manageable as
application size grows. Strict discipline is required to avoid issues.

With a classical OO structure the code tends to be more self-organizing and
predictable for new developers joining a team. This is consistent with what
we've seen with other convention-over-configuration tools.

With TIBET we've taken what we believe are the most important features of
classical OO and added a few innovative twists to help them keep code size
small. This latter consideration is key for code deploying via HTTP.

Finally, having control over type definition gives TIBET a huge store of
metadata which helps drive both the runtime system and our
[development tools](Home#wiki-tools).
