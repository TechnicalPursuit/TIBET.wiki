Back in 1997 we built a 50,000 line JavaScript application that ran entirely in
the browser using nothing but JSON on the wire to communicate with an Oracle
database. To organize the code via types we used a clone() method similar to
today's extends(). It worked. But it didn't scale well and it led to a very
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

To support our feature requirements TIBET uses functions rather than
several commonly used JavaScript keywords and idioms. You can think of
it as an opinionated dialect of JavaScript. A strongly opinionated
dialect.

For example, TIBET uses a construct() method rather than the `new` keyword to
create new instances. Likewise, TIBET uses `set()` and `get()` methods rather
than direct property access for all attribute manipulations.

Our [TIBET vs. JavaScript](TIBET-vs-JS) document gives you the full list
of differences when writing TIBET rather than native JavaScript. It's
not a huge list, but some of the changes aren't optional if you want
your TIBET applications to function properly.

As that document discusses most of our changes follow from our decision
to make TIBET a classical OO platform.

# OO Definitions

Ask 100 programmers what object-orientation is and you're likely to get 100
distinct answers. It's an unfortunate reality of our industry that terms
are often twisted by marketers until they start to lose their clarity and
their value. Still, we'll venture that OO is defined by three key features:
messaging, polymorphism, and encapsulation. While not strictly required
we believe inheritance's contributions to reuse make it worthwhile as
well.

Because we want to be clear about what _we_ mean when we discuss OO
we've taken a few paragraphs in each section which follows to define each
term as we use it. You can disagree. Just be aware TIBET uses these
definitions.

### Messaging

The operations a particular object can perform to get work done are typically
referred to as methods. Methods associated directly with a type are known as
type methods or, in some languages, static methods. Methods
associated with individual instances of a type are known as instance
methods. Certain languages (VB, Self, JavaScript, etc.) also allow
individual instances to have methods which are local to the instance. We
call these local methods.

Invoking a particular method on an object is referred to as messaging
the object.

Messaging is perhaps the central feature of OO in that its use directly
supports the other two key features. If you're not using messages you're
unlikely to be leveraging polymorphism and you're probably violating
encapsulation.

### Polymorphism

The most misunderstood element of OO has to be <a
href="http://en.wikipedia.org/wiki/Polymorphism_(computer_science"
target="_blank">polymorphism</a>. For our purposes the definition is
simple:

```
The provision of a single interface to entities of different types.
```

In terms of how polymorphism is achieved, whether by subtyping,
generics, or some other means, we try to avoid putting any constraints
on the development model. For what it's worth TIBET supports pretty much
all variants.

### Encapsulation

One could argue that without encapsulation you can't possibly have
objects. After all, a defining characteristic of an object is the
integration of state and behavior -- particularly integration such that
the state can't be corrupted. That means using only messaging for access
and completely encapsulating the state.

Encapsulation is what protects programmers from corrupting data by manipulating
it directly. You'd never do that, right?

### Inheritance

Inheritance is the ability of children to reuse behavior and attributes
defined by their ancestors. In programming terms, the children are
referred to as subclasses or subtypes, while ancestors are referred to
as superclasses or supertypes.

TIBET uses the term type rather than class specifically to avoid
confusion with the reserved `class` keyword in JavaScript.  TIBET types
are _not_ JavaScript classes, nor is it likely they ever will be.

When children can inherit from multiple parents that's known as
multiple inheritance, an extension over the single-parent form
referred to as single inheritance.

Inheritance isn't the only way to achieve reuse but we feel it's the
one most suitable to building large-scale applications. In our
experience JavaScript's functional approach tends to degrade at about
30k lines of code.

# TIBET-an OO

With our definitions in place let's look at how TIBET supports the core
tenets of Object-Oriented development.

### Messaging

Messaging is built in to JavaScript via the `.` and `()` operators so to
some extent messaging support is outside of TIBET's scope, it's a
natural feature of the underlying platform.

Unfortunately the JavaScript language doesn't use messaging for some of
it's most critical functionality. Instead JavaScript has taken a
`keyword` approach which robs it of significant power. 

TIBET changes that, replacing most keywords with methods, putting
control back in your hands.

Specific examples of TIBET's methods-first mindset can be found
throughout the sections which follow.

### Inheritance

While inheritance is a bit orthoganal to pure OO we consider it a
first-class citizen in TIBET because it has such a direct impact on how
types, their attributes, and their methods are defined.

There's a good discussion in [TIBET vs. JavaScript](TIBET-vs-JS)
about the shift from keywords to methods as they relate to type
construction. We'll simply summarize the TIBET API here.

#### Inheritance Structure

###### Define A Subtype: 

```
Supertype.addSubtype('NewSubtype');
```

###### Define A Namespaced Subtype: 

```
// Use this for JavaScript namespace.
Supertype.addSubtype('NamespaceName.Subtype');

// or

// Use this for an XML namespace.
Supertype.addSubtype('NamespaceName:Subtype');
```

###### Define A Delegate (non-invasive multiple inheritance):

```
NewSubtype.addGuardian(GuardianType);
```

#### Behavior Definition

###### Define A Type Method (inherited by subtypes): 

```
NewSubtype.addTypeMethod('aTypeMethod', function() {
  // type method functionality
});
```

###### Define An Instance Method (inherited by subtype instances): 

```
NewSubtype.addInstMethod('anInstMethod', function() {
  // inst method functionality
});
```

###### Define A Local Method (not inherited):

```
anyObject.addLocalMethod('aLocalMethod', function() {
  // method functionality only this object will have.
});
```

#### Attribute Definition

Having defined your type structure and the behavior of the various types and
their instances, you’ll want to define attributes next. As you might imagine,
the methods for attribute definition follow a similar pattern to those for
method definition.

###### Define A Type Attribute (inherited by subtypes):

```
NewSubtype.addTypeAttribute(‘attributeName’, defaultValue);
```

###### Define An Instance Attribute (inherited by subtype instances):

```
NewSubtype.addInstAttribute(‘attributeName’, defaultValue);
```

###### Define A Local Attribute (not inherited):

```
anInstanceOrType.addLocalAttribute(‘attributeName’, attributeValue);
```

One thing to note is that JavaScript’s copy-on-write semantics don’t hold true
for reference types (Array and Object in particular) so you typically won’t
assign an Array or Dictionary in an addInstAttribute method, you’ll set up
the instance’s value for reference type variables in the type’s init method
(discussed a bit later).

###### Define A Shared Type Attribute (inherited by subtypes but shared value):

```
NewSubtype.setTypeAttribute(‘attributeName’, sharedValue);
```

Shared attributes are rare, but they’re occasionally useful. These work similar
to pooled variables from Smalltalk, allowing a set of types to have a common
shared value for an attribute. This is a little different from a type attribute
defined via addTypeAttribute in which each Type object has a unique value for
the attribute.

#### Initializers

In TIBET you can initialize both instances and types. In both cases the
object being initialized is initialized only once.

For types initialization happens after all types have been loaded but
before AppStart is signaled.

For instances it happens after allocation but before the instance is
returned for use.

All instance initializers should invoke `callNextMethod` to ensure top-down
initializtion occurs properly. Type initializers _must not_ call their
supertype initializer. TIBET will do that automatically.

###### Define A Type Initializer:

You can define a one-time initializer for a type by defining an
`initialize` type method:

```
NewSubtype.addTypeMethod(‘initialize’, function() { 
  // DO NOT CALL callNextMethod here!

  // Perform one-time type configuration...
  ...
});
```

##### Define An Instance Initializer:

You can control instance initialization by creating an 'init' instance
method for the type:

```
NewSubtype.addInstMethod(‘init’, function() {
  // Do this first, or right after inbound parameter cleanup.
  this.callNextMethod();

  // Custom initialization work here...
  ...

  // Return an alternative object if you need to here.
});
```

#### Overrides

Using inheritance implies you'll often need to alter how a subtype
responds to messages. With TIBET you can easily override supertype
methods and invoke them as needed in your new implementation.

###### Override (and invoke) A Supertype Method:

The first step to overriding is simply to define the method in a
subtype:

```
NewSubtype.addInstMethod('doX', function() {
  // Do this to invoke the supertype verion...
  this.callNextMethod();

  // Add your custom stuff here...
});
```

If you need to change the parameters being passed to the supertype call
use this variant:

```
NewSubtype.addInstMethod('doX', function() {
  // Adjust parameters as needed...
 
  // Call super with explicit parameters. 
  this.callNextMethod(a, b, c, ...);

  // More custom stuff here...
});
```
###### Override A Type Constructor (advanced):

While it's not common to override the actual constructor function for
a type you can do it. The default `construct()` method invokes an
allocation function to get an instance, then invokes the `init()` method
of that instance.

Normally you can simply override `init()` and you're all set. But what
if you want your type to manage allocation differently? Perhaps you want
to manage a singleton, or count instance creations, etc. 

In those cases you can override `construct()`, which effectively puts
you ahead of the invocation of `new` which typically happens in the
allocator.

```
NewSubtype.addTypeMethod(‘construct’, function() {
  // Manage object creation here. usually via a 
  // callNextMethod, but possibly this.$alloc()
  var inst = ....

  // Be sure to invoke 'init'....
  return inst.init(); 
});
```

#### The callNextMethod method

The `callNextMethod` name is specifically _not_  `callSuper*` because
JavaScript, and hence TIBET, can also have local methods.

If you message an object that object might have a local method which can
respond. If not it looks at its type's prototype. From there it moves on
to the prototype (aka supertype) chain.

Note that the first step in that process does not go to the supertype
of the object. It goes from the object to the object's type. In some
sense it goes to the next prototype, which may not be up but rather
sideways.

TIBET takes all of this into account when computing the right methods to
call.

### Polymorphism

As defined, polymorphism just means that different objects of random
types can respond to a message.

In TIBET you can provide the implementations which back those messages
in a number of ways:

- Inheritance - Types across the system can inherit their method
  implementations.
- Guardians - Guardians are delegates checked when the needed method
  wasn't inherited.
- Mixins - You can mix in (aka copy) methods from any object to any
  other object.
- Inference - Objects can perform automatic type conversion to an
  implementing type.

Of these four two are particularly interesting since they diverge from
how many other systems work.

##### Guardians

In TIBET you can not only define a supertype, you can add one or more
guardians for a type. Each type can have one and only one true
supertype, but it can have any number of guardians.

A guardian is a type whose methods serve as backups for cases where the
type itself doesn't have an implementation. This gives you a form of
multiple inheritance, but one that is explicitly ordered and specific to
the type.

##### Inferencing

When methods are defined in TIBET the system keeps track of which objects
implement each method signature as part of the system's metadata. The system
also creates a default implementation as a method backstop. 

The result is a TIBET implementation of something similar to Smalltalk's
doesNotUnderstand (DNU), Objective-C's forward, or Ruby's method\_missing.
TIBET's handling of a DNU is where things get interesting.

As a trivial example let's say you have a String and you'd like to round the
value. You want to say:

```
"123.45".round(); 
```

By default Strings don't respond to round(). But Numbers do and Strings
know how to transform themselves into Numbers. Thanks to its metadata
TIBET knows this and can use it to resolve that unimplemented method for
us.

Moreover, TIBET is smart about the transformation and performs this process by
creating a round() method for Strings and storing it on the object/type in
question so the next time you invoke round() there’s no overhead:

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
them for you. As long as the baseline type conversions are sound you'll
get valid results.

With TIBET, the interface for an object is actually the sum of the interfaces
of all the types it can be converted to, plus its own interface. When we say
there are over 3000 methods in TIBET we're not counting all those inferences.
That means TIBET is a lot more powerful, supporting a lot more functionality,
than it appears to.

### Encapsulation

To support encapsulation to the greatest extent possible, TIBET
implements a standard set()/get() method pair that offers a lot of power
without some of the limitations of native setter/getter functions.

Let's say we want to access the lastname of a new instance of Person:

```
inst = Person.construct();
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

The best part of the TIBET approach is the impact on maintainability. 

As you need to implement smarter setters and getters in your application they
automatically get used, without you having to go back and update the code that
calls them.

If all this sounds similar to the behavior of the setter and getter
functionality which has finally found its way into modern browsers it
should. Of course, TIBET has had this feature since 1999. Still, we
believe even in modern browsers having complete control over the API via
methods you can override and extend with additional parameters is worth
it.

# Summary

With full support for type and instance inheritance, single and multiple
inheritance, mix-ins, interfaces, and local programming there truly isn't
anything you can't model efficiently in TIBET. 

Unsure about the value of things like multiple inheritance? We've found it's
critically useful. Look over the HTML tag hierarchy and try to model it
efficiently in single-inheritance. Unfortunately, you can't.

Select's are groups. Forms are groups. Radio's are groups. Lists are groups.
Each has elements that behave as items. But none would properly fall below
the other in an isA relationship.

With TIBET we define Groupness and Itemness as types, and then map it onto
each of these types, keeping the system small and reusing common functionality.
A single-inheritance model would require duplicate code, defeating the purpose
of the whole reuse thing. Using TIBET’s guardian support is essentially like
having aspect-oriented JavaScript. 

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



