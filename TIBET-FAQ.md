<img alt="FAQ" src="./images/questions.png" height="128px" width="128px"/>

If you've got a question about TIBET this is a good place to start.

If you don't see what you need here:

- visit the Technical Pursuit <a
  href="http://www.technicalpursuit.com">web site</a>,<br/>
- scan the TIBET wiki <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki">home page</a>,<br/>
- search the <a target="_blank"
href="https://groups.google.com/forum/#!forum/tibetjs">tibetjs group</a>,<br/>
- contact us via <a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20have%20a%20question%20about%20TIBET...%0A%0A%0AThanks!%0A%0A">email</a>.

We'll try to get you an anwser as quickly as possible.

---

<a name="toc" href="#"></a>
# contents

#### [Decisions, Decisions](#decisions)
- [Why TIBET? Why not {{some\_other\_framework}}?](#whytibet)
- [Is TIBET right for my project?](#rightforme)
- [How big is TIBET?](#howbig)
- [How fast does TIBET load?](#howfast)
- [What platforms does TIBET support?](#platforms)
- [Does TIBET integrate with other libs?](#otherlibs)
- [Does TIBET run on mobile devices?](#mobile)
- [Does TIBET require plugins (Flash etc)?](#plugins)
- [Do I have to use the TIBET Data Server (TDS)?](#tds)

#### [Getting Started](#starting)
- [How do I install TIBET?](#installing)
- [Are there tutorials for TIBET?](#tutorials)
- [Where are the API docs?](#apidocs)

#### [CouchDB](#couchdb)
- [Why CouchDB? Why not {{xyz}}?](#whycouch)
- [Can I use TIBET with {{xyz}} instead of CouchDB?](#otherdbs)
- [How do I create a TIBET+CouchDB project?](#howtocouch)
- [Do you offer CouchDB support?](#couchsupport)

#### [Licensing](#licensing)
- [What license does TIBET use?](#whatlicense)
- [Is TIBET Open Source?](#opensource)
- [Is TIBET free (as in beer) ?](#free)

#### [Support](#support)
- [What kind of support do you offer?](#supporttypes)
- [Is there phone support?](#phone)
- [How do I file a support ticket?](#supportticket)

#### [Other](#other)
- [What is your business model?](#business)
- [Why did you call it TIBET?](#whyname)
- [What is that logo?](#logo)

---

<a name="decisions" href="#"></a>
# Decisions, Decisions

<a name="whytibet" href="#"></a>
### Why TIBET? Why not {{some\_other\_framework}}?

<a href="TIBET-Good-Parts">TIBET has some truly unique Good
Parts...</a>particularly for business applications.

Most frameworks miss the mark because they don't focus on the _business
problems_ associated with large-scale web development: **staffing, stability,
and support**.

##### TIBET directly addresses <a href="http://ajaxian.com/archives/ajax-experience-day-2-keynote-from-scott-dietzen-zimbra">"the biggest AJAX problem"</a> (staffing):

- TIBET's <a href="TIBET-Good-Parts#pyramid">authoring pyramid</a> helps align the skill requirements for TIBET development with the natural distribution of UI, application, and framework skills in the web.

- TIBET's <a href="TIBET-Tag-System">tag-based authoring</a> supports an 80%-20% markup-to-code balance.

- TIBET's <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki#sherpa">immersive
IDE</a> enables graphical, top-down, tag-centric development.

Each of these elements work to reduce your dependence on JavaScript, replacing
it with a more scalable markup-first approach that's easier to hire and train
for.

##### TIBET saves you from <a target="_blank" href="https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f#.qdk718ex5">the pain of à la carte JavaScript development</a> (stability):

Selecting, blending, and managing a custom client stack requires time, effort,
and a skilled development team; something that creates more staffing pressure.
But à la carte development also contributes to another business
problem...platform instability.

- TIBET provides <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">the web's most
comprehensive client stack</a>, eliminating in-house custom stack creation and
the requirement to maintain that stack over time.

- A <a href="https://github.com/TechnicalPursuit/TIBET/wiki#server">full suite
  of server components</a> supports projects open to a Node.js solution and
further simplifies your overall stack requirements.

- The <a href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Command-Line">`tibet` command</a> handles reflection, testing, building, deploying, and more, giving you a powerful tool chain that will remain stable over time.

With TIBET you have a platform specifically designed to provide a stable
foundation _over time_; a platform that originated in the IE4/Nav4 era and
still runs today. That's stability.

##### TIBET is open source and <a target="_blank" href="http://www.technicalpursuit.com/support.xhtml"> fully supported by the vendor who built it</a> (support):

Many of today's prominent frameworks are essentially unsupported. They're
popular, powerful, and authored by prominent companies, but there's a catch.

The catch is the core business for these companies is not frameworks. They don't
"back them" as much as they "authored them". As a result they're free to abandon
them, and you. A perfect example is the Angular1 to Angular2 "transition", a
change so dramatic it effectively stranded Angular1 projects on a framework that
will now only fade over time.

In the past ten years Yahoo! has walked away from both YUI and Mojito. Google
has offered up GWT, Closure, Dart, Polymer, Angular and Angular2+. With
WebAssembly on the horizon there'll be even more churn as these companies
compete in their core businesses.

Technical Pursuit Inc. is different. Our only business since 1999 has been the
design and development of business web applications and tools. TIBET has been a
part of that focus the entire time, with APIs that are virtually unchanged over
the past decade.

As a company that has spent almost 20 years building web applications for large
enterprises and government entities we know how important things like API
stability, source escrow, and SLA-backed support can be for mission-critical
projects.

To support the general Open Source community and address basic code escrow
concerns all of TIBET's source code is licensed under an OSI-approved Open
Source license.

In addition, we're proud to offer <a target="_blank"
href="http://www.technicalpursuit.com/support.xhtml">support packages</a> for
TIBET with no incident limits, credits, or off-hours. The only choice you have
to make is what response time you need, anything from a 72-hour safety net
package to a 1-hour production response package.

Whatever your project, if you're using TIBET we've got your back.

<a name="rightforme" href="#"></a>
### Is TIBET right for my project?

Does your project application require users to log in? Is it a back-office
app? A desktop-class app? A single-page app? One of numerous applications you
need to port to the web? Does it rely on XML-based services or data? Are you
struggling to staff up?

If you answered 'yes' to one or more of those questions we invite you to <a
href="https://github.com/TechnicalPursuit/TIBET#installation">install TIBET</a>
and apply it to a pilot project. We think you'll love it.

TIBET is not a silver bullet. If you're exclusively targeting phones we'd
recommend you consider frameworks that are focused on mobile development. We'd
hate for you to use TIBET for something it's not optimized for and end up
unhappy with the result.

If you're targeting the desktop, laptops, Chromebooks, and/or modern tablets
TIBET should work effectively and provide a good balance between performance and
productivity.

We built TIBET for business applications, applications users run as their
primary task, applications whose users depend on the keyboard and often
disregard the mouse, applications in service for years, applications with dozens
or hundreds of screens, applications targeting desktops, laptops, Chromebooks,
and modern tablets.

If that sounds like your project we think **TIBET is your best business
solution.**

<a name="howbig" href="#"></a>
### How big is TIBET?

Why do you ask? ;)

Most people ask about framework size because accepted web dogma holds that the
larger the framework the worse the user experience. Bigger -> Slower -> Worse.

With TIBET we like to make sure we're <a class="external"
href="https://uxdesign.cc/are-you-solving-the-right-problem-209cbf90d783">solving
the right problem</a> though, so we dug a bit deeper and "questioned the
question" as we like to say.

Instead of simply assuming TIBET had to be "as small as possible" we asked why
small mattered. And asked why a few times after that. What we found was
smaller is essentially shorthand for "needs to load fast enough the user won't
hit the back button".

So we solved the user-perceived load time problem.

For TIBET's target applications, desktop-class applications that typically
require a login, user-perceived load time is effectively 0ms. In all other cases
TIBET provides smooth load progress feedback to the user. Oh, and your
applications can run offline. Problem solved.

Here's the right question in our minds...

Now that you know the size of the library doesn't have to impact user-perceived
startup times do you still think smaller is better?

We think a larger more powerful toolkit helps you work through your development
backlog faster; that applications you can build out of 80% library and 20%
custom code are easier to create and maintain than applications that are 20%
library and 80% custom code.

How big is TIBET?

Big enough :).

<a name="howfast" href="#"></a>
### How fast does TIBET load?

**TIBET uses a unique two-phase loader. TIBET library code loads from appcache
in the background and your application-specific code loads on login success**.
The result is user-perceived load times for the TIBET library approaching 0ms.

Work is underway to optimize application-specific resource loading in a similar
fashion, further reducing user-perceived load time and avoiding the trap where
you artificially limit your application over worries about load times.

TIBET's unique design also means **code loads and parses a single time
during application startup regardless of how many times you redraw the UI
frame**.

As to specific times for the TIBET library...they vary. TIBET's packaging and
rollup logic allow you to configure the modules you need, whether you want them
to load on startup or at different phases of application execution, how minified
they should be, etc.

To give you an answer that's as close to what you're probably asking though,
TIBET's "base" package in current untrimmed, untuned form loads subsecond on
Safari, in the 1-1.5 second range on Chrome, and in the 2-second range on
Firefox. Again, these times happen in parallel with your user entering their
login credentials and waiting for server authentication.

If you're working as a developer and loading the entire TIBET library, Sherpa,
and test suite you may see startup times in the 5-10 second range. Keep in mind
that in this scenario you're a) loading every available type and tag in
uncompressed and fully-commented form to support dynamic development, b) loading
a full IDE and all its code and resources, c) loading your application _inside_
that IDE. In this case it's more apples-to-apples to compare TIBET startup
times to those for other interactive IDEs, not those of web applications.

<a name="platforms" href="#"></a>
### What platforms does TIBET support?

#### TIBET Client:

We've engineered TIBET 5.x to focus exclusively on modern HTML5 browsers:

- Chrome
- Safari
- Firefox
- Electron
- PhantomJS 2.x

TIBET does not currently support Brave, Opera, Internet Explorer, or Edge.

#### TIBET Sherpa:

TIBET Sherpa is currently supported only on Google Chrome.

Support is planned for Safari, Firefox, and Electron shortly.

#### TIBET Server (and friends):

The TDS, TWS, and CLI are supported on MacOS and common Linux variants.

TIBET's server components and CLI are currently being ported to Windows and we
expect that work to be complete by year-end.


<a name="otherlibs" href="#"></a>
### Does TIBET integrate with other libs?

Yes, but it's largely unnecessary.

TIBET includes hundreds of function primitives and object-oriented types
which work together in a fully-integrated client-side stack, eliminating the
need for reverting to a costly and time-consuming à la carte approach to your
development.

In addition, TIBET already embeds jquery's `Sizzle` engine and several other
leading libraries such as `bluebird`, `d3`, `forge`, `sinon`, and `syn` while
maintaining API isolation so we can update, evolve, and integrate new modules
without impacting your development APIs over time.

If you feel there's a missing feature we'd encourage you to
<a target="_blank" href="https://github.com/TechnicalPursuit/TIBET/issues">file
a feature request</a>. That way the entire community can benefit from a
fully-integrated and supported module.

<a name="mobile" href="#"></a>
### Does TIBET run on mobile devices?

Yes, provided the device has a compliant HTML5 browser implementation; HOWEVER,
we've done no testing or tuning to ensure your mobile experience will be a
positive one.

Our focus to this point has been on desktops, laptops, and Chromebook-class
hardware, hardware optimized for data entry, not data consumption.

We'll be looking at packaging and tuning for mobile more closely beginning in 2018.

<a name="plugins" href="#"></a>
### Does TIBET require plugins (Flash etc)?

No. TIBET is 100% Pure JavaScript.

<a name="tds" href="#"></a>
### Do I have to use the TIBET Data Server (TDS)?

No. TIBET is 100% server-agnostic, so much so you can run it without _any_
server.

The <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Server">TIBET Data
Server (TDS)</a> is
an option for projects without an existing investment in server technology or
those looking to migrate to Node.js. The TDS also offers advanced
development features for projects taking advantage of the <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Sherpa">TIBET
Sherpa</a>, our IDE.

<a name="starting" href="#"></a>
# Getting Started

<a name="installing" href="#"></a>
### How do I install TIBET?

You can install TIBET via either `npm` or `git` depending on your needs. Full
instructions for installing TIBET can be found in the <a target="_blank" href="http://github.com/TechnicalPursuit/TIBET#installation">TIBET README</a>.

<a name="tutorials" href="#"></a>
### Are there tutorials for TIBET?

The <a
target="_blank" href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Quickstart-Guide">TIBET Quickstart Guide</a> will get you up and running in minutes.<br/>

More tutorial documentation is available from the <a href="http://github.com/TechnicalPursuit/TIBET/wiki#tutorials">TIBET Wiki</a>.

<a name="apidocs" href="#"></a>
### Where are the API docs?

API documentation for TIBET is generated on-the-fly by the TIBET runtime system.
This up-to-the-minute documentation is accessible via both the TIBET CLI and
Sherpa. TIBET's tools will also generate API documentation for your application
code provided you follow TIBET's coding standards with respect to comment
placement and format.

The `tibet apropos` and `:apropos` commands let you query for functionality
related to one or more terms. These are a good starting point.
```
tibet apropos <topic>
```

The `tibet reflect` and `:reflect` commands let you focus on a particular
object or method, or reflect across the currently loaded code.
```
tibet reflect [<target>]
```

<a name="couchdb" href="#"></a>
# CouchDB

<a name="whycouch" href="#"></a>
### Why CouchDB? Why not {{xyz}}?

First, let's point out that TIBET is not limited to use with CouchDB.

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. If you're using the TDS you have built-in access to a
LevelUP-compatible interface which allows you to leverage a number of
<a target="_blank"
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">storage
backends</a>.

As to why we _prefer_ CouchDB and optimized TIBET for use with CouchDB? **REST and Replication.**

CouchDB has native HTTP support and native JSON data transport. That makes it a
perfect high-performance REST server, the kind of server optimized for a
framework like TIBET.

Native HTTP support lets us access CouchDB directly from the client, from the
TDS, from the TIBET CLI, from curl, or other HTTP-compatible tools without extra
overhead.

CouchDB's replication protocol lets us easily sync data between the client
(TIBET includes `pouchdb` integration), the TDS, CouchDB instances, and any
other component implementing that protocol.

Built-in change notification via the CouchDB changes feed lets us support
collaborative real-time applications through TIBET's built-in signaling and data
binding features and helped us create the TIBET Workflow System.

No other storage product currently offers us that level of power and flexibility.

<a name="otherdbs" href="#"></a>
### Can I use TIBET with {{xyz}} instead of CouchDB?

Absolutely!

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. LevelUP-compatibility is built in to help make
integration with other storage servers easier to manage.

<a name="howtocouch" href="#"></a>
### How do I create a TIBET+CouchDB project?

Type the following, replacing {{appname}} with your desired project name:

```
tibet clone {{appname}} --dna couch
```

<br/>
See the <a
target="_blank" href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-CouchDB">TIBET+CouchDB</a> guide for a complete overview of TIBET+CouchDB.

<a name="couchsupport" href="#"></a>
### Do you offer CouchDB support?

Yes and no. We use CouchDB ourselves both with and without TIBET so we have some
experience with CouchDB. That said, our support is officially limited to use of
TIBET, not CouchDB. If you have a <a target="_blank"
href="http://www.technicalpursuit.com/support.xhtml">support contract</a> we'll
obviously do what we can to help you be successful with your project.

CouchDB support will be implied for customers of our planned Cloud service, <a href="TIBET-Summit">TIBET Summit&#8482;</a>. Details of that support are still being worked out.

<a name="licensing" href="#"></a>
# Licensing

<a name="whatlicense" href="#"></a>
### What license does TIBET use?

TIBET is Open Source under the OSI-approved <a target="_blank" href="http://opensource.org/licenses/RPL-1.5">Reciprocal Public License (RPL)</a>.

Our decision to use the RPL is based on a common business model in today's
open source world, namely one where your decision to keep your source code
private imposes a small fee.

GitHub, Travis-CI, Sauce Labs, npm; the JavaScript landscape has numerous pay-for-privacy services. TIBET offers the same choice: public or private? You can choose to open source your code as required by the RPL or, if you want to keep your code private, you can purchase a <a
          href="http://www.technicalpursuit.com/waiver.xhtml">privacy waiver</a>.

NOTE: No waiver is required unless and until you 'Deploy' your code as that term
is defined in the RPL. Research and Personal Use are also exempt. In other
words, you're free to explore, prototype, etc without concern. You only have to
start sharing your code when you start deploying your code.

<a name="opensource" href="#"></a>
### Is TIBET Open Source?

Yes. TIBET's license is approved by the <a target="_blank" href="http://opensource.org">
Open Source Initiative (OSI)</a>, the organization responsible for maintaining
the official definition of Open Source.

<a name="free" href="#"></a>
### Is TIBET free (as in beer) ?

That depends on you. If you open source your code then TIBET is free of cost. If
you want to keep source code for a particular application private you can
purchase a privacy waiver. See <a target="_blank" href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

<a name="support" href="#"></a>
# Support

<a name="supportypes" href="#"></a>
### What kind of support do you offer?

We offer support for the TIBET Client as well as a Full Stack option which
includes support for the TDS and TWS components of TIBET.

Support plans focus entirely on response time, there are no off-hours or
incident limits.

Support is initiated by filing an issue using any GitHub account associated with
a support contract. When you sign up for TIBET Support just supply an
appropriate GitHub ID and use that account to file issues. The clock starts when
your issue is filed.

<a name="phone" href="#"></a>
### Is there phone support?

All our support starts with email triggered via the GitHub issue tracker. We
escalate to chat and phone at our discretion to ensure your issue gets resolved
as quickly and efficiently as possible.

<a name="supportticket" href="#"></a>
### How do I file a support ticket?

Visit our <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues">Issue Tracker</a>.

We recommend searching for existing issues first to avoid duplicates. If you
find an existing issue add a comment and any additional detail you can to help
us reproduce the problem. Create a new issue if no existing issue seems to fit.

If your user ID matches a supported user ID you'll receive a response in
accordance with the terms of your current support contract.


<a name="other" href="#"></a>
# Other

<a name="business" href="#"></a>
### What is your business model?

If you're an enterprise and you're worried about the stability and longevity of
the platform and vendor you choose, well, that's good :). We've been in business
since 1999 and we're still here, still keeping TIBET fresh, current, and powerful.

We generate revenue in three ways: TIBET support contracts, TIBET privacy
waivers, and custom TIBET development. As we bring our Cloud-based services, the
Tag Store&#8482; and TIBET Summit&#8482;, online we also anticipate
revenues from those sources.

Rest assured, we're here to stay.


<a name="whyname" href="#"></a>
### Why did you call it TIBET?

While discussing names for what would eventually become TIBET, Bill Edney,
TIBET's co-author and evangelist, mentioned that China didn't call the region
traditionally known as 'Tibet' by that name. He suggested we call our library
TIBET in the hope that if it became popular it would continue to bring awareness
to the ongoing situation in Tibet.

Note that the product name is always presented in full-caps, e.g. TIBET.

We recommend visiting <a target="_blank" href="http://www.savetibet.org">The
International Campaign For Tibet</a>, the <a target="_blank"
href="http://www.tibet-house-trust.co.uk/">Tibet House Trust</a>, and the
<a target="_blank" href="http://tibetanvillageproject.org">Tibetan Village
Project</a> for information on how you can help Tibet.

<a name="logo" href="#"></a>
### What is your logo?

The TIBET logo is the word 'Tibet' in Tibetan script.

<img alt="TIBET" src="./images/tibet.png" height="128px" width="128px"/>
