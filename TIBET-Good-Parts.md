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
discussing their challenges not one has mentioned things like "callbacks are
complicated", "we need better vararg syntax", or "everything would be fine if
JavaScript just had modules".

In fact, without exception they almost never mention _technical_ issues at
all. On the other hand, _every single one_ has said one thing loud and clear:
"Hiring good JavaScript programmers is impossible".

At first we just nodded in sympathy and kept building TIBET v1 through
v3, frameworks that required, you guessed it, skilled JavaScript developers
to use. And then we face-palmed and started work on TIBET 5.

Today every aspect of TIBET, from the CLI to client to Sherpa, supports what we
call the "authoring pyramid".

The idea behind the authoring pyramid is simple: align the skill requirements
for TIBET development with the natural distribution of HTML/CSS, application,
and framework developers in the web. In other words, make it so 80% of the work
is done in markup, 80% of what's left by component builders, and the final
4% by framework coders.

The authoring pyramid scales development and reduces risk by acknowledging a
simple fact: there aren't enough skilled JavaScript developers to build
everything using JS...and there never will be.

If a framework choice focuses all your hiring effort on finding
scalable numbers of JavaScript developers that choice will actually _add risk_
to your projects over time. Staffing is getting harder, not easier.

Frameworks that form part of an à la carte strategy, frameworks that focus
development on JavaScript as the primary authoring language, and
unsupported frameworks each do it in different ways but they all increase demand
for skilled JavaScript coders, increasing your hiring challenge and your
risk.

If you're detail-oriented and focus on TIBET's technical features you'll see a
tag-centric IDE,  a tag-based object shell, a nested tag-processing system. Look
deeper and you'll see unified routing and event handling, classical OO, traits,
portable function primitives. If you zoom out however, what you're
really seeing are the layers of TIBET's authoring pyramid, a
consciously designed solution to <a
href="http://ajaxian.com/archives/ajax-experience-day-2-keynote-from-scott-dietzen-zimbra">"the
biggest AJAX problem"</a>...staffing.

<br/>

---

<img alt="Markup First" src="./images/authoring.png" height="128px" width="128px"/>

<a name="markupfirst" href="#"></a>
### Markup First

At last count there were between 45 and 50 billion-with-a-b web pages. Imagine
that; in the last 25 years humanity has collectively authored literally Billions
of pages. Imagine if, instead of using HTML, they all had to be authored by
writing JavaScript with modules, classes, descriptors, inline templates. How
fast do you think the web would have grown? Would it even be the web we know
today?

Now think about the millions of applications running all over the
world. Front-office and back-office applications written in VB, Delphi,
PowerBuilder, C++, Java; each needing to find its way onto the web. Is it
"scalable" to do that work relying on, no, _requiring_ JavaScript
coding? Putting JavaScript first? We don't think so.

TIBET is markup-first in part to answer a fundamental question facing web
developers: how are we going to build all those applications? Those literally
millions of applications? In JavaScript? Or in markup?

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

Shifting the emphasis from coding to combining is what markup-first is all about.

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
has to conform to your coding standards, pass your test suite, and so on.

TIBET is designed to both support and leverage the differences between
APP and LIB code. A concrete example is how TIBET approaches loading your
application.

Because LIB code is public there's little risk in loading LIB before your users
successfully log in. Because LIB code rarely changes it can use browser
application cache more effectively. To take advantage of these unique features
of LIB code TIBET's loader uses a "two phase" approach.

TIBET's phase one process loads LIB. Phase two loads APP. Because LIB is
relatively static TIBET lets you put it in application cache via `tibet
appcache`. Because LIB is rarely private TIBET also allows you to specify
"parallel booting" where phase one loads while the user is being presented with
your login or splash page. Phase two only loads with a successful login.

The result of two-phased parallel loading is that users load LIB in the
background from appcache, dramatically reducing network load and making
perceived LIB load times approach 0. When the user logs in the only code they
"wait" for is APP, a much smaller package.

This is just one example of the value of recognizing and leveraging the unique
differences between APP and LIB code, a mindset we believe is unique to TIBET.

<br/>

---

<img alt="Immersive" src="./images/sherpa.png" height="128px" width="128px"/>

<a name="immersive" href="#"></a>
### Immersive & Immediate

coming soon...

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

