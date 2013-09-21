The TIBET Server is a Node.js-based server whose goal is to provide full-stack
capability to TIBET developers.

It's not required that you run a TIBET Server with your applications but
it does offer some nice benefits. Programming with TIBET on both sides
of the wire can be very productive.

### Server Components

The TIBET Server loads the TIBET MicroKernel, the TIBET Client/Server
Kernel, and the TIBET Shell. These three components provide the Server
with all the core functionality it requires. A set of baseline command
tags suitable for execution on the server are also loaded.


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
                         ||
    + --------------------------------------- +
    |                 Node.js                 |
    + --------------------------------------- +

# Server Operation

The Server leverages [The Grid](The-TIBET-Grid), which is an integral
part of the Client/Server Kernel, to manage all event and request
processing. As such, a vanilla TIBET Server is a very simple engine.

As described in The Grid document, inbound requests to the server are
converted into resource requests. The specific event names for the
requests are derived via convention by parsing the URI. Once an event
name has been determined the system uses standard event-handler lookup
logic to locate the handler or handlers for the request.

To get real work done, you load one or more types containing event
handlers into the Server, otherwise it will quietly run but won't
actually produce output since no handlers will be found for your inbound
resource requests.

# Alternative Servers

With TIBET you can use any REST-capable server you desire -- or no
server. TIBET is entirely server-agnostic.

### TIBET 

Create a full-stack client/server TIBET application using:

    tibet clone tibet {path}

This command will clone a TIBET client/server template you can run from
within your newly created application {path} via: 

    cd {path}
    npm start

    open http://127.0.0.1:3000/index.html

### Node.js + Connect

To use a generic Node.js server based on Connect use:

    tibet clone connect {path}

This command will create a simple node.js application based on Connect
to get
you started. You can run your new application using:

    cd {path}
    npm start

    open http://127.0.0.1:3000/index.html

### Ruby-On-Rails 

TIBET also includes a Rails 3.x REST-driven application template. To use
this
option invoke:

    tibet clone rails3 {path}

Run your new application using:

    cd {path}
    ./script/server

    open http://127.0.0.1:3000/index.html

### CouchDB 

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

### Apache et. al.

In virtually all other cases you can simply link TIBET into the proper
directory for your server and add a reference to `tibet.js` to your
index.html. When you open your index.html file TIBET will attempt to
boot using the URL it was loaded from to find application resources.

Link TIBET into your server's directory tree using:

    tibet link {path}

### Zero Server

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

##### File-based Security 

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

##### Http-based Bootstrap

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

