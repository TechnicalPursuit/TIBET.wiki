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

The following terms sometimes have varying definitions. These are ours:

Unit Test: A test focused on validating the contract of a single method.<br/>
Functional Test: A test which validates the contract of two or more units.<br/>

With that out of the way let's examine each of our goals for TIBET testing in a
bit more detail.

### Testing OObjects

The fundamental guarantee of object-oriented languages is that
instances of a type should behave consistently with instances of
its supertypes. This implies that tests you write for your supertype
should, if properly written, pass for instances of any subtype of that
type. If they don't then you've created a subtype that violates the
guarantee (or written tests with inappropriate dependencies).

In TIBET your tests are always associated with an object, typically a
Type or Method, which is the subject of the test.

Using reflection you can ask a Type or Method for its tests and it can
give you the list. This has several powerful implications:

- You can ask any Type or Method to run its tests. Every object has a
  test suite;
- A Type can ask its supertypes for their tests and run them as well;
- A Method can ask supertype implementations for their tests and run
  them;
- TIBET's tools can tell you which Types and Methods have tests and
  which don't.

By associating all tests with an object TIBET enables a completely
different approach to OO testing, one that comes with built-in coverage
reporting at the Type and Method level without the need for additional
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

OR, if you have an object to message:

object.runTests();
```

We'll cover a lot more about test execution but before we do let's dig into how
you go about authoring your tests.

# Authoring tests

To define tests for an object we followed the same approach we took with
defining other aspects of an object -- we use methods. As with other TIBET
definition methods this approach provides us with a lot more metadata
regarding test methods than might otherwise be available.

As you may know, TIBET takes full advantage of JavaScript's ability to have
instance specific or what we refer to as local functionality. This means
you can target a single instance, all instances, or the Type for testing.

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

Let's assume that we need a subtype of TP.lang.Object named TP.MyCorp.Foo 
and a TP.MyCorp.Bar subtype of Foo. We can create those two quickly with the
following two lines of code:

```
TP.lang.Object.addSubtype('MyCorp.Foo');
TP.MyCorp.Foo.addSubtype('Bar');
```

We don't want to write code without writing tests, preferably first, so let's
add a simple test suite for the TP.MyCorp.Foo type. Since this is a type one
focal point for testing is confirming whether it implements a specific API:

```
TP.MyCorp.Foo.describe('Test Foo API', function (testObj) {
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
TP.MyCorp.Foo.runTests();
...
Fail
```

Our test will fail since we haven't defined a 'double' instance method on this
type. Let's fix that:

```
TP.MyCorp.Foo.addInstMethod('double',
function () {
  // We'll add a method body later.
});
```

Let's re-run our type-level tests:

```
TP.MyCorp.Foo.runTests();
...
Pass
```

Our type test should now succeed. But are we done?

Here's where TIBET's approach starts to pay special dividends. Since every test
is associated with an object, and all objects can inversely reflect on their
tests, we can ask our target objects whether there are missing tests:

```
TP.MyCorp.Foo.missingTests();
...
inst.double
```

Looks like we have no tests for our 'double' method. Let's fix that next.

```
TP.MyCorp.Foo.getInstMethod('double').describe('Test double operation',
  function(testObj) {
    this.it('should double input', function() {
      var inst = testObj.construct();
      this.expect(inst.double(2)).to.equal(4);
    }); 
});
```

Let's run our new method-level test:

```
TP.MyCorp.Foo.getInstMethod('double').runTests();
...
Fail
```

That should fail since 'double' has no method body, just a stub. Let's fix that.

```
TP.MyCorp.Foo.addInstMethod('double',
function (in) {
  return in * 2; 
});
```

Let's re-run our method-level test:

```
TP.MyCorp.Foo.getInstMethod('double').runTests();
...
Pass
```

This should now succeed. Are we done now?

```
TP.MyCorp.Foo.missingTests();
...
Minimal coverage exists.
```

In this case TIBET tells us 'Minimal coverage exists.' which means there's at
least one test case for the type and for each method on the type. Obviously we
can improve beyond a single test per method but at least we know we don't have
obvious gaps.

We can proceed in this fashion, creating a stub Type, method, or object, adding
tests describing how that object should function, then working to make those
tests pass, in TDD fashion. At various points we can ask about missing tests to
direct our efforts.

We can also do one more thing unique to TIBET.

We can run our tests for Foo on Bar:

```
TP.MyCorp.Bar.runTests({'inherited': true});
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
TP.MyCorp.Foo.describe('Test Foo Type', function (testObj) {
  this.it('should do X', function () {
    if (some_nasty_condition) {
      this.fail();
    }
  });
});
```

### Test Context

Tests should, by default, be run in a clean context, one free of any leftover
data or other things which might influence the test. Related to this is the need
for tests to be able to rely on consistent data and context.

You can provide a consistent context for your tests by leveraging so-called
setup and teardown functions.

##### Setup

Sometimes you want to execute a block of code that will run before all of the
tests in a specific test suite execute or before each individual test executes.
This can be done with the 'before' and 'beforeEach' methods on test.Suite and
test.Case.

###### test.Suite Setup

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether our bunny instance has a "fluffy" method'
    function (testObj) {

        //  NB: 'testObj' is the object we're testing

        //  This method will be run once before all of the tests
        this.before(
            function () {
                console.log('Setup suite');
            });

        //  NB: 'this' at this level is the TestSuite object.
        this.it(
            'should have a "fluffy" method',
            function () {
                //  NB: 'this' at this level is the TestCase object.
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

###### test.Case Setup

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether our bunny instance has a "fluffy" method'
    function (testObj) {

        //  NB: 'testObj' is the object we're testing

        //  This method will be run before *each* all of the tests
        this.beforeEach(
            function () {
                console.log('Setup each test');
            });

        //  NB: 'this' at this level is the TestSuite object.
        this.it(
            'should have a "fluffy" method',
            function () {
                //  NB: 'this' at this level is the TestCase object.
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

##### Teardown

Similarly, there are times you want to execute 'tear down' code that will run
after all of the tests in the test suite execute or after each text executes.
This can be done with the 'after' and 'afterEach' methods:

###### test.Suite Teardown

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether our bunny instance has a "fluffy" method'
    function (testObj) {

        //  NB: 'testObj' is the object we're testing

        //  This method will be run once after all of the tests
        this.after(
            function () {
                console.log('Teardown suite');
            });

        //  NB: 'this' at this level is the TestSuite object.
        this.it(
            'should have a "fluffy" method',
            function () {
                //  NB: 'this' at this level is the TestCase object.
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

###### test.Case Teardown

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether our bunny instance has a "fluffy" method'
    function (testObj) {

        //  NB: 'testObj' is the object we're testing

        //  This method will be run after *each* all of the tests
        this.afterEach(
            function () {
                console.log('Teardown each test');
            });

        //  NB: 'this' at this level is the TestSuite object.
        this.it(
            'should have a "fluffy" method',
            function () {
                //  NB: 'this' at this level is the TestCase object.
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```


### Deferred Tests

Occasionally, a test should be deferred or skipped until later. This can be done
by using 'describe.defer()' at the test suite level or 'it.defer()' test case
level:

Defer an entire test suite:

```
TP.MyCorp.Foo.describe.defer(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it(
            'should have a "fluffy" method',
            function () {
                ...
            });
    });
```

Defer a single test case:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it.defer(
            'should have a "fluffy" method',
            function () {
                ...
            });
    });
```

### Exclusive Tests

Sometimes, during the development process, you'll want to make a test exclusive
(i.e. be the only one that is executed). This is done by using the
'describe.only()' method for test suites and the 'it.only()' method for test
cases:

Make an entire test suite exclusive:

```
TP.MyCorp.Foo.describe.only(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        //  Tests inside of this suite will be the only ones executed

        this.it(
            'should have a "fluffy" method',
            function () {
                ...
            });
    });
```

Make a single test case exclusive:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it.only(
            'should have a "fluffy" method',
            function () {
                //  This test will be the only one executed.
            });
    });
```

    
### Test Timeouts

Sometimes you want to establish a specific amount of time that a test case or
test suite can execute and then it should time out after that. This can be done
by calling 'this.timeout(<numOfMS>)' at either the test suite or test case
level:

Set a timeout for an entire test suite:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        //  'this' at this level is the TestSuite object. Let's set a
        //  timeout for the suite
        this.timeout(2000);

        this.it(
            'should have a "fluffy" method',
            function () {
                ...
            });
    });
```

Set a timeout for a single test case:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it(
            'should have a "fluffy" method',
            function () {
                ...
                //  'this' at this level is the TestCase object. Let's set a
                //  timeout for just this test.
                this.timeout(500);
            });
    });
```

# Test Targets

Test suites can be placed on Types, Methods and object instances. Let's take a
look at these various kinds of tests in more detail:

### Type Tests

Keeping in mind that in TIBET there is true inheritance of type methods, not
simply static method support, we have a variety of test alternatives for testing
TP.MyCorp.Foo, TP.MyCorp.Bar and their instances.

To create a test suite on TP.MyCorp.Foo that would also be run when testing
TP.MyCorp.Bar we'd use:

```
TP.MyCorp.Foo.describe(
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
TP.MyCorp.Bar but that would run for TP.MyCorp.Foo we'd use 'local.describe' for
test suites:

```
TP.MyCorp.Foo.local.describe(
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
TP.MyCorp.Foo.describe(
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
TP.MyCorp.Foo which are not also available to instances of TP.MyCorp.Bar. The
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

### Method Tests

We mentioned earlier that Functions instances are first class objects in
JavaScript. This means that a function, say TIBET's "getSize" method on Array,
can have properties of its own. In terms of testing this means you can assign a
test suite directly to the getSize() method itself. These test suites can then
be discovered via reflection when you ask to test that method. That's exactly
what TIBET does in its tooling.

As with type tests, a few examples are probably helpful here.

Let's go back to our TP.MyCorp.Foo and TP.MyCorp.Bar types. Assume that we have
a getBar type method on TP.MyCorp.Foo that we'd like to test. We can add a test
to getBar using:

Method-level tests:

Let's write a test that tests a hypothetical getFoo type method on
TP.MyCorp.Foo.

```
TP.MyCorp.Foo.getTypeMethod('getFoo').describe(
    'Test that the "getFoo" type method's owner is TP.MyCorp.Foo',
    function (testObj) {

        this.it(
            '...',
            function () {
                this.assert.isType(testObj[TP.OWNER]);
            });
    });
```

To continue our example, to add a test to a hypothetical getBar instance method
on TP.MyCorp.Foo we'd use:

```
TP.MyCorp.Foo.getInstMethod('getBar').describe(
    'Test that the "getBar" instance method's owner is TP.MyCorp.Foo',
    function (testObj) {

        this.it(
            '...',
            function () {
                this.assert.isType(testObj[TP.OWNER]);
            });
    });
```

Finally, if there were a local method on TP.MyCorp.Foo named getFooBar we might
use:

```
TP.MyCorp.Foo.getLocalMethod('getFooBar').describe(
    'Test that the "getFooBar" local method's owner is TP.MyCorp.Foo',
    function (testObj) {

        this.it(
            '...',
            function () {
                this.assert.isType(testObj[TP.OWNER]);
            });
    });
```

### Object Tests

Although it's not often that you'll want to test 'object instances', there is an
interesting situation that comes up fairly often in JavaScript. Many times
object instances get used as 'namespaces' or function containers. TIBET examples
are the TP, TP.sys, and TP.boot objects. These are all specific instances of a
type, not types in themselves. How would you test these "named instances"? By
adding "local" tests to them.

To add an object test to the instance itself you'd use something like:

```
TP.MyCorp.describe(
    'A test suite testing TP.MyCorp'
    function (testObj) {

        this.it(
            'should have a method named "fluffy"',
            function () {
                this.assert.isMethod(testObj.getLocalMethod('fluffy'));
            });
    });
```

Like any other objects in the system, if you want to test a method of one of
your named instances you can use something similar to the following:

Objects:

```
fooObj.getLocalMethod('myOwnMethod').describe(
    'A test suite testing "myOwnMethod" an object instance'
    function (testObj) {

        this.it(
            'should be that the owner is the "fooObj"',
            function () {
                this.assert.isType(testObj[TP.OWNER]) &&
                    this.assert.identical(testObj[TP.OWNER], fooObj);
            });
    });
```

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

# Spies, Stubs, and Mocks

TIBET includes the excellent [Sinon](sinonjs.org) library to provide
functionality for using testing spies, stubs and mocks in your tests. Note that
the creation of these is slightly different given the OO nature of TIBET. The
main differences are noted below.

### Spies

* Creating an anonymous spy:

    In Sinon, you would use:

    ```
    var mySpy = sinon.spy();
    ```

    In TIBET, you use:

    ```
    var mySpy = TP.test.spy();
    ```

* Creating a spy on an existing function:

    In Sinon, you would use:

    ```
    var spiedFunction = sinon.spy(origFunction);
    ```

    In TIBET, you use:

    ```
    var spiedFunction = origFunction.asSpy();
    ```

* Creating a spy on an object method:

    Assume the following object has been created:

    ```
    //  Create an instance of 'TP.MyCorp.Foo'
    var fooInst = TP.MyCorp.Foo.construct();
    ```

    In Sinon, you would use:

    ```
    var spiedMethod = sinon.spy(fooInst, 'fluffy');
    ```

    In TIBET, if you don't want to affect other instances, you'll want to spy on
    the 'local' method. For this you use:

    ```
    fooInst.addLocalSpy('fluffy');
    ```
    or if you want to affect all instances, you spy on the 'instance' method:
    ```
    TP.MyCorp.Foo.addInstSpy('fluffy');
    ```

* Restoring the original method:

    If we want to 'restore' the original method, in Sinon we'd use:

    ```
    spiedMethod.restore();
    ```

    In TIBET, you use either:

    ```
    //  restores the original method on the object.
    fooInst.getLocalMethod('fluffy').restore();
    ```
    or
    ```
    TP.MyCorp.Foo.getInstMethod('fluffy').restore();
    ```

    depending on how you installed the spy above.

### Stubs

* Creating an anonymous stub:

    In Sinon, you would use:

    ```
    var myStub = sinon.stub();
    ```

    In TIBET, you use:

    ```
    var myStub = TP.test.stub();
    ```

* Creating a stub on an object method:

    Assume the following object has been created:

    ```
    //  Create an instance of 'TP.MyCorp.Foo'
    var fooInst = TP.MyCorp.Foo.construct();
    ```

    In Sinon, you would use:

    ```
    var stubbedMethod = sinon.stub(fooInst, 'fluffy');
    ```

    In TIBET, if you don't want to affect other instances, you'll want to stub
    out the 'local' method. For this you use:

    ```
    fooInst.addLocalStub('fluffy');
    ```
    or if you want to affect all instances, you stub out the 'instance' method:
    ```
    TP.MyCorp.Foo.addInstStub('fluffy');
    ```

* Creating a stub on an object method with a custom stubbing function:

    Assume the following object has been created:

    ```
    //  As above, assume instance of 'TP.MyCorp.Foo'
    var fooInst = TP.MyCorp.Foo.construct();
    ```
    And assume the following 'custom stub' function has been created:
    ```
    //  Create a custom stubbing function
    var customStubFunction = function () {... a custom stub function...};
    ```

    In Sinon, you would use:

    ```
    var stubbedMethod = sinon.stub(fooInst, 'fluffy', customStubFunction);
    ```

    In TIBET, if you don't want to affect other instances, you'll want to stub
    out the 'local' method. For this you use:

    ```
    fooInst.addLocalStub('fluffy', customStubFunction);
    ```
    or if you want to affect all instances, you stub out the 'instance' method:
    ```
    TP.MyCorp.Foo.addInstStub('fluffy', customStubFunction);
    ```

* Restoring the original method:

    As with spies, you can 'restore' the original method.

    If we want to 'restore' the original method, in Sinon we'd use:

    ```
    stubbedMethod.restore();
    ```

    In TIBET, you use either:

    ```
    //  restores the original method on the object.
    fooInst.getLocalMethod('fluffy').restore();
    ```
    or
    ```
    TP.MyCorp.Foo.getInstMethod('fluffy').restore();
    ```

    depending on how you installed the stub above.

### Mocks

* Creating a mock object from an object:

    In Sinon, you would use:

    ```
    var myMock = sinon.mock(myObj);
    ```

    In TIBET, you use:

    ```
    var myMock = TP.test.mock(myObj);
    ```

* Setting an expection for a method on a mock

    In Sinon, you would use:

    ```
    myMock.expects('fluffy').atLeast(2).atMost(5);
    ```

    In TIBET, you use (it's the same):

    ```
    myMock.expects('fluffy').atLeast(2).atMost(5);
    ```

* Restoring all of the original mocked methods on a mocked object:

    If we want to 'restore' the original methods, in Sinon we'd use:

    ```
    myMock.restore();
    ```

    In TIBET, you use (it's the same)

    ```
    myMock.restore();
    ```

### Common Uses Uf Spies And Stubs

* Spying on a method callback function

    To spy on a method callback function in TIBET, create an anonymous spy and
    supply it as the callback. Invoke the method and then inspect the spy:

    ```
    spiedCallbackFunc = TP.test.spy();

    fooObj.myMethod(spiedCallbackFunc);

    this.assert.isTrue(spiedCallbackFunc.calledOnce)
    ```

* Spying on a method

    ```
    fooType = TP.MyCorp.Foo;
    fooInst = FooType.construct();

    FooType.addInstSpy('fluffy');

    fooInst.fluffy();

    this.assert.isTrue(FooType.getInstMethod('fluffy').calledOnce) 

    FooType.getInstMethod('fluffy').restore();
    ```

* Spying on all methods of an object

    ```
    fooInst.installSpy();

    fooInst.fluffy();

    this.assert.isTrue(fooInst.fluffy.toHaveBeenCalled());

    fooInst.restore();
    ```

[TODO: Do more examples]

# Test Execution

At the JavaScript level you execute tests for an object by invoking the
runTests() method of that object. The default runTests() method will
check for any test suites on the receiving object and invoke them. Any unique
methods of that receiver are also collected and their runTests() method is
called to execute any test suites found on those methods. Finally, if the
top-level receiver is a Type then, by default, its instance prototype object is
also messaged via runTests() to trigger testing of the instance pathway for
that type.

Type-level tests:

```
//  NB: This runs *both* Type-level and Instance-level tests for
//  'TP.MyCorp.Foo' as well as any for supertypes of 'TP.MyCorp.Foo'

TP.MyCorp.Foo.runTests();
```

Method-level tests:

```
//  Type-level method
TP.MyCorp.Foo.getInstMethod('getFoo').runTests();

//  Instance-level method
TP.MyCorp.Foo.getInstMethod('getBar').runTests();

//  Local-level method
TP.MyCorp.Foo.getLocalMethod('getFoo').runTests();

```

Object-level tests:

```
fooObj = TP.MyCorp.Foo.construct();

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
    fooObj = TP.MyCorp.Foo.construct();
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
    TP.MyCorp.Foo.runTests(TP.hc('inheritTests', true));
    ```

* Don't run method tests with type level tests:

    By default, running unit tests on a type will also run it's method tests. To
    prevent this, use:

    ```
    TP.MyCorp.Foo.runTests(TP.hc('methodTests', false));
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

