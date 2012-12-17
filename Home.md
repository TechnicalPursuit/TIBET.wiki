# Overview

Welcome to the TIBET development wiki!

This wiki is used by the development team to help focus our development work
and, as such, forms a living document. Drop by often to stay up with the latest
changes!

If you're looking for documentation for specific versions of TIBET you should
visit <http://www.technicalpursuit.com>.


# The Elements Of TIBET

TIBET is organized around four key conceptual and functional elements:

- [The Kernel](wiki/The-TIBET-Kernel) - A common API foundation across client
  and server.
- [The Grid](wiki/The-TIBET-Grid) - A common event handling and distribution
  subsystem.
- [The Shell](wiki/The-TIBET-Shell) - A Unix-inspired execution engine for web
  content.
- [The Tags](wiki/The-TIBET-Tag-Library) - A library of common UI and functional
  tags/macros.

These four elements are leveraged in the execution contexts we support:

- [The CLI](wiki/The-TIBET-Command-Line-(CLI\)) - TIBET's universal command line
  for client and server.
- [The Server](wiki/The-TIBET-Server) - A modularized, event-driven, data access
  server.
- [The Client](wiki/The-TIBET-Client) - A zero-server, zero-reload-capable
  client platform.
- [The IDE](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)) - A fully
  immersive Smalltalk-inspired development environment.

The TIBET [Tag Store&trade;](wiki/The-TIBET-Tag-Store) hosts community and
Technical Pursuit extensions.


# The Benefits Of TIBET

For context, here's our elevator pitch for TIBET:

    TIBET 5.0 is a markup-centric, server-agnostic, zero-reload web platform
    that makes web apps more scalable, more maintainable, and more efficient.

Our pitch defines three key goals/advantages for TIBET:

- [Scalability](#scalability)
- [Maintainability](#maintainability)
- [Efficiency](#efficiency)


<a id="scalability" href="#"></a>
### Scalability

##### The Client Grid

For scalability TIBET leverages a modular client and server design which lets
you organize your architecture to minimize load and maximize throughput.

If you're using the TIBET Server you'll find TIBET's server infrastructure
is federated, letting you add new nodes to scale as needed.

Regardless of your server platform, TIBET's client-side capabilities allow you
to migrate functionality to the client, leveraging the almost infinite
scalability of the "client grid".

##### Common API kernel

To support flexible load balancing and a consistent development model TIBET
provides common [kernel](wiki/The-TIBET-Kernel) APIs which run in both client
and server. A common API foundation on both client and server means you can
relocate functionality with few, if any, code changes. TIBET's "smart kernel"
approach also provides significant performance advantages.

##### Unified event grid

One of the key features of TIBET is how it leverages events. Rather than routing
requests like most frameworks TIBET converts both client and server requests
into events. Convention-driven event handlers implicitly define your routes,
improving maintenance. All events can be fired within a single node or across
nodes. The resulting [grid](wiki/The-TIBET-Grid) of event-aware nodes is
extremely flexible, fault tolerant, and scalable.

<a id="maintainability" href="#"></a>
### Maintainability

##### Powerful Metaobject OO

Writing large applications in Javascript without support for keeping your code
organized leads to apps that are hard to maintain. TIBET's metaobject-powered
type system and object-oriented (OO) extensions provide a solid foundation for
organizing the code in large web applications -- applications which can exceed
50,000 lines of JavaScript.

##### Reflection, not Routing

As mentioned under Scalability, TIBET translates external inputs into events,
but, rather than relying on subscription, TIBET relies on OO-driven reflection
and Types to find and invoke your event handlers. TIBET's convention-driven
lookup process naturally organizes your code. The result is code that is easier
to maintain over time and easier for new developers to gain mastery over. With
TIBET there's almost no time lost to software archeology while you try to
determine where a particular event handler or event subscription might be.

##### Tags <=> Types 

In TIBET tags are smart macros, not dumb markup.

As TIBET loads your page it actually runs it like a script. Each tag is mapped
to a matching Type, a Type whose methods define each tag's unique behavior
during rendering, page insertion/activation, and in response to runtime events.
Tag methods, like event handlers, follow a strict naming convention which
ensures your tags stay maintainable and shareable between any TIBET application.

A [tag library](wiki/The-TIBET-Tag-Library) for common UI and "action" elements
is provided with TIBET. The TIBET [Tag Store&trade;](wiki/The-TIBET-Tag-Store)
provides access to a clearinghouse of additional tag-based functionality.

<a id="efficiency" href=""></a>
### Efficiency

##### Zero Reload/Restart

As web developers, most of us have hit Reload so many times we don't even stop
to consider just how much valuable time is lost waiting, re-entering data,
resetting context, etc. With TIBET we decided to do something about Reload. We
decided to eliminate it. 

We designed both the TIBET client and server to be hot-reload capable, meaning
at any time you can load new code into the client or server without having
to restart either one. With TIBET you don't lose your context, data, or flow.

##### CLI / TIBET Shell

To make it easy to interact with your application on either side of the wire --
without the overhead of reload/restart -- TIBET offers a powerful [Command Line
Interface (CLI)](wiki/The-TIBET-Command-Line-(CLI\)). The CLI, which runs on
both the client and server (with minor UI differences), allows you to interface
directly with TIBET's command execution engine, the [TIBET
Shell](wiki/The-TIBET-Shell). Via the CLI and Shell you can leverage all the
power of TIBET interactively.

##### Immersive Development Environment

TIBET also offers a unique [_immersive_ development environment](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)). 

When you work on TIBET applications you're editing them while they run -- much
like working with a wiki. Unlike a traditional wiki however, with our IDE you're
developing with the full power of TIBET's Shell, tags, types, and reflection
capabilities at your disposal.

The TIBET IDE isn't a text editor ported to the browser and labeled "IDE" --
it's an immersive, interactive, imaginative reconstruction of a Smalltalk-like
workflow for JavaScript and the web.

# Development Roadmap

The TIBET 5.0 [development roadmap](wiki/The-TIBET-Development-Roadmap)
outlines our development plan and key platform milestones. 

A separate ["MVP" document](wiki/The-TIBET-Minimum-Viable-Product (MVP\))
defines the work underway to produce a minimum viable product offering.

### Welcome to TIBET!
