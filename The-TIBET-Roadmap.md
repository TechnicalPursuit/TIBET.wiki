We're constantly adding, refining, and tuning TIBET to make sure it offers the
best features across a broad functional spectrum. For TIBET that means the
CLI, the framework, the TIBET Development Server, and our client-side tools.

We've also got a few Cloud services planned: the TIBET Tag Store&#8482;, and
TIBET Summit&#8482;, a hosted TIBET+CouchDB solution slated for late 2015.

---

### Quarterly Focus

Q1 is focused on the command line and framework portions of TIBET.

Q2 efforts will focus more heavily on the TIBET Development Server.

Q3 will focus on bringing the TIBET Tag Store and related tooling to life.

Q4 is currently targeted at getting a preview of TIBET Summit running.

---

### Command Line

##### apropos

A new command to list --cli, --types, --methods, etc. which are related to a
term or phrase. This command will augment the `tibet reflect` command to allow a
broader form of documentation search to help TIBET onboarding.

##### clone

- Add types to the list of things clonable to make type creation easier.
- Add support for --refresh flag to allow updating an existing project.

##### deploy

- Complete initial implementation of a deploy command for current DNA.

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

##### rollup

- Improve JavaScript code condenser by leveraging Esprima more extensively.
- Add support for other content types, not just JavaScript rollups.

##### test

- Add support for running just the last failed tests. Useful during iteration.

##### watch

- Generalize the current :watchFS command to handle FS, CouchDB, etc.

##### unwatch

- Generalize the :unwatchFS command to handle FS, CouchDB, etc.

### The Framework

Our framework focus for Q1 and Q2 centers on stability and performance
refinements as we move from preview to beta to final release status. We're
also continuing to refine our service interfaces and our support for
CouchDB.

##### CouchDB

We continue to work to make TIBET+CouchDB a compelling combination that can
handle anything from a simple wiki project to the most advanced mission-critical
web applications. In pursuit of that goal we have a lot of work planned around
making it easy to map CouchDB URLs to TIBET Content types capable of being
bound, saved, updated, removed, or queried without the need for custom code.

URI/Content Mapping

- Improve Content mapping to support fine-grained URL result mappings.
- Create CouchDB-specific subtypes for result set Content handling.
- Refine CRUD methods of Content types, particularly CouchDB content types.

Change Notification

- Implement data-binding CRUD signaling for "downward" change notification.
- Formalize commands and signals for CouchDB changes feed notifications.

Synchronization/Replication

- Add runtime toggling in URIs to switch between pouchdb and CouchDB.
- Formalize "sync" APIs for URIs to improve control over replication.

Administration

- Add CouchDB-specific types for adminstration interfaces. This includes types
  for servers, databases, views, etc. These types are specifically targeted at
  supporting Sherpa-based CouchDB administration.

##### Performance

- Expand on kernel and test harness instrumentation options for capturing timing
  from test runs and certain key system hubs.
- Replace current signaling APIs with those defined in the wiki design draft
  at <a target="_blank" href="TIBET-Asynchronisity">TIBET Asynchronicity</a>.
- Complete the implementation of the new Event Tap, Event Hub, and Responder
  Chain designs for signal processing.
- Complete factoring the kernel as defined in <a target="_blank"
  href="The-TIBET-Kernel">The TIBET Kernel</a>. This will shrink the
  "base" kernel for faster boot times and broader device support.

##### Services

- Finalize TP.core.Service subtypes for Workers, Sockets, and SSE's.
- Support Promise APIs in places where HTML5 API will be adding them.
- Integrate TP.core.Job with Workers as appropriate.

##### Stability

-
-

### TIBET Server (TDS)

We have a lot of plans for expanding and improving the TIBET Development Server
(TDS) over the first two quarters of 2015. These updates focus on three key
functional areas: application support, testing support, and tooling support.

##### Application Support

- Integrate OAuth and other authentication logic to secure server access.
- Complete modularizing library kernel to support server-side TIBET kernel.
- Integrate data access hooks for server-side data access via TP.core.URI.
- Expand dna templates to include default content for Express development.

##### Testing Support

- Complete integration of pouchdb-express module for CouchDB testing.
- Integrate URI mapping to support easy mapping to static test data.

##### Tooling Support

- Expand support for Sherpa integration, particularly for live sourcing.
- Improve file system update options for blending client-side patch files.
- Add support for managing boot system package configuration XML files.


### TIBET Shell (TSH)

Our primary focus for the TSH over the coming months is performance tuning.
We'll also be continuing to expand the list of supported shell commands.

- Rewrite parser to use Peg.js for a more consistent, controllable syntax.
- Restructure subcommands to leverage Promises rather than Signals.
- Complete re-implementation of primary command set as defined by the current
  output from :help.


### TIBET Sherpa&#8482;





### The Tag Store&#8482;

The TIBET Tag Store&#8482; is a CouchDB-hosted service for sharing custom TIBET
tags and related components.

##### CLI extensions

- tibet install: install one or more components from the Tag Store.
- tibet pack: prepare components for publication to the Tag Store.
- tibet publish: publish one or more components to the Tag Store.


### TIBET Summit&#8482;

TIBET Summit&#8482; is a hosted TIBET+CouchDB service planned for mid-to-late
2015. Key features of TIBET Summit include:

- A scalable hosted CouchDB installation with TIBET preloaded for use.
- TIBET-based CouchDB administration similar to Futon...but better :).



