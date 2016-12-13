If you've got a question about TIBET this is a good place to start.

If you don't see what you need here:

- visit the Technical Pursuit <a
  href="http://www.technicalpursuit.com">web site</a>,<br/>
- scan the TIBET wiki <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki">home page</a>,<br/>
- search the <a target="_blank"
href="https://groups.google.com/forum/#!forum/tibetjs">tibetjs group</a>,<br/>
- message us <a target="_blank" href="https://twitter.com/tibetjs">@tibetjs</a>,<br/>
- contact us via <a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20have%20a%20question%20about%20TIBET...%0A%0A%0AThanks!%0A%0A">email</a>.

We'll try to get you an anwser as quickly as possible.

---

<a name="toc" href="#"></a>
## In Depth

##### [Decisions, Decisions](#decisions)
- [Why TIBET? Why not {{some\_other\_framework}}?](#whytibet)
- [Is TIBET right for my project?](#rightforme)
- [How fast does TIBET load?](#howfast)
- [What browsers does TIBET support?](#browsers)
- [Does TIBET integrate with other libs?](#otherlibs)
- [Does TIBET run on mobile devices?](#mobile)
- [Does TIBET require plugins (Flash etc)?](#plugins)
- [Do I have to use the TIBET Data Server (TDS)?](#tds)

##### [Getting Started](#starting)
- [How do I install TIBET?](#installing)
- [Are there tutorials for TIBET?](#tutorials)
- [Where are the API docs?](#apidocs)

##### [CouchDB](#couchdb)
- [Why CouchDB? Why not {{xyz}}?](#whycouch)
- [Can I use TIBET with {{xyz}} instead of CouchDB?](#otherdbs)
- [How do I create a TIBET+CouchDB project?](#howtocouch)
- [Do you offer CouchDB support?](#couchsupport)

##### [Licensing](#licensing)
- [What license does TIBET use?](#whatlicense)
- [Is TIBET Open Source?](#opensource)
- [Is TIBET free (as in beer) ?](#free)

##### [Support](#support)
- [What kind of support do you offer?](#supporttypes)
- [Is there phone support?](#phone)
- [How do I file a support ticket?](#supportticket)

##### [Other](#other)
- [What is your business model?](#business)
- [Why did you call it TIBET?](#whyname)
- [What is that logo?](#logo)

---

<a name="decisions" href="#"></a>
## Decisions, Decisions

<a name="whytibet" href="#"></a>
#### Why TIBET? Why not {{some\_other\_framework}}?

TIBET is _seamless_ and _supported_.

Those aren't technical features, they're business features and they're the
central argument for "Why TIBET?". **TIBET is a business solution.** A solution
specifically designed to save you from <a target="_blank" href="https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f#.qdk718ex5">the insanity of à la carte JavaScript development</a>.

TIBET <a
href="http://ajaxian.com/archives/ajax-experience-day-2-keynote-from-scott-dietzen-zimbra">solves "the
hardest AJAX problem"</a> (finding, hiring, and retaining skilled
JavaScript developers) by dramatically reducing the need for complex JavaScript coding.

First, TIBET provides the <a
href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">full client stack</a>,
eliminating costly in-house stack creation and the need for skilled developers
to create and maintain that custom stack over time.

Second, TIBET development centers on using classical OO coupled with powerful
object composition via traits to _create reusable components in the form of
markup_. TIBET's <a href="#">markup-based authoring</a> further reduces the need for large
teams of JS coders.

Third, TIBET's groundbreaking <a
href="https://github.com/TechnicalPursuit/TIBET/wiki#tools">integrated tools</a>
support a dynamic, top-down, prototype-to-production development cycle fully
backed by interactive, browser-based testing.

Most importantly, TIBET is <a target="_blank"
href="http://www.technicalpursuit.com/support.xhtml"> fully supported by the
vendor who built it</a>, Technical Pursuit Inc. Our _only_ business is
enterprise web development and TIBET is the product of ~20 years of
in-the-trenches experience building web applications for <a target="_blank"
href="http://www.technicalpursuit.com/experience.xhtml">business and
government</a>.

<a name="rightforme" href="#"></a>
#### Is TIBET right for my project?

Is the first page of your application a login page? Would you have built it
in VB, Delphi, PowerBuilder etc. before the web? Is it a back-office
application? Is it a single-page application?  These are the kinds of projects
TIBET was built to excel at.

On the other hand, if you're targeting the consumer web, or mobile phones, TIBET
may not be optimal. That doesn't mean it won't work, just that it may be
overkill.

We built TIBET for enterprise applications, applications users run as their
primary task, applications whose users depend on the keyboard and often
disregard the mouse, applications in service for years, applications with dozens
or hundreds of screens, applications targeting desktops, laptops, and
Chromebook-class hardware.

If that sounds like your project we think **TIBET is the best business
solution.**


<a name="howfast" href="#"></a>
#### How fast does TIBET load?

For applications with a login page **TIBET uses a unique two-phase approach which
loads TIBET code from appcache in the background and your application-specific
code on login success**. The result is user-perceived startup times in the 1
second range.

When launching without a login page TIBET's library code typically loads
from application cache, limiting HTTP traffic to just what's needed to load your
application-specific code. In such cases startup is generally in the 1-2 second
range.

TIBET virtually eliminates reload, so these times are seen once, at startup.
**Subsequent operations including full page redraws never reload the library or
application code**.

At the other end of the scale, if you're working as a developer and loading the
entire TIBET library, IDE, and test suite you may see startup times in the 3-5
second range; times that are as fast or faster than most other IDE startup
times.

<a name="browsers" href="#"></a>
#### What browsers does TIBET support?

We've re-engineered TIBET 5.x to focus exclusively on modern HTML5 browsers:

- Chrome 39+
- Firefox 35+
- IE 11+
- Safari 7+
- Opera 18+

TIBET also boots in PhantomJS 2.0.0 in support of the CLI and test harness.

**As of this writing (2016-11-25) TIBET has not been ported to Microsoft Edge.**

Early releases of TIBET Sherpa are not supported in any version of IE although
we do plan an eventual release on Microsoft Edge once that platform stabilizes.

<a name="otherlibs" href="#"></a>
#### Does TIBET integrate with other libs?

Yes, but it's largely unnecessary.

TIBET embeds jquery's Sizzle engine and several other leading
libraries such as bluebird, d3, forge, sinon, and syn while maintaining API
isolation so we can update, evolve, and integrate new modules without impacting
your development APIs.

TIBET includes hundreds of function primitives and object-oriented types
which work together in a fully-integrated client-side stack, eliminating the
need for reverting to a costly and time-consuming à la carte approach to your
development.

If you feel there's a missing feature we'd encourage you to
<a target="_blank" href="https://github.com/TechnicalPursuit/TIBET/issues">file
a feature request</a>. That way the entire community can benefit from a
supported and fully-integrated module.

<a name="mobile" href="#"></a>
#### Does TIBET run on mobile devices?

TIBET is pure JavaScript so the short answer is "yes" provided the device has a
fully compliant HTML5 browser implementation. That said, TIBET was built
primarily for enterprise applications and our focus has been on desktops,
laptops, and Chromebook-class hardware, hardware optimized for data entry, not
data consumption.

<a name="plugins" href="#"></a>
#### Does TIBET require plugins (Flash etc)?

No. TIBET is 100% Pure JavaScript.

<a name="tds" href="#"></a>
#### Do I have to use the TIBET Data Server (TDS)?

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
## Getting Started

<a name="installing" href="#"></a>
#### How do I install TIBET?

You can install TIBET via either `npm` or `git` depending on your needs. Full
instructions for installing TIBET can be found in the <a target="_blank" href="http://github.com/TechnicalPursuit/TIBET#installation">TIBET README</a>.

<a name="tutorials" href="#"></a>
#### Are there tutorials for TIBET?

The <a
target="_blank" href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Quickstart-Guide">TIBET Quickstart Guide</a> will get you up and running in minutes.<br/>

More tutorial documentation is available from the <a href="http://github.com/TechnicalPursuit/TIBET/wiki#tutorials">TIBET Wiki</a>.

<a name="apidocs" href="#"></a>
#### Where are the API docs?

API documentation for TIBET is generated on-the-fly by the TIBET runtime system.
This up-to-the-minute documentation is accessible via both the TIBET CLI and
Sherpa.

The `tibet apropos` and `:apropos` commands let you query TIBET for
functionality related to one or more terms. These are a good starting point.

From the CLI you can access API docs via the `tibet reflect` command:
<pre>
    tibet reflect
</pre>

From the Sherpa you can access API documentation using the Sherpa's TSH prompt
via the `:reflect` command:
<pre>
    :reflect
</pre>

<a name="couchdb" href="#"></a>
## CouchDB

<a name="whycouch" href="#"></a>
#### Why CouchDB? Why not {{xyz}}?

First, let's point out that TIBET is not limited to use with CouchDB.

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. If you're using the TDS you have access to a
LevelUP-compatible interface which allows you to leverage a number of
<a target="_blank"
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">storage
backends</a>.

As to why we _prefer_ CouchDB and optimized TIBET for use with CouchDB?

**REST and Replication.**

CouchDB has native HTTP support and native JSON data transport. That makes it a
perfect high-performance REST server, the kind of server optimized for TIBET.

Native HTTP support lets us access CouchDB directly from the client, from the
TDS, from the TIBET CLI, from curl, or other HTTP-compatible tools without extra
overhead.

CouchDB's replication protocol lets us easily sync data between the client, the
TDS, CouchDB instances, and any other component implementing that protocol.

Built-in change notification via the CouchDB changes feed lets us support
collaborative real-time applications through TIBET's built-in signaling and data
binding features.

No other storage product currently offers us that level of power and flexibility.

<a name="otherdbs" href="#"></a>
#### Can I use TIBET with {{xyz}} instead of CouchDB?

Absolutely!

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. LevelUP-compatibility is built in.

<a name="howtocouch" href="#"></a>
#### How do I create a TIBET+CouchDB project?

Type the following, replacing {{appname}} with your desired project name:

<pre>
    tibet clone {{appname}} --dna couch
</pre>
<br/>
See the <a
target="_blank" href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-CouchDB">TIBET+CouchDB</a> guide for a complete overview of TIBET+CouchDB.

<a name="couchsupport" href="#"></a>
#### Do you offer CouchDB support?

Yes and no. We use CouchDB ourselves both with and without TIBET so we have some
experience with CouchDB. That said, our support is officially limited to use of
TIBET, not CouchDB. If you have a <a target="_blank"
href="http://www.technicalpursuit.com/support.xhtml">support contract</a> we'll
obviously do what we can to help you be successful with your project.

<a name="licensing" href="#"></a>
## Licensing

<a name="whatlicense" href="#"></a>
#### What license does TIBET use?

TIBET is Open Source under the OSI-approved <a target="_blank" href="http://opensource.org/licenses/RPL-1.5">Reciprocal Public License (RPL)</a>.

You should read the license but, in short, the RPL requires those who deploy
applications incorporating RPL'd code to reciprocate by open sourcing their code.

Technical Pursuit Inc., the company behind TIBET, offers privacy waivers which
allow you to keep your source code private while helping to fund further TIBET
development. Read more about privacy waivers at <a target="_blank"
href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

If your company or project is unable to use the RPL for any reason please
contact us. We also offer a commercial license for projects that require it.

<a name="opensource" href="#"></a>
#### Is TIBET Open Source?

Yes. TIBET's license is approved by the <a target="_blank" href="http://opensource.org">
Open Source Initiative (OSI)</a>, the organization responsible for maintaining
the official definition of Open Source.

<a name="free" href="#"></a>
#### Is TIBET free (as in beer) ?

That depends on you. If you open source your code then TIBET is free of cost. If
you want to keep source code for a particular application private you can
purchase a privacy waiver. See <a target="_blank" href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

<a name="support" href="#"></a>
## Support

<a name="supportypes" href="#"></a>
#### What kind of support do you offer?

We offer support for the TIBET Client as well as a Full Stack option which
includes support for the TDS and TWS components of TIBET.

Support plans focus entirely on response time, there are no off-hours or
incident limits.

Support is initiated by filing an issue using any GitHub account associated with
a support contract. When you sign up for TIBET Support just supply an
appropriate GitHub ID and use that account to file issues. The clock starts when
your issue is filed.

<a name="phone" href="#"></a>
#### Is there phone support?

All our support starts with email triggered via the GitHub issue tracker. We
escalate to chat and phone at our discretion to ensure your issue gets resolved
as quickly and efficiently as possible.

<a name="supportticket" href="#"></a>
#### How do I file a support ticket?

Visit our <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues">Issue Tracker</a>.

We recommend searching for existing issues first to avoid duplicates. If you
find an existing issue add a comment and any additional detail you can to help
us reproduce the problem. Create a new issue if no existing issue seems to fit.

If your user ID matches a supported user ID you'll receive a response in
accordance with the terms of your current support contract.


<a name="other" href="#"></a>
## Other

<a name="business" href="#"></a>
#### What is your business model?

If you're an enterprise and you're worried about the stability and longevity of
the platform and vendor you choose, well, that's good :). We've been in business
since 1999 and we're still here, still keeping TIBET fresh, current, and powerful.

We generate revenue in three ways: TIBET support contracts, TIBET privacy
waivers, and custom TIBET development. As we bring our Cloud-based services, the
Tag Store&#8482; and TIBET Summit&#8482;, online we also anticipate
subscription-based revenues.

Rest assured, we're here to stay.


<a name="whyname" href="#"></a>
#### Why did you call it TIBET?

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
#### What is that logo?

The TIBET logo is the word 'Tibet' in Tibetan script.

