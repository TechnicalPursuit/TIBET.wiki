# The TIBET Development Wiki

Welcome to the TIBET development wiki!

This wiki is used by the development team to help focus our development process
and, as such, forms a living document. Drop by often to stay up with the latest
changes!

If you're looking for concept or reference documentation for specific versions
of TIBET you should visit <http://www.technicalpursuit.com>.

## Overview

For context, here's our mission statement for TIBET:

    TIBET 5.0 is a modular, markup-centric, zero-reload web platform built to
    make web development more scalable, more maintainable, and more efficient.

TIBET's mission statement defines three key goals:

- [Scalability](#scalability)
- [Maintainability](#maintainability)
- [Efficiency](#efficiency)

<a id="scalability" href="#"></a>
#### Scalability

For scalability TIBET leverages a modular client and server design which lets
you organize your architecture to minimize load and maximize throughput. TIBET's
client and server are fully decoupled, allowing you to build using your existing
server and our client, your existing client and our server, or both the TIBET
client and server in a unified, full-stack fashion.

To support flexible load balancing and a consistent development model, TIBET
provides a common
[kernel](http://github.com/TechnicalPursuit/TIBET/wiki/Kernel.md) which runs in
both the client and server. An additional "UI Kernel" for the client supports
functionality specific to interacting with client-side devices.

One of the key features of TIBET is how it creates and leverages events. On
the server, rather than routing, TIBET converts all requests into events. These
events can be fired across nodes on the server, or between client and server.
The resulting [grid](http://github.com/TechnicalPursuit/TIBET/wiki/Grid.md) of
event handler nodes is extremely flexible, fault tolerant, and scalable.

<a id="maintainability" href="#"></a>
#### Maintainability

Writing applications in Javascript without a consistent way to keep your code
organized often leads to apps that are hard to maintain. TIBET solves this
problem via unmatched Object-Oriented (OO) support, a strong
convention-over-configuration model, and a unique approach to using tags as
smart macros rather than dumb markup.

As mentioned under Scalability, TIBET translates external inputs into events,
but rather than relying on subscription TIBET relies on OO-driven reflection
and Types to find and invoke your event handlers. This convention-driven lookup
process naturally organizes your code. The result is code that is easier to
maintain over time and easier for new developers to gain mastery over since
there's almost no time lost to software archeology while they try to determine
where you chose to put a particular event handler or event subscription.

A second way TIBET organizes your code is via tags.

In TIBET tags are macros. As TIBET loads your page it actually runs it like a
script. Each tag found causes the lookup of a matching Type, a Type whose
convention-driven methods define each tag's unique behavior during rendering,
page insertion/activation, and in response to runtime events. TIBET's tag
execution engine is the [TIBET
Shell](http://github.com/TechnicalPursuit/TIBET/wiki/Shell.md), which can be run
in client, in the server, or as an independent command-line tool.

A [tag library](http://github.com/TechnicalPursuit/TIBET/wiki/TagLibrary.md)
for common UI and "action" elements is provided with TIBET. The TIBET [Tag
Store&trade;](http://github.com/TechnicalPursuit/TIBET/wiki/TagStore.md)
provides access to a clearinghouse of additional tag-based functionality.

<a id="efficiency" href=""></a>
#### Efficiency

As web developers, most of us have hit Reload so many times we don't even stop
to consider just how much real time is lost waiting, re-entering data, resetting
context, etc. With TIBET we decided to do something about Reload. We decided to
eliminate it on both the client and the server (where it's called "restart").

We designed both the TIBET client and server to be hot-reload capable, meaning
at any time you can load new code into the client or server without having
to restart either. With TIBET you don't lose your context, data, or flow.

On the server TIBET offers a powerful [Command Line Interface
(CLI)](http://github.com/TechnicalPursuit/TIBET/wiki/CLI.md) which speeds your
development and allows you to manage your TIBET "grid". The CLI allows you
to interface directly with the TIBET Shell for quick, interactive access to all
the power of TIBET.

On the client TIBET offers a unique [_immersive_ development
environment](http://github.com/TechnicalPursuit/TIBET/wiki/IDE.md). When you
work on TIBET applications you're editing them while they run -- much like
working with a wiki. Unlike a traditional wiki however, with our IDE you're
developing with the full power of TIBET's Shell, tags, types, and reflection
capabilities at your disposal. The TIBET IDE isn't a text editor ported to the
browser and labeled "IDE" -- it's an immersive, interactive, reimagining of a
Smalltalk-like development workflow for JavaScript and the web.

## The Elements Of TIBET

TIBET is organized around four key conceptual and functional elements:

- [The Kernel](http://github.com/TechnicalPursuit/TIBET/wiki/Kernel.md)
- [The Grid](http://github.com/TechnicalPursuit/TIBET/wiki/Grid.md)
- [The Shell](http://github.com/TechnicalPursuit/TIBET/wiki/Shell.md)
- [The Tags](http://github.com/TechnicalPursuit/TIBET/wiki/TagLibrary.md)

These four elements are combined and leveraged in various forms in the execution
environments we support:

- [The CLI](http://github.com/TechnicalPursuit/TIBET/wiki/CLI.md)
- [The Server](http://github.com/TechnicalPursuit/TIBET/wiki/Server.md)
- [The Client](http://github.com/TechnicalPursuit/TIBET/wiki/Client.md)
- [The IDE](http://github.com/TechnicalPursuit/TIBET/wiki/IDE.md)

Finally, the boundary of TIBET's functionality extends beyond our work and into
the community through the TIBET [Tag
Store&trade;](http://github.com/TechnicalPursuit/TIBET/wiki/TagLibrary.md) where
anyone can submit tags for reuse by the entire community.


