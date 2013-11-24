## Testing code in TIBET

TIBET is different from most other JavaScript frameworks. Not only are there
numerous syntactic differences, there are also clear functional differences. The
result of these differences is that we felt we'd be limiting TIBET, and as a
result limiting you, if all we did was copy patterns designed around the 'page'
or 'function' as the quantum of web development or port testing logic designed
for a language with significantly different syntax and features.

Our goals for TIBET's test framework included:

* testing from an OO-centric perspective rather than a "test page" or "function"
  perspective
* using test definition syntax consistent with an object-oriented mindset, a
  behavior-driven development (BDD) mindset and TIBET syntax
* using unique properties of JavaScript and TIBET to maximize test leverage,
  relying on reflection and metadata to help execute test "suites"
* using that same reflection data to drive code coverage reporting and worklists
* remaining consistent with existing test frameworks to the extent that doing so
  didn't interfere with any of the other goals just mentioned.

### How testing is different in TIBET.

The main difference in testing TIBET code is the location of tests - they are
placed on the object to be tested - whether that object is a Type, a Method or
an instance of a Type.

The decision to place tests directly on the objects and/or functions they test
is a somewhat unique and potentially controversial one.

Some of our decision is driven by the simple fact that JavaScript isn't Java.
Unlike Java it's not a problem to add other objects to an existing Type or
Method in JavaScript. As a result we don't have to rely on a parallel type
hierarchy to support creating tests. Likewise, we don't have to rely on certain
techniques common in Java testing to create seams where none exist.

By putting all of your 'describe' methods in a separate file and loading that
file only when TIBET is being run in development or test mode, you can keep all
of your test code separate and yet keep it related directly to the types being
tested. "Spy"ing on functions with "testing versions" is also possible so that,
for example, low-level I/O functions might be replaced with test versions in a
form of "global pre-test setup" which stubs I/O as needed.

The rest of our decision to place test suites directly on their related objects
is based on what that can do for reflection and coverage reporting.

Since Type tests live on the Type objects and their prototypes we can quickly
reflect to see which types have no tests. We can likewise use reflection to see
which types have no instance-level tests. And finally, we can reflect on all the
functions in TIBET to see which still need tests -- all without having to run a
separate coverage analysis tool.

By placing test suites directly on the objects they test we get clear,
unambiguous reporting on how much test coverage we truly have.

But wait...there's more :).

In an OO system a true measure of test coverage should include not just the
unique counts of methods, but also the combination of those methods being run on
all the types they apply to. In other words, ensuring full coverage means having
tests for every method and then running those methods on every type using the
"inherited tests" flag. Because tests in TIBET are assigned to objects, not
simply dropped on the window object as global functions, they have clear
inheritance pathways that support full OO coverage testing. Leveraging this
approach to testing can combat "the fragile base class" problem simply by
running tests from the changed class downward through the inheritance hierarchy
and specifying the use of inherited tests.

### Terminology

Here are the canonical terms around testing frameworks and how they're realized
in TIBET:

#### Test runner

The test runner in TIBET is the 'runTests()' method inherited by all objects
in the system.

#### Test case

A test that has been added to an instance of TP.core.TestSuite in TIBET via the
'is' message to the test suite object. See below for more details.

#### Test fixture

Test fixtures are typically those things that need to be in place before a test
can be run. In TIBET, test fixtures are installed via 'setup' and 'teardown'
functions that will be executed as part of a test suite and are installed on the
test suite via the 'before', 'after', 'beforeEach' and 'afterEach' methods. See
below for more details.

#### Test suite

A test suite in most test frameworks is typically a group of tests that share a
set of test fixtures (i.e. setup and teardown methods). It is that way in TIBET
as well. Where TIBET differs is that instances of TP.core.TestSuite in TIBET are
created by sending the 'describe' message to a TIBET type, method or object and
are then 'installed' on that type, method or object as one of the receiver's
tests.

### Test execution

To execute tests in TIBET, simply message the object with the '.runTests()'
message. This includes objects that are methods (i.e. bound Function objects)
that have had tests installed on them. Note that most of the time, you will not
invoke this method directly, but will use the TIBET Shell 'tsh:test' command to
invoke tests on an object.

### Authoring tests

To define the test suites themselves we followed the same approach we took with
defining other aspects of an object -- we use '<receiver>.describe(...)' method
where receiver can be a type, a method or an instance object. As with other
TIBET "method definition" methods this approach provides us with a lot more
metadata regarding test methods than might otherwise be available.

As you may know, TIBET takes full advantage of JavaScript's ability to have
"instance specific" or "local" functionality. In addition you have all the
capabilities of a full class-based inheritance system as well. This means you
have a variety of choices on where to place your tests for maximum leverage and
control.

Defining tests in TIBET is therefore a matter of selecting a target object,
usually a Type, and using the 'describe' method. Then one or more tests can be
added to the test suite by using the 'it' method and within that test, a variety
of methods can be used to control the test. Let's take a look at all of that.

#### Writing tests

The simplest example of a test in TIBET is a type-level test. For this example,
we'll assume that we have a TP.MyCorp.Foo type which is a subtype of
TP.lang.Object. Further we have a TP.MyCorp.Bar type which is a subtype of
TP.MyCorp.Foo.

```
TP.lang.Object.addSubtype('MyCorp.Foo');
TP.MyCorp.Foo.addSubtype('MyCorp.Bar');
```

Let's describe a simple test suite for the TP.MyCorp.Foo type:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        //  NB: 'testObj' is the object we're testing

        //  NB: 'this' at this level is the TestSuite object.
        this.it(
            'should have a "fluffy" method',
            function () {
                //  NB: 'this' at this level is the TestCase object.
                this.assert.isMethod(testObj.getInstMethod('fluffy'));
            });
    });
```

Then, let's run this test:

```
TP.MyCorp.Foo.runTests();
```

This test will fail, since there is no instance method named 'fluffy' on this
type. Let's fix that:

```
TP.MyCorp.Foo.addInstMethod('fluffy',
function () {
    TP.info('Hi from fluffy!', TP.LOG, arguments);
});
```

and re-run our test:

```
TP.MyCorp.Foo.runTests();
```

This test will now succeed.

#### Assertions

TIBET supports two different ways of writing assertions into your test:

* A classical 'assert' interface. This can be accessed within a test by using
'this.assert' as we saw before:

    ```
    this.assert.isMethod(testObj.getInstMethod('fluffy'));
    ```

    To easily test for negative conditions, TIBET also provides a 'refute'
    interface:

    ```
    this.refute.isMethod(testObj.getInstMethod('fluffy'));
    ```

* An 'expect' style interface:

    ```
    this.expect(testObj.getInstMethod('fluffy')).to.be.a('Method');
    this.expect(testObj.getInstMethod('fluffy')).not.to.be.a('Method');
    ```

There are many assertions that can be used in tests. See below for all of the
different kinds of assertions that can be used.

#### Test control methods

There are variety of ways that tests can be controlled. This is done by methods
on both the TestSuite and TestCase types. Let's take a look at them.

##### Setting up before a test

Sometimes you want to execute 'set up' code that will run before all of the
tests in the test suite execute or before each test executes. This can be done
with the 'before' and 'beforeEach' methods:

Suite-level 'setup':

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

Per-test 'setup':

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

Similarly, there are times you want to execute 'tear down' code that will run
after all of the tests in the test suite execute or after each text executes.
This can be done with the 'after' and 'afterEach' methods:

Suite-level 'teardown':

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

Per-test 'teardown':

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


##### Deferring a test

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

##### Making a test exclusive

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

    
##### Setting a test timeout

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

##### Failing a test

A test can be 'failed' directly (a manual version of what assertions do
automatically). To fail a test, call 'this.fail()' manually:

```
TP.MyCorp.Foo.describe(
    'A test suite testing whether "fluffy" is a method'
    function (testObj) {

        this.it(
            'should have a "fluffy" method',
            function () {
                ...
                //  'this' at this level is the TestCase object. Let's fail
                //  just this test.
                this.fail();

            });
    });
```

### Placement of tests

Test suites can be placed on Types, Methods and object instances. Let's take a
look at these various kinds of tests in more detail:

#### Type tests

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

#### Method tests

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

#### Object tests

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

#### "Detached" tests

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

### Spying on object, methods and functions

TIBET includes the excellent [Sinon](sinonjs.org) library to provide
functionality for using testing spies, stubs and mocks in your tests. Note that
the creation of these is slightly different given the OO nature of TIBET. The
main differences are noted below.

#### Spies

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

#### Stubs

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

#### Mocks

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

##### Common uses of spies & stubs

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

### Test execution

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

##### Testing parameters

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

