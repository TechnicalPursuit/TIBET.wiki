Back in 1997 we built a 50,000 line JavaScript application that ran entirely in
the browser using nothing but JSON on the wire to communicate with an Oracle
database. To organize the code via types we used a clone() operation similar to
today's extends(). It "worked". But it didn't scale well and it led to a very
brittle inheritance and message-overriding model.

As we continued to develop in JavaScript we found ourselves needing a much
better way of managing inheritance and the things which naturally follow
including reflection, invoking or overriding supertype methods, etc. So we
created it.

TIBET is a classical type-based object-oriented platform with a metaobject
system supporting reflection, delegation, missing methods, and more. Most
importantly TIBET is 100% pure JavaScript.

The primary goals of TIBET's OO subsystem include:

- Supporting full behavior and property inheritance for types and instances,
- Providing low-maintenance ways to override or invoke supertype methods, and
- Supporting encapsulation and late-binding to isolate properties and methods.

### The TIBET "Dialect"

To support our feature requirements TIBET uses functions to replace many of the
commonly used keywords and idioms in JavaScript, particularly around object
construction and property access. You can think of it as a dialect of
JavaScript.

For example, TIBET uses a construct() method rather than the `new` keyword to
create new instances. Likewise, TIBET uses `set()` and `get()` methods rather
than direct property access for all attribute manipulations.

Check out [TIBET for JavaScript Programmers](TIBET-vs-JS) for a full discussion
of the common deltas when using TIBET.

# Object-Oriented JavaScript

Ask 100 programmers what object-orientation is and you're likely to get 100
distinct answers. It's an unfortunate reality of our industry that terms
are often twisted by marketers until they start to lose their clarity and
their value. Still, we'll venture that OO is defined by four key features:
messaging, encapsulation, polymorphism, and inheritance.

For purposes of this discussion, messaging has little impact as all languages
claiming any support of OO seem to support messaging syntax in some form or
another. Support for the other three is where OO languages tend to differ.

### Inheritance

Inheritance is, quite simply, the ability of children to reuse behavior and
attributes defined by their ancestors. In programming language terms, the
children are referred to as subclasses or subtypes, while ancestors are referred
to as superclasses or supertypes. (TIBET uses the term "type" rather than
class.)

When children can inherit from multiple parents that's known as "multiple
inheritance", an extension over the single-parent form known as "single
inheritance" found in most languages.

The operations a particular object can perform to get work done are typically
referred to as methods. Methods associated directly with a type are known as
"type methods". Methods associated with individual "instances" of a Type are
known as instance methods. Certain languages (VB, Self, JavaScript, etc.) also
allow individual instances to have methods which are "local" to the instance,
and not shared by other objects. In TIBET we refer to these as "local methods". 

OO languages differ greatly on their treatment of types. Some use a type model
in which the type object isn't a true object (i.e it doesn’t inherit behavior
from a "metatype"). C++ and Java are examples. While Java is certainly better
than C++ in this regard, there are limitations in Java resulting from the fact
that Java classes aren't true instances. These limitations become most obvious
when dealing with class methods and inheritance of class behavior.

##### TIBET-an OO

TIBET's support for inheritance includes type objects as first-class citizens.

For example, type methods in TIBET can override and invoke supertype type
methods. Java, for example, does not fully support this. While Java class
methods can "shadow" or conceal ancestral methods, they don't override them.

TIBET provides full reflection capability, allowing you to query the system for
types, methods, and attributes at the type, instance, and local levels. TIBET's
reflection and inheritance function even in the face of run-time modification. 

Native JS, and other JS libraries, don't support reflection in this fashion
since they don't have a meta-system. As you may know, JavaScript’s typeof
operator can't tell you the type of an object with any detail.

In addition to classical inheritance you can still "mix in" behavior in a
fashion similar to how `extends` works in other frameworks. You can tell an
object to mix in a method or set of methods from any other object in the
system. You can also mix in attribute values as needed to support method
requirements.

Because it's based on JavaScript, a language which supports local
specialization of instances, TIBET also supports local methods and attributes
at the type and instance level. Every object has the ability to be completely
unique.

To keep all this functionality easy to use TIBET uses a set of common functions
to create types and instances, or to associate behavior with types or
instances. This approach is different from JavaScript as well as most other
languages in which a keyword is typically used rather than a function. 

A few examples help show how TIBET makes using inheritance simple from a
definition perspective.

##### Define a new Subtype (addSubtype): 

```
Supertype.addSubtype('NewSubtypeName');
```

##### Define a new Subtype with a "namespace" qualifier: 

```
Supertype.addSubtype('NamespaceName:SubtypeName');
```

##### Define a multiple-path lookup chain aka a 'delegate' (addGuardian):

```
NewSubtypeName.addGuardian(GuardianType);
```

##### Define a type method (addTypeMethod): 

```
NewSubtypeName.addTypeMethod('aTypeMethod', function() {
  // type method functionality
});
```

##### Define an instance method (addInstMethod): 

```
NewSubtypeName.addInstMethod('anInstMethod', function() {
  // inst method functionality
});
```

##### Define a "local" method (addLocalMethod):

```
anInstanceOrType.addLocalMethod('aLocalMethod', function() {
  // local method functionality only this object will have
});
```

Having defined your type structure and the behavior of the various types and
their instances, you’ll want to define attributes next. As you might imagine,
the methods for attribute definition follow a similar pattern to those for
method definition.

##### Define a type attribute (addTypeAttribute):

```
NewSubtypeName.addTypeAttribute(‘attributeName’, defaultValue);
```

##### Define a type constant (addTypeConstant):

```
NewSubtypeName.addTypeConstant(‘CONSTANT_NAME’, constantValue);
```

##### Define an instance attribute (addInstAttribute):

```
NewSubtypeName.addInstAttribute(‘attributeName’, defaultValue);
```

##### Define a local attribute (addLocalAttribute):

```
anInstanceOrType.addLocalAttribute(‘attributeName’, attributeValue);
```

One thing to note is that JavaScript’s copy-on-write semantics don’t hold true
for reference types (Array and Object in particular) so you typically won’t
assign an Array or "Dictionary" in an addInstAttribute method, you’ll set up
the instance’s value for reference type variables in the type’s "init" method
(discussed a bit later).

##### Define a shared type attribute (setTypeAttribute):

```
NewSubtypeName.setTypeAttribute(‘attributeName’, sharedValue);
```

Shared attributes are rare, but they’re occasionally useful. These work similar
to "pooled" variables from Smalltalk, allowing a set of types to have a common
shared value for an attribute. This is a little different from a type attribute
defined via addTypeAttribute in which each Type object has a unique value for
the attribute.

##### Define a type initializer (initialize):

You can define a one-time execution method for types to initialize their values
by creating an `initialize` method for the type. TIBET will automatically find
and execute these methods when your type loads:

```
NewSubtypeName.addTypeMethod(‘initialize’, function() { 
  // Initialize the type once, on load.
});
```

##### Define an instance initializer (init):

You can control instance initialization by creating an instance method named
‘init" for your types:

```
NewSubtypeName.addInstMethod(‘init’, function() {
  this.callNextMethod();
  //  custom initialization work here
  return this;
});
```

There are a couple things to note here that are unique to TIBET.

First, you should almost always use the `callNextMethod` method, TIBET’s
version of "callSuper". This ensures that supertype instance initialization
occurs in the proper top-down order.

Second, you should return the object which should be used as the instance. Note
that you can return an object other than ‘this’ if you desire, allowing you to
further specialize types if necessary.

Third, you might note that the function (i.e. your method body) is actually
being passed as a parameter to the addInstMethod function, so there should not
be a semicolon after the closing curly brace or you’ll get a syntax error.
Following TIBET coding style guidelines will save you trouble.

##### Override a type constructor (construct);

Yes, you can change how objects of a type are created, just override
construct(). It’s a bit tricky and you may want to review the various
implementations of construct in the TIBET source, but you can use this approach
to implement singletons, to keep instance registries, or support other
functionality. 

```
NewSubtypeName.addTypeMethod(‘construct’, function() {
  //  manage object creation here. usually via a 
  //  callNextMethod, but possibly this.$alloc()
});
```

As you can see, with TIBET you have complete control of virtually every aspect
of things.

##### Invoke a supertype method implementation (from a type or instance): 

```
// with an explicit argument list
this.callNextMethod(arg1, arg2, ...);
```

OR

```
// using the arguments array of the current method (implicit)
this.callNextMethod();
```

TIBET’s callNextMethod routine works from local to instance or type searching
for the next method that should be called.

For example, if you have a local method defined on an instance the next method
to call would be the instance method of the same name as defined for the
receiving instance’s type. If that type doesn’t have an instance method of that
name the search will begin working its way up the type hierarchy to find the
next method. This process works for both instance method and type methods so
you can locally program any object and still callNextMethod properly.

### Polymorphism

The most misunderstood element of OO has to be polymorphism. Because many
programmers have been weaned on static class-based, single-inheritance,
single-root systems they often equate polymorphism with inheritance. It’s such
a problem a new term, "duck typing", has arisen to say "polymorphic but not via
inheritance" (which is redundant).

TIBET supports polymorphism in the most flexible fashion possible. Since local
programming is possible in TIBET you can define methods of the same name on any
combination of instances you like, without using inheritance to do it. You can
also do this via a guardian or via mixins, neither of which rely on inheritance.

Most importantly, you can add a common root method as a default implementation.
This is useful since without being able to simply message an object and rely on
it to respond you don't really have the freedom polymorphism is designed to
provide -- you have to fall back on type-checking (or at least
interface-checking) before messaging.

TIBET also supports polymorphism across types and instances. Java, for example,
can't do this since a type and instance method of the same name cannot exist.
This becomes particularly important in the TIBET [Tag
System](The-TIBET-Tag-System) where a type or instance may be handing events.

In TIBET, you can simultaneously leverage inheritance and override method
implementations at any level of the type hierarchy. When invoked via
JavaScript's method invocation syntax (obj.func()) the proper method
implementation will be found and executed whether you're targeting a type or an
instance.

TIBET takes polymorphism one step further however, offering a truly
groundbreaking feature in support of polymorphic programming – method
inference.

When methods are defined in TIBET the system keeps track of which objects
implement each method signature as part of the system's metadata. The system
also creates a "default implementation" as a method "backstop". 

The result is a TIBET implementation of something similar to Smalltalk's
"doesNotUnderstand" (DNU), Objective-C's "forward", or Ruby's "method\_missing".
TIBET's handling of a DNU is where things get interesting.

As a trivial example let's say you have a String and you'd like to round the
value contained in that string as in: 

```
"123.45".round(); 
```

Strictly speaking, Strings don't respond to round(). But Numbers do and Strings
know how to transform themselves into Numbers via asNumber(). Thanks to its
metadata TIBET knows all of this so TIBET can automatically perform the
transformation and return the proper result.

Moreover, TIBET is smart about the transformation and performs this process by
creating a round() method for Strings and storing it on the object/type in
question so the second time you invoke round() there’s no overhead, it’s as if
you wrote the method yourself. 

Here's a sample of TIBET's log output for that operation: 

```
1005162316358 INFER: String 123.45 triggered DNU round()
1005162316361 INFER: Checking Guardians for round()
1005162316364 INFER: Checking Guardians for round() failed to produce results.
1005162316366 INFER: Inferring this.asNumber().round()
1005162316369 INFER: Invoking 123.45.asNumber().round();
1005162316372 INFER: Generating method:
var obj;
var res;
obj=this.asNumber();
res=obj.round.apply(obj, arguments);
return res;
```

In the case of TIBET, running the system actually makes it both faster and
_smarter_. Inferred functionality can be saved for future use. In a sense, you
can write your application more quickly because TIBET is literally writing some
of it for you.

Of course, the implication for polymorphism should also be clear. Objects that
don't respond directly to certain methods can often be treated polymorphically
by TIBET. The inferencer will do the work of writing all those wrapper
functions for you. Unlike Java where you'd be writing multiple versions of
round() for each and every combination of types in the system, TIBET writes
them for you. As long as the baseline type conversions are sound (not lossy)
you'll get proper results.

With TIBET, the interface for an object is actually the sum of the interfaces
of all the types it can be converted to, plus its own interface. When we say
there are over 3000 methods in TIBET we're not counting all those inferences.
That means TIBET is a lot more powerful, supporting a lot more functionality,
than it appears to.

### Encapsulation

One could argue that without encapsulation you can't possibly have objects.
After all, the defining characteristic of an object was supposed to be the
integration of state and behavior -- particularly integration such that the
state couldn't be corrupted. That meant using only behaviors, and completely
encapsulating the state.

Encapsulation is what protects programmers from corrupting data by manipulating
it directly. You'd never do that, right?

If inheritance is about reuse and polymorphism is about thinking in interfaces
(aka "abstract types" or, G\*d forbid, "duck" types if you prefer) then
encapsulation is about thinking about messaging objects rather than poking at
slots.

To support encapsulation to the greatest extent possible, TIBET implements a
standard set()/get() method pair that offers a lot of power. While
encapsulation isn't strictly enforced in TIBET it is certainly _encouraged_ by
these interfaces.

As shown earlier, TIBET uses a function-based syntax to define types and their
attributes. Here's a sample type:

```
MyType.addSubtype('MySubtype');

MySubtype.addInstAttribute('lastname');

MySubtype.addInstMethod('getLastname', function() {
  return this.$get('lastname');
});
```

In TIBET, you define attributes using the add\*Attribute() method on the object
you're targeting. Where does it put the attribute? Currently in the same place
you'd expect it, directly on the object if it's a local attribute, or on the
proper prototype object if its a Type or Instance attribute. That means doing
direct slot access (in violation of encapsulation) will work.

To avoid the direct slot approach and offer some additional power TIBET
requires the use of get() and set() methods or certain other functions don't
operate properly. It's a not-so-gentle way of saying we enforce set()/get().
Each of these methods follows a simple lookup strategy.

Let's say we want to access the lastname of a new instance of MySubtype, a form
of Person:

```
inst = MySubtype.construct();
lname = inst.get('lastname');
```

When the get() method is invoked, TIBET first looks for a method of the name
getBlah where Blah is the title case version of whatever you've queried for. So
in our example, TIBET would attempt to find a getLastname method to invoke. If
found, that method is run. If not, the get() call resorts to calling a
lower-level routine ($get) to access the data. 

The set() call operates in precisely the inverse fashion, with the additional
feature that set() will signal a state change notification if the new value
differs from the old value.

The nice thing about this approach is:

- consumers don't have to know where the data is to access it,
- you don't have to write hundreds of setBlah/getBlah methods, and
- consumers of types can use a late-bound and specializable API.

The best part of the TIBET approach is it's impact on maintainability. 

As you need to implement smarter setters and getters in your application they
automatically get used, without you having to go back and update the code that
calls them. This is similar to the behavior of the setter and getter
functionality which has finally found its way into modern browsers, but TIBET's
set() and get() calls provide more power and control.

There's a lot more possible though. Imagine that TIBET's implementation of
add\*Attribute decided to store the data somewhere else, somewhere other than
directly on the object. And imagine that the get() call knew how to find it.
Now, when you break the rules and try to get the data via a slot call you'll
find an error instead. 

Where the set/get calls actually search could vary based on public, private,
protected, or final attribute status. Currently TIBET coding standards use
prefixes of underscore for protected and a dollar sign ($) for private. Two
dollar signs ($$) signifies an internal variable. All other variables are
considered "public". Of course, true enforcement of that's all in the future.
But the API to make it possible is there today – itself an example of
encapsulation at work :).

# Summary

With full support for type and instance inheritance, single and multiple
inheritance, mix-ins, interfaces, and local programming there truly isn't
anything you can't model efficiently in TIBET. 

Unsure about the value of things like multiple inheritance? We've found it's
critically useful. Look over the HTML tag "hierarchy" and try to model it
efficiently in single-inheritance. Unfortunately, you can't.

Select's are groups. Forms are groups. Radio's are groups. Lists are groups.
Each has elements that behave as "items". But none would properly fall below
the other in an isA relationship.

With TIBET we define "Groupness" and "Itemness" as types, and then map it onto
each of these types, keeping the system small and reusing common functionality.
A single-inheritance model would require duplicate code, defeating the purpose
of the whole "reuse thing". Using TIBET’s guardian support is essentially like
having "aspect-oriented JavaScript". 

For polymorphism TIBET clearly raises the bar. None of today's common languages
support the functionality found in TIBET's method inferencing and type
conversion system. And yet, these features allowed us to write a system that
remains small but includes an incredible amount of power. If you compute the
total number of possibilities for polymorphic behavior via inferencing, the API
for TIBET would likely run into the tens of thousands of methods.

TIBET does have some things on the horizon that should make it a lot easier to
enforce encapsulation to some degree. We've got some room to grow by enforcing
set()/get() utilization. Once you've got control over the API all things are
possible -- which is what encapsulation is all about.

So why put all this energy into OO support? Simple. Reuse matters even more
when you're not only trying to build serious applications but trying to keep
them small enough to serve from an embedded device or over a slow web
connection. 

Inheritance and polymorphism support in TIBET are aimed squarely at reducing
code size, as is our get()/set() model. We've worked hard to provide these
features not simply because they work to keep application development
manageable, they work to keep the applications small.



