<img alt="TheGoodParts" src="./images/tibet.png" height="128px" width="128px"/>

---

With a product as <a
href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">comprehensive</a> as
TIBET it can be easy to miss the forest for the trees, to see the features yet
overlook the big picture that makes TIBET truly compelling.

With that in mind, we
present "TIBET: The Good Parts&#8482;", a nod to <a target="_blank"
href="http://shop.oreilly.com/product/9780596517748.do">the unofficial bible of
JavaScript</a>, and a summary of what we believe sets TIBET apart.

##### From a business perspective TIBET:

- creates a scalable "authoring pyramid" for development teams,
- focuses on markup-first authoring with full XML standard support,
- separates application and library concerns in a structured fashion,
- removes impediments to immersive, immediate development workflows,
- is open-source and fully-supported by a single vendor.

##### From a technical perspective TIBET:

- leverages a unique code frame to isolate UI operations from code/data,
- exceeds TypeScript and ES6 in inheritance, composition, and reflection,
- focuses coding on Tags, URIs, and Signals reducing conceptual clutter,
- simplifies routing, event handling, and exception handling via responders,
- unifies interactive unit and integration testing at the object level.

<br/>

<a name="business" href="#"></a>

---
# Business Good Parts

We strongly believe TIBET is your best choice for enterprise-class web
development.

A lot of web frameworks arose because someone needed to scratch a technical
itch, but having different technology doesn't guarantee different business
results.

We built TIBET to solve the <a
href="http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf">business
problems</a> we've run into during our now 20-year-long journey building
desktop-class web applications. Yes TIBET has some <a href="#technical">cool
technology</a>, but that technology was created in response to business, not
technical concerns.

---

<img alt="Authoring Pyramid" src="./images/pyramid.png" height="128px" width="128px"/>

<a name="pyramid" href="#"></a>
### The Authoring Pyramid

Over the years we've spoken with dozens of development leads and decision
makers about the issues they face with their web development projects. In
discussing their challenges they never focus on things like "callbacks
are complicated", "we need better vararg syntax", or "everything would be fine
if JavaScript just had modules".

In fact, without exception they almost never mention _technical_ issues at
all. On the other hand, they almost universally complain in various ways about
a single consistent issue: "Hiring good JavaScript programmers is impossible".

At first we just nodded in sympathy and kept building versions of TIBET that,
you guessed it, required skilled JavaScript coders. Then we face-palmed and
started work on TIBET 5.

To help address <a
href="http://ajaxian.com/archives/ajax-experience-day-2-keynote-from-scott-dietzen-zimbra">"the
biggest AJAX problem"</a>, staffing, TIBET is designed around the concept of an
"authoring pyramid".

The idea behind TIBET's authoring pyramid is simple: *align the skill
requirements for TIBET projects with the distribution of HTML/CSS,
application, and framework skills in the web*.

If there are ~100 UI-level developers for every ~20 application-level developers
for every 1 framework-level developer then TIBET projects should require the
same distribution of skills: ~82.5% UI (markup), ~16.5% application coder, ~1%
framework coder.

If you can hire 80% of your team from a pool with solid markup/CSS skills and a
hint of JS experience and the rest can be component-level developers but not
gurus, ninjas, or rockstars you've reduced the #1 risk to your projects --
the inability to staff them.

If you're detail-oriented and focus on TIBET's technical features you'll see an
IDE,  a shell, a tag system, XML support. Look deeper and you'll see signaling,
routing, state machines, exception handling, classical OO. Even deeper you'll
see hundreds of function "primitives" providing platform isolation. These things
may appear separate, but they're not.

At a macro level you're seeing a set of consciously designed layers of tags,
objects, and functions; distinct levels of authoring abstraction in TIBET's
authoring pyramid.

<br/>

---

<img alt="Markup First" src="./images/authoring.png" height="128px" width="128px"/>

<a name="markupfirst" href="#"></a>
### Markup First

At last count there were roughly 4.6 Billion-with-a-B indexed web pages. Imagine
that. In the last 25 years humanity has collectively authored literally Billions
of pages. Now imagine if, instead of using HTML, all of it had required
authoring in JavaScript with modules, classes, fat-arrow functions, and JSX. How
fast do you think the web would have grown?

Now consider the millions of applications running all over the
world. Front-office and back-office applications written in VB, Delphi,
PowerBuilder, C++, Java; each trying to find its way onto the web. Is it
scalable to plan that work with a JavaScript-centric approach?

We think the only scalable solution to the problem of web development puts
markup first, just as the web intended -- markup _augmented_ by JavaScript, not
authored in it.

What does markup-first mean in concrete terms?

It means your application looks more like this:

```
<app:header>
    <app:toolbar>
        <app:editctrls/>
        <app:accountinfo/>
        <app:support/>
    </app:toolbar>
</app:header>
...
```

And less like this:

```
/* @flow */
"use strict"

const _ = require("lodash")
const path = require("path")

module.exports = function doSomething(
  proj/*: proj$internalApi*/,
  options/*: {
    code?: string,
  }*/
)/*: Promise<Object>*/ {
  options = options || {}
...
```

Eliminating JavaScript as the primary authoring language and replacing it with
markup-based components you compose and combine eases hiring pressure and scales
better.

As we like to say, **"We write JavaScript so you don't have to&#8482;"**.

Why XML? Well, first of all, there are a lot of existing standards expressed in
XML. A lot of legacy services that could potentially be used as-is for
direct rendering or data binding without having to alter them in any way. That
saves precious time and resources.

A little-known fact is that modern browsers support rendering XML, meaning
you can take XML, inject it into the page, and style it with CSS. So if that's
possible why convert it to JSON, send it over the wire, and template it back
into...uh...markup. Seemed like an awful waste of resources to us. If you have
XML services why rebuild them? Why not just call on them, gzip the XML on the
wire, and render the result or use it as data you bind to your UI.

TIBET is, to our knowledge, the _only_ client framework with full XML support
including namespaces and XML-based standards like XPath, XML Schema, and XMPP.

What business value does that serve?

- You don't need to rewrite existing services or add data conversion overhead.
- TIBET tags are namespaced so you can share and reuse without naming conflicts.
- XPath binds your UI directly to XML nodes, eliminating JSON data conversion.
- XML Schema can validate your templates, user input, or client/server protocol.
- XMPP lets you build live chat and cross-client distributed event notification.

If you're going to do markup-first it should be _standards-based_ markup. With
that in mind TIBET supports an unmatched set of markup-based <a
href="TIBET-Standards">industry standards</a>.


<br/>

---

<img alt="APP vs. LIB" src="./images/balance.png" height="128px" width="128px"/>

<a name="separated" href="#"></a>
### APP vs. LIB

Unless you're building your application from scratch there are two codebases
making up your final deliverable: code you write (APP), and code you get from
outside sources (LIB).

These two codebases have a lot of differentiating attributes, differences that
present both challenges and opportunities.

APP code changes with every edit your developers make. LIB code changes only
when you upgrade. APP code has potentially sensitive information in it such as
REST endpoints. LIB code has no connection to your organization. APP code has to
conform to your coding standards, pass your test suite. LIB code has its own
standards, its own build requirements.

TIBET is designed to both support and leverage the differences between
APP and LIB code. A concrete example of the business value of this mindset is
how TIBET loads your app.

Because LIB code is public there's little risk in loading LIB before your users
successfully log in. Because LIB code rarely changes it can use browser
application cache effectively. To leverage these differences TIBET's
packager builds separate APP and LIB bundles, TIBET's `appcache` command focuses
on LIB code, and TIBET's loader works in two phases.

During phase one TIBET loads LIB from appcache while the user is entering their
username and password. There's virtually no network overhead and no appearance
to the user of waiting. Once the user has logged in the loader fetches and
loads the APP bundle, a much smaller unit of work and one we're working to
optimize through local caching as well.

Looking at APP and LIB code separately and tooling for it allows TIBET to
load larger code and resource bundles with virtually no perceived wait time. The
result is that typical arguments that "smaller is better" get turned on their
head.

When library size no longer impacts user-perceived startup times, a larger more
powerful client library becomes the same asset it is seen to be server side --
reusable code you don't have to design, develop, and maintain yourself.

APP vs. LIB design and tooling is another unique feature you'll find only in TIBET.

<br/>

---

<img alt="Immersive" src="./images/sherpa.png" height="128px" width="128px"/>

<a name="immersive" href="#"></a>
### Immersive & Immediate

Web browsers natively understand three core "languages": markup (HTML/XML), CSS,
and JavaScript. Each of these technologies is interpreted by the browser on the
fly and capable of being manipulated in real time. In other words, they're all
capable of immediate editing and display. None require compilers, transpilers,
source maps, or other overhead.

Drawing inspiration from the immersive world of Smalltalk development we created
our IDE, the Sherpa&#8482;, using TIBET itself. The Sherpa is specifically
designed to take advantage of the dynamic nature of HTML/XML, CSS, and
JavaScript as well as TIBET's reflection features to speed your development and
eliminate overhead in every way possible.

Unlike the trend in recent frameworks toward technologies you have to wait to
compile and reload (TypeScript, JSX, etc.) the Sherpa lets you edit, apply,
revert, refresh, or save changes you make on either side of the wire without
compiling, reloading, or losing your development context. You can also create
and run new unit and UI tests in-situ.

Instead of writing code, compiling it, loading it, and only then seeing it for
the first time, TIBET lets you build top-down, from the markup in, literally
letting you <a href="TIBET-Tag-System#thinair">create new tags out of thin
air</a>, adding structure, style, and behavior without a single compile or
reload interruption.

Want to create a new component out of markup already in the page? Select it in
the Sherpa and ask TIBET to create a new tag from the selection. It's that
simple.

With the Sherpa you work top-down, markup-first, from prototype-to-production
with an unprecedented level of productivity. No compilers. No reloads. Just
results.

<br/>

---

<img alt="Supported" src="./images/support.png" height="128px" width="128px"/>

<a name="supported" href="#"></a>
### Supported Open Source

As you probably know, there are a large number of open source web frameworks, a
handful of supported web frameworks, and not much overlap between those sets.

TIBET is part of a very exclusive club: supported Open Source web frameworks.

As a company that has spent almost 20 years building web applications for large
enterprises and government entities we know how important things like source
code escrow and SLA-backed support can be for mission-critical projects.

To support the general Open Source community and address basic code escrow
concerns all of TIBET's source code is licensed under an OSI-approved Open
Source license.

In addition, we're proud to offer <a href="http://www.technicalpursuit.com/support.xhtml">support packages</a> for TIBET that have no
incident limits, credits, or off-hours. The only choice you have to make is what
response time you need, anything from a 72-hour safety net package to a
1-hour production response package.

When you submit a GitHub issue from a GitHub ID associated with your support
package the clock starts ticking. We'll get back to you within the time frame
your package specifies. If we need to escalate or take the conversation offline
we'll do that at no additional charge.

Whatever your project, if you're using TIBET we've got your back.

<br/>

<a name="technical" href="#"></a>

---
# Technical Good Parts

TIBET breaks new ground in a lot of areas, the most visible of which is probably
TIBET's immersive development environment, <a href="TIBET-Sherpa">the
Sherpa&#8482;</a>. We could spend an entire book on the Sherpa's current
features...and another on the features we have planned for it over the coming
year...but those are topics for another time.

Here we outline five of the less visible technologies in TIBET, a few of the
hidden gems which truly differentiate TIBET from all other web frameworks.

---

<img alt="Loader" src="./images/hook_file.png" height="128px" width="128px"/>

<a name="loader" href="#"></a>
### The Loader

TIBET applications launch and load via the <a href="TIBET-Loader">TIBET
Loader</a>, a powerful, configuration-driven resource loader capable of loading
components from the file system, Electron, or any HTTP-compliant server,
including HTTP-aware DBMS's like CouchDB _without code changes_.

TIBET's approach to resource loading does not require complex JavaScript
boilerplate and does not suffer from circular dependency problems often found
with other more implicit packager/loader approaches. At the same time, the
Loader captures metadata which is invaluable for packaging, testing, and
immersive development.

The TIBET Loader reads nestable XML package definitions to determine which
resources to load. This approach allows you to define your packages explicitly
and apply conditions to each resource. Resources can load conditionally based on
browser, user language, user role, etc. and do so during application launch or
dynamically at runtime. You are in control.

Being nestable, TIBET packages let you modularize your load configurations in
reusable bundles. The Loader automatically eliminates any duplicate or
circular references while it loads, keeping things simple and predictable.

The loading process itself occurs in a sequence of phases which allow you to
leverage two-phased or parallel loading, visualize your load progress, trace
file load details, pause after loading but before activation, and much more.

<img alt="Boot Trace" src="./images/boot.consolelog_trace.png" height="auto" width="80%"/>

The package files read by the Loader are also leveraged by
TIBET's CLI and Sherpa.

The `package` and `rollup` commands create optimized packages for production.
TIBET's `lint` command can limit itself to files in a package rather than
scanning entire directories. During development, changes to your package
files are automatically transmitted to the Sherpa, allowing it to load new
resources immediately without reloading.

Quite simply, the TIBET Loader is just the first of many features in
TIBET that optimize for both simplicity and control.

<br/>

---

<img alt="OO" src="./images/oo.png" height="128px" width="128px"/>

<a name="ootraits" href="#"></a>
### OO + Traits

TIBET has **the most powerful JavaScript OO implementation
available**, exceeding the capabilities of ECMA6, TypeScript, and other web
frameworks.

With support for full type inheritance, composable traits, properly executed
call-next-method semantics, a true meta-object protocol, and full reflection
TIBET is one-of-a-kind.

Best of all, <a href="TIBET-OO">TIBET's OO subsytem</a> is implemented in 100%
pure JavaScript (ECMAScript 5), requiring no compilers, transpilers, source
maps, or other unneccessary overhead.

What's that all mean?

In business terms it means you don't need your team to learn a new language or
abandon any of the classical OO development skills they've already become
proficient with. TIBET implements all the features your existing Java or C#
programmers have come to depend on, adding a few new features thanks to full
type inheritance and traits.

In technical terms it means TIBET supports design patterns and tools that are,
in some cases, impossible with other approaches. Neither ECMA6 or TypeScript
support type inheritance or fully composable traits. These limitations mean your
designs have to adjust to the language rather than the problem. TIBET lets your
design match the problem not the language.

In short, TIBET helps you keep your code organized, maximizes reuse, minimizes
design limitations, and does it all without requiring new languages, new
compilers, new tools, or, most importantly, new developers.

<br/>

---

<a href="https://www.w3.org"><img alt="W3C" src="./images/w3c.png" height="110px" width="150px"/></a>

<a name="uris" href="#"></a>
### URIs

coming soon...

See also: <a href="TIBET-URIs">TIBET URIs</a>

<br/>

---

<img alt="Responders" src="./images/responders.png" height="128px" width="128px"/>

<a name="responders" href="#"></a>
### Responder Chains

coming soon...

See also: <a href="TIBET-Signaling#responderoverview">TIBET Signaling</a>

<br/>

---

<img alt="Testing" src="./images/precision.png" height="128px" width="128px"/>

<a name="ootest" href="#"></a>
### Object Testing

To our knowledge no JavaScript testing frameworks test from an object-oriented
perspective except TIBET. We think the implications of that oversight are pretty
big.

- You lose the ability to fully test inheritance and composition effects.
- Your tests quickly become "detached" from any specific target object(s).
- Your test coverage figures may not reflect testing as much as touching.
- Testing tends to become an independent process, not an immersive one.

TIBET's overcomes these problems by focusing on testing objects (which in TIBET
also means testing tags and hence "pages" since pages in TIBET are just tags).

###### Inheritance/Trait Testing

The fundamental guarantee of object-oriented languages is that instances of a
type should behave consistently with instances of its supertypes. This implies
tests you write for your supertype should pass for instances of any subtype of
that type. If they don't then you've created a subtype that violates the
guarantee. Only OO-aware tests can detect that.

###### Detached Tests

In TIBET your tests are always associated with an object, typically a type,
prototype, or method, which is the subject of the test. TIBET's test definition
API makes it impossible to have tests that aren't attached to a specific target.

Through TIBET reflection you can ask an object for its tests and it can
give you the list. Leveraging reflection in this fashion has several powerful
implications:

- You can ask any object to run its tests. Every object can have 0-N suites.
- An object can ask for inherited tests and run them in addition to its own.
- TIBET's tools can tell you which objects have tests (aka test coverage).

###### Test Coverage

Most coverage analysis tools directly or conceptually wrap each function in your
code to capture call information. Unfortunately, simply knowing your tests
indirectly called a function doesn't mean that function has been _tested_, only
that it's been _touched_.

In TIBET you associate tests with objects and JavaScript functions (and
hence methods) are objects. The result is TIBET lets you assign tests directly
to the functions they test. Reflection then tells you whether a specific
function has tests. Coverage statistics in TIBET are based not on whether
something was called but _whether you actually wrote tests for it_.

###### Immersive Testing

True test-driven development, a write-failing-tests-first approach, can be a
challenge for many teams and developers to use effectively.

TIBET instead encourages a "test early, test often" approach we think of as
"test-backed development" by supplying Sherpa-based tooling to support
interactive testing.

**You can test objects in the Sherpa just by selecting them via the Halo or
Inspector and asking to run their tests**.

<img alt="Halo Testing" src="./images/testing_halo.png" height="auto" width="80%"/>

From the Sherpa you can add, edit, and run tests across your application or
against a specific target object, allowing you to work iteratively through a
cycle of creating new tags, adding new tests, and running those tests as you
work top-down through your application.

<br/>

---
# Summary

If you made it this far you've hopefully recognized some of the problems TIBET
was built to solve and had a chance to explore a few of its business and
technical "Good Parts".

We'd like to invite you to take the next step and <a
href="https://github.com/TechnicalPursuit/TIBET#installation">install TIBET</a>
and experience the difference TIBET's good parts can make for yourself. We think
you'll love it.


<img alt="The Pup" src="./images/thepup.jpg" width="20%" height="20%"/>

As always, <a href="http://www.technicalpursuit.com/contact.xhtml">contact us</a> for more information, or to discuss how we can assist you.
