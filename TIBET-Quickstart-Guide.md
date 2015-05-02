# Introduction

First, thank you for your decision to spend a bit of time trying TIBET!

We know there are a lot of choices in the market for web development tools so
we're grateful you're taking a little time to explore TIBET at ground level.

##### TIBET Is A Framework...

Before digging in you should know that TIBET is a different kind of JavaScript
framework. In fact, TIBET is a true framework in that TIBET code calls you, not
the other way around as you may expect if you've used most JavaScript libraries.

Like Rails, TIBET offers a convention-over-configuration approach to building
web front-ends and applications. These conventions help structure your work,
help keep your code organized, and help TIBET's tools assist you more.

Designed specifically for large-scale Enterprise and Government-class web
applications, TIBET is more like Smalltalk than Scheme, bringing tag-driven
development, advanced OO, and immersive development tools to JavaScript.

##### ...an XHTML5 Framework

As you work through this guide keep in mind that TIBET is an XHTML5 framework.
That means you have all the power of HTML5 at your fingertips while authoring
using slightly stricter XML rules with respect to markup.

Focusing on XHTML5 means TIBET can offer better tooling support, the ability to
integrate with any form of XML (not just SVG and MathML), and the ability to
share tags more effectively across a much broader set of projects world-wide.


# First Steps

### Installation

You can install TIBET via either `npm` or `git` depending on your needs. The
`npm` installation is much quicker, particularly if you already have Node.js.

If you're installing via `npm` it's simple:
```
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

```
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
vary from project to project depending on that project's specific command addons
and `makefile.js` targets. The content above represents the default list.

You'll be using various commands in the TIBET CLI throughout this guide. The
first of those is designed specifically to help you get up and running quickly.

##### tibet quickstart

The `tibet quickstart` command outputs version-specific instructions on how
to clone, initialize, and start your first TIBET application.

```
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
server we call the TIBET Development Server or TDS. By default the TDS
will use port 1407 so assuming that port isn't busy on your system you can
start the server using 'tibet start' without any parameters:

    $ tibet start
    Starting server at http://0.0.0.0:1407/index.html

Congratulations! Your new TIBET project is running. Open the web address
for your project in an HTML5 browser and you should see text directing you
on how to take the next step in your TIBET journey.

For more info visit http://github.com/TechnicalPursuit/TIBET/wiki.
```
<br/>

We're going to follow quickstart's steps to get our first project started.

##### tibet clone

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

##### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's `package.json` file are loaded and ready.

If you're not familiar with `package.json` it's a file used by `npm` to define a
project and its dependent source code modules. All TIBET dna includes this file.

If you installed TIBET via `npm` you simply use `tibet init`, however if you
installed via `git` you must use `tibet init --link` to initialize properly:

```
$ cd hello
$ tibet init [--link]
Initializing new default project...
installing project dependencies via 'npm install'.
Project initialized successfully.
```
<br/>
Once you enter `tibet init` you should see output saying your project is
initializing and after a short time that your project has initialized
successfully.

Once the project has initialized you have a runnable application. We have two
options at this point. We can load the application's index.html file from the
file system or load it via an HTTP server. We'll do the latter for now.

##### tibet start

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
(You can use `tibet start --port <port>` to change the port number).

##### Booting 'hello'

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

##### Boot Complete

Once your application has booted successfully you should see your application's
default home page content rendered in the window:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">TIBET Home Page</div><br/>

Congratulations! You're running your first TIBET application!

### Quickstart Recap

Let's take a moment and review our steps so far. Here's what we did:

```
$ tibet clone hello
$ cd hello
$ tibet init [--link]
$ tibet start
```
<br/>
Three simple `tibet` commands and we've got a running application, one
with a simple Node.js server and TIBET's client-side framework loaded.

It might not seem like much yet, but there's a lot of power under the hood.

Let's take a peek.


# Infrastructure

We've said TIBET is different. Now we'll start to see just how different and
explore some of the reasons that's important for larger web applications.

### Booting

One of the first things which distinguishes TIBET from traditional JavaScript
libraries is that TIBET literally "boots" into your browser. By that we mean
TIBET loads into `top` and stays there throughout your application's lifecycle.

TIBET is an emphatically "single-page application" framework in the sense that
your code only loads once regardless of how many times you may choose to refresh
your application user interface or screens. That means you can share logic and
data across screens without impacting performance or losing context. With TIBET
you have client-side session state capable of offline operation.

If you look at the bottom of our 'hello' home page you'll see text similar
to 'Hint: You can use Alt-UpArrow to toggle TIBET's boot log or IDE for
display.'

Go ahead and press Alt-UpArrow now. You should see the screen shift to:

---
<img alt="TIBET boot log" src="./images/hello_bootlog.png"/>
---
<div width="100%" align="center">TIBET Boot Log</div><br/>

TIBET includes powerful logging features which are leveraged during application
startup. What we're looking at here is TIBET's boot log, a log of the activity
TIBET performed while starting up and loading your application.

Press Alt-UpArrow again and your should see the UI switch back to your
application's home page, right where we left it, _without reloading_.

What is Alt-UpArrow doing? In this case it's toggling the display of two IFRAME
elements common to every TIBET application: `UIROOT` and `UIBOOT`. `UIROOT` is
where your application UI renders while `UIBOOT` renders during startup.

Keep in mind, _neither of these elements contain your application code_.
All library and application code resides in `top`, keeping it isolated from any
UI reloads, yet shareable across them as our Alt-UpArrow handling
shows.

Collectively these iframes form a key part of what we call TIBET's "framing".

### Framing

Like every web application TIBET applications start out with `index.html`. The
TIBET difference is that you rarely edit this file since it defines
framing to isolate code and data for single-page applications and reduce reload
overhead.

Here's the core of the default `index.html` file:

```
...
<body onload="init()">

<iframe id="UIROOT" frameborder="0"
    src="./node_modules/tibet/lib/xhtml/tp_blank.xhtml"></iframe>

<iframe id="UIBOOT" frameborder="0" src="./html/UIBOOT.xhtml"></iframe>

<script src="./node_modules/tibet/lib/src/tibet_loader.min.js"
    type="text/javascript"></script>

<script type="text/javascript">
//<![CDATA[
function init() {
    TP.boot.launch();
}
//]]>
</script>

</body>
...
```
<div width="100%" align="center">index.html</div><br/>

Here we can see the `UIROOT` and `UIBOOT` iframe elements along with the TIBET
initialization script `tibet_loader.min.js`. This latter file contains the logic
which drives TIBET's configuration and boot sequence via
`TP.boot.launch()`.

You may notice that there are no references to 'hello' or any other
application-specific home page in this framing. That's by design. Your
application home page is determined based on configuration data not hard-coded
references.

##### The Root Page

In rendering our default application home page TIBET leverages the values of two
configuration variables: `project.rootpage` and `project.homepage`.

The first configuration setting, `project.rootpage`, defines the URL to load
into `UIROOT` after booting. This value defaults to `UIROOT.xhtml`, a file whose
content is simple, but indicative of perhaps TIBET's most striking difference:

```
...
<body>
    <tibet:root/>
</body>
...
```
<div width="100%" align="center">UIROOT.xhtml</div><br/>

Not much there is there? Just a single custom tag: `<tibet:root/>`, what we call
the "root tag". As we'll see there's a lot of power in that tag, and in the
TIBET Tag System and framework functionality which support it.


### Tags \< = \> Types

We often say TIBET is "tags all the way down". We're not kidding. From the
moment your application starts running you're running a system whose primary
focus is on processing tags whose implementations are TIBET types.

Tags and their underlying types provide a consistent, reusable, structured way
to assemble your applications and to reuse their components across projects.

##### The Home Page

In the previous section we mentioned there were two configuration variables
whose values were central to rendering your project's home page. The second of
those values, `project.homepage`, is used by `<tibet:root/>`.

The `<tibet:root/>` tag's role is to decide which home page to load and
whether to load it with or without TIBET's browser-based IDE, the Sherpa&#8482;.

By default `project.homepage` resolves to `home.xhtml`, a file you can best
think of as your application's home page. When TIBET processes `<tibet:root/>`
it defaults to loading the content of `home.xhtml` into UIROOT.

If you're starting to suspect the default `home.xhtml` file contains more
custom tags you're right. The default version contains what we call the "app
tag", a custom tag which represents your new 'hello' application in markup.

```
...
<body>
    <hello:app/>
</body>
...
```
<div width="100%" align="center">home.xhtml</div><br/>

The implication of how TIBET organizes your application into a single "app tag"
is that all TIBET applications are inherently reusable and composable.

We can take our `<hello:app/>` tag and use it anywhere, not just as a standalone
application but as a component in a larger-scale application.

###### src/tags

When we cloned the 'default' dna during the first step in creating our project,
TIBET processed those template files to create a default implementation for our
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
just that in an upcoming section but first let's talk configuration.

### Configuration

We mentioned earlier that TIBET makes use of two configuration variables,
`project.rootpage` and `project.homepage`, during its startup sequence. In point
of fact, it makes use of dozens of them during startup and at runtime.

Under the hood of our simple application is a powerful configuration system
based on default values you can alter via the URL, your project's `tibet.json`
file, or the `TP.boot.launch()` command in your project's `index.html` file.

You can create your own configuration values and access them at runtime using
the built-in functions `TP.sys.cfg()` and `TP.sys.setcfg()`. You can also manage
them from the command line via `tibet config`.

You can view the entire list of configuration values using `tibet config`:

```
$ tibet config
...
...
lots.o.stuff
...
...
```
<br/>
TIBET's configuration data is leveraged not only by the client framework but by
the TIBET Development Server and TIBET's CLI as well, meaning you have complete,
consistent, control over the entire TIBET stack's configuration settings.


### Infrastructure Recap

Our simple application already provides a significant amount of functionality.

Thanks to the boot system our application can boot from HTTP servers,
application caches, the file system, even CouchDB, all without code changes.
It can share code and data across screens without losing context. It can run
offline.

Thanks to the framing our application can leverage browser-based tools that let
us view system information like the boot log or, as we'll see a bit later on,
that let us work directly on our application while it runs without the need to
reload.

By focusing on tags our development process can proceed top-down, helping us
focus on what we want to see and how we want it to react to the user. In essence
you start from an "executable wireframe" and work your way down. Since our
application itself is a tag we can use it in larger applications with ease.

Underneath it all we've got a powerful configuration system in place to let us
control how the system boots, logs, responds to events, handles the differences
between development, test, and production environments, and much more.

And we haven't written a single line of code.

Let's do that next...

# Tag Authoring

When our application booted we were presented with default content as rendered
by our app tag `<hello:app/>`:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">hello:app content</div><br/>

### The "App Tag"

As our default page content states, we start out looking at the content
of the file `src/tags/APP.hello.app.xhtml`. Let's edit that file to contain
something else, something more suitable to a programming introduction:

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">APP.hello.app.xhtml</div><br/>

There's our single line of code...or markup actually...to create Hello World!

In the edit above we see an `<h1/>` tag with the addition of a prefixed
attribute `tibet:tag="hello:app"`. This attribute helps TIBET to map back to the
originating tag type for event handling and other processing.

With our new edits in place we can now reload to see our changes. Switch back to
your browser and reload. After a moment or two you should see:

---
<img alt="TIBET boot log" src="./images/hello_world.png"/>
---
<div width="100%" align="center">Hello World!</div><br/>

Congratulations! You're now a TIBET developer!

Seriously though, that process, the process of editing a tag to change
your application, is central to a lot of TIBET development.

So how did TIBET know to render that particular file? After all it doesn't
appear in `index.html`, `UIROOT.xhtml`, or `home.xhtml`, the pages we've seen so
far. The answer lies in the "other half" of every tag...the tag's type.

### The "App Tag", Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from most
tag-based systems is that in TIBET all tags, even built-in tags, have types
associated with them; types which control how tags render, respond to events,
and perform other common tasks such as accessing their value or binding to data.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for the type associated with it to determine how to
render it. Tag rendering is always managed by a tag type.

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

TP.core.TemplatedApplicationTag.defineSubtype('APP.hello:app');

/*
 * For information on how to expand the functionality in this type visit:
 *
 * https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Quickstart-Guide
 */
```
<div width="100%" align="center">APP.hello.app.js</div><br/>

If we look closely we'll see that there's only one line of code here:

```
TP.core.TemplatedApplicationTag.defineSubtype('APP.hello:app');
```
<br/>

This line makes use of TIBET's `defineSubtype` method, creating our
tag as a subtype of `TP.core.TemplatedApplicationTag`. As you may have guessed,
the "Templated" in that name is why we render using a template.

Naming conventions in TIBET dictate that unless we map the template to another
location the content should be found in `APP.hello.app.xhtml` so editing that
file automatically results in new content being rendered.

### Tag Refactoring

Now that we've seen both a tag template and a tag type let's try to refactor our
Hello World! `<h1/>` into a more specific tag. A simple example perhaps, but
a common pattern in TIBET where we factor reusable functionality into tags.

##### \<hello:world/\>

We're going to create a new custom tag, a `<hello:world/>` tag, which will
render 'Hello World!' anywhere we use it.

###### Template

To create our new tag let's start by copying our current `<hello:app/>` tag
template to `APP.hello.world.xhtml`:

```
$ cd ~/tmp/hello/src/tags
$ copy APP.hello.app.xhtml APP.hello.world.xhtml
```
<br/>

Now we need to make a minor adjustment to the template content since it
currently says the tibet:tag is hello:app. We're going to change that to
hello:world:

```
<h1 tibet:tag="hello:world">Hello World!</h1>
```
<div width="100%" align="center">APP.hello.world.xhtml</div><br/>

###### Type

With our template in place we need to create a type, a templated type in
particular, that can serve to handle activity for our new tag. TIBET
provides a nice supertype for this purpose, `TP.core.TemplatedTag`.

```javascript
/**
 * @type {APP.hello.world}
 * @synopsis A custom tag to render 'Hello World!' of course.
 */

TP.core.TemplatedTag.defineSubtype('APP.hello:world');
```
<div width="100%" align="center">APP.hello.world.js</div><br/>

###### Package Config

The final step is to let TIBET know we need our type to load on startup.

When TIBET boots it uses what we call package configurations to decide what
files to load. These configurations are usually found in a special directory
in your project named `TIBET-INF/cfg`.

Application assets are typically configured in the file `app.xml` whose
configs can then be referenced by other packages tuned for whichever
environment you want to run: development, test, production, etc.

To add our new tag type to the asset load list find the `<config/>`
element id'd as `app_img` and add an entry to it for `APP.hello.world.js`:

```
<config id="app_img">
    ...
    <script src="~app_src/tags/APP.hello.world.js" />
</config>
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

The nice thing about having external configuration metadata is TIBET reuses
this asset metadata to drive linting, minification, unit testing, and other
tasks. It also allows us to create customized load packages for different use
cases.

To make configuration management easy TIBET's CLI includes commands to help
identify missing resources, update project packages, create minified packages,
map resources into your HTML5 cache manifest, and more. TIBET's package system
is another one of those powerful features under the hood.

##### \<hello:app/\>

Once we have our `<hello:world/>` tag we can edit our `<hello:app/>`
template `src/tags/APP.hello.app.xhtml` and tell it to render our new custom tag
instead of the `<h1/>`. In fact, we can use more than one, just for fun :).

NOTE: Due to a problem with GitHub's markdown rendering the content below does
not reflect that our five tags currently require an enclosing `<div/>` element.
In your copy be sure to put a `<div/>` around the five tags below:

```
<hello:world/>
<hello:world/>
<hello:world/>
<hello:world/>
<hello:world/>
```
<div width="100%" align="center">APP.hello.app.xhtml</div><br/>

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

##### `<hello:now/>`

To create a simple example let's build another custom tag, this time one that
outputs the current date/time when it renders. We'll call this tag
`<hello:now/>`.

###### Tag Type

Given that we want a tag named `<hello:now/>` we follow TIBET's naming
conventions and edit `APP.hello.now.js` in our project's `src/tags` directory,
giving it the following content to get started:

```javascript
/**
 * @type {APP.hello.now}
 * @synopsis A custom tag to render the current date/time
 */

TP.core.CompiledTag.defineSubtype('APP.hello:now');
```
<div width="100%" align="center">src/tags/APP.hello.now.js</div><br/>

Much as we did with our `<hello:world/>` tag we use one line of code to get
started. This time we use `TP.core.CompiledTag` as our supertype.

###### Package Config

Before we make any other changes to our tag type let's update our package
configuration to ensure our new type will be loaded on startup:

```
<config id="app_img">
    ...
    <script src="~app_src/tags/APP.hello.now.js" />
</config>
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

###### Consuming Tag

To view our results we need to actually use our tag somewhere. To keep things
simple let's add it to our `<hello:app/>` tag template so we get both
`<hello:world/>` and `<hello:now/>` output in our home page.

As mentioned earlier, TIBET currently requires a single root element in
templates, typically a `<div/>`, so be sure to put one around the following
content:

```
<hello:world/>
<hello:now/>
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

We said early on that TIBET was a true framework meaning TIBET 'calls you',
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
stub to do just that, to call "the next method" up the inheritance/lookup chain.

Since we subtyped `TP.core.CompiledTag` that type will be checked for an
implementation of `tagCompile` and the search will continue up through the type
hierarchy until an implementation is found.

If you're used to languages or other JavaScript libraries that previous
statement should give you pause. Types don't usually inherit behavior and we're
in a type method, not an instance method, and yet inheritance works.

That's another powerful feature of TIBET. In TIBET inheritance works not just
for instance methods but for type and local methods as well. You also have
access to a powerful traits subsystem for mixing in properties and behavior.

##### Line 4

```javascript
});
```
<br/>

Close method body, close `defineMethod` parameter list, end statement.

Done.

If we save this and reload our application we'll see the same result as before,
a link with our tag name which tells us to update the tagCompile method, but now
it's our supertype talking.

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
<div width="100%" align="center">~lib\_css/master.css</div><br/>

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
application content moves off the left edge of the browser. (Note that when you
use the Sherpa&#8482; manual reloads like this are not required).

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

...

# Tag Data

...


# Feedback

We hope you choose TIBET for your project(s) but if not, please take a moment and <a
href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20think%20TIBET%20needs%20...%0A%0A%0AThanks!%0A%0A">tell
us what we can do to improve</a> so TIBET is a better fit in the future.

# Related Reading

We've covered a lot of topics at a general level in this introduction. Here's a
short list of documents which give you a deeper look at the topics we've
introduced.

### A Little Context Goes A Long Way

These documents provide invaluable context for understanding TIBET:

- [The Origins Of TIBET](www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf) -
  The technical and organizational challenges that have driven TIBET's design;
challenges like scaling development hiring.

- [The Axes Of TIBET](www.technicalpursuit.com/docs/TheAxesOfTIBET.pdf) -
A discussion of architecture vs. authoring model and their impact on how web
frameworks, including TIBET, are evolving.

- [The Zen Of TIBET](www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) -
TIBET's design priorities and philosophy. If you're a developer and you're only
going to read one whitepaper make it this one.


### First Steps

- The TIBET README: Installation instructions.
- The TIBET CLI: A complete command line overview.

### TIBET Basics

- TIBET Booting:
- TIBET Framing:
- The Tag System:

### Authoring Essentials




### More...

The rest of <a href="https://github.com/TechnicalPursuit/TIBET/wiki"
target="_blank">TIBET Wiki</a> provides extensive tutorials, screencasts,
whitepapers, and other conceptual and design documentation for TIBET.

API documentation is generated from within TIBET itself via `tibet reflect` at
the command line and via `:reflect` from within the TIBET shell/Sherpa.

For information on TIBET-related services see <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.


