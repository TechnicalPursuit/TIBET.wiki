<img alt="TheGoodParts" src="./images/tibet.png" height="128px" width="128px"/>

---

With a product as unique and <a
href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">comprehensive</a> as
TIBET it can be easy to miss the forest for the trees, to overlook the
big picture view that makes TIBET truly compelling.

With that in mind, we
present "TIBET: The Good Parts&#8482;", a nod to <a target="_blank"
href="http://shop.oreilly.com/product/9780596517748.do">the unofficial bible of
JavaScript</a>, and a summary of what we believe helps set TIBET apart.

##### From a business perspective TIBET:

- creates a scalable "authoring pyramid" for development teams,
- focuses on markup-first authoring with full XML standard support,
- separates application and library concerns in a structured fashion,
- removes impediments to immersive, immediate development workflows,
- is open-source and fully-supported by a single vendor.

##### From a technical perspective TIBET:

- leverages a unique code frame to isolate UI operations from code/data,
- exceeds TypeScript and ES6 in inheritance, composition, and reflection,
- focuses coding on Tags, Signals, and URIs, reducing conceptual clutter,
- simplifies routing, event handling, and exception handling via responders,
- focuses interactive unit and integration testing at the object level.

<br/>

<a name="business" href="#"></a>

---
# Business Good Parts

We strongly believe TIBET is your best choice for enterprise-class web
development.

A lot of web frameworks have arisen because someone needed to scratch a
technical itch, but having great technology doesn't guarantee being
good for your business.

We built TIBET to solve the business problems we've run into during our now
20-year-long journey building desktop-class web applications. Yes, TIBET has
some <a href="#technical">cool technology</a>, but that technology was created in
service to the five business-focused ideas below.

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

If you can hire 80% of your team from a pool with solid markup/CSS and a
bit of JS thrown in and the rest need to be component developers but not gurus,
ninjas, or rockstars you've just reduced the #1 risk to your projects -- the
inability to staff them.

If you're detail-oriented and focus on TIBET's technical features you'll see a
tag-driven IDE,  a tag-based object shell, a nested-tag subsystem, full XML
support. Look deeper and you'll see signal-driven routing, signal-driven state
machines, signal-driven exception handling, classical OO. Even deeper you'll see
hundreds of function "primitives" providing platform isolation and API
consistency. These things may appear separate, but they're not.

At a macro level you're seeing the individual parts of a set of consciously
designed layers of tags, objects, and functions; distinct levels of
authoring abstraction in TIBET's authoring pyramid.

<br/>

---

<img alt="Markup First" src="./images/authoring.png" height="128px" width="128px"/>

<a name="markupfirst" href="#"></a>
### Markup First

At last count there were between 45 and 50 billion-with-a-b web pages. Imagine
that. In the last 25 years humanity has collectively authored literally Billions
of pages. But imagine if, instead of using HTML, all of it had required
authoring in JavaScript with modules, classes, fat-arrow functions, and JSX. How
fast do you think the web would have grown?

Now think about the millions of applications running all over the
world. Front-office and back-office applications written in VB, Delphi,
PowerBuilder, C++, Java; each trying to find its way onto the web. Is it
"scalable" to plan that work with a JavaScript-centric approach?

We think the only scalable solution to the problem of web development puts
markup first, just as the web intended. Markup _augmented_ by JavaScript, not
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
markup-based components you compose and combine is what we mean by markup-first.

After all, as we like to say, **"We write JavaScript so you don't have to&#8482;."**

Why XML? Well, first of all, there are a lot of existing standards expressed in
XML. A lot of legacy services that could potentially be used as-is either for
direct rendering or data binding without having to alter them in any way. That
saves precious time and resources.

A little-known fact is that modern browsers support rendering XML, meaning
you can take XML, inject it into the page, and style it with CSS. So if that's
possible why convert it to JSON, send it over the wire, and template it back
into...uh...markup. Seemed like an awful waste of resources to us. If you have
XML services why rebuild them? Why not just call on them and either directly
render their results or use them as-is to bind to your UI.

TIBET is, to our knowledge, the _only_ client framework that fully supports XML,
including namespaces and XML-based standards like XPath, XML Schema, and XMPP.

What business value does that serve?

- TIBET tags are namespaced so you can share and reuse without naming conflicts.
- XPath binds your UI directly to XML nodes, eliminating JSON data conversion.
- XML Schema can validate your templates, user input, or client/server protocol.
- XMPP lets you build live chat and cross-client distributed event notification.

If you're going to do markup-first it should be _standards-based_ markup. With
that in mind TIBET supports an unmatched set of <a
href="TIBET-Standards">industry standards</a> for web development.


<br/>

---

<img alt="APP vs. LIB" src="./images/balance.png" height="128px" width="128px"/>

<a name="separated" href="#"></a>
### APP vs. LIB

Unless you're building your application from scratch there are two codebases
making up your final deliverable: code you write (APP), and code you get from
outside sources (LIB).

These two codebases have a lot of differentiating attributes. These differences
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

Looking at APP and LIB code separately and tooling for that has allowed TIBET to
load relatively large code and resource bundles with virtually no perceived
wait time. The result is that typical arguments that "smaller is better" get
turned on their head. With TIBET's approach you can rely on more shared code
that's supported by the vendor without a performance penalty.

This is just one example of the value of recognizing and leveraging the unique
differences between APP and LIB code, a mindset we believe is unique to TIBET.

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
letting you create new tags out of thin air, adding structure, style, and
behavior without a single compile or reload interruption.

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

As you probably know, there are a staggering number of open source web
frameworks, a handful of supported web frameworks, and not much overlap between
those sets.

We're proud to say TIBET is part of a very exclusive club: supported Open Source.

As a company that has spent almost 20 years building web applications for large
enterprises and government entities we know how important things like source
code escrow and SLA-backed support can be for mission-critical projects.

To address source code escrow concerns and support the general Open Source
community, all of TIBET's source code is licensed under an OSI-approved Open
Source license.

In addition, we're proud to offer support packages for TIBET that have no
incident limits, credits, or off-hours. The only choice you have to make is what
response time you need, anything from a 72-hour safety net package to a
1-hour production response package.

When you submit a GitHub issue from a GitHub ID associated with your support
package the clock starts ticking. We'll get back to you within the time frame
your package specifies. If we need to escalate or take the conversation offline
we'll do that at no addition charge.

Whatever your project, if you're using TIBET we've got your back.

<br/>

<a name="technical" href="#"></a>

---
# Technical Good Parts

TIBET breaks new ground in a lot of areas, the most visible of which is probably
TIBET's immersive development environment, the Sherpa. We could spend an entire
book on the Sherpa's current features...and another on the features we have
planned for it over the coming year...but those are topics for another time.

Here we outline five of the less visible technologies in TIBET, a few of the
hidden gems which truly differentiate TIBET from all other web frameworks.

---

<img alt="Loader" src="./images/hook_file.png" height="128px" width="128px"/>

<a name="loader" href="#"></a>
### The Loader

coming soon...

See also: <a href="TIBET-Loader">The TIBET Loader</a>

<br/>

---

<img alt="OO" src="./images/oo.png" height="128px" width="128px"/>

<a name="ootraits" href="#"></a>
### OO + Traits

coming soon...

See also: <a href="TIBET-OO">TIBET OO</a>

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

coming soon...

See also: <a href="TIBET-Testing">TIBET Testing</a>

<br/>

