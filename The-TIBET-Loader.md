The TIBET Loader is a manifest and reflection-driven application and
component loader. The Loader, aka the "Boot System", reads a TIBET manifest
file whose semantic tags define your application components and
parameters. Using information in your manifest file the Loader will
launch your application using the most efficient approach possible.

The TIBET Loader does much more than a typical "script loader".

While loading your application modules is a key aspect of the Loader's
job the Loader also manages a number of other tasks related to booting
your application. These include providing common startup logic, ensuring
components are cached properly for offline operation, and supporting a
variety of configuration parameters controlling your application.

Specific goals of the Loader include:

- Supporting parallel loading of code from multiple sources without
  requiring servers or network connectivity.
- Providing startup infrastructure including supported platform checks,
  boot progress, and login support.
- Remaining forward-compatible such that modules of various formats (AMD,
  CJS, Harmony) can be loaded.


<a name="zero" href="#"></a>
### Zero Server




### Application Images


### Application Change Sets





!!! TODO !!! Add TODO's for all the Figure's that we keep in the flow.

!!! TODO !!! Update template discussion to fit multiple templates.

!!! TODO !!! Move Project Creation to front of this. More "Tutorial" order.
!!! TODO !!! Move "simplest possible tibet.xml" to the front. Drill down.

!!! TODO !!! TIBETParameters.js as a file no longer exists. Update.









# TIBET Modules




### Module Loading: A Brief History

In the beginning there was the `script` tag. Developers would place
`script` elements in their HTML pages and the browser would load them as
it encountered them. And for a while that worked just fine.

As web sites began to evolve into web applications the number of scripts
being loaded started to increase and developers started combining code
from multiple libraries. Or they tried to anyway. Without a clean way to
modularize code developers often struggled to manage code between
libraries and find ways to avoid naming collisions.

##### The JavaScript Module Pattern

A de-facto standard for modularizing JavaScript started to arise, which
is outlined very effectively at <a
  href="http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html"
target="_blank">www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth</a>.

In short, JavaScript developers were encouraged to put their code into a form
similar to:

```
(function() {
  // Everything here is function-scoped (provided 'var' is used).
  // Globals are still visible/accessible or can be defined as needed.
}());
```

As the content of the previously mentioned link outlines there are a
number of variations on this basic pattern regarding private-vs-public
properties, exports, etc. but the core pattern remains.

##### The Rise Of The Script Loader

The JavaScript module pattern solves a number of issues regarding
visibility and potential collision between modules. And that's a good
thing. But it doesn't solve problems regarding module dependencies
or problems related to loading modules from multiple sources such as
CDNs. Script-loaders rose largely to address these issues.

Script-loaders come in a variety of forms but they all share a need for
information on module dependencies.

To address the need for expressing module dependencies two primary
variations arose, one specific to synchronous loading on the server
via a `require` function, and one focused on asynchronous loading which
uses `describe`.

These variations, as well as proposed changes to the JavaScript language
itself in support of modules, are covered in depth in <a
href="http://addyosmani.com/writing-modular-js/"
target="_blank">addyosmani.com/writing-modular-js</a>, an excellent
overview of AMD, CommonJS, and Harmony modules.

A brief syntax summary is provided below.

##### CommonJS

The CommonJS approach is well-suited to use on the server where
synchronous loading via built-in IO is efficient.

The API is defined by three things: a `require` function, an `exports`
variable, and a `module` variable.

```
/**
 * Loads the module identified by moduleId and returns a handle to it.
 * @param {string} moduleId The name/id of the module to load.
 * @return {Object} Returns the exported module object for moduleId.
 */
require(moduleId);
```

Modules loaded by require don't have to follow any particular form, but
they are required to place any public exports on a property of that name
which is provided by the implementation:

```
// This file doesn't have to be in any particular format such as the
// JavaScript module pattern. It just has to use `exports` to export API.
exports.foo = function() {
  console.log('Foo!');
};

// Doesn't hurt to ensure module.id is set.
module.id = "WeNeedThis";
```

Using `require` is relatively trivial.

Assuming the code for your dependency is in the proper location you can
use `require` as follows:

```
var needed = require('WeNeedThis');
needed.foo();   // Invoke exported functionality from the WeNeedThis module.
```


##### Asynchronous Module Definition (AMD)

The AMD specification revolves around a `define` function which allows you to
define modules which can be loaded asynchronously. The API for `define` is
overloaded in that the first two parameters are optional.

###### define()

The `define` function is used to define modules and their dependencies:

```
/**
 * @param {string?} moduleId Optional moduleId.
 * @param {Array.<string>?} dependencies, Array of module names this module depends on.
 * @param {Function} moduleFunc The function whose execution defines/installs the
 *     module. Note that this function should take parameters which map to the
 *     dependencies (in order) and return a reference to the module object defined.
 */
define(moduleId, dependencies, moduleFunc);
```

You can invoke `define` in any one of several forms:

```
// Anonymous define, no dependencies:
define(function() {
  return {
    'foo': function() {
      console.log('Foo!');
    }
  };
});

// Anonymous define with dependencies:
define(['logger'], function(logger) {
  return {
    'foo': function() {
      logger.log('Foo!');
    }
  };
});

// Named define with dependencies:
define('WeNeedThis', ['logger'], function(logger) {
  return {
    'foo': function() {
      logger.log('Foo!');
    }
  };
});
```

If the dependencies argument is omitted the specific AMD loader can
_optionally_ scan the code for `require` statements. This is only done
when the first argument to the moduleFunc is literally `require` meaning
the `require` function is a local function passed in to `define`.

```
define(['require'], function(require) {
});

define(function(require, exports, module) {
});
```

###### require()

In the AMD ecosystem `require` is used in a slightly different fashion
from its use within CommonJS. In AMD `require` is used to load dynamic
dependencies, those which can't be defined explicitly in the second
argument to `define`.

The AMD `require` API has two variants:

- require(String)
- require(Array, Function)

As you can see, the require(String) variant has a lot of caveats, the
primary being that it doesn't actually dynamically load the requested
module, it can only patch in a reference to an already-loaded one:

```
/**
 * Synchronously return a reference to the module object referenced by
 * moduleId. If the requested module hasn't been loaded already this
 * call MUST throw an error per the spec.
 * @param {string} moduleId The name of the module to load. Resolution
 * of this moduleId is absolute, not relative.
 * @throw Error Throws an Error if the module isn't already loaded.
 * @return Object Returns the module export for the moduleId provided.
 */
require(moduleId);
```

An example call might be:

```
define(function(require) {
  var x = require('x');
})
```

The require(Array, Function) variant is asynchronous and more suited to
a pure AMD approach:

```
/**
 * Asynchronously load dependencies, then invoke callback function.
 * @param {Array.<string>} dependencies, Array of module names the
 *     callback functionality depends on.
 * @param {Function} callback A callback invoked upon loading of all
 *     dependencies. The specific modules named are passed as parameters in the
 *     order named.
 * @throw Error Throws and Error if the dependencies can't be loaded.
 */
require(dependencies, callback);
```

When your module's dependencies may vary you can leverage `require` to
load computed dependencies:

```
define(function(require) { 
  ...
  require(['x', 'y'], function(x, y) {
    // 'x' and 'y' are loaded and available.
  }); 
});
```

The introduction of new proposed API for JavaScript in the Harmony
specification makes both of these approaches obsolete.

##### Harmony Modules

In Harmony the proposal is to add new keywords to the language which
handle `module`, `import`, and `export` definitions for you. These
keywords operate independently of any particular file format so you
don't need to use the JavaScript module form, `define`, `require`, or
`exports` as in CommonJS or AMD.

To define a 'Foo' module which exports a 'foo' object:

```
module Foo{
  export var foo = {
    log: function() {
      console.log('Foo!');
    }
  };
}
```

In the consumer of module 'Foo':

```
import foo from Foo;
foo.log();
```

As you can see, there's no special format to the files per se, just use
of the `module`, `import`, and `export` keywords.


### The TIBET Module Format


CommonJS wrapper:

```
require();
exports.foo = foo;
module.id = 'foo';
```


AMD wrapper:

```
describe(name, deps, func(dep1, dep2, ...) { ... });
```


Harmony wrapper:


```
module foo {
  import bar;

  export baz = {
    'blah': function() { console.log('Blah!') }
  };
}
```


```
// The loader itself is running from TMK via:
(function() {

  var T = {};

  T.module = function(localName, manifestName) {

    // Note that 'this' points to 'T' object here.

  };

  T.module('sys', moduleRef);



  loadAllTheThings: function() {
    
  });
...

  loadAllTheThings(list);

  // Export T.
  return T;
}());
```






... from here down is content from old Boot System Guide ...


# Startup Basics

Typical web applications have a root directory found at the document root of a
web server. For example, an Apache-hosted timecard application might be rooted
at /usr/local/apache/htdocs/timecards.

Within that directory might be a number of things, but J2EE environments --
which are often the deployment targets for HTTP-based TIBET applications --
require a WEB-INF directory which contains many of the application's core
elements. A second requirement of J2EE applications is that there be a web.xml
file in the WEB-INF directory. This provides the application with a known
"bootstrap" file location. Once that bootstrap file is found it can direct the
rest of the boot process.

TIBET takes its inspiration from the J2EE model and places all TIBET
application components in a directory named TIBET-INF and requires a tibet.xml
configuration file to exist in that directory.

For TIBET applications the existence of these two elements, the TIBET-INF
directory and the tibet.xml file, is critical. When your application starts up,
TIBET must be able to find these two elements or the application launch process
will end immediately.

As you may have read in the TIBET Installation Guide, TIBET doesn't require you
to do HTTP-based development or deployment, so it's not a requirement that you
place your TIBET application in a web-accessible directory. Nevertheless, even
when you're building a standalone file-based TIBET application, you'll still
use the TIBET-INF directory and tibet.xml configuration file as the anchor
points that help TIBET configure and boot your application.

Using this model makes your TIBET application code flexible, "relocatable", and
easy to integrate with other web-based products. Simply zip up the TIBET-INF
directory and unzip it in the target location and your TIBET-specific
functionality is ready to use.

### The "template" Application

When launching a browser-based application there are a number of things that
can "go wrong". The user might be in an unsupported browser. They might have
JavaScript turned off. They may respond inappropriately to a login screen. Or
there might be a configuration or software problem. To help with these issues
TIBET ships with a pre-configured "template" you can clone to get started.

TIBET's application template provides sample pages for common application
configurations along with logic built into the pages which will route the user
to the appropriate page in case of any problems. The application template also
provides a set of subdirectories we've found helps to keep your application
components organized for easy development and maintenance.

##### Directory Layout

Before we look over the specific page templates let's take a quick look at the
overall directory layout. The TIBET template application
(${TIBET\_HOME}/doc/template) has the following structure:

```
${APP_ROOT}       // e.g./usr/local/apache/htdocs/timecards
  index.html      // the application's startup page
  favicon.ico     // the application's bookmark "favicon"
  TIBET-INF       // the application's component directory
    cfg           // application config files
    css           // cascading style sheets
    dat           // local data file cache
    help          // application help files
    html          // HTML page templates
    img           // image resources
    lib           // boot scripts and add-ons
    log           // disk-based logs
    src           // source code files
    tmp           // compiled page cache
    xml           // XML page templates
    xsl           // application XSLT files
    tibet.xml     // TIBET configuration file
```

None of these directories is required, but there are several that map to
configuration parameters that TIBET uses including the cfg, log, and tmp
directories.

We'll discuss configuration parameters in more detail later. For now just be
aware that you can alter this structure as you see fit -- provided you update
your tibet.xml file to tell TIBET where to find and store configuration files,
caches, logs, etc.

##### Page Templates

As the previous directory structure shows, the TIBET-INF directory contains the
entire TIBET portion of your application, with only an "application startup"
page in the top-level application directory. This is typically index.html since
that page is the "default page" for many web servers.

From a TIBET perspective your application's "startup page" is the page the user
opens to get things going while the "home page" is the page displayed after all
your code has been loaded. The home page is defined in the tibet.xml file, but
before you see that page TIBET may have routed you to one of several other
pages in the application template based on conditions in the user's browser.

The template's pre-configured pages include:
```
template_ie.html             // sample home page for IE
template_moz.html            // sample home page for Mozilla/Firefox
tp_blank.html                // blank placeholder page
tp_bugs.html                 // "there was a bug" page
tp_cfg.html                  // application boot page
tp_login.html                // simple login page
tp_login_error.html          // login error page
tp_login_help.html           // help page for login
tp_login_prefs.html          // simple preference page
tp_ndx.hta                   // IE Hypertext Application sample
tp_ndx.html                  // application frameset page
tp_nojs.html                 // JavaScript looks disabled page
tp_pause.html                // application startup pause page
tp_splash.html               // splash page, pre-boot
tp_unsupported.html          // unsupported browser page
```

Each of the pages listed here is fully commented to help you update their look
and feel to match that of your application. The important thing is that the
core logic needed to route the user to the right page for the current situation
has already been encoded in these pages for you. You don't have to worry about
how to handle the various issues that might come up during application startup.

### Application Startup

When you open the template application's index.html page the logic encoded
there will route the user to the correct page based on the flowchart shown
below:

```
!!! TODO !!! redo flowchart and insert here. !!!
```

Let's walk through this.


```
Figure 2-1 TIBET Startup Flow (tp_splash.html, template_*.html)
```

As step 1 we presume the user opens index.html, which checks to
see if JS is enabled. If not the page tp\_nojs.html is displayed:

```
Figure 2-2 No JavaScript (tp_nojs.html)
```

If JavaScript is enabled the next check is for a supported browser. If the
user's browser isn't supported by TIBET or by your application the page
tp\_unsupported.html is shown:

```
Figure 2-3 Unsupported Browser (tp_unsupported.html)
```

When you request use of a login page the user is directed to tp\_login.html.
This file serves as a stand-in for a login page you'd display before loading
any application code:

```
Figure 2-4 Login (tp_login.html)
```

In its default form the login page directs the user to tp\_ndx.html, or
tp\_login\_error.html when there's been a login error:

```
Figure 2-5 Login Error (tp_login_error.html)
```

For HTTP-based applications you'll want to update the login page to route
username/password data to your web server for authentication before returning
either of these pages as a login result page.

For file-based applications you can skip the login page and have the index.html
file point directly to tp\_ndx.html so your application starts booting
immediately. We'll look closer at these specific changes a bit later in this
section.

The tp\_ndx.html file sets up a frameset containing 3 frames:

- a "code" frame (top.tibet),
- a "data" frame (top.buffers),
- and a "view" frame (top.ui). 

The first two frames are 0 pixels high so the user is unaware that they exist,
the third is where all your application display will take place. By using a
frameset to load your application code we allow it to remain resident while
your interface content, shown in top.ui by default, can be completely replaced
without affecting your application context.

The code, data, and UI frames are initialized with tp\_cfg.html,
tp\_blank.html, and tp\_splash.html respectively. The tp\_cfg.html file,
containing a reference to the tibet.js boot script, starts booting your code
into top.tibet while the tp\_splash.html page displays interactive boot
progress to the user in top.ui. The data frame, containing tp\_blank.html, is a
placeholder and is normally not used during this process (or in most
applications for that matter).

If there's a configuration error, such as a missing boot script, missing
TIBET-INF directory, or missing (or invalid) tibet.xml file you'll be directed
to the tp\_bugs.html page:

```
Figure 2-6 "Bug Page" (tp_bugs.html)
```

##### Startup Preferences

One of the things you encounter quickly in any application of reasonable
complexity is the need to observe the startup process for errors. The TIBET
Boot System and application template files provide support for a variety of
options to help you with that process.

The most important elements in this process are the startup preferences, which
are normally stored as cookies. You can set these cookies directly from the
tp\_login\_prefs.html page provided with the template. The "prefs" button on
the tp\_login.html page takes you directly to this page.

Startup preferences let you control the visual display model of the application
during launch as well as the level of debugging output provided:

```
Figure 2-7 Startup Preferences (tp_login_prefs.html)
```

In Figure 2-7 you can see the default settings for TIBET application startup.
As shown, you have the option of "normal" boot logging, "debug" level logging,
and "verbose" variations of either. Checking both debug and verbose will
produce an extensive set of messages that can sometimes help you spot a nasty
configuration error. Normally you can leave these debugging flags turned off.

For flexibility, there are 3 display modes to choose from during startup:
console, text, and graphic. In console mode TIBET will boot your application
while writing boot log entries directly to the window. In graphic mode the user
will see a graphical progress bar with supporting text. Counter mode is the
fastest of the boot displays, providing simple text progress updates. Graphical
mode is the default:

```
Figure 2-8 "Graphic" Startup
```

Counter mode counts down the number of elements loaded as the image below,
taken when 19 of 62 files had loaded, shows:

```
Figure 2-9 "Counter" Startup
```

Console mode is the final built-in display option. This is the format you'll
use when you're having trouble with the application startup process. By
checking the debug and/or verbose flags while viewing the tp\_login\_prefs.html
page you can get TIBET to display details about each file it is trying to load
including the various paths it is using for relative file resolution as it
boots.

```
Figure 2-10 "Console" Startup
```

The display above is a standard console display showing the files being loaded
and their status. If any errors occur while loading a file those are displayed
in the console in bold red text. Warnings are displayed in orange text. This
helps you spot errors quickly in larger listings.

As with most everything in TIBET, you can customize the various displays to
meet your specific application requirements without having to reinvent the
entire boot processing engine. You can even replace the visuals with a
completely different mode if you like. As we'll see, most if not all of this
customization can be managed via the tibet.xml file and simple CSS updates.

During the development process it's often useful to pause the application once
all the code has loaded, but before the application's "main()" is called. This
lets you start up a source-level debugger such as Venkman or IE's Script
Debugger before your application processing begins.

To support early-stage debugging the boot system's template comes preconfigured
with a "pause page" that lets you show the boot log and optionally start up the
debugger of your choice:

```
Figure 2-11 Template tp_pause.html
```

When you're running with the default pause page configured you can use the
"start gui" button to signal that the application should complete its startup
processing and display its home page.

Once the home page is displayed your application has officially started and you
can begin the process of evolving the various pages and code to meet your
specific requirements. We'll look at the common elements of that customization
in the next few sections. We start off with creating a new Project.

# Project Creation

In this section we'll walk through the process of creating a new TIBET "Project".

A TIBET project is essentially a directory containing a TIBET-INF directory and
a tibet.xml file. Strictly speaking you could create that directory and a valid
tibet.xml file by hand and you'd be on your way to building a TIBET project.
Add the tibet.js boot script to a startup page, invoke its boot() function, and
TIBET's boot logic would take care of the rest. Of course, as discussed in the
previous section, there are a lot of things that can go wrong with a web-based
application; in reality there would be a lot of work left to do to ensure every
condition had been dealt with.

The easiest way of creating a new project, one that's preconfigured for the
common issues that arise when working with web browsers, consists of cloning
the template application which ships with the TIBET release and modifying a few
basic elements of the template's sample pages.

### Step 1: Clone a "template"

The TIBET template application can be found at
${TIBET\_HOME}/trunk/doc/template. To create a new project you'll want to make
a "deep copy" of this template application's directory and place it in the
appropriate location based on your intended deployment model.

If you'll be using an HTTP-based model you'll want to place your new project
directory where you can access it via your web server, normally in the document
directory of that server.

If you'll be using a file-based model you can place the new directory anywhere
you have read/write access so you can perform your development tasks
effectively.

You should create your copy so that your new project directory contains the
index.html startup file, TIBET-INF directory, and tibet.xml files required by
TIBET. You can name the new directory anything you like but spaces in the name
are discouraged since they make some tasks more difficult.

On a UNIX-based machine you might create a new TIBET project using the cp
(copy) command to recursively (-r) copy the template to a new directory in
/usr/local:

```
$ cp --r /usr/local/tibet/trunk/doc/template /usr/local/my\_tibet\_project
```

On a Windows platform you might use xcopy with /E (include empty) and /I
(presume directory) flags on to copy the template to a new directory in
C:\Projects:

```
$ xcopy /E /I C:\TIBET\trunk\doc\template C:\Projects\MyTIBETProject
```

You could also use the graphical file exploration tool(s) for your platform to
create a new copy.

### Step 2: Update tibet.libroot in tibet.xml

With a new template application directory created you could, in theory, launch
your new application and get to work. There's only one thing likely to keep
that from working. If you created your development project in a directory
outside the one which contains the TIBET release, which is by far the most
common case, the boot system won't be able to find the TIBET library without
some help.

To tell the boot system where to find the TIBET library you'll need to set the
tibet.libroot property in the tibet.xml file for your application. This
property, which is only relevant when using TIBET as part of your application's
code, lets you define which TIBET release to use during startup.

We'll go into extensive detail on the tibet.xml file in later sections but for
now let's edit our new project's tibet.xml file so it contains a property tag
entry similar to the following:

```
<property name="tibet.libroot" value="file:///C:/TIBET"/>
```

In the entry above, which is for Windows, we've told the boot system that the
TIBET source code can be found at the absolute URI file:///C:/TIBET. *Note we
need either a file: or http: prefix here and 3 forward slashes after the file:
portion.*

On a UNIX platform we might have used:

```
<property name="tibet.libroot" value="file:///usr/local/TIBET"/>
```

If you were using an HTTP-based deployment you'd use the location within your
web server's document directory which holds the TIBET release you want to use
for this application.

If you've set the tibet.libroot value properly you should now be able to launch
your new project by opening the index.html file in a supported web browser. If
that doesn't seem to be working you may want to refer to the Troubleshooting
section for information on how to enable debug and verbose flags to help
determine the problem.

The sample below shows output from a failed boot process in which the path to
the TIBET library has a typographical error. Similar output will be produced
whenever TIBET can't find a module file you've requested for your application,
which is essentially what happens with a bad libroot value:

```
Figure 3-1 Bad/Missing tibet.libroot
```

At this point however, we'll assume you were successful in launching the
template application so we can move on to the next configuration step.

### Step 3: Update launch model in index.html

Next you'll want to update your project's index.html file to launch using the
model you prefer. Your options include having a login page (or not), using a
frameset (or not), and using a chrome-less window (or not). Pre-defined entries
in the index.html file let you pick and choose which approach you want by
adjusting the commenting as shown in the small section of code below:

```
<script type="text/javascript" language="JavaScript">
<!--

// use this for applications that prefer to start with a login panel
// setTimeout('window.location = "./TIBET-INF/html/tp_login.html"', 1000);

// use this for applications that don't use logins but leverage frames...
setTimeout('window.location = "./TIBET-INF/html/tp_ndx.html"', 1000);

// use this alternative to open a full-size window with the application
// frameset in place. this is the _strongly recommended_ approach since it
// gives you complete control by removing back/next button controls etc.
//openAppWindow("./TIBET-INF/html/tp_ndx.html");

// use this for applications that don't use logins and don't use frames
//setTimeout('window.location = "./TIBET-INF/html/tp_cfg.html"', 1000);
//openAppWindow("./TIBET-INF/html/tp_cfg.html");

// if using openAppWindow above, clear the original page to avoid issues
//window.location = "./TIBET-INF/html/tp_blank.html";

//-->
</script>
```

The first line of code, commented out in this example, loads a login page. The
default launch model, shown uncommented below the second bold line, is to go
directly to the frameset file tp\_ndx.html.

The remaining options relate to using a separate "app window" to load either
the frameset file or the non-frameset configuration/boot file tp\_cfg.html. An
"app window" is a no-chrome window which avoids certain problems with the
"Back" button and History list -- elements which are often inappropriate in a
true application due to their inability to support transactions. While there
are techniques for managing Back/History within TIBET it's much easier to
remove the controls -- and the confusion that goes with them -- than to try to
beat the browser and/or user into submission.

### Step 4: Update login.html (when using HTTP and logins)

When we built the template application we tried to provide reasonable defaults
for the situations you'd be most likely to encounter. The template login page
is provided in case you're developing applications that need a login before
you're willing to vend TIBET-based application code to the browser, a fairly
common case.

When using the default login page you'll see something like the following
before any code loads:

```
Figure 2-1 TIBET Login Page Template
```

The default version of the login page simply checks the username value against
the password value. If they're equal your login is "successful", if not the
login fails and you see the tp\_login\_error.html page shown in the previous
section.

When launched via the file system the login page ultimately runs the
fileLogin() function which does the simple test just described. When launched
via HTTP it calls the httpLogin() function which, as the following code shows,
simply defers to the fileLogin() call until you update it. If you look closely
you'll see a small section of code commented out (and bolded) which submits the
loginForm to the URI of your choice. That's what you want to uncomment and
update if you want a more robust server-validated login sequence.

```
function httpLogin(user, pass)
{
  /**
  Replace this with your http-based login logic if any. The current version
  simply stores the username as a cookie so it can be referenced by the
  application and then loads the application ndx file.
  */

  // typically you'd set the form's action to the server login process
  // you want to use to authenticate the user, probably a cgi or servlet
  // call. That process should return an error, ndx, or cfg file.
  /*
  var form;
  form = document.forms['loginForm'];
  form.action = 'your_login_script_url';
  form.submit();
  */

  // for demo purposes we avoid requiring a CGI script or servlet --
  // we'll simply load the ndx file directly here. You should remove this
  // once you've hooked up your cgi/servlet call.
  return fileLogin(user, pass);
};
```

Once you've updated the login page and supplied your server script with the
page URI to return you're done (tp\_ndx.html is recommended on success,
tp\_login\_error.html on failure).

Launching your application via index.html should now bring you to the template
home page once a successful login sequence has been completed. This is a great
time to stop and complete that step since it gets you to a running application,
albeit one without much sex appeal. In the next section we'll show you how to
begin adding functionality and tuning your new project's configuration.

# Boot Configuration

If you've worked through the previous section you've now got a project that
launches successfully. The next step is to become familiar with the various
options available via the tibet.xml file and the TIBET parameters which let you
manage your application's components and processing effectively.

The core component which controls TIBET's boot configuration is the tibet.xml
file so the rest of this section will walk through the most common alterations
you'll want to make to that file.

### The tibet.xml File

A tibet.xml file is, strictly speaking, an Ant project file.

If you're not familiar with Ant, it's a Java- based program which can run
automated tasks based on XML directives. Ant is typically used to automate the
build process for J2EE projects. In some sense TIBET uses these files for the
same purpose, in this case automating a "build" of your application before
loading code into the browser.

When TIBET's boot script (tibet.js) is activated via its boot() function it
loads the tibet.xml file from your TIBET-INF directory, reads the XML found
there, and follows its instructions. These instructions focus primarily on
setting boot properties and on defining the various script files which make up
your application's "manifest". This manifest is then loaded, making your
application active.

Let's take a quick look at the simplest possible tibet.xml file:

```
<project name="myproj" default="all" basedir=".">
  <target name="all">
    <tibet_script src="myapp.js"/>
  </target>
</project>
```

In the sample above we've told TIBET that we've got a `project` named myproj,
whose default target is "all". That target contains a single entry specifying
the script myapp.js. Simple enough.

Based on these instructions TIBET will load myapp.js into the browser making it
available for your application. Of course, if that's all the boot system did it
would hardly be worth using it but as we'll see in the coming sections the boot
system is capable of much more sophisticated processing.

### Script Files

You're probably familiar with using `script` tags in your HTML documents to
load JavaScript source code. If you've done this with projects of any real size
you also probably realize that there are several limitations and maintenance
issues with this approach and that server-side includes don't help much.

For example, server-side includes can't be nested, so you can't "include an
include" as it were. On small projects this isn't an issue, but for large-scale
efforts it limits your ability to modularize code.

In a similar vein you can't "defer" loading of server-side includes or script
tags. This limits your ability to manage dynamically loaded modules -- something
that's useful when a user might not access all elements of a large application
each time they run it.

TIBET's boot system makes it easy to manage loading application code by letting
you factor script elements out of your HTML files into named groupings you can
load as needed.

##### Loading Script Files

The tibet\_script element is used to define the script files a particular
target should include. The src attribute is used when loading a file containing
JavaScript, just like the standard script element:

```
<tibet_script src="path/to/a/javascript/source/file.js" />
```

To load multiple scripts just place multiple tibet\_script elements in the
`target` element:

```
<target name="timecards">
  <tibet_script src="path/to/a/javascript/source/file1.js" />
  <tibet_script src="path/to/a/javascript/source/file2.js" />
  ...
</target>
```

We're still just loading script files at this point, but thanks to the `target`
element we've now got a named set of script files. We'll take advantage of this
grouping later to support script modules.

NOTE: `tibet_script` elements must appear within a `target` element.

##### Loading Inline Script

As with standard script elements you can also specify JavaScript code to
execute "inline" JavaScript. The only difference here is that since a tibet.xml
file is XML you enclose your code in CDATA blocks:

```
<tibet_script>
  <![CDATA[
    //  TIBET/Javascript source code valid for eval().
  ]]>
</tibet_script>
```

You can mix the two content models and TIBET will load code in the order you
specify, processing your scripts and inline code synchronously to ensure that
everything loads properly without conflict:

```
<target name="timecards">
  <tibet_script src="/path/to/a/javascript/source/file1.js" />

  <tibet_script>
    <![CDATA[
      //  TIBET/Javascript source code valid for eval().
    ]]>

  </tibet_script>
  <tibet_script src="/path/to/a/javascript/source/file2.js" />
   ...
</target>
```

As before, this is all something you can do today using standard `script`
blocks but with TIBET we've gained the advantage of having the definition of
our application's code in a centralized location and in an XML format that
allows us to control how it loads in a more effective fashion.

### Script "Modules"

For a small project loading individual script files might be adequate but for
Enterprise-scale projects you'll quickly find yourself wishing you could load
predefined sets of code, much like you load "packages" in Java or other
languages.

For example, if the target we defined in the earlier section represented a
reusable element of our application we might want to load that set of scripts
and inline code as a single entity. As we just saw, the `target` element lets
us name an arbitrary grouping of code. Now we want a way to load that group by
name and to be able to combine it with targets from different files.

When combined with TIBET's dynamic loading capability, the ability to
modularize your scripts into reusable sets (modules) becomes an extremely
powerful feature, letting you keep applications as small as possible on startup
yet letting them grow as needed in response to user activity.

Modules also let TIBET support a more "component based" approach that makes
common tasks like issuing bug fixes (patch sets), integrating third-party
components (add-on widgets, graphs, etc.), and managing construction of
stripped, obfuscated, and zipped, deployment packages much easier.

The secret to successfully modularizing your application lies in using TIBET
module files effectively.

##### Using Module Files

A TIBET "module file" is again, quite simply, an Ant project file. While we
haven't referred to it that way up until now, the tibet.xml file for your
application is actually a TIBET module file -- in particular it's the "root
module" for your application.

On startup TIBET reads your root module file and processes it just like it
would process any other module file. The only thing which makes tibet.xml
"special" is that it has a known name and location which allow it to serve as a
stable bootstrapping point.

Typical elements of a module file include:

```
<project>         The root tag for all Ant (and hence TIBET) build files.
<property>        Used to define a property accessible by tasks to assist them in processing.
<target>          A specific build target containing one or more "task" elements.
<tibet_script>    A TIBET-specific task focused on loading JavaScript source code.
<tibet_module>    A TIBET-specific task which groups other modules and script elements.
<echo>            Used to define a status message in both Ant and TIBET.
```

We'll take a closer look at each of these elements in the coming sections, but
for now just keep in mind that the TIBET module file format is essentially an
Ant file with a few custom "task" elements.

NOTE: We recommend that if you have Ant you use it as a quick way of verifying
that your tibet.xml (or other module files) are valid XML and that they meet
the minimum requirements for Ant.

##### Loading External Modules

The `tibet_module` tag is used when you want to include a `target` element's
content as part of another `target`, thereby creating larger-grained script
groupings by combining smaller ones. Repeating this process in a nested fashion
means you can construct application code sets quickly and easily by combining
reusable modules of code for everything from widgets to custom controllers.

To refer to a target in a file other than the current module file you're in you
use the cfg attribute as shown here:

```
<tibet_module cfg="file.xml" />
```

When TIBET processes this entry it will open the specified file, find the
default attribute on the project tag in that file, and follow the instructions
defined for the target specified as the default build target. This is a simple
way to include the commonly used set of code for a module.

If you want to specify a module target other than the default attribute's value
you can define it using the target attribute of the tibet\_module tag:

```
<tibet_module cfg="file.xml" target="timecards" />
```

Here we've told TIBET to load the code defined by the target "timecards" as
that target is defined in the file.xml module. By letting you pick and choose
between targets the tibet\_module tag lets you organize related code into a
module file while leaving open the possibility of targeting different subsets
of that code under different conditions.

##### Loading Local Module Targets

You can also use the tibet\_module tag to reference code from targets in the
current module file.

For example, you might want to group your scripts into separate targets but
keep them all within your tibet.xml file. When you want to load from a "local
target" just leave off the cfg attribute but provide a target and TIBET will
default to using the current file's content for that target:

```
<tibet_module target="timecards" />
```

This approach is how the standard tibet.xml file is organized, offering a
number of internal targets which help to organize application and library code
into "images" and "change sets" which make it easier to maintain your
application as new releases and patch sets become available.

### Script and Module Paths

As you may have noticed, both the script and module references in the previous
sections relied on paths to point to either a script file or a module file. To
use these tags effectively it's important to understand how TIBET goes about
resolving paths to locate the resources you're interested in.

As with standard HTML paths found in href and src attributes, you can use
either relative paths (recommended) or absolute paths (discouraged). In
reality, many seemingly absolute paths are actually relative to something like
the web server's document root or your application's container. Nevertheless,
you want to be careful in how you define resource paths to avoid maintenance
issues.

Perhaps the first thing to be aware of when using paths in tibet\_script and
tibet\_module tags is that they are resolved relative to the value of the
current basedir value, a value which TIBET maintains based on data contained in
each module file's project tag.

Each module must contain a `project` tag that defines the project name and a
basedir from which path references are resolved. As TIBET loads modules it
pushes each new basedir value on a stack. As each module completes loading that
module's basedir entry is popped from the stack. Since basedir entries can
themselves be relative, TIBET works to ensure that a "current basedir" is
maintained much like a "current directory" would be maintained by your
operating system.

##### Path Prefixes

When asked to resolve a URI reference TIBET starts by looking at the first
character of the path.

Common path prefixes like "/" (slash) and "." (or "..") are processed to ensure
consistency with how the browser would resolve that path were TIBET not
installed. This is done to avoid confusion when working with paths across
various technologies such as HTML files, CSS files, and JavaScript.

Unfortunately, paths using a leading "/" or "." don't support the full spectrum
of requirements we've found necessary to manage large-scale projects and their
resources. Quite simply, the existing path resolution mechanisms of the web
weren't designed to support application deployment; they were modeled to
support hosting a web site whose paths remain reasonably stable and under your
control.

To let you manage paths effectively for true application development TIBET adds
support for a leading "~" tilde on paths. TIBET uses a leading "~" to signify a
reference to a dynamic location.

##### Tilde Paths

TIBET recognizes paths starting with a "~" (tilde) as belonging to the "TIBET
scheme", tibet:. These paths are resolved based on rules we defined in response
to real-world application requirements.

When used by itself, a "~" refers to the application's "home directory" much in
the same way that using "~" in UNIX is shorthand for the "current user's home
directory". For example, within the TDC application the path "~" refers to
${TIBET\_HOME}/trunk/src/tdc, the directory considered to be the application
directory for the TIBET Developer Console.

The path ~tibet is used specifically to refer to "TIBET's home directory",
which is defined by the value of tibet.libroot -- the location where the TIBET
library for the current application resides. So to reference the library's
TIBET.xml file you'd use the path ~tibet/trunk/cfg/TIBET.xml. As with the
application's home directory, this path may vary from site to site where your
application deploys, but the URI remains consistent for your developers. TIBET
adjusts it for you.

TIBET URIs have one last resolution strategy that's worth noting.

When used in combination with any other value (i.e. the first path segment
isn't "~" or "~tibet") TIBET will interpret that value as a variable to resolve
to acquire the actual path. For example, the variable LIB\_XSLT\_PATH is used
by TIBET to define the location of the library's common XSLT style sheets.
Given this you can refer to a common style sheet using ~LIB\_XSLT\_PATH as the
prefix. A similar approach can be used with any variable name.

### Displaying Boot Messages

One nice feature of Ant is that you can use `echo` tags to display messages as
Ant processed your XML instructions. As each `echo` tag is encountered you see
that message reflected in the console.

Just like Ant, TIBET can read echo tags. Any message attribute value or child
content will be sent to the currently defined $$stdout() function for
processing. These messages will typically be seen in console mode where TIBET's
boot log is displayed. You can also view the boot log to review them.

```
<echo message="message content here"/>
<echo>or message content here...</echo>
```

### Defining Boot Properties

When TIBET boots your application it relies on a number of boot properties to
control its operation. We've already seen one of these properties in action,
the tibet.libroot property.

There are a number of boot properties you can use to control the boot process
and we'll cover them all in detail in upcoming sections. For now just keep in
mind you can use the Ant property tag to define property settings, just as with
Ant.

For example, here we're setting a\_property\_name to have the value a\_property\_value: 

```
<property name="a_property_name" value="a_property_value" />
```

Since you're dealing with XML attributes your values are restricted to valid
attribute values for an XML element. Other than that restriction you can define
any property value you require.

NOTE: TIBET properties starting with "tibet." are handled specially during the
boot process -- their values control the boot process. All other property names
are ignored by the boot system but are available to TIBET after application
startup has completed.

### TIBET Environment Variables

A special form of boot property is what we refer to as an "environment variable".

We think of the environment as being the user's browser environment so TIBET's
environment variables refer to things like the browser name, version, operating
system, language, user role, etc.

Most environment variables are set by the boot system as it does environment
detection (one step up from browser detection ;)). As with boot properties your
code can inspect these values to help you make decisions in your code.
Environment variables also typically start with a "tibet." prefix to
distinguish them from common property values you may have set within your
module files.

Sample values include tibet.nav, tibet.ie, tibet.win, tibet.mac, tibet.en-us,
tibet.username, tibet.userrole, and tibet.platform.

For a full list of environment variables see the fully annotated tibet.xml file
in the TIBET release package.

### Conditional Loading

For most of the web's history developers have struggled to write code that runs
cross-browser. Since the browsers often differ in their support for standards,
and clearly differ in what they offer outside the standards, most libraries of
any real complexity seem to eventually end up littered with branching logic
that uses variations on isNav() or isIE() functions to manage browser
differences. At the same time, CSS files have ended up littered with hacks that
won't validate in newer, stricter browsers.

With TIBET we took a different approach.

Our focus in designing TIBET has been on what we call API-compatibility rather
than on writing the "one true function" for each feature. We've always been
perfectly happy to build separate functions for different browsers -- after all
it makes each function easier to test and debug. More importantly, this
approach means supporting a new browser or working around a bug in an interim
release doesn't require us to edit code which already works -- potentially
introducing new bugs.

The boot system's ability to load different files for different browsers allows
us to easily add a version of a function specific to a buggy browser, or a new
browser, without altering existing running code. It also doesn't cause bloat in
applications that are loading code for browsers the user isn't running.

Conditional processing in TIBET is based on using the "if" and "unless"
attributes from Ant on tibet\_script and tibet\_module tags. By allowing these
tests to use environment variables as part of their processing we get
environment-specific filtering of scripts and modules.

For example, to load code into Mozilla, but no other browser, you might use the
following tag:

```
<tibet_script if="tibet.nav5up">
  <![CDATA[
    // Mozilla/Firefox stuff here
  ]]>
</tibet_script>
```

Likewise, you may want to load code in IE6 and higher browsers but nothing else:

```
<tibet_script if="tibet.ie6up">
  <![CDATA[
    // IE6 stuff here
  ]]>
</tibet_script>
```

Using conditional loading lets you avoid creating code that follows the
isNav/isIE model, something that works effectively only as long as you're not
trying to maintain an application over time as new browsers (like Firefox) and
new releases (with their own unique and special "features") come out.

The conditional approach is also a particularly powerful way of supporting
patch sets. For example, not so long ago an interim release of Mozilla/Firefox
broke a routine that one of TIBET's primitives relied on. The workaround was a
little clunky, but by simply adding a properly qualified conditional loading
statement we were able to produce a patch that only affected that particular
version of that particular browser. Without the ability to create that patch in
such a focused format the impact of that bug would have been significantly
higher.

##### Conditional CSS

When loading different CSS files for different browsers we rely on a
combination of conditional comments and the "disabled" attribute on import
statements to force different, but validating, CSS sheets to load into Mozilla
and IE. We then use an import statement in those files to bring in a sheet
containing common rules for all browsers.

Here's a sample, including the comment we usually include to help document it in place:

```
<!--
The following construct allows browser-specific stylesheets to be used.
It works because IE supports both 'conditional comments' and the (IE-only)
'disabled' attribute on the 'link' element. Therefore, when loaded on IE, IE
will recognize both sheets, but it thinks that the 'Mozilla' sheet is disabled.
When loaded on Mozilla, it doesn't see the 'link' inside of the comment and
it doesn't honor the 'disabled' attribute on its own sheet.
-->

<!--[if lt IE 7]>
<link id="xctrls_ie" rel="stylesheet" href="../../xmlns/xctrls_ie.css" type="text/css">
<![endif]-->

<link id="xctrls_moz" rel="stylesheet" href="../../xmlns/xctrls_moz.css" type="text/css" disabled="true">
```

Within the IE and Mozilla-specific sheets we can then include any shared style as needed.

Of course, with TIBET's CSS processing capability we rarely need to load
different CSS style sheets.

### Loading "Localized" Application Packages

In TIBET localization can take the form of both internationalization (I18N) and
environment-specific adaptation. We've seen one form of environment-specific
loading already, one based on the current browser and version. That approach
worked on individual script and module tags. When you need to load complete
application packages you can use another set of TIBET boot tags.

If TIBET sees an application package definition (via the tibet\_loadfile
structure shown below) it will launch that file instead of using the manifest
information defined by your module and script tags. Because they load as HTML
files these packages can be stripped of all code comments, obfuscated, and then
zipped to reduce their size for network transmission. The TIBET packager
creates files of this type for you based on the manifest information found in
the tibet.xml file.

```
<tibet_loadfile href="/path/to/default/application/file.html >
  <tibet_platform name="os_name" href="platform_specialized_file" >
    <tibet_browser name="browsername" href="browser_specialized_file" >
      <tibet_bmajor name="major_version" href="rev_specialized_file" >
        <tibet_bminor name="minor_version" href="rev_specialized" >
          <tibet_hostlang name="" href="hostlang_specialized_file" >
            <tibet_xmllang name="xml:lang_code" href="xml_lang_specialized_file" />
          </tibet_hostlang>
        </tibet_bminor>
      </tibet_bmajor>
    </tibet_browser>
  </tibet_platform>
</tibet_loadfile>
```

Although shown in their fully-nested form, each child of the tibet\_loadfile
tag can appear at any level with the exception of the
tibet\_bmajor/tibet\_bminor tags which must remain nested as shown. For
example, you can place a tibet\_xmllang tag directly below the tibet\_loadfile
tag to provide custom filename specification for German speaking users whose
platform/browser configuration doesn't take them down another path in the tree
shown above.

One thing to keep in mind is that, while the tree shown here looks complex,
since the tree can be sparse you only need to enter the tags that describe
different target files for delivery.

### Loading TIBET Code

As mentioned earlier, the TIBET Boot System doesn't have to be used with TIBET.
However, loading TIBET is configured by default since we presume you wanted
more than just better script loading ;).

Before we look at the details of how you can control what aspects of TIBET you
load, let's revisit the tibet.xml file. This time let's look at a more typical
file format, one that includes targets that help separate TIBET code from your
application code:

```
<?xml version="1.0"?>
<project name="template" default="all" basedir="~">

  <property name="uipath" value="~/TIBET-INF/html/home.html"/>

  <target name="all" depends="code, docs">
    <tibet_module target="code"/>
    <tibet_module target="docs"/>
  </target>

  <target name="code" depends="tibet, app">
    <tibet_module target="tibet"/>
    <tibet_module target="app"/>
  </target>

  <target name="docs">
  </target>

  <target name="tibet" depends="tibet_img, tibet_chg">
    <tibet_module target="tibet_img"/>
    <tibet_module target="tibet_chg"/>
  </target>

  <target name="app" depends="app_img, app_chg">
    <tibet_module target="app_img"/>
    <tibet_module target="app_chg"/>
  </target>
  ... 
</project>
```

So far what we see are common top-level targets which organize your application
into four primary targets: tibet\_img, tibet\_chg, app\_img, and app\_chg.

The four primary targets in a typical tibet.xml file provide a simple way to
define the baseline TIBET code you want (tibet\_img), any TIBET patches or
updates (tibet\_chg), your application's baseline code (app\_img), and any
application patches or updates you've had to add (app\_chg).

This "image" and "change set" model is based on the Smalltalk language where
the image is loaded when you start the environment and changes are tracked as
you interact with your application. In TIBET we think of the image file as the
current supported release you're running and the change set as any patch files
containing script which we may have issued to repair problems in that release.
Since this pattern isn't a bad one to follow in general we also supply app\_img
and app\_chg targets that let you manage your modules in a similar fashion.

Here are those targets, with a couple of simple example elements taken from the
template application's tibet.xml file:

```
  ...
  <target name="tibet_img">
    <tibet_module cfg="/trunk/cfg/TIBET.xml" target="base"/>
  </target>

  <target name="tibet_chg">
  </target>

  <target name="app_img">
    <tibet_script src="~/TIBET-INF/src/template.js" />
  </target>

  <target name="app_chg">
  </target>
  ...
```

As this expanded example shows, the tibet.xml file doesn't have to be complex
to get you up and running. On the previous page we defined uipath to point to
the application's home page and on this page we requested the "base" target for
TIBET library code. We also asked TIBET to load a single script file containing
application-specific code. We did these last two operations within the TIBET
"image" and application "image" targets respectively.

There are a wide variety of TIBET module targets to choose from, but you'll
typically use one of two: "base" or "developer" depending on your current task.
We'll look at those next.

##### Loading TIBET "base"

Thanks to TIBET's ability to dynamically load code without developer
intervention the typical TIBET target for most situations is "base", a target
which loads the TIBET Kernel but no additional code.

Loading the "base" target is the best way to get TIBET loaded quickly and
efficiently. In this approach you'd include the following module reference
within your tibet.xml file:

```
<tibet_module cfg="~tibet/trunk/cfg/TIBET.xml" target="base" />
```

Note that in this case we prefix the cfg attribute value with a leading ~tibet,
which tells TIBET that this is a path originating at the root of the library
(i.e. based on tibet.libroot).

By loading just the "base" target we load only the code necessary for TIBET to
bootstrap into your application. From that point forward all required code will
load automatically as your application references it thanks to TIBET's dynamic
loading support.

##### Loading TIBET "developer"

Loading the "base" target is the default for TIBET releases since it keeps
overhead to a minimum, but it does have one or two issues for development. In
particular, the various source-level debuggers for Mozilla and IE can sometimes
have trouble stepping through dynamically loaded code, creating a lot of
frustration when you know you're going to be opening the debugger.

To load all the development code in the current TIBET release use the "developer" target:

```
<tibet_module cfg="~tibet/trunk/cfg/TIBET.xml" target="developer" />
```

When using this target your startup times will increase somewhat, but you'll
have access to the entire library from within the TIBET tools and external
debuggers.

Once you're ready to deploy your application, or when you're simply ready to go
back to testing without needing the debugger, you can switch back to the "base"
target and continue processing. No other code changes are necessary to toggle
TIBET's dynamic loading behavior.

As a developer there are a few other interesting targets and modules you may
want to leverage. The most common are the TAP and the TDC.

### Integrating the TDC

One of the more common TIBET modules worth including in your applications is
the TIBET Developer Console or TDC. With the TDC integrated you can bring up a
console at any time and interact directly with your application's logic or data
via one of TIBET's command line shells.

By adding the TDC module to your application you automatically enable the TDC
to be launched via either a key mapping you define or via the default
tibet.tshkey setting (DOM\_VK\_ESCAPE\_Up).

To add the TDC to any application simply add this line to your tibet.xml file:

```
<tibet_module cfg="~tibet/trunk/cfg/TDC.xml" />
```

If you'd like to alter the key which will launch the TDC set the tibet.tshkey
property as in:

```
<property name="tibet.tshkey" value="DOM_VK_F12_Up" />
```

Based on the setting above once your application starts you can press F12 at
any time and the TDC will open for your use.

### Integrating the TDP

For even more development horsepower you can integrate the TDP module into your
application. You use the same approach used to integrate the TDC, including a
TIBET module which extends your application functionality to automatically add
TDP integration. Just add the TDP.xml module as in:

```
<tibet_module cfg="~tibet/trunk/cfg/TDP.xml" />
```

Like the TDC the TDP uses a key mapping to toggle it into action. To change the
TDP key from its default value of DOM\_VK\_ESCAPE\_Up (the Escape key) to F12
you'd use the following entry:

```
<property name="tibet.tdpkey" value="DOM_VK_F12_Up" />
```

Note that the TDP module implicitly includes the TDC module so you don't need
to include both, although doing so doesn't cause any issues (TIBET
automatically removes duplicate code entries).

Also note that the TDP key takes precedence over the TDC key when the two are
mapped to the same key. So if we used all the property and tibet\_module
entries on this page we'd end up with both the TDC and TDP and when we pressed
F12 the TDP would launch. No key would bring up the TDC by itself since the TDP
key mapping would override the TDC mapping for F12. (Of course, you could get
to the TDC from within the TDP itself since it's always a part of the TDP
toolkit.

### Setting TIBET Parameters

There are times when you want to alter TIBET's operational behavior prior to
completing the boot sequence. When this is the case you'll want to use the
<property> tag to set one or more TIBET configuration parameters directly from
the tibet.xml file.

TIBET configuration parameters fall into several categories but one of their
characteristics is that they are almost all accessible via methods on the TIBET
dictionary which start with the prefix "should". For example, the TIBET
configuration parameter controlling whether TIBET logs IO activity is managed
via the TIBET.shouldLogIO() function found in the TIBET Kernel.

These so-called "should methods" are combined setter/getter functions which
take an optional Boolean parameter. For example, you can get the IO logging
state via TIBET.shouldLogIO() and you can set that value to true by calling
TIBET.shouldLogIO(true).

To set a TIBET configuration parameter from within a module file you reference it by removing the "should" prefix and changing the first character to lower case. So to set the IO log setting to false via a property tag you would use the following entry:

```
<property name="tibet.logIO" value="false"/>
```

The full list of TIBET parameters and their XML property equivalents can be found in the version-specific TIBET documentation.

### Special Boot Targets

During the boot process the tibet.js script checks for certain "special"
targets as a way of offering you additional boot "hooks". These special targets
are, in the order of their search and invocation:

```
boot_init      executed after property and environment setting, but before loading
boot_file      executed prior to manifest generation or incremental script loading
boot_prefix    executed after manifest building, but prior to first script load/exec
boot_suffix    executed after all script load/exec processing has completed
```

By adding (or editing) these targets to contain scripts or inline code you can
configure the boot system in virtually limitless ways. For example, using the
boot\_init target is a good way to change how progress reporting is done. We'll
cover these targets in detail a bit later on.

### Integrating Your UI

At this point we've covered just about every aspect of TIBET configuration from a high level perspective. There's just one more question you're probably wondering about....

"What do I put in my pages?" The short answer is:

```
<script src="../lib/tibet/tibet_ui.js" type="text/javascript">
</script>
```

The long answer will take a bit of explanation ;).

As you may recall, TIBET uses the information in the tibet.xml file to load a
"code frame", normally named top.tibet with the code you specify in your
tibet.xml file.

Once the boot process is complete TIBET invokes the function main() which, in
its default form, uses the tibet.uipath property value to determine the home
page you want to put in front of the user. This page is then loaded into the
location defined by the tibet.uiroot property, typically the frame top.ui. Once
your home page has loaded your application is essentially up and running.

One thing you may notice about this process is that it's driven from the code
frame's execution of main(), not from the onload function of a page. In fact,
the main() function could conceivably do all display operations via AJAX
techniques so that no actual page loads ever really occur.

The shift from thinking in terms of "functions in the page" to "functions in
the code frame" is the same shift you'd go through when factoring logic out of
any "view" into a proper "controller". This shift to a true client-side MVC
model is one of the most powerful elements of the TIBET approach.

Of course, making that shift leads us to another question... "How do I connect
the View to the Controller?"

To integrate the functionality in the code frame with the functionality of your
UI TIBET supports an operation we call "instrumenting".

##### Page Instrumentation

When TIBET loads a page for you one of the things it does is "instrument" the
page to ensure any local functions have access to the logic in the code frame.
Instrumenting also places a small set of utility functions into each page so
that events which occur in that page can be passed to observers in the code
frame -- creating the bridge between your Model, View, and Controller via
signaling.

To connect the View and Controller the concrete approach you use will vary
depending on your programming model. When using a JavaScript-focused authoring
model you can use standard event handler hooks to relay events to TIBET via the
dispatch() function installed during instrumenting. If you're using an
XML-based authoring model you can use the XML Events standard to define how
event processing should occur and TIBET handles the setup. Both of these
approaches ultimately pass events into TIBET's signaling system where your
controller logic can respond to them in a uniform fashion.

To connect Model and View you use a data binding syntax based on the W3C's
XForms standard, but extended to include binding to JavaScript objects as well
as XML nodes. This data binding syntax lets you create links between your UI
and data elements so the two stay in sync without having to resort to writing
JavaScript in your pages simply to manage field values.

Both the Event and Data Binding functionality just mentioned rely on pages
being instrumented, which leads back to our short answer.

You can guarantee your pages get instrumented by adding a script element
referencing the file tibet\_ui.js -- which should be in your application's
"lib" subdirectory:

```
<script src="../lib/tibet/tibet_ui.js" type="text/javascript">
</script>
```

The logic in this file will automatically search the window hierarchy for TIBET
and will patch in the necessary TIBET references so your page is ready for
operation.

# tibet.xml

### Introduction

The previous section discussed a wide variety of common use cases you may
encounter when booting web applications via the TIBET Boot System. In this
section we'll walk through a fully annotated copy of a standard tibet.xml
configuration file, offering you a look at the complete range of functionality
available to the TIBET Boot System.

Since the content of the tibet.xml file is extensive we've bolded some of the
more interesting or typical areas of customization so you don't miss them.
We've also added some additional comments to help set off certain sections of
functionality which are of particular interest. You can find the definitive
tibet.xml template file in ${TIBET\_HOME}/trunk/src/tbs/xml/tibet.xml.

### Boot Properties

As discussed in the previous section, you use <property> tags to define TIBET
boot properties. These are simply name/value pairs which are set within the
context of the tibet.xml file so they can be referenced by the boot script
(tibet.js) and the running TIBET kernel.

Properties with a prefix of 'tibet.' will be processed by the tibet.js script
prior to starting the actual application load. Boot properties must be in the
form 'tibet.paramname' where paramname is in the format of a valid JavaScript
identifier (since these become keys in a JavaScript dictionary).

TIBET logs the current boot properties to the boot log so you can always see
what their values where for any particular launch sequence. This information is
presented at the start of the boot process and is particularly visible when
using "console mode" for your launch display format.

##### Process Control

The following set of boot properties focus on controlling the standard boot
process. TIBET doesn't' actually require you to set any of these values in
order to boot an application. The defaults will cause proper booting to occur
in the majority of cases -- with one exception the tibet.libroot property.

```
appname       string        The name of the application we're booting.
                            Defaults to the startup html/xml file
                            name minus any _cfg suffix it may have.

approot       string        The root reference for file-based loads,
                            This should normally be left 'null' so
                            the system will search for TIBET-INF.

bootcanvas    string        The default window/frame used for
                            output from the boot process. [top.ui].

checkstatus   string/bool   Should we test status bar writability? [true].

crypto        string/bool   Should we load cryptography code? [false].

debug         string/bool   Debugging output on/off [false].

delay         integer       The ms delay while splash is displayed [1000].

display       string        The default display mechanism, 'console',
                            'counter', or 'graphic'.

hostlang      string/dtd    A DTD reference to markup the app should try to
                            load. defaults to the std DTD for XHTML.

listeners     string        The path to the xml file containing any
                            persistent observations. Defaults to the
                            listeners.xml file in TIBET-INF/cfg.

libroot       string        The path to the tibet library you want to
                            use with the application.

locale        string        The default locale type for the application.

outputsep     string        The string used to separate log entries ['\n'].

strings       string        The path to the xml file containing any
                            localized strings. Defaults to the
                            strings.xml file in the TIBET-INF/cfg.

target        string        Target name to boot. If not specified
                            uses 'default' value from the project tag.

uicanvas      string        The default window/frame used for application
                            UI. the primary display surface [top.ui]

uipath        string        The root page to load upon completion of
                            the boot process. This is the "home page".

uipause       string        The page to load upon completion of
                            the boot process. If empty or null the
                            page in uipath is shown immediately.
                            Default ~/TIBET-INF/html/tp_pause.html

uris          string        The path to the xml file containing any
                            uri mappings. Defaults to the uris.xml
                            file in the TIBET-INF/cfg directory.

useappfile    string/bool   Should computed app filename be used?
                            Turn this off during development if you
                            are having trouble with caching [true].

usecookie     string/bool   Should cookie-stored filename be used?
                            turn this off during development if you
                            are having trouble with caching [true].

verbose       string/bool   For all output routines, increases the
                            volume of output produced. [false].

version       string        An ISO8601 date string such as 20021101.
                            must be earlier than boot script version or
                            boot script won't use this tibet.xml file.
```

##### Packaging Flags

Next up in the tibet.xml are parameters for TIBET's application packager, code
that can reduce the overall size of your application by a significant amount
when you're ready to deploy.

```
pkg_create    string/bool     Should the packager be run? [false].

pkg_bootcfg   string/bool     Should we package the boot code itself?
                              This creates a 'booter only' package but
                              allows you to construct a condensed boot
                              script without whitespace [false].

pkg_condense  string/bool     Should the source be condensed when
                              loading? Removes all comments and
                              whitespace. You must have been 'good'
                              with semicolons to use this [false].

pkg_filename  string          What file should contain the output?
                              Typically computed from the boot file
                              parameters for the loadfile. The file
                              will have a timestamp appended. [null].

pkg_savefile  string/bool     Should the file be saved? If not, the
                              content of the file will still be
                              created in $$boothtml variable [false].

pkg_withboot  string/bool     Should the code package be prefixed with
                              the boot code? This inlines the boot
                              script a "prefix" [false].

pkg_withhtml  string/bool     Should the package file include html or
                              just JS/TIBET source? for a src="app.pkg"
                              approach set this to false. set pkg_withsrc
                              to true to eliminate html tags [false].

pkg_withsrc   string/bool     Should we inline source? Used to create
                              a package that can be stripped and gzipped
                              for fastest possible transmission. [false].
```

##### Debugging Flags

Debugging during the boot process itself can sometimes be difficult. When a
module or script path isn't correct, or there's some form of recursive module
reference, you may need detailed information on what's happening. The flags
below should be used sparingly but they're a real help at times.

```
debughttp     string/bool     Displays http status codes and header
                              information. useful when tracking
                              missing files etc. to ensure you're
                              using the right server(s) etc. [false].

debugmem      string/bool     Shows object creation counts during
                              startup. This can help you see where a
                              particular part of your code may be
                              causing performance issues at load time.
                              [false].

debugnode     string/bool     Displays full output of node expansion.
                              VERY verbose, but occasionally needed
                              when it appears you have problems with
                              your configuration files. [false].

debugpath     string/boolean  Displays full search path output.
                              This can be helpful when the booter can't
                              seem to locate a file. [false].

```
### Environment Variables

After it sets boot parameters based on the property values you configure, the
boot system moves on to setting 'environment' variables. These environment
variables define the platform, browser, locale, etc. and provide support for
if/unless processing on the various tags in your build file(s).

There's an ongoing discussion in the web community about whether "browser
detection" or "feature detection" should be used. The most appropriate answer
is "NO".

First off, when you're creating complex application code that relies on clearly
defined behavior from a function or component you can't just ask if the
function exists, you have to know if it works right.

The right answer from that perspective is to use "feature testing", not
"feature detection" -- running a set of unit tests and dynamically replacing
functions which fail with versions that work properly. The TIBETCompliance.js
file uses a "feature testing" approach, running unit tests for ECMA262
functions such as slice() to see if the browser handles them and then patching
those that don't. At one point we even had patches for old IE regular
expression bugs that literally replaced the RegExp type itself.

Of course, with hundreds of baseline functions in use across TIBET we can't
unit test everything while we boot -- which leads us back to a twist on
"browser detection" -- "environment detection".

Using environment detection is based on the idea of running feature testing
scripts against each browser and OS version we can, then codifying the results
into patch sets that we can release for each environment. In some ways you
could argue that's what TIBET's primitives are -- a set of patches which
collectively create a consistent cross-browser API that insulates you from
bugs. Knowing which set of patches to install simply requires knowing what
environment we're running in.

To make loading the right code for the right platform work properly we set
environment variables which are then leveraged by if and unless attributes on
tibet\_script, tibet\_module, and tibet\_config tags, ensuring that we load
only the code that's correct for a specific browser.

##### Client-side environment variables include:

```
// the user's browser (only one is set)
tibet.nav
tibet.ie
tibet.aol
tibet.opera
tibet.aoltv
tibet.webtv
tibet.hotjava

// browser version descriminators. Note that all 'true' values are set
// and not all possible values are listed here but the pattern is:
//
// tibet.major[minor][up]
//
// so a Mozilla browser will cause the following settings to be set:
//
//    tibet.nav, tibet.nav5, tibet.nav50, tibet.nav5up, tibet.nav50up
tibet.nav5
tibet.nav5up
tibet.ie5
tibet.ie5up
tibet.ie55
tibet.ie55up
tibet.ie6
tibet.ie6up

// The user's plaform, (both specific platform and 'root' are set). For
// example, on a Win2k platform the following values are configured:
// 
// tibet.win2k, tibet.win
//
tibet.win16
tibet.win31
tibet.win95
tibet.win98
tibet.winme
tibet.win2k
tibet.winnt
tibet.win
tibet.os2
tibet.mac
tibet.mac68k
tibet.macosx
tibet.macppc
tibet.sun
tibet.sun4
tibet.sun5
tibet.suni86
tibet.irix
tibet.irix5
tibet.irix6
tibet.hpux
tibet.hpux9
tibet.hpux10
tibet.aix
tibet.aix1
tibet.aix2
tibet.aix3
tibet.aix4
tibet.linux
tibet.sco
tibet.unixware
tibet.mpras
tibet.reliant
tibet.dec
tibet.sinix
tibet.freebsd
tibet.bsd
tibet.vms
```

### Localization & I18N

The user's language code is particularly interesting as you'll see further
down. TIBET is able to load different pages, different styles, and different
application logic should you need it -- all based on the environment variables.
One of the most interesting is the user's language. Supporting localization and
internationalization is an important aspect of modern web development so we
build that in early.

```
// the user's language code, in lower case (only one is set)
tibet.en-us
tibet.en-gb
...
// settings from tp_detect processing
tibet.platform = $$platform
tibet.browser = $$browser
tibet.bmajor = $$major
tibet.bminor = $$minor
tibet.revMajor = $$revMajor
tibet.revMinor = $$revMinor
tibet.xmllang = $$language
```

Another form of "localization" is adapting pages, styles, and program logic to
a particular role, or perhaps even a particular user. While various standards
work toward accessibility, in practice, it's sometimes necessary to create
specific style sheets or other accommodations. For example, a user might need
custom style sheets to deal with specific color or contrast issues.

```
// if a 'username' cookie has been set it will be assigned here. see
// the tp_login.html sample file in the boot package for an example.
tibet.username = cookie_value

// if a 'userrole' cookie has been set it will be assigned here. this
// is normally done via a server-side cookie set in response to a
// successful login and vending of the boot script
tibet.userrole = cookie_value
```

### Boot Stages

During boot TIBET can provide status information drawn from knowledge about how
many elements (files and inline script blocks) will be processed. The current
processing stage is also accessible, as are the current module, target, and
script. Some of this information is used to tag the elements being loaded so
that they can be reloaded from their original source scripts without having to
reload the entire application. (See the TDC's :source command for more
information on this feature.)

```
// the total number of script elements that will be loaded.
tibet.workload = total_script_and_echo_nodes

// set to the current boot processing stage. valid stages are:
// property_config
// environment_config
// bootscript_config
// manifest_building
// script_packaging
// script_importing
// import_complete
tibet.stage

// set to the current module tag cfg="" value, i.e. the config file
tibet.module

// set to the current module target being processed. This value can be
// set as a property to define the initial target to process
tibet.target

// set to the current script tag's name value, if any. When a script
// contains inline code this will be 'inline', otherwise it's null.
tibet.script
```

### Global Variables

TIBET tries to avoid global variable definitions, preferring to place constants
and common functions on the TP object instead. But when you do see a global in
TIBET it will typically either be named in all UPPERCASE (constants) or
prefixed with one or more $'s to avoid name collisions with third-party
scripts.

Most globals are defined in the TIBETGlobals.js file in the TIBET kernel and
can be accessed via the :globals command in the TDC.

### TIBET Task Tags

In addition to property settings, a module file typically contains a series of
targets for defining content to process. These are defined using Ant <target>
tags along with TIBET-specific tasks.

Supported Ant tags, other than the `project` and `property` tags, include:

```
<!-- <target> tags -->
<target name="import_target_name" depends="target_prerequisites" >
  <tibet_module />
  <tibet_script />
</target>

<!-- <echo> tags -->
<echo message="" />
<echo>Messages content here...</echo>
```

Target tags are standard Ant target tags containing a name and dependency
information. Within each target tag you place TIBET task-definition tags to
define the actual 'task' processing which (currently) means using either
tibet\_module or tibet\_script tags.

Each target tag must include a name attribute which names the target.
Additional attribute values include 'depends', 'description', 'if', and
'unless'. The if and unless attributes specify a property name which, if
set/unset, will determine whether the target runs. The depends attribute isn't
supported in early versions of TIBET, however future releases should support a
space-separated set of any prerequisite targets that must be processed prior to
processing the current target.

Echo tags provide a way to annotate the boot process. While TIBET's boot script
provides debugging/trace output flags to control internal messages, the <echo>
tag gives you a way to add output to the boot process.

In addition to the standard Ant tags described, the following custom TIBET
"task" tags and attributes are supported:

```
<!-- <tibet_module> tags - similar to ant/antcall but TIBET-specific -->
<tibet_module cfg="/path/to/an/xml/file.xml" target="import_target" />
<tibet_module target="current_module_configuration_import_target" />

<!-- <tibet_script> tags - hold all JavaScript source code references -->
<tibet_script src="/path/to/a/javascript/source/file.js" />
<tibet_script>
  <![CDATA[
    // TIBET/Javascript source code valid for eval().
  ]]>
</tibet_script>

<!-- <tibet_config> tags -- refer to code to run immediately. -->
<tibet_config>
  <![CDATA[
    // TIBET/Javascript source code to eval() immediately.
  ]]>
</tibet_config>
```

Module tags allow you to reference arbitrarily nested module files and targets
across a codebase. When a cfg attribute is provided it should point to an xml
build file such as this one or a 'module build file' such as the tibet.xml file
provided with the boot system. When no cfg attribute is provided the module
name will default to the current config, meaning it references another target
within the same build file. This allows you to create a single build file which
contains internal target references, or to create multiple build files as you
require. As stated previously, this nesting can be arbitrary to support
whatever reuse of configurations is desired.

Script tags can reference traditional JavaScript source files, typically ending
in '.js', or surround arbitrary blocks of TIBET/JavaScript source code placed
within a CDATA block. Like the traditional `script` tag, when using the 'src'
attribute the referenced file will be imported and added to the document head
(or concatenated to the current application package when being "compiled"
server-side). When no src attribute is present the content is expected within a
CDATA block containing JavaScript code, suitable for processing via eval().

The script tag provides all of the actual code-referencing capability. While
module tags allow you to organize code into a variety of configurations, those
configurations ultimately point to script tags to cause code to be loaded.

Config tags provide configuration files with a way to alter internal state of
the boot script at parse time. When a tibet\_config tag is located the content
in the CDATA block is extracted and evaluated immediately. This allows you to
alter the current root path, or to flip debugging state on/off around a single
target node for example. To ensure that runtime state is consistent
tibet\_config content is also inlined into any final load process/packages you
may generate.

Module, script, and config tags support a variant of the `target` tag's
if/unless processing logic. By placing an if="" and/or unless="" attribute on
the tag you can control whether that tag is processed.

TIBET's implementation of if and unless supports space-separated lists of
property names which must all be true for the condition to evaluate to true.
This allows you to specify a tag such as:

```
<tibet_script src="~/TIBET-INF/src/MozGerman.js" if="tibet.moz tibet.de" />
```

In the previous example, the content defined by the script tag will only be
included if the current environment is a Mozilla-based browser with a
German-speaking user. This makes construction of localized configuration maps a
relatively simple task.

In the future, individual tags will also support a 'depends' attribute which
functions identically to the 'depends' attribute on target tags -- with one
variation. In a tag's depends you'll be able to specify the dependency using a
syntax of modulefile#targetname so that dependency references can cross module
configurations. In other words, you'll be able to do this:

```
<tibet_script src="~/TIBET-INF/src/Bar.js" depends="~/TIBET-INF/cfg/foo.xml#foo" />
```

In the example above, before the src file specified will be imported the target
'foo' in the cfg file '~/TIBET-INF/cfg/foo.xml' will be invoked. The #
(octothorp) symbol is optional but when it's missing the value is presumed to
be a local target.

NOTE: "depends" represents future functionality.

### "Well Known" Boot Targets:

TIBET application build files rely on a limited number of 'well-known' target
tags and their content to assist with the boot process. Each of these targets
is prefixed with 'boot_' to distinguish it from other target names. Well-known
targets for the TIBET boot system are:

- boot_file
- boot_init
- boot_prefix
- boot_suffix

##### The boot\_file Target

The TIBET 'boot\_file' target expects a number of custom tags used to define
application file names which are 'specialized' based on the environmental
specification they match. This information is used by the boot system to search
for a 'compiled' (i.e. stripped, condensed, compressed) application package
file appropriate to the user's environment. To avoid hard-coding a naming
scheme this tag- based system allows you to create package names in any format
that makes sense to you.

By nesting the tags in a sparse tree you override the higher level file name
with an increasingly specialized file name appropriate to the path taken to
reach any particular node in the tree. The hierarchy of these tags is as
follows:

```
<tibet_loadfile href="/path/to/default/application/file.html" >
  <tibet_platform name="os_name" href="specialized_file" >
     <tibet_browser name="browsername" href="specialized_file" >
        <tibet_bmajor name="major_version" href="specialized_file" >
          <tibet_bminor name="minor_version" href="specialized_file" >
              <tibet_hostlang name="" href="specialized_file" >
                 <tibet_xmllang name="xml:lang_code" href="specialized_file" />
              </tibet_hostlang>
           </tibet_bminor>
        </tibet_bmajor>
     </tibet_browser>
  </tibet_platform>
</tibet_loadfile>
```

Although shown in their fully-nested form, each child tag of the tibet\_loadfile
tag can appear at any level with the exception of the major/minor tags which
must remain nested as shown above.

For example, you can place a tibet\_xmllang tag directly below the
tibet\_loadfile tag to provide a custom file specification for German speaking
users whose platform/browser information doesn't take them down another path in
the tree. This is also true for hostlang, browser, etc.

##### The boot\_init Target

The boot\_init target provides a hook where you can place script tag content
which will be executed prior to starting the actual load process. This target
lets you set additional properties, augment the boot process's functions, or
replace various elements of the boot process itself.

The boot\_init target is similar to the boot\_prefix target, but the contents
of boot\_init are not processed by the TIBET Ant scripts which package
applications. This makes this target suitable only for customization of the
boot/dynaload processing logic itself.

##### The boot\_prefix Target

The boot\_prefix target provides a hook for setting any pre-boot variables etc
which might be required for proper application launch. Unlike the boot\_init
tag however, the contents of boot\_prefix are used by both the client boot code
and the TIBET Ant tasks as a 'header' for any application code which the build
file specifies. This makes this target suitable for setting TIBET kernel
parameters or performing other application configuration which must be in place
for static builds of the application.

##### The boot\_suffix Target

The boot\_suffix target provides a hook for any final processing which should
occur after all script content has been loaded. As with the boot\_prefix tag,
the contents of this tag apply to both the client boot logic and the
server-side Ant scripts which package applications. This tag can therefore be
used to perform tests, launch root tasks, or perform any other "onload"
processing you desire.

### Images and Change Sets

Additional targets of interest are tibet, app, tibet\_img, tibet\_chg, app\_img
and app\_chg. The app\_chg target in particular is important since the TIBET
development tools use this target to position change set entries when the save
changes feature is invoked.

TIBET takes a lot of inspiration from Smalltalk, both in terms of its APIs and
its approach. One aspect of that is seen in the boot system's handling of
"images" and "change sets". When you configure an application package you
define an application image target and a library image target. Change sets are
an easy way to add patches or other code to an application without having to
potentially alter the primary files involved in your application or a
pre-configured TIBET Release.

```
<!-- ============================================================= -->
<!-- Project definition                                            -->
<!-- ============================================================= -->

<!--
The project name, default target, and basedir. This tag *must* be present in
any valid Ant buildfile and must include a default attribute referencing the
target to process when no specific target is provided.
-->
<project name="TIBET" default="help" basedir="~">

<!-- ============================================================= -->
<!-- Boot properties/parameters                                    -->
<!-- ============================================================= -->

<!--
All properties for the boot process must start with 'tibet.' and refer to
a valid JavaScript identifier string. The resulting parameters will be
defined such that if/unless processing within the build file can make use
of them as well as the boot scripts themselves. See the discussion earlier
in this file for common parameter settings.
-->

<property name="tibet.version" value="20060101" />
<property name="tibet.hostlang" value="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd" />
<property name="tibet.target" value="code" />
<property name="tibet.delay" value="100" />
<property name="tibet.debug" value="false" />
<property name="tibet.verbose" value="false" />
<property name="tibet.uicanvas" value="top.ui" />
<property name="tibet.usecookie" value="false" />
<property name="tibet.useappfile" value="false" />
...
```

##### TIBET.should\* Properties:

A convention in TIBET configuration is the use of methods starting with the
prefix "should" as in TIBET.shouldLogIO(). These methods are combined
setter/getter functions which allow you to either set a control flag or test
its value from your code. The various parameters underlying these methods can
be found in the TIBETParameters.js file in the TIBET kernel.

The values in TIBETParameters.js are site-wide defaults, but their keys can be
used as property values to override any TIBET.should\* setting. For example,
for our shouldLogIO() value use the following:

```
<property name="tibet.logIO" value="true"/>
```

NOTE that while the parameters in the TIBETParameters.js file begin with "$"
(they're "private"), the name you use in your property tags does not include
the leading $. Also note you use lowercase 'tibet' in property tag entries.

```
<!-- ============================================================= -->
<!-- TIBET boot_file target                                        -->
<!-- ============================================================= -->
<!--
This target provides TIBET components with information on the filenames to
produce and consume when attempting to localize based on platform,
browser, markup, and language. TIBET doesn't provide role-based
localization in these files to avoid sending role-sensitive data to
unauthorized clients. The proper way to deal with role-specific issues is
to create separate configuration files and vend a role-specific cfg.html
upon successful logins. For example, vending a tibet_mgr.cfg which
references a boot file of tibet_mgr.xml
-->

<target name="boot_file">

  <!--
  The tibet_loadfile tag provides a default filename for an application.
  The value in this tag will be used by the boot script to see if a
  'compiled' package can be loaded.
  The children of this tag allow you to create a set of environment-
  specific overrides. For example, you could create a subtree of
  tibet_browser/ tibet_bmajor/ tibet_bminor/ tibet_hostlang/
  tibet_xmllang tags that define a file specifically for German speaking
  users wanting SVG display on IE 6. At each level if a specializer isn't
  found the boot script uses the href available at that level and
  attempts to load it if it a) exists and b) is newer than the config
  file itself.
  -->
  <tibet_loadfile href="">

    <!--
    The tibet_platform tag lets you define a platform-specific file for
    application content. Each platform tag represents an operating
    system such as linux, win, or mac. When platform isn't a
    discriminator you can leave these tags out. Typically this tag can
    help provide mapping around Mac-specific issues, particularly on IE.
    -->
    <tibet_platform value="linux" href="">

      <!--
      The tibet_browser tag lets you define a browser specific file for
      application content. Each browser tag represents a top-level
      browser identifier. Version-specific differences are handled by
      placing a tibet_bmajor and optional tibet_bminor tag below the
      tibet_browser tag. As with other tags, this tag can be placed
      directly below tibet_loadfile when platform isn't a
      descriminator.
      -->
      <tibet_browser value="nav" href="">

        <tibet_bmajor value="5" href="">
          <tibet_bminor value="0" href="">

            <!--
            The tibet_hostlang tag allows specialization on the
            nature of markup (formally known as the hostlang.
            If you want a different file vended for SVG-based UI
            you can specify that here. The value attribute should
            point to a valid DTD name for the hostlang being
            requested.  Note that the hostlang tag can be placed
            at any level in the hierarchy to avoid being
            restricted to a particular configuration.
            -->
            <tibet_hostlang value="http://www.w3.org/TR/xhtml1/DTD/xhtml-transitional.dtd" 
              href="#">

              <!--
              The tibet_xmllang tag allows specialization based
              on the user's preferred language. To create a
              file specific to German users you'd provide one of
              these tags whose href points to your German
              application file.  Note that the xmllang tag can
              be placed at any level in the hierarchy to
              avoid being restricted to a particular
              configuration.
              -->
              <tibet_xmllang value="en-us" href="/tibet/client/boot/tp_demo.html" />
            </tibet_hostlang>
          </tibet_bminor>
        </tibet_bmajor>
      </tibet_browser>
    </tibet_platform>
  </tibet_loadfile>
</target>

<!-- ============================================================= -->
<!-- TIBET boot_init target                                        -->
<!-- ============================================================= -->

<!--
This target provides for a 'boot initialization' hook. Any <tibet_script>
tags you place here will be executed prior to any boot processing other
than boot property setting. That means you can alter operation of the boot
process by providing alternative implementations of functions such as
$$stdout() for progress reporting, resetting boot parameters, etc.
-->
<target name="boot_init">
  <!--
  A pre-boot alteration sample. Here we show how you might configure the
  'stdio' functions of the boot process to alert any output or errors.
  -->
  <tibet_script>
    <![CDATA[
      // in case you want alert panels as 'status' or 'error' information
      //$$stderr = STDERR_ALERT;
      //$$stdout = STDOUT_ALERT;
    ]]>
  </tibet_script>
</target>

<!-- ============================================================= --> 
<!-- TIBET boot_prefix target                                      -->
<!-- ============================================================= -->

<!--
The boot_prefix target is where you should place any script tags you need to
configure TIBET kernel parameters (if booting TIBET) or provide other preload
code to an application package. The content of these script tags will either be
dynamically evaluated (when importing) or prepended to your application.
-->
<target name="boot_prefix">
  <!-- sample of echo using attribute rather than child content -->
  <echo message="starting application load" />

  <!--
  Here we show one scenario for overriding TIBET kernel parameters
  so that the kernel startup process is altered as we'd like.
  -->
  <tibet_script>
    <![CDATA[
      // define TIBET kernel parameters we want to override, in this case the
      // internal $$DEBUG flag which can't be set via a should* method. 
      //TIBET.$$DEBUG = true;
    ]]>
  </tibet_script>
</target>

<!-- ============================================================= -->
<!-- TIBET boot_suffix target                                      -->
<!-- ============================================================= -->
<!--
The boot_suffix target acts like an application footer, containing any
post-processing logig you want to perform. Typical uses might be running
test suites, triggering task activations, displaying the initial
application page, etc.
-->
<target name="boot_suffix">
  <!--
  The following code snippet displays the boot log in a separate window,
  presuming it is run in the context of a TIBET codeframe.
  -->
  <tibet_script>
    <![CDATA[
      //notify($nodeAsString(TIBET.getBootLog().get('log')));
    ]]>
  </tibet_script>

  <!-- sample of echo using child content rather than attribute -->
  <echo>application load complete</echo>
</target>

<!-- ============================================================= -->
<!-- Standard application targets -->
<!-- ============================================================= -->
<!--
-->

<target name="all" depends="code, docs">
  <tibet_module target="code" />
  <tibet_module target="docs" />
</target>

```

As mentioned in the section on supported tags, the tibet\_config tag lets you
add inline code to the boot process that will alter the boot environment. In
the next section we show an example of that tag being used to ensure proper
relative path resolution occurs for the 'tibet' and 'app' targets.

```
<target name="code" depends="tibet, app">
  <!--
  Use a config block here to make sure all 'tibet' module path expansion
  uses the libroot as the root path.
  -->
  <tibet_config>
    <![CDATA[
      $$setRootPath($$getLibRootPath());
    ]]>
  </tibet_config>

  <tibet_module target="tibet" />

  <!--
  Use a second config block to make sure all 'app' module path expansion
  uses the approot as the root path.
  -->
  <tibet_config>
    <![CDATA[
      $$setRootPath($$getAppRootPath());
    ]]>
  </tibet_config>

  <tibet_module target="app" />
</target>

<!-- ============================================================= -->
<!-- TIBET configuration                                           -->
<!-- ============================================================= -->

<!--
-->
<target name="tibet" depends="tibet_img, tibet_chg">
  <tibet_module target="tibet_img" />
  <tibet_module target="tibet_chg" />
</target>

<!--
-->
<target name="tibet_img">
  <!--
  Here's where you'd typically define the TIBET targets which make up
  your application "image". An example record for booting just the TIBET
  kernel is shown below:
  -->
  <tibet_module cfg="/trunk/cfg/TIBET.xml" target="base" />
</target>

<!--
-->
<target name="tibet_chg">
  <!--
  Your change sets for TIBET go here. If you have patch files from TPI or
  other changes which should load after the TIBET image but prior to your
  application's code, put them here.
  -->
  <tibet_script>
    <![CDATA[
      // you can put random code snippets in CDATA blocks like this
    ]]>
  </tibet_script>
</target>

<!-- ============================================================= -->
<!-- App configuration                                             -->
<!-- ============================================================= -->

<!--
-->
<target name="app" depends="app_img, app_chg">
  <tibet_module target="app_img" />
  <tibet_module target="app_chg" />
</target>

<!--
-->
<target name="app_img">
  <!--
  The examples below show browser-specific targets for the first page.
  Note the if="" entries on the tibet_script tags.
  -->
  <tibet_script if="tibet.nav5up">
    <![CDATA[
      TIBET.setBootProperty('uipath', '~/TIBET-INF/html/template_moz.html');
    ]]>
  </tibet_script>

  <tibet_script if="tibet.ie6up">
    <![CDATA[
      TIBET.setBootProperty('uipath', '~/TIBET-INF/html/template_ie.html');
    ]]>
  </tibet_script>
</target>

<!--
-->
<target name="app_chg">
   <!--
   Application change sets go here. A good way to work with app-level
   change sets is to define a module file for each developer, then let
   them modify that file as needed. This helps keep team development a bit
   cleaner and more manageable.
   -->
</target>

</project>
```

### Summary

Admittedly, there's a lot of information to absorb when talking about all the
options for setting up your tibet.xml file so let's look at a stripped down
version that's a working example:

```
<project name="template" default="all" basedir="~">
  <property name="tibet.libroot" value="file:///usr/local/src/tibet"/>
  <property name="tibet.uipath" value="~/TIBET-INF/html/home.html"/>

  <target name="all" depends="tibet, app">
     <tibet_module target="tibet"/>
     <tibet_module target="app"/>
  </target>

  <target name="tibet" depends="tibet_img, tibet_chg">
     <tibet_module target="tibet_img"/>
     <tibet_module target="tibet_chg"/>
  </target>

  <target name="app" depends="app_img, app_chg">
     <tibet_module target="app_img"/>
     <tibet_module target="app_chg"/>
  </target>

  <target name="tibet_img">
    <tibet_module cfg="~tibet/trunk/cfg/TIBET.xml" target="base"/>
  </target>

  <target name="tibet_chg">
  </target>

  <target name="app_img">
     <tibet_script src="~/TIBET-INF/src/template.js" />
  </target>

  <target name="app_chg">
  </target>
</project>
```

As this example shows, the tibet.xml file doesn't have to be complex to get you
up and running. In this case we've defined a custom uipath reference for the
home page, the "base" target for TIBET library code, and a single script file
reference for application-specific code to load. That's all it takes.

In the next section we'll work through an annotated copy of the
TIBETParameters.js file, the file which defines default values for TIBET's
runtime operation flags.

# TIBETParameters.js

###Introduction

While the tibet.xml file defines how your application is constructed in terms
of the various modules and scripts it will load, many of the parameters of
interest ultimately affect how TIBET will operate once your application has
loaded. The default values for virtually all of these parameters can be found
in the TIBET kernel file TIBETParameters.js.

In this section we'll walk through that file, much like we did with the
annotated tibet.xml file in the previous section. Keep in mind that you SHOULD
NOT EDIT this file. All changes can be made via the tibet.xml file. We're
presenting this file here to help ensure that you're aware of all the
configuration options open to you with TIBET.

```
// -----------------------------------------------------------------------
// PRELIMINARIES
// -----------------------------------------------------------------------
var $$TIBET = true;                 // hook for locating true TIBET frame.
                                    // Note the use of $$ as a prefix,
                                    // this is the 'internal' id for TIBET
                                    // NOTE: WE DO NOT REGISTER THIS GLOBAL

/*
The TIBET dictionary acts as a well-known focal point in the system much like
the Smalltalk dictionary in Smalltalk. We define the dictionary here IFF it's
not already defined. Why would it be defined already? You may have defined it
in the boot_prefix section of the boot system.
*/
if (self['TIBET'] == null) {
  TIBET = {}; 
}

// -----------------------------------------------------------------------
// DETECTION PARAMETERS
// -----------------------------------------------------------------------

/*
Map browser information variables to the TIBET dictionary for 'public use'
*/
TIBET.$platform = $$platform;
TIBET.$browser = $$browser;
TIBET.$b_major = $$major;
TIBET.$b_minor = $$minor;
TIBET.$r_major = $$revMajor;
TIBET.$r_minor = $$revMinor;

// NOTE you can change this to get a different default value
TIBET.$language = (($$language == '') || ($$language == null)) ? 'en-us' : $$language;
```

### Global Parameters

```
// -----------------------------------------------------------------------
// GLOBAL PARAMETERS
// -----------------------------------------------------------------------

/*
Global control parameters.

Most of these rarely need to be altered since they define operational limits
which should normally be acceptable. Exceptions are the *_PATH variables which
may need adjustment to fit your application layout in terms of framesets and
file systems. If changes are required, you normally update these in the
boot/build file within the boot_prefix target. See the tibet.xml file in the
boot system codebase for more information on how to perform that operation.
*/
```

##### "app" Paths

```
// define the path where application CSS files can be found
TIBET.addGlobal('APP_CSS_PATH', '~/TIBET-INF/css/');

// define the path where application HTML files can be found
TIBET.addGlobal('APP_HTML_PATH', '~/TIBET-INF/html/');

// define the path where application log files can be found
TIBET.addGlobal('APP_LOG_PATH', '~/TIBET-INF/log/');

// define the path where application temp files can be found
TIBET.addGlobal('APP_TMP_PATH', '~/TIBET-INF/tmp/');

// define the default XMLBase path used for XML documents
TIBET.addGlobal('APP_XML_BASE', '~/TIBET-INF/xml/');

// define the path where application XML files can be found
TIBET.addGlobal('APP_XML_PATH', '~/TIBET-INF/xml/');

// define the path where the application XSLT sheet(s) can be found.
TIBET.addGlobal('APP_XSLT_PATH', '~/TIBET-INF/xsl/');

// define the path where the application content cache files can be found.
TIBET.addGlobal('APP_CACHE_PATH', '~/TIBET-INF/tmp/');

// the file holding the TIBET activity log when $writeActivityToDisk=true
TIBET.addGlobal('ACTIVITY_LOG', '~APP_LOG_PATH/activity.xml');

// when relying on components which need buffer support what is the
// default location to use? default is a top-level frameset containing a
// frame named 'buffers'
TIBET.addGlobal('BUFFER_PATH', 'top.buffers');

// where is the default location for the listener (observe()) map? this
// path should be an absolute path using either a / or ~ prefix to
// reference libroot or approot respectively. this can be set in the
// boot script/tibet.xml files using the 'listeners' parameter.
TIBET.addGlobal('LISTENER_FILE', '~/TIBET-INF/cfg/listeners.xml');

// what is the root path to the TIBET metadata XML file used for dynamic
// loading information? this root will have the current $$browser
// reference added with a leading _ and an extension of .xml (i.e.
// metadata_moz.xml) and should be relative to the application root so
// there should be NO LEADING TILDE in this case.
// NOTE: There should be NO LEADING TILDE in front of this path.
TIBET.addGlobal('METADATA_ROOT', 'TIBET-INF/cfg/metadata');

// where is the default location for the localization string file? this
// path should be an absolute path using either a / or ~ prefix to
// reference libroot or approot respectively. this can be set in the
// boot script/tibet.xml files using the 'resources' parameter.
TIBET.addGlobal('STRING_FILE', '~/TIBET-INF/cfg/strings.xml');

// where is the default location for the uri mappings? this
// path should be an absolute path using either a / or ~ prefix to
// reference libroot or approot respectively. this can be set in the
// boot script/tibet.xml files using the 'uris' parameter.
TIBET.addGlobal('URI_FILE', '~/TIBET-INF/cfg/uris.xml');

// when displaying visual output, what is the path to the ui frame? we
// assume a top-level frameset with a frame named 'ui'.
TIBET.addGlobal('UI_PATH', 'top.ui');
```

##### "lib" Paths

```
// cgi processing will make use of this path to provide flexibility in
// server configuration
TIBET.addGlobal('CGI_PATH', '/cgi-bin');

// where should TIBET look for configuration XML files? the default is the
// cfg directory under the TIBET root
TIBET.addGlobal('CONFIG_PATH', '~tibet/trunk/cfg/');

// define the path where TIBET CSS files can be found
TIBET.addGlobal('LIB_CSS_PATH', '~tibet/trunk/lib/tibet/css/');

// define the path where TIBET HTML files such as web service behaviors,
// blank document templates, etc. can be found
TIBET.addGlobal('LIB_HTML_PATH', '~tibet/trunk/lib/tibet/html/');

// define the path where TIBET XML files such as XHTML blank document
// templates, etc. can be found
TIBET.addGlobal('LIB_XML_PATH', '~tibet/trunk/lib/tibet/xml/');

// the path to the kernel's XSLT sheet(s). These style sheets provide
// TIBET with support for primitive DOM transformations via the built-in
// XSLT processors in modern browsers.
TIBET.addGlobal('LIB_XSLT_PATH', '~tibet/trunk/lib/tibet/xsl/');

// the path to the "target namespace" root, containing namespaced modules
TIBET.addGlobal('LIB_TNS_PATH', '~tibet/trunk/src/tns/');

// the path/name of the TIBET Development Server (TDS) component. When
// empty it means the TDS is not available and attempts to use certain
// HTTP primitives may result in an UnsupportedFeature being raised.
TIBET.addGlobal('TDS_PATH', '');

// the path to the TIBET kernel version identifier data, used when doing
// version checks. note that the default version here is the one in the
// configuration directory, which is updated via the default instructions
// in the ENCACHEMENT_FILE
TIBET.addGlobal('VERSION_PATH', '~tibet/trunk/cfg/version.xml');
```

As mentioned earlier, TIBET is "dual-path aware" meaning it thinks in terms of
an "approot" and a "libroot". The variables covered here under APP PATHS and
LIB PATHS reflect that idea in that they are typically prefixed with ~
(approot) and ~tibet (libroot) respectively. When TIBET is looking for various
application resources the path settings defined in these sections become
critical.

To set these in your tibet.xml file you'd add something like the following to
your boot_prefix:

```
<tibet_script>
  <![CDATA[
    TIBET.addGlobal('CGI_PATH', '/cgi');
  ]]>
</tibet_script>
```

This approach can be used with any parameter defined via TIBET.addGlobal(). See
the boot_prefix discussion in the previous section for more information.

##### Debug Flags

```
// common debugging test flag, set this to true to turn on all if ($DEBUG)
// output. the $DEBUG setting is reserved for your debugging statements.
TIBET.addGlobal('$DEBUG', true);
TIBET.addGlobal('$$DEBUG', false);

// without the $DEBUG flags to control how much output is produced.
TIBET.addGlobal('$VERBOSE', false);
TIBET.addGlobal('$$VERBOSE', false);
```

TIBET has extensive logging and debugging support built in. These flags are
used throughout TIBET to make certain logging conditional based on debugging
status. The $$DEBUG and $$VERBOSE flags are reserved for Technical Pursuit use,
but you can leverage $DEBUG and $VERBOSE in your code.

To use these flags in your code you might write something like the following:

```
if ($DEBUG) {
   TIBET.logTrace('first arg: ' + stringValueOf(arguments[0]));
}
```

##### Resource/Process Limits

```
// limit on static arg string size. when building dynamic argument strings
// this limit is imposed. beyond this limit you should use dictionaries to
// pass named arguments instead
TIBET.addGlobal('MAX_ARGSTRING', 9);

// limit on how far back to trace when building call stacks. we leave this
// somewhat small to avoid overhead and show 'local context'
TIBET.addGlobal('MAX_BACKTRACE', 20);

// when calling asSource(), asPrintString(), etc. this controls the number
// of levels which are output before we stop our descent. This helps to
// avoid issues with circular object containments.
TIBET.addGlobal('MAX_DESCENT', 10);

// when logging is on, the value here will control how large the activity
// log can grow before it starts eliminating the oldest entries. note that
// the change log ignores this value, as does the boot log.
TIBET.addGlobal('MAX_LOGSIZE', 2500);

// warning limit for reference counts. raise() after we hit this limit.
// this helps avoid problems where we don't appear to be calling release()
TIBET.addGlobal('MAX_REFERENCE', 10);

// limit on stack recursion. the setting here will define when the
// trapRecursion() call will trigger. values greater than 100 seem to
// crash Nav before the trap can function so keep this below 100.
TIBET.addGlobal('MAX_STACK', 80);
```

##### Event/Process Timing

```
// the count of create() calls at which a CollectGarbage() call will be
// made. this is used to help tune IE performance relative to memory.
TIBET.addGlobal('GC_THRESHOLD', 1000);

// the delays in milliseconds used for Function.fork() calls.
TIBET.addGlobal('FORK_DELAY', 10);
TIBET.addGlobal('MIN_FORK_DELAY', 10);

// the delay used by processes that 'requeue' work, such as the test
// harness and boot system. in certain cases, like when working with the
// console, a background task with a high queue delay can allow the system
// to seem more responsive to the user while the background task waits
TIBET.addGlobal('QUEUE_DELAY', 10);
```

### Control Flags

The flags which follow are TIBET properties, not globals, (NOTE that they don't
use addGlobal()) and therefore they are set using <property> tags in the
tibet.xml file.

```
/*
The various flags and settings here control TIBET's runtime operation.
Many of these are provided for use AFTER the kernel has finished loading
since they can have serious performance implications if they're true now.
You normally set these in the boot_prefix section of your boot/build file. See
the tibet.xml file in the boot system codebase for more information.
*/

// version and "autoupdate" checking

// set this to true if you want TIBET to check the version number when it
// launches, allowing you to be advised of updates when they're available
if (TIBET.$checkVersion == null) {
  TIBET.$checkVersion = true;
}
```

##### Slot Caching

```
// TIBET adds significant functionality to JavaScript by placing numerous
// methods on Object.prototype. This requires us to keep caches of public
// slots on various objects since the DontEnum property isn't public
// read/write :(. This is the main reason that for/in is a *really bad
// idea* in TIBET programming. Instead you typically use one of TIBET's
// iteration methods or a TPIterator. In any case, the parameters here
// control slot cache behavior. You shouldn't normally need to change
// these since they have significant performance implications.

// Initialize cache expiration time, resetting this will cause older
// caches to be flushed on the next instance iteration. Note that this one
// can't be set during boot, it initializes itself at this time. (also
// note the $$ prefix signifying 'internal')
TIBET.$$slotExpiration = new Date().getTime();

// turn slot caching on/off, meaning the information isn't stored at all.
// setting this to false has serious performance implications but can be
// useful during certain advanced debugging situations. default is true.
if (TIBET.$cacheSlots == null) {
  TIBET.$cacheSlots = true;
}

// even if caches are built should we ignore them or use them? again,
// ignoring them full-time is a serious performance hit. default is false.
if (TIBET.$ignoreSlotCaches == null) {
  TIBET.$ignoreSlotCaches = false;
}
```

##### Content Caching

```
// TIBET caches content reps for performance reasons. The parameters here
// let us manage when those caches are used and when to rebuild them
// any content file cache older than this time will not be considered
// "current" regardless of how it appears relative to its source file.
TIBET.$$contentExpiration = 0;

// should content objects cache their generated reps (and then use them)
if (TIBET.$useContentFileCaches == null) {
  TIBET.$useContentFileCaches = true;
}

// should content objects use memory-based rep caches?
if (TIBET.$useContentMemoryCaches == null) {
  TIBET.$useContentMemoryCaches = false;
}

// should content objects use css style rep caches?
if (TIBET.$useContentStyleCaches == null) {
  TIBET.$useContentStyleCaches = false;
}
```

##### Logging, Logging, and More Logging

```
// obviously these all help during debugging and can fill up memory during
// production so configure them accordingly. also pay attention to the
// MAX_LOGSIZE parameter setting to control log sizing.
// should TIBET hold/fire signals sent prior to signaling installation?
if (TIBET.$queueLoadSignals = false) {
  TIBET.$queueLoadSignals = false;
}

// should logActivity calls actually write to the activity log?
if (TIBET.$logActivities == null) {
  TIBET.$logActivities = true;
}

// should assert() cause logging to occur? off during TIBETUnit runs.
if (TIBET.$logAssertions == null) {
  TIBET.$logAssertions = true;
}

// TIBET's change controller. should changes to the code base be logged?
if (TIBET.$logChanges == null) {
  TIBET.$logChanges = false;
}

// should log() calls and wrappers for TPException signals write output?
if (TIBET.$logErrors == null) {
  TIBET.$logErrors = true;
}

// should the inferencer log its activity?
if (TIBET.$logInferences == null) {
  TIBET.$logInferences = true;
}

// TIBET's IO (file and http) layers can log their activity. should they?
if (TIBET.$logIO == null) {
  TIBET.$logIO = false;
}

// should the system log keyboard actions? this is a useful way to get
// keyboard codes for the particular keys being pressed
if (TIBET.$logKeys == null) {
  TIBET.$logKeys = false;
}

// what output/logging level will filter the error and activity logging?
if (TIBET.$logLevel == null) {
  TIBET.$logLevel = 0; // 0 (TRACE) thru 7 (SILENT)
}

// should the system log link activations?
if (TIBET.$logLinks == null) {
  TIBET.$logLinks = false;
}

// should signals sent prior to signal installation be logged?
if (TIBET.$logLoadSignals == null) {
  TIBET.$logLoadSignals = false;
}

// should raise() calls invoke log*()? typically yes, helps debugging.
if (TIBET.$logRaise == null) {
  TIBET.$logRaise = true;
}

// should signals be logged to support signal tracing? high overhead
if (TIBET.$logSignals == null) {
  TIBET.$logSignals = false;
}

// if logError is called should the call stack names be included?
if (TIBET.$logStack == null) {
  TIBET.$logStack = true;
}

// should we log steps in content processing?
if (TIBET.$logTransforms == null) {
  TIBET.$logTransforms = false;
}

// should progress messages be displayed?
if (TIBET.$showProgress == null) {
  TIBET.$showProgress = true;
}
```

##### Debugging

```
// should native JS errors cause an alert panel display? usually not.
if (TIBET.$alertNatives == null) {
  TIBET.$alertNatives = false;
}

// forward errors to standard JS handler or capture them? unfortunately
// this doesn't always work consistently with the IE ScriptDebugger
if (TIBET.$captureErrors == null) {
  TIBET.$captureErrors = false;
}

// should add*() methods check their keys against JS/ECMA keywords etc?
// this can be a useful check to turn on when you're seeing strange
// behavior around dictionaries, just to make sure you're not conflicting
// with a built-in Javascript object, slot, or keyword of some form.
if (TIBET.$lintKeys == null) {
  TIBET.$lintKeys = false;
}

// should objects which log errors be auto-registered for debug access?
// registration means TIBET.getObjectById will find an object by OID.
// This can be very useful for debugging, but is a potential memory leak.
if (TIBET.$registerLoggers == null) {
  TIBET.$registerLoggers = false;
}

// throw native JS Error on assertion failures. This is off by default so
// assertions use only the TIBET exception framework.
if (TIBET.$throwAssertions == null) {
  TIBET.$throwAssertions = false;
}

// throw native JS Error on exception raises. This is ON by default so
// all exceptions which aren't handled by an observer will throw the
// exception as an Error whose message is the exception name.
if (TIBET.$throwExceptions == null) {
  TIBET.$throwExceptions = true;
}

// enables/disables TIBET's assert*() calls. This allows you to turn off
// any assert() calls you have in your code, dynamically if necessary.
if (TIBET.$useAssertions == null) {
  TIBET.$useAssertions = true;
}

// pop debugger if inferencing fails or is off or if an exception is
// raise? this is normally off but can be used to force activation of the
// environment's debugger (on IE/Moz) if the debugger has already be
// opened (you can't cause either one to open from the debugger; statment)
if (TIBET.$useDebugger == null) {
  TIBET.$useDebugger = true;
}

// if on Mozilla, should we try using Function.caller or is this not
// trusted? pre 1.3 Mozilla can't support 'true' due to bug #119529.
// Later versions seem to hoze up when apply is involved so again,
// we can't say true usually. When will it end? 1.8? 1.9? 2.0?
if (TIBET.$useFunctionCaller == null) {
  TIBET.$useFunctionCaller = false;
}
```

##### Content Processing

TIBET has extensive support for custom tag development, but that means what you
author and what actually goes into the browser may not be the same markup. To
assist with debugging the output of your tag processing chains, TIBET lets you
write activity logs, content transformation stages, and the strings found in
TPDocument.write() calls to disk for review. It's slow, but sometimes critical.

```
// should transformations made by the processContent call checkpoint?
// Normally this is off for production and on for development.
if (TIBET.$useContentCheckpoints == null) {
  TIBET.$useContentCheckpoints = false;
}

// serious debugging flag. this will cause TIBET to write out log entries
// as they occur so you can attempt to debug crashing bugs (usually Moz).
// the name of the log file is set in the ACTIVITY_LOG parameter.
if (TIBET.$writeActivityToDisk == null) {
  TIBET.$writeActivityToDisk = false;
}

// serious debugging flag. this will cause TIBET to write out content
// checkpointed during page processing so you can see intermediate forms
if (TIBET.$writeContentCheckpoints == null) {
  TIBET.$writeContentCheckpoints = false;
}

// serious debugging flag. this will cause TIBET to write out content
// written via the TPDocument.write method so you can view content that
// may be corrupting the browser (usually Moz)
if (TIBET.$writeDocumentWrites == null) {
  TIBET.$writeDocumentWrites = false;
}
```

##### Method Tracing

```
// don't set any of these to true here...they're here to keep them with
// the remaining flags but if you set them this early your TIBET app won't
// start up properly. Once the kernel's been loaded these operations can
// be very effective debugging and profiling aids.

// should TIBET methods log their arguments and return values?
if (TIBET.$useLoggingMethods == null) {
  TIBET.$useLoggingMethods = false;
}

// should TIBET methods log their call times?
if (TIBET.$useProfilingMethods == null) {
  TIBET.$useProfilingMethods = false;
}
```

##### Inferencing, Inheritance, and DoesNotUnderstand

```
// should DNU methods be created? this one's off early in the load
// and then transitioned to 'on' after the core is up and running.
if (TIBET.$createDNUs == null) {
  TIBET.$createDNUs = false;
}

// it's occasionally useful to see what *would* have happened --
// particularly when using inferencing depth/strictness controls.
if (TIBET.$invokeInferences == null) {
  TIBET.$invokeInferences = true;
}

// NOTE NOTE NOTE:
// this is OFF at startup and gets enabled once the kernel has loaded to
// avoid load problems
if (TIBET.$useBackstop == null) {
  TIBET.$useBackstop = false;
}

// multiple inheritance on/off. backstop must be on for this to work.
// DEPRECATED - will probably go away before the final release.
if (TIBET.$useGuardians == null) {
  TIBET.$useGuardians = true;
}

// should inferencing be enabled. we never run with this off any more. it
// may well go away before the final release so consider it DEPRECATED.
if (TIBET.$useInferencing == null) {
  TIBET.$useInferencing = true;
}
```

##### Memory Management

```
// TIBET's use of create() allows us to control memory allocation by
// reusing old instances. This is a feature used specifically for Arrays
// and Signals at the moment. It may be expanded in the future.
// should object creation be tracked? this allows us to see how many
// objects get created, but imposes a performance penalty. normally off.
if (TIBET.$trackCreates == null) {
  TIBET.$trackCreates = false;
}

// when tracking creates, should we also track create call stack paths?
if (TIBET.$trackCreatePaths == null) {
  TIBET.$trackCreatePaths = false;
}
```

##### Signaling / Notification

```
// should duplicate signal interest registrations be allowed?
if (TIBET.$allowDuplicateInterests == null) {
  TIBET.$allowDuplicateInterests = false;
}

// should signal map entries be truly removed, or merely flagged? if this
// is true then the flag is used and the interests remain visible but
// inactive which is useful for debugging
if (TIBET.$removeInterestsViaFlag == null) {
  TIBET.$removeInterestsViaFlag = false;
}

// should Observe and Ignore signals be used, or should registration
// methods invoke the signal map directly to avoid overhead?
if (TIBET.$useRegistrationSignals == null) {
  TIBET.$useRegistrationSignals = false;
}
```

##### Metadata Management

```
// should we cache child (subtype) references?
if (TIBET.$cacheCNames == null) {
  TIBET.$cacheCNames = true;
}

// should we cache child (subtype) names?
if (TIBET.$cacheChildren == null) {
  TIBET.$cacheChildren = true;
}

// should we cache parent (supertype) references?
if (TIBET.$cacheParents == null) {
  TIBET.$cacheParents = true;
}

// should we cache parent (supertype) names?
if (TIBET.$cachePNames == null) {
  TIBET.$cachePNames = true;
}

// should we keep metadata on attributes? (VERY SLOW loads)
if (TIBET.$trackAttributeMetadata == null) {
  TIBET.$trackAttributeMetadata = false;
}

// should we keep metadata on methods? (SLOWER loads)
if (TIBET.$trackMethodMetadata == null) {
  TIBET.$trackMethodMetadata = false;
}

// should we load metadata from a cache file? true if using require()
if (TIBET.$useMetadataCache == null) {
  TIBET.$useMetadataCache = true;
}
```

##### API Conformance

```
// IE doesn't support strict ECMA-compliance unless patched, but it's slow
if (TIBET.$useStrictECMA == null) {
  TIBET.$useStrictECMA = true;
}
```

##### UI Operation

```
// what 'mode' are we in: devl, test, or prod. this setting along with the
// online/offline setting determine URI resolution results. note that the
// strings used here are arbitrary and you can create your own to divide
// your application into multiple modes for testing purposes.
// see $offline notes below for more information...
if (TIBET.$usermode == null) {
  TIBET.$usermode = 'devl';
  //TIBET.$usermode = 'test';
  //TIBET.$usermode = 'prod';
}

// are we currently running 'offline' or 'online'? this setting along with
// the usermode setting will determine how the pinpoint call looks up URI
// references to allow alternative servers and or storage locations. the
// default is to presume 'online' operation unless the user has responded
// to a "work offline" prompt provided by you when an HTTP connection
// times out or a similar error occurs.
if (TIBET.$offline == null) {
  TIBET.$offline = false;
}
```

##### Type Construction

```
// should TIBET enforce type uniqueness during addSubtype operation. the
// default is true, but this can be flipped to allow reloading during
// development.
if (TIBET.$uniqueTypes == null) {
  TIBET.$uniqueTypes = true;
}
```

### Summary

As this section has shown, TIBET is extremely configurable, providing extensive
support for logging, debugging, memory management (particularly tracking down
object creation overhead in your applications), and more. Hopefully this
section has given you the information you need to control TIBET's runtime
operation to help you with your development process.

For specific examples of how some of these flags can be very useful, see the
TIBET Developer Kit (TDK) Guide and the TIBET Cookbook, which offers recipes
based on alternative parameter settings.
