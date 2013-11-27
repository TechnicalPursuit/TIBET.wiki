TIBET is different from most other JavaScript frameworks. Not only are
there numerous syntactic differences there are clear functional
differences. The result is we felt we'd be limiting TIBET, and limiting
you, if all we did was copy testing patterns designed with 'page' or
'function' as the quantum of web development. In TIBET you test objects.

Our goals for TIBET's test framework included:

- Using an approach consistent with TIBET's unabashedly OO model,
- Ensuring popular TDD/BDD style test definition syntax was preserved,
- Leveraging reflection and metadata to help derive test suites, and
- Supporting both interactive and CI-integrated test execution.

##### Terminology

Before we go any further let's review some terminology. Our base terminology
mirrors xUnit terminology surrounding testing:

Test Runner: The component responsible for executing tests.<br/>
Test Fixture: An object or other component which supports running a test.<br/>
Test Case: A single test, aka a 'Test' or 'Test Function'.<br/>
Test Suite: A collection of zero or more tests. Often shares fixtures.<br/>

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
type or method, which is the subject of the test.

Using reflection you can ask a type or method for its tests and it can
give you the list. This has several powerful implications:

- You can ask any type or method to run its tests. Every object has a
  test suite;
- A type can ask its supertypes for their tests and run them as well;
- A method can ask supertype implementations for their tests and run
  them;
- TIBET's tools can tell you which types and methods have tests and
  which don't.

By associating all tests with an object TIBET enables a completely
different approach to OO testing, one that comes with built-in coverage
reporting at the type and method level without the need for additional
tooling.

### TDD/BDD Syntax

A very popular test definition syntax uses code in the following form:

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
variations on syntax specific to testing expectations and noting success or
failure.

Assert:

```
assertEqual(x, 3);

assertNull(y);

fail('oops!');
```

Expect:

```
expect(x).to.equal(3);

expect(y).to.be.null();
```

Our goal for TIBET's testing was to preserve as much of the flavor of these
popular testing alternatives as possible while supporting our goals for OO
testing. What we ended up with is a message-based variation we feel meets
those goals.

In TIBET you define tests using messages targeting the object you're testing:

```
// Test the Foo type
Foo.describe('a type test', function() {
  this.it('it has a construct method', function() {
    ...
  });
});

// Test the Foo.construct method
Foo.construct.describe('test the construct method', function() {
  this.it('requires a parameter', function() {
    ...
  });
});
```

We'll present more examples shortly, for now just notice that we're invoking
`describe` as a method, not a global function. Also, we're invoking `this.it`
rather than calling a global it() function. We'll explain these changes in
detail a bit later.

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
target object has a new TP.test.Suite created and added to the test suite list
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
TP.example.Foo.describe('Test Foo API', function (testObj) {
    // The testObj param is always set to the object messaged via describe().

    // The 'it' method is always sent to the current test.Suite instance.
    this.it('should have a "double" method', function () {

      // Inside a test 'this' is a reference to a test.Case instance.
      this.assert.isMethod(testObj.getInstMethod('double'));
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
TP.example.Foo.addInstMethod('double',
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
TP.example.Foo.getInstMethod('double').describe('Test double operation',
  function(testObj) {
    this.it('should double input', function() {
      var inst = testObj.construct();
      this.expect(inst.double(2)).to.equal(4);
    }); 
});
```

Let's run our new method-level test:

```
TP.example.Foo.getInstMethod('double').runTests();
...
Fail
```

That should fail since 'double' has no method body, just a stub. Let's fix that.

```
TP.example.Foo.addInstMethod('double',
function (in) {
  return in * 2; 
});
```

Let's re-run our method-level test:

```
TP.example.Foo.getInstMethod('double').runTests();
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
this.assert.isMethod(testObj.getInstMethod('double'));
```

To easily test for negative conditions, TIBET also provides 'refute':

```
this.refute.isMethod(testObj.getInstMethod('single'));
```

There are a wide variety of specific assert-prefixed tests you can leverage in
your tests. For the full list see the TP.test.Case API documentation. Why
TP.test.Case? Because that's the type you're messaging via `this` when you're
inside a test case.

##### Expect

Expect is similar to assert in that you invoke a method rather than calling a
global function:

```
this.expect(testObj.getInstMethod('double')).to.be.a('Method');
this.expect(testObj.getInstMethod('single')).not.to.be.a('Method');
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
    ...
  }).timeout(1000);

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

You can defer a test by calling `defer()` on `describe` or `it` depending on
whether your goal is to defer an entire suite or just a single test case.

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
var spy = TP.example.Foo.addTypeSpy('getBar');
```

##### Spying On An Instance Method

Instance method spies can be installed via `addInstSpy`. This avoids the
need to get a handle to the method itself.

```
var spy = TP.example.Foo.addInstSpy('double');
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
var stub = TP.example.Foo.addTypeStub('getBar');
```

##### Stubbing An Instance Method

Instance method spies can be installed via `addInstStub`. This avoids the
need to get a handle to the method itself.

```
var stub = TP.example.Foo.addInstStub('double');
```

##### Stubbing A Local Method

If you only want the stub to be installed on a single instance, not all
instances, use addStub:

```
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

var stub = TP.example.Foo.addTypeStub('getBar', logger);

var stub = TP.example.Foo.addInstStub('double', logger);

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

In TIBET there are also `restore` variants for type, instance, and local methods:

```
TP.example.Foo.restoreTypeMethod('getBar');

var spy = TP.example.Foo.restoreInstMethod('double');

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
breaking tests which verify your API, then you'll add method stubs, then add
method unit tests, and finally working implementations of those methods.

##### Testing Type Interfaces

Let's test an API. For this test we attach our test suite to the Foo type we're
testing. The individual test cases are set up to simply ensure that each of the
methods in our API exist:

```
TP.example.Foo.describe("Test Foo's Type API", function(testObj) {

  this.it('should implement double', function(testObj) {
    this.expect(testObj.double).to.be.a('Method');
  });

  this.it('should implement triple', function(testObj) {
    this.expect(testObj.triple).to.be.a('Method');
  });
});
```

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
so-called "Namespace". This JavaScript namespace object isn't to be confused
with an XML namespace, instead it's a generic object which acts as a collection
of related methods. These namespace objects are the perfect target for API
tests.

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

In TIBET the add\*Attribute method variations all initialize new attributes to
null. This makes it easy to tell the difference between something that _should_
exist but which has no value, and something that isn't a true attribute.

One thing to note in property tests. We DO NOT use direct slot access. In
other words we DO NOT use `testObj.config`. When testing properties of objects
in TIBET you should always test them through `get()`, just as you would access
them via code.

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

Testing for constants is similar to testing for attributes but you approach it
differently specifically because you DO NOT use get(), you use direct slot
access since that's how constants are used within source code.

At this point we'll stop showing three variations whose only difference is the
object being messaged by describe(). Here's a test to ensure our Foo type
exports an important constant:

```
TP.example.Foo.describe('Test Foo Type Constants', function(testObj) {
  this.it('should export a TIBET constant', function(testObj)
    this.expect(testObj.TIBET).to.be.defined();
  });
});

```

### Testing Methods

As we've seen in the previous examples a test suite is defined by calling
describe() and targeting the object being tested. This has several effects.
First, it ensures the testObj passed in to your test suite or test case is the
object you expect. Second, it provides TIBET with metadata about which objects
have tests and which don't.

So far we've been targeting types, type prototypes (via the 'inst' getter), or
namespace objects.

How do we target methods?

It turns out we can target methods using a couple of approaches:

- Via TIBET's reflection API (getTypeMethod, getInstMethod, getLocalMethod),
- Via sugared getters and test definition APIs.

##### Testing Type Methods

For type methods things are simple since type methods are always public slots on
the type:

```
TP.example.Foo.addY.describe('Test the addY method', function(testObj) {
  this.it('should add Y', function(testObj) {
    this.expect(testObj.addY('X')).to.equal('XY');
  })
});
```

TIBET doesn't use closures or other means to try to enforce privacy. Private
methods in TIBET start with a single '$' character so we can test them just as
easily. In fact, ensuring you can test _everything_ is part of the rationale
behind using naming conventions and tooling rather than closures and a lot of
boilerplate export code.

```
TP.example.Foo.$get.describe('Test the $get method', function(testObj) {
  this.it('should return addY', function(testObj) {
    this.expect(testObj.$get('addY')).to.be(testObj.addY);
  })
});
```

##### Testing Instance Methods

Testing instance methods requires you to use a bit more syntax to target the
methods under test and to invoke them.

You can use TIBET's reflection API to get the method handle:

```
TP.example.Foo.getInstMethod('sample').describe('Test sample instance method', function(testObj) {
  this.it('should return a number', function(testObj) {
    this.expect(testObj.ownerApply()).to.be.a('Number');
  });
});
```

##### Testing Object/Namespace Methods

As with type methods, object/namespace methods are public slots on the target
object. All we have to do is message the function directly and we can define
tests for it:

```
TP.test.spy.describe('Test the spy function', function(testObj) {
  this.it('should create a new spy when invoked', function(testObj) {
    this.expect(testObj()).to.be.defined();
  });
});
```

### Testing Tag Expansion
### Testing Templating
### Testing DOM Structure
### Testing CSS Layout
### Testing Event Handlers
### Testing Data Bindings
### Testing Routes






























##### Inherited Tests

To create a test suite on TP.example.Foo that would also be run when testing
TP.example.Bar we'd use:

```
TP.example.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it(
            'should have a "fluffy" method',
            function () {
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

If, on the other hand, we want a test that will never be inherited by
TP.example.Bar but that would run for TP.example.Foo we'd use 'local.describe' for
test suites:

```
TP.example.Foo.local.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it(
            'should have a "fluffy" method',
            function () {
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```
or 'local.it' for individual test cases:

```
TP.example.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.local.it(
            'should have a "fluffy" method',
            function () {
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

Note that there's no way to create tests that run on ***instances*** of
TP.example.Foo which are not also available to instances of TP.example.Bar. The
test framework, however, does provide ways to turn off execution of inherited
instance-level tests if you wish (see below).

The previous examples show how to create tests that TIBET refers to as "type
tests". A best practice in TIBET is to use tests of these kinds to perform
"coupling and cohesion" tests on type objects and their instances.

Type tests are typically expected to manipulate one or more methods and to
leverage instance or type attribute state as part of their test criteria. In
other words, they're perfect for testing that an object remains internally
consistent when messaged via various sequences. Type tests are also a useful way
to do test-first design around method API by writing tests which simply confirm
that the type (or instances thereof) conforms to a particular interface.

As we'll see later, type tests can also be leveraged to do larger-grained
functional or integration testing, or for virtually any purpose you like. Best
of all, they can do this without getting mixed in with "method tests" whose
purpose is to ensure the methods you've implemented adhere to their individual
contracts.












### "Detached" Tests

If you're used to using xUnit-style test frameworks you may find the whole idea
of attaching tests directly to objects a bit foreign. You might find yourself
simply wanting to create tests which don't appear to have a natural "owner"
object. That's fine. Construct a TP.test.Suite and associate the tests with
that object.

```
myRandomTestSuite = TP.test.Suite.construct();
myRandomTestSuite.describe(
    'A random test suite',
    function (testSuiteItselfWeMightNotCareAbout) {

        this.it(
            'should pass this test',
            function () {
            });
    });
```

And then invoke the tests by executing:

```
myRandomTestSuite.runTests();
```

Since you can create any object configuration you like, and still rely on
inheritance and reflection to help you find tests, you can choose to organize
your test functions on an independent object hierarchy if you like. TIBET is
flexible enough to let you configure your tests any way you like. Just be aware
that when you use the "detached test" approach TIBET can't help you as easily
with producing code coverage maps.













# Test Execution

At the JavaScript level you execute tests for an object by invoking the
runTests() method of that object. The default runTests() method will
check for any test suites on the receiving object and invoke them. Any unique
methods of that receiver are also collected and their runTests() method is
called to execute any test suites found on those methods. Finally, if the
top-level receiver is a type then, by default, its instance prototype object is
also messaged via runTests() to trigger testing of the instance pathway for
that type.

Type-level tests:

```
//  NB: This runs *both* type-level and instance-level tests for
//  'TP.example.Foo' as well as any for supertypes of 'TP.example.Foo'

TP.example.Foo.runTests();
```

Method-level tests:

```
//  Type-level method
TP.example.Foo.getInstMethod('getFoo').runTests();

//  Instance-level method
TP.example.Foo.getInstMethod('getBar').runTests();

//  Local-level method
TP.example.Foo.getLocalMethod('getFoo').runTests();

```

Object-level tests:

```
fooObj = TP.example.Foo.construct();

fooObj.runTests();

```

### Testing parameters

When an object is tested there are a wide variety of parameters which can be
used to control the test. These parameters fall into two broad categories: those
which affect the list of objects to test (i.e. the scope of the test), and those
which control what tests on the target objects to run (i.e. the nature of the
testing).

Parameters which control the list of objects tend to focus on structural aspects
of the target object. For example, you might request that the target object and
all its subtypes be tested. Or you might request that the target and all of its
supertypes be tested. These filters make it easy to run what are in effect
"virtual test suites" which provide test coverage for a set of types related byj
inheritance.

Note that structural flags for testing are only available for the TIBET Shell's
'tsh:test' command. You cannot supply them to the runTests() method itself.
Parameters provided to the runTests() method are specific to the nature of
the test, not the structural scope of the test. The invoking command, tsh:test,
handles processing the structural parameters to create the overall test
"work list" of objects.

On the other hand, parameters which control which tests to run can be supplied
to the 'runTests()' method (since you already have a handle to the objects
to be tested).

Note that any of these filter parameters can be combined.

* Filter which 'level' of tests to run:

    Assume the following:

    ```
    fooObj = TP.example.Foo.construct();
    ```

    By default, executing this:

    ```
    fooObj.runTests();
    ```

    will execute all of the local, instance and type-level tests.

    To change this, pass different values for the flags 'localTests',
    'instanceTests', and 'typeTests' (all of which, by default, are true):

    ```
    //  Only run local and instance tests and do not run type tests.
    fooObj.runTests(TP.hc('typeTests', false));

    //  Don't run any tests on the object, only method-level tests.
    fooObj.runTests(
        TP.hc('typeTests', false, 'instanceTests', false, 'localTests', false));
    ```

* Run all inherited tests with type level tests:

    By default, running unit tests on a type will not run it's supertype tests.
    To enable this, use:

    ```
    TP.example.Foo.runTests(TP.hc('inheritTests', true));
    ```

* Don't run method tests with type level tests:

    By default, running unit tests on a type will also run it's method tests. To
    prevent this, use:

    ```
    TP.example.Foo.runTests(TP.hc('methodTests', false));
    ```

### Test "pages"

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

### Test automation

If you've done much testing of UI for web applications you've probably run
across the Selenium automation framework. While it's often referred to as a
testing framework we tend to think of it as an automation engine, which is
then leveraged by the asserts and other machinery.

In TIBET the role of test automation is handled by the TIBET shell and the
various commands it has at its disposal. Since TIBET's shell includes full
support for pipes, including asynchronous pipes, as well as various forms of
input, output, and error redirection there's a significant amount of power
available to you for test automation through the TSH.

See the documentation on the TIBET Shell for more information.

