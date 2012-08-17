# Overview

TIBET 5.0 is a reorganization and reconstruction of the entire TIBET framework
built to take full advantage of two key Javascript advances: Node.js and HTML5.

### Node.js

Prior to the emergence of Node.js TIBET was a client-only technology which made
use of an optional ultralight Ruby server to support development. 

With TIBET 5.0 our development server is being rebuilt entirely in JavaScript
and expanded to provide full-stack capability. 

### HTML5

"HTML5" is typically used as an umbrella term encompassing both HTML5 and CSS3.
The markup portions of HTML5 are, quite frankly, not all that compelling. They
simply codify things most web developers do via id, class, and ref attributes.
The JavaScript and implicit CSS3 portions of HTML5 are a different story.

TIBET 5.0 fully integrates support for sockets, threads, geolocation, caching,
SVG, CSS3, and more. Quite simply, HTML5 is the foundation TIBET has been
waiting for.

# Approach

To accomplish our goals for TIBET 5.0 we decided to treat the previous TIBET
codebase, encompassing over 300,000 lines of time-tested code, as a "parts bin"
rather than as a "foundation". The difference may sound subtle but it's not. 

TIBET 5.0 is being built on a clean foundation which pulls in time-tested parts
from the parts bin comprised of prior versions of TIBET. As each 5.0 module is
built, any code from the parts bin that can provide value is "ported" to meet
the requirements of version 5.0.

# Milestones

See the GitHub issues/milestones list for specific milestones and their related
tracking issues.
