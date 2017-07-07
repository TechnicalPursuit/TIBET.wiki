# TIBET

                                     ,`
                              __,~//`
           ,///,_       .~///////'`
               '//,   ///'`
                  '/_/'
                    `
            /////////////////     /////////////// ///
            `//'````````///      `//'```````````  '''
            ,/`          //      ,/'
           ,/___          /'    ,/_____
          ///////;;,_     //   ,/////////;,_
                   `'//,  '/            `'///,_
                       `'/,/                '//,
                          `/,                  `/,
                            '                   `/
                                                 '/
                                                  /
                                                  '

---

### The Sum Of The Parts, Not Some Of The Parts&#8482;

**TIBET is a seamlessly integrated web platform, not an à la carte
mashup**, a solution offering **<a href="#stack">the ultimate client stack</a>** coupled with **<a href="#tools">revolutionary
tooling</a>**.

**TIBET is built for projects that need a turnkey <a href="#stack">client</a> or
<a href="#server">full-stack</a> web
platform** and the confidence that comes from using **a <a target="_blank"
href="http://www.technicalpursuit.com/support.xhtml">fully supported</a>
single-vendor solution**.

**TIBET is built for business, reducing **<a target="_blank"
href="https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f#.qdk718ex5">technical
complexity</a>,** improving tooling, and lowering costs** so you get more done in
less time with a smaller more efficient team.

#### **Building a desktop-class web application? We built TIBET for you**.


---

### Experience TIBET yourself: <a href="TIBET-Quickstart-Guide" target="_blank">TIBET Quickstart Guide</a>

### See TIBET in action on the <a target="_blank" href="https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A">TIBET JavaScript Channel</a>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=64HDd-1cNBo" target="_blank"><img src="./wiki/images/splash_video_thumbnail.png" alt="TIBET In Action" width="448" height="252" border="10" /></a>

---

## The TIBET Client

TIBET is primarily a client-side technology but it's not your typical web
client.

The TIBET client stack is the result of lessons learned in our 20
years of experience building complex back-office web applications and web
frameworks for enterprise and government clients.

Over the years we've seen project after project start off "light and simple"
only to see them falter as requirements grow, functionality expands, and the
necessary infrastructure to support the final product is nowhere to be found.

**TIBET provides the infrastructure every large-scale web
application we've been a part of building has eventually required**. Trust us,
you _are_ going to need it.

<br/>
<a name="stack" href="#"></a>

| TIBET Layer | Description / Features |
|:------------|:-----------------------|
| <a target="_blank" href="TIBET-Configuration">Configuration</a> | Unified configuration system for client, server, CLI, and tools
| <a target="_blank" href="TIBET-Loader">Loading</a> | Circular-reference-safe loader with shared metadata for tools
| <a target="_blank" href="TIBET-Logging">Logging</a> | Extensible object-oriented Log4Java 2.0 API implementation
| <a target="_blank" href="TIBET-Primitives">Primitives</a> | Portable browser isolation layer for JS, DOM, CSS, and XML
| <a target="_blank" href="TIBET-OO">OO & Traits</a> | Smalltalk-inspired inheritance coupled with composable traits
| <a target="_blank" href="TIBET-Signaling">Signals/Exceptions</a> | Multi-source, multi-observer signaling and exception handling
| <a target="_blank" href="TIBET-State-Management">State Management</a> | Nestable state machine support with app controller integration
| <a target="_blank" href="TIBET-Localization">Localization/I18N</a> | Locale types; Native boolean, number, date, string processing
| <a target="_blank" href="TIBET-Devices">Devices</a> | Keyboard mapping, key sequences, mouse gestures, D&D
| <a target="_blank" href="TIBET-Services">Services</a> | Request/Response processing for sync/async Service types
| <a target="_blank" href="TIBET-Permissions">Users/Roles</a> | vCard-based user, role, unit, org support with client keyrings
| <a target="_blank" href="TIBET-URIs">URIs/Models</a> | URI data model caching with integrated change notification
| <a target="_blank" href="TIBET-Paths">Queries/Paths</a> | CSS queries, JSONPath, XPath, and xpointer() support
| <a target="_blank" href="TIBET-Templating">Templating</a> | Full client-side templating with integrated data formatters
| <a target="_blank" href="TIBET-Data-Binding">Data Binding</a> | Single and bi-directional binding with nested scopes/repeats
| <a target="_blank" href="TIBET-Routing">Routing & History</a> | Signaling-based router with full browser history integration
| <a target="_blank" href="TIBET-Tag-System">Custom Tags</a> | Type-driven multi-phase tag processing with XML support
| <a target="_blank" href="TIBET-Forms">Forms</a> | Accessible fields, groups, shortcuts, formatters, and validators
| <a target="_blank" href="TIBET-XControls">Widgets/Controls</a> | XControls components and external UI library integrations


Additional TIBET modules cover a variety of enterprise standards you
may require including JSON Schema, XML Schema, XSLT, XMPP, vCard, and
more.


---

## TIBET Tools

TIBET's tools support every stage of development, every core development task,
and do it all with a focus on ease of use and eliminating anything that
interrupts flow.

From the TIBET CLI to TIBET Sherpa&#8482;, TIBET's tools are fully-integrated,
leveraging TIBET's configuration system and reflection metadata to
optimize your workflow.

TIBET's client-side tools (Sherpa, TSH, TDC, Test Harness) run in the browser
and are built with TIBET itself. The CLI is built on top of Node.js.

<br/>
<a name="tools" href="#"></a>

| TIBET Tool | Description / Features |
|:-----------|:-----------------------|
| <a target="_blank" href="TIBET-Command-Line">Command Line (CLI)</a> | More than a task runner, a TIBET command interface
| <a target="_blank" href="TIBET-Sherpa">TIBET Sherpa&#8482;</a> | Smalltalk-inspired browse/inspect/edit-while-it-runs IDE
| <a target="_blank" href="TIBET-Console">Developer Console (TDC)</a> | Interactive client console enhanced with TIBET Shell
| <a target="_blank" href="TIBET-Shell">TIBET Shell (TSH)</a> | Unix-inspired shell with pipes, redirects, and much more
| <a target="_blank" href="TIBET-Testing">TIBET Test Harness</a> | Single test harness for units, modules, and applications

<br/>

##### TIBET CLI

The `tibet` command gives you access to administration tools covering everything
from project creation through project deployment via an extensible command set:

<img alt="CLI Overview" src="./wiki/images/cli_overview.png"/>

<div width="100%" align="center">CLI Overview</div><br/>

Unlike common task runners, the `tibet` command interacts with your running
application, allowing it to leverage reflection and other TIBET logic to
optimize your development. For example, the `tibet test` command loads your
application and runs the same client-side tests you run from the Sherpa:

<img alt="tibet test" src="./wiki/images/cli_test.png"/>

<div width="100%" align="center">tibet test</div><br/>

Similarly, the `tibet reflect` command loads your application and produces
information from the TIBET OO subsystem's reflection APIs:

<img alt="tibet reflect" src="./wiki/images/cli_reflect.png"/>

<div width="100%" align="center">tibet reflect</div><br/>

---

##### Sherpa&#8482;

TIBET Sherpa&#8482; provides an immersive development experience that eliminates
reloads and streamlines development with a revolutionary prototype-to-production
workflow.

With a UI designed around the concept of a heads-up display or HUD, the Sherpa
lets you interact with your application while it runs, adding new tags,
constructing tags out of existing markup, adding data bindings, event handlers,
and much more...all without ever reloading or losing context.

<img alt="Sherpa Overview" src="./wiki/images/sherpa_overview.png"/>

---

<div width="100%" align="center">Sherpa&#8482; Overview</div><br/>

There's far too much functionality in the Sherpa to go into here. See the full
<a href="TIBET-Sherpa">Sherpa documentation</a> for an introduction to the major features of this
revolutionary development tool.

---

## TIBET Server Options
<a name="server" href="#"></a>

**TIBET server components are optional, TIBET is 100% server-agnostic.**

The TIBET client **works with any HTTP or WebDAV server** and includes expanded
support for JSON and XML data including support for key standards like JSON
Schema, XML Schema, JSON Path, and XPath. Got XML? Not a problem.

<br/>
<a name="servers" href="#"></a>

| Server Option | Description / Features |
|:--------------|:-----------------------|
| <a target="_blank" href="TIBET-Server">TIBET Data Server (TDS)</a> | Supported Node.js + Express-based TIBET server
| <a target="_blank" href="TIBET-CouchDB">TIBET + CouchDB</a> | TIBET applications hosted directly from CouchDB
| <a target="_blank" href="TIBET-Workflow">TIBET Workflow System (TWS)</a> | CouchDB change-driven micro-services engine

<br/>
##### TIBET Data Server (TDS)

For projects without an existing investment in a server technology or those
looking to migrate to a Node.js-based solution we provide the <a
target="_blank" href="TIBET-Server">TIBET Data Server (TDS)</a>, a server specifically
designed to support the TIBET client and our development tools.

<img alt="TDS Startup" src="./wiki/images/tds_startup.png"/>

---

<div width="100%" align="center">TDS Startup</div><br/>

##### TIBET+CouchDB

For applications suited to a NoSQL database <a href="TIBET-CouchDB"
target="_blank">TIBET+CouchDB</a> is a compelling solution. CouchDB's
native HTTP and JSON support make it a perfect complement to TIBET,
one we leverage for turnkey client/server, <a href="TIBET-Workflow"
target="_blank">workflow</a>, and collaboration solutions.

---

## TIBET Desktop Apps

We build TIBET by launching it from the file system rather than an HTTP server
in part to ensure we never become dependent on services or features that would
be unavailable should the network fail. TIBET is not just server agnostic, it's
server independent.

TIBET's server independence makes it a perfect option for desktop applications.

<br/>
<a name="desktop" href="#"></a>

| Desktop Option | Description / Features |
|:---------------|:-----------------------|
| <a target="_blank" href="TIBET-Electron">TIBET + Electron</a> | Desktop applications for Windows &#174;, Mac OS &#174;, and Linux &#174;
| <a target="_blank" href="TIBET-Zero-Server">Zero Server</a> | Run TIBET without a server or host container of any kind


<br/>
##### TIBET+Electron

Electron is a platform built from a combination of Node.js and Chrome, giving
you access to the "server-side" functionality of Node.js and the "client-side"
rendering capabilities of the Chrome browser. Electron applications run
on Windows&#174;, Mac OS&#174;, and Linux&#174; and aren't restricted by the
security limits associated with file-launched web applications.

<img alt="Electron Overview" src="./wiki/images/electron_overview.png"/>

---

<div width="100%" align="center">Electron Overview</div><br/>

---

## TIBET Cloud Services (Coming Soon)

To streamline development and deployment of TIBET applications we have two Cloud
services planned, the TIBET Tag Store&#8482; and TIBET Summit&#8482;, a
TIBET-specific tag-sharing service and hosted full-stack TIBET service respectively.

<br/>
<a name="services" href="#"></a>

| TIBET Cloud Service | Description / Features |
|:--------------------|:-----------------------|
| <a target="_blank" href="TIBET-Tag-Store">Tag Store&#8482;</a> | Think 'npm' for TIBET-related tags and components
| <a target="_blank" href="TIBET-Summit">TIBET Summit&#8482;</a> | Hosted TIBET+CouchDB and/or TIBET+TDS service

<br/>
##### The Tag Store&#8482;

The Tag Store is designed to provide an easy way to share custom tags
across your internal projects or with the public TIBET community if you
wish.

##### TIBET Summit&#8482;

TIBET Summit will provide an integrated way for you to publish your TIBET
applications to a hosted service specifically tuned for TIBET+CouchDB
applications.


---

## Additional Reading

<a name="tutorials" href="#"></a>
#### Tutorials

- <a href="TIBET-Quickstart-Guide"
  target="_blank">TIBET Quickstart Guide</a> - Hello World! for TIBET developers.


<a name="guidelines" href="#"></a>
#### Guidelines

- <a href="TIBET-FAQ" target="_blank">TIBET FAQ</a> - Answers to common
  TIBET-related questions.
- <a href="TIBET-For-JavaScript-Programmers"
  target="_blank">TIBET For JS Programmers</a> - JavaScript: the TIBET
parts.
- <a href="TIBET-Coding-Standards"
  target="_blank">TIBET Coding Standards</a> - The coding standard used in
TIBET source.
- <a href="TIBET-Troubleshooting" target="_blank">TIBET Troubleshooting</a> -
  Solutions to keep you developing smoothly.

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

**`tibet reflect` and `tibet apropos` work on your code as well.**

TIBET's tools use runtime metadata and their knowledge of your code to produce
documentation for both the library and your application code. All you need to do
is use jsdoc3 comment syntax and place your comments inside the method body.

See TIBET source code for examples on how to author for live runtime docs.

---

## License

TIBET is Open Source under the OSI-approved <a target="_blank" href="http://opensource.org/licenses/RPL-1.5">Reciprocal Public License (RPL)</a>.

You should read the license but, in short, the RPL requires those who deploy
applications incorporating RPL'd code to reciprocate by open sourcing their code.

Technical Pursuit Inc., the company behind TIBET, offers privacy waivers which
allow you to keep your source code private while helping to fund further TIBET
development. Read more about privacy waivers at <a target="_blank"
href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.

---

<img alt="The Pup" src="./wiki/images/thepup.jpg" width="20%" height="20%"/>

<a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi,%0A%0APlease%20contact%20me%20regarding%20a%20possible%20TIBET%20project.%0A%0A%0AThanks!%0A%0A">Contact us</a> for more information, or to discuss how we can assist you.
