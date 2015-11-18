# Introduction

First, thank you for your decision to spend a bit of time trying TIBET!

Over the next few minutes we'll create a full-stack Hello World application
using custom tags, signaling, and data binding to introduce some of the key
features of TIBET.

Before we start coding we'll walk through:

- Installing TIBET if you haven't already done so.
- Using the `tibet clone` and `tibet init` commands to create a new project.
- Using the `tibet start` command to start the optional development server.
- Launching our new application to confirm project creation was a success.

To get familiar with TIBET's tag-centric development model we'll then:

- Edit our application's main tag to change the initial screen content.
- Refactor our updated app tag content into a reusable custom tag.
- Style our custom tag leveraging TIBET's automatic style inclusion.
- Create a dynamic tag to demonstrate logic-driven tag rendering.
- Add runtime behavior to our custom tag by leveraging TIBET signals.

Finally, we'll introduce a few easy ways to integrate data with our UI by:

- Fetching JSON data via AJAX using markup instead of JavaScript.
- Embedding XML data directly in page markup without JavaScript.
- Binding JSON and XML data to UI controls without using JavaScript.
- Triggering automatic UI updates based on MVC change notification.

By the end of this guide you should have a basic sense of what makes TIBET
truly compelling as a web development platform, namely the shift from focusing
on JavaScript to focusing on markup as the primary application authoring medium.

---

# First Steps

### Installation

You can install TIBET via either `npm` or `git` depending on your needs. The
easiest approach is to use `npm`:

``` bash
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

# Project 'hello'

### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. The simple form is
`tibet clone <appname>`.

For this guide our appname will be `hello`.

Before issuing the `tibet clone` command we need to move to a directory where
the creation of the new project directory will take place. In the example below
we're moving to a tmp directory under our current user's home directory:

```bash
$ cd ~/tmp
```

Create the sample project using `tibet clone hello`:

```bash
$ tibet clone hello
TIBET dna 'default' cloned to hello as app 'hello'.
```

Based on our input TIBET clones the dna template named 'default' and creates
a new `hello` directory containing the files for our project.

### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's `package.json` file are loaded and ready.

If you installed TIBET via `npm` you simply use `tibet init`, however if you
installed via `git` use `tibet init --link` below to initialize properly:

```bash
$ cd hello
$ tibet init
Initializing new default project...
installing project dependencies via 'npm install'.
Project initialized successfully.
```

Once you enter `tibet init` you should see output saying the project is
initializing and after a short time that the project has initialized
successfully. Initialization times can vary widely depending on the
project dna, network speed, etc. so be patient.

Once the project has initialized we've got a runnable TIBET application.

We have two options at this point. We can load the application's `index.html`
file from the file system or load it via an HTTP server. We'll do the latter for
now.

### tibet start

The 'default' dna template includes support for the TIBET Development
Server or TDS. The TDS is a Node.js server that makes it easy to create
full-stack TIBET applications.

While we'll be using the TDS to expedite our introduction here note that _TIBET
does not require you to run the TDS_. You can use TIBET with any HTTP-accessible
server or directly from the file system if you desire.

To start the TDS use `tibet start`:
```
$ tibet start
...
...
hello 0.1.0 (development) running on TIBET v5.0.0-dev.7 at http://0.0.0.0:1407
```

By default the TDS uses port 1407 so we normally see output to that effect.
(You can use `tibet start --tds.port <port>` to change the port number).

### Booting 'hello'

The final step is to load our project's `index.html` from a modern HTML5
browser such as a recent verion of Chrome, Firefox, or IE11.

Enter the url `http://127.0.0.1:1407` in a supported browser and hit return.

You should see TIBET begin its startup sequence. TIBET is designed to load once
per application so you'll only see this screen once during application startup.

---
<img alt="TIBET import screen" src="./images/hello_import.png"/>
---
<div width="100%" align="center">TIBET Launch</div><br/>

Don't worry if you don't care for this display, it's easy to remove or
reconfigure as application requirements dictate. During development we find
it useful since it gives us immediate feedback on load progress, or lack
thereof.

### Boot Complete

Once the application has booted successfully you should see the application's
default home page content rendered in the window:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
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

Next we'll start modifying our application to create our Hello World demo.

---

# Tags All The Way Down

We often say TIBET is "tags all the way down". We're not kidding. From the
moment our application starts we're running a system whose focus
is processing tags.

Tags and their associated types provide a consistent, reusable, structured way
to assemble applications and to reuse their components across projects.

For maximum power and toolability TIBET is a strict XHTML5 framework, one that
requires XHTML syntax so when we say tag we mean XML/XHTML tag.

### Pages vs Tags

Without getting too bogged down in detail we should mention that TIBET dna
contains "framing" optimized for single-page applications. As a result we don't
normally edit the project's index.html file or what we'd think of as the
application's home page.

Default TIBET applications render `TIBET-INF/boot/xhtml/home.xhtml` as their
initial screen. The content of that file centers on a single tag specific to
our application:

```
...
<hello:app/>
...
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

### src/tags

When we cloned the 'default' dna during the first step in creating our project
TIBET processed our dna template files to create a default implementation for
our application tag, placing it in our application's tag directory,
`src/tags`.

If we look at a listing of that project subdirectory we see the following:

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

### The "App Tag"

When our application starts we see the content of
`src/tags/APP.hello.app.xhtml`. This is the template file associated with
`hello:app`, our application tag.

Let's edit that template to contain something else, something more suitable to a
programming introduction:

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

There's our single line of code...or XHTML actually...to create Hello World!

In the text above we see an `<h1/>` tag with a prefixed attribute
`tibet:tag="hello:app"`. This attribute helps TIBET map back to the
originating tag type for event handling and other processing.

_If you're used to XML you may have noticed there's no definition of the
`tibet:` namespace prefix in the content above and you're right. TIBET
automatically adds known namespaces when it processes page templates to limit
XML boilerplate._

With our new edits in place we can now reload to see our changes.

_Note that when using the Sherpa&#8482; manual reloads like this are not
required. This is true for all other locations in this guide which suggest a
reload._

Switch back to your browser and reload. After a moment or two you should see:


---
<img alt="TIBET hello world" src="./images/hello_world.png"/>
---
<div width="100%" align="center">Hello World!</div><br/>

Congratulations! You're now a TIBET developer!

Seriously though, that process, the process of editing a tag to change
the application, is central to a lot of TIBET development.

So how did TIBET know to render that particular file? The answer lies in the
"other half" of every tag...the tag's type.

### The "App Tag", Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from other
tag-based systems is that in TIBET all tags, even built-in tags, have types
associated with them; types which control how they render, respond to events,
and perform other tasks such as accessing their value or binding to data.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for an associated type to determine how to proceed.

As a convention-driven system TIBET uses strict naming conventions to map tags
to types. For `<hello:app/>` convention dictates a type name of `APP.hello.app`.

_All application-specific resources use a root JavaScript namespace of `APP` in
TIBET. Library resources are rooted on the `TP` namespace. This separation of
"app" and "lib" is a central feature of TIBET, allowing the library and
application to vary independently._

By default all tags are found in the `src/tags` directory and in this case the
associated source file is `APP.hello.app.js`:

```javascript
/**
 * @type {APP.hello.app}
 * @synopsis The root application tag for the application. This type's template
 *     is responsible for the content you see while its methods are responsible
 *     for handling events which reach the application controller (this type).
 */

TP.core.TemplatedTag.defineSubtype('APP.hello:app');

/*
 * For information on how to expand the functionality in this type visit:
 *
 * https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Quickstart-Guide
 */
```
<div width="100%" align="center">src/tags/APP.hello.app.js</div><br/>

If we look closely we'll see that there's only one line of code in that file:

```javascript
TP.core.TemplatedTag.defineSubtype('APP.hello:app');
```

This line makes use of TIBET's `defineSubtype` method, creating our
tag as a subtype of `TP.core.TemplatedTag`. As you may have guessed,
the "Templated" in that name is why `hello:app` renders via a template.

Naming conventions in TIBET further dictate that unless we map the template to
another location the template content should be found in `APP.hello.app.xhtml`
so editing that file automatically results in new content being rendered.

### Recap

With a minimum of effort we've created a simple full-stack application and
updated it to display Hello World! by editing markup, not code. Now we'll move
on to refactoring our Hello World! notice into a reusable component.

# Tag Refactoring

Now that we've seen both a tag template and a tag type let's try to refactor our
Hello World! `<h1/>` into a more specific tag. A simple example perhaps, but
a common pattern in TIBET where we factor reusable functionality into custom
tags.

### hello:world

We're going to create a new custom tag, a `<hello:world/>` tag, which will
render 'Hello World!' anywhere we use it, then leverage that from our app tag.

To create a new templated tag we'll rely on the `tibet tag` command:

``` bash
$ tibet tag hello:world
```

Running this command within our project will create a new tag type and
associated template file and ensure they'll load when TIBET launches our
application.

To get our new tag to render the desired content we want to edit the
newly-created template file `APP.hello.world.xhtml` to contain the following
text:

```
<h1 tibet:tag="hello:world">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.world.xhtml</div><br/>

Note this is almost identical to our earlier edits for the `hello:app` tag
but we've now set `tibet:tag` to point to our new tag type.

### hello:app

Once we have our `<hello:world/>` tag ready we can edit our `<hello:app/>`
template `src/tags/APP.hello.app.xhtml` and tell it to render our new custom
tag. In fact, we can use more than one, just for fun :).

_NOTE: to work around a Github markdown rendering issue html:div is shown below.
Just use div in your template content._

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

If we reload the application in the browser we should again see Hello World!,
but this time it's being drawn by a reusable tag several times:

---
<img alt="hello:world tags" src="./images/hello_alot.png"/>
---
<div width="100%" align="center">Hello World!!!!!</div><br/>

With these changes we've successfully factored some functionality out of our
top-level app tag and put it into a reusable component tag. Imagine doing this
with a common application header, a common footer, navigation, menus, etc. and
you start to glimpse the real power of TIBET's tag system in modularizing the
development process.

# Compiled Tags

So far we've been working with what we call "templated tags", tags whose
rendered output is produced by loading and processing a template file.

What about tags whose rendered output needs to rely on complex logic? For those
cases TIBET supports what we call "compiled tags".

### hello:now

To create a simple example let's build another custom tag, this time one that
outputs the current date/time when it renders. We'll call this tag
`<hello:now/>`.

_We could do this using handlebars-style substitution syntax in a templated tag
but for this demo we'll create a compiled tag instead._

To create a compiled tag we simply add `--compiled` to the `tibet tag` command:

```bash
$ tibet tag --compiled hello:now
```

In response to this command TIBET will automatically generate a tag type and
ensure it loads with our application, but no template file will be created.

To keep things simple let's add our new tag to the `<hello:app/>` template so we
get both `<hello:world/>` and `<hello:now/>` output in our home page.

_NOTE: to work around a Github markdown rendering issue html:div is shown below.
Just use div in your template content._

```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:now/>
</html:div>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

Reloading our 'hello' application in a browser should result in:

---
<img alt="hello:now first try" src="./images/hello_now_0.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt; version 0</div><br/>

What just happened?

We created a new subtype of `TP.core.CompiledTag` and, without doing any
other work, we get a link identifying the tag location in our UI.

Click that link and it tells us to update the tag's `tagCompile` method, a
simple way of letting us work iteratively from definition through refinement.

As the link alert suggests, let's refine the `hello:now` tagCompile method next.

#### tagCompile

TIBET is a true framework in the sense that TIBET code calls you, not the other
way around. The `tagCompile` method is a perfect example.

When TIBET processes tags it invokes a number of methods on the types which
support those tags. The `tagCompile` method is perhaps the most commonly used of
those since it's the method responsible for providing rendered output.

We'll start our implementation by adding a `tagCompile` stub implementation to
the source file for our tag, `src/tags/APP.hello.now.js`:

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {
    return this.callNextMethod();
});
```
<div width="100%" align="center">tagCompile Stub</div><br/>

It's a little rough, no comment or real body, but it's a start.

Since this is our first look at TIBET code let's take it a line at a time:

##### Line 1

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
```

In TIBET methods are always defined using the `defineMethod` function. Where the
method ends up depends on the object messaged.

Pre-rendering methods in TIBET tend to be type methods while post-rendering
methods such as event handlers tend to be instance methods.

In this case we want our `tagCompile` method to be a type method so we add
`.Type` to our tag name to signify that. If we want an instance method we add
`.Inst`. If we want a "local" method, a method unique to a single unique object,
we leave off any qualifier such as Type or Inst and invoke `defineMethod`
directly on the target object.

##### Line 2

```javascript
function(aRequest) {
```

Simple enough. With the second parameter we're providing the method body, the
function that will actually do the work of compiling the tag. Virtually all tag
processing methods take a TIBET `Request` object as their only parameter so we
see that here.

##### Line 3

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

If you're used to C++, Java, or other JS libraries that statement should give
you pause.

Types don't usually inherit behavior and we're in a type method, not an instance
method, and yet inheritance works. That's another powerful feature of TIBET.

TIBET's OO infrastructure is modeled on Smalltalk, with a dash of Traits thrown
in to support multiple inheritance in a highly controllable fashion. But we
digress....

##### Line 4

```javascript
});
```

Close method body, close `defineMethod` parameter list, end statement.

Done.

If we save this and reload our application we'll see the same result as before,
a link with our tag name which tells us to update the tagCompile method, but now
we're invoking our supertype implementation through our stub.

Time to create a real implementation.

#### tagCompile v2

In the version of our `tagCompile` method below we've replaced our
`callNextMethod()` logic with a full implementation.

The code below follows a common pattern for compiled tags: get the original
element, create a replacement element, perform the replacement. On completion of
this sequence the original element has been replaced by whatever we provide as a
new element. Note that we could simply remove the original element, leave it in
place, or alter its attribute values. There's no constraint on what the
tagCompile method does.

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

    // Perform the replacement.
    TP.elementReplaceWith(elem, newElem);

    return;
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

The next step is to create a new XHTML5 element to use as a replacement for the
original element in the DOM. We use the TIBET primitive `TP.xhtmlnode()` for
this step and leverage the receiver's `getCanonicalName()` method to fill in
`tibet:tag`.

If we create new elements without the `tibet:tag` attribute TIBET won't be able
to map back to the proper tag type so we include this attribute in both
our tag templates and any `tagCompile` implementations we create.

```javascript
// Create the replacement element.
newElem = TP.xhtmlnode(
    '<span tibet:tag="' + this.getCanonicalName() + '">' +
    new Date() +
    '</span>');
```

##### Perform the replacement

The final step is to replace the old element with the new one. The TIBET
primitive `TP.elementReplaceWith()` is perfect for this job:

```javascript
// Perform the replacement.
TP.elementReplaceWith(elem, newElem);
```

Saving these changes and reloading should result in output similar to:

---
<img alt="hello:now implementation" src="./images/hello_now_1.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt;</div><br/>

Success!

### Recap

In addition to getting our application up and running we've now covered the
essentials of tag rendering, both in templated and compiled form.

Our next task is to add some style to our tags.

# Tag Styling

So far we've been focusing on the structural side of our tags, in particular
what markup they produce when they render. The other half of the visual
equation for web content is how it is styled via CSS.

### TIBET CSS

As you can imagine TIBET has some built-in style sheets which are attached to
our application's screen framing by default, the common one being TIBET's
`master.css` sheet which loads a TIBET baseline sheet and `app.css`:

```css
/**
 * @overview Top-level css file which loads lib and app root css files.
 */

@import url("../node_modules/tibet/lib/styles/tibet_content.css");

@import url("app.css");
```
<div width="100%" align="center">~lib_css/master.css</div><br/>

The primary role of the `tibet_content.css` sheet is to load `tibet_reset.css`
which provides a set of CSS rules which normalize rendering across the browsers
which TIBET supports. It also includes some simple content rules.

Our project's `app.css` file is for rules specific to our application.

### Application CSS

For simple applications we can style content by adding style rules
to our project's `app.css` file, typically found in the project's
`styles` subdirectory.

Let's do that now, adding a rule to create a margin that will move our content
off the top-left corner of our 'hello' application window.

```css
body {
    margin: 10px;
}
```
<div width="100%" align="center">styles/app.css</div><br/>

If we reload our application after saving this rule we should see our
application content move slightly down and left.

---
<img alt="app.css styling" src="./images/hello_margin.png"/>
---
<div width="100%" align="center">app.css body margin</div><br/>


If we want to center our `<h1/>` tag we can do that as well:

```css
body {
    margin: 10px;
}

h1 {
    text-align: center;
}
```
<div width="100%" align="center">css/app.css</div><br/>

Of course, for larger applications keeping all the rules in one file isn't
considered best practice. A better approach would be to keep common rules
there, but to factor tag-specific styling into separate files for better
maintenance, rolling up those separate files for production deployments.

### Tag CSS

As with tag template files, tag style sheets are located and loaded in TIBET by
interacting with the tag type and leveraging common conventions.

Any time a tag is placed into a visual DOM TIBET checks with the type to make
sure any necessary resources such as CSS are also attached.

To see this in action let's refactor our `app.css` rule for `<h1/>` tags so we
place it in a common location for our `<hello:world/>` tag.

```css
body {
    margin: 10px;
}
```
<div width="100%" align="center">css/app.css</div><br/>

```css
h1 {
    text-align: center;
}
```
<div width="100%" align="center">src/tags/APP.hello.world.css</div><br/>

In this example we've removed the `h1` rule from our `app.css` file and created
a new CSS file for our custom tag, naming it to match the tag type name and
placing it in the same directory containing our tag type and tag template.

#### Style Paths

While we've refactored our CSS into a tag-specific style sheet we have one more
step before that sheet will be loaded and used to style our tag.

To avoid trying to load files that might not exist and triggering spurious
404s TIBET uses configuration data to determine where to search for resources
related to our tags.

For our `APP.hello.world` tag that config value is set by a property
entry placed in our application's config file by the `tibet tag`
command when we created the tag:

```
<property name="path.APP.hello.world.style" value="NO_RESULT"/>
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

The `property` entry above tells TIBET that the path to the style for our
`APP.hello.world` tag has "NO\_RESULT" meaning TIBET shouldn't try to load a CSS
file for that tag.

To get our new tag-specific style sheet to load we need to comment out this
entry:

```
<!--property name="path.APP.hello.world.style" value="NO_RESULT"/-->
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

If we reload now we should see our tag styled correctly without any additional
work. Take that tag out of the page and the style sheet won't be added.

---
<img alt="tag-specific styling" src="./images/hello_centered.png"/>
---
<div width="100%" align="center">Auto-attached CSS</div><br/>

### Recap

At this point we've worked iteratively, top-down, from the markup in,
to create custom tags, define their markup structure, and define how they should
style that markup.

In essense we've been working in a prototyping fashion using technology
that can ship to production rather than remaining in some separate wireframing
application.

With the "look" in place, the next step is to add behavior to our custom tag.

# Tag Behavior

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

In the code below we define a signal handler for notification of `UIActivate`
signals. The UIActivate signal is a generalization of "click" and one of a
number of "UI Signals" TIBET provides to enhance accessibility and testability.

To define a signal handler we use the `defineHandler` method, a variant of
`defineMethod` specific to signal handlers. As with `defineMethod` the first
parameter is the handler description and the second parameter is the handler
body (function).

Since our signal notification occurs post-render we want an
instance method so we message `APP.hello.now.Inst` below to define the handler:

```javascript
...
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    alert('UIActivate');
});
...
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

With this change `hello:now` instances will respond to `UIActivate` with an
`alert`.

Notice that we don't need to set up or tear down observations or do any other
boilerplate coding. All `hello:now` tags will automatically respond to
`UIActivate` simply by virtue of our defining a handler for that signal specific
to our tag.

Our reusable `hello:now` widget can, with this change, be used in any TIBET
application and it will render the current date/time and refresh it any time the
control is activated via click or other means. Further, that logic is an
inherent part of the widget.

##### Signal Data

We still need to make our tag update its content in response to activation. We
do that by leveraging data in the `Signal` instance provided to the signal
handler.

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

Reloading and clicking our `hello:now` tag will now cause it to update to the
current time each time we click. It's that easy.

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

# Tags Revisited

So far we've dealt with tags that have a visual representation, but TIBET also
has two other general categories of tag: action tags and info tags.

### Action Tags

An action tag is a tag whose primary function isn't to render but rather to
run. The HTML script tag is essentially an action tag...it runs, but doesn't
render.

The TIBET Shell (TSH) relies extensively on TIBET action tags. A significant
number of the commands in TSH are, in fact, implemented as action tags. The fact
they're tags means they can be used interactively or integrated with the UI
interchangeably.

In page content the most common TIBET action tag is the `tibet:service` tag, a
tag whose purpose is to retrieve data and make it available in response to a
trigger.

#### tibet:service

To demonstrate, let's add a simple `tibet:service` tag to our application
template:

```xml
...
<tibet:service id="tibetJSON"
    href="~/tibet.json"
    result="urn:tibet:tibetJSON"
    activateOn="AttachComplete"/>
...
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

In the markup above we've added a `tibet:service` tag requesting that we load
the `tibet.json` file from our application root in response to an
`AttachComplete` signal and place the result in `urn:tibet:tibetJSON`, whatever
that is :).

Let's break that tag down a bit.

First, the `href`. TIBET uses what we call virtual paths for most URL
references which allow us to reference configurable locations rather than
hardcoded paths for resources. Any time you see a URL in TIBET starting
with a `~` you're looking at a virtual path. The solo '~' represents the
application root or `http://127.0.0.1:1407/` in our case.

Next the `result`. Our result value is a TIBET URN, a specific subtype of TIBET
URI used to hold objects via a unique identifier. You can think of a TIBET URN
(or any TIBET URI for that matter) as a form of value holder in Smalltalk terms.

Finally `activateOn`. This attribute refers to the trigger signal which will
cause this service tag to run. Here we ask it to run once the tag attachment
cycle has completed, essentially when the page content has fully processed.

In summary, we've used a `tibet:service` tag to do an AJAX call to load JSON
data and place it in a named location we can reference from anywhere in our app.

_The `tibet:service` tag has a lot of other capabilities, allowing you to define
the verb, headers, mime type, etc. all from markup. You can also parameterize
any of these values to create dynamic service invocations purely via markup._

### Info Tags

As its name implies, an info tag provides information or metadata. The HTML
`meta` tag is an example of a native info tag, TIBET has a few of its own.

In page content a common TIBET info tag is the `tibet:data` tag,
which provides a way to embed static reference data into a page.

#### tibet:data

The `tibet:data` tag allows us to create a reference to static data in markup.

XML data can be either directly embedded or included via XInclude (a standard
TIBET supports natively). This can be useful if we have XML service endpoints
or static XML data files we wish to leverage.

For example, we can embed raw XML data as follows:

```xml
<tibet:data id="userXML" name="urn:tibet:userXML">
    <person xmlns="">
        <lastname>Smith</lastname>
        <firstname>Joe</firstname>
    </person>
</tibet:data>
```

**NOTE the use of `xmlns=""` to ensure proper namespacing of the embedded data.**

You can also embed raw JSON data provided you use a proper `CDATA` block:

```xml
<tibet:data id="userJSON" name="urn:tibet:userJSON">
    <![CDATA[
    {"person": {"lastname": "Smith", "firstname": "Joe"}}
    ]]>
</tibet:data>
```

Recall that TIBET is a XHTML5 framework so proper XML syntax is required.

Let's add a bit of `tibet:data` to our application template next. In this
case we'll use a small chunk of XML data to define our current user:

```xml
...
<tibet:data id="userXML" name="urn:tibet:userXML">
    <person xmlns="">
        <lastname>Smith</lastname>
        <firstname>Joe</firstname>
    </person>
</tibet:data>
...
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

With this block of markup we've embedded a subset of information about the
current user and created a uniquely identified value holder for that information
in the TIBET URN `urn:tibet:userXML`.

### Recap

For most of this guide we've worked with tags as visual elements with markup,
style, and behavior and created our own custom tags with those features.

In this section we've introduced the TIBET concepts of action and info tags,
tags whose roles are primarily functional, not visual.

In particular we've used an action tag and an info tag as two distinct ways to
get data into our pages without using any JavaScript code: by triggering AJAX
calls via the `tibet:service` tag or via direct embedding using a `tibet:data`
tag.

Our next task is to integrate data from our action and info tags with our UI.

# Data Binding

There are a number of ways to inject data into a web UI. The most common ones
involve using some template substitutions delimited by doubled curly braces as
in:

```xml
<span>{{someValue}}</span>
```

Templating typically runs once, when the markup is processed, prior to injection
into a page and TIBET has a powerful set of tools for processing substitutions
of this form.

Unlike templating however, data binding is a recurring substitution, one that is
executed any time a piece of substitution source data changes.

Since TIBET supports handlebars-like substitutions in page content using the
defacto standard syntax of doubled braces ({{...}}) we define a bound value by
using doubled square-brackets ([[...]]) to distinguish content that will be
substituted once during injection from content that will constantly refresh in
response to state changes.

We'll start with a simple data bind, using TIBET's binding syntax to display
the JSON from our `tibet:service` tag.

### JSON Binding

Earlier we added a `tibet:service` tag to our `hello:app` template so we'd fetch
our project's `tibet.json` file on startup. We can access that entire file's
content and put it in a textarea as easy as:

```xml
<textarea rows="10" cols="80"
    value="[[urn:tibet:tibetJSON#tibet($_ .% string)]]"></textarea>
```

Note TIBET's doubled square bracket syntax defining the value of the
`textarea`.

Within the brackets we tell TIBET the resource we want is the content of the
TIBET URN `urn:tibet:tibetJSON` where our `tibet:service` tag put its result.

We go on to say we want to run the access path (aka query) `$_ .% string`,
TIBET syntax for a formatting pipeline taking the content (from $\_) and
formatting it as a string.

---
<img alt="json binding" src="./images/hello_tibet_json_bind.png"/>
---
<div width="100%" align="center">Bound JSON</div><br/>

We can also leverage the JSON Path standard to query for individual references:

```xml
<span>[[urn:tibet:tibetJSON#json($.boot.profile)]]</span>
```

Adding the previous `span` to our page will cause the span to reflect the
current tibet.json value for `boot.profile`.


### XML Binding

Binding your UI to XML data is just as easy, although because we're querying XML
content the query (path) syntax we use is XPath.

In the markup below we've added a pair of input fields and spans to our app tag
template which display the first and last name from our userXML data:

```xml
    ...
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
    ...
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

As with our earlier JSON binding example, entering a new value in either of the
`input` fields will automatically update the value in the URN. When that
value changes the associated `span` element will update.

We can examine the underlying URN content in a JavaScript console by entering:

```javascript
TP.uc('urn:tibet:userXML#xpath1()').getResource().then(
function(result) {
    console.log(TP.str(result));
});
```

The code above accesses our URN, requests its resource value (which may be
acquired asynchronously), and then logs the string value of the result.

Our result shows the underlying XML content for our URN:

```xml
<person xmlns="">
    <lastname>Smith</lastname>
    <firstname>Joe</firstname>
</person>
```

This output helps to highlight an important point.

When you leverage TIBET URNs as value holders you're making use of the
Model/View/Controller pattern (the Model and View portions anyway).

Even though we placed the original userXML directly in our page markup TIBET
extracts that data and places it in the URN. References to the URN in binds
create the observation linkages between the model (urn) and view (control). This
behavior holds true regardless of the data type of your source data and how you
made it available to the page.

# Summary

This quickstart guide has focused on the central aspects of TIBET development,
namely creating custom tags, styling them, and adding behavior to their
associated types.

First we created a simple project using `tibet clone` and `tibet init`. Then we
started the optional TIBET Data Server using `tibet start`.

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

There's a _lot_ more to TIBET but hopefully this gives you a sense of some of
the primary ways TIBET development differs from development with a typical
Javascript library, namely a heavy emphasis on tags, object-oriented types, and
framework methods, coupled with a dramatic reduction in boilerplate code.

To continue your exploration of TIBET we encourage you to dig into the next
document in our tutorial series, <a target="blank_"
    href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Essentials">TIBET Essentials</a>.

# Feedback

We hope you choose TIBET for your project(s) but if not, please take a moment and <a
href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20think%20TIBET%20needs%20...%0A%0A%0AThanks!%0A%0A">tell
us what we can do to improve</a> so TIBET is a better fit in the future.

# More...

The rest of <a href="https://github.com/TechnicalPursuit/TIBET/wiki"
target="_blank">TIBET Wiki</a> provides extensive tutorials, screencasts,
whitepapers, and other conceptual and design documentation for TIBET.

API documentation is generated from within TIBET itself via `tibet reflect` at
the command line and via `:reflect` from within the TIBET Shell/Sherpa.

For information on TIBET-related services see <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.


