We're constantly extending, refining, and tuning TIBET to make sure it offers
the best features across a broad functional spectrum. For TIBET that means the
CLI, the framework, the TIBET Development Server, and our client-side tools.

We've also got a few Cloud services planned: the TIBET Tag Store&#8482;, and
TIBET Summit&#8482;, a hosted TIBET+CouchDB solution slated for late 2015.

---

### Quarterly Focus

Q1 is focused on the CLI and framework with some Sherpa foundation work.

Q2 efforts will focus heavily on the TIBET Development Server and Sherpa.

Q3 will focus on bringing the TIBET Tag Store and related tools to life.

Q4 is currently targeted at getting a preview of TIBET Summit running.

---

### Command Line

##### apropos

A new command to list --cli, --types, --methods, etc. which are related to a
term or phrase. This command will augment the `tibet reflect` command to allow a
broader form of documentation search to help TIBET onboarding.

##### clone

- Add types to the list of clonable dna to make type creation easier.
- Add support for --refresh flag to allow updating an existing project.

##### deploy

- Complete initial implementation of a deploy command for current DNA.
- Ensure all new DNA templates include a deploy command template.

##### freeze

- Improve filtering of packages to reduce upload size for CouchApps.

##### lint

- Add --comments option to verify comment existence, format, etc.
- Expand support for validating/checking non-JavaScript resource types.

##### patch

A new command to apply patch files generated from the client-side tools. We
currently build patch files in the client in response to method edits. This
command will give us a controlled way to apply these change set files.

##### reflect

- Expand documentation display for types, methods, and primitives.
- Add support for --senders and --implementers for method names.

##### release

- Generalize TIBET's release command to support customer applications.
- Ensure the release command and deploy commands coordinate properly.

##### rollup

- Improve JS code condenser by leveraging Esprima more directly.
- Add support for other content types, not just JavaScript rollups.

##### test

- Save timing and result data from test runs to support testing dashboard.
- Add support for running just the last failed tests. Useful during iteration.

##### watch

- Generalize the current :watchFS command to handle FS, CouchDB, etc.

##### unwatch

- Generalize the :unwatchFS command to handle FS, CouchDB, etc.

### The Framework

Our framework focus for Q1 and Q2 centers on workflow, stability, and
performance refinements as we move from beta to final release status.

We're also refining our service interfaces and our support for TIBET
running directly from CouchDB.

##### CouchDB

We continue to expand the functionality of our TIBET+CouchDB pairing so it can
handle anything from a simple wiki to mission-critical web applications. In
pursuit of that goal we'll be improving mapping of CouchDB URLs to TIBET Content
types, expanding our sync support, and adding more database administration
features. We'll also be adding DNA for additional hosting environments.

URI/Content Mapping

- Improve Content mapping to support fine-grained URL result mappings.
- Create CouchDB-specific subtypes for result set Content handling.
- Refine CRUD methods of Content types, particularly CouchDB content types.

Change Notification

- Complete data-binding CRUD signaling for "downward" change notification.
- Formalize commands and signals for CouchDB changes feed notifications.

Synchronization/Replication

- Formalize runtime toggling in URIs to switch between pouchdb and CouchDB.
- Formalize sync APIs for URIs to improve program control over replication.

Administration

- Remove dependency on couchapp module; implement "pushdb" natively.
- Expand command-line support for additional CouchDB administration tasks.
  Examples include being able to control replication, to manage views and design
  documents, to activate/deactivate hosted administration, etc.
- Add CouchDB-specific types for adminstration interfaces. This includes types
  for servers, databases, views, etc. These types are specifically targeted at
  supporting Sherpa-based CouchDB administration.

##### DNA

- Add dna for Heroku-hosted applications based on our current site template.
- Add dna for template Amazon-hosted applications using our S3 support.
- Add dna for hosting via Google App Engine using Node.js foundation.
- Add dna for hosting on an Azure environment for our M$-centric customers.

##### Performance

- Expand on kernel and test harness instrumentation options for capturing
  additional timing data. You can't tune what you don't measure :).
- Augment current signaling APIs with those defined in the wiki
  at <a target="_blank" href="TIBET-Asynchronicity">TIBET Asynchronicity</a>
  especially as they relate to workflow.
- Complete the implementation of the new Event Tap, Event Hub, and Responder
  Chain designs outlined in the Grid and Signaling wiki docs.
- Complete factoring the kernel as defined in <a target="_blank"
  href="The-TIBET-Kernel">The TIBET Kernel</a>. This will shrink the
  "base" kernel for faster boot times and broader device support.

##### Services

- Add URI type methods/sugars to replace need to code to Service APIs.
- Finalize TP.core.Service subtypes for Workers, Sockets, and SSE's.
- Support Promise APIs in places where HTML5 API will be adding them.
- Integrate TP.core.Job with Workers as appropriate.
- Expand service endpoint support to include Google App interfaces such as
  Gmail, Google Docs, GDrive and other Enterprise data access APIs.

##### Stability

- Docker-based container distributions for isolating testing and development.
- Integrate with Sauce Labs or similar service to test 5 browser platforms.
- Continue porting tests from TIBET 3.x test harness into the 5.x harness.

##### Workflow

- Expand on reflection APIs for senders/implementers and related metadata.
- Expand reflection APIs to track "worklist items" such as TODOs and tests.
- Refine support on Function instances for editing, patching, replacing code.
- Reimplement the "change log" functionality to track client-side code changes.

### TIBET Server (TDS)

We have a lot of plans for expanding and improving the TIBET Development Server
(TDS) throughout the middle of 2015. These updates focus on three key functional
areas: application support, testing support, and tooling support. Our goal is to
ultimately make the TDS a fully-functional TIBET application server.

##### Application Support

- Integrate OAuth2 and other authentication logic to secure server access.
- Complete modularizing library kernel to support server-side TIBET kernel.
- Integrate TSH support at the server for scriptable data processing via TSH.
- Integrate services for server-side data access via TP.core.URI and its
  subtypes to mirror data access in the TIBET client.
- Augment CLI 'start' command with restart, reload, etc. for live server admin.
  These features should integrate with server-side TIBET kernel code such as the
  dynamic loader, metadata system, etc.

##### Testing Support

- Complete integration of pouchdb-express module for CouchDB testing.
- Integrate URI mapping to support easy mapping to static test data.
- Add support for capturing test run data from client-side test runs.

##### Tooling Support

- Expand support for Sherpa integration, particularly for live sourcing.
- Improve file system update options for blending client-side patch files.
- Add support for updating TIBET package configurations with new files.
- Add support for listing manifest file references for "project browsing".

### TIBET Shell (TSH)

Our primary focus for the TSH over the coming months is performance tuning.
We'll also be making some additions to support larger scripts and completing the
core command list for the tsh namespace.

##### Commands

- Complete primary command set as defined by the output from :help.
- Implementation of branch/switch/loop tags to support larger scripts.
- History and aliasing upgrades to help support Sherpa tool requirements.

##### Performance

- Rewrite parser to use Peg.js for a more consistent, controllable syntax.
- Restructure subcommands to leverage Promises rather than Signals  This should
  improve both performance and debugging capability.


### TIBET Sherpa&#8482;

Today's Sherpa implementation combines TIBET's "world tag" ZUI backplane,
dynamic "framing", the TIBET Developer Console (TDC), the "halo" UI
manipulation tool, and our browsing component aka "the navbays".

The Sherpa is driven via a reflective focus, inspect, edit model.
Focusing on an item is done via the halo, the navbays, or search. Focused
elements can display a type-specific inspector in response to focus events.
Editing an item activates a type-specific editor and so on. The Sherpa itself is
an API harness for tools.

The Sherpa derives much of its power from leveraging type methods on target
resources. Each Sherpa tool can define one or more reflection methods to acquire
type-specific subpanels for use. Expansion of the Sherpa reflection APIs and
implementation of custom panels for common types is an ongoing task for 2015.

Near-term development of tooling centers around completing the primary tools for
each of the "tool cells" in the edge framing. These cells are typically referred
to by compass point as in North (top center), East (right center), West (left
center), etc. In a default Sherpa configuration the TDC is South, the NavBays
are North.

##### North-West

- An "about tool" tied to the TIBET icon currently displayed in this corner.
- Display the current name and version for both TP and APP components.
- Optionally provide access to application preferences and/or configuration.

##### North (NavBays)

- Add additional "resources" for browsing. A "resource" in this context is a
  root object which can be navigated via the navbay logic and displayed.
  Examples are the DOM tree, local storage key/values, pouchdb storage, the
  TIBET type hierarchy, TIBET metadata, etc.
- Add/expand on state icon support. Based on the resource being browsed we can
  display one or more icons such as whether a method has unit tests, whether a
  type has comments, and other "quality control" metrics.
- Make the top-level resource list configurable. This will allow the Sherpa's
  framing to be used as a general purpose application frame where custom tools
  could replace those of the Sherpa in customer application contexts.

##### North-East

- Add a "search tool" for querying and then focusing the navbay path on a
  particular item. Search would be done via URI or query path where the
  path can be an XPath, a CSS query, or any other query supported by TIBET.

##### West

- A TSH "history and snippets" display serving as a "menu" of sorts. History and
  snippets will be separated by a split-bar per TDC/TDP UI mock images.
- Single-click loads the TDC command line, double-click loads/run the entry.
- Hover should show a tooltip of the content of the entry.
- Color should be used to show success/failure for history entries.
- Entries should also support drag-and-drop actions into the UI frame.

##### East

- A "workflow guide" displaying one or more actions separated by split bars.
  Actions include TODO items from code, missing tests, failed tests,
  or other edits inferred by reflection data or other means.
- Selecting an action from the worklist focuses the navbays on the object.
- Double-click focuses the navbays and opens the object's editor panel.
- Color, font, etc. should follow pattern from the history+snippets tool.

##### South-West

- A "logging tool" providing for configuration and display of all TIBET logs.
- Access to all loggers and appenders as needed to quickly configure them.
- Display of one or more logs in a copy/paste capable output cell.

##### South (TDC)

The TDC is our command line interface to TIBET via the TIBET Shell. The TDC is
essentially a pure UI for displaying command input and output for the shell so
our focus here is on UI-specific upgrades to improve workflow.

- Continue to refine tsh:pp support for all types to improve output display.
- Add drag-and-drop support to/from other Sherpa tools.
- Add drag-and-drop support to/from the file system.

##### South-East

- A "testing tool" providing access to, and control over all testing.
- Activate a test sequence.
- Display reflection data on available tests.
- Display data from last test run.
- Configure test control flags and test log settings.

##### The "World"

The "World" is a common backplane layer for the entire Sherpa. This layer
contains one or more iframes which we refer to as "screens". Each screen is
capable of holding a unique browser page for development and/or tooling. As we
expand the Sherpa's functionality we'll be adding more complete zooming ui aka
ZUI functionality to the current sherpa:world tag.

- Expand on screen layout to support arbitrary zoom and screen positions.
- Upgrade the TSH :screen command to list/switch between screens.
- Add :world command to support setting world zoom factor, position, etc.
- Integrate mouse/keyboard command shortcuts for world manipulation.
- Expand on current toolbar support for common world screen layouts.


### The Tag Store&#8482;

The TIBET Tag Store&#8482; is a CouchDB-hosted service for sharing custom TIBET
tags and components initially slated for Q3-2015.

Modeled loosely on the npm module system, the Tag Store implementation requires
a combination of CouchDB and CLI development:

##### CouchDB

- Define initial document structure for tag metadata.
- Define initial views and design documents in support of CLI requirements.
- Stand up a working CouchDB instance for testing the CLI extensions.

##### CLI extensions

- Add config flags specific to the Tag Store such as db name, uri, etc.
- tibet install: install one or more components from the Tag Store.
- tibet pack: prepare components for publication to the Tag Store.
- tibet publish: publish one or more components to the Tag Store.
- tibet tags: search the Tag Store for tags matching one or more criteria.


### TIBET Summit&#8482;

TIBET Summit&#8482; is a hosted TIBET+CouchDB service planned for mid-to-late
2015. Key features of TIBET Summit include container-based deployment and
full TIBET CLI and Sherpa support.

##### Containers (Docker)

- Docker-based container configuration of all TIBET+CouchDB components.
- Ability to choose/migrate between Docker-compatible hosting services.

##### Tooling

- CLI support for managing containers, hosts, and cluster configuration. This
  includes being able to configure, deploy, migrate, scale, and otherwise
  control the configuration of the CouchDB cluster and TIBET layer.
- Sherpa-based CouchDB administration similar to Futon...but better :). This
  tooling is based on Dataspace, our circa-1994 general purpose data browsing
  and data administration tool for NeXT, modernized for the web and TIBET.

