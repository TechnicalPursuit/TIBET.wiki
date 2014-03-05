## Introduction

If you can leverage industry-wide patterns in your development process it often
makes your code more accessible to other developers and easier to maintain.

TIBET leverages a large number of patterns and makes it easy for you to
leverage many in your code. In the sections below we provide some simple
references to pattern usage in TIBET.

# Creational Patterns

### Abstract Factory

Provide an interface for creating families of related or dependent objects
without specifying their concrete classes. 

##### TIBET Examples:

Any class where `Type.isAbstract(true);`

### Builder

Separate the construction of a complex object from its representation so that
the same construction process can create different representations.

###### TIBET Examples:

Tag processing leverages this pattern since the invoking object defers to the
tag types to build the proper content.

### Factory Method

Define an interface for creating and object, but let subclasses decide which
class to instantiate. Factory Method lets a class defer instantiation to
subclasses.

##### TIBET Examples:

```js
Type.$alloc()
Type.construct()
Type.constructViaSubtype()
```

### Prototype

Specify the kinds of objects to create using a prototypical instance, and
create new objects by copying this prototype.

##### TIBET Examples:

XMPP classes, RSS classes, etc. which `cloneNode` to create their nodes.

### Singleton

Ensure a class has only one instance, and provide a global point of access to
it.

##### TIBET Examples:

`browser` is a global singleton instance of a TPBrowser subtype.

Many tag types leverage singletons via `shouldUseSingleton` which is built in.

# Structural Patterns

### Adapter

Convert the interface of a class into another interface clients expect. Adapter
lets classes work together that otherwise couldn't because of incompatible
interfaces.

##### TIBET Examples:

The `TP.core.Adaptor` hierarchy.

`TP.lang.Object` `addAspect()` calls and `get()`/`set()` machinery.

### Bridge

Decouple an abstraction from its implementation so that the two can vary
independently.

##### TIBET Examples:

Interfaces in TIBET are dynamic and can consist of 1-N methods defined on the
fly. Objects which return true to `conformsTo` provide the implementations.
Examples are `TP.core.OrderedPair` and other pure APIs and the methods found on
various objects which implement those interfaces.

### Composite

Compose objects into tree structures to represent part-whole hierarchies.
Composite lets clients treat individual objects and compositions of objects
uniformly.

##### TIBET Examples:

Content objects and tags exhibit consistent API at all levels in their
hierarchy. Likewise many of TIBET’s collection classes allow you to ignore
whether you’re dealing with a collection or a single entity for much of their
API.

### Decorator

Attach additional responsibilities to an object dynamically. Decorators provide
a flexible alternative to subclassing for extending functionality.

##### TIBET Examples:

Guardians.
"Accessories" in the UI infrastructure.
Test decorators in the TPUnit infrastructure.

### Facade

Provide a unified interface to a set of interfaces in a subsystem. Facade
defines a higher-level interface that makes the subsystem easier to use.

##### TIBET Examples:

All of TIBET ;).

observe/ignore vs. event listeners with cross-browser issues

### Flyweight

Use sharing to support large numbers of fine-grained objects efficiently.

##### TIBET Examples:

`TP.core.Signal` and `Array` recycling.

Signal type spoofing via a singleton `TP.core.Signal` instance.

### Proxy

Provide a surrogate or placeholder for another object to control access to it. 

##### TIBET Examples:

`TP.core.Node` serves as a limited form of proxy for its native element.
`TP.core.Service`acts as a client-side proxy to a server-side component.

# Behavioral Patterns

### Chain of Responsibility

Avoid coupling the sender of a request to its receiver by giving more than one
object a chance to handle the request. Chain the receiving objects and pass the
request along the chain until an object handles it.

##### TIBET Examples:

Subclasses of an abstract class and the `canConstruct() `method follow this
pattern but don't have a fixed order at the moment.

Formatters and Validators can be chained via `as()`, `from()`, `isa()`,
`validate()` to create chains, as well as the input and output formatting
support in TIBET UI elements.

### Command

Encapsulate a request as an object, thereby letting you parameterize clients
with different requests, queue or log requests, and support undoable
operations. 

##### TIBET Examples:

`TP.core.Request`

### Interpreter

Given a language, define a representation for its grammar along with an
interpreter that uses the representation to interpret sentences in the
language.

##### TIBET Examples:

`TP.core.Shell` and subtypes

### Iterator

Provide a way to access the elements of an aggregate object sequentially
without exposing its underlying representation.

##### TIBET Examples:

`collect`, `select`, `detect`, `injectInto`, `perform`, `reject`, etc.
`TP.core.Iterator` and subtypes

### Mediator

Define an object that encapsulates how a set of objects interact. Mediator
promotes loose coupling by keeping objects from referring to each other
explicitly, and it lets you vary their interaction independently.

##### TIBET Examples:

The SignalMap and the signaling system provide core infrastructure for this
pattern.

### Memento

Without violating encapsulation, capture and externalize an object's internal
state so that the object can be restored to this state later.

##### TIBET Examples:

`asSource()`, `asXMLSource()`, etc.

`as`/`from`

### Observer

Define a one-to-many dependency between objects so that when one object changes
state, all its dependents are notified and updated automatically.

##### TIBET Examples:

`this.changed()`
`this.observe()`
`this.ignore()`

### State

Allow an object to alter its behavior when its internal state changes. The
object will appear to change its class. Alternatively, consider delegation
where an object defers processing of certain methods to an object whose methods
are specific to a particular state of the caller.

##### TIBET Examples:

None. We don’t currently simulate "changing class" as in the older `become()`
concept from Smalltalk although `TP.xmpp.Connection` and other objects that can
be in different states such as open/closed or logged in/logged out might benefit
from this pattern.

### Strategy

Define a family of algorithms, encapsulate each one, and make them
interchangeable. Strategy lets the algorithm vary independently from clients
that use it.

##### TIBET Examples:

Signal firing policies.
Sort routines.

### Template Method

Define the skeleton of an algoritm in an operation, deferring some steps to
subclasses. Template Method lets subclasses redefine certain steps of an
algorithm without changing the algoritm's structure.

##### TIBET Examples:

`TP.core.Resource.process()` method

### Visitor

Represent an operation to be performed on the elements of an object structure.
Visitor lets you define a new opertation without changing the classes of the
elements on which it operates.

##### TIBET Examples:

Iteration methods taking function parameters, the function is the visitor.

