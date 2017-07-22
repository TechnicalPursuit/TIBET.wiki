<img alt="TheGoodParts" src="./images/tibet.png" height="128px" width="128px"/>

---

With a product as <a
href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">comprehensive</a> as
TIBET it can be easy to lose sight of the forest for the trees, to miss the
larger picture of what makes TIBET truly compelling.

With that in mind, we
present "TIBET: The Good Parts&#8482;", our nod to <a target="_blank"
href="http://shop.oreilly.com/product/9780596517748.do">the unofficial bible of
JavaScript coding</a>, the book we wish we'd had back in 1997.

##### From a business perspective TIBET:

- creates a scalable "authoring pyramid" for development teams,
- focuses on markup-first authoring with full XML standard support,
- separates application and library concerns in a structured fashion,
- removes impediments to immersive, immediate development workflows,
- is open-source and fully-supported by a single vendor.

##### From a technical perspective TIBET:

- leverages a unique code frame, facilitating hot patching and much more,
- exceeds TypeScript and ES6 in inheritance, composition, and reflection,
- focuses coding on Tags, Signals, and URIs, reducing conceptual clutter,
- simplifies routing, event handling, and exception handling via responders,
- focuses interactive unit and integration testing at the object level.

<br/>


---
# Business
---

<img alt="Authoring Pyramid" src="./images/pyramid.png" height="128px" width="128px"/>

<a name="pyramid" href="#"></a>
### The Authoring Pyramid

Over the years we've spoken with dozens of development leads and decision
makers about the issues they face with their web development projects. In
discussing their challenges they never tend to focus on things like "callbacks
are complicated", "we need better vararg syntax", or "everything would be fine
if JavaScript just had modules".

In fact, without exception they almost never mention _technical_ issues at
all. On the other hand, they almost universally complain in various ways about
a single consistent issue: "Hiring good JavaScript programmers is impossible".

At first we just nodded in sympathy and kept building versions of TIBET that,
you guessed it, required skilled JavaScript developers to use. And then we
face-palmed and started work on TIBET 5.

TIBET 5, from the CLI to Client to Sherpa, is designed to support an "authoring
pyramid".

The idea behind the authoring pyramid is simple: *align the skill requirements
for TIBET development with the natural distribution of HTML/CSS, application,
and framework-level skills in the web*.

In concrete terms TIBET is designed to support teams of application assemblers
who work primarily in markup via TIBET's tag-based component system. Those teams
are backed up by a much smaller team building out components for your needs.
Your component developers are in turn supported by the developers behind TIBET,
the team maintaining and evolving the framework layer to meet your needs.

If you're detail-oriented and focus on TIBET's technical features you'll see a
tag-focused IDE,  a tag-based object shell, a nested tag-processing system. Look
deeper and you'll see unified routing and event handling, classical OO, traits.
Below that hundreds of portable function primitives. If you zoom out however,
what you're really seeing are the layers of TIBET's authoring pyramid, a
consciously designed solution to <a
href="http://ajaxian.com/archives/ajax-experience-day-2-keynote-from-scott-dietzen-zimbra">"the biggest AJAX problem"</a>...staffing.

<br/>

---

<img alt="Markup First" src="./images/authoring.png" height="128px" width="128px"/>

<a name="markupfirst" href="#"></a>
### Markup First

At last count there were between 45 and 50 billion-with-a-b web pages. Imagine
that; in the last 25 years humanity has collectively authored literally Billions
of pages. But imagine if, instead of using HTML, all of it had required
authoring in JavaScript with modules, classes, fat-arrow functions, and JSX. How
fast do you think the web would have grown?

Now think about the millions of applications running all over the
world. Front-office and back-office applications written in VB, Delphi,
PowerBuilder, C++, Java; each trying to find its way onto the web. Is it
"scalable" to plan that work relying entirely on a JavaScript-centric approach?

We think the only scalable solution to the problem of web application
development puts markup first, just as the web intended. Markup _augmented_ by
JavaScript, not authored in it.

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

Eliminating JavaScript as the primary authoring language for applications and replacing it with markup-based components you compose and combine is what we mean by markup-first.

After all, as we like to say, **"We write JavaScript so you don't have to&#8482;."**

<br/>

---

<img alt="APP vs. LIB" src="./images/balance.png" height="128px" width="128px"/>

<a name="separated" href="#"></a>
### APP vs. LIB

Unless you're building your entire application from scratch there are at
least two codebases making up your final deliverable: code you write
(APP), and code you get from outside sources (LIB).

These two codebases have a lot of differentiating attributes. APP code changes
with every edit your developers make. LIB code changes only when you
upgrade. APP code has potentially sensitive information in it such as
REST endpoints. LIB code has no connection to your organization. APP code
has to conform to your coding standards, pass your test suite. LIB
code has its own standards, its own build requirements. These differences
present both challenges and opportunities.

TIBET is designed to both support and leverage the differences between
APP and LIB code. A concrete example is how TIBET approaches loading your
application.

Because LIB code is public there's little risk in loading LIB before your users
successfully log in. Because LIB code rarely changes it can use browser
application cache more effectively. To take advantage of the unique features
of LIB code TIBET's packager builds separate APP and LIB bundles, TIBET's
`appcache` command focuses on LIB code, and TIBET's loader works in two phases.

During phase one TIBET loads LIB from appcache while the user is entering their
username and password. There's virtually no network overhead and no appearance
to the user of waiting. Once the user has logged in the loader fetches and
loads the APP bundle. Current versions do this over the wire. Future releases
will support pinning APP in local storage to eliminate network overhead.

Looking at APP and LIB code separately and tooling for that has allowed TIBET to
load relatively large code and resource bundles with virtually no perceived wait
time by the end user.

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
capable of supporting immediate editing and adjustment.

Drawing inspiration from the immersive world of Smalltalk development we created
our IDE, the Sherpa&#8482;, using TIBET itself. The Sherpa is specifically
designed to take advantage of the dynamic nature of HTML/XML, CSS, and
JavaScript as well as TIBET reflection to speed development.

Unlike the trend in recent frameworks toward technologies you have to wait to
compile and reload (TypeScript, JSX, etc.) the Sherpa lets you edit, apply,
revert, refresh, or save changes you make on either side of the wire without
compiling, reloading, or losing your development context.

Instead of writing code, compiling it, loading it, and only then seeing it for
the first time, TIBET you build top-down, from the markup in, literally letting
you create new tags out of thin air, adding structure, style, and behavior
without a single pause or interruption of your flow.

Want to create a new component out of markup already in the page? Select it in
the Sherpa and ask TIBET to create a new tag from the selection. It's that
simple.

With the Sherpa you work top-down, markup-first, from prototype-to-production.
It's an unprecedented level of productivity. No compilers. No build chains. No
reloads. Just results.


<br/>

---

<img alt="Supported" src="./images/support.png" height="128px" width="128px"/>

<a name="supported" href="#"></a>
### Supported Open Source

There's no shortage of open source frameworks, libraries, and modules competing
for attention in the JavaScript market. The `npm` site claims there are over
500,000 unique packages. With all that apparent choice it's surprising how
little real choice there is in terms of _supported_ packages.

As a company that has spent almost 20 years building enterprise web applications
we know how important SLA-backed support can be for mission-critical projects.

We're proud to offer support packages for TIBET that have no incident limits,
tokens, credits, off-hours, or other limitations. The only choice you have to
make is what response time to you need, anything from a 72-hour safety net
package to a 1-hour production response package.

Whatever your project, if you're using TIBET we've got your back.

<br/>

---
# Technical
---

<img alt="Code Frame" src="./images/hook_file.png" height="128px" width="128px"/>

<a name="codeframe" href="#"></a>
### Code Frame

coming soon...

<br/>

---

<img alt="OO" src="./images/oo.png" height="128px" width="128px"/>

<a name="ootraits" href="#"></a>
### OO + Traits

coming soon...

<br/>

---

<img alt="Tags and URLs" src="./images/blocks.png" height="128px" width="128px"/>

<a name="semantics" href="#"></a>
### Tags & URLs

coming soon...

<br/>

---

<img alt="Responders" src="./images/responders.png" height="128px" width="128px"/>

<a name="responders" href="#"></a>
### Responder Chains

coming soon...

<br/>

---

<img alt="Testing" src="./images/precision.png" height="128px" width="128px"/>

<a name="ootest" href="#"></a>
### Object Testing

coming soon...

<br/>

