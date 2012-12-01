# Overview

The TIBET Server is a Node.js-based server whose goal is to provide full-stack
capability to TIBET developers. While it's not required that you run a TIBET
Server when using the [TIBET Client](wiki/The-TIBET-Client) it does provide some
nice benefits. Programming with TIBET on both sides of the wire can be very
productive :).

The core Server is built on top of hook.io, a Node.js-based event hub which
allows you to add new server nodes quickly without having to restart the core
Server. This foundation, which is inherently event-based, is what allows the
[TIBET Event Grid (TEG)](wiki/The-TIBET-Grid) to span multiple Server nodes.

From a component perspective, the TIBET Server loads the TIBET MicroKernel, the
TIBET Client/Server Kernel, and the TIBET Shell. These three components provide
the Server with all the core functionality it requires.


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
    |                 hook.io                 |
    + --------------------------------------- +
                         ||
    + --------------------------------------- +
    |                 node.js                 |
    + --------------------------------------- +

The Server leverages the TEG, which is an integral part of the Client/Server
Kernel, to manage all event and request processing. As such, a vanilla TIBET
Server is a very simple engine.

To get "real work" done, you load one or more event handlers into the Server,
otherwise it will quietly run but won't produce much useful output :).

As an example, to support the [TIBET
IDE](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)) there are custom
handlers for URLs accessed by the IDE which must be loaded into a TIBET Server.
Those handler modules are described with the IDE documentation. 

## TIBET CouchApps

As a fully-decoupled module, TIBET Client code can run with or without the TIBET
Server. An interesting alternative is running TIBET Client code as part of a
CouchDB application or "CouchApp", where the entire framework and application
are vended directly from the CouchDB database.


