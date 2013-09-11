# Overview

Welcome to the TIBET development wiki!

This wiki is used by the TIBET development team to help guide our
efforts. You can think of content here as a forward-looking blueprint
for TIBET. If you want to understand where TIBET is coming from and
where it's going you're in the right place. If you're looking for
documentation for specific versions of TIBET you should visit
<http://www.technicalpursuit.com>.


# The Zen Of TIBET

The key thing to understand about TIBET is that it wasn't designed to
solve a technical problem as much as it was designed to solve a resource
problem. Or, more accurately, a number of resource-related problems.

### The Problems

##### Too Few Developers

To be honest, we didn't think the world needed yet another JavaScript 
framework back in 1999 (DynAPI was actually pretty good) and frankly it
doesn't need another one now -- at least not one that's just going to
trade one set of JavaScript APIs for another. Not when the real issue is
simply _finding_ a qualified JavaScript developer to begin with. That's
resource problem #1 -- too few skilled JavaScript developers exist.

##### Too Small A Library

Likewise we didn't think the problem with JavaScript frameworks was that
they were too big. If anything they were, and still are, far too small.
At least, they're far too small if you're trying to replace the rich
library of a Ruby, Python, C#, or Java with your JavaScript framework.
Your web application won't run offline unless you effectively "port it
to the client" and you can't do that without a library powerful enough
to replace what's on the server. That's resource problem #2 -- too
little attention has been paid to defining an enterprise-scale library.

##### Too Many Reloads

Finally, we _hate_ hitting reload. Every time you hit reload a kitten
dies. Seriously. Well, maybe not, but you've wasted the most precious
development resource you have -- time. There are a number of variations
on this theme but we see hitting Reload as the most consistent signal
available that the web development process is broken. That's resource
problem #3 -- we're wasting time thousands of times a day.

##### Solve For All Variables Simultaneously

We believe these problems have to be solved in a unified and coherent
fashion if we're going to move the needle on serious web development. As
an example, you could solve #2 by producing a framework with hundreds of
classes and thousands of methods -- early versions of TIBET did just that.
Unfortunately that approach doesn't solve issue #1, it actually makes
things worse. The trick was finding a solution to all three issues.

### The Priorities

Architecture is a discipline defined by making intelligent trade-offs.
Making those trade-offs consistently so you end up with a coherent design
requires you to define the priorities which govern which design wins
when the inevitable conflicts between your design goals arise.

For some projects you can sum things up as "Smaller is better."
For some projects it's "Runtime speed trumps everything."
For some it's "Give me functions or give me death."

##### Run Offline

TIBET's primary focus is "Runs offline."

That might seem like a goal that would only apply to a limited number of
applications but we don't focus on offline simply because it makes for
a truly mobile workforce. We made it our focus because it forces us to
stay true to a pure client/server architecture that's server-agnostic to
the point of using no server at all. We believe the resulting framework
supports the most scalable and fault-tolerant web architecture possible.

##### Maintainability over time

TIBET's secondary focus is "Maintainability over time."

This priority reflects our target deployment profile for TIBET, namely
web applications which are built and maintained over several years.
The kinds of applications you used to write in everything from VB to
Delphi to PowerBuilder. Applications you now need to port to the web.

##### Tools, tools, tools.

TIBET's tertiary focus is "Tools, tools, tools."

The right tools can spell the difference between success and failure.
And no, we don't think of the framework itself in that fashion. We see
the framework as a "material", the bricks-and-mortar you choose to use.
Tooling is what lets you stack those bricks in whatever pattern you need
as quickly as possible while ensuring you've got enough mortar and rebar
to keep the whole thing from collapsing under load.

##### Work. Right. Fast.

Only after we've ensured a design supports offline use in a maintainable
and toolable fashion do we worry about speed, size, or other concerns.
Essentially our mantra is: Work. Right. Fast. In that order. And we
always bet on Moore's Law.


# The Elements Of TIBET

In block-diagram terms TIBET is organized around four key functional elements:

- [The Kernel](wiki/The-TIBET-Kernel) - A common API foundation for client
  and server.
- [The Grid](wiki/The-TIBET-Grid) - A common event handling and distribution
  subsystem.
- [The Shell](wiki/The-TIBET-Shell) - A Unix-inspired execution engine for web
  content.
- [The Tags](wiki/The-TIBET-Tag-Library) - A library of common UI and functional
  tags/macros.

There is a "Fifth Element" as it were, which is key to understanding
TIBET:

- [The Loader](wiki/The-TIBET-Loader) - A high-performance application
  component loader.

While the loader is in some sense part of the TIBET micro-kernel it's an
important enough component that it deserves separate coverage.

TIBET's functional elements are leveraged in the execution contexts we support:

- [The CLI](wiki/The-TIBET-Command-Line-(CLI\)) - TIBET's universal command line
  for client and server.
- [The Server](wiki/The-TIBET-Server) - A modularized, event-driven, data access
  server.
- [The Client](wiki/The-TIBET-Client) - A zero-server, zero-reload-capable
  client platform.
- [The IDE](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)) - A fully
  immersive Smalltalk-inspired development environment.

As with the functional elements, there's a "Fifth Context" for TIBET as
well, namely what we call the TIBET Ecosystem, embodied most directly in
the TIBET [Tag Store&trade;](wiki/The-TIBET-Tag-Store), which hosts
versions of TIBET as well as versions of the various TIBET tags and
extensions available from both Team TIBET and members of the community.


# The Benefits Of TIBET

Our elevator pitch for TIBET is simple:

    TIBET 5.0 is a markup-driven, zero-reload web platform that makes
    web apps more scalable, more maintainable, and more efficient.

Our summary defines three key goals/advantages for TIBET:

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

Regardless of your server, TIBET's client-side capabilities allow you to
migrate maximum functionality to the client, leveraging the almost
infinite scalability of the "client grid".

##### Common API kernel

To support flexible load balancing and a consistent development model TIBET
provides common [kernel](wiki/The-TIBET-Kernel) APIs which run in both client
and server. A common API foundation on both client and server means you can
relocate functionality with few, if any, code changes.

##### Unified event grid

One of the key features of TIBET is how it leverages events. Rather than routing
requests like most frameworks TIBET converts both client and server requests
into events. Convention-driven event handlers implicitly define your routes,
improving maintenance. Events can be fired within a single node or across
nodes. The resulting [grid](wiki/The-TIBET-Grid) of event-aware nodes is
extremely flexible, fault tolerant, and scalable.

<a id="maintainability" href="#"></a>
### Maintainability

##### Powerful Metaobject OO

Writing large applications in Javascript without support for keeping your code
organized leads to apps that are hard to maintain. TIBET's metaobject-powered
type system and object-oriented (OO) extensions provide a solid foundation for
organizing the code in large web applications -- applications which can
easily exceed 50,000 lines of JavaScript.

##### Reflection, not Routing

As mentioned under Scalability, TIBET translates external inputs into events,
but, rather than relying on subscription, TIBET relies on OO-driven reflection
and Types to find and invoke your event handlers. TIBET's convention-driven
lookup process naturally organizes your code. The result is code that is easier
to maintain over time and easier for new developers to gain mastery over.

##### Tags <=> Types 

TIBET tags are smart macros, not dumb markup.

As TIBET loads markup it actually runs it like a script. Each tag is mapped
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
both the client and server, allows you to interface directly with
TIBET's command execution engine, the [TIBET Shell](wiki/The-TIBET-Shell).
Via the CLI and Shell you can leverage all the power of TIBET interactively.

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
