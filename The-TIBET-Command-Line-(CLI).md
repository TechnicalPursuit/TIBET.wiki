The TIBET Command Line (CLI) provides a user interface and execution context for
a [TIBET Shell](The-TIBET-Shell) instance. The CLI runs on both the client and
server, albeit with slightly different UI and command specifics.

In both environments the CLI's user interface consists primarily of a prompt
where you can enter a command and see the results of its output. The simplicity
of this interface can be a bit deceiving though, particularly in the client
where HTML and SVG are used for rendering. 

# Server-Side CLI

The server-side CLI is a Node.js script which creates a TSH instance and simple
UI and then waits for your input. In this regard the TSH is TIBET's REPL. On the
server the CLI is invoked through the `tsh` or `tibet` commands. The `tsh`
command is a pure TSH CLI while the `tibet` command restricts TSH input to a
specific subset of commands.

As with all TSH processing, input to the CLI's TSH instance is mapped to tags
which are then executed. The tag set loaded on the server differs from that of
the client in that it has commands which are appropriate for the server only.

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

In the context of the CLI, "application development" refers to the various
development lifecycle events all applications require. This includes:

- application creation
- application extension
- application testing
- application packaging
- application deployment

### Application Creation

If you want to create a new application which will use a new set of server-side
components you use the `tibet clone` command:

    tibet> clone {template} {target} {options}

The clone command builds a new application named {target} by cloning a template
referenced by {template} and putting the newly cloned application code in the 
location specified by {target}.

You can clone any existing application (or any template of any scale for that
matter) using this command. 

The template and target specifiers are expected to be URIs, typically file://
uris or TIBET virtual uris. Absolute and relative path references also work.

Templates are stored in the TIBET platform's `dna` directory.

Currently supported templates include:

* tibet - Uses the optional TIBET server.
* connect - Uses Node.js + 'connect'.
* rails3 - Uses a Rails 3.x server. (Requires Ruby/Rails to be installed.)
* couch - Uses CouchDB as the server. (Requires CouchDB to be installed.)
* zero - Uses a "Zero Server" configuration.

##### TIBET 

Create a full-stack client/server TIBET application using:

    tibet clone tibet {path}

This command will clone a TIBET client/server template you can run from
within your newly created application {path} via: 

    cd {path}
    npm start

    open http://127.0.0.1:3000/index.html

##### Node.js + Connect

To use a generic Node.js server based on Connect use:

    tibet clone connect {path}

This command will create a simple node.js application based on Connect
to get
you started. You can run your new application using:

    cd {path}
    npm start

    open http://127.0.0.1:3000/index.html

##### Ruby-On-Rails 

TIBET also includes a Rails 3.x REST-driven application template. To use
this
option invoke:

    tibet clone rails3 {path}

Run your new application using:

    cd {path}
    ./script/server

    open http://127.0.0.1:3000/index.html

##### CouchDB 

TIBET can leverage CouchDB as a server, running your application as a
CouchApp.
To create an application of this form:

1. Make sure your CouchDB server is running,
2. Note the URL of your CouchDB server,
3. Install a new app into CouchDB via:<br/>
<pre>
    tibet clone couch {couch-url} {path}

    open {couch-url}/{path}
</pre>

##### Apache et. al.

In virtually all other cases you can simply link TIBET into the proper
directory for your server and add a reference to `tibet.js` to your
index.html. When you open your index.html file TIBET will attempt to
boot using the URL it was loaded from to find application resources.

Link TIBET into your server's directory tree using:

    tibet link {path}

##### Zero Server

TIBET's micro-kernel (tibet.js) supports launching applications directly
from
the file system without a server of any kind. To create a TIBET
application of
this form use:

    tibet clone zero {path}

TIBET will create a new directory containing a simple application whose
entry
point is the index.html file at the top of the directory tree. You can
open this
file from the command line or by navigating to it from a modern web
browser to
launch your application. (See File-based Security for additional
details).

    open index.html 

OR, in a browser:

    file://{path}/index.html

###### File-based Security 

NOTE that some browsers have security constraints which may interfere
with
launching from the file system. Depending on your deployment
requirements you
can choose to configure your browser to allow file-system launching,
install
your application as a browser extension, or use a temporary HTTP server
to
bootstrap your application into browser storage where it can then run
offline.

###### Http-based Bootstrap

If you're uncomfortable launching directly from the file system you can
still
build applications that are pure client, you just need to launch the
initial
index.html file from a web server, let TIBET load itself into your
browser once,
and from that point on you can run your application as if you're
offline.
TIBET is fully capable of running without communicating with a server to
launch.



### Application Extension

Throughout the design process you may find you want to install additional
components in an already-existing application. You can do this with npm when the
dependencies are appropriately managed in that fashion. You can alternatively
use the `install` command to ensure TIBET is aware of the new component(s). 

    tibet> install {component}

Installs a TIBET component, typically a tag or namespace, in the appropriate
location(s). Use `uninstall` to remove the component.

### Application Testing

TIBET includes a test harness which allows you to build and run tests of any
scale. To invoke the test machinery use the `test` command.

    tibet> test {target}

Loads the {target} and invokes its test() method. TIBET's testing model differs
from most frameworks in that TIBET defaults to using reflection to find tests,
not directory or file scanning.

The {target} is expected to be a URI, typically a file:// uri, TIBET virtual
uri, or an object identity URN. 

### Freezing a TIBET version

All TIBET's clone operations create a link from the globally-installed
TIBET platform into your application directory. This is a good option
during development, but for production deployment, or to use a different
version of TIBET with different applications, you may want to 'freeze' a
version of TIBET in your application's directory.

    tibet> freeze [@version]

By default the freeze command will install the currently referenced
version of TIBET in the current application's directory structure.

### Application Packaging

During minification/compilation assets can be inlined, concatenated, etc. to
to optimize performance. TIBET's manifest structure provides metadata sufficient
to do a properly optimized build. Use the `pack` command to produce an optimized
deployment package.

    tibet> pack {target}

The pack command can package any target by leveraging methods on the target
object. Like much of TIBET, the pack command works with the targeted object's
Type to invoke methods specifically optimized for that target's assets.

Assets in this context usually means CSS, images, JS files etc. and this can
be at the scope of a tag, a namespace (tag set), or an application.

### Application Deployment

Once you have an application ready to deploy you can use the `deploy` command
along with source and target specifiers to send your application package to the
desired deployment destination.

    tibet> deploy {source} {target} 

Deploys an application or component to a target. As with other commands this
command expects the {source} and {target} to be URIs of one form or another.

In this case the target is resolved first, and then asked to process a deploy()
operation with the source as input. So a target which resolves to Heroku
might do a Heroku-specific deployment sequence.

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
The specifics of what happens next are up to the tag type.

# Interactive Scripting

Interactive scripting sounds like a special case, but in reality it's just more
of the same. The TSH instance driven by the 'tibet' command responds to all
input in the same fashion, by looking up tags and invoking their methods. To
support interactive scripting TIBET comes with standard tags that allow you to
have loops, if/then/else checks, and other logical constructs within your
tag-based (but heavily-sugared) input. See [The Tags](The-TIBET-Tag-Library) for
more detail and a partial list of common tags.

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
take a look at the [TIBET Tag Library](The-TIBET-Tag-Library).

