TIBET is different from most other JavaScript frameworks. Not only are there
numerous syntactic differences, there are also clear functional differences. The
result of these differences is that we felt we'd be limiting TIBET, and as a
result limiting you, if all we did was copy patterns designed around the 'page'
as the quantum of web development or port testing logic designed for a language
with significantly different syntax and features.

Our goals for TIBET's test framework included:
- testing from an OO-centric perspective rather than a "test page" perspective
- using test definition syntax consistent with both an object-oriented mindset and TIBET syntax
- using unique properties of JavaScript and TIBET to maximize test leverage, relying on reflection and metadata to help predefine test "suites"
- using that same reflection data to drive code coverage reporting and worklists
- remaining consistent with existing test frameworks to the extent that doing so didn't interfere with any of the other goals just mentioned.

### Terminology

Here are the canonical terms around testing frameworks and how they're realized
in TIBET:

#### Test runner

The test runner in TIBET is the TP.core.TestService type.

#### Test case

A test that has been added to a type, 

#### Test fixture

#### Test suite

#### Test execution

To execute tests in TIBET, simply message the object with the '.runUnitTests()'
message.


### Test definition

To define the tests themselves we followed the same approach we took with
defining other aspects of an object -- we use definition methods of the form
addInst*, addType*, and addLocal* where the suffix is simply "Test". As with
other TIBET method definition methods this approach provides us with a lot more
metadata regarding test methods than might otherwise be available.

As you may know, TIBET takes full advantage of JavaScript's ability to have
"instance specific" or "local" functionality. In addition you have all the
capabilities of a full class-based inheritance system as well. This means you
have a variety of choices on where to place your tests for maximum leverage and
control.

In TIBET, functions placed on a Type prototype which start with 'test' are test
functions for that type and its subtypes. Likewise, functions on that Type's
instance prototype which start with 'test' are tests for instances of that type
and its subtypes. Functions on a specific object which start with 'test' are
"local" functions for that specific object, whether it's a Type, simple
instance, or method.

In JavaScript, Function instances are first-class objects with the ability to
have their own properties. TIBET leverages this fact by creating method variants
specific to adding local tests to methods themselves. To keep the syntax
consistent and centered on messaging the types these variants are of the form
add[Inst|Type|Local]MethodTest and are accessed via Types.

Defining tests in TIBET is therefore a matter of selecting a target object,
usually a Type, and using one of the following methods:

Types:

    addInstTest         //  test for instances of type and subtypes.
    addLocalTest        //  test specific to the receiving type.
    addTypeTest         //  test for the type and its subtypes.

    addInstMethodTest   //  test a specific instance method.
    addLocalMethodTest  //  test a specific local method.
    addTypeMethodTest   //  test a specific type method.

Objects:

    addLocalTest        //  add a test specific to the receiving object.

To get a sense of these in action let's look at a few concrete examples.


#### Type tests

Say we have a TP.MyCorp.Foo type which is a subtype of TP.lang.Object. Further
we have a TP.MyCorp.Bar type which is a subtype of Foo. Keeping in mind that in
TIBET there is true inheritance of type methods, not simply static method
support, we have a variety of test alternatives for testing TP.MyCorp.Foo,
TP.MyCorp.Bar, and their instances.

To create a test on TP.MyCorp.Foo that would also be run when testing TP.MyCorp.Bar we'd use:

    TP.MyCorp.Foo.addTypeTest('testXY', function(){...});

If, on the other hand, we want a test that will never be inherited by TP.MyCorp.Bar that would run for TP.MyCorp.Foo we'd use:

    TP.MyCorp.Foo.addLocalTest('testXY', function(){...});

Note that there's no way to create tests that run on instances of TP.MyCorp.Foo which are not also available to instances of TP.MyCorp.Bar, however the test
framework does provide ways to turn off execution of inherited tests if you
wish.

The previous examples show how to create tests that TIBET refers to as "type
tests". A best practice in TIBET is to use tests of these kinds to perform
"coupling and cohesion" tests on type objects and their instances.

Type tests are typically expected to manipulate one or more methods and to
leverage instance or type attribute state as part of their test criteria. In
other words, they're perfect for testing that an object remains internally
consistent when messaged via various method sequences. Type tests are also a
useful way to do test-first design around method API by writing tests which
simply confirm that the type (or instances thereof) conforms to a particular
interface.

As we'll see later, type tests can also be leveraged to simulate test suites,
to do larger-grained functional or integration testing, or for virtually any
purpose you like. Best of all, they can do this without getting mixed in with
"method tests" whose purpose is to ensure the methods you've implemented adhere
to their individual contracts.

#### Method tests

To unit test the individual methods of types and instances we have to look to a
slightly different syntax, the add*MethodTest group of methods.

We mentioned earlier that Functions instances are first class objects in
JavaScript. This means that a function, say TIBET's "getSize" method on Array,
can have properties of its own. In terms of testing this means you can assign a
hypothetical 'testGetSize' function directly to the getSize() method itself.
These test function properties can then be discovered via reflection when you
ask to test that method. That's exactly what TIBET does when you use the
various add*MethodTest apis.

As with type tests, a few examples are probably helpful here.

Let's go back to our TP.MyCorp.Foo and TP.MyCorp.Bar types. Assume that we have
a getBar type method on TP.MyCorp.Foo that we'd like to test. We can add a test
to getBar using:

    TP.MyCorp.Foo.addTypeMethodTest('getBar', function(aRequest){...});

Note that we don't have to provide a test name, it'll default to the word 'test'
followed by the title-cased name of the method it's being added to, along with a
number from 0 to N to keep it distinct from other test methods on that function.
Of course, you can provide a name as the optional third parameter if you want to
specifically track different method tests by name.

To continue our example, to add a test to a hypothetical getSize instance method
on TP.MyCorp.Foo we'd use:

    TP.MyCorp.Foo.addInstMethodTest('getSize', function(aRequest){...});

Finally, if there were a local method on TP.MyCorp.Foo named getFooBar we might use:

    TP.MyCorp.Foo.addLocalMethodTest('getFooBar', function(aRequest){...});

#### Object tests

There's an interesting situation that comes up fairly often in JavaScript due to
the way in which many people use object instances as 'namespaces' or function
containers. TIBET examples are the TP, TP.sys, and TP.boot objects. These are
all specific instances of a type, not types in themselves. How would you test
these "named instances"? By adding "local" tests to them.

Like any other objects in the system, if you want to test a method of one of
your named instances you can use something similar to the following, just
replace TP and 'nodeCloneNode' with your instance name and method name:

    TP.addLocalMethodTest('nodeCloneNode', function(aRequest){...});

To add an object test to the instance itself you'd use something like:

    TP.addLocalTest('testNodeMethods', function(aRequest){...});

#### "Detached" tests

If you're used to using test frameworks like Jasmine you may find the whole idea
of attaching tests directly to objects a bit foreign. You might find yourself
simply wanting to create tests which don't appear to have a natural "owner"
object. That's fine. Construct any object you like and associate the tests with
that object.

    myRandomTestSuite = TP.oc();
    myRandomTestSuite.addLocalTest('testFoo', function(aRequest){...});
    myRandomTestSuite.addLocalTest('testBar', function(aRequest){...});

    And then invoke the tests by executing:

    myRandomTestSuite.runUnitTests();

Since you can create any object configuration you like, and still rely on
inheritance and reflection to help you find tests, you can choose to organize
your test functions on an independent  object hierarchy if you like. TIBET is
flexible enough to let you configure your tests any way you like. Just be aware
that when you use the "detached test" approach TIBET can't help you as easily
with producing code coverage maps.

#### Test execution

At the JavaScript level you execute tests for an object by invoking the
runUnitTests() method of that object. The default runUnitTests() method will
check for object tests on the receiving object and invoke them. Any unique
methods of that receiver are also collected and their runUnitTests() method is
called to execute any method tests found. Finally, if the top-level receiver is
a Type then by default its instance prototype object is also messaged via
runUnitTests() to trigger testing of the instance pathway for that type.

When an object is tested there are a wide variety of parameters which can be
used to control the test. These parameters fall into two broad categories: those
which affect the list of objects to test (i.e. the scope of the test), and those
which control what tests on the target objects to run (i.e . the nature of the
testing).

Parameters which control the list of objects tend to focus on structural aspects
of the target object. For example, you might request that the target object and
all its subtypes be tested. Or you might request that the target and all of its
supertypes be tested. These filters make it easy to run what are in effect
"virtual test suites" which provide test coverage for a set of types related by
inheritance.

Types can also be related by their "load module" or their "load path". When
TIBET loads your application it keeps track of which module config file and
individual source file were being loaded as each type loads. The test harness
leverages this metadata to support testing at the module level or file level as
an alternative form of virtual test suite.

If the previously mentioned virtual test suites based on inheritance, file
containment, or module containment aren't appropriate you can define custom test
suites in a variety of ways including using "detached tests" as mentioned in an
earlier paragraph.

Note that structural flags for testing are only available for the tsh:test
command, you cannot supply them to the runUnitTests() method itself. Parameters
provided to the runUnitTests() method are specific to the nature of the test,
not the structural scope of the test. The invoking command, tsh:test, handles
processing the structural parameters to create the overall test "work list".

#### Test "pages"

Most other testing harnesses for JavaScript rely on test functions placed in
HTML pages which include the testing logic in each page. This approach can be
mimicked in TIBET by placing the tsh:test tag in a page and relating it to an
event such as TP.sig.DocumentLoaded to cause the tag to execute on load.

You can also trigger test execution using the tsh:test command as part of any
TIBET shell script. In the latter case when testing is being done interactively
the result output is typically written to the TIBET console.

For a full description of the flags available for controlling test execution see
the documentation for tsh:test.

#### Test coverage

The decision to place tests directly on the objects and/or functions they test
is a somewhat unique and potentially controversial one.

Some of our decision is driven by the simple fact that JavaScript isn't Java.
Unlike Java it's not a problem to add optionally-loaded methods to an existing
Type or Method in JavaScript. As a result we don't have to rely on a parallel
type hierarchy to support creating tests. Likewise, we don't have to rely on
certain techniques common in Java testing to create seams where none exist.

By putting all your add*Test methods in a separate file and loading that file
only when TIBET is being run in development or test mode, you can keep all your
test code separate and yet keep it related directly to the types being tested.
Overlaying functions with "testing versions" is also possible so that, for
example, low-level IO functions might be replaced with test versions in a form
of "global pre-test setup" which mocks IO as needed.

The rest of our decision to place test methods directly on their related objects
is based on what that can do for reflection and coverage reporting.

Since Type tests live on the Type objects and their prototypes we can quickly
reflect to see which types have no tests. We can likewise use reflection to see
which types have no instance-level tests. And finally, we can reflect on all the
functions in TIBET to see which still need tests -- all without having to run a
separate coverage analysis tool.

By placing test functions directly on the objects they test we get clear,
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

#### Test assertions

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

#### Test automation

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
