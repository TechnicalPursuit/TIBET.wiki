TIBET applications all share a standard foundation -- the TIBET Kernel.

The kernel provides a set of APIs you can count on across all supported
environments; APIs focused on two primary goals: normalization of different
JavaScript container feature sets, and support for building applications which
can fully replace their traditional desktop counterparts.

The full scope of functionality in the kernel is too broad to document here.
Instead we focus on describing the basic structure and component layers of the
kernel and on a few key design/coding patterns.

For details on the full kernel APIs you can view runtime documentation in the
[TIBET IDE](The-TIBET-Immersive-Development-Environment-(IDE\)). Static
version-specific documentation is hosted at <http://www.technicalpursuit.com>.

### Kernel Modules

While we often refer to the kernel as if it were a single component it's
actually composed of three layered modules:

- [The MicroKernel](#microkernel) - Container-abstraction primitives and
  interfaces.
- [The CS Kernel](#cskernel) - Language extension APIs for large applications.
- [The UI Kernel](#uikernel) - UI primitives, types, templates, and styles. 

The MicroKernel is the only layer of the kernel which must be loaded for
all execution contexts and configurations.

<a id="configurations" href="#"></a>
### Kernel Configurations

The [TIBET CLI](The-TIBET-Command-Line-(CLI\)) uses only the MicroKernel.<br/>
The [TIBET Server](The-TIBET-Server) kernel leverages the MicroKernel
and CS Kernel modules.<br/>
The [TIBET Client](The-TIBET-Client) encompasses all three kernel
modules.

        TIBET CLI               TIBET Server              TIBET Client

                                                        + ------------- +
                                                        |   UI Kernel   |
                                                        + ------------- +
                                                                ||
                              + ------------- +         + ------------- +
                              |   CS Kernel   |         |   CS Kernel   |
                              + ------------- +         + ------------- +
                                      ||                        ||
    + ------------- +         + ------------- +         + ------------- +
    |  MicroKernel  |         |  MicroKernel  |         |  MicroKernel  |
    + ------------- +         + ------------- +         + ------------- +

The [TIBET Loader](The-TIBET-Loader), a key component of the
MicroKernel, is responsible for loading your application's specific
modules based on data you provide in your TIBET application manifest.

<a id="microkernel" href="#"></a>
# TIBET MicroKernel (TMK)

The TIBET MicroKernel or TMK is a container-abstraction layer, a virtual
machine of sorts, which hides JavaScript differences across client-side
and server-side JavaScript engines.

In addition to smoothing out the rough edges of various JavaScript
implementations the TMK also ensures that things like I/O, for which no
true standard exists, can be accessed using a consistent set of APIs.

Via the TMK your applications have access to low-level APIs for:

- application logging,
- error handling,
- I/O and data storage,
- runtime environment data,
- configuration management,
- argument/url parsing,
- JSON & XML parsing,
- unified event handling,
- dynamic code loading,
- other core services.

At the TMK level these APIs are primarily in the form of "primitives", a set of
functions which are collectively found on the `TP` namespace object. These
primitives follow a strict naming convention such that all primitives for
working on a document will be of the form TP.document*, all primitives for
working with an element are of the form TP.element*, and so on.

TIBET relies extensively on the primitives of the TMK, calling them rather than
their native counterparts. This layered approach means that by porting the
primitives we effectively port TIBET. This has allowed us to keep TIBET running
over a ten-plus year timespan across dozens of different browser environments
largely by porting nothing but the primitives from container to container.

### TMK Overlays

One thing to be aware of, particularly with respect to the TMK, is that
functionality in the TMK can be overwritten by subsequent layers of the
kernel. This is useful when a bootstrap-level function can be replaced
by a more powerful one as more kernel functionality becomes available.

Our desire to support overlays has some implications for how we structure
our code files. You can read more about that in the documentation on the [TIBET
Loader](The-TIBET-Loader).

### TMK Components

Bottom-up, the TMK's individual sub-components include:

    + --------------- +   Simple console object API normalization. See
    |     Console     |   http://github.com/cowboy/javascript-debug. This
    + --------------- +   provides baseline logging output hooks.

    + --------------- +   Consistent call-stack capture logic which is
    |     Stacker     |   output along with log messages as needed. See
    + --------------- +   http://github.com/eriwen/javascript-stacktrace

    + --------------- +   The sniffer sets the values found in TP.env
    |     Sniffer     |   such as js engine, device, OS, etc. This is
    + --------------- +   implemented as TP.sys.hasFeature and friends.

    + --------------- +   JS normalization layer. The lowest virtual
    |    Primitives   |   machine layer of TIBET. See modernizr et. al.
    + --------------- +   specifically with respect to non-UI patches.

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

In the component descriptions above where a reference to an existing project is
provided you can think of that project as inspiring the TMK version. A reference
here does not imply the TMK specifically embeds that module although that does
occasionally occur when the module is fully-compatible with TIBET.

### TMK Feature Cutoff

The "line in the sand" for whether a feature is part of the TMK or not is based
entirely on whether that feature is necessary for proper operation of the [TIBET
CLI](The-TIBET-Command-Line-(CLI\)).

From the previous discussion of [kernel configurations](#configurations) the TMK
is the only kernel layer used by the CLI.

That might make it sound like there's no a lot to the TMK, however since the CLI
makes use of both the [TIBET Loader](The-TIBET-Loader) and the [TIBET
Shell](The-TIBET-Shell) there's a lot of core functionality in the TMK layer.

Functionality which isn't necessary for the CLI (and by inclusion the Loader or
Shell) is found in the CS Kernel rather than the MicroKernel.

<a id="cskernel" href="#"></a>
# The TIBET CS Kernel (TCK)

The TIBET Client/Server (CS) Kernel provides language extensions to both
client and server-side JavaScript containers. The primary focus of these 
extensions is the construction of large-scale applications in JavaScript.

Our experience tells us JavaScript has several weaknesses with respect
to large application development, in particular: 

- Inadequate support for object-oriented programming paradigms. 
- Inconsistent support for event-driven programming paradigms.
- All-or-nothing model for error handling with little async support.
- Missing types for URL and other core web concepts/constructs.
- Missing support for higher-level abstractions and augmentation.

If you'd like understand why we feel these are limitations read [The Zen
Of TIBET](http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) which
provides a good overview of our design goals, beliefs, and priorities.

Where the majority of functionality in the TMK is function-centric the
majority of the functionality in the TCK is object-centric. These are
largely organizational distinctions given that sooner or later it's all
just functions doing the work. Still, the TMK's feature set is found in
dozens of primitives across a narrow set of namespace objects while the
TCK's feature set is found on dozens of highly factored Types.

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
    + --------------- +   Native type additions are also included here.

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

Both the [TIBET Client](The-TIBET-Client) and [TIBET Server](The-TIBET-Server)
rely on the foundation provided by the TCK.

### TCK User I/O

With respect to I/O and user interface features a small set of UI-related
features which can be normalized between a browser and a terminal are supported
in the CS Kernel.

Allowing simple calls such as alert, confirm, and prompt to function in
all contexts makes it easier to interact with users regardless of
whether they're on the server or in the client. Just note that the UI
will vary by context. There's no dialog panel in the server UI, simply a
command-line prompt, but the user can still provide input.

<a id="uikernel" href="#"></a>
# The TIBET UI Kernel (TUK)

The TIBET UI Kernel (TUK) contains code which is only appropriate for
delivery to devices with a standard web UI layer (aka containers which 
include a native Window object). As such, the UI kernel adds support for
working with CSS, UI events, and other technologies which are not useful
or appropriate in a typical server context.

Note that there's a distinction here that's important. TIBET does NOT
use the UI kernel in cases where a Window object has been stubbed
into place (via shims etc. in a Node.js container for example). There
must be a visual representation of a Window for TIBET to load the UI
kernel successfully.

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

### Where Are The Widgets?

It's important to point out that the UI Kernel does NOT include widgets.

In TIBET all widgets are tags. As a result, widgets in TIBET are found
in the [TIBET Tag Library](The-TIBET-Tag-Library). If you're interested
in learning more about widgets and tag functionality review the tag
library documentation and the discussion of the [Tag
Store&trade;](The-TIBET-Tag-Store).

# What's Left?

It might seem at this point that there could hardly be anything else you'd ever
need to load but the kernel represents only about half of the TIBET codebase. 

What's in the other half? Namespaces of tags and helpers. TIBET's [Tag Library](The-TIBET-Tag-Library).

For example, TIBET includes a tag set and supporting types for processing
XMLSchema. There are tags and types for all of XMPP. Additional tags and types
exist for XML Events and a few other XML-related feature sets.

All of TIBET's tools are built using TIBET and make up another portion of the
total codebase. Most come in the form of tags and their helper types.

This "kernel + tags" arrangement is at the heart of how TIBET is structured.
Everybody loads the kernel, then loads whatever unique subset of tags and
types is appropriate to their application requirements.

