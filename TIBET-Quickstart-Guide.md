# Introduction

First, thank you for your decision to spend a bit of time trying TIBET!

<img alt="Great Idea" src="./images/solutions.png"/>

Over the next few minutes we'll create a full-stack Hello World application
using custom tags, signaling, and data binding to introduce some of the key
features of TIBET.

##### Before we start coding we'll walk through:

- Installing TIBET if you haven't already done so.
- Using the `tibet clone` and `tibet init` commands to create a new project.
- Using the `tibet start` command to start the optional development server.
- Launching our new application to confirm project creation was a success.

##### To get familiar with TIBET's tag-centric development we'll then:

- Edit our application's main tag to change the initial screen content.
- Refactor our updated app tag content into a reusable custom tag.
- Style our custom tag leveraging TIBET's automatic style inclusion.
- Create a dynamic tag to demonstrate logic-driven tag rendering.
- Add runtime behavior to our custom tag by leveraging TIBET signals.

##### Finally, we'll introduce a few easy ways to integrate data by:

- Fetching JSON data via AJAX using markup instead of JavaScript.
- Embedding XML data directly in page markup without JavaScript.
- Binding JSON and XML data to UI controls without using JavaScript.
- Triggering automatic UI updates based on MVC change notification.

By the end of this guide you should have a basic sense of what makes TIBET
truly compelling as a web application platform: zero-reload tag-driven
development.

---

# First Steps

<img alt="First Steps" src="./images/first_steps.png"/>

---

### Installation

You can install TIBET via either `npm` or `git` depending on your needs. The
easiest approach is to use `npm` which is what we recommend here:

```bash
$ npm install -g tibet
```

If you're installing via `git` or you don't yet have Node.js installed see the
full installation instructions in <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET#installation">the TIBET
README</a>, then return here when the installation is complete.

### tibet quickstart

Once TIBET is installed the `tibet` command gives us access to a wide
range of tools to streamline development. We'll start with the `quickstart`
command.

The `tibet quickstart` command outputs version-specific instructions on how
to clone, initialize, and start our first TIBET application.

```bash
$ tibet quickstart

Welcome to TIBET! This quickstart content is intended to get you up and
running with a minimum of overhead so we'll be working with a limited set
of commands and using their default options. Once you're done, check out
the development wiki at https://github.com/TechnicalPursuit/TIBET/wiki to
dive deeper into TIBET.

CREATE A NEW PROJECT

The 'tibet clone' command is your first step in creating a TIBET project.

Before using clone navigate to a directory to hold your new project
content and select a name for your new project. The name will be used as
a directory name so it should be a valid directory name on your platform.

Type 'tibet clone {appname}', replacing {appname} with your project name:

    $ tibet clone test
    TIBET dna 'default' cloned to test as app 'test'.

INITIALIZE THE PROJECT

With your new project in place you need to initialize it to install any
code dependencies specific to the template you cloned (we used the default
here). Navigate to your project and then type 'tibet init' to initialize:

    $ cd test
    $ tibet init
    Initializing new default project...
    installing project dependencies via `npm install`.
    Project initialized successfully.

START THE DEMO SERVER

The 'default' template used by clone includes a simple Node.js-based HTTP
server we call the TIBET Data Server or TDS. By default the TDS will use port
1407 so assuming that port isn't busy on your system you can start the server
using 'tibet start' without any parameters:

    $ tibet start
    Starting server at http://0.0.0.0:1407/index.html

Congratulations! Your new TIBET project is running. Open the web address
for your project in an HTML5 browser and you should see text directing you
on how to take the next step in your TIBET journey.

For more info visit http://github.com/TechnicalPursuit/TIBET/wiki.
```

We're going to follow `quickstart`'s steps to get our first project started.

---

# Project Framing

<img alt="Project Framing" src="./images/framing.png" height="128"
width="128"/>

---

### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. The simple form is
`tibet clone <appname>`.

**For this guide our appname will be `hello`.**

Before issuing the `tibet clone` command we need to move to a directory where
the creation of the new project directory will take place. In the example below
we're moving to a tmp directory under our current user's home directory:

```bash
$ cd ~/tmp
```

**Create the sample project using** `tibet clone hello`:

```bash
$ tibet clone hello
TIBET dna 'default' cloned to hello as app 'hello'.
```

Based on our input TIBET clones the dna template named 'default' and creates
a new `hello` directory containing the files for our project.

### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's `package.json` file are loaded and ready.

Initialization times can vary widely depending on the project dna, network
speed, etc. so be patient while `npm` does its work.

**Initialize the new project via** `tibet init`:

```bash
$ cd hello
$ tibet init
Initializing new default project...
installing project dependencies via 'npm install', be patient.
Project initialized successfully.
```

_NOTE: if you installed via `git` use `tibet init --link` instead._


**Once the project has initialized we've got a runnable TIBET application.**

We have two options at this point. We can load the application's `index.html`
file from the file system or load it via an HTTP server. We'll do the latter for
now.

### tibet start

The 'default' dna template includes support for the TIBET Development
Server or TDS. The TDS is a Node.js server that makes it easy to create
full-stack TIBET applications.

_NOTE: TIBET does not require you to run the TDS_. TIBET is server-agnostic. You
can use TIBET with any HTTP-accessible server, the file system, or
via Electron if you desire.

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

hello 0.1.0 (development) running on TIBET v5.0.0-dev.7 at http://127.0.0.1:1407
```

By default the TDS uses port 1407 so we normally see output to that effect.
(You can use `tibet start --tds.port <port>` to change the port number).

The final step is to load our project's `index.html` from a modern HTML5
browser such as a recent verion of Chrome, Firefox, or IE11.

# Project Launch

<img alt="Supported Browsers" src="./images/browsers.png" height="128"
width="128"/>

---

TIBET is unique in that it literally "boots" into your browser, loading and
parsing your application code once, regardless of how many times you redraw your
UI.

The TIBET Loader is responsible for loading the TIBET library and your
application code, which it does in two phases. First the TIBET library loads,
then your application code.

Using a two-phase approach lets TIBET load common library code while users are
on a login screen for example, then load application code only if the user
successfully authenticates. The result is dramatically improved perceived
startup times.

### Booting 'hello'

Let's boot our new `hello` application and see the loader in action.

**Load the url `http://127.0.0.1:1407` in a supported browser.**

You should see TIBET begin its startup sequence. By default TIBET shows you a
boot screen including a progress bar. You can alter this UI to fit your needs.

---
<img alt="Project Startup" src="./images/hello_launch.png"/>
---
<div width="100%" align="center">TIBET Launch</div><br/>

During the launch sequence, which ranges from 1-2 seconds for production
packages to roughly 10 seconds for a full-source development IDE launch, you'll
see TIBET loading each phase (library and application code) and initializing the
application and tools.

### Boot Complete

Once the application has booted successfully you should see the application's
default home page content rendered in the window:

---
<img alt="Project Home Page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">TIBET Home Page</div><br/>

#### Congratulations! You're running your first TIBET application!

Let's take a moment and review our steps so far. Here's what we did:

```bash
$ tibet clone hello
$ cd hello
$ tibet init
$ tibet start
```

Three simple `tibet` commands and we've got a running application, one
with a simple Node.js server and TIBET's client-side framework loaded.

Next we'll start modifying our application to create our Hello World! demo.

---

# <s>Turtles</s> Tags All The Way Down

&lt;turtle/&gt;<br/>
&lt;turtle/&gt;<br/>
&lt;turtle/&gt;<br/>
...

---

We often say TIBET is "tags all the way down". We're not kidding. From the
moment our application starts we're running a system whose focus
is processing tags.

Tags and their associated types provide a consistent, reusable, structured way
to assemble applications and to reuse their components across projects.

_For maximum power and toolability TIBET is a strict XHTML5 framework, one that
requires XHTML syntax. When we say tag we mean XML/XHTML tag._

### Pages vs Tags

Default TIBET applications render `TIBET-INF/boot/xhtml/home.xhtml` as their
initial screen. The content of that file centers on a single tag specific to
our application:

```
<body>
<hello:app xmlns:hello="urn:app:hello"/>
</body>
```
<div width="100%" align="center">home.xhtml</div><br/>

One implication of TIBET organizing an application around an "app tag"
is that all TIBET applications are composable. We can take our `<hello:app/>`
tag and use it anywhere, not just as a standalone application but as a
reusable component.

The other implication is that we don't alter TIBET applications by editing
"pages", we alter them by editing tags, starting with the application tag and
working down through any nested component tags that ultimately define the
application's interface and behavior.

### Where The Tags Are

When we cloned the 'default' dna during the first step in creating our project
TIBET processed our dna template files and created a default application tag.
The resulting file(s) are found in our application's tag directory, `src/tags`.

**A listing of our project's `src/tags` directory shows the following:**

```
$ ls -C1 src/tags
...
APP.hello.app.js
APP.hello.app.xhtml
...
```
<div width="100%" align="center">src/tags</div><br/>

There's our application tag type and an associated xhtml template. If we were
to open that xhtml file in an editor we'd see the content currently visible in
our home page.

Our first foray into TIBET development will be to alter that content.

# Tag Authoring

<img alt="Tag Authoring" src="./images/authoring.png"/>

---

### The "App Tag"

When our application starts TIBET processes the content of our home page and
transforms our `hello:app` tag to produce what we see as home page content.

By default TIBET creates a template-driven
application tag so for our `hello:app` tag we see the content of
`src/tags/APP.hello.app.xhtml`.

**Using your favorite editor change the content of `APP.hello.app.xhtml` to:**

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

There's our single line of code...or XHTML actually...to create Hello World!

**Save your changes and TIBET will automatically re-render the tag.**

---
<img alt="Hello World" src="./images/hello_world.png"/>
---
<div width="100%" align="center">Hello World!</div><br/>

Our Hello World! application is complete and we didn't even have to reload.

### Live Sourcing

<img alt="F5 reload" src="./images/reload.jpg" height="30%" width="30%"/>


One of the powerful features of TIBET is the focus on eliminating reload
cycles.

**With TIBET you can edit source code, template files,
and style sheet content and TIBET will instantly integrate your changes
_without reloading the page_.**

TIBET's "live sourcing" is a powerful improvement on live reload in that TIBET
never truly reloads the page, potentially flushing valuable context, data, etc.
Instead TIBET patches your source code, templates, and style changes in-situ.

But how did TIBET know to load and render that particular file? The answer lies
in the key TIBET difference behind every tag...the tag's type.

### The "App Tag", Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from other
tag-based systems is that in TIBET all tags, even built-in tags, have types
associated with them.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for an associated type to determine how to proceed.

As a convention-driven system TIBET uses strict naming conventions to map tags
to types. For `<hello:app/>` convention dictates a type name of `APP.hello.app`.

_All application-specific resources use a root JavaScript namespace of `APP` in
TIBET. Library resources are rooted on the `TP` namespace._

By default all tags are found in the `src/tags` directory and in the case of our
`hello:app` tag the associated type source code is found in `APP.hello.app.js`:

```javascript
/**
 * @type {APP.hello.app}
 * @synopsis The root application tag for the application. This type's template
 *     is responsible for the content you see while its methods are responsible
 *     for handling events which reach the application controller (this type).
 */

TP.core.TemplatedTag.defineSubtype('APP.hello:app');
```
<div width="100%" align="center">src/tags/APP.hello.app.js</div><br/>

The single line of code here makes use of TIBET's `defineSubtype` method,
creating our tag as a subtype of `TP.core.TemplatedTag`. As you may guess,
the "Templated" in that name is why `hello:app` renders via a template.

Naming conventions in TIBET dictate that unless we map the template file to
another location the template content should be found in `APP.hello.app.xhtml`
so editing that file automatically results in new content being rendered.

### Recap

With a minimum of effort we've created a simple full-stack application and
updated it to display Hello World! by editing markup, not code.

We could stop here, but instead we'll move on to refactoring our Hello World!
content into a reusable component. After all, TIBET was built not only to build
applications, but to help you build reusable component libraries you can share
across enterprise projects.

# Tag Refactoring

<img alt="Components" src="./images/components.jpg" height="128" width="128"/>

---

Now that we've seen both a tag template and a tag type let's refactor our
Hello World! `<h1/>` into a reusable component, one we can add to our corporate
tag library.

### hello:world

We're going to create a new custom tag, a `<hello:world/>` tag, which will
render 'Hello World!' anywhere we use it, then leverage that from our app tag.

**Create a new templated tag using the `tibet tag` command:**

``` bash
$ tibet tag hello:world
```

Running this command within our project will create a new tag type and
associated template file and ensure they'll load when TIBET launches our
application.

To get our new tag to render the desired content we want to edit the
newly-created template file `src/tags/APP.hello.world.xhtml` to contain our
target text.

**Edit the new tag's template file `APP.hello.world.xhtml` to contain:**

```
<h1 tibet:tag="hello:world">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.world.xhtml</div><br/>

Note this is almost identical to our earlier edits for the `hello:app` tag
but we've now set `tibet:tag` to point to our new `hello:world` tag type.

### hello:app

Once we have our `<hello:world/>` tag ready we can edit our `<hello:app/>`
template file `src/tags/APP.hello.app.xhtml` and tell it to render our new
custom tag.

In the example below we use more than one, just for fun :).

_NOTE: to work around a Github markdown rendering issue `html:div` is shown here.
Just use `div` in your template content._

**Edit the app tag template `APP.hello.app.xhtml` to use our new tag:**

```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:world/>
    <hello:world/>
    <hello:world/>
    <hello:world/>
</html:div>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

**Save your changes and you should again see Hello World!...a lot :).**

---
<img alt="hello:world tags" src="./images/hello_alot.png"/>
---
<div width="100%" align="center">Hello World!!!!!</div><br/>

### Recap

With these changes we've successfully factored some functionality out of our
top-level app tag and put it into a reusable component tag. Imagine doing this
with a common application header, a common footer, navigation, menus, etc. and
you start to glimpse the real power of TIBET's tag system in modularizing the
development process.

# Compiled Tags

<img alt="Precision" src="./images/precision.png" height="20%" width="20%"/>

When you need more precision in rendering your tags than you can get with
templating TIBET offers another approach, what we refer to as "compiled tags".

### hello:now

To create a simple example let's build another custom tag, this time one that
outputs the current date/time when it renders. We'll call this tag
`<hello:now/>`.

_We could do this task using handlebars-style substitution syntax in a templated
tag but for purposes of this demo we'll create a compiled tag instead._

**Create a compiled tag by adding `--compiled` to the `tibet tag` command:**

```bash
$ tibet tag --compiled hello:now
```

In response to this command TIBET will automatically generate a tag type and
ensure it loads with our application, but no template file will be created.

To keep things simple let's add our new tag to the `<hello:app/>` template so we
get both `<hello:world/>` and `<hello:now/>` output in our home page.

**Edit the `APP.hello.app.xhtml` template to include the new tag:**

```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:now/>
</html:div>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

_NOTE: As earlier, `html:div` is shown here. Just use `div` in your template
content._

**Save your template with the new `hello:now` tag and you should see:**

---
<img alt="hello:now first try" src="./images/hello_now_0.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt; version 0</div><br/>

What just happened?

We created a new compiled tag, added it to our app tag template, and _without
doing any other work_ we get a link identifying the tag location in our UI.

We didn't reload the page, but somehow our new tag showed up. How?

**When using the TDS, TIBET automatically loads tags created via `tibet tag`.**

The TDS and TIBET Loader combination allows TIBET to determine if there are
new project assets that haven't been loaded. Based on our configuration settings
if new tags are added TIBET can automatically make them available for use
without reloading.

Back to iterating on our `hello:now` tag implementation.

**Click that `<hello:now/>` link**.

<img alt="hello:now link alert" src="./images/hello_now_alert.png" height="70%"
width="70%"/>

By default compiled tags `alert()` us to update the tag's `tagCompile`
method, a simple way of letting us work iteratively from definition through
refinement.

As the link alert suggests, let's refine the `hello:now` tagCompile method next.

#### tagCompile

TIBET is a true framework in the sense that TIBET code calls you, not the other
way around. The `tagCompile` method is a perfect example.

When TIBET processes tags it invokes a number of methods on the types which
support those tags. The `tagCompile` method is perhaps the most commonly used of
those since it's the method responsible for providing rendered output.

We'll start our implementation by taking a look at the `tagCompile` stub
generated by `tibet tag` in the source file `src/tags/APP.hello.now.js`.

**Open the `src/tags/APP.hello.now.js` file implementing our `hello:now` type:**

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
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

Since this is our first look at TIBET code let's take it a line at a time:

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

TIBET methods are always defined using the `defineMethod` function. Where the
method ends up depends on the object messaged.

_Pre-rendering methods in TIBET tend to be type methods while post-rendering
methods such as event handlers tend to be instance methods._

In this case we want our `tagCompile` method to be a type method so we add
`.Type` to our tag name to signify that. If we want an instance method we add
`.Inst`. If we want a "local" method, a method unique to a single unique object,
we leave off any qualifier such as Type or Inst and invoke `defineMethod`
directly on the target object.

##### Line 3

```javascript
function(aRequest) {
```

Simple enough. With `defineMethod`'s second parameter we're providing the method
body, the function that will do the work of compiling the tag. Virtually all tag
processing methods take a single paramteter, a TIBET `Request` object.

##### Line 4

```javascript
return this.callNextMethod();
```

Now things get a little interesting.

TIBET is strongly Object-Oriented. As a result we often need to invoke the
supertype version of a method. In this case we're asking our stub to do just
that, to call "the next method" up the inheritance/lookup chain without
requiring hard-coded references.

Since we subtyped `TP.core.CompiledTag` that type will be checked for
`tagCompile` and the search will continue up through the type
hierarchy until an implementation is found.

_If you're used to C++, Java, or other JS libraries that statement should give
you pause._

Types don't usually inherit behavior and we're in a type method, not an instance
method, and yet inheritance works. That's another powerful feature of TIBET.

TIBET's OO infrastructure is modeled on Smalltalk, with a dash of Traits thrown
in to support multiple inheritance in a highly controllable fashion. The result
is an unmatched level of power and control over your object types and their
instances.

But we digress....

##### Line 5

```javascript
});
```

Close method body, close `defineMethod` parameter list, end statement.

Done.

Our next task is to create a real implementation.

#### tagCompile v2

In the version of our `tagCompile` method below we've replaced our stub's
`callNextMethod()` logic with a full implementation.

The code below follows a common pattern for compiled tags: get the original
element, create a replacement element, perform the replacement. On completion of
this sequence the original element has been replaced by whatever we provide as a
new element.

_Note that we can simply remove the original element, leave it in
place, or alter its attribute values. There's no constraint on what the
tagCompile method does, only that it return whatever element(s) form the
replacement content._

**Edit your version of `APP.hello.now.js` to include this implementation:**

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {
    var elem,
        newElem;

    // Get the initiating element.
    if (!TP.isElement(elem = aRequest.at('node'))) {
        return;
    }

    // Create the replacement element.
    newElem = TP.xhtmlnode(
        '<span tibet:tag="' + this.getCanonicalName() + '">' +
            new Date() +
        '</span>');

    // Perform the replacement...AND RETURN THE NEW ELEMENT.
    return TP.elementReplaceWith(elem, newElem);
});
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

Let's look at this chunk by chunk.

##### Get the initiating element

The first step is to access the node in the document representing our tag.
The request parameter's `at` method can give us that by requesting the `node`
property. We verify we get a valid element from the request using
`TP.isElement()`:

```javascript
// Get the initiating element.
if (!TP.isElement(elem = aRequest.at('node'))) {
    return;
}
```

##### Create the replacement element

Next we create an XHTML5 element to use as a replacement for the original. We
use the TIBET primitive `TP.xhtmlnode()` for this step and leverage the
receiver's `getCanonicalName()` method to fill in `tibet:tag` without
hard-coding type names.

```javascript
// Create the replacement element.
newElem = TP.xhtmlnode(
    '<span tibet:tag="' + this.getCanonicalName() + '">' +
    new Date() +
    '</span>');
```

_NOTE: If we create new elements without the `tibet:tag` attribute TIBET won't be able
to map to the proper tag type so we include this attribute in any tag templates
or `tagCompile` implementations we create._


##### Perform the replacement

The final step is to replace the old element with the new one. The TIBET
primitive `TP.elementReplaceWith()` is perfect for this job:

```javascript
// Perform the replacement...AND RETURN THE NEW ELEMENT.
return TP.elementReplaceWith(elem, newElem);
```

`TP.elementReplaceWith` takes the old element and new element, replacing the old
element with the new one and returning the resulting DOM-resident node so the
usage here is fairly canonical in `tagCompile` methods.

**Save these changes and our screen should now display:**

---
<img alt="hello:now implementation" src="./images/hello_now_1.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt;</div><br/>

Success!

### Recap

We've worked iteratively in this section to create, edit, and
refine the implementation of a new custom tag to display the date/time
via TIBET's compiled tag capability.

With both templated and compiled tags under our belt it's time to look at
styling our tags so they match our visual expectations.



# Tag Styling

<img alt="Tag Styling" src="./images/tag_style.jpg" height="25%" width="25%"/>

---

So far we've been focusing on the structural side of our tags, in particular
what markup they produce when they render. The other half of the visual
equation for web content is how it is styled via CSS.

### TIBET CSS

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

### Application CSS

A simple `app.css` sheet contained in your project's `styles` subdirectory is
automatically included as the last stylesheet in each default `xhtml` page so
you can use rules in that style sheet to override the look of any screen
elements you desire.

The default content of `app.css` is simple:

```css
/*
 * @overview CSS for the hello application.
 */

@import url(../TIBET-INF/boot/styles/tibet_intro.css);
```

The single @import line brings in a default sheet used only to style the initial
application content. You can remove that line once you start editing your page
content.

Since we've already changed our application content let's update our `app.css`,
to include a rule to create a margin that will move our content off the window
edge.

**Edit `styles/app.css` to include a rule for `body` elements similar to:**

```css
/*
 * @overview CSS for the hello application.
 */

@import url(../TIBET-INF/boot/styles/tibet_intro.css);

body {
    margin: 50px;
}
```
<div width="100%" align="center">styles/app.css</div><br/>

**Save this change and you should see the content shift noticeably:**

---
<img alt="body margins" src="./images/hello_margin.png"/>
---
<div width="100%" align="center">app.css body margin</div><br/>


If we want to center our `<h1/>` tag we can do that as well.

**Add a rule for centering h1 element text content ala:**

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

---
<img alt="text alignment" src="./images/hello_centered.png"/>
---

As with our changes to template text earlier, changes to style sheet content are
immediately reflected without page reloads when running the TDS.

### Tag CSS

For larger applications keeping all the rules in one file isn't
considered best practice.

A better approach would be to keep common rules in `app.css`, but factor
tag-specific styling into separate files for better maintenance, rolling them
up for production.

When you use the `tibet tag` command TIBET automatically creates a style sheet
to go with your new tag. So far we've created two new tags so TIBET has created
two style sheets for us, `APP.hello.world.css` and `APP.hello.now.css`.

#### Default CSS

Let's take a look at the default style sheet for our `hello:world` tag:

**Open `src/tags/APP.hello.world.css` in your favorite editor:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);
@namespace hello url(urn:tibet:hello);

/**
 * If you don't transform from XML form to tibet:tag form use this approach:
 */
hello|world {
    /* style here for xml formatted tags */
}

/**
 * If you transform tags from XML form to tibet:tag form use this approach:
 */
*[tibet|tag="hello:world"] {
    /* style here for xhtml converted tags */
}
```
<div width="100%" align="center">src/tags/APP.hello.world.css</div><br/>

If you haven't used CSS with XML this may look a little foreign so let's step
through it.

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
hello|world {
}
```

If your custom tag doesn't convert from its original XML form but instead is
going to be styled as XML you'll rely on rules of this form. Because `:` is
special in CSS when you deal with XML namespaces you have to replace the `:`
with a vertical bar `|`.

##### Lines 5-6

```css
*[tibet|tag="hello:world"] {
}
```

If your tag replaces XML with a native XHTML element you can use this form which
relies on the tibet:tag attribute. As we just mentioned however, the `:` must be
replaced with a vertical bar `|` hence the `tibet|tag` value.

#### Simplified CSS

Since your tag will either convert from XML to XHTML or not you can simply the
CSS in your tag style sheet based on either XML or native element conversion.

Since our `hello:world` tag becomes an `h1` we can simplify it quite a bit.

**Edit your `src/tags/APP.hello.world.css` file to contain this text:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);

*[tibet|tag="hello:world"] {
    /* style here for xhtml converted tags */
}
```

#### Auto-Attaching

Any time a tag is placed into a visual DOM TIBET checks with the type to make
sure any necessary resources such as CSS are also attached so these sheets will
automatically be added to pages that use our tags.

To see this in action let's refactor our `app.css` rule for `<h1/>` tags and
instead make use of our `<hello:world/>` tag sheet.

**Remove the `h1` rule from `styles/app.css` so it has just our `body` rule:**

```css
body {
    margin: 50px;
}
```
<div width="100%" align="center">css/app.css</div><br/>

**Add a `color` declaration to `src/tags/APP.hello.world.css` ala:**

```css
/**
 * @overview 'APP.hello.world' styles.
 */

@namespace tibet url(http://www.technicalpursuit.com/1999/tibet);

*[tibet|tag="hello:world"] {
    text-align: center;
    color: green;
}
```
<div width="100%" align="center">src/tags/APP.hello.world.css</div><br/>

**Save this set of changes and our UI should now appear as:**

---
<img alt="hello:world style sheet" src="./images/hello_green.png"/>
---

### Recap

At this point we've worked iteratively, top-down, from the markup in,
to create custom tags, define their markup structure, and define how they should
style that markup.

In essense we've been working in a prototyping fashion using technology
that can ship to production rather than remaining in some separate wireframing
application.

With the "look" in place, the next step is to add behavior to our custom tag.

# Tag Behavior

<img alt="Tag Behavior" src="./images/behavior.jpg" height="30%" width="30%"/>
---

When we think of behavior in JavaScript terms we're typically thinking about how
an object responds to events. Event-driven development is central to web
development, particularly client-side web development.

A key feature of TIBET is its "Signaling System", a set of components which
unify how events work across browsers while also supporting non-native "events".
In TIBET you work with Signal instances for DOM events, Exceptions, state
changes, etc.

For this tutorial our goal is to add reusable behavior to our `hello:now`
tag so it will update its date/time display any time we activate (click) it. We
do that via signal handling.

### defineHandler

To define a signal handler we use the `defineHandler` method, a variant of
`defineMethod` specific to signal handlers. As with `defineMethod` the first
parameter is the handler description and the second parameter is the handler
body (function).

Since signal notification occurs post-render we want an instance-level handler.
As we mentioned earlier when discussing `defineMethod`, we use
`Type` for type methods and `Inst` for instance methods so we want to message
`APP.hello.now.Inst`.

**Edit `src/tags/APP.hello.now.js` and add the following handler definition:**

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    alert('UIActivate');
});
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

In the code above we define a signal handler for notification of `UIActivate`
signals. TIBET's `UIActivate` signal is a generalization of "click" and one of a
number of "UI Signals" TIBET provides to enhance accessibility and testability.

**With this change `hello:now` instances will respond to `UIActivate` with an
`alert`.**

Notice that we don't need to set up or tear down observations or do any other
boilerplate coding. All `hello:now` tags will automatically respond to
`UIActivate` simply by virtue of our defining a handler for that signal specific
to our tag.

**Save your changes, then click on the text of the `hello:now` tag in your UI:**


---
<img alt="UIActivate" src="./images/hello_now_uiactivate.png"/>
---
<div width="100%" align="center">hello:now UIActivate stub</div><br/>



##### Signal Data

We still need to make our tag update its content in response to activation. We
do that by leveraging data in the `Signal` instance provided to the signal
handler.

**Edit `src/tags/APP.hello.now.js` again, updating the handler to match:**

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    var target,
        tag;

    target = aSignal.getTarget();
    tag = TP.wrap(target);

    tag.setContent(new Date().toString());
});
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

In the code above we first access the signal's target. This is the object that
received the initial event, much as we'd expect from a normal DOM event handler.

The next line "wraps" that low-level element in the best-fit TIBET type, in
this case an instance of our `APP.hello.now` type, granting access to the
tag's instance methods.

The final line leverages one of our tag's built-in methods, `setContent`, to set
the content of the element to the current date/time string.

**Save the new handler definition and then click on the `hello:now` text.**

Our `hello:now` tag should display the current time each time we click. It's
that easy.

### Recap

In addition to our earlier work to create reusable tags composed of markup and
style we've now included behavior in our tag definition.

With a few lines of code we've created a reusable widget that displays the
current date/time and updates that display any time we click.

Building reusable components in the form of markup is the core business value
TIBET offers, supporting what we call an "authoring pyramid" in which
a few highly-skilled JavaScript developers create components that can be
assembled into applications by a much larger pool of developers proficient with
XHTML and CSS.

We'll take a little deeper look at how the right set of tags can change the
nature of web application development next.

# Tag Categories

<img alt="Tag Categories" src="./images/tag_categories.png"/>
---

So far we've dealt with tags that have a visual representation, but TIBET also
has two other general categories of tag: action tags and info tags.

### Action Tags

An action tag is a tag whose primary function isn't to render but to run. The
HTML `script` tag is essentially an action tag...it runs, but doesn't render.

The TIBET Shell (TSH) relies extensively on TIBET action tags. A significant
number of the commands in TSH are, in fact, implemented as action tags. The fact
they're tags means they can be used interactively or integrated with the UI
interchangeably.

In page content the most common TIBET action tag is the `tibet:service` tag, a
tag whose purpose is to retrieve data and make it available in response to a
trigger.

#### tibet:service

To demonstrate, let's add a simple `tibet:service` tag to our application
template.

**Edit `src/tags/APP.hello.app.xhtml` to include the following tag content:**

```xml
<tibet:service id="tibetJSON"
    href="~/tibet.json"
    result="urn:tibet:tibetJSON"
    activateOn="AttachComplete"/>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

In the markup above we've added a `tibet:service` tag requesting that we load
the `tibet.json` file from our application root in response to an
`AttachComplete` signal and place the result in `urn:tibet:tibetJSON`.

Let's break that down attribute by attribute.

##### First, the `href`

TIBET uses what we call virtual paths for most URL references which allow us to
reference configurable locations rather than hardcoded paths for resources. Any
time you see a URL in TIBET starting with a `~` you're looking at a virtual
path. The solo '~' represents the application root or `http://127.0.0.1:1407/`
in our case.

##### Next the `result`

Our result value is a TIBET URN, a specific subtype of TIBET URI used to hold
objects via a unique identifier. You can think of a TIBET URN (or any TIBET URI
for that matter) as a form of value holder in Smalltalk terms.

##### Finally `activateOn`

This attribute refers to the trigger signal which will cause this service tag to
run. Here we ask it to run once the tag attachment cycle has completed,
essentially when the page content has fully processed.

**In short, we've used `tibet:service` to do an AJAX call from markup,
loading JSON and placing it in a value holder we can reference from anywhere in our
app.**

_The `tibet:service` tag has a lot of other capabilities, allowing you to define
the verb, headers, mime type, etc. all from markup. You can also parameterize
any of these values to create dynamic service invocations purely via markup._

### Info Tags

As its name implies, an info tag provides information or metadata to one or more
consumers. The HTML `meta` tag is an example of a native info tag.

In page content a common TIBET info tag is the `tibet:data` tag,
which provides a way to embed static reference data into a page.

#### tibet:data

The `tibet:data` tag allows us to create a reference to static data in markup.

##### XML Data

XML data can be either directly embedded or included via XInclude (a standard
TIBET supports natively). This can be useful if we have XML service endpoints
or static XML data files we wish to leverage as source data.

In the example below we've embedded raw XML, providing a URN reference which
allows consumers of the data to reference it by name.

**NOTE the `xmlns=""` to ensure proper namespacing of the embedded data.**

```xml
<tibet:data id="userXML" name="urn:tibet:userXML">
    <person xmlns="">
        <lastname>Champion</lastname>
        <firstname>TIBET</firstname>
    </person>
</tibet:data>
```

##### JSON Data

You can also embed raw JSON data in your page for use in data binding etc.

In the example below we've provided the same data as our previous XML example,
but in this case we've done it in JSON format.

**NOTE the `<![CDATA[ ... ]]>` block to ensure proper XHTML (XML) syntax.**

```xml
<tibet:data id="userJSON" name="urn:tibet:userJSON">
    <![CDATA[
    {"person": {"lastname": "Champion", "firstname": "TIBET"}}
    ]]>
</tibet:data>
```

### Recap

For most of this guide we've worked with tags as visual elements with markup,
style, and behavior and created our own custom tags with those features.

In this section we've introduced the TIBET concepts of action and info tags,
tags whose roles are primarily functional, not visual.

In particular we've outlined using an action tag and an info tag as two distinct
ways to get data into our pages without using any JavaScript code: by triggering
AJAX calls via the `tibet:service` tag or via direct embedding using a
`tibet:data` tag.

Our next task is to integrate data with our UI.

# Data Binding

<img alt="Tag Categories" src="./images/data_binding.jpg" height="25%" width="25%"/>
---

TIBET's data binding functionality is essentially syntactic sugar for observing
a data source for `ValueChange` signals and responding to those signals by
updating the UI.

TIBET integrates state tracking and change notification at its core. The
majority of objects and collections in TIBET are capable of signaling
`ValueChange` in response to state changes allowing virtually any object to
serve as a `Model` in MVC parlance.

Tags, or more accurately the element nodes managed by TIBET tags, provide the
`View` component and can observe one or more models for change should they
choose.

TIBET's binding syntax provides a markup-based syntax for expressing the
observations you'd like your views (tags) to make with respect to one or more
models (urls).

### JSON Binding

Earlier we added a `tibet:service` tag to our `hello:app` template so we'd fetch
our project's `tibet.json` file on startup. We can access that data by
referencing the URN instance identified by the name `urn:tibet:tibetJSON`.

To see data binding in action let's do a simple example.

**Edit `src/tags/APP.hello.app.xhtml` and add the following tags:**

```xml
<br/><br/>
<code>[[urn:tibet:tibetJSON#tibet($_ .% string)]]</code>
```

Note TIBET's doubled square bracket syntax defining the value of the
`code` tag.

Since TIBET supports handlebars-like substitutions in page content using the
defacto standard syntax of doubled braces `{{...}}` we define a bound value by
using doubled square-brackets `[[...]]` to distinguish content that will be
substituted once during injection from content that will refresh in
response to `ValueChange` observations.

Within the brackets we tell TIBET the resource we want is the content of the
TIBET URN `urn:tibet:tibetJSON` serving as our `tibet:service` tag result.

Finally we run the expression `$_ .% string`, TIBET syntax for a formatting
pipeline taking the current content (from $\_) and formatting it as a string.

**Save your changes our `tibet:service` AJAX result is displayed:**

---
<img alt="JSON Binding - tibet.json" src="./images/hello_tibetjson_bind.png"/>
---
<div width="100%" align="center">Bound JSON - tibet.json</div><br/>

We can also leverage the JSON Path standard to query for individual references:

**Add the following markup to slice out a specific JSON property:**

```xml
<br/><br/>
<span>[[urn:tibet:tibetJSON#json($.boot.profile)]]</span>
```

Adding the previous `span` to our page will cause the span to reflect the
current `tibet.json` value for `boot.profile`.

**Save these latest changes and the `boot.profile` value is also displayed:**

---
<img alt="JSON Binding - boot.profile" src="./images/hello_bootprofile.png"/>
---
<div width="100%" align="center">Bound JSON - boot.profile</div><br/>


### XML Binding

Binding your UI to XML data is just as easy, although because we're querying XML
content the query (path) syntax we use is `XPath`.

Let's add a bit of `tibet:data` to our application template next. In this
case we'll use a small chunk of XML data to define our current user.

**Add a `tibet:data` tag to `src/tags/APP.hello.app.xhtml` as our `model`:**

```xml
<tibet:data id="userXML" name="urn:tibet:userXML">
    <person xmlns="">
        <lastname>Champion</lastname>
        <firstname>TIBET</firstname>
    </person>
</tibet:data>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

With this block of markup we've embedded information about a hypothetical user
and created a uniquely identified value holder for that information:
`urn:tibet:userXML`.

Next we'll add a pair of input fields and spans to our app tag
template which display the first and last name from our userXML data.

**Add the following content to the app template, representing the `view`:**

```xml
<br/><br/>
<label for="firstname">First Name:</label>
<input type="text" id="firstname"
    value="[[urn:tibet:userXML#xpath1(/person/firstname/text())]]"/>
<br/>
<label for="lastname">Last Name:</label>
<input type="text" id="lastname"
    value="[[urn:tibet:userXML#xpath1(/person/lastname/text())]]"/>
<br/>
<br/>
<span>[[urn:tibet:userXML#xpath1(/person/firstname/text())]]</span>
<span>[[urn:tibet:userXML#xpath1(/person/lastname/text())]]</span>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

**Save our new view elements and we should see a screen similar to:**

---
<img alt="XML Binding" src="./images/hello_xml_bind.png"/>
---
<div width="100%" align="center">Bound XML</div><br/>

Since our `input` and `span` elements share the model represented by our URN,
entering a new value in either of the `input` fields will automatically update
the value in the URN. When that value changes the associated `span` element will
update.

**Enter a new value, `Chess`, for the Firstname field and hit `tab`:**

---
<img alt="XML Binding - input update" src="./images/hello_input_bind_update.png"/>
---
<div width="100%" align="center">Bound XML - input update</div><br/>

An important thing to understand is that we're not binding the `input` element
and the `span` to each other as some UI update machinery does. We're binding
them to a `model` represented by our URN. A model we can change independently.

We can examine the underlying URN content in a JavaScript console by entering:

```javascript
TP.uc('urn:tibet:userXML').getResource().then(
function(result) {
    console.log(TP.str(result));
});
```

This code snippet accesses our URL's resource and attaches a `then` clause to
the resulting `Promise` object which logs that content when the Promise
resolves.

**Open a JavaScript console (Chrome DevTools is best) and run that snippet:**

---
<img alt="URN inspection" src="./images/hello_xml_inspect.png"/>
---
<div width="100%" align="center">XML URN inspection</div><br/>

Our result shows the underlying XML content for our URN:

```xml
<person xmlns="">
    <lastname>Champion</lastname>
    <firstname>Chess</firstname>
</person>
```

We can change the value of the model and watch the UI update automatically
thanks to TIBET change notification and our UI bindings.

We can alter the content of our URN using a snippet similar to the prior one.

```javascript
TP.uc('urn:tibet:userXML').getResource().then(
function(result) {
    result.set('/person/firstname', 'TIBET');
});
```

**Run this new data update snippet in your console and watch the UI refresh:**

---
<img alt="URN inspection" src="./images/hello_xml_update.png"/>
---
<div width="100%" align="center">XML URN update</div><br/>

### Recap

In this final section we've outlined the basics of TIBET data binding.

In particular, We used data acquired via markup thanks to the `tibet:service`
and `tibet:data` tags to feed data to and from our view elements in an MVC
fashion.

We also accessed that data directly by name by leveraging the TIBET URN type's
ability to provide named value holders to any part of our application.

We'll wrap up with a quick review.

# Summary

<img alt="The Pup" src="./images/summary.jpg" height="25%" width="25%"/>
---

Again, thanks for taking the time to check out TIBET development.

This quickstart guide has focused on the central aspects of TIBET development,
namely creating custom tags, styling them, and adding behavior to their
associated types.

First we created a simple project using `tibet clone` and `tibet init`. Then we
started the optional TIBET Data Server (TDS) using `tibet start`.

With our project in place we altered our application tag template, first to
output 'Hello World!', then to make use of a custom `hello:world` tag for that
purpose.

Next we added a new custom `hello:now` tag to output the current date and
time, helping to demonstrate compiled vs. templated tag development. We then
defined a signal handler for our `hello:now` tag to update its display on
activation.

Our exploration continued with a discussion of TIBET action and info tags and
our use of those tags to provide data to our page without the need for
JavaScript coding.

Finally we bound data from those tag sources into our UI in a simple MVC pattern
driven by state change event observation by the view.

**We accomplished that in 15 lines of code, 30 lines of markup, and 0 Reloads.**


There's a _lot_ more to TIBET but hopefully this gives you a sense of some of
the primary ways TIBET development differs from working with a typical
Javascript library, namely a heavy emphasis on tags, object-oriented types, and
framework methods, coupled with a dramatic reduction in boilerplate code and
near-elimination of Reload.

# More...

To continue your exploration of TIBET check out our next tutorial:
<a target="blank_"
    href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Essentials">TIBET Essentials</a>.

Visit the <a href="https://github.com/TechnicalPursuit/TIBET/wiki"
target="_blank">TIBET Wiki</a> for additional developer documentation and
tutorials.

For information on TIBET-related services see <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.

<img alt="The Pup" src="./images/thepup.jpg" height="15%" width="15%"/>
---

