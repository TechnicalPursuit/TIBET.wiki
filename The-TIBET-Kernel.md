# Overview

The components of TIBET all share a common foundation -- the TIBET Kernel.

The kernel provides a comprehensive set of language and library extensions all
TIBET developers can count on, all written in "100% pure JavaScript".

While we often refer to the kernel as if it were a single piece of code the
reality is that the kernel is composed of multiple layers and components:

- [The MicroKernel](#microkernel) - Core "container abstraction" primitives and
  interfaces.
- [The CS Kernel](#cskernel) - Core "language extension" APIs for client and
  server.
- [The UI Kernel](uikernel) - Core user interface primitives, types, templates,
  and styles.

<a id="microkernel" href="#"></a>
### TIBET MicroKernel (TMK)

The TIBET MicroKernel is a container-abstraction layer which hides JavaScript
container differences from your applications. Via the TMK your applications have
access to consistent environment and feature sniffing, option/argument parsing,
configuration/flag management, low-level logging and error-handling, low-level
event-handling, high-performance resource loading and other core services.

A layered look at the TMK's components is provided below:

    + --------------- +   - simple console object API normalization. See
    |     Console     |   http://github.com/cowboy/javascript-debug. This
    + --------------- +   provides baseline logging output hooks.

    + --------------- +   Consistent stacktrace capture logic. See
    |     Stacker     |   - http://github.com/eriwen/javascript-stacktrace
    + --------------- +

    + --------------- +   The sniffer determines content for TP.env.
    |     Sniffer     |   - js engine, device, operating system. This is
    + --------------- +   implemented as TP.sys.hasFeature and friends.

    + --------------- +   Common device/env capabilities/primitives.
    |    Primitives   |   - Primitives depend on sniffed capabilities.
    + --------------- +   Implemented via TP.addPrimitive() etc.

    + --------------- +   API extensions to the "Big 8" JavaScript
    |     CoreAPI     |   types, particularly array, hash, and string.
    + --------------- +   - See backbone.js, underscore.js, et. al.

    + --------------- +   The arglist determines content for TP.argv.
    |     Arglist     |   - parses command line args or url text. See
    + --------------- +   http://github.com/substack/node-optimist.

    + --------------- +   Base IO for reading config based on TP.argv.
    |     CoreIO      |   - file, http(s), socket, localdb, cookie are
    + --------------- +   possible sources.

    + --------------- +   XML capabilities, including SAX parsing.
    |     XML API     |   Foundational for Shell and config options.
    + --------------- +   - See jsdom et. al.

    + --------------- +   Manages app configuration flags/switches.
    |     Config      |   - set/getcfg and defaults for known values
    + --------------- +   - env/arg settings (dev, test, prod, etc).

    + --------------- +   Colorized, customizable log infrastructure.
    |     Logger      |   - See Mocha's options for a nice variety.
    + --------------- +   - logging made "sexy", based on config data.

    + --------------- +   Low-level event hooks/signaling and promises.
    |    CoreEvents   |   Potentially superceded in TCK, try to avoid that.
    + --------------- +   - see https://github.com/kriszyp/node-promise.git

    + --------------- +   IO routines to round out IO isolation layer.
    |     MoreIO      |   - Additional IO primitives for shell.
    + --------------- +   - See ncurses etc. for possible cmdline.

    + --------------- +   Module/bundle import functionality. Must
    |     Loader      |   use TIBET manifest, but be close/compatible with
    + --------------- +   AMD spec, YUI.Loader, require.js, LabJS, et. al.

Note that although these are shown as separate components, like all TIBET Kernel
code, the TMK is always deployed as a single minified, compressed block of code
which is optimized for the target "locale" as TIBET understands it.

<a id="cskernel" href="#"></a>
### The TIBET CS-Kernel (TCK)

The TIBET CS (Client/Server) Kernel or TCK is a common kernel layer which builds
upon the TMK's low-level services.

The CS Kernel's primary role is to provide language extensions, particularly
those which support building applications of significant size using JavaScript. 

Our experience tells us JavaScript has weaknesses with respect to large
application development, weaknesses which fall into a few areas: 

- Inadequate support for object-oriented programming paradigms. 
- Inconsistent support for event-driven programming paradigms.
- All-or-nothing model for error handling (many devs choose "nothing").
- Missing core types for URL and other web concepts/constructs.

RE: OO, while it's true that JavaScript's functional programming support is
extremely powerful, a common failing of many frameworks is they encourage
programming in a way that can quickly lead to "callback hell". These approaches
don't scale well in large application contexts since they dramatically impact
both maintenance and testability.

RE: event-driven programming, the server-side Node.js container is event-driven,
and UI-specific interfaces in the client are event-driven, but the two are
incomplete, inconsistent, and isolated with respect to each other. TIBET's event
subsystem unifies event handling as well as exception handling under a single
API that can function effectively on either side of the wire.

RE: error handling, JavaScript's try/catch support doesn't lend itself to
consistent use or to recoverable error processing. The asynchronous nature of
node.js and related callback-centric frameworks make handling errors effectively
even more of a challenge so many developers avoid it altogether. Large
applications can't afford to treat error handling as an afterthought.

RE: missing types, where is JavaScript's URL type? Hash type? Or types to
encapsulate HTTP requests or responses? Without these types it's easy to work at
too low a level for real productivity or maintainability. We consider these
types critical in keeping the conceptual programming model close to the core
conceptual model of the web.

TIBET addresses these oversights with layered components within the CS kernel:

    + --------------- +   TIBET's powerful OO foundation, including a true
    |  MetaObject/OO  |   metaobject layer, true type inheritance, mixins,
    + --------------- +   and exceptional reflection support.

    + --------------- +   A unified event-handling framework and a core set
    | Signaling/Event |   of types related to signaling in all forms. Builds
    + --------------- +   constructively on CoreEvent support in the TMK.

    + --------------- +   Recoverable error/exception handling framework.
    | Exception/Error |   A signal-based exception subsystem which avoids
    + --------------- +   pure try/catch and unifies with TMK logging.

    + --------------- +   Expanded collection and data structure support
    | Data Structures |   including state-change signaling and more.
    + --------------- +   

    + --------------- +   Unified support for running both synchronous and 
    |   Job Control   |   asynchronous "jobs" which might include using 
    + --------------- +   worker threads, timeouts, intervals, etc.

    + --------------- +   Event-centric state machine support, which allows
    |  State Machine  |   any object in TIBET to produce or consume state
    + --------------- +   events as part of its operation.

    + --------------- +   URL, DOCTYPE, MIME, Node, and other web types
    |  Web/WWW Types  |   and related primitives. This layer lets you work
    + --------------- +   with the core objects of the web.

    + --------------- +   Service/Request/Response management and core types.
    | Workflow Types  |   This layer unifies how TIBET interacts with services
    + --------------- +   regardless of sync/async concerns.

    + --------------- +   Localization and internationalization APIs.
    |  Localize/i18n  |   Includes language and device abstractions such
    + --------------- +   as keyboard maps etc.

    + --------------- +   Simple routines to normalize I/O specific to basic
    |   Terminal I/O  |   terminal or command line use. This allows all code
    + --------------- +   to rely on alert, confirm, prompt, etc. 

<a id="uikernel" href="#"></a>
### The TIBET UI Kernel (TUK)

The TIBET UI Kernel (TUK) is code which is only appropriate for delivery to
devices with a standard web user interface layer. As such, the UI kernel adds
support for working with CSS, UI events, and other technologies which are not
useful or appropriate in a server context.

As with the other kernel layers, the UI Kernel is composed of several individual
elements, each of which is focused on unifying how you interact with the user.

    + --------------- +   Common mouse, keyboard, touchpad, and other device 
    |    Device API   |   event interfaces.
    + --------------- +

    + --------------- +   Routines and classes for handing CSS files as well
    |     CSS API     |   as runtime CSS manipulation and reflection. Note that
    + --------------- +   templated CSS such as LESS can also be server-based.

    + --------------- +   DOM support, specifically UI-hosted DOM operations. 
    |    DHTML API    |   This differs from XML support where the document
    + --------------- +   is not in a UI window.

    + --------------- +   SVG and Canvas interfaces. Built on a foundation of
    |   Graphics API  |   d3.js and extended as needed to handle Canvas apis,
    + --------------- +   gradients, shadows, and CSS3-driven visual effects.
 
    + --------------- +   Unified API for processing XML via XSLT. Note that 
    |     XSLT API    |   this is currently in the UI kernel largely due to 
    + --------------- +   lack of support on the server. Could be CS Kernel.

Note that a minimal set of UI-related features which can be normalized between a
browser and a terminal are supported in the CS Kernel. This allows simple calls
such as alert, confirm, and prompt to function in all contexts.

# Summary

In reviewing the kernel, and the amount of work that appears to be involved in
providing this functionality, it's important to keep in mind that 90% or more of
what's described here exists in the current TIBET codebase. The 5.0 "modular
kernel" is first and foremost a reorganization and refinement of existing code. 

