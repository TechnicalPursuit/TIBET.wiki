## Welcome to the TIBET development wiki!

TIBET is an unparalleled application-class web framework paired with immersive development
tools to help you leverage the best features of modern JavaScript.

Designed for large-scale web development, TIBET is more like Smalltalk than
Scheme, bringing immersive, object-oriented, tag-centered development to
JavaScript.

---

##### Review the <a href="The-TIBET-FAQ" target="_blank">TIBET FAQ</a> for answers to the most common questions.

##### Read the <a href="TIBET-Release-Notes" target="_blank">Release Notes</a> for updates, changes, API deprecations, etc.

##### Scan the <a href="The-TIBET-Roadmap" target="_blank">TIBET Roadmap</a> for a look at our planned updates.

##### Code along with the <a href="TIBET-Quickstart-Guide" target="_blank">Quickstart Guide</a> and <a href="TIBET-Essentials" target="_blank">TIBET Essentials</a>.

##### Watch TIBET in action on the <a target="_blank" href="https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A">TIBET JavaScript Channel</a>.

---

#### The Sum Of The Parts, Not Some Of The Parts&#8482;

We like to say TIBET is The Sum Of The Parts, Not Some Of The Parts&#8482;,
our way of saying TIBET is a seamlessly integrated framework that
replaces the need for assembling, integrating, and managing dozens of a la carte
components over time.

Each of TIBET's components works as a part of a unified, engineered, whole;
sharing configuration data, logs, primitives, types, signals, states, and
metadata to save you valuable time, money, and pain compared to an a la carte
development approach.

In addition to a <a href="#stack">seamless client-side stack</a>, TIBET
includes <a href="#tools">intelligent tooling</a> that leverages
configuration data and runtime metadata to optimize your workflow.

TIBET is 100% server-agnostic and can run standalone or with any HTTP server. An
optional TIBET Data Server is provided for projects looking for a full-stack
JavaScript solution based on Node.js. TIBET is also optimized for use with
CouchDB.

---

## The TIBET Client

TIBET is first and foremost a client-side technology, but it's not your typical
web client; TIBET is built specifically for Enterprise-class web application
development.

That means we built for the desktop not the phone, for applications whose users
often run that application as their primary work task, for applications whose
users interact with the keyboard so much they may have hidden the mouse, for
applications that deploy and remain in service for years, for applications with
dozens or even hundreds of screens, for applications you're porting from VB,
Delphi, PowerBuilder or an old mainframe.

If that sounds like your environment TIBET may be a good fit. On the other
hand, if you're building a Web 2.0 site with application-like features TIBET may
be more than your project requires. It's all just JavaScript in the end so
TIBET will still work but it might not be your most efficient and effective
choice.

#### The Client Stack

The following table shows TIBET's core client-side stack from the bottom up.

Where possible we've listed common a la carte alternatives used in the creation
of custom client stacks. As the table shows, it can take dozens of independent
modules to provide the full scope of functionality required by an
enterprise-class web application.

We've worked hard to make TIBET "best of breed" at every level. Where you feel
we've fallen short of that goal we'd start by saying we believe TIBET's seamless
integration offsets any incremental advantage gained from a particular a la
carte component.

If, after considering your long-term requirements, you still
feel TIBET is missing a key feature please <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues/new">file a feature
request</a>. Our goal is making TIBET your first choice for developing
enterprise-class web applications.

<br/>
<a name="stack" href="#"></a>

| TIBET Layer | Video | Alternative
|:------------|-------|-------------------:
| <a href="TIBET-Configuration">Configuration</a> |  |  |
| <a href="The-TIBET-Loader">Loading</a> |  | require.js
| <a href="TIBET-Logging">Logging</a> |  | log4javascript
| <a href="TIBET-Primitives">Primitives</a> |  | has.js + underscore.js
| <a href="TIBET-OO">OO & Traits</a> |  | class.js + traits.js
| <a href="TIBET-Signaling">Signaling</a> |  | backbone.js
| <a href="TIBET-Services">Services</a> |  |  |
| <a href="TIBET-URIs">Data Models</a> |  | jquery.js + backbone.js
| <a href="TIBET-Paths">Query Paths</a> |  | jquery + jsonpath + xpath.js
| <a href="TIBET-Localization">Localization/I18N</a> |  |  |
| <a href="TIBET-Routing">Routing & History</a> |  | director + history.js
| <a href="TIBET-State-Management">State Management</a> |  | javascript-state-machine
| <a href="TIBET-User-Roles">User Roles</a> |  |  |
| <a href="TIBET-Templating">Templating</a> |  | angular.js
| <a href="TIBET-Data-Binding">Data Binding</a> |  | angular.js
| <a href="The-TIBET-Tag-System">Custom Tags</a> |  | angular.js
| <a href="TIBET-XControls">Widgets/Controls</a> |  | bootstrap.js

These are the layers experience tells us most projects eventually need. At
least, projects that are building desktop-class applications for the browser.

TIBET also provides integrated support for JSON Schema, XML Schema, JSON Path,
XPath, XSLT, XMPP, vCard, SOAP, TMX, and numerous other standards, standards
which greatly increase your ability to interoperate, to integrate with legacy
systems, to leverage industry-standard tools, and to onboard new developers.

---

## TIBET Tools

TIBET's integration focus doesn't stop with the client-side stack. From the CLI
to the Sherpa, TIBET's tools are also fully-integrated, leveraging TIBET's
client-side logic, shared configuration system, and runtime metadata to optimize
your workflow.

In developing TIBET we found it essential to create tools along the way. Over
time these tools matured to the point where they became integral to the TIBET
ecosystem, something we can't imagine working without; we think you'll agree
once you use them.

<a name="tools" href="#"></a>

| TIBET tool | Video | Alternative |
|:-----------|-------|------------:
| <a href="TIBET-Testing">TP.test.*</a> |  | jasmine + sinon + syn
| <a href="The-TIBET-Command-Line">TIBET CLI</a> |  | grunt / gulp / shelljs
| <a href="The-TIBET-Shell">TIBET Shell (TSH)</a> |  |  |
| <a href="The-TIBET-Console">TIBET Console (TDC)</a> |  |  |
| <a href="The-TIBET-Sherpa">TIBET Sherpa&#8482;</a> |  |  |


*Other than the CLI and Server (TDS) all of TIBET's tools run entirely
in the browser and are built with TIBET itself. The CLI and Server are built
using Node.js.*

We're passionate about browser-based development, particularly fine-grained
context-sensitive development that lets you stay in the flow and avoid reloads,
compile cycles, and anything else that lowers productivity. Our tools reflect
that passion.

---

## The Server Side

Before we talk servers let's make sure we're clear about something important:

**TIBET is 100% server-agnostic and can run standalone or with any HTTP server.**

As mentioned earlier, TIBET is at its heart a client-side framework, so much so
it can run without a server of any kind, launching directly from the file system
and supporting standalone applications built in pure JavaScript.

Most of you will use a server though, and the good news is TIBET can work with
virtually any server you have, or might wish to deploy, provided that server
can speak HTTP and/or WebDAV.

#### Legacy Servers - HTTP, WebDAV, XML

If you already have an HTTP or WebDAV server you can use it with TIBET. The
TIBET client provides native support for the full HTTP and WebDAV verb set.

If you have an XML server TIBET can save you the overhead of converting to
JSON, transporting the JSON and a template to the client, and templating
back to markup.

With unmatched support for XML in the client, TIBET lets you send XML directly
to the client and use it as a model for data binding or treat it as a view and
either XSLT it into XHTML or render it as is. Modern browsers can render and
style namespaced XML without alteration and TIBET supports that approach fully.

Whatever your server technology you should keep in mind that TIBET is
heavily-oriented toward REST-based service access so the most efficient approach
is to focus on creating REST endpoints rather than vending pages to the TIBET
client. While the latter approach can work you will be sacrificing much of the
potential benefit of a TIBET solution.

#### The TIBET Data Server (TDS)

For projects without an existing investment in a server technology or those
looking to migrate to a Node.js-based solution you can leverage the <a
href="The-TIBET-Server">TIBET Data Server (TDS)</a>.

The TDS is a REST server specifically designed to support both TIBET and the
TIBET Sherpa, optimizing your production systems and development workflow.

As a REST server the TDS leverages Node.js and Express along with a number of
specific data handling and data storage extensions intended to make it easy to
work with either JSON or XML data either live or in the form of test mocks.

Like the TIBET client, the TDS integrates <a target="_blank"
href="http://pouchdb.com">pouchdb</a> to provide a
common API for data synchronization via the CouchDB
replication protocol and a common API for storage. This approach
lets you leverage a number of <a
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">alternative
storage backends</a>.

When combined with the Sherpa the TDS supports immersive development with what
we call "live sourcing", a variation on livereload, however nothing reloads.
TIBET patches your code, CSS, and template changes in-situ preserving your
client-side context.

Additional development-focused middleware allows the TDS to provide support to
the Sherpa when development activity can benefit from the assistance of a
server.

#### CouchDB / CouchApps

For applications suited to a NoSQL database <a href="TIBET-CouchDB"
target="_blank">TIBET+CouchDB</a> is a compelling solution. CouchDB's
native HTTP and JSON support make it a perfect server for TIBET.

Combining TIBET and CouchDB gives you two powerful architectural options:

- The "TEC" Stack: TIBET+Express+CouchDB
- TIBET+CouchDB: direct-to-database (CouchApp)

Mix in a little nginx and pm2 for proxying, routing, and process management and
you have an exceptionally powerful and scalable architecture with either
approach you choose.

##### The TEC Stack

The TEC Stack, TIBET+Express+CouchDB, is an architecture that leverages
TIBET in the client, the Express-based TIBET Data Server, and CouchDB.

The interesting thing about the TEC stack is the both the TIBET client and the
TDS integrate <a target="_blank" href="http://pouchdb.com">pouchdb</a> so all
three components support CouchDB's replication protocol and changes feed support
for instant state change notifications across components.

Since the TIBET client can run offline via pouchdb and then sync with either (or
both) the TDS or CouchDB you can create extremely powerful and scalable
applications.

For example, you can use CouchDB as a "persistent queue" and have the TDS
trigger tasks in response to change notifications. Or communicate with the TDS
and let its actions trigger changes which eventually flow to CouchDB via
replication.

##### TIBET+CouchDB

The second option, TIBET+CouchDB or what we call "direct-to-database", is based
on the concept of a CouchApp, an application that literally boots directly out
of your CouchDB database and runs without any additional server processes.

TIBET provides built-in support for creating a TIBET-based CouchApp, just type:

```
tibet clone {{appname}} --dna couchapp
```

TIBET will create a new application complete with `tibet` commands specific to
creating and updating your CouchDB content. Within a few minutes you'll have
a TIBET application in which all application resources are served directly out
of a CouchDB database.

In this architecture the only server-side process required is CouchDB. Your
TIBET application code is stored in the database and TIBET boots directly from
there.

The interesting thing about this model is that by replicating your CouchDB
instance you're automatically scaling your application, an application that's
pretty scalable to begin with thanks to TIBET offloading the bulk of the
application work to the client.


#### Server Recap

<a name="servers" href="#"></a>

| Server Option | Video |
|:--------------|-------|
| Any HTTP or WebDAV Server | |
| <a href="The-TIBET-Server">TIBET Data Server (TDS)</a> |  |
| <a href="The-TEC-Stack">The TEC Stack</a> |  |
| <a href="TIBET-CouchDB">TIBET+CouchDB</a> |  |

TIBET offers some compelling pre-built server options but remember:

**TIBET is 100% server-agnostic and can run standalone or with any HTTP server.**

Whatever your server, if it speaks HTTP or WebDAV it'll work with TIBET.

---

## TIBET Cloud Services (Coming Soon)

To streamline development and deployment of TIBET applications we have two Cloud
services planned, the TIBET Tag Store&#8482; and TIBET Summit&#8482;, a
TIBET-specific tag-sharing service and hosted TIBET+CouchDB service
respectively.

<a name="services" href="#"></a>

| TIBET Service | Available |
|:--------------------------|-----------:
| <a href="The-TIBET-Tag-Store">Tag Store&#8482;</a> | 2015
| <a href="TIBET-Summit">TIBET Summit&#8482;</a> | 2016

The Tag Store is intended to provide you with an easy way to share custom tags
across your internal projects and for tag authors to share tags publicly if they
wish.

TIBET Summit will provide an integrated way for you to quickly publish CouchApps
built with TIBET to a hosted service specifically tuned for TIBET+CouchDB
applications.

## Additional Reading

#### API Docs

API documentation is generated by the `tibet reflect` command which leverages
runtime metadata from your installed TIBET release to provide up-to-date docs.

With TIBET installed use `tibet help reflect` from your command line for more information on how to use the `tibet reflect` command.

If you aren't sure what you're looking for you can use `tibet apropos` to query
TIBET's runtime metadata for types, methods, and other objects which may relate
to a particular topic. Use `tibet help apropos` from the command line for more
information.

**Both `tibet reflect` and `tibet apropos` work on your code as well.**

TIBET's runtime data covers both "lib" and "app" so your team can leverage the
same automatic documentation support for your application code and components.

<a name="tutorials" href="#"></a>
#### Tutorials

- <a href="TIBET-Quickstart-Guide"
  target="_blank">Quickstart Guide</a> - A quick introduction to TIBET
development.
- <a href="TIBET-Essentials"
  target="_blank">TIBET Essentials</a> - An in-depth walk through a new TIBET
project.
- <a href="TIBET-TodoMVC"
  target="_blank">TodoMVC</a> - A focused tutorial for
building <a href="http://todomvc.com/" target="_blank">TodoMVC</a> in TIBET.
- <a href="TIBET-CouchDB"
  target="_blank">TIBET+CouchDB</a> - Building a simple CouchApp in TIBET.


<a name="guidelines" href="#"></a>
#### Guidelines

- <a href="TIBET-For-JavaScript-Programmers"
  target="_blank">TIBET For JavaScript Programmers</a> - JavaScript: the TIBET
parts.
- <a href="TIBET-Conventions"
  target="_blank">TIBET Conventions</a> - TIBET conventions to keep your code
organized.
- <a href="TIBET-Best-Practices"
  target="_blank">TIBET Best Practices</a> - A set of best-practice
guidelines we recommend.

<a name="workflows" href="#"></a>
#### Workflows

- <a href="TIBET-Scripting"
  target="_blank">Scripting</a> - Using the TSH for interactive development and automation.

<a name="whitepapers" href="#"></a>
#### White Papers

- <a
  href="http://www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf"
target="_blank">The Origins Of TIBET</a> - The evolution of TIBET from 1997 to
the present.
- <a
  href="http://www.technicalpursuit.com/docs/TheAxesOfTIBET.pdf"
target="_blank">The Axes Of TIBET</a> - A look at web architecture and authoring models.
- <a href="http://www.technicalpursuit.com/docs/TheZenOfTIBET.pdf"
  target="_blank">The Zen Of TIBET</a> - The problems, principles, and
priorities behind TIBET.

