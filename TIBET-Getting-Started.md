First, thank you for your decision to spend a bit of time trying TIBET!

We know there are innumerable choices in the market for web development tools so
we're grateful you're taking a little time to explore TIBET at ground level.

If, after working through this guide, you choose TIBET, that's awesome.
If not, we'd ask you to spend a tiny bit more time and <a
href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20think%20TIBET%20needs%20...%0A%0A%0AThanks!%0A%0A">tell
us what we can do to improve</a> so you might be able to use TIBET for a future
project.

##### TIBET Is A Framework, Not A Library

Before we dig in you should know that TIBET is a different kind of JavaScript
framework. In fact, TIBET is a true framework in that TIBET code calls you, not
the other way around as you may expect if you've used most JavaScript libraries.

Like Rails, TIBET offers a convention-over-configuration approach to building
web front-ends and applications. These conventions help structure your work,
help keep your code organized, and help TIBET's tools assist you more.

Designed specifically for large-scale Enterprise and Government-class web
application development, TIBET is more like Smalltalk than Scheme, bringing
advanced OO support and immersive development tooling to JavaScript.


##### A Little Context Goes A Long Way

You're welcome to skip right to coding your way through this guide but to get
the most out of your time we highly recommend reading through our whitepapers.
These documents provide invaluable context for the content that follows.

- [The Origins Of TIBET](www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf) -
  The technical and organizational challenges that have driven TIBET's design;
challenges like scaling development hiring.

- [The Axes Of TIBET](www.technicalpursuit.com/docs/TheAxesOfTIBET.pdf) -
A discussion of architecture vs. authoring model and their impact on how web
frameworks, including TIBET, are evolving.

- [The Zen Of TIBET](www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) -
TIBET's design priorities and philosophy. If you're a developer and you're only
going to read one whitepaper make it this one.

Ok, with all that out of the way let's get started with TIBET.

# First Steps

You read at least one whitepaper right? Good. On with the show.


### Installation

You can install TIBET via either `npm` or `git` depending on your needs.

If you're installing via `npm` it's simple:
```
npm install -g tibet
```
<br/>
If you're installing via `git` see the instructions in <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET#installation">the TIBET
README</a>.

Once you have TIBET installed the `tibet` command gives you access to a wide
range of tools to help streamline your development workflow. We'll look at
perhaps the most important of those commands next.

### Getting Help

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
and makefile.js targets. In this case we're viewing the default list.


### Quickstart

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

We're going to follow those steps next to get our first project started.

##### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. Normally you provide a
directory name as the target and this becomes your new project's name.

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
In this example TIBET has cloned the dna template named 'default' and created a
new 'hello' directory containing the files for our 'hello' project.

##### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's package.json file are loaded and ready.

NOTE: if you installed TIBET via `git` you MUST use `tibet init --link`.

```
$ cd hello
$ tibet init
Initializing new default project...
installing project dependencies via 'npm install'.
Project initialized successfully.
```
<br/>
If all goes well you'll see output saying your project has successfully
initialized. With our project initialized we're almost there...

##### tibet start

The 'default' dna we cloned includes code for running the TIBET Development
Server or TDS. The TDS is a Node.js Express-based server used for simple
projects and to provide server-side tooling support for TIBET's Sherpa IDE.

_TIBET does NOT require you to run the TDS_. You can run TIBET with any
HTTP-accessible server, or directly from the file system if you desire. We
provide the TDS for convenience and as a starting point for creating
Node.js applications.

To start the server use `tibet start`:
```
$ tibet start
Starting server at http://0.0.0.0:1407/index.html
```
<br/>
By default the TDS uses port 1407 so you should see a message that the server
has started on that port. Use --port to change the value as needed.

##### Booting 'hello'

The final step in our project startup is to open our project's index.html file
from a supported browser (TIBET supports most modern HTML5 browsers).

Enter the url http://127.0.0.1:1407 in a supported browser and hit return. You
should see TIBET begin its startup sequence. TIBET is designed to load once per
application so you'll only see this screen once during application startup.

TIBET loads in phases which include checking the browser, loading configuration
data, importing the library, importing your code, and so on. The current phase
is reflected in an icon/status update at the top of the screen. Current boot
progress is displayed in a progress bar at the bottom:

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

Congratulations! You're running your first TIBET application. TIBET's equivalent
of "Hello World" as it were.

### Quickstart Recap

Let's take a moment and review where we are. Here's what we did:

```
$ tibet clone hello
$ cd hello
$ tibet init
$ tibet start
```
<br/>
Three simple `tibet` commands and we've got a running application, one
with a simple Node.js server and TIBET's client-side framework loaded.

Next we'll take a little closer look at what's behind our work so far.

# TIBET Basics

We'll get to updating our application home page content shortly, but before we
do it's important to understand a bit more about how TIBET really works. We've
said TIBET is different. Now we'll start to see just how different.

### Booting

One of the first things which distinguishes TIBET from traditional JavaScript
libraries is that TIBET literally "boots" into your browser. By that we mean
TIBET loads into `top` and stays there throughout your application's lifecycle.

TIBET is an emphatically "single-page application" framework in the sense that
the library and your application code load once regardless of how many times you
may choose to refresh your application user interface or screens.

If you look back at the bottom of our 'hello' home page you'll see text similar
to 'Hint: You can use Alt-UpArrow to toggle TIBET's boot log or IDE for
display.'

Go ahead and use Alt-UpArrow now. You should see the screen shift to:

---
<img alt="TIBET boot log" src="./images/hello_bootlog.png"/>
---
<div width="100%" align="center">TIBET Boot Log</div><br/>

What we're looking at here is TIBET's boot log, a log of the activity TIBET
performed while starting up and loading your application. In this content you
see the primary phases, their execution times, and a summary line.

Press Alt-UpArrow again and your should see the UI switch back to your
application's home page, right where we left it, _without reloading_.

What is Alt-UpArrow doing? In this case it's toggling the display of two IFRAME
elements common to every TIBET application: UIROOT and UIBOOT. UIROOT is where
your application UI renders while UIBOOT renders during startup.

Keep in mind, _neither of these iframe elements contain your application code_.
All library and application code resides in `top`, keeping it isolated from any
iframe UI reloads, yet shareable across them as our Alt-UpArrow handling
shows.

Collectively these iframes form a key part of what we call TIBET's "framing".

### Framing

Like every web application TIBET applications start out with index.html. The
TIBET difference is that you almost never edit this file since it provides
framing to isolate code for single-page applications. This framing is TIBET
difference #2.

Here's the core of the default index.html file:

```
<body onload="init()">

<iframe id="UIROOT" frameborder="0"
    src="./node_modules/tibet/lib/xhtml/tp_blank.xhtml"></iframe>

<iframe id="UIBOOT" frameborder="0" src="./html/UIBOOT.xhtml"></iframe>

<script src="./node_modules/tibet/lib/src/tibet_init.min.js"
    type="text/javascript"></script>

<script type="text/javascript">
//<![CDATA[
function init() {
    TP.boot.launch();
}
//]]>
</script>

</body>
```
<div width="100%" align="center">index.html</div><br/>

Here we can see the UIROOT and UIBOOT iframe elements along with the TIBET
initialization script tibet\_init.min.js. This latter file contains the logic
which drives TIBET's baseline configuration and boot sequence via
TP.boot.launch().

You may notice that there are no references to 'hello' or any other
application-specific home page this framing. That's by design. Your
application home page is determined based on configuration data not hard-coded
references.

In rendering our default application home page TIBET leverages the values of two
configuration variables: project.rootpage and project.homepage.

The first configuration setting, project.rootpage, defines the URL to load into
UIROOT after booting. This value defaults to 'UIROOT.xhtml', a file
whose content is simple, but indicative of perhaps TIBET's most striking
difference:

```
<body>
    <tibet:root/>
</body>
```
<div width="100%" align="center">UIROOT.xhtml</div><br/>

Not much there is there? Just a single custom tag: \<tibet:root/\>, what we call
the "root tag". As we'll see there's a lot of power in that tag, and in the
TIBET Tag System and framework functionality which support it.


### Tags \< = \> Types

We often say TIBET is "tags all the way down". We're not kidding. From the
moment your application starts running you're running a system whose primary
focus is on processing tags whose implementations are found in TIBET types.

Tags and their underlying types provide a consistent, reusable, structured way
to assemble your applications and to reuse their components across projects.

In the previous section we mentioned there were two configuration variables
whose default values were central to rendering your project's home page.
The second of those values, project.homepage, is used by \<tibet:root/\>.

The \<tibet:root/\> tag's role is to decide which home page URL to load and
whether to load it with or without TIBET's browser-based IDE, the Sherpa&#8482;.

By default the project.homepage value defaults to 'home.xhtml'.

At this point you may suspect the default home.xhtml file contains custom
tags and you'd be right. The default version contains what we call the "app
tag", a custom tag which represents your new 'hello' application in markup.

```
<body>
    <hello:app xmlns:hello="urn:app:hello"/>
</body>
```
<div width="100%" align="center">home.xhtml</div><br/>

When we cloned template dna during the first step in creating our project TIBET
updated several template files to create a default implementation for our
application tag and placed it in our application's tag source directory.

If we look at the content of that directory we see the following:

```
$ ls -C1 src/tags
APP.hello.app.js
APP.hello.app.xhtml
...
```
<br/>
There's our application tag type and its associated xhtml template. If we were
to open that template file in an editor we'd see our current page content.

With that knowledge we can move on to developing our application.

# Authoring Basics

When our application booted we were presented with default content as rendered
by our `<hello:app xmlns:hello="urn:app:hello"/>` tag:

---
<img alt="TIBET default home page" src="./images/hello_startup.png"/>
---
<div width="100%" align="center">hello:app content</div><br/>

### The "App Tag"

As the previous screen content states, by default we're looking at the content
of the file `src/tags/APP.hello.app.xhtml`. Let's edit that file to contain
something else, something more suitable to a Getting Started Guide:

```
<h1 tibet:tag="hello:app">Hello World!</h1>
```
<div width="100%" align="center">APP.hello.app.xhtml</div><br/>

TIBET is an XHTML5 framework. That means you have all the power of HTML5 at your
fingertips but you leverage the stricter XML rules with respect to markup. This
is essential to long-term sharing of tags between projects without conflict.

In the edit above we see an XHTML5 `<h1/>` tag with the addition of a
prefixed attribute `tibet:tag="hello:app"`. This attribute helps TIBET to map
back to the originating tag for event handling and other processing.

With our new edits in place we can now reload to see our changes. Switch back to
your browser and reload. After a second or two you should see:

---
<img alt="TIBET boot log" src="./images/hello_world.png"/>
---
<div width="100%" align="center">Hello World!</div><br/>

Congratulations! You're now a TIBET developer!

Seriously though, that process, the process of editing a tag template to change
your application, is central to a lot of TIBET development.

We'll dig a lot deeper into our tag template shortly but first let's take a step
back and answer the question of how TIBET knows to render that template in the
first place. After all, we never directly mention that template file anywhere.

### The "App Tag", Part Deux

Tag-based development isn't unique to TIBET. Where TIBET differs from most
other approaches is that in TIBET all tags, even built-in HTML5 tags, have types
associated with them, types which control how tags render, respond to events,
and perform other common tasks such as value access and data binding.

When TIBET renders the content of `home.xhtml` it detects the existence of our
`<hello:app/>` tag and looks for the type associated with it.

As a convention-driven system TIBET uses strict naming conventions to map tags
to their controlling types. For `<hello:app/>` that convention dictates a
type name of `APP.hello.app` and a default file name of `APP.hello.app.js`.

```javascript
/**
 * @type {APP.hello.app}
 * @synopsis The root application tag for the application. This type's template
 *     is responsible for the content you see while its methods are responsible
 *     for handling events which reach the application controller (this type).
 */

TP.core.TemplatedApplicationTag.defineSubtype('APP.hello:app');

TP.w3.Xmlns.registerNSInfo('urn:app:hello', TP.hc('prefix', 'hello'));

/*
 * For information on how to expand the functionality in this type visit:
 *
 * https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Getting-Started
 */
```
<div width="100%" align="center">APP.hello.app.js</div><br/>

If we look closely at the source code above we see there are essentially two
lines of code, one which defines a new subtype and on which registers an XML
namespace. These two lines are all that's needed for our app tag so far.

##### Line 1

```
TP.core.TemplatedApplicationTag.defineSubtype('APP.hello:app');
```
<br/>

This line creates our application tag type, naming it 'APP.hello:app'. That name
is synonymous with APP.hello.app but helps reflect that we're defining a tag
type rather than some other type in the APP.hello namespace.

Note that we're using TIBET's `defineSubtype` method and creating our app
tag as a subtype of TP.core.TemplatedApplicationTag. As you may have guessed,
the "Templated" in that supertype name is why we render a template.

##### Line 2

```
TP.w3.Xmlns.registerNSInfo('urn:app:hello', TP.hc('prefix', 'hello'));
```
<br/>

In this second line we're defining an XMLNS prefix of 'hello' to support our new
application's custom tag set. The first tag in that namespace is our application
tag itself, `<hello:app/>`.


### Tag Refactoring

Now that we've seen both a tag template and a tag type let's try to refactor our
output of Hello World! for reuse in other application contexts.

##### \<hello:world/\>

We're going to create a new custom tag, a `hello:world` tag which will render
Hello World! anywhere we use it. A simple use case perhaps, but a common pattern
for development where we factor useful XHTML5 into reusable tags.

###### Template

To create our new tag let's start by copying our current `hello:app` tag
template to APP.hello.world.xhtml since it renders what we want:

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
particular, that can serve to handle activity for our new tag. TIBET's dna
provides a nice supertype for this purpose, APP.hello.templated:

```javascript
/**
 * @type {APP.hello.world}
 * @synopsis A custom tag to render 'Hello World!' of course.
 */

APP.hello.templated.defineSubtype('hello:world');
```
<div width="100%" align="center">APP.hello.world.js</div><br/>

###### Package Config

The final step is to let TIBET know that we need this type to load on startup.
We do that by updating one of TIBET's package configuration files, in this case
the file TIBET-INF/cfg/app.xml in your project directory.

Find the \<config/\> element id'd as 'app\_img' and add an entry to it for the
file we want to load (APP.hello.world.js). In the example below we make that
entry below the one for our new type's supertype to avoid load issues:

```
<config id="app_img">
    <script src="~app_src/tags/APP.hello.app.js" />
    <script src="~app_src/tags/APP.hello.compiled.js" />
    <script src="~app_src/tags/APP.hello.templated.js" />
    <script src="~app_src/tags/APP.hello.world.js" />
</config>
```
<div width="100%" align="center">TIBET-INF/cfg/app.xml</div><br/>

Any time we add new resources to our project we need to tell TIBET to load them.
The TIBET CLI includes commands to help you identify missing resources and to
update your project configuration to help with this task.

With our new type defined and added to the load package we can update our
application tag to make use of it.

##### \<hello:app/\>

Now we can edit `src/tags/APP.hello.app.xhtml` and tell it to render our new
custom tag instead of the `<h1/>`. In fact, put in more than one. We'd show you
all five here...but GitHub can't render it, \<pre\> or not. Sigh...

```
<div>
    <hello:world/>
    ...
    ...
    ...
    ...
</div>
```
<div width="100%" align="center">APP.hello.app.xhtml</div><br/>

If you reload your application in the browser you should again see Hello World!,
but this time it's being drawn by a reusable tag several times:

---
<img alt="TIBET import screen" src="./images/hello_alot.png"/>
---
<div width="100%" align="center">Hello A Lot</div><br/>

.


# Related Reading

We've covered a lot of topics at a general level in this introduction. Here's a
short list of documents which give you a deeper look at the topics we've
introduced.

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


