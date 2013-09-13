Welcome to the TIBET development wiki!

If you want to understand where TIBET is coming from and where it's
going you're in the right place. This wiki is used by the TIBET
development team to help guide our efforts. You can think of content
here as a forward-looking blueprint for TIBET. Not everything described
here runs...yet.

NOTE: If you're looking for documentation for specific versions of TIBET you
should visit <http://www.technicalpursuit.com>.

# The Zen Of TIBET

The key thing to understand about TIBET is that it wasn't designed to solve a
technical problem as much as it was designed to solve a resource problem. Or,
more accurately, a number of resource-related problems.

Another important aspect of understanding TIBET is realizing that our target
application profile is a bit extreme. We built TIBET to support porting large
applications with perhaps dozens or hundreds of screens to the web. As a result
our priorities are a bit different from many other JavaScript platforms.

Finally, our background working in dynamic and immersive environments like
Smalltalk and Morphic as well as our long history of working to create visual
tools for command-line environments (both SQL and Unix) means our design
principles and approach are somewhat unique as well.

For a deep dive into the problems, principles, and priorities driving the design
of TIBET you should take time to read over [The Zen Of TIBET](http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf)

To sum up...

### Problems

We focused on key issues we felt weren't fully addressed by other platforms:

- Too Few JavaScript Developers.
- Too Small An Application Library.
- Too Many Reloads / Time Sinks.

Solve these simultaneously.

### Principles

##### Design Principles

- Web Applications Run On The Client, Not The Server.
- Focus On Using Markup, CSS, & JavaScript. In That Order.
- Everything Interesting Happens When You Least Expect It.
- Suspend Disbelief And Set The Design Amp To 11.
- Agility Requires Strength And Flexibility.
- Messaging, Encapsulation, and Extremely Late Binding.
- The Magic's In The Meta. Metadata. Metatypes. Meta*.
- There's Probably Already A Standard For That.

##### Coding Principles

- Self-Documenting Code Is An Oxymoron. Document Your Intent.
- Humans Make Lousy Compilers And Even Worse Interpreters.
- Shipped Code Lives Forever; Get It Right, Right Now.
- Make It Work. Make It Right. Make It Fast.
- Your Coding Standard Is The One Your Tools Enforce.
- Craftsmen Write Code For The Exception Use Cases.

### Priorities

We rank-order our potential solutions via the following priorities:

- Must Run Offline.
- Must Use Built-In Web Technology.
- Should Be Maintainable Year After Year.
- Should Support Interactive/Immersive Development.
- May Support Execution Within A Server-Side Container.

In the end these priorities follow from one simple rule:

- Users Come First. Developers Come Second. Servers Serve Both.


Ok. Enough about Zen. On to TIBET....

# The Elements Of TIBET

TIBET is conceptually organized around four key functional elements:

- [The Kernel](wiki/The-TIBET-Kernel) - A common API foundation for client
  and server.
- [The Grid](wiki/The-TIBET-Grid) - A common event handling and distribution
  subsystem.
- [The Shell](wiki/The-TIBET-Shell) - A Unix-inspired execution engine for web
  content.
- [The Tags](wiki/The-TIBET-Tag-Library) - A library of common UI and functional
  tags/macros.

There is a "Fifth Element" as it were, which is also key to using TIBET:

- [The Loader](wiki/The-TIBET-Loader) - A high-performance application
  component loader.


TIBET's functional elements are leveraged in the execution contexts we support:

- [The CLI](wiki/The-TIBET-Command-Line-(CLI\)) - TIBET's universal command line
  for client and server.
- [The Server](wiki/The-TIBET-Server) - A modularized, event-driven, data access
  server.
- [The Client](wiki/The-TIBET-Client) - A zero-server, zero-reload-capable
  client platform.
- [The IDE](wiki/The-TIBET-Immersive-Development-Environment-(IDE\)) - A fully
  immersive Smalltalk-inspired development environment.

As with the functional elements, there's a "Fifth Context" for TIBET as well:

- [The Tag Store&trade;](wiki/The-TIBET-Tag-Store)

The Tag Store&trade; hosts versions of TIBET as well as versions of the various
TIBET tags and extensions available from both Team TIBET and members of the
community. As such, it forms the hub of the TIBET ecosystem.


# The Benefits Of TIBET

Our elevator pitch for TIBET is simple:

    TIBET 5.0 is a markup-driven, zero-reload, immersive web platform
    that makes web development more scalable, maintainable, and efficient.

Our summary defines three key goals/advantages for TIBET:

- [Scalability](#scalability)
- [Maintainability](#maintainability)
- [Efficiency](#efficiency)


<a id="scalability" href="#"></a>
### Scalability

There are two ways to look at the term scalability with respect to web
development.

The common scalability question is "How many simultaneous users can your
application support?"

The less common scalability question is "How many developer-hours did it
take to build and maintain the application over it's lifespan?"

With TIBET we tried to answer both questions with an emphasis on the
latter question when it came time to make design trade-offs.

##### User Scalability

How many simultaneous users can an application that can run offline
support? In some sense as many as you have.

What happens when they all come online? A server designed to accept
incoming requests to sync data can easily batch such requests. After
all, its waited this long, it can wait a bit longer. So the answer
effectively remains "as many as you have" if you design properly.

By designing TIBET with a primary goal of running offline we've made
TIBET as powerful as possible with respect to user scalability. With
TIBET your applications are fully capable of leveraging what we call
"The Client Grid", the largest, cheapest, most scalable computing grid
there is. A grid composed of literally millions of free nodes.

##### Developer Scalability

You can't scale developers that don't exist. That being the case with
TIBET we set about rebalancing the skill requirements for building
web applications. We went back to the technology that let us create
an internet full of billions and billions of pages. We went back to
markup.

Once we settled on markup as the core development "language" we set
about designing tooling which would leverage that markup in new and
more powerful ways. The result of that effort was the TIBET Shell,
effectively a macro-processor for markup. By shifting the primary
language of application development from JavaScript to markup and macros
we believe we've enabled a new authoring pyramid, one which supports
scaling web development without relying on hiring thousands and
thousands of qualified JavaScript developers which don't exist.

Not that being a skilled JavaScript developer isn't a good thing but,
instead of needing everyone to be skilled at JavaScript, with TIBET we
can rely on a small set of JavaScript developers supporting a large
pyramid of markup-centric developers using markup-aware power-tools.


<a id="maintainability" href="#"></a>
### Maintainability

##### Powerful Metaobject OO

Writing large applications in Javascript without support for keeping your code
organized leads to apps that are hard to maintain. TIBET's metaobject-powered
type system and object-oriented (OO) extensions provide a solid foundation for
organizing the code in large web applications -- applications which can
easily exceed 50,000 lines of JavaScript.

By taking a page from the Rails success story we've designed TIBET to
prefer convention over configuration while still supporting extreme
configuration when needed. As a result, most TIBET development can be
done using immersive tools which support the conventions by default.

##### Reflection, not Routing

TIBET translates external inputs into events, but, rather than relying
on subscription, TIBET relies on OO-driven reflection and Types to find
and invoke your event handlers. TIBET's convention-driven handler lookup 
naturally organizes your code. The result is code that is easier to
maintain over time and easier for new developers to gain mastery over.

TIBET uses the same approach with respect to routing. By translating URL
references into events (specifically Request events), TIBET leverages
the same convention-based handler lookup process for URL changes that it
uses for every other event type. The result is code that is consistent
and easy to learn, even for new team members.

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
TIBET's tag execution engine, the [TIBET Shell](wiki/The-TIBET-Shell).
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
