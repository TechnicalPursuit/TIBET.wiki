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

At first we just shook our head in sympathy and kept building TIBET v1 through
v3, frameworks that required, you guessed it, skilled JavaScript developers
to use. And then we face-palmed and started work on TIBET 5.

Every aspect of TIBET, from the CLI to client to Sherpa, supports what we call
the "authoring pyramid".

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

At last count there were between 45-50 billion-with-a-b web pages. Imagine that;
in the last 20 years humanity has collectively authored literally Billions of
pages. Now imagine instead of using HTML they all had to be authored by writing
JavaScript with property descriptors and embedded templates? How fast do you
think the web would have grown? Would it even be the web we know today?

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


<br/>

---

<img alt="APP vs. LIB" src="./images/balance.png" height="128px" width="128px"/>

<a name="separated" href="#"></a>
### APP vs. LIB

coming soon...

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

coming soon...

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






