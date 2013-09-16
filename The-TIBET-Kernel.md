The components of TIBET all share a common foundation -- the TIBET Kernel.

The kernel provides a comprehensive set of language and library features
all TIBET developers can count on, all written in "100% pure JavaScript".

While we often refer to the kernel as if it were a single piece of code the
reality is that the kernel is composed of three layered modules:

- [The MicroKernel](#microkernel) - Core "container abstraction"
  primitives and interfaces.
- [The CS Kernel](#cskernel) - Core "language extension" APIs for client
  and server.
- [The UI Kernel](uikernel) - Core user interface primitives, types,
  templates, and styles. 
 
<a id="microkernel" href="#"></a>
### TIBET MicroKernel (TMK)

The TIBET MicroKernel or TMK is a container-abstraction layer which
hides JavaScript container differences from your applications. You can
think of the TMK as TIBET's "virtual machine layer", encapsulating and
normalizing client and server-based JavaScript container functionality.

Via the TMK your applications have access to consistent environment and
feature data, option/argument parsing, configuration flag management,
logging and error-handling, low-level event-handling, common I/O, and
other core services using APIs that are consistent for all containers.

##### TMK Components

Here's a look at the TMK's components from bottom up:

    + --------------- +   Simple console object API normalization. See
    |     Console     |   http://github.com/cowboy/javascript-debug. This
    + --------------- +   provides baseline logging output hooks.

    + --------------- +   Consistent call-stack capture logic which is
    |     Stacker     |   output along with log messages as needed. See
    + --------------- +   http://github.com/eriwen/javascript-stacktrace

    + --------------- +   The sniffer sets the values found in TP.env
    |     Sniffer     |   such as js engine, device, OS, etc. This is
    + --------------- +   implemented as TP.sys.hasFeature and friends.

    + --------------- +   Common device/env capabilities/primitives.
    |    Primitives   |   The base "virtual machine" layer of
    + --------------- +   TIBET, offering common API across containers.

    + --------------- +   API extensions to the "Big 8" JavaScript
    |     CoreAPI     |   types, particularly array, hash, and string.
    + --------------- +   See underscore.js, et. al.

    + --------------- +   The arglist determines content for TP.argv.
    |     Arglist     |   Parses command line args or url text. See
    + --------------- +   http://github.com/substack/node-optimist.

    + --------------- +   Base IO for reading config based on TP.argv.
    |     CoreIO      |   File, http(s), socket, localdb, and cookie
    + --------------- +   data are all possible configuration sources.

    + --------------- +   XML capabilities including SAX parsing.
    |     XML API     |   Foundational for Shell and config options.
    + --------------- +   See jsdom, jssax, etc for components.

    + --------------- +   Manages app configuration flags/switches.
    |     Config      |   Set/getcfg and defaults for known values
    + --------------- +   and env settings (dev, test, prod, etc).

    + --------------- +   Colorized, customizable log infrastructure.
    |     Logger      |   Logging made "sexy" based on config data.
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

Note that although these are shown as separate components, like all
TIBET Kernel code, the TMK is deployed as a minified block of code
optimized for loading and parsing in all supported environments.


<a id="cskernel" href="#"></a>
### The TIBET CS-Kernel (TCK)

The TIBET CS (Client/Server) Kernel or TCK's primary role is to provide
language extensions to client-side and server-side JavaScript containers.
The focus of the functionality in the TCK is on supporting construction of
large, desktop-style applications in JavaScript.

Our experience tells us JavaScript has several key weaknesses
with respect to large application development, in particular: 

- Inadequate support for object-oriented programming paradigms. 
- Inconsistent support for event-driven programming paradigms.
- All-or-nothing model for error handling (many devs choose "nothing").
- Missing types for URL and other core web concepts/constructs.
- Missing support for higher-level abstractions and augmentation.

TCK components are focused on addressing these limitations.

##### TCK Components

The key components within the CS kernel include:

    + --------------- +   TIBET's powerful OO foundation, including a true
    |  MetaObject/OO  |   metaobject layer, full inheritance for types
    + --------------- +   and instances, and exceptional reflection support.

    + --------------- +   A unified event-handling framework and a core set
    | Signaling/Event |   of types related to signaling in all forms. Builds
    + --------------- +   constructively on CoreEvent support in the TMK.

    + --------------- +   Recoverable error/exception handling framework.
    | Exception/Error |   A signal-based exception subsystem which avoids
    + --------------- +   pure try/catch and unifies with TMK logging.

    + --------------- +   Expanded collection and data structure support
    | Data Structures |   including state-change signaling integration.
    + --------------- +

    + --------------- +   Unified support for running both synchronous and 
    |   Job Control   |   asynchronous "jobs" which might include using 
    + --------------- +   worker threads, timeouts, intervals, etc.

    + --------------- +   Event-centric state machine support, which allows
    |  State Machine  |   any object in TIBET to produce or consume state
    + --------------- +   transition events as part of its operation.

    + --------------- +   URL, DOCTYPE, MIME, Node, and other web types
    |  Web/WWW Types  |   and related primitives. This layer lets you work
    + --------------- +   with the core objects of the web with ease.

    + --------------- +   Service/Request/Response management and core types.
    | Workflow Types  |   This layer unifies how TIBET interacts with local 
    + --------------- +   and remote services regardless of sync/async.

    + --------------- +   Localization and internationalization APIs.
    |  Localize/i18n  |   Includes language and device abstractions that
    + --------------- +   are suitable on both client and server.

    + --------------- +   Simple routines to normalize I/O specific to
    |   Terminal I/O  |   terminal or command line use. Provides a "UI"
    + --------------- +   via alert, confirm, prompt, etc. for the CLI.

<a id="uikernel" href="#"></a>
### The TIBET UI Kernel (TUK)

The TIBET UI Kernel (TUK) contains code which is only appropriate for
delivery to devices with a standard web user interface layer. As such,
the UI kernel adds support for working with CSS, UI events, and other
technologies which are not useful or appropriate in a server context.

As with the other kernel layers, the UI Kernel is composed of several
individual components, each of which is focused on unifying how you
interact with the user.

    + --------------- +   Common mouse, touchpad, and other UI device 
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
 
    + --------------- +   Unified API for processing XML via XSLT. Note that 
    |     XSLT API    |   this is currently in the UI kernel largely due to 
    + --------------- +   lack of support in Node.js. Could be CS Kernel.

Note that a minimal set of UI-related features which can be normalized between a
browser and a terminal are supported in the CS Kernel. This allows simple calls
such as alert, confirm, and prompt to function in all contexts.
