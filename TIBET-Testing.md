TIBET is different from most other JavaScript frameworks. Not only are
there numerous syntactic differences there are clear functional
differences. The result is we felt we'd be limiting TIBET, and limiting
you, if all we did was copy testing patterns designed with 'page' or
'function' as the quantum of web development. In TIBET you test objects.

Our goals for TIBET's test framework included:

- Using an approach consistent with TIBET's unabashedly OO model,
- Ensuring popular TDD/BDD style test definition syntax was preserved,
- Leveraging reflection and metadata to help drive test suites, and
- Supporting both interactive and CI-integrated test execution.

##### Terminology

Before we go any further let's review some terminology. Our base terminology
mirrors xUnit terminology surrounding testing:

Test Runner: The component responsible for executing tests.<br/>
Test Case: A single test, aka a 'Test' or 'Test Function'.<br/>
Test Suite: A collection of zero or more tests. Often shares fixtures.<br/>
Test Fixture: An object or other component which supports running a test.<br/>

With that out of the way let's examine each of our goals for TIBET testing in a
bit more detail.

### Testing OO-bjects

The fundamental guarantee of object-oriented languages is that
instances of a type should behave consistently with instances of
its supertypes. This implies that tests you write for your supertype
should, if properly written, pass for instances of any subtype of that
type. If they don't then you've created a subtype that violates the
guarantee (or written tests with inappropriate dependencies).

In TIBET your tests are always associated with an object, typically a
type or method, which is the subject of the test, aka the "object under test".

Using TIBET reflection you can ask a type or method for its tests and it can
give you the list. This has several powerful implications:

- You can ask any type or method to run its tests. Every object has a
  test suite;
- A type can ask its supertypes for their tests and run them as well;
- A method can ask supertype implementations for their tests and run
  them;
- TIBET's tools can tell you which types and methods have tests and
  which don't.

By associating your tests with an object TIBET enables a completely
different approach to OO testing, one that supports inheritance-aware testing as
well as built-in coverage reporting at the type and method level of granularity.

### Test Definition Syntax

A very popular approach to test definition uses a describe/it syntax as follows:

```
describe('a suite of tests', function() {
  it('should do x', function() {
    ...
  });

  it('should also do y', function() {
    ...
  });
});
```

Coupled with this behavior-driven test definition syntax are several popular
variations on syntax specific to testing expectations and signaling failure.

Assert:

```
assertEqual(x, 3);
assertNull(y);
```

Expect:

```
expect(x).to.equal(3);
expect(y).to.be.null();
```

Fail:

```
fail('oops!');
```

### TIBET's describe/it Methods

Our goal for TIBET's testing was to preserve as much of the flavor of these
popular testing alternatives as possible while supporting our goals for OO
testing. What we ended up with is a message-based variation we feel meets
those goals.

In TIBET you define tests using messages targeting the object you're testing:

```
// Test the Foo type
TP.example.Foo.describe('a type test suite', function(testObj) {
  this.it('has a construct method', function(testObj) {
    ...
  });
});

// Test the Foo type's instances
TP.example.Foo.inst.describe('an instance test suite', function(testObj) {
  this.it('has a double method', function(testObj) {
    ...
  });
});

// Test the example namespace.
TP.test.describe('a namespace test suite', function(testObj) {
  this.it('has a Foo type', function(testObj) {
    ...
  });
});

// Test the Foo type's construct method
TP.example.Foo.getMethod('construct').describe('a construct test suite', function(testObj) {
  this.it('requires a parameter', function(testObj) {
    ...
  });
});

// Test the Foo instance's double method
TP.example.Foo.inst.getMethod('double').describe('a double test suite', function(testObj) {
  this.it('should double its input', function(testObj) {
    ...
  });
});
```

Notice that we're invoking `describe` as a method, not a global function. Also,
we're invoking `this.it` rather than calling a global it() function.

### this And testObj

Within your test functions there are two objects of particular interest, `this`
and `arguments[0]` (canonically `testObj`).

When your tests are run they're invoked such that the `this` reference within
your `describe` function points to the test.Suite instance and the `this`
reference within your `it` functions point to the current test.Case instance.

The `it` method is, in fact, a method on test.Suite that describes a new
test.Case.

Methods on test.Suite and test.Case allow you to fail the suite/case, time it
out, or control it in other ways. The majority of test-related functionality,
including assertions, expectations, matchers, etc. are methods on these objects.

##### The Object-Under-Test

Each function you pass to `describe` or `it` receives a standard set of
parameters. The first of these is always the "object under test". This object is
determined by the target you chose for `describe`.

If you send `describe` to a type then the type will be your testObj. If you
message the type's `inst` reference then testObj will be a canonical instance of
the type. Message a namespace and testObj will be the namespace.

Understanding what's in scope via `this` and what object will be provided as
your `testObj` is key to writing successful tests.

### Interactive vs. Automated Execution

Interactive testing in TIBET is accomplished via the [TIBET CLI](The-TIBET-CLI)
which is available both in the client and on the server. 

When you're running on the server you can invoke the `tibet test` command:

```
tibet test [suite|all]
```

TIBET supports the `npm` standard for invoking tests as well:

```
npm test
```

TIBET's ability to run the test harness from the command line gives you an easy
way to integrate your tests with a continuous integration (CI) system.

In the client CLI (available in both the Console and IDE) you'd enter:

```
:test [object|"all"]

// OR, if you have an object to message:

object.runTests();
```

We'll cover a lot more about test execution but before we do let's dig into how
you go about authoring your tests.

# Authoring Tests

To define tests for an object we followed the same approach we took with
defining other aspects of an object -- we use methods. As with other TIBET
definition methods this approach provides us with a lot more metadata
regarding test methods than might otherwise be available.

As you may know, TIBET takes full advantage of JavaScript's ability to have
instance specific or what we refer to as local functionality. This means
you can target a single instance, all instances, or the type for testing.

Defining tests in TIBET is a simple matter of selecting a target object
and using the 'describe' method. The result of invoking describe() is that the
target object has a new TP.test.Suite created and added to the list of tests
for that object. An object can have an unlimited number of suites assigned to
it.

The function you pass to describe() should define one or more individual tests
by invoking `this.it`. Why the 'this' prefix? Because `it()` is a method on the
TP.test.Suite class and that's the object in scope when your test suite function
is run. We'll see why having the test.Suite as our 'this' object is a powerful
option as we discuss testing in more depth.

With that short introduction let's look at a typical development sequence.

### TDD TIBET-Style

Test-Driven Development (TDD) is an excellent way to approach your development
process and it's an approach TIBET supports very naturally. We walk through a
sample sequence here to give you a quick introduction to TDD in TIBET.

Let's assume that we need a subtype of TP.lang.Object named TP.example.Foo 
and a TP.example.Bar subtype of Foo. We can create those two quickly with the
following two lines of code:

```
TP.lang.Object.addSubtype('example.Foo');
TP.example.Foo.addSubtype('Bar');
```

We don't want to write code without writing tests, preferably first, so let's
add a simple test suite for the TP.example.Foo type. Since this is a type one
focal point for testing is confirming whether it implements a specific API:

```
TP.example.Foo.inst.describe('Test Foo Instance API', function (testObj) {
    // The testObj param is always set to the object messaged via describe().

    // The 'it' method is always sent to the current test.Suite instance.
    this.it('should have a "double" method', function () {

      // Inside a test 'this' is a reference to a test.Case instance.
      this.assert.isMethod(testObj.getMethod('double'));
    });
  });
```

Let's run our new type-level test:

```
TP.example.Foo.runTests();
...
Fail
```

Our test will fail since we haven't defined a 'double' instance method on this
type. Let's fix that:

```
TP.example.Foo.inst.addMethod('double',
function () {
  // We'll add a method body later.
});
```

Let's re-run our type-level tests:

```
TP.example.Foo.runTests();
...
Pass
```

Our type test should now succeed. But are we done?

Here's where TIBET's approach starts to pay special dividends. Since every test
is associated with an object, and all objects can inversely reflect on their
tests, we can ask our target objects whether there are missing tests:

```
TP.example.Foo.missingTests();
...
inst.double
```

Looks like we have no tests for our 'double' method. Let's fix that next.

```
TP.example.Foo.inst.getMethod('double').describe('Test double operation', function(testObj) {
    this.it('should double input', function() {
      var inst = testObj.construct();
      this.expect(inst.double(2)).to.equal(4);
    }); 
});
```

Let's run our new method-level test:

```
TP.example.Foo.inst.getMethod('double').runTests();
...
Fail
```

That should fail since 'double' has no method body, just a stub. Let's fix that.

```
TP.example.Foo.inst.addMethod('double',
function (in) {
  return in * 2; 
});
```

Let's re-run our method-level test:

```
TP.example.Foo.inst.getMethod('double').runTests();
...
Pass
```

This should now succeed. Are we done now?

```
TP.example.Foo.missingTests();
...
Minimal coverage exists.
```

In this case TIBET tells us 'Minimal coverage exists.' which means there's at
least one test case for the type and for each method on the type. Obviously we
can improve beyond a single test per method but at least we know we don't have
obvious gaps.

We can proceed in this fashion, creating a stub type, method, or object, adding
tests describing how that object should function, then working to make those
tests pass, in TDD fashion. At various points we can ask about missing tests to
direct our efforts.

We can also do one more thing unique to TIBET. We can run our tests on Bar:

```
TP.example.Bar.runTests({'inherited': true});
...
Pass
```

Since Bar is a subtype of Foo we can access tests on Foo via inheritance and
reflection. These tests should pass since Bar is expected to be a usable
replacement for an instance of Foo. If a test fails it implies that either some
method override within Bar failed to hold to the full contract imposed by Foo or
that the test on Foo made assumptions which were too narrow for the contract.
Either way being able to run inherited tests protects the system from
encountering issues often used as excuses to avoid using inheritance such as
fragile base classes, improper uses of method overriding, etc.

### Verifying Expectations

TIBET currently supports two ways of verifying expectations in your tests, a
classic 'assert' API , and an 'expect' API.

##### Assert

In earlier examples we showed that TIBET replaces global functions with methods.
This is also true for the 'assert' interface. When defining your assertions you
use `this.assert`:

```
this.assert.isMethod(testObj.getMethod('double'));
```

To easily test for negative conditions, TIBET also provides 'refute':

```
this.refute.isMethod(testObj.getMethod('single'));
```

There are a wide variety of specific assert-prefixed tests you can leverage in
your tests. For the full list see the TP.test.Case API documentation. Why
TP.test.Case? Because that's the type you're messaging via `this` when you're
inside a test case.

##### Expect

Expect is similar to assert in that you invoke a method rather than calling a
global function:

```
this.expect(testObj.getMethod('double')).to.be.a('Method');
this.expect(testObj.getMethod('single')).not.to.be.a('Method');
```

As with `assert`, there are a wide variety of operations you can use with the
`expect` interface. The full set of options is provided with the TP.test.Case
API documentation.

##### Fail

When your test logic is too complex for a simple assert or expect call you can
fail tests manually by calling `this.fail()`:

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
  this.it('should do X', function () {
    ...
    if (some_nasty_condition) {
      this.fail();
    }
  });
});
```

### Setting Time Limits

Depending on the nature of your tests you may need to define a time limit for
either your test suite or for specific test cases. As with much of the TIBET
test harness functionality you can accomplish this by messaging the test.Suite
or test.Case directly.

The `timeout` message sent to either your test suite or test case takes a number
of milliseconds. If the test takes any longer than that it will automatically be
fail()'d with a TestTimeout exception.

##### test.Suite timeout()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
  // If the suite takes longer than 2 seconds time it out.
  this.timeout(2000);
  ...
});
```

##### test.Case timeout()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
  ...
  // If this test case takes more than a second to run time it out.
  this.it('should do X', function () {
    this.timeout(1000);
    ...
  });
  ...
});
```

### Maintaining Test Context

Tests should be run in a consistent context, one free of any leftover data or
other things which might influence the test. To ensure tests have a consistent
environment and a consistent set of baseline data you can make use of setup and
teardown functions.

##### Setup

Depending on your requirements you may need to perform pre-test configuration at
either the test suite or test case level. This can be done using either the
`before` or `beforeEach` call on TP.test.Suite.

###### test.Suite before()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {

  // Perform one-time setup which runs _BEFORE THE FIRST_ test case.
  this.before(function () {
    ...
  });
  ...
});
```

###### test.Suite beforeEach()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {

  // Perform setup which runs _BEFORE EACH_ test case.
  this.beforeEach(function () {
    ...
  });
  ...
});
```

##### Teardown

If your tests rely on the creation of objects, or establisment of connections,
or any other infrastructure which should be undone after completion you can use
either `after` or `afterEach` methods to accomplish that.

###### test.Suite after()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {

  // Perform one-time teardown which runs _AFTER THE LAST_ test case.
  this.after(function () {
    ...
  });
  ...
});
```

###### test.Suite afterEach()

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {

  // Perform teardown which runs _AFTER EACH_ test case.
  this.afterEach(function () {
    ...
  });
  ...
});
```

### Deferring Tests

When you're following good Test-Driven Development processes it's not unusual to
realize the need for tests which you know you can't possibly pass at the moment,
a test you should write now, in the moment, but which you don't want to run yet.

You can defer a test or test suite by calling `defer()` on the value returned by
`it` or `describe` depending on your goal. The return value from describe is a
TP.test.Suite and the return value from test.Suite's `it` method is a
TP.test.Case.

As you can see in the examples provided below the `defer` call takes a reason
which is output during test execution to help you remember why a test has been
deferred and help trigger you to remove the deferral when it not longer applies.

##### test.Suite defer()

In the example below we're deferring this entire test suite:

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
    ...
}).defer('This needs to wait until we do Z');
```

##### test.Case defer()

In the example below we've deferred the first test case (should do X):

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
  ...
  this.it('should do X', function () {
    ...
  }).defer('This needs to wait until we do Z');
  ...
});
```

### Exclusive Tests

Test execution happens at the test suite level, meaning test suites typically
run as an all-or-nothing affair. When you're in the heat of fixing a specific
test case failure however that can mean extra development delays.

To keep your testing cycles short when you're focusing on a single test case you
can use the `only` method.

##### test.Suite only()

When you've defined multiple test suites for a target but only want to run a
particular suite you can mark it with `only` as shown below:

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
    ...
}).only();
```

##### test.Case only()

When you're drilling down to a specific test case you can mark it as the `only`
one to run by messaging the test.Case returned from the `it` call:

```
TP.example.Foo.describe('Test Foo Type', function (testObj) {
  ...
  this.it('should do X', function () {
    ...
  }).only();
  ...
});
```

# Spies, Stubs, and Mocks

When you're building tests you often have to verify:

- certain methods are accessed appropriately,
- that specific actions be taken (or not taken), and
- that specific expections are consistently met.

These requirements sum up the basic roles of spies, stubs, and mocks
respectively.

### TP.test and Sinon

TIBET maps the excellent [Sinon](sinonjs.org) library API onto the TP.test
object for use in adding spies, stubs and mocks to your tests. The TP.test
object provides access to the entire API of the `sinon` object.

Here's a partial list of the API you can access via TP.test:

```
var spy = TP.test.spy();

var stub = TP.test.stub();

var mock = TP.test.mock();

var clock = TP.test.useFakeTimers();

var xhr = TP.test.useFakeXMLHttpRequest();

var server = TP.test.fakeServer.create();
```

### Sinon/TIBET Method Sugars

While all of Sinon is available to you via the TP.test namespace there are
aspects of TIBET's OO system which make using unsugared Sinon API cumbersome.

In TIBET if you want to stub a method you have to get access to the function,
create the stub, then position the stub in place of the original method on the
proper prototype or target. Sinon's API can't do that for you automatically, but
TIBET can.

In the sections below we outline the basic sugars for Sinon API you have in
TIBET.

### Spies

As you may know, a spy records function call data so you can query it later to
confirm your expectations.

A spy can wrap an existing function or it can be "anonymous", meaning there's no
original function being wrapped.

##### Creating An Anonymous Spy

Anonymous spies don't wrap functions, so you create them via the TP.test
namespace.

```
var spy = TP.test.spy();
```

##### Spying On A Function

Every function can return itself in spy form in response to asSpy:

```
var spy = TP.test.spy(function() {...});

// OR, if you have a function (func in this example):

var spy = TP.test.spy(func);
```

##### Spying On A Type Method

There's shorthand for wrapping type methods which is similar to adding the
method to begin with:

```
var spy = TP.example.Foo.addSpy('getBar');
```

##### Spying On An Instance Method

Instance method spies can be installed via `addSpy`. This avoids the
need to get a handle to the method itself.

```
var spy = TP.example.Foo.inst.addSpy('double');
```

##### Spying On A Local Method

If you only want the spy to be installed on a single instance, not all
instances, use addSpy:

```
var inst = TP.example.Foo.construct();

inst.addSpy('double');
```

### Stubs

Stubs are spies with the special behavior that they never invoke their wrapped
function. 

Like spies, you can have anonymous stubs or stubs which wrap a function. Unlike
spies, with a stub you can optionally provide an alternative implementation for
the function you're wrapping. By default a stub is effectively an anonymous spy.

##### Creating An Anonymous Stub

Anonymous stubs don't wrap functions, so you create them via the TP.test
namespace.

```
var stub = TP.test.stub();
```

##### Stubbing A Function

```
var stub = TP.test.stub(function() {...});

// OR, if you have a function (func in this example):

var stub = TP.test.stub(func);
```

##### Stubbing A Type Method

There's shorthand for wrapping type methods which is similar to adding the
method to begin with:

```
var stub = TP.example.Foo.addStub('getBar');
```

##### Stubbing An Instance Method

Instance method spies can be installed via `addStub`. This avoids the
need to get a handle to the method itself.

```
var stub = TP.example.Foo.inst.addStub('double');
```

##### Stubbing A Local Method

If you only want the stub to be installed on a single instance, not all
instances, use addStub and target it properly:

```
TP.example.Foo.local.addStub('construct', function(...) {...});

// OR, on a single instance you don't need the .local portion:

var inst = TP.example.Foo.construct();
inst.addStub('double');
```

##### Providing Alternative Behavior

What makes stubs interesting relative to spies is they provide alternative behavior.
If you stub an existing method calls to that method no longer perform any
activity. To provide alternative functionality add a function to your stub call
variant:

```
var logger = function() { console.log('called a stub!') };

var stub = TP.test.stub(logger);

var stub = TP.test.stub(function() {...}, logger);

var stub = TP.test.stub(func, logger);

var stub = TP.example.Foo.addStub('getBar', logger);

var stub = TP.example.Foo.inst.addStub('double', logger);

var inst = TP.example.Foo.construct();
inst.addStub('double', logger);
```

In each of the variants above we've added a reference to a `logger` function
which will serve as the method body for the stub.

##### Restoring An Original Function/Method

The general answer to restoring a spied-upon or stubbed function is to message
the spy/stub via `restore`:

```
spy.restore();

// OR

stub.restore();
```

There are also `restore` variants for type, instance, and local methods:

```
TP.example.Foo.restoreMethod('getBar');

var spy = TP.example.Foo.inst.restoreMethod('double');

inst.restoreMethod('double');
```


### Mocks

To quote the Sinon documentation:

    Mocks (and mock expectations) are fake methods (like spies) with
    pre-programmed behavior (like stubs) as well as pre-programmed expectations.

Using mocks in TIBET is identical to using them in Sinon, with the one exception
being that you access the initial Mock constructor via TP.test:

```
var mock = TP.test.mock(anObj);
```

Once you have the mock reference the rest is standard Sinon API:

```
// Setting an expection for a method on a mock:
mock.expects('double').atLeast(1).atMost(1);

// Restoring original methods on a mocked object:
mock.restore();
```

# Test Scenarios

In the sections which follow we cover the most common test situations and give
an example of how you'd target and structure your test to achieve your goals.

### Verifying APIs (Interfaces)

As we saw in our earlier walkthrough of TDD in TIBET your first steps are often
creating new types to support an API. The next thing you want to do is set up
breaking tests which verify your API, then add method stubs to pass the tests,
add method unit tests, and finally create working method implementations. The
first step in that process is testing API existence.

##### Testing Type Interfaces

For this test we attach our test suite to the Foo type we're testing. The
individual test cases simply ensure that each of the methods in our API exist:

```
TP.example.Foo.describe("Test Foo's Type API", function(testObj) {

  this.it('should implement construct', function(testObj) {
    this.expect(testObj.construct).to.be.a('Method');
  });

  this.it('should implement sample', function(testObj) {
    this.expect(testObj.sample).to.be.a('Method');
  });
});
```

In TIBET it's not uncommon to find an Array containing a list of method names
registered as an API. Using an approach similar to the one above you can loop
over those arrays and confirm your objects at least have an implementation.

##### Testing Instance Interfaces

You can test the API of an instance of the Foo type using identical test 
syntax but targeted at Foo's `inst` reference:

```
TP.example.Foo.inst.describe("Test Foo's Instance API", function(testObj) {

  this.it('should implement double', function(testObj) {
    this.expect(testObj.double).to.be.a('Method');
  });

  this.it('should implement triple', function(testObj) {
    this.expect(testObj.triple).to.be.a('Method');
  });

});
```

##### Testing Object/Namespace Interfaces

While it's not common to want to test the API of an anonymous object, there's a
pretty common kind of generic object you'll often encounter in JavaScript, a
so-called "namespace".

JavaScript namespace objects shouldn't be confused with XML namespaces. A
JavaScript namespace is basically a generic object instance which acts as a
collection of related methods. Namespace objects are the perfect target
for API tests.

In the example below we test our TP.test namespace for three of the Sinon API
methods we expect it to publish:

```
TP.test.describe('Test the Test API', function(testObj) {

  this.it('should implement spy', function(testObj) {
    this.expect(testObj.spy).to.be.a('Method');
  });

  this.it('should implement stub', function(testObj) {
    this.expect(testObj.stub).to.be.a('Method');
  });

  this.it('should implement mock', function(testObj) {
    this.expect(testObj.mock).to.be.a('Method');
  });
});
```

### Verifying Attributes

Verifying attributes means checking to ensure that the public attributes of an
object are accessible and defined.

In TIBET the addAttribute method variations all initialize new attributes to
null. This makes it easy to tell the difference between something that _should_
exist but which has no value, and something that isn't a true attribute.

One thing to note in attribute tests. We _do not_ use direct slot access. In
other words we _do not_ use `testObj.config` below. When testing attributes of
objects in TIBET you should always test through `get()`, just as you would
access them via code.

##### Verifying Type Properties

```
TP.example.Foo.describe('Test Foo Type Properties', function(testObj) {
  this.it('should publish a test slot', function(testObj) {
    this.expect(testObj.get('test')).to.be.defined();
  });
});
```

##### Verifying Instance Properties

```
TP.example.Foo.inst.describe('Test Foo Instance Properties', function(testObj) {
  this.it('should publish a sample slot', function(testObj) {
    this.expect(testObj.get('sample')).to.be.defined();
  });
});
```

##### Verifying Object/Namespace Properties

```
TP.test.describe('Test the Test properties', function(testObj) {
  this.it('should publish a config slot', function(testObj) {
    this.expect(testObj.get('config')).to.be.defined();
  });
});
```

### Verifying Constants

Testing for constants is similar to testing for attributes but in the case of a
constant you don't use get(), you use direct slot access since that's how
constants are used within source code.

Here's a test to ensure our Foo type exports an important constant:

```
TP.example.Foo.describe('Test Foo Type Constants', function(testObj) {
  this.it('should export a TIBET constant', function(testObj)
    this.expect(testObj.TIBET).to.be.defined();
  });
});
```

##### Verifying Instance Constants

For targeting an instance we just add the `inst` reference to our type:

```
TP.example.Foo.inst.describe('Test Foo Instance Constants', function(testObj) {
  this.it('should export a TIBET constant', function(testObj)
    this.expect(testObj.TIBET).to.be.defined();
  });
});
```

##### Verifying Object/Namespace Constants

When you test a namespace you just target the namespace object itself:

```
TP.test.describe('Test "test" namespace Constants', function(testObj) {
  this.it('should export a TIBET constant', function(testObj)
    this.expect(testObj.TIBET).to.be.defined();
  });
});
```

### Testing Methods

To test a method you first need a handle to it. Once we have the handle we can
invoke describe() just as with any other target. The test suite which results
will be marked as relating to the method in question, which ensures TIBET knows
this method has tests.

How do we get a handle to a method? Via the `getMethod` reflection API.

##### Testing Type Methods

Type methods are public slots on their type object so you might think you could
just use something like 'Foo.addY' in the example below. Unfortunately that
won't work. 

Methods need to be bound for them to execute properly...at least any method
that has an internal `this` reference. The problem with getting a handle to your
method without using a reflection method is that there's no way for TIBET to
track the scope.

One of the things the getMethod method does is ensure that when you call
describe the proper target references are passed along.

Here's an example:

```
TP.example.Foo.getMethod('addY').describe('Test the addY method', function(testObj) {
  this.it('should add Y', function(testObj) {
    this.expect(testObj.addY('X')).to.equal('XY');
  })
});
```

TIBET doesn't use closures or other means to try to enforce privacy. Private
methods in TIBET use a single '$' prefix so we can test them easily by name.
In fact, ensuring you can test _everything_ is part of the rationale behind
using naming conventions and tooling rather than closures and boilerplate export
code.

```
TP.example.Foo.getMethod('$get').describe('Test the $get method', function(testObj) {
  this.it('should return addY', function(testObj) {
    this.expect(testObj.$get('addY')).to.be(testObj.addY);
  })
});
```

If you read those tests closely you may have noticed a slight change in the
behavior between previous tests and our method tests. In particular, you may
have noticed that while we sent describe() to the method what we got as testObj
was the Foo type.

Getting the right testObj so you can invoke your method properly without using
either apply() or call() is a side-effect of using getMethod to access the
method before invoking describe().

##### Testing Instance Methods

Testing instance methods just requires that we add the `inst` getter to our
path:

```
TP.example.Foo.inst.getMethod('sample').describe('Test sample instance method', function(testObj) {
  this.it('should return a number', function(testObj) {
    this.expect(testObj.ownerApply()).to.be.a('Number');
  });
});
```

##### Testing Object/Namespace Methods

As with type methods, object/namespace methods are public slots on the target
object. And as with type methods we need to be sure to leverage getMethod or we
won't get the right testObj in our test functions:

```
TP.test.getMethod('spy').describe('Test the spy function', function(testObj) {
  this.it('should create a new spy when invoked', function(testObj) {
    this.expect(testObj()).to.be.defined();
  });
});
```

### Local Tests

When you run tests in TIBET you're running them against a target object. To get
the list of tests TIBET uses reflection methods which have the option of not
only returning the tests specific to your target but any tests your target might
inherit.

TIBET's OO infrastructure differs from virtually all other JavaScript systems in
that your type objects inherit just like instances. In essense, types in TIBET
have their own prototype chain. Without getting into too much detail just know
types inherit.

When you add methods to a type they go on that type's prototype so subtypes will
inherit them. When you add methods to a type's instance prototype those methods
are inherited by instances. When you add methods "locally" they do not inherit.

From a testing perspective that means you need to be aware of 'type', 'inst',
and 'local' and how they affect whether your test will be inherited.

The majority of your tests should be inheritable. That way you can occasionally
run a full test which ensures that none of your subtypes violate the contracts
of their supertypes. (Such tests are very time-consuming so they're not done by
default).

##### Local Type Tests

When you want to ensure that a Type-level test is not inherited for use by
subtypes you must make it a local test.

```
TP.example.Foo.local.describe('Test Only Foo', function(testObj) {
  this.it('does not publish this test', function() {
    ...
  });
});
```

##### Local Instance Tests

When you describe() a test by messaging the `inst` reference of a type the
resulting test is placed on the type's "instance prototype". Those tests inherit
since they're using the prototype chain.

To create a test that is truly local to a specific instance you need to have a
unique instance. With that object handle you can then use describe() and the
resulting test will be unique and local to your target instance. 

As you might imagine, the tests you describe() using the above approach have
their lifespan tied to that of the instance so this approach is used largely for
instances which will be kept and/or registered so they're long-lived.

```
var specialInstance = TP.example.Foo.construct();
specialInstance.describe('a local test suite', function(testObj) {
  this.it('runs on specialInstance', function(testObj) {
    ...
  });
});
```

##### Local Namespace Tests

Namespace tests are automatically local tests. In fact, there's no way to make
them inheritable since there is no inheritance behavior between random instances
of Object (other than through their prototype...in which case it's an instance
test).

### Detached Tests

If you're used to using xUnit-style test frameworks you may find the whole idea
of attaching tests directly to objects a bit foreign. You might find yourself
simply wanting to create tests which don't appear to have a natural owner.

Strictly speaking you can never have a truly detached test in TIBET. But you can
obviously create a random object whose only purpose is to give you a place to
create 'detached tests'.

For a variety of reasons we recommend you avoid this practice; there are usually
better ways to organize tests. In fact, the sense that a test has no good owner
is often a sign that you're missing a controller. Still, if you must, use a
TP.test.Group subtype:

```
TP.test.Group.addSubtype('RandomUITests');
RandomUITests.describe('A random test suite', function(testObj) {
  this.it('should do random testing', function(testObj) {
    ...
  });
})
```

Since you can create any object configuration you like and still rely on
inheritance and reflection to help you find tests, you can choose to organize
your test functions on an independent object hierarchy if you like.

TIBET is flexible enough to let you configure your tests any way you like. Just
be aware that when you use a detached test approach you're breaking TIBET's
ability to give you full coverage analysis at the type and method level.







### Testing Tag Expansion
### Testing Templating
### Testing DOM Structure
### Testing CSS Layout
### Testing Event Handlers
### Testing Data Bindings
### Testing Routes

### Test Pages

Most other testing harnesses for JavaScript rely on test functions placed in
HTML pages which include the testing logic in each page. This approach can be
mimicked in TIBET by placing the tsh:test tag in a page and relating it to an
event such as TP.sig.DocumentLoaded to cause the tag to execute on load.

You can also trigger test execution using the tsh:test command as part of any
TIBET shell script. In the latter case when testing is being done interactively
the result output is typically written to the TIBET console.

For a full description of the flags available for controlling test execution see
the documentation for tsh:test.

[TODO: Usage examples]

### Test assertions

[TODO: This entire section to be replaced when we finalize this.assert.\*,
this.refute.\* and this.expect.\*]

TIBET defines numerous TP.assert* functions which combine finer-grained error
reporting with one of TIBET's standard "test functions". An example is the
TP.assertNotBlank() function, which is an assertion form of the TP.notBlank()
test function found in TIBET. While it's possible to use
TP.assert(TP.notBlank(val)) as a test the TP.assertNotBlank() wrapper provides
a default error message which tells you more about the specifics of the failed
assertion.

A simple example for testing a social security number field's value might be:

    TP.assertNotBlank(ssnField.getValue());

If the assertion fails in this case the message would include not only that the
assertion failed, but a message that a value was blank that should not have
been. You can add an optional error message to include if you like, however
NOTE THAT IN TIBET THE TESTED DATA ALWAYS COMES FIRST:

    TP.assertNotBlank(ssnField.getValue(), 'SSN should not be blank.');

Assertions use TIBET's TP.raise() operation to signal an AssertionFailed
exception which is handled by the test execution machinery as a "fail"
condition. Any exceptions other than AssertionFailed which are either raised or
thrown during test operations are treated as "error" conditions.











# Test Execution

There are a number of ways to execute your tests in TIBET:

- From the command line (aka the TIBET CLI),
- From the console (via the console's CLI),
- By messaging the target object directly.

### Testing Via The Command Line

TIBET's command line, in particular the `tibet` command provided when you
installed TIBET, provides a `test` command you can use to execute tests.

##### Testing A Single Type

```
tibet test 'TP.example.Foo'
```

##### Testing A Single Object/Namespace

```
tibet test 'TP.example'
```

##### Testing "All The Things"

```
tibet test

or 

npm test
```

##### Testing TIBET Itself

```
tibet test --self
```

### Testing Via The Console

The TIBET Console gives you a similar way to start tests. In the console you use
the `:test` command (actually the `tsh:test` command) to start tests. Since
you're running inside TIBET you can leave off quotes for any references without
embedded whitespace:

```
:test TP.example.Foo

:test TP.example

:test *

:test --self
```

### Testing Via Messaging

When you're in the middle of a development cycle the fastest way to test is
often to message the object you're working on directly from within the TIBET
Console:

```
// Run all type tests.
TP.example.Foo.runTests();

// Run all namespace tests.
TP.example.runTests();

// Run all 'sample' method tests.
TP.example.Foo.getMethod('sample').runTests();

// Run all instance tests.
TP.example.Foo.inst.runTests();

// Run all 'double' instance method tests.
TP.example.Foo.inst.getMethod('double').runTests();
```

### Testing parameters

When an object is tested there are a variety of parameters which can be
used to control the test.

Testing parameters fall into three broad categories:
- parameters describing the list of objects to test,
- parameters describing what tests on the target objects are run,
- parameters controlling how test suites and cases behave during testing.

##### Defining The Target Object List

Common parameters in this group include:

- ancestors
- children
- descendants

By default all of these are false, but setting them to true will cause TIBET to
create a collection of target objects using the initial object as a reference
point.

##### Defining The Target Test List

Common parameters in this group include:

- type
- inst
- local
- all

Typically the value for these is implied by the object you targeted with your
runTests() message.

For efficiency reasons TIBET defaults to running the SMALLEST set of tests
possible. In other words, if you target a type you get type methods, if you
target `inst` you get instance methods, if you target `local` you get local
methods.

When you want to expand the list of tests you can add one or more of the flags
listed here to get TIBET to add the appropriate reflection calls to build out
the list.

##### Controlling Test Execution

The last group of parameters are those which control how the test suite and test
case objects actually perform during the test.

Parameters in this group include:

- logger - define a logger type to use for this test run.
- firstFail - stop running tests on the first failure.
- timeout - time out the test run after a millisecond count,
- suiteTimeout - enforce a global test.Suite timeout value.
- caseTimeout - enforce a global test.Case timeout value.

### Test Automation

If you've done much testing of UI for web applications you've probably run
across the Selenium automation framework. While it's often referred to as a
testing framework we tend to think of it as an automation engine, which is
then leveraged by the asserts and other machinery.

In TIBET the role of test automation is handled by the TIBET shell and the
various commands it has at its disposal. Since TIBET's shell includes full
support for pipes, including asynchronous pipes, as well as various forms of
input, output, and error redirection there's a significant amount of power
available to you for test automation through the TSH.

Coupled with the shell's ability to script activity is TIBET's leverage of
signaling. TIBET's EventSignal subtypes give you the means by which to trigger
native events and target them as you like. Combining this signaling with
scripting means you can build automation sequences for your testing which can
simulate arbitrary sequences of user actions.

See the documentation on the [TIBET Shell](The-TIBET-Shell) and [TIBET
Signaling](TIBET-Signaling) for more information.

### CI Integration

Integration with your Continuous Integration (CI) system is normally handled by
leveraging the `npm test` command. TIBET applications are configured by default
to run their entire test suite in response to `npm test`.

