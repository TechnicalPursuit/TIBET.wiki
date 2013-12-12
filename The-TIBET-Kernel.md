From our earliest days building <a
href="http://technicalpursuit.com/docs/TheOriginsOfTIBET.pdf"
target="_blank">Enterprise-scale web applications</a> we realized
eliminating HTTP overhead was central to creating high-performance,
scalable, web applications. Coupled with that was the realization that
enterprises need to support multiple applications, applications which
can often benefit from shared infrastructure.

Reducing HTTP overhead led us to an architecture which loads code once
rather than with every page. Supporting multiple applications
efficiently led us to factor that code into a shared library of
standardized APIs. A web kernel of sorts.

Over the years that kernel concept has evolved to become the foundation
of all TIBET applications -- the TIBET Kernel.

### Kernel Goals

The kernel provides layered APIs whose primary goals are to support:

- normalization of different JavaScript engine/environment feature sets,
- common service infrastructure for both client and server components, and
- development tools and infrastructure for desktop-style web applications.

### Kernel Modules

While we often refer to the kernel as if it were a single component it's
actually three layered modules:

- [The MicroKernel](#microkernel) - Container-abstraction primitives and
  interfaces.
- [The CS Kernel](#cskernel) - Language extension APIs for large applications.
- [The UI Kernel](#uikernel) - UI primitives, types, templates, and styles. 

The MicroKernel is the only layer of the kernel which must be loaded for
all execution contexts and configurations.

<a id="configurations" href="#"></a>
### Kernel Configurations

The layering of the kernel supports the specific needs of the different
execution contexts we support: the command line (CLI), the server, and
the client:

- The [TIBET CLI](The-TIBET-Command-Line-(CLI\)) uses just the MicroKernel.
- The [TIBET Server](The-TIBET-Server) kernel leverages the MicroKernel
  and CS Kernel modules.
- The [TIBET Client](The-TIBET-Client) relies on all three kernel
  modules.

<img src="./images/kernel_configurations.jpg" height="65%" width="65%"/>

##### Configuration Management

The [TIBET Loader](The-TIBET-Loader), a key component of the
MicroKernel, is responsible for loading the right kernel modules as well
as your application extensions based on data in your TIBET manifest
file.

### Kernel Framing

One of the differences between TIBET and many other JavaScript frameworks is
that TIBET is designed to load and stay resident, loading your application
logic once per application activation, not repeatedly with every page. 

For optimal single-page performance TIBET employes a unique multi-iframe design.

The browser's `top` window is used as a code frame where TIBET's kernel and
your application code reside. A separate UI frame completely covers the
visible surface of the window. This UI frame is where your application renders
all of its individual screens. Optional data frames can be used to provide
control over client-side data management.

<img src="./images/kernel_framing.jpg" height="65%" width="65%"/>

By using separate iframes for code, data, and UI TIBET's design mirrors
the separation of concerns found in MVC (Model-View-Controller) designs.
This approach allows you to flush the UI (the view) without loss of
model data or related controller logic. It also makes writing
larger desktop-scale applications much more manageable.

<a id="microkernel" href="#"></a>
# The MicroKernel (TMK)

The TIBET MicroKernel or TMK is a container-abstraction layer, a virtual
machine of sorts, which hides JavaScript differences across client-side
and server-side JavaScript engines.

In addition to smoothing out the rough edges of various JavaScript
implementations the TMK also ensures that things like I/O, for which no
true standard exists, can be accessed using a consistent set of APIs.

Via the TMK your applications have access to low-level APIs for:

- logging/stack traces,
- raw error handling,
- I/O and data storage,
- runtime environment data,
- configuration management,
- argument/url parsing,
- JSON & XML parsing,
- unified event handling,
- dynamic code loading.

At the TMK level these APIs come in the form of what we call primitives,
a set of functions which are collectively found on the `TP` namespace
object. These primitives follow a naming convention such that all
primitives for working on a document will be of the form TP.document\*,
all primitives for working with an element are of the form TP.element\*,
and so on.

Code outside the TMK relies extensively on these primitives, calling
them rather than their native counterparts. This layered approach means
that by porting the primitives we effectively port TIBET. This has
allowed us to keep TIBET running over a ten-plus year timespan across
dozens of browser environments.

### TMK Components

The following sections provide a brief overview of each subcomponent
layer in the TMK. Where a reference to an existing project is mentioned
you can assume that project inspired the TMK version or provided
valuable use-case information.

<img src="./images/tmk_modules.jpg"/>

##### Console

Simple `console` object API normalization. This provides baseline
logging output hooks for all TIBET-enabled frames. This loads first so
everything in TIBET can count on consistent low-level logging. See
http://github.com/cowboy/javascript-debug as a related example.

##### Stacker
Consistent call-stack capture logic which can be output along with log
messages as needed. Augments `console` logging layer with a way to dump
debugging data. See http://github.com/eriwen/javascript-stacktrace.

##### Sniffer
The sniffer sets the values found in TP.env such as JS engine, device,
OS, etc. This is implemented as TP.sys.hasFeature (feature detection)
and TIBET's isUA() user agent testing. This functionality ensures we can
always load the proper primitives for the current JS container.

##### Primitives
The baseline JS normalization layer. The lowest virtual machine layer of
TIBET. Primitives here are those essential to loading subsequent layers.
Aspects of modernizr and other shim/polyfill libraries are found here.

##### CoreAPI
API extensions to the Big 8 JavaScript types, particularly Array,
Number, and String. TIBET unabashedly augments native prototypes.
Aspects of underscore.js, underscore.string.js, prototype.js, and
similar low-level extension libraries are here.

##### Arglist
The arglist determines content for TP.argv which is provided for both
client and server. This module provides a way to parse both command line
args and/or url bar text. Command-line parsing inspired by modules such
as http://github.com/substack/node-optimist. URL parsing is based on
simple parameter processing with certain TIBET conventions.

##### CoreIO
Base IO primitives for reading startup configuration data based on
TP.argv. File, http(s), socket, localdb, IndexedDb, and cookie data are
all possible configuration sources. Cookies are deprecated for this
purpose however due to performance considerations.

##### XML API
XML capabilities, particularly SAX parsing. Foundational for reading
configuration data and processing low-level TIBET Shell scripts. 
The jsdom and jssax modules provide good source components here.

##### Config
Manages app configuration flags/switches. Set/getcfg and defaults for
known values and env settings (dev, test, prod, etc). Note that config
and env are different. The env is read-only. The config is writable.

##### Logger
Colorized, customizable log infrastructure. Logging made sexy based on
config data settings. See Mocha's options for examples. Our goal here is
logging that's readable and powerful enough it actually helps with
debugging :).

##### CoreEvents
Low-level event hooks/signaling and promises. Overlaid by more powerful
code in the TCK layer. See https://github.com/kriszyp/node-promise.git
for background on promises. The rest is foundational for the Event Tap
portion of TIBET's signaling subsystem.

##### MoreIO
IO routines to round out IO isolation layer. Additional IO primitives
for CLI support. See ncurses etc. for examples of server-side support 
for an interactive command line UI.
  
##### Terminal IO
Simple routines to normalize I/O specific to terminal or command line
use. Provides a UI via alert, confirm, prompt, etc. for the CLI. Based
on complexity this layer may load earlier in the sequence.

##### Loader
Module/bundle import functionality. Uses TIBET manifest format but
should be compatible with AMD spec. See YUI.Loader, require.js, LabJS,
etc. but based on a fundamentally different approach based on manifests.

### Overlays And Patches

One thing to be aware of, particularly with respect to the TMK, is that
functionality in the TMK can be overwritten by subsequent layers of the
kernel. Bootstrap-level functions can be replaced by more powerful ones
as the kernel loads. 

Our desire to support overlays within the kernel and as a means by which
you can patch your applications has implications for how we structure
our code. You can read more about that in the documentation on the
[TIBET Loader](The-TIBET-Loader).

### TMK Feature Cutoff

The determination of whether a feature is part of the TMK or not is based
entirely on whether that feature is necessary for proper operation of the [TIBET
CLI](The-TIBET-Command-Line-(CLI\)). That might make it sound like
there's not much to the TMK, however since the CLI makes use of both the
[TIBET Loader](The-TIBET-Loader) and the [TIBET Shell](The-TIBET-Shell)
there's a lot of core functionality in the TMK layer.

Functionality which isn't necessary for the CLI is found in the CS
Kernel rather than the MicroKernel.


<a id="cskernel" href="#"></a>
# The Client/Server Kernel (TCK)

The TIBET Client/Server (CS) Kernel provides language extensions to both
client and server-side JavaScript containers. The primary focus of these 
extensions is the construction of large-scale applications in JavaScript.

Our experience tells us JavaScript has several weaknesses with respect
to large application development including:

- inadequate support for object-oriented programming paradigms,
- inconsistent support for event-driven programming paradigms,
- all-or-nothing model for error handling with little async support,
- missing types for URL and other core web concepts/constructs,
- missing support for higher-level abstractions and augmentation.

If you'd like understand why we feel these are limitations read [The Zen
Of TIBET](http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) which
provides a good overview of our design goals, beliefs, and priorities.

### TCK Components

Both the [TIBET Client](The-TIBET-Client) and [TIBET Server](The-TIBET-Server)
rely on the foundation provided by the TCK. This layer coupled with the
TMK provide the baseline of what we call the "common kernel", the kernel
which is common to TIBET on both sides of the wire.

<img src="./images/tck_modules.jpg"/>

##### MetaObject / Object Oriented Baseline

TIBET's powerful OO foundation, including a true metaobject layer, full
inheritance for types and instances, and extended reflection support.
Our [approach to OO](TIBET-OO) is class-based as provided by languages
such as Smalltalk and Self. Types inherit. Instances inherit. Mixins are
supported. Guardians (aka delegates) are supported. And a few more
twists :).

##### Signaling / Events

The remaining components of TIBET's unified event-handling framework aka
the [Grid](The-TIBET-Grid). Builds on CoreEvent support in the TMK.

##### Exception / Errors

Recoverable error/exception handling framework. A signal-based exception
subsystem which avoids pure try/catch and unifies with the TMK Logger.

##### Data Structures

Expanded collection and data structure support including state-change
signaling integration. Native type additions are also included here.

##### State Machines

Event-centric state machine support, which allows any object in TIBET to
produce or consume state transition events as part of its operation.

##### Job Control

Unified support for running both synchronous and asynchronous jobs which
might include using worker threads, timeouts, intervals, etc.

##### Workflow Types

Service/Request/Response management and core types. This layer unifies
how TIBET interacts with local and remote services regardless of
sync/async.

##### WWW Types

URL, DOCTYPE, MIME, Node, and other web types and related primitives.
This layer lets you work with the core objects of the web with ease.

##### Localization / I18N
Localization and internationalization APIs. Includes language and device
abstractions that are suitable on both client and server.


<a id="uikernel" href="#"></a>
# The UI Kernel (TUK)

The TIBET UI Kernel (TUK) contains code which is only appropriate for
delivery to devices with a standard web UI layer (aka containers which 
include a native Window object). As such, the UI kernel adds support for
working with CSS, UI events, and other technologies which are not useful
or appropriate in a typical server context.

It's important to point out that the UI Kernel does NOT include widgets.

In TIBET all widgets are tags. As a result, widgets in TIBET are found
in the [TIBET Tag Library](The-TIBET-Tag-Library). If you're interested
in learning more about widget and tag functionality review the tag
library documentation and the discussion of the [Tag
System](The-TIBET-Tag-System).

### TUK Components

There's no particular ordering to the components in the TUK. Each of the
submodules is relatively independent so the order here does not
necessarily reflect load order or any other form of dependency.

<img src="./images/tuk_modules.jpg"/>

##### Device API

Standard mouse, touchpad, and other UI device event interfaces. Objects
for Mouse, Keyboard, etc. are included here. In TIBET we support loading
localized keymap files for different keyboards (USASCII101 is standard)
as well as supporting new devices for specific event handling as needed.

##### CSS API

Routines and classes for handing CSS files as well as runtime CSS
manipulation and reflection. Note that templated CSS engines such as
LESS can be plugged in here. (LESS is supported by default).

##### DHTML API

DOM support, specifically UI-hosted DOM operations. This differs from
TIBET's lower-level XML support where the document object is not in a UI
window, hence the DHTML moniker. We distinguish DOM from DHTML to the
degree that DHTML is concerned with DOM manipulations which occur 
within a Window context.

##### Graphics API

SVG and Canvas interfaces. Built on a foundation of d3.js and extended
as needed to handle Canvas apis, gradients, shadows, and CSS3-driven
visual effects. (Future).

##### XSLT API

Unified API for processing XML via XSLT. This API is used to process
stylesheet processing instructions as well as tag templates and data.

Note that XSLT support is potentially a CS Kernel component and it will
likely migrate to the CS Kernel once a stable XSLT module is available
for Node.js. In the interim XSLT support resides in the UI kernel.


# Kernel + Shell + Tags

The full kernel is the heart of the TIBET codebase, representing one
third to one half of the code. What's in the rest? The
[Shell](The-TIBET-Shell) and namespaces of tags and helpers, aka the
[Tag Library](The-TIBET-Tag-Library).

This kernel+shell+tags approach is a central organizing model for TIBET.
Every application loads the kernel, then loads whatever unique subset of tags 
and helper types is appropriate to the specific needs of that
application. The shell serves as the execution engine for those tags,
relying on the functionality of the kernel to provide a solid
foundation.

