### Welcome to the TIBET development wiki!

The content here is focused on conceptual, design, and
use case documentation for TIBET.

Detailed API documentation is generated from within TIBET itself
via the `:man` command.

For more information on TIBET and TPI products and services see <a
href="http://technicalpursuit.com" target="_blank">technicalpursuit.com</a>.


<a name="elements" href="#"></a>
# The Elements Of TIBET

As discussed <a href="http://technicalpursuit.com/docs/TheKeysToTIBET.pdf"
target="_blank">elsewhere</a> TIBET is focused on improving web
development on two axes:

- Architecture - How application layers are organized and distributed, and
- Authoring Model - How application components are authored and shared.

```
TODO: Architecture & Authoring Diagram
```

<a name="architecture" href="#"></a>
### Architectural Elements

TIBET's architecture is organized around four primary functional elements:

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Kernel"
target="_blank">The Kernel</a> - A stable API foundation across web
browsers/servers.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Grid"
target="_blank">The Grid</a> - A unified signaling, routing, and data binding
subsystem.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Shell"
target="_blank">The Shell</a> - A Unix-inspired execution engine for
semantic markup.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-System"
target="_blank">The Tags</a> - An authoring system for developing
via semantic tags.

There's an optional "Fifth Element" which supports a full-stack TIBET
architecture:

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Server"
target="_blank">The Server</a> - An optional component for running
full-stack TIBET applications.

<a name="authoring" href="#"></a>
### Authoring Elements

Authoring in TIBET centers on being efficient and effective with:

##### Core OO, APIs, and Tags

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Getting-Started"
target="_blank">Getting Started With TIBET</a> - Installing and writing your
first TIBET application.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-OO"
target="_blank">OO In TIBET</a> - Organizing JavaScript
functionality via classical OO types.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Standard-Library"
target="_blank">TIBET's stdlib</a> - Taking advantage of pre-built types
and native type extension APIs.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Semantic-Tags"
target="_blank">Semantic Tags</a> - Tying application components to
types via MVC and tags.

##### Core Subsystems & Sugars

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Signaling"
target="_blank">Signaling</a> - Responding to native and semantic events
and signals.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Routing"
  target="_blank">Routing</a> - Responding to URLRequests and URL
hash/history changes.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Templating"
target="_blank">Templating</a> - Producing output by mixing static content and
live data.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Data-Binding"
target="_blank">Data Binding</a> - Simplifying MVC authoring using data
binding sugars.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Forms"
target="_blank">Forms</a> - Making sophisticated forms user interfaces.

##### Core Development Processes

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Loader"
target="_blank">Loading</a> - Packaging and loading application
components for maximum efficiency.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Scripting"
  target="_blank">Scripting</a> - Using the TIBET Shell (TSH) for
interactive development and automation.
- <a href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Testing"
  target="_blank">Testing</a> - Driving development with TIBET's
OO-based TDD/BDD testing infrastructure.

# Tools and Tags

<a name="tools" href="#"></a>
### TIBET's Tools

TIBET's tools let you work interactively while your application runs:

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Command-Line-(CLI)"
target="_blank">The CLI</a> - A node.js-based command line for
application and server management.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Console"
target="_blank">The Console</a> - A fully-interactive client-side TIBET
Shell (TSH) terminal.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Sherpa"
target="_blank">The Sherpa&trade;</a> - A fully-immersive Smalltalk-inspired
development environment.
<a name="tags" href="#"></a>

### TIBET's Tags

The standard tag set and your custom tags create a powerful toolbox:

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Library"
target="_blank">TIBET's taglib</a> - A standard library of UI, action,
  and info tags.
- TODO: namespace-qualified subsets here. (bind, exist, tibet, tsh, ui,
  xmpp etc.)

### The Tag Store&trade;

TIBET's <a
href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Tag-Store"
target="_blank">Tag Store&trade;</a> is a clearinghouse for TIBET tags
and tools.


<a name="elements" href="#"></a>
# Additional Reading

<a name="quickrefs" href="#"></a>
### Quick References

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-vs-JS"
  target="_blank">TIBET vs. JavaScript</a> - Coverage of the
authoring changes TIBET requires for success.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Best-Practices"
  target="_blank">TIBET Best Practices</a> - A set of best-practice
guidelines specific to TIBET development.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Design-Patterns"
  target="_blank">TIBET Design Patterns</a> - A look at common design
patterns and how to implement them.
- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/The-TIBET-Cookbook"
  target="_blank">TIBET Cookbook</a> - A collection of common authoring
questions and TIBET solutions.

<a name="casestudies" href="#"></a>
### Case Studies

- <a href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-TodoMVC"
  target="_blank">TIBET TodoMVC</a> - A in-depth walkthrough of
authoring <a href="http://todomvc.com/" target="_blank">TodoMVC</a> in TIBET.

### Assistance for developers using other libraries

- <a
  href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-For-Knockout"
  target="_blank">TIBET For Knockout Developers</a> - A look at how common
  Knockout patterns map to similar TIBET concepts.
<a name="whitepapers" href="#"></a>

### White Papers

- <a href="http://technicalpursuit.com/docs/TheZenOfTIBET.pdf"
  target="_blank">The Zen Of TIBET</a> - A look at the problems, principles, and
priorities driving TIBET's design.
- <a
  href="http://technicalpursuit.com/docs/TheKeysToTIBET.pdf"
target="_blank">The Keys To TIBET</a> - Architecture and authoring model
are the real keys to TIBET's efficiency.
- <a
  href="http://technicalpursuit.com/docs/TheOriginsOfTIBET.pdf"
target="_blank">The Origins Of TIBET</a> - Making web users and
developers more efficient led us to build TIBET.

