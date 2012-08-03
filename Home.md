Welcome to the TIBET development wiki!

This wiki is used by the development team to help focus our development work
and, as such, forms a living document. Drop by often to stay up with the latest
changes!

If you're looking for documentation for specific versions of TIBET you should
visit <http://www.technicalpursuit.com>.

# The Elements Of TIBET

TIBET is organized around four key conceptual and functional elements:

- [The Kernel](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Kernel.md) - A common API foundation across client and server.
- [The Grid](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Grid.md) -
  A common event handling and distribution subsystem.
- [The Shell](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Shell.md)
  - An execution engine for tags as smart macros, not dumb markup.
- [The Tags](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Library.md) - A library of common UI and functional tags/macros.

These four elements are leveraged in the execution contexts we support:

- [The
  CLI](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Command-Line-(CLI\).md) - TIBET's universal command line for both client and server.
- [The Server](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Server.md) - A modularized, event-driven data access server.
- [The Client](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Client.md) - A zero-server, zero-reload capable client framework.
- [The IDE](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Immersive-Development-Environment-(IDE\).md) - A fully immersive Smalltalk-inspired development environment.

The boundary of TIBET's functionality extends beyond our work via the TIBET [Tag
Store&trade;](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Store.md) where
anyone can submit tags for reuse by the entire community.


# The Benefits Of TIBET

For context, here's our mission statement for TIBET:

    TIBET 5.0 is a modular, markup-centric, zero-reload web platform built to
    make web development more scalable, more maintainable, and more efficient.

TIBET's mission statement defines three key goals:

- [Scalability](#scalability)
- [Maintainability](#maintainability)
- [Efficiency](#efficiency)


<a id="scalability" href="#"></a>
### Scalability

##### Fully-decoupled modules

For scalability TIBET leverages a modular client and server design which lets
you organize your architecture to minimize load and maximize throughput. TIBET's
client and server are fully decoupled, allowing you to build using your existing
server and our client, your existing client and our server, or both the TIBET
client and server in a unified, full-stack fashion.

##### Common API kernel

To support flexible load balancing and a consistent development model, TIBET
provides a common
[kernel](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Kernel.md) which runs in
both the client and server. A common API foundation on both client and server
means you can relocate functionality with few, if any, code changes.

##### Unified event grid

One of the key features of TIBET is how it creates and leverages events. Rather
than routing requests like most frameworks TIBET converts requests into events.
All events can be fired within a single context, across server nodes, or between
client and server. The resulting
[grid](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Grid.md) of event-aware
nodes is extremely flexible, fault tolerant, and scalable.

<a id="maintainability" href="#"></a>
### Maintainability

##### Powerful Metaobject OO

Writing applications in Javascript without support for keeping your code
organized leads to apps that are hard to maintain. TIBET's Metaobject-powered
type system and related [object-oriented (OO)
foundation](http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Object-Oriented-(OO\)-Infrastructure.md)
provide a solid
foundation for organizing the code in large web applications -- applications
often exceeding 50,000 lines of JavaScript -- and keeping that code
maintainable.

##### Reflection, not Routing

As mentioned under Scalability, TIBET translates external inputs into events,
but, rather than relying on subscription, TIBET relies on OO-driven reflection
and Types to find and invoke your event handlers. TIBET's convention-driven
lookup process naturally organizes your code. The result is code that is easier
to maintain over time and easier for new developers to gain mastery over since
there's almost no time lost to software archeology while they try to determine
where a particular event handler or event subscription might be.

##### Tags <=> Types 

In TIBET tags are smart macros rather than dumb markup.

As TIBET loads your page it actually runs it like a script. Each tag is mapped
to a matching Type, a Type whose methods define each tag's unique behavior
during rendering, page insertion/activation, and in response to runtime events.
Tag methods, like event handlers, follow a strict naming convention which
ensures your tags stay maintainable and shareable between any TIBET application.

A [tag library](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Library.md)
for common UI and "action" elements is provided with TIBET. The TIBET [Tag
Store&trade;](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Store.md)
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

To make it easy to interact with your application on either side of the wire
-- without the overhead of reload/restart -- TIBET offers a powerful [Command Line Interface (CLI)](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Command-Line-(CLI\).md). The
CLI, which runs on both the client and server (with minor UI differences),
allows you to interface directly with TIBET's command execution engine, the
[TIBET Shell](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Shell.md). Via the
CLI and Shell you can leverage all the power of TIBET interactively.

##### Immersive Development Environment

TIBET also offers a unique [_immersive_ development environment](http://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Immersive-Development-Environment-(IDE\).md). 

When you work on TIBET applications you're editing them while they run -- much
like working with a wiki. Unlike a traditional wiki however, with our IDE you're
developing with the full power of TIBET's Shell, tags, types, and reflection
capabilities at your disposal.

The TIBET IDE isn't a text editor ported to the browser and labeled "IDE" --
it's an immersive, interactive, reimagining of a Smalltalk-like development
workflow for JavaScript and the web.

### Welcome to TIBET!

