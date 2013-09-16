The TIBET Command Line (CLI) provides a user interface and execution context for
a [TIBET Shell](wiki/The-TIBET-Shell) instance. As a result, the CLI can run on
both the client and server, albeit with slightly different UI specifics and
command sets.

In both environments the CLI's user interface centers on a prompt where you
can enter a command and see the results of its output. The simplicity of this 
interface can be a bit deceiving though, particularly in the client where HTML
and SVG are used for rendering. In the client environment in particular the
output can include links or other interactive elements up to the point of
rendering "applications" as the result of your command input.


# Server-Side CLI

On the server the CLI is invoked through the `tibet` command. This command is a
simple Node.js script which creates a TSH instance and a simple UI and then
waits for your input.

As with all TSH processing, input to the CLI's TSH instance is mapped to tags
which are then executed. So the `tibet` script's command set is a tag set. 

<pre>
    + --------------------------------------- +
    |             Server Tag Set              |
    + --------------------------------------- +
             ||                      ||
    + --------------- +     + --------------- +
    |   TIBET Shell   |=====|    C/S Kernel   |
    + --------------- +     + --------------- +
             ||                      ||
    + --------------------------------------- +
    |               MicroKernel               |
    + --------------------------------------- +
</pre>

On the server side the CLI's command set is focused on three activities: 

- application development
- runtime administration
- interactive scripting


# Application Development

Application development refers to the various "development lifecycle" events all
applications require. This includes:

- application creation
- application extension
- application testing
- application packaging
- application deployment


# Application Creation/Extension

### New Server

If you want to create a new application which will use a new set of server-side
components you use the `tibet clone` command:

    tibet> clone {template} {target} {options}

Builds a new application or component named {target} by cloning a template
referenced by {template} and putting the newly cloned application in the
location specified by {target}.

You can clone any existing application (or any template of any scale for that
matter) using this command. 

The template and target specifiers are expected to be URIs, typically file://
uris or TIBET virtual uris. Absolute and relative path references also work.

Templates are stored in the TIBET platform's 'dna' directory.


Currently supported templates include:

* tibet - Uses the optional TIBET server.
* connect - Uses Node.js + 'connect'.
* rails3 - Uses a Rails 3.x server. (Requires Ruby/Rails to be installed.)
* couch - Uses CouchDB as the server. (Requires CouchDB to be installed.)
* zero - Uses a "Zero Server" configuration.


# Application Dependencies

	tibet> install {component}

Installs a TIBET component, typically a tag or namespace, in the appropriate
location(s). Use 'uninstall' to remove the component.


# Application Testing

    tibet> test {target}

Loads the {target} and invokes its test() method. TIBET's testing model differs
from most frameworks in that TIBET defaults to using reflection to find tests,
not directory or file scanning.

The {target} is expected to be a URI, typically a file:// uri, TIBET virtual
uri, or an object identity URN. 


# Freezing a TIBET version

All TIBET's clone operations create a link from the globally-installed
TIBET platform into your application directory. This is a good option
during development, but for production deployment, or to use a different
version of TIBET with different applications, you may want to 'freeze' a
version of TIBET in your application's directory.

    tibet> freeze [@version]

By default the freeze command will install the currently referenced
version of TIBET in the current application's directory structure.


# Application Packaging

    tibet> pack {target}

The pack command can package any target by leveraging methods on the target
object. Like much of TIBET, the pack command works with the targeted object's
Type to invoke methods specifically optimized for that target's assets.

Assets in this context usually means CSS, images, JS files etc. and this can
be at the scope of a tag, a namespace (tag set), or an application.

During minification/compilation assets can be inlined, concatenated, etc. to
to optimize performance. TIBET's manifest structure provides metadata sufficient
to do a properly optimized build.


# Application Deployment

    tibet> deploy {source} {target} 

Deploys an application or component to a target. As with other commands this
command expects the {source} and {target} to be URIs of one form or another.

In this case the target is resolved first, and then asked to process a deploy()
operation with the source as input. So a target which resolves to Heroku
might do a Heroku-specific deployment.


# Runtime Administration

Common commands for TIBET administration include:

- server start - start a new server root node.
- server stop - stop a running server node.
- server restart - restart a running node.
- server config - adjust server configuration
- server load - load a module into a node.
- server unload - unload a module from a node.

We won't go into detail here as the pattern should be clear by now. Each command
looks up a tag, in this case, the <tsh:server> tag, and uses the rest of
the command line to provide that tag with attribute/child content as parameters.
The specifics of what happens next are up to the tag's implementation of run().


# Interactive Scripting

Interactive scripting sounds like a special case, but in reality it's just more
of the same. The TSH instance driven by the 'tibet' command responds to all
input in the same fashion, by looking up tags and invoking their methods. To
support interactive scripting TIBET comes with standard tags that allow you to
have loops, if/then/else checks, and other logical constructs within your
tag-based (but heavily-sugared) input.


# Client-Side CLI

The CLI in the client doesn't operate any differently, it just has a few
different command options available to it since it's focused on browser
development. As a result commands for running interactive JavaScript, or
rendering interactive HTML snippets, are a larger part of the tag set.

    + --------------------------------------- +
    |             Client Tag Set              |
    + --------------------------------------- +
             ||                      ||
    + --------------- +     + --------------- +
    |   TIBET Shell   |=====|    C/S Kernel   |
    + --------------- +     + --------------- +
             ||                      ||
    + --------------------------------------- +
    |               MicroKernel               |
    + --------------------------------------- +

For a sense of the kinds of tags available to the CLI in both client and server
take a look at the [TIBET Tag Library](The-TIBET-Tag-Library) wiki page.

