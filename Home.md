# The TIBET Development Wiki

Welcome to the TIBET development wiki!

The pages here are provided primarily for developers wishing to gain insight
into the design and development of the TIBET platform. These pages are used by
the development team to help focus our development process and, as such, form a
living document. Drop by often to stay up with the latest changes!

If you're looking for concept or reference documentation for specific versions
of TIBET you should visit <http://www.technicalpursuit.com>.

## Overview

For context, let's review our mission statement for TIBET:

TIBET 5.0 is a modular, markup-centric, zero-reload web platform built to make
web development more scalable, more maintainable, and more efficient.

TIBET's mission statement defines three key goals:

- scalability
- maintainability
- efficiency

### Scalability

For scalability TIBET leverages a modular client and server design which lets
you position functionality where it can minimize load and maximize throughput.

To support flexible load balancing TIBET provides a common
[kernel](http://github.com/TechnicalPursuit/TIBET/wiki/Kernel.md) which runs in
both the client and server modules. While you're not required to run both client
and server, when you do, they work as partners in an event-driven [grid](http://github.com/TechnicalPursuit/TIBET/wiki/Grid.md).

### Maintainability

Writing applications in Javascript without a consistent way to keep your code
organized often leads to apps that are hard to maintain. TIBET solves this
problem via unmatched OO support, a strong convention-over-configuration model,
and a unique approach to using tags as smart macros rather than dumb markup.

In TIBET tags are macros and the macro execution engine is the [TIBET
Shell](http://github.com/TechnicalPursuit/TIBET/wiki/Shell.md). As you author
your pages you're really authoring scripts. The shell interprets these scripts
by calling upon classes whose methods define how each tag should render, react
to events, or handle other operations.

A [tag library](http://github.com/TechnicalPursuit/TIBET/wiki/TagLibrary.md)
for common UI and "action" elements is provided with TIBET. The TIBET [Tag
Store&trade;](http://github.com/TechnicalPursuit/TIBET/wiki/TagStore.md)
provides access to a clearinghouse of additional tag-based functionality.

### Efficiency

Web development has a lot of inefficiency. Most of us have hit Reload so many
times it's hardwired into our workflow, we don't even stop to consider just how
much time we lose, how hard it is to flow.


## The Elements Of TIBET

TIBET is organized around five key elements:

- [The Kernel](http://github.com/TechnicalPursuit/TIBET/wiki/Kernel.md)
- [The Grid](http://github.com/TechnicalPursuit/TIBET/wiki/Grid.md)
- [The Taglib](http://github.com/TechnicalPursuit/TIBET/wiki/TagLibrary.md)
- [The Shell](http://github.com/TechnicalPursuit/TIBET/wiki/Shell.md)
- [The Tools](http://github.com/TechnicalPursuit/TIBET/wiki/Tools.md)


