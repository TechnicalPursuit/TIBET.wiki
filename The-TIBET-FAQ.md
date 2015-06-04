If you've got a question about TIBET this is a good place to start.

If you don't see what you need here:

- check out the <a target="_blank"
href="https://groups.google.com/forum/#!forum/tibetjs">tibetjs group</a> or,<br/>
- message us at <a target="_blank" href="https://twitter.com/tibetjs">@tibetjs</a>,<br/>
- contact us via <a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20have%20a%20question%20about%20TIBET...%0A%0A%0AThanks!%0A%0A">email</a>.

We'll do everything we can to get you an answer quickly.

### Decisions, Decisions

<a href="" name="rightforme"></a>
##### Is TIBET right for me?

TIBET is built specifically for Enterprise-class web application development.

That means we built for the desktop not the phone, for applications whose users
often run the application as their primary work task, for applications whose
users interact with the keyboard so much they may have hidden the mouse, for
applications that deploy and remain in service for years, for applications with
dozens or even hundreds of screens, for applications you're porting from VB,
Delphi, PowerBuilder or an old mainframe.

If that sounds like your environment TIBET may be a good fit. On the other
hand, if you're building a Web 2.0 site with application-like features TIBET may
be more than your project requires. It's all just JavaScript in the end, so
TIBET will still work but it might not be your most efficient and effective
choice. There are solid alternatives for those use cases.

##### Why TIBET? Why not {{xyz}}?

TIBET is _seamless_ and _supported_.

Assuming your project fits the criteria we outlined in
<a href="#rightforme">'Is TIBET right for me?'</a>
you're going to find yourself needing a broad spectrum of functionality
including configuration, loading, logging, signaling, state management, routing,
and much more...<a href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">a
full client stack</a>.

While building your own a la carte framework can help you achieve "early
success" it always costs more than you imagine. A few days gluing modules
together to create a prototype turns into weeks and then months spent updating,
extending, and gluing to support the full feature requirements of a production
enterprise application.

With TIBET you're starting with a framework covering the entire client
stack from configuration to UI components, a framework that's fully
integrated across layers; a framework with an integrated CLI and client-side IDE, a framework
we <a target="_blank" href="http://www.technicalpursuit.com/support.xhtml">support</a>.

##### How fast does TIBET load?

From application cache TIBET can often load in less than 1 second.

Typical full startup times are in the 1-3 second range; roughly equivalent to
startup times for web-based applications like GMail and well within the
timeframe necessary for the kinds of enterprise applications TIBET was designed
to support.

For applications with a login page TIBET uses a unique two-phase booting
approach so you boot the TIBET library in parallel with the login process and
independently of application-specific code, improving user-perceived startup
times dramatically.

##### What browsers does TIBET support?

We've engineered TIBET 5.x to focus exclusively on modern HTML5 browsers:

- Chrome 39+
- Firefox 35+
- IE 11+
- Safari 7+
- Opera 18+

TIBET also boots in PhantomJS 2.0.0 in support of the CLI and test harness.

##### Does TIBET integrate with other libs?

Yes, depending on the library, but that's normally unnecessary.

TIBET already integrates jquery's Sizzle engine and several other leading
libraries such as bluebird, d3, forge, sinon, and syn while maintaining API
isolation so we can update, evolve, and integrate new internal modules
without impacting your development APIs.

TIBET also includes hundreds of function primitives and object-oriented types
which work together in a fully-integrated client-side stack, eliminating the
need for reverting to a costly and time-consuming a la carte approach to your
development.

##### Does TIBET run on mobile devices?

TIBET is pure JavaScript so the short answer is "yes" provided the device has a
fully compliant HTML5 browser implementation. That said, TIBET was built
primarily for enterprise applications and our focus has been on desktops,
laptops, and Chromebook-class hardware, hardware optimized for data entry, not
data consumption.


##### Does TIBET require plugins (Flash etc)?

No. TIBET is 100% Pure JavaScript.

##### Do I have to use the TIBET Data Server (TDS)?

No. TIBET is 100% server-agnostic, so much so you can run it without _any_
server.

The TDS is an option for projects without an existing investment in server
technology or those looking to migrate to a Node.js-based server. The TDS also
offers advanced development features for projects taking advantage of the TIBET
Sherpa, our IDE.

### Getting Started

##### How do I install TIBET?

You can install TIBET via either `npm` or `git` depending on your needs. Full
instructions for installing TIBET can be found in the <a target="_blank" href="http://github.com/TechnicalPursuit/TIBET#installation">TIBET README</a>.

##### Are there tutorials for TIBET?

We've created a few tutorials to give you an introduction to TIBET:

- a <a
target="_blank" href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Quickstart-Guide">Quickstart Guide</a> to get you up and running in minutes, and<br/>
- an in-depth walkthrough covering <a
target="_blank" href="http://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Essentials">TIBET Essentials</a>.<br/>

More tutorial documentation is available from the <a href="http://github.com/TechnicalPursuit/TIBET/wiki#tutorials">TIBET Wiki</a>.

##### Where are the API docs?

API documentation for TIBET is generated on-the-fly by the TIBET runtime system.
This up-to-the-minute documentation is accessible via both the TIBET CLI and
Sherpa.

From the CLI you can access API docs via the `tibet reflect` command:
<pre>
    tibet reflect
</pre>

From the Sherpa you can access API documentation using the Sherpa's TSH prompt
via the `:reflect` command:

<pre>
    :reflect
</pre>


### CouchDB

##### Why CouchDB? Why not {{xyz}}?

First, let's point out that TIBET is not limited to use with CouchDB.

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. If you're using the TDS you have access to an
integrated <a target="_blank" href="http://pouchdb.com">pouchdb</a> interface
 which allows you to leverage a number of <a target="_blank"
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">storage
options</a>.

As to why we _prefer_ CouchDB and optimize for it?

_REST and Replication._

CouchDB has native HTTP support and native JSON data transport. That makes it a
perfect high-performance REST server, the kind of server optimized for TIBET.

CouchDB's replication support means we can leverage CouchDB APIs in the client
via pouchdb, in the TDS via pouchdb-express, or as part of a large-scale cluster
in the Cloud. No other product offers us that level of power and flexibility.

##### How do I create a TIBET+CouchDB project?

Type the following, replacing {{appname}} with your desired project name:

<pre>
    tibet clone {{appname}} --dna couchapp
</pre>
<br/>
See the <a
target="_blank" href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-CouchDB">TIBET+CouchDB</a> guide for a complete overview of TIBET+CouchDB.

##### Do you offer CouchDB support?

Yes and no. We use CouchDB ourselves both with and without TIBET so we have some
experience with CouchDB. That said, our support is officially limited to use of
TIBET, not CouchDB. If you have a support contract we'll obviously do what we
can to help you be successful with your project.

##### Can I use TIBET with {{xyz}} instead of CouchDB?

Absolutely!

You can use TIBET with any HTTP or WebDAV server, and couple that server to any
database backend you like. If you're using the TDS you have access to an
integrated <a target="_blank" href="http://pouchdb.com">pouchdb</a> interface
 which allows you to leverage a number of <a target="_blank"
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">storage
options</a>.



### Licensing

##### What license does TIBET use?

TIBET is Open Source under the OSI-approved <a target="_blank" href="http://opensource.org/licenses/RPL-1.5">Reciprocal Public License (RPL)</a>.

You should read the license but, in short, the RPL requires those who deploy
applications incorporating RPL code to reciprocate by open sourcing their code.

Technical Pursuit Inc., the company behind TIBET, offers privacy waivers which
allow you to keep your source code private while helping to fund further TIBET
development. Read more about privacy waivers at <a target="_blank"
href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

##### Is TIBET Open Source?

Yes. TIBET's license is approved by the <a target="_blank" href="http://opensource.org">
Open Source Initiative (OSI)</a>.

##### Is TIBET free?

That depends on you. If you open source your code then TIBET is free of cost. If
you want to keep source code for a particular application private you can
purchase a privacy waiver. See <a target="_blank" href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

### Support

##### What kind of support do you offer?

We offer work-week support and 24x7 production support.

Work-week support covers 7am-7pm MST and is available in standard or
accelerated response formats. Standard response is 24 hours. Accelerated
response is 4 hours. In both cases initial ticket notification is done by
logging an issue with our issue tracker and initial response is via email.

Production support is 24x7x52 with a 2-hour time to first response. Initial
ticket notification is done by logging an issue and first response is done via
email but we escalate to chat and/or phone as needed to ensure you get the
result you need.

##### Is there phone support?

Production support escalates to chat and/or phone as needed. All other support
formats rely primarily on email and our issue tracker although we will escalate
to chat at our discretion to ensure your issue gets resolved as quickly and
efficiently as possible.

##### How do I file a support ticket?

Visit our <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues">Issue Tracker</a>.

We recommend searching for existing issues first to avoid duplicates. If you
find an existing issue add a comment and any additional detail you can to help
us reproduce the problem. Create a new issue if no existing issue seems to fit.

If your user ID matches a supported user ID you'll receive a response in
accordance with the terms of your current support contract.


### Other

##### What is your business model?

If you're an enterprise and you're worried about the stability and longevity of
the platform you choose, well, that's good :). We've been backing TIBET since
1999 and we're still here, still keeping it fresh, current, and powerful.

We make money in three ways: TIBET support contracts, TIBET privacy waivers, and
custom TIBET development. As we bring our Cloud-based services, the Tag
Store&#8482; and TIBET Summit&#8482;, online we also anticipate
subscription-based revenues.

Rest assured, we're here to stay.



##### Why did you call it TIBET?

While discussing names for what would eventually become TIBET, Bill Edney,
TIBET's co-author and evangelist, mentioned that China no longer called Tibet by
that name. He suggested we call our library TIBET in the hope that if it became
popular it would continue to bring awareness to the ongoing situation in Tibet.

