<img alt="Great Idea" src="./images/solutions.png" height="128px" width="128px"/>

First, thank you for your decision to spend a bit of time trying TIBET!

Over the next few minutes we'll create a simple Hello World application to get
you familiar with creating and working in a TIBET project. We'll then
iteratively refine that application to use reusable components, a hallmark of
TIBET development.

##### TIBET is different...in lots of good ways. TIBET is:

- **tag-centric**; development focuses on authoring in markup, not code,
- **interactive**; development never pauses for compiles or reloads,
- **comprehensive**; you rarely need external components or tools.

##### Before we start coding we'll first walk through:

- Installing TIBET if you haven't already done so.
- Using `tibet clone` and `tibet init` to create and initialize a new project.
- Using `tibet start` to start TIBET's optional Node.js server, the TDS.
- Launching our new application to confirm project creation was a success.

##### To introduce TIBET's tag-centric development cycle we'll then:

- Edit our application's main tag to change the initial screen content.
- Refactor our application tag content into a reusable custom tag.
- Create a dynamic tag to demonstrate logic-driven tag rendering.
- Style our app and tags thanks to TIBET's automatic style inclusion.
- Add runtime behavior to our custom tag by leveraging TIBET signals.

#### ...and we'll do all that without compiles or reloads of any kind.

**_One caveat -- screenshots and command line output shown in this document may
vary slightly from your output based on your specific TIBET version._**

---

## First Steps

<img alt="First Steps" src="./images/first_steps.png"/>

---

#### Installation

You can install TIBET via either `npm` or `git` depending on your needs. The
easiest approach is to use `npm` which is what we recommend here:

```bash
$ npm install -g tibet
```

If you're installing via `git` or you don't yet have Node.js installed see the
full installation instructions in the <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET#installation">TIBET
README</a>, then return here when the installation is complete.

#### tibet quickstart

Once TIBET is installed the `tibet` command gives us access to a wide
range of tools to streamline development. We'll start with the `quickstart`
command:

<pre>
$ tibet quickstart

Welcome to TIBET! This quickstart content is intended to get you up and running
with a minimum of overhead so we'll be working with a limited set of commands
and using their default options. Once you're done, check out the development wiki
at https://github.com/TechnicalPursuit/TIBET/wiki to dive deeper into TIBET.

CREATE A NEW PROJECT

The 'tibet clone' command is your first step in creating a TIBET project.

Before using clone navigate to a directory to hold your new project content
and select a name for your new project. The name will be used as a directory
name so it should be a valid directory name on your platform.

Type 'tibet clone {appname}', replacing {appname} with your project name:

    $ tibet clone hello
    ...
    Application DNA 'default' cloned to ./hello as 'hello'.
    ...

INITIALIZE THE PROJECT

With your new project in place you need to initialize it to install any code
dependencies specific to the template you cloned (we used the default here).
Navigate to your project and then type 'tibet init' to initialize it:

    $ cd hello
    $ tibet init
    ...
    project initialized successfully.
    ...

START THE SERVER

The 'default' template used by clone includes a Node.js-based HTTP server
we call the TIBET Data Server or TDS. By default the TDS will use port 1407
so assuming that port isn't busy on your system you can start the server
using 'tibet start' without any parameters:

    $ tibet start
    ...
    1498043782937 [7] TDS hello 0.1.0 @ http://127.0.0.1:1407#?boot.profile=development (dev)

Congratulations! Your new TIBET project is running. Open the web address
for your project in a supported HTML5 browser and you'll see text directing
you on how to take the next step in your TIBET journey.

For more info visit http://github.com/TechnicalPursuit/TIBET/wiki.
</pre>

We're going to follow `quickstart`'s steps to get our first project started.

---

## Project Framing

<img alt="Project Framing" src="./images/framing.png" height="128"
width="128"/>

---

#### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. The simple form is
`tibet clone <appname>`. For this tutorial our `<appname>` will be `hello`.

Before issuing the `tibet clone` command move to a directory where
the creation of the new project directory can occur. Since `tibet clone` creates
a subdirectory with the name of your project choose a directory that does not
already have a `hello` subdirectory.

**Move to a suitable temporary or development directory:**

```bash
$ cd ~/tmp
```

**Create the `hello` project using** `tibet clone hello`:

```bash
$ tibet clone hello
...
Application DNA 'default' cloned to ./hello as 'hello'.
...
```

#### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's `package.json` file are loaded and ready.
Because it depends on the specific DNA you choose, the public `npm` repository,
and your download speed this step can take from a few seconds to a few minutes.
Be patient :).

**Initialize the new project via** `tibet init`

```bash
$ cd hello
$ tibet init
...
project initialized successfully.
...
```

**Once the project has initialized we've got a runnable TIBET application.**

#### tibet start

The 'default' dna template includes support for the TIBET Data Server or TDS.
The TDS is a Node.js server that makes it easy to create full-stack TIBET
applications.

_NOTE: TIBET is 100% server-agnostic and does not require the TDS in production.
You can use TIBET with any HTTP-accessible server or on the desktop
via Electron._

As a development server the TDS supports "hot loading" of client-side
JavaScript, templates, CSS, and other app resources without loss of state. The
TDS also integrates with TIBET's client-side IDE, the Sherpa, dramatically
speeding your development.

**Start the TDS by typing** `tibet start`:

```
$ tibet start

                                  ,`
                            __,~//`
   ,///,_            .~////////'`
  '///////,       //////''`
         '//,   ///'`
            '/_/'
              `
    ////////////////////     ///////////////////  ////
    `//'````````````///      `//'```````````````  '''
     /`              //       /'
    /                //      '/
   ,/____             /'    ,/_____
  /////////;;,,_      //   ,//////////;,_
              `'/,_   '/              `'///,_
                 `'/,_ /                   '//,
                    '/,/,                    '/_
                      `/,                     `/,
                        '                      `/
                                               '/
                                                /

1504056886785 [7] TDS TIBET Data Server v5.0.0-pre.11 (development)
...
...
...
1504056888242 [7] TDS hello 0.1.0 @ http://127.0.0.1:1407 (production build) (build)
1504056888242 [7] TDS hello 0.1.0 @ http://127.0.0.1:1407#?boot.profile=development (dev)
```

The TDS outputs the TIBET version, the list of middleware modules that service
TDS functions, your project name and version your project is running on as well
as the build and development URLs you can use to launch the application from the
client. Once you see that information your server is ready to handle requests.

## Project Launch

<img alt="Supported Browsers" src="./images/chrome.png" height="128" width="128"/>

---

TIBET is unique in that it literally boots into your browser, loading and
parsing your code once, staying resident regardless of how many
times you redraw your UI.

The TIBET Loader is responsible for loading the TIBET library and your
application code, which it does in two phases. First the TIBET library loads,
then your application code.

TIBET's two-phase load process supports two powerful features. First, the TIBET
library can be cached via the `application cache` independently of your
application code, dramatically reducing network overhead. Second, TIBET can load
while your user is interacting with a login screen. Both features
make perceived load time for TIBET packages approach zero.

For development the Loader uses fully-commented dynamic packages which take
slightly longer to load since they represent the full framework's source code.

#### Booting 'hello'

Let's boot our new `hello` application and see the loader in action.

**Load the url `http://127.0.0.1:1407#?boot.profile=development` in Chrome, Firefox or Safari**:

<img alt="Project Startup" src="./images/hello_launch.png"/>

<div width="100%" align="center">TIBET Launch</div><br/>

During the launch sequence, which ranges from 1-2 seconds for production
packages to 5-10 seconds for a full-source development IDE launch, you'll
see TIBET loading each phase (library and application) and initializing the
application.

_By default TIBET shows you a boot screen including a progress bar. There are
other configurable options and, of course, you can alter this UI to fit your
needs. For example, there's a simple login screen option but we cover that in
other tutorials._

#### Boot Complete

Once the application has booted successfully you should see the application's
default home page content rendered in the window:

<img alt="Project Home Page" src="./images/hello_startup.png"/>

<div width="100%" align="center">Default Home Page</div><br/>

##### Congratulations! You're running your first TIBET application!

Let's take a moment and review our steps so far. Here's what we did:

```bash
$ tibet clone hello
$ cd hello
$ tibet init
$ tibet start
```

Three simple `tibet` commands and we've got a running application, one
with a simple Node.js server and TIBET's client-side framework loaded and ready
for development.

Next we'll start modifying our application to create our Hello World! demo.

## Test Ready

Now is a good time to mention testing.

All TIBET projects start out with a handful of pre-built tests which provide a
starting point for you to work in a test-driven, or at least test-backed,
fashion.

The TIBET CLI includes a `test` command. Let's run it and see what happens...

**Open a new terminal window, navigate to your project's directory and enter `tibet test` at the command line:**

```bash
$ tibet test
# Loading TIBET via PhantomJS 2.1.1 at July 15, 2017 at 15:43:30 MDT
# TIBET loaded in 4986 ms. Starting execution.
# TIBET starting test run
# 2 suite(s) found.
1..3
#
# tibet test APP --suite='APP suite'
ok - Has a namespace.
ok - Has an application type.
# pass: 2 total, 2 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# tibet test APP.hello.app.Type --suite='APP.hello:app suite'
ok - Is a templated tag.
# pass: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# PASS: 3 total, 3 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.

# Finished in 5194 ms w/TSH exec time of 208 ms.
```

Without adding any additional components we've already got running tests. Sweet!

On with the tour...

---

## <s>Turtles</s> Tags All The Way Down

```
<turtle>
    <turtle>
        <turtle>...</turtle>
    </turtle>
</turtle>
```

---

We often say TIBET is 'tags all the way down'. We're not kidding. From the
moment our application starts we're running a system whose focus
is processing tags.

Tags and their associated types provide a consistent, reusable, structured way
to assemble applications and to reuse their components across projects.

_For maximum power and toolability TIBET is a strict XHTML5 framework, one that
requires XHTML syntax. When we say tag we mean XML/XHTML tag. For most authoring
that simply means closing tags and quoting attributes. TIBET largely handles the
rest (like worrying about XML namespacing)._

#### Pages vs Tags

The 'home page' for a default TIBET application differs from typical web
applications in that it normally contains a single tag in the `<body>`, what we
refer to as the 'app tag' (shown here with full namespacing):

```xhtml
<hello:app xmlns:hello="urn:app:hello"/>
```
<div width="100%" align="center">home.xhtml</div><br/>

One implication of TIBET organizing applications around an app tag
is that all TIBET applications are composable. We can take our `<hello:app/>`
tag and use it anywhere, not just as a standalone application but as a
reusable component.

The other implication is that we don't alter TIBET applications by editing
'pages', we alter them by editing tags, starting with the application tag and
working down through any nested component tags that ultimately define the
application's interface and behavior.

#### Where The Tags Are

When we cloned the `default` dna creating our project TIBET processed our dna
template files and created a `hello:app` application tag. That tag's files are
found in our application's tag directory, `public/src/tags`.

**A listing of our project's `public/src/tags` directory shows the following:**

```
$ ls -C1 public/src/tags
...
APP.hello.app.css
APP.hello.app.js
APP.hello.app.xhtml
APP.hello.app_test.js
...
```
<div width="100%" align="center">public/src/tags</div><br/>

There's our application tag type and unit test file along with an associated
style sheet and xhtml template. If we were to open that template file in an
editor we'd see the content that's currently displayed in our application home
page.

Our first foray into TIBET development will be to alter that content but before
we do a little discussion of TIBET tags, types, and files names seems useful.

###### Default file names

You may be looking at the file names above and wonder about the structure of
TIBET types and therefore those file names, for example:

`APP.hello.app.js`

Let's break that down.

TIBET convention states all application code be put in a top-level `APP`
namespace. This is an expression of TIBET's <a
href="TIBET-Good-Parts#appvslib">APP vs. LIB</a> design philosophy which
separates APP from LIB code (found on the `TP` object) for better tooling and
development.

When creating new projects TIBET automatically creates a namespace matching the
project name (in this case `hello`). So `APP.hello` refers to the `hello`
namespace object used to organize your `hello` application's resources.

Finally, every TIBET application has a root `app` tag and a corresponding type
responsible for that tag. Since tags need to be namespaced to avoid conflicts
across projects our `hello:app` tag has a `hello.app` type. The result is an
object we'd find at runtime named `APP.hello.app`.

Note that TIBET does *not* require you to name your files the same as your type
names. In fact, the TIBET Loader and related packaging and rollup logic allow
you to put code pretty much anywhere, naming your files however you'd like.
Still, TIBET's tooling _does_ benefit from, and enforce TIBET conventions.

**Leave your TDS server running and your client browser open.**

TIBET and the TDS support so-called "hot loading" (we call it _live patching_)
of code, style, and templates. Changes to these resources are automatically sent
to the browser and the application and UI are patched without full page reloads.

**Everything we edit during the rest of this tutorial will automatically be
reflected in the browser without requiring reloads *and without losing any
client-side state.* **


## Tag Authoring

<img alt="Tag Authoring" src="./images/authoring.png"/>

---

#### The 'App Tag'

When our application starts TIBET processes the content of our home page and
transforms our `hello:app` tag to produce what we see as home page content.

By default TIBET tags are template-driven so for our `hello:app` tag
we see the content of `public/src/tags/APP.hello.app.xhtml`, our tag's template
file.

**Open your favorite editor in your project directory on
`public/src/tags/APP.hello.app.xhtml` and edit it to contain only this markup:**

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">public/src/tags/APP.hello.app.xhtml</div><br/>

There's our single line of code...or XHTML actually...to create Hello World!

**Save your changes and TIBET will automatically re-render the tag.**

<img alt="Hello World" src="./images/hello_world.png"/>

<div width="100%" align="center">Hello World!</div><br/>

Hello World! is complete and we wrote no code and didn't reload. As it should
be.

#### Live Patching

<img alt="F5 reload" src="./images/reload.jpg" height="30%" width="30%"/>

---

One of the central features of TIBET is the focus on eliminating reload
cycles.

**With TIBET you can edit source code, template files, and style sheet content
and TIBET will instantly integrate your changes _without reloading the page_.**

TIBET's 'live patching' is a powerful improvement on live reload in that TIBET
never truly reloads the page, potentially flushing valuable context, data, etc.
Instead TIBET patches your source code, templates, and style changes in-situ.

How did TIBET know to load and render `public/src/tags/APP.hello.app.xhtml`? The
answer lies in the key TIBET enhancement behind every tag...the tag's type.

#### The 'App Tag', Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from other
tag-based systems is that in TIBET all tags, even built-in tags, have types
associated with them.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for an associated type to determine how to proceed.

As a convention-driven system TIBET uses strict naming conventions to map tags
to types. For `<hello:app/>` convention dictates a type name of `APP.hello.app`.

_Application-specific resources use a root JavaScript namespace of `APP` in
TIBET. Library-based resources are rooted on the `TP` namespace._

By default all tags are found in the `public/src/tags` directory. In the case of
our `hello:app` tag the type's source code is therefore in
`public/src/tags/APP.hello.app.js`:

```javascript
/**
 * @type {APP.hello.app}
 * @synopsis The root application tag for the application. This type's template
 *     is responsible for the content you see while its methods are responsible
 *     for handling events which reach the application tag (this type).
 */

TP.core.TemplatedTag.defineSubtype('APP.hello:app');
```
<div width="100%" align="center">public/src/tags/APP.hello.app.js</div><br/>

The single line of code here makes use of TIBET's `defineSubtype` method,
creating our tag as a subtype of `TP.core.TemplatedTag`. As you may guess,
the `TemplatedTag` in that name is why `hello:app` renders via a template.

Additional naming conventions in TIBET dictate that unless we map our tag's
template file to another location the content should be in
`public/src/tags/APP.hello.app.xhtml` so editing that file automatically results
in new content being rendered.

#### Recap

With three commands and one line of markup we've created a full-stack
application and updated it to display Hello World!, appropriate effort for
something this simple.

We could stop here, but instead we'll move on to refactoring our Hello World!
content into a reusable component. After all, TIBET was built not only to build
applications, but to help you build reusable component libraries you can share
across enterprise projects.

## Tag Refactoring

<img alt="Refactoring" src="./images/tag_refactoring.png" height="128" width="128"/>

---

Now that we've seen both a tag template and a tag type let's refactor our
Hello World! `<h1/>` into a reusable component, one we can add to our corporate
tag library.

#### hello:world

We're going to create a new custom tag, a `<hello:world/>` tag, which will
render 'Hello World!' anywhere we use it, then leverage that from our app tag.

**Create a new templated tag by using `--dna templatedtag` with the `tibet
type` command:**

``` bash
$ tibet type hello:world --dna templatedtag
```

Running this command within our project will create a new tag type, a
template, and a test file. Note that, due to live patching, our new
`hello:world` tag type and it's attendant template and test stub will
immediately be live patched into your running application.

To get our new tag to render the desired content we want to edit its
newly-created template file `public/src/tags/APP.hello.world.xhtml` to contain
our target text.

**Edit the new tag's template `public/src/tags/APP.hello.world.xhtml` to contain
only:**

```
<h1 tibet:tag="hello:world">Hello World!</h1>
```
<div width="100%" align="center">public/src/tags/APP.hello.world.xhtml</div><br/>

Note this is almost identical to our earlier edits for the `hello:app` tag
but we've set the `tibet:tag` attribute to point to our `hello:world` type
as the backing type for this tag.

Hey...let's test!

**Change to your terminal where you're running TIBET tests and enter `tibet test` at the command line:**

```bash
$ tibet test
# Loading TIBET via PhantomJS 2.1.1 at July 15, 2017 at 16:05:16 MDT
# TIBET loaded in 4165 ms. Starting execution.
# TIBET starting test run
# 3 suite(s) found.
1..4
#
# tibet test APP --suite='APP suite'
ok - Has a namespace.
ok - Has an application type.
# pass: 2 total, 2 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# tibet test APP.hello.app.Type --suite='APP.hello:app suite'
ok - Is a templated tag.
# pass: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# tibet test APP.hello.world.Type --suite='APP.hello:world suite'
ok - Is a TP.core.TemplatedTag tag.
# pass: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# PASS: 4 total, 4 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.

# Finished in 4357 ms w/TSH exec time of 192 ms.
```

As we can see, there's a 4th test suite now, the `APP.hello:world suite`, thanks
to the `tibet type` command. So far so good.


#### hello:app

Once we have our `<hello:world/>` tag ready  we can change our `<hello:app/>`
template `public/src/tags/APP.hello.app.xhtml` and tell it to render our
new custom tag instead of hard-coded content.

In the example below we use more than one, just for fun :).


**Edit the app tag template `APP.hello.app.xhtml` to use our new tag. NOTE: to
work around a Github rendering issue `html:div` is shown here. Just use
`div` in your template content.**

```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:world/>
    <hello:world/>
    <hello:world/>
    <hello:world/>
</html:div>
```
<div width="100%" align="center">public/src/tags/APP.hello.app.xhtml</div><br/>

**Save your changes and you should again see Hello World!...a lot :).**

<img alt="hello:world tags" src="./images/hello_alot.png"/>

<div width="100%" align="center">Hello World!!!!!</div><br/>

With that simple change we can already start to see the real power of TIBET's
implementation of tag-based programming...

**A small team of coders producing reusable tags for your enterprise can support a
much larger team building applications using those tags...and a LOT LESS
JavaScript.**

#### Recap

Using the `tibet type` command (with a `--dna templatedtag` option) we created
a new custom tag. We then updated that reusable component to produce `Hello
World!`, then used our new reusable tag within our application's main tag
template to display `Hello World!` multiple times.

Imagine doing the same sequence with a common application header, a common
footer, navigation, menus, etc. and you start to glimpse the real power of
TIBET's tag system in modularizing the development process.

## Compiled Tags

<img alt="Precision" src="./images/precision.png" height="20%" width="20%"/>

When you need more precision in rendering your tags than you can get with
templating TIBET offers another approach, what we refer to as 'compiled tags'.

#### hello:now

To create a simple example of a compiled tag let's build another custom tag,
this time one that outputs the current date/time when it renders. We'll call
this tag `<hello:now/>`.

_Sure, we could do this task using handlebars-style substitution syntax in a
templated tag but for purposes of this tutorial we'll create a compiled tag
instead._

**Create a new compiled tag by using `--dna compiledtag` with the `tibet type`
command:**

```bash
$ tibet type hello:now --dna compiledtag
```

In response to this command TIBET will again generate a tag type and associated
test file, hot patching them into our application. No template file will be
created since we're using compiled tag dna.

To keep things simple let's add our new tag to the `<hello:app/>` template,
adjusting it so we get both `<hello:world/>` and `<hello:now/>` output in our
home page.

**Edit the `APP.hello.app.xhtml` template to say hello once and tell the time.
As noted earlier, `html:div` is shown here. Just use `div` in your template
content.**


```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:now/>
</html:div>
```
<div width="100%" align="center">public/src/tags/APP.hello.app.xhtml</div><br/>

**Save your template with the new `hello:now` tag and you should see:**

<img alt="hello:now first try" src="./images/hello_now_0.png"/>

<div width="100%" align="center">&lt;hello:now/&gt; version 0</div><br/>

What just happened?

We created a new compiled tag, added it to our app tag template, and we get a
link identifying the tag location in our UI. That link is an indication our new
type is working as expected. What we're seeing is the default implementation of
a compiled tag's `tagCompile` method.

**Click that `<hello:now/>` link:**

<img alt="hello:now link alert" src="./images/hello_now_alert.png" height="70%"
width="70%"/>

Newly created compiled tags running outside of the Sherpa will `alert()` you to
update the tag's `tagCompile` method, a simple way of helping you to work
iteratively from definition through refinement.

As the link alert suggests, let's refine the `hello:now` tagCompile method next.

#### tagCompile

TIBET is a true framework in the sense that TIBET code calls you, not the other
way around. The `tagCompile` method is a perfect example.

When TIBET processes tags it invokes a number of methods on the types which
support those tags. The `tagCompile` method is perhaps the most commonly used of
those since it's the method responsible for providing content to render.

We'll start our implementation by taking a look at the `tagCompile` stub
generated by `tibet tag` in the source file `public/src/tags/APP.hello.now.js`.

**Open `public/src/tags/APP.hello.now.js`, our `hello:now` type's source:**

```javascript
/**
 * @type {APP.hello.now}
 * @summary A compiled tag which...
 */

//  ------------------------------------------------------------------------

TP.core.CompiledTag.defineSubtype('APP.hello:now');

//  ------------------------------------------------------------------------

APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {

    /**
     * @method tagCompile
     * @synopsis Convert instances of the tag into their XHTML form.
     * @param {TP.sig.Request} aRequest A request containing the tag element
     *     to convert along with other optional processing parameters.
     * @returns {Element|Array<Element>} The element(s) to replace the inbound
     *     element with in the final DOM.
     */

    return this.callNextMethod();
});

//  ------------------------------------------------------------------------
//  end
//  ========================================================================
```
<div width="100%" align="center">public/src/tags/APP.hello.now.js</div><br/>

Since this is our first deep look at TIBET code let's take it a line at a time:

##### Line 1

```javascript
TP.core.CompiledTag.defineSubtype('APP.hello:now');
```

Much like our earlier look at the `hello:app` source file, the first line in
many TIBET files will be a line that invokes `defineSubtype` on a supertype,
providing the name of a new subtype. In this case we create a new
`TP.core.CompiledTag` subtype.

##### Line 2

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
```

We begin the actual implementation by defining a method on our new `hello:now`
type to handle `tagCompile` messages.

_TIBET methods are always defined using the `defineMethod` function. Where the
method ends up depends on the object messaged._

In this case we want our `tagCompile` method to be a type method so we add
`.Type` to our tag name to signify that. If we want an instance method we add
`.Inst`. If we want a 'local' method, a method unique to a single unique object,
we leave off any qualifier such as Type or Inst and invoke `defineMethod`
directly on the target object.

##### Line 3

```javascript
function(aRequest) {
```

Simple enough. With `defineMethod`'s second parameter we're providing the method
body, the function that will do the work of compiling the tag. Virtually all tag
processing methods take a single parameter, a TIBET `Request` object, shown
here.

##### Line 4

```javascript
return this.callNextMethod();
```

Now things get a little more interesting.

TIBET is strongly Object-Oriented. As a result we often need to invoke the
supertype version of a method. In this case we're asking our stub to do just
that, to call 'the next method' up the inheritance/lookup chain without
requiring hard-coded references or duplicating the argument list (TIBET handles
that automatically).

Since we subtyped `TP.core.CompiledTag` that type will be checked for
`tagCompile` and the search will continue up through the type
hierarchy until an implementation is found.

_If you're used to C++, Java, or other JS libraries that statement should give
you pause._

In many OO languages types don't really have inheritance, they have 'static
methods' which work more like TIBET's 'local methods' with respect to types.
That's true for most JavaScript-based OO implementations as well, but not TIBET.

TIBET's OO infrastructure is modeled on Smalltalk, with a dash of Traits thrown
in to support multiple inheritance in a predictable, controllable fashion. The
result is an unmatched level of power and control over your object types and
their instances.

But we digress....

##### Line 5

```javascript
});
```

Close method body, close `defineMethod` parameter list, end statement.

Done.

With our review of the stub implementation complete our next task is to create a
real one.

#### tagCompile v2

In the version of our `tagCompile` method below we've replaced our stub's
`callNextMethod()` logic with a full implementation.

_Note that there's no constraint on what the tagCompile method does, only that
it return whatever element(s) form the replacement content._

**Edit your version of `APP.hello.now.js` to include this implementation:**

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {
    var elem;

    //  Get the initiating element.
    if (!TP.isElement(elem = aRequest.at('node'))) {
        return;
    }

    //  Set its content to the date.
    TP.nodeSetContent(elem, (new Date()).toString());

    //  Return the element.
    return elem;
});
```
<div width="100%" align="center">public/src/tags/APP.hello.now.js</div><br/>

Let's look at this chunk by chunk.

##### Get the initiating element

The first step is to access the node in the document representing our tag.
The request parameter's `at` method can give us that by requesting the `node`
property. We verify we get a valid element from the request using the
`TP.isElement()` primitive:

```javascript
// Get the initiating element.
if (!TP.isElement(elem = aRequest.at('node'))) {
    return;
}
```

##### Set the content of the element

Next we set the content of the element to be the String representation of a new
Date:

```javascript
// Set its content to the date.
TP.nodeSetContent(elem, (new Date()).toString());
```

##### Return the element to be rendered.

Finally, we return the node (typically an Element or DocumentFragment) to be
rendered in place of the original node. In this case we return the original
element since we don't want a true replacement, we just want to leave the prior
element in place with its new content.

```javascript
//  Return the element.
return elem;
```

**Save these changes and our screen should now display:**

<img alt="hello:now implementation" src="./images/hello_now_1.png"/>

<div width="100%" align="center">&lt;hello:now/&gt;</div><br/>

Success!

#### Recap

Using the `tibet type` command (with a `--dna compiledtag` option) we've created
a new tag that renders based on a JavaScript method on the tag type, the
`tagCompile` method.

Our current implementation simply outputs the current `Date.now()` value but
complex logic is easy to support using this approach.

Let's test!!! This time however, let's just test our new tag...

**Change to your testing terminal and enter `tibet test APP.hello.now`:**

```bash
$ tibet test APP.hello.now
# Loading TIBET via PhantomJS 2.1.1 at July 15, 2017 at 16:44:18 MDT
# TIBET loaded in 4066 ms. Starting execution.
# Running Type tests for APP.hello.now
# TIBET starting test run
# 1 suite(s) found
1..1
#
# tibet test APP.hello.now.Type --suite='APP.hello:now suite'
ok - Is a TP.core.CompiledTag tag.
# pass: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# PASS: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
# Running Inst tests for APP.hello.now
# TIBET starting test run
0..0
# PASS: 0 pass, 0 fail, 0 error, 0 skip, 0 todo.
# Running Local tests for APP.hello.now
# TIBET starting test run
0..0
# PASS: 0 pass, 0 fail, 0 error, 0 skip, 0 todo.

# Finished in 4270 ms w/TSH exec time of 204 ms.
```

Wow. That worked?! We just tested a specific type. But how?

Like virtually all of TIBET, TIBET's test harness isn't page-based...it's
object-based. In TIBET all tests are associated with an object. The tests TIBET
generates when we create a new type are associated with that type. When we run
`tibet test {typename}` TIBET loads that type and, using reflection, runs any
Type, Inst, or local tests it finds. By associating tests with objects you can
keep your testing focused, improve cycle times, and support new forms of
code coverage analysis and tree shaking.

Let's move on.

With both templated and compiled tags under our belt it's time to look at
styling our tags so they match our visual expectations.

## Tag Styling

<img alt="Tag Styling" src="./images/tag_style.jpg" height="25%" width="25%"/>

---

So far we've been focusing on the structural side of our tags, in particular
what markup they produce when they render. The other half of the visual
equation for web content is how our templated or compiled markup is styled via
CSS.

#### TIBET CSS

As you may imagine TIBET has some default style sheets which are attached to
our application's screen framing. The specific set of style sheets vary by
which portion of TIBET's framing is being styled. One set of sheets styles the
startup and login screens, another set styles your application home page to
provide a set of minimal styles.

Library style sheets for your application are in the `TIBET-INF/boot/styles`
directory and are linked from the default `xhtml` pages found in
`TIBET-INF/boot/xhtml`. As mentioned earlier however, you rarely need to edit
either the default page templates or these style sheets. TIBET gives you a
simpler way to alter your application's look and feel.

#### Application CSS

A simple `app.css` sheet contained in your project's `styles` subdirectory is
automatically included as the last stylesheet in each default `xhtml` page so
you can use rules in that style sheet to override the look of any screen
elements you desire.

**Open your application style sheet `public/styles/app.css` in your editor:**

```css
/*
 * @overview CSS for the hello application.
 */

@import url(../TIBET-INF/boot/styles/tibet_intro.css);
```

The single `@import` line brings in a default sheet used to style the initial
home page content. You can remove that line once you start editing your page
content. For this tutorial we'll leave it in place, just know it's entirely
optional in your applications.

To see our application-level style sheet in action, let's update
`public/styles/app.css` to include a rule to create a margin that will move our
content off the window edge.

**Edit `public/styles/app.css` to include a rule for `body` elements similar to:**

```css
/*
 * @overview CSS for the hello application.
 */

@import url(../TIBET-INF/boot/styles/tibet_intro.css);

body {
    margin: 50px;
}
```
<div width="100%" align="center">public/styles/app.css</div><br/>

**Save this change and you should see the content shift noticeably:**

<img alt="body margins" src="./images/hello_margin.png"/>

<div width="100%" align="center">app.css body margin</div><br/>


If we want to center our `hello:world` tag's `<h1/>` we can do that as well.

**Add a rule for centering `h1` element text content ala:**

```css
@import url(../TIBET-INF/boot/styles/tibet_intro.css);

body {
    margin: 50px;
}

h1 {
    text-align: center;
}
```
<div width="100%" align="center">css/app.css</div><br/>

**Saving this change should cause the hello:world `h1` text to center:**

<img alt="text alignment" src="./images/hello_centered.png"/>

As with our changes to template text earlier, changes to style sheet content are
immediately reflected without page reloads when running the TDS.

#### Tag CSS

For larger applications keeping all the rules in one file isn't
considered best practice.

A better approach would be to keep common rules in `app.css` but factor
tag-specific styling into separate files for easy maintenance, rolling them all
up for production.

As it turns out, when you use the `tibet tag` command TIBET automatically
creates a style sheet to go with each tag. So far we've created two new tags
so TIBET has created two style sheets for us, `APP.hello.world.css` and
`APP.hello.now.css`.

#### Default CSS

Let's take a look at the default style sheet created for our `hello:world` tag:

**Open `public/src/tags/APP.hello.world.css` in your favorite editor:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);
@namespace hello url(urn:tibet:hello);

/**
 * If your template/compile process transforms <hello:app/> tags
 * from namespaced XML into XHTML with a tibet:tag attribute so they render in
 * the page similar to <div tibet:tag="hello:app"/> place your
 * style in rules with the following root form:
 */
*[tibet|tag="hello:world"] {
    /* style here for xhtml converted tags */
}

/**
 * If you don't transform from XML form (tags in the page remain in their
 * <hello:app/> form) comment out the prior block and use rules
 * with the following root form:
 */
hello|world {
}
```
<div width="100%" align="center">public/src/tags/APP.hello.world.css</div><br/>

If you haven't used CSS with XML this may look a little foreign so let's step
through it, ignoring comment lines for purposes of line numbering here.

##### Lines 1-2

```css
@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);
@namespace hello url(urn:tibet:hello);
```

The first two lines of code declare the `tibet` and `hello` namespaces that are
referenced in the rules that apply to our tag, one in the tag name and one in an
attribute.

##### Lines 3-4

```css
*[tibet|tag="hello:world"] {
}
```

If your tag replaces XML with a native XHTML element you can use this form,
which relies on the `tibet:tag` attribute. Note however, any `:` in an
attribute name must be replaced with a vertical bar `|` when styling XML in CSS
hence the `tibet|tag` value in the selector.

##### Lines 5-6

```css
hello|world {
}
```

If your custom tag doesn't convert from its original XML form but instead is
going to be styled as XML you'll rely on rules of this form. Again, because `:`
is special in CSS when you deal with XML namespaces you have to replace the `:`
with a vertical bar `|`.

#### Simplified CSS

Since your tag will either convert from XML to XHTML or not you can simplify the
CSS in your tag style sheet based on either XML or native element conversion.

Since our `hello:world` tag becomes an XHTML `h1` we can simplify quite a bit.

**Edit your `public/src/tags/APP.hello.world.css` file to contain this text:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);

*[tibet|tag="hello:world"] {
    /* style here for xhtml converted tags */
}
```

Most tags can use the prior form. Tags that stay in their XML form would use:

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace hello url(urn:tibet:hello);

hello|world {
}
```

#### Auto-Attaching

Any time a tag is found in a visual DOM TIBET checks with the tag type to make
sure required resources such as CSS are found. If any are missing they're
auto-attached.

To see auto-attachment in action let's refactor our `app.css` rule for `<h1/>`
tags and instead make use of our `<hello:world/>` tag sheet.

**Remove the `h1` rule from `public/styles/app.css` so it has just our `body`
rule:**

```css
body {
    margin: 50px;
}
```
<div width="100%" align="center">css/app.css</div><br/>

**Add a `color` declaration to `public/src/tags/APP.hello.world.css` ala:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);

*[tibet|tag="hello:world"] {
    color: green;
}
```
<div width="100%" align="center">public/src/tags/APP.hello.world.css</div><br/>

**Save this set of changes and our UI should now appear as:**

<img alt="hello:world style sheet" src="./images/hello_green.png"/>

#### Recap

We've worked iteratively, top-down, from the markup in, to create custom tags,
define their markup structure, and define how they should style that markup.

With the "look" in place, the next step is to add behavior ("feel") to our tag.

## Tag Behavior

<img alt="Tag Behavior" src="./images/behavior.jpg" height="30%" width="30%"/>

---

When we think of behavior in JavaScript terms we're typically thinking about how
an object responds to events. Event-driven development is central to web
development, particularly client-side web development.

A key feature of TIBET is its 'Signaling System', a set of components which
unify how events work across browsers while also supporting non-native 'events'.
In TIBET you work with Signal instances for DOM events, Exceptions, state
changes, etc.

For this tutorial our goal is to add reusable behavior to our `hello:now`
tag so it will update its date/time display any time we activate (click) it. We
do that via signal handling.

#### defineHandler

To define a signal handler we use the `defineHandler` method, a variant of
`defineMethod` specific to signal handlers. As with `defineMethod` the first
parameter is the handler description and the second parameter is the handler
body (function).

Because we want to add behavior to `hello:now` tags we will define our event
handler in the JavaScript source file specific to that tag. This is just one
more way TIBET helps to organize and modularize your code.

**Edit `public/src/tags/APP.hello.now.js` and add the following handler:**

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    alert('UIActivate');
});
```
<div width="100%" align="center">public/src/tags/APP.hello.now.js</div><br/>

In the code above we define a signal handler for `UIActivate`
signals on _instances_ of `hello:now` tags (thanks to the `Inst` qualifier).
_Recall that type methods in TIBET use `Type`, instance methods use `Inst`, and
'local' methods use no qualifier_.

If you're wondering what `UIActivate` is, it's a TIBET signal which generalizes
`click` and `keyup` and is one of a number of 'UI Signals' TIBET provides to
enhance accessibility and testability across browsers and input devices.

Notice that _we don't need to set up or tear down observations or do any other
boilerplate coding. All `hello:now` tags will automatically respond to
`UIActivate` simply by virtue of our defining a handler for that signal in
our tag implementation_.

**Save your changes, then click on the text of the `hello:now` tag in your UI:**


<img alt="UIActivate" src="./images/hello_now_uiactivate.png"/>

<div width="100%" align="center">hello:now UIActivate stub</div><br/>

With this simple action we've confirmed our event handler is operational.

##### Signal Data

We still need to make our tag update its content in response to activation. We
do that by leveraging data in the `Signal` instance provided to the signal
handler.

**Edit `public/src/tags/APP.hello.now.js` again, updating the handler to match:**

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    var target,
        tag;

    target = aSignal.getTarget();
    tag = TP.wrap(target);

    tag.set('value', new Date().toString());
});
```
<div width="100%" align="center">public/src/tags/APP.hello.now.js</div><br/>

In the code above we access the signal's target via `getTarget`. This is the
object that received the initial event, much as we'd expect from a normal DOM
event handler.

The next line wraps that low-level element in the best-fit TIBET type, in
this case an instance of our `APP.hello.now` type, granting access to the
tag's instance methods.

The final line leverages TIBET's 'getter/setter' syntax via `set()`, ultimately
triggering a call to `setValue` on our tag. Note that this method relies on
polymorphism in that setting the `value` of different tag types may cause
different behavior. For an input field, this would set its `.value`, property
but because our target here is an inline, non-form element, setValue instead
sets its content (innerHTML in this case).

**Save the new handler definition and then click on the date generated by the
`hello:now` tag.**

The `hello:now` tag should display the current time each time we click. It's
that easy.

#### Recap

In this final section we used the `defineHandler` method to add a signal handler
to our `hello:now` tag. Our new signal handler updates the tag's time display
whenever it receives a `UIActivate` signal, expanding the value of our
reusable component.

As with our previous efforts we didn't have to reload the page to activate this
behavior, we simply edited the source file and saved our changes and TIBET did
the rest.

Of special interest is that clicking on a previously rendered tag "just worked".
There was no need to set up/tear down listeners or do other boilerplate coding
for events.


## Summary

<img alt="Summary" src="./images/summary.jpg" height="25%" width="25%"/>

---

This quickstart guide has focused on a central aspect of TIBET development,
namely creating, refining, and combining custom tags to create reusable
application logic.

First we created a project using `tibet clone` and `tibet init`. Then we
started the optional TIBET Data Server (TDS) using `tibet start` to support
development.

With our project in place we altered our application tag template, first to
output 'Hello World!', then to make use of a custom `hello:world` tag for that
purpose.

We adjusted the style of our custom elements without having to worry about
attaching style or link elements to our page, and we were able to edit our style
and see it reflected instantly.

Next we added a new custom `hello:now` tag to output the current date and
time and added behavior to our `hello:now` tag to update its display on
activation (click).

Throughout our development process we were able to run tests, both across our
entire application, and specifically for one type...helping to introduce a more
test-backed development cycle.

**And we worked through this entire guide with no compile or reload delays.**

There's a _lot_ more to TIBET but hopefully this gives you a sense of some of
the primary ways TIBET development differs from working with a typical
Javascript framework:

- a heavy emphasis on developing reusable components in markup,
- leverage of core web standards for all aspects of authoring,
- a strong focus on testing everything from units to UI,
- a dramatic reduction in boilerplate code, and
- elimination of compiler and reload delays.

We invite you to visit the <a href="https://github.com/TechnicalPursuit/TIBET/wiki"
target="_blank">TIBET Wiki</a> for additional documentation and tutorials.

---

<img alt="The Pup" src="./images/thepup.jpg" height="15%" width="15%"/>

For information on TIBET-related services please visit <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.

