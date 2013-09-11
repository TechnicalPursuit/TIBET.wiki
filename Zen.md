# Overview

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

Design is a discipline defined by making intelligent trade-offs as you
try to solve for all your input variables. If you're going to make those
trade-offs consistently enough that the resulting design is coherent you
need a set of clearly defined priorities that determine which design
wins when the inevitable conflicts between your design goals arise.

For some projects you can sum things up as "Smaller is better."

For some projects it's "Runtime speed trumps everything."

For some it's "Give me functions or give me death."

##### Run Offline

TIBET's primary focus is "Runs offline."

If a design trade-off has to be made the one thing we never compromise
is that the solution has to run offline.

Running offline might seem like a goal that would only apply to a
limited number of applications but we don't focus on offline simply
because it makes for a truly mobile workforce. We made it our focus
because it forces us to stay true to a pure client/server architecture
because we believe the resulting framework supports the most scalable and
fault-tolerant web architecture possible. In addition, making the focus
"Run Offline" means we force ourselves to create a fully-functional
framework, one that can support "porting your app to the client" without
any otherwise hidden gaps in functionality.

##### Maintainability over time

TIBET's secondary focus is "Maintainability over time."

This priority reflects our target deployment profile for TIBET, namely
web applications which are built and maintained over several years.
The kinds of applications you used to write in everything from VB to
Delphi to PowerBuilder. Applications you now need to port to the web.

When designing for TIBET we always err on the side of maintenance over
everything other than running offline. We'll save the arguments over
what makes things more or less maintainable year-after-year for later ;).

##### Tools, tools, tools.

TIBET's tertiary focus is "Tools, tools, tools."

The right tools can spell the difference between success and failure.
And no, we don't think of the framework itself in that fashion. We see
the framework as a "material", the bricks-and-mortar you choose to use.
Tooling is what lets you stack those bricks in whatever pattern you need
as quickly as possible while ensuring you've got enough mortar and rebar
to keep the whole thing from collapsing under load.

If a design can be made more toolable without sacrificing offline
execution or maintainability that's the design we'll go with in the end.

### The Principles

So we have our problems and our priorities defined. We know the issues
we want to solve and we know what rules we'll use to manage our trade-off
decisions.

The last part of the puzzle is really the "Zen" part, the part that
really speaks to the essence of what we want TIBET to _feel_ like
when you're using it. What basic concepts are so much a part of TIBET
that they let you _infer_ how it's going to work in areas you've never
touched on before. The part that lets TIBET feel "intuitive". Or not.

##### It's Tags All The Way Down


##### Types Augment Tags





##### Work. Right. Fast.

Only after we've ensured a design supports offline use in a maintainable
and toolable fashion do we worry about speed, size, or other concerns.

Essentially our mantra is:

  Work. Right. Fast.

  Make it work.
  Make it right.
  Make it fast.

  In that order.

##### A Note On Speed/Size

Always bet on Moore's Law.

