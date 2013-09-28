The components of TIBET all share a standard foundation -- the TIBET Kernel.

The kernel provides a set of APIs TIBET developers can count on across
all supported environments. The TIBET kernel, in conjunction with
TIBET's unique application framing, provides the foundation for all
your other development work.

### Kernel "Framing"

For performance reasons TIBET leverages a unique multi-iframe design.

At window.top or 'top' in browser parlance, is the TIBET "code frame"
where the TIBET kernel and your application code reside. Within the top
frame TIBET creates multiple iframes, one of which completely covers
the window surface. This "ui frame" is where your application renders
all of its individual screens.

By separating the code, ui, and data frames, TIBET allows you to
completely flush the UI without loss of shared page data and without the
overhead of additional cache checks or parsing of code. You can clear a
UI or data frame at any time, flushing the iframe's memory and starting
fresh. You can also force a full reload of the code frame if necessary.

The configuration of the root iframes is done by template files in the
TIBET `dna` directory which are cloned by your individual applications.
You never have to manually worry about their configuration yourself.

By using the `tibet` command to create your application along with a
supported template from the `dna` directory all you have to do is load
the index.html file in a supported browser and the kernel will load.

### Kernel Layers

While we often refer to the kernel as if it were a single component
it's actually composed of three layered modules:

- [The MicroKernel](#microkernel) - Container-abstraction primitives and
  interfaces.
- [The CS Kernel](#cskernel) - Language extension APIs for large applications.
- [The UI Kernel](#uikernel) - UI primitives, types, templates, and styles. 

On the server "the kernel" typically refers to just the first two
layers. On the client it encompasses all three layers. In both
cases the kernel is typically deployed as a single minified and
optimized package of code that is loaded and parsed once on startup.


<a id="microkernel" href="#"></a>
# TIBET MicroKernel (TMK)

The TIBET MicroKernel or TMK is a container-abstraction layer which
hides JavaScript differences from your applications. You can think of
the TMK as TIBET's virtual machine layer, encapsulating and normalizing
client and server-based JavaScript functionality across all the
environments TIBET supports.

Via the TMK your applications have access to:

- logging w/stack traces,
- common error handling,
- standardized I/O apis,
- runtime environment data,
- configuration management,
- argument/url parsing,
- JSON & XML primitives,
- common event handling,
- dynamic loader APIs,
- other core services.

The TMK is loaded for every execution context in TIBET.

The first thing every TIBET application must load, regardless of
environment, is the TMK. The TMK is typically packaged as `tibet.js` and
is referenced in the index.html file for your application template.
 
### TMK Components

Bottom-up, the TMK's individual sub-component layers include:

    + --------------- +   Simple console object API normalization. See
    |     Console     |   http://github.com/cowboy/javascript-debug. This
    + --------------- +   provides baseline logging output hooks.

    + --------------- +   Consistent call-stack capture logic which is
    |     Stacker     |   output along with log messages as needed. See
    + --------------- +   http://github.com/eriwen/javascript-stacktrace

    + --------------- +   The sniffer sets the values found in TP.env
    |     Sniffer     |   such as js engine, device, OS, etc. This is
    + --------------- +   implemented as TP.sys.hasFeature and friends.

    + --------------- +   Standard device/env capabilities/primitives.
    |    Primitives   |   The lowest virtual machine layer of
    + --------------- +   TIBET, providing consistent APIs.

    + --------------- +   API extensions to the "Big 8" JavaScript
    |     CoreAPI     |   types, particularly Array, Number, and String.
    + --------------- +   See underscore.js, prototype.js, et. al.

    + --------------- +   The arglist determines content for TP.argv.
    |     Arglist     |   Parses command line args or url bar text. See
    + --------------- +   http://github.com/substack/node-optimist.

    + --------------- +   Base IO for reading config based on TP.argv.
    |     CoreIO      |   File, http(s), socket, localdb, and cookie
    + --------------- +   data are all possible configuration sources.

    + --------------- +   XML capabilities, particularly SAX parsing.
    |     XML API     |   Foundational for Shell and config options.
    + --------------- +   See jsdom, jssax, etc for components.

    + --------------- +   Manages app configuration flags/switches.
    |     Config      |   Set/getcfg and defaults for known values
    + --------------- +   and env settings (dev, test, prod, etc).

    + --------------- +   Colorized, customizable log infrastructure.
    |     Logger      |   Logging made sexy based on config data.
    + --------------- +   See Mocha's options for examples.

    + --------------- +   Low-level event hooks/signaling and promises.
    |    CoreEvents   |   Overlaid by more powerful code in the TCK layer.
    + --------------- +   See https://github.com/kriszyp/node-promise.git

    + --------------- +   IO routines to round out IO isolation layer.
    |     MoreIO      |   Additional IO primitives for shell support.
    + --------------- +   See ncurses etc. for potential for cmdline.

    + --------------- +   Module/bundle import functionality. Uses TIBET
    |     Loader      |   manifest format, but should be compatible with
    + --------------- +   AMD spec. See YUI.Loader, require.js, LabJS, etc.

Although these are shown as separate component layers, like all TIBET
Kernel code, the TMK is deployed as a minified block of code optimized
for loading and parsing in all supported environments.

##### TMK Startup

You may notice that the TMK includes the [TIBET Loader](The-TIBET-Loader).

By default once the TMK has loaded the Loader is invoked via the onload
handler in index.html. From there the loader's boot sequence takes over
and loads any unloaded kernel layers, application modules, or tag sets
designated for initial loading.

<a id="cskernel" href="#"></a>
# The TIBET CS Kernel (TCK)

The TIBET Client/Server (CS) Kernel provides language extensions to both
client and server-side JavaScript containers. The focus of these language
extensions is the construction of large-scale applications in JavaScript.

Our experience tells us JavaScript has several weaknesses with respect
to large application development, in particular: 

- Inadequate support for object-oriented programming paradigms. 
- Inconsistent support for event-driven programming paradigms.
- All-or-nothing model for error handling (many devs choose nothing).
- Missing types for URL and other core web concepts/constructs.
- Missing support for higher-level abstractions and augmentation.

If you'd like understand why we feel these are limitations read [The Zen
Of TIBET](http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) which
provides a good overview of our design goals, beliefs, and priorities.


### TCK Components

Bottom-up, the sub-component layers of the TCK include:

    + --------------- +   TIBET's powerful OO foundation, including a true
    |  MetaObject/OO  |   metaobject layer, full inheritance for types
    + --------------- +   and instances, and extended reflection support.

    + --------------- +   A unified event-handling framework aka the Grid.
    | Signaling/Event |   Builds on CoreEvent support in the TMK. See 
    + --------------- +   documentation on The Grid for more information.

    + --------------- +   Recoverable error/exception handling framework.
    | Exception/Error |   A signal-based exception subsystem which avoids
    + --------------- +   pure try/catch and unifies with the TMK Logger.

    + --------------- +   Expanded collection and data structure support
    | Data Structures |   including state-change signaling integration.
    + --------------- +   Native type additions may be included here.

    + --------------- +   Event-centric state machine support, which allows
    |  State Machine  |   any object in TIBET to produce or consume state
    + --------------- +   transition events as part of its operation.

    + --------------- +   Unified support for running both synchronous and 
    |   Job Control   |   asynchronous jobs which might include using 
    + --------------- +   worker threads, timeouts, intervals, etc.

    + --------------- +   Service/Request/Response management and core types.
    | Workflow Types  |   This layer unifies how TIBET interacts with local 
    + --------------- +   and remote services regardless of sync/async.

    + --------------- +   URL, DOCTYPE, MIME, Node, and other web types
    |  Web/WWW Types  |   and related primitives. This layer lets you work
    + --------------- +   with the core objects of the web with ease.

    + --------------- +   Localization and internationalization APIs.
    |  Localize/i18n  |   Includes language and device abstractions that
    + --------------- +   are suitable on both client and server.

    + --------------- +   Simple routines to normalize I/O specific to
    |   Terminal I/O  |   terminal or command line use. Provides a UI
    + --------------- +   via alert, confirm, prompt, etc. for the CLI.

Note that a small set of UI-related features which can be normalized
between a browser and a terminal are supported in the CS Kernel. This
allows simple calls such as alert, confirm, and prompt to function in
all contexts although the specifics of the UI may vary.


<a id="uikernel" href="#"></a>
# The TIBET UI Kernel (TUK)

The TIBET UI Kernel (TUK) contains code which is only appropriate for
delivery to devices with a standard web UI layer (aka a native Window
object). As such, the UI kernel adds support for working with CSS, UI
events, and other technologies which are not useful or appropriate in a
server context.

### TUK Components

With no particular layering, the sub-components of the TUK include:

    + --------------- +   Standard mouse, touchpad, and other UI device 
    |    Device API   |   event interfaces. Objects for Mouse, etc.
    + --------------- +   are included here. Yes, you can observe(Mouse);

    + --------------- +   Routines and classes for handing CSS files as well
    |     CSS API     |   as runtime CSS manipulation and reflection. Note that
    + --------------- +   templated CSS such as LESS can be plugged in here.

    + --------------- +   DOM support, specifically UI-hosted DOM operations. 
    |    DHTML API    |   This differs from TIBET's lower-level XML support 
    + --------------- +   where the document object is not in a UI window.

    + --------------- +   SVG and Canvas interfaces. Built on a foundation of
    |   Graphics API  |   d3.js and extended as needed to handle Canvas apis,
    + --------------- +   gradients, shadows, and CSS3-driven visual effects.
 
    + --------------- +   Unified API for processing XML via XSLT. This
    |     XSLT API    |   API is used to process stylesheet processing 
    + --------------- +   instructions as well as tag templates and data.

Note that XSLT support is potentially a CS Kernel component and it will
likely migrate to the CS Kernel once a stable XSLT module is available
for Node.js. In the interim it resides in the UI kernel.


