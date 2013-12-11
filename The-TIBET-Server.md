There are a lot of moving parts in a typical web application these days. With
the advent of Node.js it's finally possible to reduce some of that complexity by
using a common technology on both the client and server.

The optional TIBET Server provides you with the ability to run TIBET on both
sides of the wire, giving you a consistent development model and a single vendor
responsible for ensuring your application foundation is stable.

### Server Goals

The goals of the TIBET Server include:

- Providing a consistent programming model for both client and server,
- Ensuring the TIBET IDE and other client-side tools have REST support, and
- Supporting XMPP-based signal distribution between TIBET [Grid](The-TIBET-Grid)
  nodes.

Note that so-called "mobile code", code which can migrate without change from
client to server, is not a goal. While well-factored TIBET code may be able
to migrate between client to server we don't consider that a requirement.

### Server Components

The TIBET Server is a Node.js-based server layered above the Connect.js
platform. The Connect platform provides common HTTP server functionality
including support for authentication, content processing, error handling,
etc.

On startup the TIBET Server loads the
[MicroKernel](The-TIBET-Kernel#wiki-microkernel), the [Client/Server
Kernel](The-TIBET-Kernel#wiki-cskernel), and the [TIBET Shell](The-TIBET-Shell).
These three components provide the Server with all the core functionality it
requires.

```
TODO: Figure 1 - Server Components (Remove ASCII Art)
```

    + --------------- +     + --------------- +
    |   TIBET Shell   |=====|    C/S Kernel   |
    + --------------- +     + --------------- +
             ||                      ||
    + --------------------------------------- +
    |               MicroKernel               |
    + --------------------------------------- +
                         ||
    + --------------------------------------- +
    |               Connect.js                |
    + --------------------------------------- +
                         ||
    + --------------------------------------- +
    |                 Node.js                 |
    + --------------------------------------- +

### Server Operation

The TIBET Server is actually a very simple engine.

Like the TIBET Client, the Server relies on the TIBET [Grid](The-TIBET-Grid) and
its [Signaling](TIBET-Signaling) and [Routing](TIBET-Routing) behavior to manage
requests. If you haven't read those documents you should. The Server
doesn't add anything new, it simply provides an execution context for
the functionality described there, particularly with respect to Routing.

Inbound requests to the Server are converted into resource requests by the
server-side Event Tap. The resulting requests are then forwarded to the Server's
Event Hub for processing, just as similar requests are handled in the Client.

```
TODO: Figure 2 - Diagram Of Request Handling Flow
```

The specific event names for requests are derived via convention by parsing the
URI. Once an event name has been determined the system uses standard
event-handler lookup logic to locate the handler or handlers for the request.
The "routing algorithm" behind all this is described in detail in the
[Routing](TIBET-Routing) document.

For context let's see how
`http://example.com/books/17/authors/11/lname` will route.

The responder chain computation based on scheme://host:port/path results
in:

```
Lname[Controller] ->
Authors[Controller] ->
Books[Controller] ->
FooExampleCom ->
ExampleCom
```

On this list of potential responders TIBET will search for handlers
matching:

```
onRetrieveAuthId
onRetrieveBookId
onRetrieveSlot
onRetrieve
```

Combining our responder chain and handler list information we can
consider where to put the logic to respond to this URL request.

In the end the most logical handler is likely to be:

```
AuthorsController.addHandler('onRetrieveSlot', function(s) {
  var id = s.getParameter('authId');
  var slot = s.getParameter('slot');
  var data = this.getInstanceById(id).get(slot);

  return this.render(data);
});
```

If we create that handler and ensure it's loaded via the [TIBET
Loader](The-TIBET-Loader) our server can handle requests to our URL.

As you might imagine, if you don't load any types into the Server the only event
handlers will be those which are loaded by default, and they don't do much. That
means a vanilla TIBET Server will start but won't start providing real value
until you develop the types and handlers which support your application
requirements.

# Server Development

Developing code for the TIBET Server is, in a very real sense, identical to
building code for the TIBET Client. That's the whole point really. In both
environments your programming efforts focus on building out a set of types and
handlers which support the "routes" implied by the URLs your users will be
accessing.

The Routing documentation has a lot of coverage of how URLs are converted into
URLRequests. Those requests are then handled by the standard TIBET Signaling
infrastructure which matches requests to handlers.

### Hello World, Server-Side

As a simple example let's imagine we want to develop a Hello World
application which runs on the TIBET Server.

For our simple example we'll assume the URL will be
`http://127.0.0.1:3000/hello`.

If we consider how URLs convert into requests, and how TIBET signaling will look
for a matching handler, we have a couple of options. 

First, we could implement a handler on the Application type, since that type is
always in the responder chain:

```
Application.addHandler('onRetrieveHello', function(req) {
    request.setResponse('hello world!'); 
    request.complete();
});
```

That's an easy solution that's quick to implement. Unfortunately it's
not very reusable. We can fix that.

A more reusable approach is to create a Hello controller type and make
that a delegate which handles the request:

```
URLController.addSubtype('HelloController');

HelloController.addHandler('onRetrieve', function(req) {
    request.setResponse('hello world!'); 
    request.complete();
});
```

Since we've subtyped URLController we've ensured that our controller will be
in the responder chain. TIBET's standard process will convert our inbound URL
and follow the routing algorithm.

Since 'hello' is in the path TIBET will be looking for a HelloController or
Hello type to handle th request. The verb will be 'GET' which translates into a
Retrieve operation. The result is a match on the HelloController's onRetrieve
handler.

### Summary

While this is a simple example it demonstrates pretty much everything you need
to know to get started developing for the TIBET Server. The thing to remember is
that you've got all of TIBET at your disposal.

Routing and Signaling work on the Server _identically_ to how they function in
the Client. They're both standard 'nodes' in the TIBET Grid. The result
is that your TIBET Server code is simply TIBET code built to handle
inbound routes.

The key difference between Server and Client is that the Server does not load
the [UI Kernel](The-TIBET-Kernel#wiki-uikernel). The CS Kernel loads on both
Client and Server however the implementation of various external I/O routines
differs. That's about it.

# Server Administration

Starting, stopping, and otherwise administering the server is done via the
[TIBET Command Line](The-TIBET-Command-Line-(CLI\)).

### Starting The Server

To start the Server use `tibet server start`:

```
tibet server start [--port {portnum}] [parameter=value] [...]
```

You can provide optional startup parameters simply by naming them and providing
a value as in:

```
tibet server start log.level=INFO
```

In the example here we've started the Server and set the logging level to INFO
(which is a _lot_ of data). 

### Stopping The Server

To stop a running TIBET Server use `tibet server stop`:

```
tibet server stop
```

Under normal circumstances the stop command will stop accepting new requests but
will complete processing any requests which are already active. You can force an
immediate shutdown using the `--now` flag:

```
tibet server stop --now
```

### Restarting The Server

You can restart the server, reloading all its components, by using
`tibet server restart`:

```
tibet server restart
```

As with the `stop` command, a `--now` option causes an immediate
restart, otherwise inbound requests are rejected and any active requests
are completed before the restart occurs.


### Displaying Server Parameters

You can display the current Server's parameter set using `tibet server getcfg`:

```
tibet server getcfg [parameter]
```

If you omit the parameter the command will display all configuration parameters.

### Changing Server Parameters

You can alter a runtime configuration parameter using `tibet server setcfg`:

```
tibet server setcfg {parameter} {value}
```

If the parameter is successfully updated you'll see the new value reflected back
to you. If there's a problem setting the parameter an appropriate error message
is printed.

### Viewing Server Modules

The modules the Server has loaded can be displayed using `tibet server modules`:

```
tibet server modules [pattern]
```

If you add an optional regular expression pattern you'll only see modules which
match the pattern.

### Loading Server Modules

The TIBET Server is hot load/reload capable. That means you can load or reload a
module at any time during Server operation. You load modules using the `tibet
server load` command:

```
tibet server load {module}
```

Modules will display their standard loading output as they load and the data is
also written to the Server log.

### Disabling Server Modules

You can disable a currently loaded module using the `tibet server disable`
command:

```
tibet server disable {module}
```

The module remains loaded but will no longer contribute to processing requests.

### Viewing Server Logs

All activity in the Server is logged based on TIBET's standard logging-related
configuration parameters. You can view the log using the `tibet show log`
command:

```
tibet server log [--tail]
```

If you use the `--tail` option the log will continue to display in real time.

### Viewing A Client Log

If you know the JID (JabberID) of a specific TIBET Client endpoint that you want
to observe you can view a filtered log using: 

```
tibet server log --jid {jid}
```

Only logging specific to that JID will be displayed. This can be very useful to
help you debug a specific Client.

### Viewing Server Help

You can view a list of available Server commands via `tibet server help`:

```
tibet server help [command]
```

Providing an optional command name will dump usage information for that command.

