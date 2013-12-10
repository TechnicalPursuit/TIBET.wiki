TIBET isn't JavaScript, it's just written in it. That sounds extreme but in
some sense it's better to start with the extreme version and work our way back
to reality.

TIBET actually _is_ just JavaScript, there's no TIBET "compiler" or anything.
TIBET isn't like CoffeeScript. TIBET is pure JavaScript which runs in any
modern JavaScript engine. It just doesn't look like typical JavaScript.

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
- Never use `{}`.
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

// DON'T DO THIS IN TIBET EITHER
var NewType = function() { ... };
```

In TIBET you use the `addSubtype()` call. Just pick the desired supertype and
message it, you know, like it was an object with behavior and stuff ;).

```
Supertype.addSubtype('NewSubtype');
```

The top-level object typically used in TIBET is `TP.lang.Object`, a special root object which provides significantly more API than the default Object in JavaScript. So to create a simple subtype we'd use:

```
TP.lang.Object.addSubtype('NewType');
```

By default the addSubtype() call puts your new subtype on the namespace of the supertype. You can change this by simply adding a namespace:

```
TP.lang.Object.addSubtype('example.NewType');
```

### Use init() not the function body.

If you're used to using functions as constructors you're probably used to
putting constructor logic in the function body:

```
// NOT IN TIBET
var NewType = function(a, b) {
  this.x = a;
  this.y = b;
};
```

In TIBET you override `init` instead.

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
});
```

### Use add\*Attribute(), not that property stuff:

To add attributes to instances most native JavaScript approaches rely on
function syntax. As with type construction you don't do that in TIBET. Instead
you again simply message the type you're constructing.

To add a type attribute which this type and all subtypes can leverage use:

```
// Add new 'foo' type attribute with a default value of 1.
NewSubtype.addTypeAttribute('foo', 1);
```

To add an instance attribute which all instances will receive use:

```
NewType.addInstAttribute('bar', 2);
```

You can also add visibility and other logic. See the add\*Attribute call API
documentation for more.

### Use add\*Method(), not that property stuff:

Method definition is just like attribute definition. We use what Douglas
Crockford calls "method methods".

Type method:

```
NewType.addTypeMethod('getFoo', function() { return this.$get('foo') });
```

Instance method:

```
NewType.addInstMethod('getBar', function() { return this.$get('bar') });
```

Local method (not inherited):

```
NewType.addLocalMethod('getBaz', function() { return 'baz' });
```

### Use callNextMethod(), not HardCodedSupertype.method.call()

One of the more powerful aspects of TIBET is the support for overriding and
invoking supertype methods. It's trivial.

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

There are several things to note.

First, those are _type_ methods. And Bar is inheriting the behavior of its
supertype Foo. Powerful stuff.

Second, we don't specify Foo anywhere in Bar's implementation of doX. We don't
have to. It just works.

Third, if we need to refactor with a type between Foo and Bar we change
one line of code, the addSubtype call which created Bar. We don't have to
look in Bar's methods for hard-coded references to Foo. There won't be any.

Not bad for just asking you to stop using functions as types.

### Use isType(), not typeof === 'function'

None of that `typeof` stuff either. That call only gives you the primitive type
anyway, so it was never very useful. And seriously, null isn't an 'object' if
you can't message it. Come on.

```
TP.isType(obj);
```

Note that these methods work for both native types and TIBET types.

### Summary

We could go on. In the end inheritance and reflection in JavaScript are either
limited or broken depending on your viewpoint. Trying to use native reflection
with TIBET's multi-track inheritance system only makes things worse. As you'll
discover, TIBET provides methods for virtually every operation you'll need and
they give you the right answers.

# Instance Operations

We've already seen some of the implications of not using functions for types as
they relate to the type objects themselves. When it comes to instances there
are similar restrictions.

### Use construct(), not new.

You cannot use the `new` operator on a TIBET type. You have to message the type
using `construct()` to create new instances.

```
//  CORRECT
myEmployee = Employee.construct();
```

Do not use standard JavaScript syntax:

```
// INCORRECT
myEmployee = new Employee();
```

In fact, if you try the latter approach with TIBET you'll get an error message.

### Use isKindOf(), not instanceof

The implications of TIBET's type system extend beyond not using `new`. The
`instanceof` operator won't work either. That's ok though. A simple method call
works just fine:

```
TP.isKindOf(obj, TypeOrTypeName);
```

### Use isMemberOf(), not constructor checks

Just like `instanceof` checks, constructor checks won't work since the
constructor chain for TIBET isn't build in standard fashion. If you know TIBET
internals you might make it work...until we change them.

Use the isMemberOf() check instead:

```
TP.isMemberOf(obj, TypeOrTypeName);
```

### Use getTypeName(), not typeof.

As mentioned earlier the `typeof` operator is effectively useless, particularly
with respect to true type checking. If you must know the name of the current
type you have to ask via getTypeName().

Use:

```
//  CORRECT
myEmployee.getTypeName();
```

Not:

```
//  INCORRECT
typeof(myEmployee);
```

See below, however, for a limitation of this message when dealing with
instances of JavaScript Strings.

# Collections



### Use TP.hc(), not {}.

For any object you want to use as a Hash or Dictionary you should use TIBET's
hash type, not a raw object.







TP.hc() represents a simple key/value pair and can be iterated over with no speed issues (it, too, is smart enough to cache its unique keys). In fact, kv() is simply a shorthand for creating a new Object. kv()s simply take a list, where odd numbered arguments are keys and even numbered arguments are values:
       myHash = kv(key0,value0,key1,value1);
If a key is supplied that has no value, that key is ignored. Therefore, the preferred syntax in TIBET is as follows:
       //  CORRECT
       myDogInfo = kv(‘hairColor’,’brown’,’numberOfLegs’,4);
rather than than the standard JavaScript syntax of:
       // INCORRECT
       myDogInfo = {hairColor:’brown’,numberOfLegs:4};


### Iteration


Use of TIBET’s iteration constructs instead of for...in:

This issue is related to the one above. Because there are so many keys on Objects in the TIBET system, it is highly recommended to use TIBET’s iteration operations as documented in the TIBET Collections Framework chapters of this book. These operations are ‘smart’ enough to avoid all of those extra keys and simply iterate on the keys that are unique to the target of the iteration. So, assuming that one has the kv() construct from the previous discussion:

       myDogInfo = kv(‘hairColor’,’brown’,’numberOfLegs’,4);
The best mechanism to use for iteration is the following:
       //  CORRECT
       myDogInfo.perform(
           function (pair)
           {
               alert(‘The key: ‘ + pair.first() +
                       ‘ and the value: ‘ + pair.second());
});
rather than the standard JavaScript syntax of:
       //  INCORRECT
       for (key in myDogInfo)
       {

alert(‘The key: ‘ + key + ‘ and the value: ‘ +
                   myDogInfo[key])
};

It’s not that the for...in syntax won’t work, it will just be extremely slow and the programmer will acquire many key/value results that, in most cases, are irrelevant.

Note that this does not affect the standard JavaScript syntax of using the common ‘for (i=0;i < array.length; i++)’ iteration construct for the Array type, but TIBET provides more powerful alternatives to this syntax as well.

### Use get()/set() (or $get()/$set()), not direct slot access.

Again, because of the necessity to cache keys on instances of Objects, the TIBET get()/set() access methods are highly recommended to access properties on any instances of a type in the system. Accessing ‘slots’ on an object directly has indeterminate behavior in a running TIBET system.

Therefore, programmers should use the following syntax:

       myEmployee = TPEmployee.construct();
       myEmployee.get(‘age’);
rather than:
       myEmployee[‘age’];

As stated in Chapter 2 which discusses the TIBET kernel, this coding style also provides a much more maintainable and stable code base.

Use of remove\*() methods on a Collection rather than delete():

As a corollary to all of these issues regarding managing keys on Objects and direct slot access, the use of the delete() function on an instance of a TIBET collec- tion is highly discouraged. Actually, its behavior is indeterminate on any TIBET type.

Therefore, programmers should use the following syntax to remove objects from a TIBET collection:

       //  CORRECT
       myDictionary.remove(‘age’);

Rather than:
       //  INCORRECT
       delete(myDictionary[‘age’]);

Alert readers will note that TIBET has now successfully replaced the three most commonly used keywords in the JavaScript language: new(), delete() and typeof() :-).

Use of the equals() function rather than ‘==’:

This issue is more directly related to the way that JavaScript treats the ‘==’ opera- tor. As stated in Chapter 4, JavaScript has a complex set of rules for determining whether two objects are equal. In the case that there are two arrays defined with the same values, JavaScript should convert them to a String and compare those conver- sions for equality.

       myArray = [1,2,3];
       anotherArray = [1,2,3];
       //  Converts each to a String and checks for equality
       //  by comparing their String values. This should
       //  return true. Unfortunately, it doesn’t.
       myArray == anotherArray;

Unfortunately, the TIBET team has found that this does not work in some cases. Therefore, they have built a function, ‘equals()’, which will test the two objects for equality and return the correct result.

For the most accurate results, it is recommended to use equals() for equality testing:

       //  Returns true - as it should
       myArray.equals(anotherArray);

Use of null/undefined testing functions rather than ! to test for null or undefined:

This issue originates when the ‘!’ operator is used to test an object or return result from a function or method to see if it is null or undefined:

       if (!funcThatCouldReturnNull())
       ....

The TIBET team has found that this coding style returns inconsistent results and, therefore, highly recommends that it not be used. There are a number of global functions that TIBET supplied that will perform this test accurately: isValid(), notValid(), isNull(), notNull(), isDefined(), notDefined().

The previous code statement could be expressed:

       if (isNull(funcThatCouldReturnNull()))
       ....

Note that the ‘!’ operator works properly when the function returns a boolean result:

       if (!funcThatAlwaysReturnsBoolean())
       ....

Other differences:

There are other, more minor, differences that are sometimes encountered when writing TIBET framework code:

1. Object.toString() does not return the standard JavaScript ‘[object Object]’ string.

It became evident to the TIBET team over time that, contrary to what is stated in the ECMAScript standard, that Objects could not be used as keys to store informa- tion in other objects (they were not, as many languages call it, true ‘associative arrays’ ).

In particular, this shocking discovery was made by typing the following into a TIBET console:

       myDataObject = {};
       myKeyObject = {};
       anotherKeyObject = {};
       myDataObject[myKeyObject] = ‘foofy’;
       //  The following should return ‘undefined’. Look at
       //  what it does return!
       myDataObject[anotherKeyObject];

’yfoof‘
After the shock wore off (:-)), the TIBET team realized that what was happening was that ‘myKeyObject’ was being converted to a String and it was that String that was being used to register ‘foofy’ in ‘myDataObject’. The system was using toString() to do this, so the result of converting BOTH myKeyObject and anotherKeyObject to Strings was ‘[object Object]’. This can be confirmed by typing the following:

       myDataObject[‘[object Object]’];

Therefore, TIBET instruments the toString() method on the Object type to return a uniquely generated object ID. Therefore, if a programmer types the follow- ing into a TIBET console:

       myObj = Object.construct();
       myObj.toString();
they will see that unique Object identifier, something like:

$91166975.73647552

2. Instances of String do not return their typename when using the getType-
Name() message.

Because of the special role that Strings play in TIBET’s type system, they will
always ‘lie’ about their type name, returning their contents instead:

       myString = ‘Hello World’.
       myString.getTypeName();

This is a curiousity more than a limitation, as the true type name can always be obtained by using:

       myString.getType().getName();

This curiousity does not affect other types in the TIBET system.

