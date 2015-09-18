# Welcome to the TIBET wiki!

                                          ,`
                                    __,~//`
           ,///,_            .~////////'`
          '///////,       //////''`
                 '//,   ///'`
                    '/_/'
                      `
            ////////////////////     ///////////////////  ////
            `//'````````````///      `//'```````````````  '''
             /`              //       /'
            /                //      '/
           ,/____             /'    ,/_____
          /////////;;,,_      //   ,//////////;,_
                      `'/,_   '/              `'///,_
                         `'/,_ /                   '//,
                            '/,/,                    '/_
                              `/,                     `/,
                                '                      `/
                                                       '/
                                                        /


---

#### The Sum Of The Parts, Not Some Of The Parts&#8482;

We like to say TIBET is The Sum Of The Parts, Not Some Of The Parts&#8482;,
our way of saying TIBET is a seamlessly integrated framework; one focused on
_solving both the technical and business problems_ associated with
large-scale web development.

---

#### See TIBET in action on the <a target="_blank" href="https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A">TIBET JavaScript Channel</a>.

---

##### Client

In addition to a <a href="#stack">seamless client-side stack</a>, TIBET
includes <a href="#tools">intelligent tooling</a> that leverages
shared configuration and runtime metadata to optimize your work.

Each of TIBET's components works as a part of a unified, engineered, whole;
sharing configuration, logs, primitives, types, signals, states, and
metadata to save you valuable time, money, and pain compared to an a la carte
development approach.

##### Server

TIBET is 100% server-agnostic and can run standalone or with any HTTP server.

The optional <a href="The-TIBET-Server">TIBET Data Server (TDS)</a> supports
projects looking for a full-stack JavaScript solution. The TDS gives
you a fully-supported stack based on Node.js.

TIBET is optimized for use with CouchDB either in conjuction with the TDS
or as a pure client/server <a href="TIBET-CouchDB">TIBET CouchApp</a>. All three
components support the CouchDB replication and syncing protocol so you can
live-sync data across all three components.

##### Desktop

TIBET also ships with built-in support for the Electron JavaScript runtime.
Using TIBET+Electron you can build Desktop applications in HTML5, CSS3 and
TIBET that can run unchanged on Windows, Mac, and Linux hosts.

---

## The TIBET Client

TIBET is first and foremost a client-side technology but it's not your typical
web client.

We built TIBET for enterprise applications, applications users run as their
primary task, applications whose users depend on the keyboard and disregard the
mouse, applications in service for years, applications with dozens or hundreds
of screens, applications you may be porting from VB, Delphi, PowerBuilder or an
old mainframe.

If that sounds like your project TIBET may be a good fit. On the other
hand, if you're building a Web 2.0 site with application-like features TIBET
may not be optimal.

Ask yourself how much of the <a href="#stack">full client stack</a> you're going
to need long-term. If you envision needing a significant client stack TIBET
should be a great fit.

#### The Client Stack

The TIBET client stack is the result of years of development in direct response
to the requirements imposed by building desktop-style applications in a browser.

In the table below we've listed each layer of the TIBET client stack along with
typical a la carte alternatives used in the creation of custom client stacks.
As the table shows, it can take dozens of modules to support an desktop-class
enterprise web application:

<a name="stack" href="#"></a>

| TIBET Layer | Video | Alternative
|:------------|-------|-------------------:
| <a href="TIBET-Configuration">Configuration</a> |  | - |
| <a href="The-TIBET-Loader">Loading</a> |  | require.js \| browserify
| <a href="TIBET-Logging">Logging</a> |  | log4javascript \| log4js
| <a href="TIBET-Primitives">Primitives</a> |  | has.js + underscore
| <a href="TIBET-OO">OO & Traits</a> |  | class.js + traits.js
| <a href="TIBET-State-Management">State Management</a> |  | javascript-state-machine
| <a href="TIBET-Services">Services</a> |  | - |
| <a href="TIBET-Localization">Localization/I18N</a> |  | - |
| <a href="TIBET-Signaling">Signaling</a> |  | backbone
| <a href="TIBET-URIs">Data Models</a> |  | backbone \| angular
| <a href="TIBET-Paths">Query Paths</a> |  | jquery + jsonpath + xpath.js
| <a href="TIBET-Templating">Templating</a> |  | handlebars \| angular
| <a href="TIBET-Data-Binding">Data Binding</a> |  | angular
| <a href="The-TIBET-Tag-System">Custom Tags</a> |  | angular
| <a href="TIBET-Routing">Routing & History</a> |  | director + history.js \| angular
| <a href="TIBET-Permissions">Permissions</a> |  | - |
| <a href="TIBET-XControls">Widgets/Controls</a> |  | bootstrap \| react

Additional TIBET modules cover a variety of enterprise standards you
may require including JSON Schema, XML Schema, XSLT, XMPP, vCard, SOAP, TMX, and
more.

If you're dealing with enterprise XML TIBET is unmatched.

We've worked hard to make TIBET best of breed at every level. Where we've
fallen short of that goal for a specific layer we believe TIBET's
seamless integration offsets any incremental advantages from a particular a la
carte layer.

Optimizing subsystems often results in sub-optimal systems. Our
goal is a full-stack supportable for the decade-long lifespan of typical
enterprise applications; one that solves not just the technical but the business
issues impacting enterprise web development.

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

We're passionate about browser-based development, particularly fine-grained
context-sensitive development that lets you stay in the flow and avoid reloads,
compile cycles, and anything else that lowers productivity. Our tools reflect
that passion.


<a name="tools" href="#"></a>

| TIBET tool | Video | Alternative |
|:-----------|-------|------------:
| <a href="TIBET-Testing">TP.test.*</a> |  | jasmine + sinon + webdriver
| <a href="The-TIBET-Command-Line">TIBET CLI</a> |  | ( grunt \| gulp ) + shelljs
| <a href="The-TIBET-Shell">TIBET Shell (TSH)</a> |  | - |
| <a href="The-TIBET-Console">TIBET Console (TDC)</a> |  | Chrome DevTools |
| <a href="The-TIBET-Sherpa">TIBET Sherpa&#8482;</a> |  | - |


*Other than the CLI and Server (TDS) all of TIBET's tools run entirely
in the browser and are built with TIBET itself. The CLI and Server are built
using Node.js.*

Watch TIBET's tools in action on the <a target="_blank" href="https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A">TIBET JavaScript Channel</a>.

---

## The Server Side

Before we talk servers let's make sure we're clear about something important:

**TIBET is 100% server-agnostic and can run standalone or with any HTTP server.**

As mentioned earlier, TIBET is at its heart a client-side framework, so much so
it can run without a server of any kind, launching directly from the file system
or Electron and supporting standalone desktop applications built in pure
JavaScript.

Most of you will use a server though and the good news is TIBET can work with
virtually any server provided that server can speak HTTP.

#### Legacy Servers - HTTP, WebDAV, JSON, XML

If you already have an HTTP or WebDAV server you can use it with TIBET. The
TIBET client provides native support for the full HTTP and WebDAV verb set.

Whatever your server technology you should keep in mind that TIBET is
heavily-oriented toward REST-based service access so the most efficient approach
is to focus on creating REST endpoints rather than vending pages to the TIBET
client. While the latter approach can work you will be sacrificing much of the
potential benefit of a TIBET solution.

##### JSON

JavaScript Object Notation (JSON) is an alternative to XML that's often used
when building new RESTful APIs. As a pure JavaScript technology TIBET supports
JSON natively, allowing you to leverage JSON for data transport and storage.

TIBET's JSON support includes full support for JSON Schema, allowing you to
leverage field and data validators built automatically from your JSON Schema.

TIBET also includes full support for JSONPath, an XPath-like query language for
JSON data that TIBET leverages to support direct data-binding to JSON content.

TIBET lets you use enterprise-class JSON via JSON Schema and JSON Path.

##### XML

If your server vends XML TIBET can save you the overhead of converting to JSON,
transporting JSON+template to the client, then merging them back into
markup.

For example, you can direct TIBET at an ASP.NET endpoint and use the
resulting XML response directly, without any need for additional development
effort.

TIBET lets you send XML to the client and use it as a model for data
binding or treat it as a "view" and either XSLT it into XHTML or render and
style it via CSS as is.

TIBET also supports both XML Schema and XPath, allowing you to
handle data validation using XML Schema and to bind your UI to XML
data using XPath expressions.

TIBET is unmatched in supporting XML in the enterprise.

#### The TIBET Data Server (TDS)

For projects without an existing investment in a server technology or those
looking to migrate to a Node.js-based solution we provide the <a
href="The-TIBET-Server">TIBET Data Server (TDS)</a>.

##### REST easy

The TDS is a REST server specifically designed to support both TIBET and the
TIBET Sherpa, optimizing your production systems and development workflow.

##### Live Sourcing

The TDS and Sherpa support immersive development with what we call live
sourcing. Unlike live reload, with live-sourcing nothing actually reloads;
instead TIBET patches your code, CSS, and template changes in-situ preserving
your client-side context.

Live sourcing works in both directions with TIBET. Using the Sherpa's live edit
capabilities you can make changes in the client and then push those changes to
the TDS in the form of standard diff/patch files which the TDS uses to update
your code on the server.

##### Live Syncing

Like the TIBET client, the TDS seamlessly integrates pouchdb to provide a common
API for synchronization via CouchDB's replication protocol. This storage layer
means you can leverage a number of <a
href="https://github.com/Level/levelup/wiki/Modules#storage-back-ends">alternative
storage backends</a> from MongoDB to CouchDB.

With integrated support for change notification you can configure TIBET and the
TDS to synchronize their state in real-time, forming the basis for live
collaborative applications.

#### CouchDB / CouchApps

For applications suited to a NoSQL database <a href="TIBET-CouchDB"
target="_blank">TIBET+CouchDB</a> is a compelling solution. CouchDB's
native HTTP and JSON support make it a perfect server for TIBET.

Combining TIBET and CouchDB gives you several powerful architectural options:

- The TEC Stack
- TIBET+CouchDB

##### The TEC Stack

The TEC Stack is an extremely scalable architecture that leverages the TIBET
client, the Node.js-based TIBET Data Server, and CouchDB.

The TIBET client and TDS integrate pouchdb so all three components of the TEC
stack support CouchDB's replication and changes feed for real-time
synchronization.

Depending on your requirements you can create a TDS-in-the-
middle, CouchDB-in-the-middle, or triangle configuration where the
TIBET client syncs directly to the TDS, to CouchDB, or to both servers depending
on your needs.

With a TDS-in-the-middle approach you boot TIBET from the TDS. In this model
route handlers in the TDS respond to client requests. Changes to the TDS's
pouchdb store can flow to CouchDB automatically via replication or via direct
save operations.

With a CouchDB-in-the-middle approach you boot TIBET directly out of CouchDB. In
this model you might use CouchDB as both a data store and as a persistent queue
where specific document save operations trigger the TDS to execute tasks in
response.

With a triangle approach the TIBET client can boot from either the TDS or
CouchDB with the other server configured for CORS access. The client can then
choose where to send a particular request without the overhead of an
intermediate server-side process.

##### TIBET+CouchDB

If your application requirements support it you can eliminate the application
server layer entirely and create a pure Client/Server application with
TIBET+CouchDB.

As an offline-ready framework, TIBET is uniquely qualified to take advantage of
the CouchApp architecture, so much so that we provide built-in support for it.

To create a TIBET-based CouchApp, just type:

```
tibet clone {{appname}} --dna couch
```

In response to the above command TIBET will create a new application complete
with `tibet` commands specific to creating and updating your CouchDB content.

In minutes you'll have a TIBET application in which all application
resources are served directly out of a CouchDB database.

The interesting thing about this model is that by replicating your CouchDB
instance you're automatically scaling your application, an application that's
pretty scalable to begin with thanks to TIBET offloading the bulk of the
application work to the client.

Deploying to the Cloud? Your effort is limited to deploying CouchDB and pushing
the latest TIBET application content to it. Scaling is accomplished thanks to
CouchDB clustering and replication. No other solution can match TIBET+CouchDB.

#### Server Recap

TIBET offers some compelling pre-built server options but remember:

**TIBET is 100% server-agnostic and can run standalone or with any HTTP server.**

<a name="servers" href="#"></a>

| Server Option | Video |
|:--------------|-------|
| Any HTTP Server | |
| <a href="The-TIBET-Server">TIBET Data Server (TDS)</a> |  |
| <a href="The-TEC-Stack">The TEC Stack</a> |  |
| <a href="TIBET-CouchDB">TIBET+CouchDB</a> |  |

Whatever your server, if it speaks HTTP it'll work with TIBET. Or skip
the server and build launch-from-the-desktop applications using TIBET.

## Desktop

Since our earliest days we've built TIBET by launching it from the file system
rather than a web server, in part to ensure we never became dependent on
services or features that would be unavailable should the network fail.

We've continued to follow this approach throughout our development process with
the result that TIBET is fully capable of launching and running offline full
time.

#### File System

One result of our offline-first approach is that you can create simple
file-based applications without a server. We've built personal finance managers
and bookmark processing tools this way. It's a great way to prototype new
functionality as well.

You can create applications that use only the file system with `noserver` dna:

```
tibet clone {{appname}} --dna noserver
```

Using `tibet start` with this dna will cause your system's `open` call to be
invoked on the index.html file for your application, opening it in your default
browser.

*NOTE: browser-specific security flags are often required for this approach.*

If you want to build a desktop application that doesn't have to worry about
browser security settings you can leverage the Electron platform.

#### Electron

Electron is a platform built from a combination of Node.js and Chrome, giving
you access to the "server-side" functionality of Node.js and the "client-side"
rendering capabilities of the Chrome browser. Applications built on Electron run
on MacOS, Windows, and Linux.

To create a TIBET-based desktop application leveraging Electron just type:

```
tibet clone {{appname}} --dna electron
```

It's that simple.

Type `tibet start` and your new desktop application will start
running, giving you access to all of TIBET and Node.js to create powerful
desktop applications for Mac, Windows, and Linux using HTML5, CSS3,
and.Javascript.

#### Desktop Recap

TIBET is perhaps the only web development tool built entirely offline. One
pleasant side-effect of this approach is that TIBET is uniquely suited to
building standalone desktop applications due to its broad range of
functionality and lack of server dependencies.

<a name="desktop" href="#"></a>

| Desktop Option | Video |
|:--------------|-------|
| <a href="TIBET-Electron">TIBET+Electron</a> |  |
| No (Zero) Server | |

If you're looking for a way to build cross-platform applications quickly and
easily you should give TIBET+Electron a try.

---

## TIBET Cloud Services (Coming Soon)

To streamline development and deployment of TIBET applications we have two Cloud
services planned, the TIBET Tag Store&#8482; and TIBET Summit&#8482;, a
TIBET-specific tag-sharing service and hosted TIBET+CouchDB service
respectively.

<a name="services" href="#"></a>

| TIBET Service | Available |
|:--------------------------|-----------:
| <a href="The-TIBET-Tag-Store">Tag Store&#8482;</a> | Q1 2016
| <a href="TIBET-Summit">TIBET Summit&#8482;</a> | Q2 2016

The Tag Store is intended to provide you with an easy way to share custom tags
across your internal projects and for tag authors to share tags publicly if they
wish.

TIBET Summit will provide an integrated way for you to quickly publish CouchApps
built with TIBET to a hosted service specifically tuned for TIBET+CouchDB
applications.

## Additional Reading

#### API Docs

##### tibet reflect

API documentation is generated by the `tibet reflect` command which leverages
runtime metadata from your installed TIBET release to provide up-to-date docs.

With TIBET installed use `tibet help reflect` from your command line for more information on how to use the `tibet reflect` command.

##### tibet apropos

If you aren't sure what you're looking for you can use `tibet apropos` to query
TIBET's runtime metadata for types, methods, and other objects which may relate
to a particular topic. Use `tibet help apropos` from the command line for more
information.

#### Your Docs

**`tibet reflect` and `tibet apropos` can work on your code as well.**

TIBET's tools use runtime metadata and their knowledge of your code to produce
documentation for both the library and your application code. All you need to do
is use jsdoc3 comment syntax and place your comments inside the method body.

See TIBET source code for examples on how to author for live runtime docs.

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


<a name="guidelines" href="#"></a>
#### Guidelines

- <a href="The-TIBET-FAQ" target="_blank">TIBET FAQ</a> - Answers to common
  TIBET-related questions.
- <a href="TIBET-For-JavaScript-Programmers"
  target="_blank">TIBET For JavaScript Programmers</a> - JavaScript: the TIBET
parts.
- <a href="TIBET-Conventions"
  target="_blank">TIBET Conventions</a> - TIBET conventions to keep your code
organized.
- <a href="TIBET-Best-Practices"
  target="_blank">TIBET Best Practices</a> - A set of best-practice
guidelines we recommend.
- <a href="TIBET-Troubleshooting" target="_blank">TIBET Troubleshooting</a> -
  Solutions to keep you developing smoothly.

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


