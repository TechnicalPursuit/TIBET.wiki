# Overview

The TIBET Command Line (CLI) provides a user interface and execution context for
a [TIBET Shell](wiki/The-TIBET-Shell) instance. As a result, the CLI can run on
both the client and server, albeit with different user interface details and
different command sets.

In both environments the CLI's input interface resembles a simple REPL where you
can enter a command and see the results of its output.

On the server the CLI user interface is fairly simplistic, consistent with most
command line tools.

In the client the CLI leverages the full power of CSS3, SVG, and HTML5 and can
produce output which includes anything a web browser is capable of rendering.

The differences in the two environments are largely a result of differing
commands, commands which are implemented as standard TIBET XML tags.

# Server-Side CLI

On the server the CLI is invoked through the 'tibet' command. This command is a
simple node.js script which creates a TSH instance, a simple UI to handle I/O,
and which then waits for your input.

As with all TSH processing, input to the CLI's TSH instance is mapped to tags
which are then executed. So the tibet script's command set is a tag set. 

On the server side the CLI's command set is focused on three activities: 

- application development
- runtime administration
- interactive scripting

### Application Development

Application development here refers to the various "development lifecycle"
events all applications require. This includes:

- application creation
- application extension
- application testing
- application packaging
- application deployment

##### Application Creation/Extension

tibet> clone {template} {target}

Builds a new application or component named {target} by cloning a template
referenced by {template}. You can clone any application (or any template of any
scale for that matter) using this command. The template and target specifiers
are expected to be URIs (typically file:// uris or TIBET virtual uris).

##### Application Testing

tibet> test {target}

Runs any tests found for the {target} provided. TIBET's testing model differs
from most frameworks in that TIBET uses reflection to find tests, not directory
or file scanning. If the type or object you target doesn't have any tests loaded
it's up to that type to load them in response to this command. In this context
the target is expected to be an object reference or URN which resolves to one.
You can test an application by referencing the Application type (or subtype).

##### Application Packaging

tibet> pack {target}

The pack command can package any target by leveraging methods on the target
object. Like much of TIBET, the pack command works with the targeted object's
Type to invoke methods specifically optimized for that target's assets.

Assets in this context usually means CSS, images, JS files etc. and this can
be at the scope of a tag, a namespace (tag set), or an application.

During minification/compilation assets can be inlined, concatenated, etc. to
to optimize performance. TIBET's manifest structure provides metadata sufficient
to do a properly optimized build.

##### Application Deployment

tibet> deploy {source} {target} 

Deploys an application or component to a target. As with other commands this
command expects the source and target to be URIs of one form or another
(although certain shortcuts are possible for common targets).

In this case the target is resolved first, and then asked to process a deploy()
operation with the source as input. So a target which resolves to "Heroku"
might do a Heroku-specific deployment thanks to logic on a hypothetical Heroku
type.

### Server Administration

Common commands for TIBET administration include:

- server start - start a new server root node.
- server stop - stop a running server node.
- server restart - restart a running node.
- server load - load a module into a node.
- server unload - unload a module from a node.

We won't go into detail here as the pattern should be clear by now. Each command
looks up a tag, in this case, the <tsh:server> tag, and uses the rest of
the command line to provide that tag with attribute/child content as parameters.
The specifics of what happens next are up to the tag :).

### Client-Side CLI

The CLI in the client doesn't operate any differently, it just has a few
different command options available to it since it's focused on browser
development. As a result commands for running interactive JavaScript, or
rendering interactive HTML snippets, are a larger part of the tag set.


