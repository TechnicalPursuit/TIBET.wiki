# Introduction

First, thank you for your decision to spend a bit of time trying TIBET!

We know there are a lot of choices in the market for web development tools so
we're grateful you're taking a little time to explore TIBET at ground level.

##### TIBET Is A True Framework...

TIBET is a true framework in that TIBET code calls you, not the other way
around.

Like Rails, TIBET offers a convention-over-configuration approach to building
web front-ends and applications. These conventions help structure your work,
help keep your code organized, and help TIBET's tools assist you more.

Designed for large-scale web development, TIBET is more like Smalltalk than
Scheme, bringing immersive, object-oriented, tag-centered development to
JavaScript.

##### ...an XHTML5 Framework

TIBET is an XHTML5 framework. That means you have all the power of HTML5 at your
fingertips while authoring using slightly stricter XML rules with respect to
markup.

Focusing on XHTML5 means TIBET can offer better tooling support, the ability to
integrate with any form of XML (not just SVG and MathML), and the ability to
share tags more effectively across a much broader set of projects world-wide.

---

# First Steps

### Installation

You can install TIBET via either `npm` or `git` depending on your needs. The
`npm` installation is much quicker, particularly if you already have Node.js.

If you're installing via `npm` it's simple:
``` bash
$ npm install -g tibet
```
<br/>
If you're installing via `git` or you don't yet have Node.js installed see the
full installation instructions in <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET#installation">the TIBET
README</a>.

### The TIBET CLI

Once you've installed TIBET, the `tibet` command gives you access to a wide
range of tools to help streamline your development workflow. We collectively
refer to the `tibet` command and its subcommands as "the TIBET CLI".

##### tibet help

You can get help on the `tibet` command and its options via `tibet help`:

``` bash
$ tibet help

Usage: tibet <command> <options>

The tibet command can invoke TIBET built-ins, custom commands,
tibet makefile.js targets, grunt targets, or gulp targets based
on your project configuration and your specific customizations.

<command> built-ins include:

    cache clone config context echo freeze help init lint
    make package quickstart reflect rollup start test thaw
    tsh version

Project <commands> include:

    sample

makefile.js targets include:

    build checkup clean rollup

<options> always include:

    --help         display command help text
    --usage        display command usage summary
    --color        colorize the log output [true]
    --verbose      work with verbose output [false]
    --debug        turn on debugging output [false]
    --stack        display stack with error [false]

Configure default parameters via 'tibet config'.

tibet@v5.0.0-dev.7 /Users/ss/.nvm/v0.10.28/bin/tibet
```
<br/>
The `tibet help` command lists usage information as well as all the built-in
commands, custom commands, and `tibet make` targets it can find. This list will
vary from project to project depending on that project's command addons
and `makefile.js` targets.

You'll be using various commands in the TIBET CLI throughout this guide. The
first of those is designed specifically to help you get up and running quickly.

##### tibet quickstart

The `tibet quickstart` command outputs version-specific instructions on how
to clone, initialize, and start your first TIBET application.

``` bash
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
<br/>

We're going to follow quickstart's steps to get our first project started.

---

# Project 'hello'

### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. The simple form is
`tibet clone <appname>`. For this guide our appname will be `hello`.

Before issuing the `tibet clone` command you should move to a location where the
creation of your new project directory will take place. In the example below
we're moving to a tmp directory under our current user's home directory:

```
$ cd ~/tmp
```
<br/>
Create your new project using `tibet clone hello`:

```
$ tibet clone hello
TIBET dna 'default' cloned to hello as app 'hello'.
```
<br/>
Based on this input TIBET will clone the dna template named 'default' and create
a new 'hello' directory containing the files for our 'hello' project.

### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's `package.json` file are loaded and ready.

If you're not familiar with `package.json` it's a file used by `npm` to define a
project and its dependent source code modules.

If you installed TIBET via `npm` you simply use `tibet init`, however if you
installed via `git` you must use `tibet init --link` to initialize properly:

```
$ cd hello
$ tibet init
Initializing new default project...
installing project dependencies via 'npm install'.
Project initialized successfully.
```
<br/>
Once you enter `tibet init` you should see output saying your project is
initializing and after a short time that your project has initialized
successfully. Initialization times can vary widely depending on the
project dna you cloned, network speed, etc. so be patient.

Once the project has initialized you have a runnable application. We have two
options at this point. We can load the application's `index.html` file from the
file system or load it via an HTTP server. We'll do the latter for now.

### tibet start

The 'default' dna template includes support for the TIBET Development
Server or TDS. The TDS is a Node.js Express-based server used for simple
projects and to provide server-side tooling support for TIBET's Sherpa IDE.

_TIBET does NOT require you to run the TDS_. You can run TIBET with any
HTTP-accessible server or directly from the file system if you desire. We
provide the TDS for convenience and as a starting point for creating
Node.js applications.

To start the TDS use `tibet start`:
```
$ tibet start
Starting server at http://0.0.0.0:1407/index.html
```
<br/>
By default the TDS uses port 1407 so you normally see output to that effect.
(You can use `tibet start --tds.port <port>` to change the port number).

### Booting 'hello'

The final step is to load our project's `index.html` from a modern HTML5
browser such as a recent verion of Chrome, Firefox, Safari, Opera, or IE11+.

Enter the url `http://127.0.0.1:1407` in a supported browser and hit return. You
should see TIBET begin its startup sequence. TIBET is designed to load once per
application so you'll only see this screen once during application startup.

---
<img alt="TIBET import screen" src="./images/hello_import.png"/>
---
<div width="100%" align="center">TIBET Launch</div><br/>

Don't worry if you don't care for this display, it's easy to remove or
reconfigure as your application requirements dictate. During development we find
it useful since it gives us immediate feedback on load progress, or lack
thereof.


### Boot Complete

Once your application has booted successfully you should see your application's
default home page content rendered in the window:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">TIBET Home Page</div><br/>

Congratulations! You're running your first TIBET application!


### Quickstart Recap

Let's take a moment and review our steps so far. Here's what we did:

```bash
$ tibet clone hello
$ cd hello
$ tibet init
$ tibet start
```
<br/>
Three simple `tibet` commands and we've got a running application, one
with a simple Node.js server and TIBET's client-side framework loaded.

---

# Tags All The Way Down

We often say TIBET is "tags all the way down". We're not kidding. From the
moment your application starts running you're running a system whose primary
focus is on processing tags whose underlying implementations are TIBET types.

Tags and their associated types provide a consistent, reusable, structured way
to assemble your applications and to reuse their components across projects.

By focusing on tags TIBET allows you to staff more effectively by leveraging
JavaScript-focused developers to create and maintain your tag libraries and
developers more focused on HTML5/CSS3 to assemble and maintain your business
applications.

### The Home Page

By default all TIBET applications render `TIBET-INF/boot/xhtml/home.xhtml` as
their initial screen. The content of that file is a custom tag specific to your
application:

```
...
<hello:app/>
...
```
<div width="100%" align="center">home.xhtml</div><br/>

The implication of how TIBET organizes your application into a single "app tag"
is that all TIBET applications are inherently reusable and composable.

We can take our `<hello:app/>` tag and use it anywhere, not just as a standalone
application but as a component in a larger-scale application.

### src/tags

When we cloned the 'default' dna during the first step in creating our project,
TIBET processed dna template files to create a default implementation for our
application tag and placed it in our application's tag directory, `src/tags`.

If we look at a listing of that directory we see the following:

```
$ ls -C1 src/tags
...
APP.hello.app.js
APP.hello.app.xhtml
...
```
<div width="100%" align="center">src/tags</div><br/>

There's our application tag type and its associated xhtml template. If we were
to open that xhtml file in an editor we'd see our home page content. We'll do
that next.

# Tag Authoring

When our application booted we were presented with default content as rendered
by our app tag `<hello:app/>`:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">hello:app content</div><br/>

Our next step is to alter this content to fit our needs.

### The "App Tag"

As the home page content states, we start out looking at the content
of the file `src/tags/APP.hello.app.xhtml`. Let's edit that file to contain
something else, something more suitable to a programming introduction:

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

There's our single line of code...or markup actually...to create Hello World!

In the edit above we see an `<h1/>` tag with the addition of a prefixed
attribute `tibet:tag="hello:app"`. This attribute helps TIBET to map back to the
originating tag type for event handling and other processing.

_If you're a stickler for XML syntax you may note that there's no definition of
the tibet: namespace prefix in the content above and you're right. TIBET
automatically adds known namespaces when it processed your page templates to
simplify authoring._

With our new edits in place we can now reload to see our changes. (Note that
when you use the Sherpa&#8482; manual reloads like this are not required).

Switch back to your browser and reload. After a moment or two you should see:


---
<img alt="TIBET boot log" src="./images/hello_world.png"/>
---
<div width="100%" align="center">Hello World!</div><br/>

Congratulations! You're now a TIBET developer!

Seriously though, that process, the process of editing a tag to change
your application, is central to a lot of TIBET development.

So how did TIBET know to render that particular file? The answer lies in the
"other half" of every tag...the tag's type.

### The "App Tag", Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from other
tag-based systems is that in TIBET all tags, even built-in tags, have types
associated with them; types which control how tags render, respond to events,
and perform other common tasks such as accessing their value or binding to data.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for the associated type to determine how to
render it.

Tag rendering is always managed by a tag type.

As a convention-driven system TIBET uses strict naming conventions to map tags
to their associated types. For `<hello:app/>` that convention dictates a
type name of `APP.hello.app` and a default file name of `APP.hello.app.js`.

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

If we look closely we'll see that there's only one line of code here:

```
TP.core.TemplatedTag.defineSubtype('APP.hello:app');
```
<br/>

This line makes use of TIBET's `defineSubtype` method, creating our
tag as a subtype of `TP.core.TemplatedTag`. As you may have guessed,
the "Templated" in that name is why we render using a template.

Naming conventions in TIBET dictate that unless we map the template to another
location the content should be found in `APP.hello.app.xhtml` so editing that
file automatically results in new content being rendered.

### Tag Refactoring

Now that we've seen both a tag template and a tag type let's try to refactor our
Hello World! `<h1/>` into a more specific tag. A simple example perhaps, but
a common pattern in TIBET where we factor reusable functionality into custom
tags.

##### hello:world

We're going to create a new custom tag, a `<hello:world/>` tag, which will
render 'Hello World!' anywhere we use it, then leverage that from our app tag.

To create a new templated tag we'll rely on the `tibet tag` command:

``` bash
$ tibet tag hello:world
```

Running this command within our project will create a new tag type and
associated template file and ensure that they will load when TIBET launches our
application.

To get our new tag to render the desired content we want to edit the
newly-created APP.hello.world.xhtml file to contain the following text:

```
<h1 tibet:tag="hello:world">Hello World!</h1>
```
<div width="100%" align="center">src/tags/APP.hello.world.xhtml</div><br/>

##### hello:app

Once we have our `<hello:world/>` tag we can edit our `<hello:app/>`
template `src/tags/APP.hello.app.xhtml` and tell it to render our new custom
tag. In fact, we can use more than one, just for fun :).

_NOTE: due to a Github rendering issue html:div is shown below. Just use div in
your template content._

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

If you reload your application in the browser you should again see Hello World!,
but this time it's being drawn by a reusable tag several times:

---
<img alt="TIBET import screen" src="./images/hello_alot.png"/>
---
<div width="100%" align="center">Hello World!!!!!</div><br/>

We've successfully factored some functionality out of our top-level app tag and
put it into a reusable component tag.

The factoring process is central to TIBET development where you typically work
top-down, factoring functionality into reusable tags which can be leveraged
across screens, across projects, or across business entities.


### Compiled Tags

So far we've been working with what we call "templated tags", tags whose
rendered output is produced by loading and processing a template file.

What about tags whose rendered output needs to rely on complex logic? For those
cases TIBET uses what we call "compiled tags".

##### hello:now

To create a simple example let's build another custom tag, this time one that
outputs the current date/time when it renders. We'll call this tag
`<hello:now/>`.

To create a compiled tag we simply add `--compiled` to our `tibet tag` command:

```bash
$ tibet tag --compiled hello:now
```

##### Consuming Tag

To view our results we need to actually use our tag somewhere. To keep things
simple let's add it to our `<hello:app/>` tag template so we get both
`<hello:world/>` and `<hello:now/>` output in our home page.

_NOTE: due to a Github rendering issue html:div is shown below. Just use div in
your template content._

```xml
<html:div tibet:tag="hello:app">
    <hello:world/>
    <hello:now/>
</html:div>
```
<div width="100%" align="center">src/tags/APP.hello.app.xhtml</div><br/>

Reload your 'hello' application in a browser and you should see the following:

---
<img alt="TIBET import screen" src="./images/hello_now_0.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt; version 0</div><br/>

What just happened?

We created a new subtype of `TP.core.CompiledTag` and, without doing any
other work, we get a link in our UI showing the tag name in the location
where our tag will be rendering. Nice!

Click that link and it will tell you to update the tag's `tagCompile` method.

Let's do that...

### tagCompile

We said early on that TIBET was a true framework meaning TIBET calls you,
not the other way around. The `tagCompile` method is a perfect example.

When TIBET processes tags it invokes a number of methods on the types which
support those tags. The `tagCompile` method is perhaps the most commonly used of
those since it's the method responsible for providing rendered output.

We'll start our implementation by adding a `tagCompile` stub implementation:

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {
    return this.callNextMethod();
});
```
<div width="100%" align="center">Generic tagCompile Stub</div><br/>

It's a little rough, no comment or real body, but it's a start.

Let's take this a line at a time:

##### Line 1

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
```
<br/>

In TIBET you always define methods using the `defineMethod` function. Where the
method ends up depends on the object you ultimately message.

In this case we want our `tagCompile` method to be a type method so we add
`.Type` to signify that. If we want an instance method we add `.Inst`. If we
want a "local" method, a method unique to a single unique object, we leave off
any qualifier such as Type or Inst and invoke `defineMethod` directly.

##### Line 2

```javascript
function(aRequest) {
```
<br/>

Simple enough. We're defining the method body, the function that will actually
do the work of compiling the tag. Virtually all tag processing methods take a
TIBET `Request` object as their only parameter so we show that here.

##### Line 3

```javascript
return this.callNextMethod();
```
<br/>

Now things get a little interesting.

TIBET is strongly Object-Oriented. As a result we often need to invoke the
implementation of a supertype version of a method. In this case we're asking our
stub to do just that, to call "the next method" up the inheritance/lookup chain
without hard-coding type names.

Since we subtyped `TP.core.CompiledTag` that type will be checked for an
implementation of `tagCompile` and the search will continue up through the type
hierarchy until an implementation is found.

If you're used to other JavaScript libraries that statement should give you pause.

Types don't usually inherit behavior and we're in a type method, not
an instance method, and yet inheritance works. That's another powerful feature of TIBET.

In TIBET inheritance works not just for instance methods but for type and local
methods as well. You also have access to a powerful traits subsystem for mixing
in properties and behavior. But we digress....

##### Line 4

```javascript
});
```
<br/>

Close method body, close `defineMethod` parameter list, end statement.

Done.

If we save this and reload our application we'll see the same result as before,
a link with our tag name which tells us to update the tagCompile method, but now
it's our supertype talking through inheritance.

Time to create a real implementation.

### tagCompile v2

In the version below we've added a nice <a target="_blank"
href="http://usejsdoc.org">JSDoc</a> comment to our method and replaced our
`return this.callNextMethod();` logic with a full version.

```javascript
APP.hello.now.Type.defineMethod('tagCompile',
function(aRequest) {

    /**
     * @name tagCompile
     * @synopsis Convert instances of the tag into their HTML representation.
     * @param {TP.sig.Request} aRequest A request containing processing
     *     parameters and other data.
     */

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

The code shown above follows a common pattern for compiled tags.

The first step is to access the node in the document representing our tag.
The node should be found `.at('node')` in the request object.
We verify we're dealing with an element using `TP.isElement()`:

```javascript
// Get the initiating element.
if (!TP.isElement(elem = aRequest.at('node'))) {
    return;
}
```
<br/>

The next step is to create a new XHTML5 element to use as a replacement for the
original element in the DOM. We use the TIBET primitive `TP.xhtmlnode()` for
this step and leverage `this.getCanonicalName()` to fill in `tibet:tag`:

```javascript
// Create the replacement element.
newElem = TP.xhtmlnode(
    '<span tibet:tag="' + this.getCanonicalName() + '">' +
    new Date() +
    '</span>');
```
<br/>

The final step is to replace the old element with the new one. The TIBET
primitive `TP.elementReplaceWith()` is perfect for this job:

```javascript
// Perform the replacement.
TP.elementReplaceWith(elem, newElem);
```
<br/>

Saving these changes and reloading should result in output similar to:

---
<img alt="TIBET import screen" src="./images/hello_now_1.png"/>
---
<div width="100%" align="center">&lt;hello:now/&gt;</div><br/>

Success!

We've now covered the essentials of tag rendering, both in templated and
compiled form. Our next task is to add some style to our tags.

# Tag Styling

So far we've been focusing on the markup side of our tags, in particular what
markup they should produce when they render. The other half of the visual
equation for web content is how it is styled via CSS.

### TIBET CSS

As you can imagine TIBET has some built-in style sheets which are attached to
your application's `UIROOT` frame by default, the common one being TIBET's
`master.css` sheet which loads a TIBET baseline sheet and `app.css`:

```css
/**
 * @overview Top-level css file which loads lib and app root css files.
 */

@import url("../node_modules/tibet/lib/css/tibet_content.css");

@import url("app.css");
```
<div width="100%" align="center">~lib_css/master.css</div><br/>

The primary role of the `tibet_content.css` sheet is to load `tibet_reset.css`
which provides a set of CSS rules which normalize rendering across the browsers
which TIBET supports. It also includes some simple content rules.

If you were to inspect the `UIBOOT` frame content you'd see a slightly
different set of style sheet entries which include rules for styling TIBET's
startup screens, boot framing, and other `UIBOOT` content.

### Application CSS

For simple applications you can style your content by adding style rules
to your project's `app.css` file, typically found in your project's
`css` subdirectory.

Let's do that now, adding a rule to create a margin that will move our content
off the far left edge of our 'hello' application window.

```css
body {
    margin: 10px;
}
```
<div width="100%" align="center">css/app.css</div><br/>

If you reload your application after saving this rule you should see your
application content moves off the left edge of the browser.

---
<img alt="TIBET import screen" src="./images/hello_margin.png"/>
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
considered 'best practice'. A better approach would be to keep common rules
there, but to factor tag-specific markup into separate files for better
maintenance.

### Tag CSS

As you might guess by now, when authoring with custom tags TIBET provides
infrastructure to help reduce boilerplate and keep us organized.

As with tag template files, tag style sheets are located and loaded in TIBET by
interacting with the tag type and leveraging common conventions.

Any time a tag is placed into a visual DOM TIBET checks with the type to make
sure any necessary resources such as CSS are also attached.

In most cases the result of TIBET's CSS process is that TIBET will end up
looking for a CSS file in the same location as the tag with an extension of
`.css` and it will automatically attach this file to any page that uses one or
more of those tags.

To see this in action let's refactor our `app.css` rule for `<h1/>` tag so we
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

To avoid trying to load files that might not exist and triggering spurious
404s TIBET uses configuration data to determine where to search for resources
related to your tags.

For our `APP.hello.world` tag that path configuration value defaults based on a
property entry in our application's configuration file. This file is edited
automatically by TIBET CLI commands like the `tibet tag` command we used to
create our tag.

When we create a new tag an entry similar to the following is created:

```
<property name="path.APP.hello.world.style" value="NO_RESULT"/>
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

The previous entry tells TIBET that the path to the style for our
`APP.hello.world` tag has "NO\_RESULT" meaning TIBET shouldn't try to load a CSS
file for that tag.

To get our new tag-specific style sheet to load we need to comment out this
entry:

```
<!--property name="path.APP.hello.world.style" value="NO_RESULT"/-->
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

If you reload your browser now you'll see that your tag is styled correctly
without any additional work on your part. Take that tag out of the page and the
style sheet won't be added. This mapping helps reinforce good factoring so that
the resources and rules which your tag depends upon are split out in separate
style sheets.

When you're ready there are tools in the TIBET CLI which can help take the
separate CSS sheets and roll them up for production deployment.

---
<img alt="TIBET import screen" src="./images/hello_centered.png"/>
---
<div width="100%" align="center">Auto-attached CSS</div><br/>

At this point we've worked top down to create custom tags, to define how they
render their markup, and to define how they should style that markup. In essense
we've been working at a "wireframing" level but with technology that can ship to
production rather than remaining in some separate wireframing application.

The next step is to add event handling and functional behavior to our tags.

# Tag Behavior

Let's add some behavior to our new `hello:now` tag so it will update its content
any time we activate it. Notice that we didn't say "click it". Activation is a
more general concept.

TIBET is designed to support accessibility in part by transforming low-level DOM
events and other browser events into a more generalized and accessible set of
Signals.

Adding behavior to a tag is simple in TIBET. Just use the `defineHandler` method
and associate the handler with instances of the tag.

In the example below we define a function to handle notifications of
`UIActivate`, the TIBET signal for control activation, which accepts a TIBET
Signal instance:

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {
    alert('UIActivate');
});
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

With the simple addition above our tag responds to activation with
`alert('UIActivate')`.

Notice that you don't need to set up or tear down observations or do any other
boilerplate coding. All hello:now tags will automatically respond to UIActivate.

### Signal Handlers

To finish our work we need to make our tag update its content in response to
activation. We do that by leveraging data in the Signal instance provided to the
signal handler.

```javascript
APP.hello.now.Inst.defineHandler('UIActivate', function(aSignal) {

    /**
     * @method handleUIActivate
     * @summary Responds to activations of the hello:now tag.
     * @param {TP.sig.Signal} aSignal The UIActivate signal that triggered this
     *     handler to activate.
     */

    var target,
        tag;

    target = aSignal.getTarget();
    tag = TP.wrap(target);

    tag.setContent(new Date().toString());
});
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

In the sample code above, which is a little verbose for clarity, we first access
the signal's target. This is the object that received the initial event, much as
you'd expect from a normal DOM event handler:

```javascript
target = aSignal.getTarget();
```


The next line "wraps" that low-level element in the proper TIBET tag type, in
this case an instance of our APP.hello.now type:

```javascript
tag = TP.wrap(target);
```

The final line leverages one of TIBET's built-in methods to set the content of
the element to the current date/time string:

```javascript
tag.setContent(new Date().toString());
```

With that simple handler definition we've added behavior to all instances of our
custom tag, behavior that can be reused across projects.

# Summary

This document has focused on the central aspects of TIBET development, namely
creating custom tags, styling them, and adding behavior to their associated
types.

There's a _lot_ more to TIBET but hopefully this gives you a sense of how TIBET
development differs from development with a typical Javascript library.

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
the command line and via `:reflect` from within the TIBET shell/Sherpa.

For information on TIBET-related services see <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.


