The TIBET Server is a Node.js-based server whose goal is to provide full-stack
capability to TIBET developers.

While it's not required that you run a TIBET Server with your
applications it does offer some nice benefits. Programming with TIBET
on both sides of the wire can be very productive.

# Server Components

From a component perspective, the TIBET Server loads the TIBET
MicroKernel, the TIBET Client/Server Kernel, and the TIBET Shell. These
three components provide the Server with all the core functionality it
requires. A set of baseline command tags suitable for execution on the
server are also loaded.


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

The Server leverages the [TIBET Event Grid](wiki/The-TIBET-Grid)
(TEG), which is an integral part of the Client/Server Kernel, to manage
all event and request processing. As such, a vanilla TIBET Server is a
very simple engine.

To get real work done, you load one or more event handlers into the Server,
otherwise it will quietly run but won't actually process requests.

As an example, to support the [TIBET
IDE](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)) there are custom
handlers for URLs accessed by the IDE which must be loaded into a TIBET Server.
Those handler modules are described in the IDE documentation. 

# Additional Features

Additional documentation for the TIBET Server is currently under
development.
