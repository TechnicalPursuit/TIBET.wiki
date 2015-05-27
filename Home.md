### Welcome to the TIBET wiki!

---

##### Review the <a href="The-TIBET-FAQ" target="_blank">TIBET FAQ</a> for answers to the most common questions.

##### Read the <a href="TIBET-Release-Notes" target="_blank">Release Notes</a> for updates, changes, API deprecations, etc.

##### Scan the <a href="The-TIBET-Roadmap" target="_blank">TIBET Roadmap</a> for a look at our planned updates.

##### Code along with the <a href="TIBET-Quickstart-Guide" target="_blank">Quickstart Guide</a> and <a href="TIBET-Essentials" target="_blank">TIBET Essentials</a>.


---

#### The TIBET Framework

We like to say TIBET is **The Sum Of The Parts, Not Some Of The Parts&#8482;**;
our way of saying TIBET is a seamlessly integrated client-side stack that
replaces the need for assembling, integrating, and managing dozens of a la carte
components over time.

Each of TIBET's component layers works as a part of an engineered whole, sharing
configuration data, logs, primitives, types, signals, states, and metadata to
save you time and money getting to your initial release and throughout your
application lifecycle.

#### The TIBET Stack

The following table outlines TIBET's client-side stack working from the bottom
up. Where possible we've mentioned common a la carte alternatives, even when
such alternatives fall behind TIBET in scope. For example, class.js and
traits.js combined don't fully replace the functionality of TIBET's OO layer.
Cross-layer integration adds even more value.

<a name="stack" href="#"></a>

| TIBET layer | Video | Alternative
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

But wait, there's more ;)

#### The TIBET Toolchain

TIBET's integration focus doesn't stop with the client-side stack. From the CLI
to the Sherpa, TIBET's tools are also fully-integrated, leveraging TIBET's
client-side logic, shared configuration system, and runtime metadata to optimize
your workflow.

*Other than the CLI and Server (TDS) all of TIBET's tools run entirely
in the browser and are built with TIBET itself. The CLI and Server are built
using Node.js.*

As with the [client-side stack](#stack), while we reference typical
a la carte alternatives, the matchups aren't always equivalent. For
example, the TDS supports "live sourcing", a variation on livereload, except
nothing reloads, your client-side JS, CSS, and templates are patched in-situ
without losing client state. In addition, changes can flow the other
direction from the Sherpa to the TDS, preserving any client-side edits you make.

<a name="tools" href="#"></a>

| TIBET tool | Video | Alternative |
|:-----------|-------|------------:
| <a href="TIBET-Testing">TP.test.*</a> |  | jasmine + sinon + syn
| <a href="The-TIBET-Command-Line">TIBET CLI</a> |  | grunt / gulp / shelljs
| <a href="The-TIBET-Server">TIBET Data Server (TDS)</a> |  | livereload
| <a href="The-TIBET-Shell">TIBET Shell (TSH)</a> |  |  |
| <a href="The-TIBET-Console">TIBET Console (TDC)</a> |  |  |
| <a href="The-TIBET-Sherpa">Sherpa&#8482;</a> |  |  |

NOTE: The TDS is provided as an optional "full stack" server, not a requirement.

**TIBET is server-agnostic and can run 100% offline or with any HTTP server.**

Speaking of running with any HTTP server, TIBET is particularly well-suited to
integration with CouchDB and offers a number of benefits if you're already
running Couch. See our <a href="TIBET-CouchDB" target="_blank">TIBET+CouchDB</a>
tutorial for more information on creating CouchApps with TIBET.


#### TIBET Cloud Services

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

#### Additional Reading

##### API Docs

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
##### Tutorials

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
##### Guidelines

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
##### Workflows

- <a href="TIBET-Scripting"
  target="_blank">Scripting</a> - Using the TSH for interactive development and automation.

<a name="whitepapers" href="#"></a>
##### White Papers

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

