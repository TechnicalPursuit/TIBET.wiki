# TIBET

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
          ////////;,,,_       //   ,//////////;,_
                     '`'/,_   '/              `'///,_
                         `'/,_ /                   '//,
                            '/,/,                    '/_
                              `/,                     `/,
                                '                      `/
                                                       '/
                                                        /
                                                        '
---

#### The Sum Of The Parts, Not Some Of The Parts&#8482;

We like to say TIBET is The Sum Of The Parts, Not Some Of The Parts&#8482;,
our way of saying TIBET is a seamlessly integrated framework; one **focused on
solving both the business and technical problems** associated with
large-scale web development.

##### Full Client Stack

TIBET's <a href="https://github.com/TechnicalPursuit/TIBET/wiki#stack">client stack</a>
combines best-of-breed technology with unmatched standards support in a
comprehensive, vendor-supported stack that reduces technical risk.

##### Fully Tooled

TIBET's <a href="https://github.com/TechnicalPursuit/TIBET/wiki#tools">authoring tools</a>
let your team focus on standards-compliant markup, not JavaScript coding,
reducing the need for costly gurus, ninjas, and rock stars.

##### Full-Stack Option

<a
href="https://github.com/TechnicalPursuit/TIBET/wiki#server-options">Optional server components</a>
let you build and deploy collaborative Cloud applications based on a
fully-supported Node.js server with lightweight workflow support.


##### Fully Supported

<a target="_blank" href="http://www.technicalpursuit.com/support.xhtml">Affordable vendor-backed support</a> and
<a target="_blank" href="http://www.technicalpursuit.com/solutions.xhtml">development solutions</a> are available
from Technical Pursuit Inc., the company behind TIBET since 1999.

---

#### See TIBET in action on the <a target="_blank" href="https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A">TIBET JavaScript Channel</a>.

#### New to TIBET? Start with the <a href="TIBET-Quickstart-Guide" target="_blank">TIBET Quickstart Guide</a>.

---

## The TIBET Client

TIBET is primarily a client-side technology but it's not your typical
web client.

We built TIBET for enterprise applications, applications users run as their
main task, applications whose users depend on the keyboard and often
disregard the mouse, applications in service for years, applications with dozens
or hundreds of screens, applications you may be porting from VB, Delphi,
PowerBuilder or an old mainframe.

In the table below we've listed each layer of the TIBET client stack along with
typical a la carte alternatives used in the creation of custom stacks. As
you can see TIBET offers a comprehensive solution that would otherwise require
costly assembly, maintenance, and in-house support of a custom framework
from dozens of disjoint modules:

<a name="stack" href="#"></a>

| TIBET Layer | À la carte Stack Alternative(s)
|:------------|--------------------------------:
| <a target="_blank" href="TIBET-Configuration">Configuration</a> | - |
| <a target="_blank" href="TIBET-Loader">Loading</a> | require.js \| browserify
| <a target="_blank" href="TIBET-Logging">Logging</a> | log4javascript \| log4js
| <a target="_blank" href="TIBET-Primitives">Primitives</a> | underscore + jquery
| <a target="_blank" href="TIBET-OO">OO & Traits</a> | class.js + traits.js
| <a target="_blank" href="TIBET-Signaling">Signaling</a> | backbone \| postal.js
| <a target="_blank" href="TIBET-State-Management">State Management</a> | javascript-state-machine
| <a target="_blank" href="TIBET-Localization">Localization/I18N</a> | angular |
| <a target="_blank" href="TIBET-Devices">Devices</a> | - |
| <a target="_blank" href="TIBET-Services">Services</a> | request.js |
| <a target="_blank" href="TIBET-URIs">Data Models</a> | backbone \| angular
| <a target="_blank" href="TIBET-Paths">Queries/Paths</a> | jquery + jsonpath + xpath.js
| <a target="_blank" href="TIBET-Templating">Templating</a> | handlebars \| angular
| <a target="_blank" href="TIBET-Data-Binding">Data Binding</a> | angular
| <a target="_blank" href="TIBET-Routing">Routing & History</a> | director + history.js \| angular
| <a target="_blank" href="TIBET-Tag-System">Custom Tags</a> | angular
| <a target="_blank" href="TIBET-XControls">Widgets/Controls</a> | bootstrap \| react
| <a target="_blank" href="TIBET-Permissions">Users/Roles/Keys</a> | - |

Additional TIBET modules cover a variety of enterprise standards you
may require including JSON Schema, XML Schema, XSLT, XMPP, vCard, and
more.

---

## TIBET Tools

TIBET's integration focus doesn't stop with the client-side stack. From the CLI
to the Sherpa, TIBET's tools are also fully-integrated, leveraging TIBET's
client-side logic, shared configuration system, and runtime metadata to optimize
your workflow.

We're passionate about browser-based development, particularly fine-grained
context-sensitive development that lets you stay in the flow and avoid reloads,
compile cycles, and anything else that lowers productivity. Our tools reflect
that passion.


<a name="tools" href="#"></a>

| TIBET Tool | À la carte Tool Alternative(s)
|:-----------|------------------------------:
| <a target="_blank" href="TIBET-Testing">Test Harness</a> | jasmine + sinon + webdriver
| <a target="_blank" href="TIBET-Command-Line">Command Line (CLI)</a> | ( grunt \| gulp ) + shelljs
| <a target="_blank" href="TIBET-Console">Developer Console (TDC)</a> | Chrome DevTools |
| <a target="_blank" href="TIBET-Shell">Client Shell (TSH)</a> | - |
| <a target="_blank" href="TIBET-Sherpa">Sherpa&#8482;</a> | - |


*Other than the CLI and Server (TDS) all of TIBET's tools run entirely
in the browser and are built with TIBET itself. The CLI and Server are built
using Node.js.*

---

## Server Options

For projects without an existing investment in a server technology or those
looking to migrate to a Node.js-based solution we provide the <a
target="_blank" href="TIBET-Server">TIBET Data Server (TDS)</a>, a server specifically
designed to leverage the TIBET client and support our development tools.

For applications suited to a NoSQL database <a href="TIBET-CouchDB"
target="_blank">TIBET+CouchDB</a> is a compelling solution. CouchDB's
native HTTP and JSON support make it a perfect complement to TIBET,
one we leverage for turn-key client/server, <a href="TIBET-Workflow"
target="_blank">workflow</a>, and collaboration solutions.

**The TDS and CouchDB are entirely optional, TIBET is 100% server-agnostic.**

The TIBET client **works with any HTTP or WebDAV server** and includes expanded
support for JSON and XML data including support for key standards like JSON
Schema, XML Schema, JSON Path, and XPath. Got XML? Not a problem.

<a name="servers" href="#"></a>

| Server Option |
|:--------------|
| <a target="_blank" href="TIBET-Server">TIBET Data Server (TDS)</a> |
| <a target="_blank" href="TIBET-CouchDB">TIBET + CouchDB</a> |
| <a target="_blank" href="TIBET-Workflow">TIBET Workflow System (TWS)</a> |

Whatever your server, if it speaks HTTP or WebDAV it'll work with TIBET. Or skip
the server entirely and build pure desktop applications in TIBET.

## Desktop Apps

We build TIBET by launching it from the file system in part to ensure we never
become dependent on services or features that would be unavailable should the
network fail.

TIBET's server independence makes it easy to use with the
Electron platform if your goal is the development and deployment of
cross-platform desktop applications.

Electron is a platform built from a combination of Node.js and Chrome, giving
you access to the "server-side" functionality of Node.js and the "client-side"
rendering capabilities of the Chrome browser. Electron applications run
on Windows&#174;, Mac OS&#174;, and Linux&#174; and aren't restricted by the
security limits associated with file-launched web applications.

<a name="desktop" href="#"></a>

| Desktop Option |
|:---------------|
| <a target="_blank" href="TIBET-Electron">TIBET + Electron</a> |
| <a target="_blank" href="TIBET-Zero-Server">Zero Server</a> |

Looking to migrate off the desktop and into the Cloud? We have a pair of
Cloud-based services in the works that may interest you.

---

## Cloud Services (Coming Soon)

To streamline development and deployment of TIBET applications we have two Cloud
services planned, the TIBET Tag Store&#8482; and TIBET Summit&#8482;, a
TIBET-specific tag-sharing service and hosted TIBET+CouchDB service
respectively.

<a name="services" href="#"></a>

| TIBET Cloud Service |
|:--------------------|
| <a target="_blank" href="TIBET-Tag-Store">Tag Store&#8482;</a> |
| <a target="_blank" href="TIBET-Summit">TIBET Summit&#8482;</a> |

The Tag Store is designed to provide an easy way to share custom tags
across your internal projects or with the public TIBET community if you
wish.

TIBET Summit will provide an integrated way for you to publish CouchApps
built with TIBET to a hosted service specifically tuned for TIBET+CouchDB
applications.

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

**`tibet reflect` and `tibet apropos` can work on your code as well.**

TIBET's tools use runtime metadata and their knowledge of your code to produce
documentation for both the library and your application code. All you need to do
is use jsdoc3 comment syntax and place your comments inside the method body.

See TIBET source code for examples on how to author for live runtime docs.

## License

TIBET is Open Source under the OSI-approved <a target="_blank" href="http://opensource.org/licenses/RPL-1.5">Reciprocal Public License (RPL)</a>.

You should read the license but, in short, the RPL requires those who deploy
applications incorporating RPL'd code to reciprocate by open sourcing their code.

Technical Pursuit Inc., the company behind TIBET, offers privacy waivers which
allow you to keep your source code private while helping to fund further TIBET
development. Read more about privacy waivers at <a target="_blank"
href="http://www.technicalpursuit.com/license.xhtml">http://www.technicalpursuit.com/license.xhtml</a>.
