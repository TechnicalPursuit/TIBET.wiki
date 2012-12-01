# Overview

The concept of a "minimum viable product" is key to our strategy for TIBET 5.0. 

Historically TIBET was developed with a long development cycle typical of
old-school framework development. We felt this was necessary to avoid having a
lot of churn in the framework APIs that you would use as developers. Still, this
approach meant that TIBET releases were often years apart, and that TIBET
has remained invisible for the majority of today's JavaScript developers.

With TIBET 5.0 we've adjusted our approach to a more agile model where the
framework components will ship in a far more iterative fashion. The first step
in that process is the completion and shipment of an MVP version of TIBET 5.0.

While we've adopted a far more agile process for TIBET 5.0, our long-standing
concern that we keep the APIs as stable as possible remains. As a result our MVP
is a subset of a well-defined goal state, a goal state which defines how we
envision the final TIBET framework, tooling, and tag ecosystem taking shape.

# The Goal State

In simple ASCII-art form, our goal state looks something like the following:
<pre>

   + ------------------------------------------------- +    + - - - - - - - - +
   |         Immersive Development Environment         | == |  Tag Store(tm)  |
   + ------------------------------------------------- +    + - - - - - - - - +
                 ||                      ||                         ^^
                 ||                      ||                         ||
   + ------------------------------------------------- +            ||
   |                 The TIBET Client                  |            ||
   |                                                   |            ||
   |    + --------------------------------------- +    |            ||
   |    |             Client Tag Set              |    |            ||
   |    + --------------- + --- + --------------- +    |            ||
   |    |   TIBET Shell   |=====|    UI Kernel    |    |            ||
   |    + --------------- + --- + --------------- +    |            ||
   |    |        ||     \\|=====|   C/S Kernel    |    |            ||
   |    +-----------------------------------------+    |            ||
   |    |               MicroKernel               |    |            ||
   |    +-----------------------------------------+    |            ||
   |    |              Browser "JSVM"             |    |            ||
   |    + --------------------------------------- +    |            ||
   |                                                   |            ||
   + ------------------------------------------------- +            ||
                 ||                      ||             \\          ||
                 ||                      ||              \\         ||
                 ||                      ||               \\        vv
   + - - - - - - - - - - - - - - - - - - - - - - - - - +    + - - - - - - - - +
   |                   HTTP / WebDAV                   | == |    TIBET CLI    | 
   + - - - - - - - - - - - - - - - - - - - - - - - - - +    + - - - - - - - - +
                 ||                      ||               //        ^^
                 ||                      ||              //         ||
                 ||                      ||             //          vv
   + ------------------------------------------------- +    + - - - - - - - - +
   |                 The TIBET Server                  |    | Persistent Data |
   |                                                   |    |                 |
   |    + --------------------------------------- +    |    |                 |
   |    |             Server Tag Set              |    |    |                 |
   |    + --------------- + --- + --------------- +    |    |     CouchDB     |
   |    |   TIBET Shell   |=====|    C/S Kernel   |    |    |     MongoDB     |
   |    + --------------- + --- + --------------- +    |    |    Cassandra    |
   |    |               MicroKernel               |    | == |      Redis      |
   |    + --------------------------------------- +    |    |      MySQL      |
   |    |                 hook.io                 |    |    |      AWS+       |
   |    + --------------------------------------- +    |    |                 |
   |    |                 node.js                 |    |    |                 |
   |    + --------------------------------------- +    |    |                 |
   |                                                   |    |                 |
   + ------------------------------------------------- +    + - - - - - - - - +


</pre>

The MVP mirrors this overall structure, but in a fashion which allows us to
iterate with a minimum of API churn.

### The MVP State

On casual inspection our MVP diagram (not shown) looks identical. That's
necessary to ensure all the key components are represented in the architecture
and properly coupled. At the same time, several of the block internals in the
MVP version are significantly simplified versions of their final goal-state
counterparts.

# Wiki/Content Editor vs. Immersive Development Environment

The Wiki/Content Editor (WCE) is the minimum Immersive Development Environment.

At its core, the WCE is still an interactive environment, one in which you edit
content directly and see the changes mirrored in your application immediately.
The key simplification is that the WCE has no requirements to interact with
custom tags. This simplification means logic dealing with nested tag structures
is not found in the WCE.

While the WCE may not have to work with custom tags, it still has to process
standard HTML5 tags and their related requirements. This forces the key elements
of the IDE to exist, even within the WCE.

### Page Management

Since both wikis and applications can be composed of multiple pages the WCE
implements the baseline features needed to view, arrange, edit, and link pages.

The distinguishing feature of all of TIBET's page-management features is that
they operate while the application is running and they focus on managing
multiple pages and their relationships, not a single page in a vaccuum.

While not strictly a zooming user interface (ZUI) there are strong ZUI-like
aspects to both the WCE and IDE page management subsystems. In both tools you
can view multiple pages simultaneously and move components or link between
components across pages. As a simplification, the WCE does not display visual
connections between links or other page components.

### Change Set Management

Since page content is edited client-side and must be saved to the server the
WCE includes change set management features. Edits to pages create change
log entries which are applied locally and which can be then be rolled back,
committed to local storage, or pushed to the remote server in a fashion
reminiscent of Git.

TIBET's concept of change sets is taken from Smalltalk where there's an image
and a change set which is then applied to that image as a form of transaction
log playback to bring the environment current with the latest changes.
JavaScript, with its dynamic, open nature, is particularly well-suited to an
image/change-set approach to development and TIBET takes advantage of this fact.

For the MVP we manage change log entries at the file level, which allows us
to avoid the overhead of handling merging "slices" into a larger file.

### Element Navigation

As mentioned earlier, the WCE does not support nested element management. This
simplification means the various tools for navigating elements provide only what
is necessary to work with native HTML5 elements and their assets.

### Source Code Navigation

The WCE does not support a reflection-driven model for source code navigation.
The key thing to remember is that the WCE is _not_ an application IDE, it is
intended purely for page editing, changing the content of an HTML page. All
features specific to navigating to related source code files relies on some
aspect of TIBET's reflection system and is reserved for the IDE.

# The TIBET Tag Store(tm)

The WCE has no interface to the TIBET Tag Store(tm) since it does not make use
of, nor support, custom tags. However, the UI includes deactivated Tag Store
controls to ensure the layout of the IDE does not change dramatically.

# The TIBET Command Line (CLI)

The TIBET CLI user interface is a simple prompt and response model in the MVP.
While there are significantly more powerful display modes available in the
future the MVP requirement is for a simple TIBET "REPL" only. 

# MVP Client Tags vs. Client Tag Set

The MVP's client-side tag set is the subset of tags needed to create the WCE and
CLI. With a few exceptions this means the MVP includes only those tags which are
simple sugars for existing HTML and SVG (the namespaces found in XHTML5) tags.

The requirements inherent in supporting list, tree, and tabular data structures
remain, but their implementations are simple HTML5 wrappers coupled with looping
and logic tags sufficient to support the core (80%) features found in templating
engines such as Handlebars.

# MVP Server Tags vs. Server Tag Set

On the server side the MVP tag set is limited to those tags specific to driving
the loader, shell, and CLI.

### Loader Tags

Loader tags take a couple of forms, forms which have been in TIBET since its
inception in 1999, namely loader metadata and loader actions.

##### Loader Metadata

First are the "metadata" tags, tags whose primary purpose is to define the
location and dependencies of various assets.

A special case of metadata tags are those used to define asset configurations
historically referred to as "localization" in TIBET terms.

In the past TIBET has viewed localization as the intersection of operating
system, browser, user language, keyboard, and other settings all of which define
the target environment an application will run in. The combination of these
values leads to a specific kernel configuration for the target user, aka a
"smart kernel" tuned for that target environment.

##### Loader Actions

Second are the action tags which direct actual loader operations. These tags
tell TIBET to perform specific actions during loading such as logging,
debugging, adjusting configuration settings, etc.

### Shell Tags

Shell tags, at least for the MVP, are focused on those tags necessary to support
the core shell "language" and its related constructs. This includes tags for
branching and looping which are potentially used by both the client and server.
Additional tags in this core set add support for logging, debugging, and tuning.

### Command Line Tags

The TIBET command line is a TIBET application and as such leverages tags. The
MVP includes the subset of tags necessary to run a minimal UI for the TIBET CLI.

# The TIBET Shell

The TIBET Shell (TSH) itself, while largely intact, is limited in the MVP
release. In particular some of the more advanced substitution and history
replacement operations are not supported in the MVP shell. Additionally, some
aspects of looping, branching, and error handling are not present in the first
MVP shell releases.

In all cases of limited functionality the _parser_ implementation is complete to
ensure that the syntax of the final shell does not have to change.

# The Kernel(s)

Each of the various kernel layers in the MVP is a reduced subset of its
full-release kernel counterpart.

The features found in the MVP kernel(s) are limited to those necessary to create
functional versions of each the block components. In other words, the server has
to run. The client has to run. There has to be a persistence layer that works in
both client and server. There has to be a working CLI application for both
client and server. There has to be a viable WCE. 

The kernel(s) have to support the previously mentioned applications/modules, but
are not required to implement anything beyond what is directly required for
these applications/modules to pass their minimal functional test suites.

# Persistence

A key goal for TIBET is to support a clean client/server data synchronization
model so that data can be managed on the server, in the client, or across the
wire with equal ease.

The MVP release focuses on a simple "ORM" model of storage, meaning that a
common API for load(), save(), and serialize/deserialize is supported.

Note that the MVP will not support advanced data sync. It merely makes it
possible to save data either locally or remotely via a common API.

### Local storage

The MVP supports all HTML5-compatible local storage APIs. These APIs allow
objects to be loaded and saved to local storage in a lossless fashion.

### Remote storage

In the MVP the only non-local persistence models supported are CouchDB and
Amazon SimpleDB. These two persistent stores offer a simple backend for the
WCE to use for storage that is compatible with local storage models.

The MVP implementation for remote storage allows data which could have been
stored locally to be stored remotely, and vice versa.

# Hook.io

Hook.io is included in the initial MVP release to avoid having its inclusion at
a later time trigger unforseen API changes.

# Node.js

Node.js version 0.6 is the baseline version for TIBET 5.0 development. The MVP
is also tested on version 0.8 to ensure forward compatibility.

