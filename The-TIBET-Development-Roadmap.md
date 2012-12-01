# Overview

To accomplish our goals for TIBET 5.0 we decided to treat the previous TIBET
codebase, encompassing over 300,000 lines of time-tested code, as a "parts bin"
rather than as a "foundation". The difference may sound subtle but it's not. 

TIBET 5.0 is being built on a clean foundation which pulls in time-tested parts
from the parts bin comprised of prior versions of TIBET. As each 5.0 module is
built, any code from the parts bin that can provide value is "ported" to meet
the requirements of version 5.0.

# Key Technologies

TIBET 5.0 is fundamentally a reorganization and refinement of the current TIBET
framework which is designed to take full advantage of two key, but relatively
recent, advances in web application development: Node.js and HTML5. 

### Node.js

Prior to the emergence of Node.js TIBET was a client-only technology which made
use of an optional ultralight Ruby server to support development. This server
handled basic HTTP and WebDAV verbs and allowed simple file access via WebDAV so
that client-side code could save edits to the server on behalf of the IDE.

With TIBET 5.0 our development server is being rebuilt in JavaScript and
expanded to provide full-stack functionality capable of supporting entire
applications. See [The TIBET Server](wiki/The-TIBET-Server) for more info.

With TIBET 5.0 you get all the power of TIBET, on both sides of the wire.

### HTML5

HTML5 is typically used as an umbrella term encompassing both HTML5 and CSS3.

The markup portions of HTML5 are quite frankly not that compelling since
they effectively codify things most good web developers already do via id,
class, and ref attributes.

The JavaScript and implicit CSS3 portions of HTML5 are a different story. 

New JavaScript APIs for application caching, 2D graphics, local storage,
sockets, threads, and geolocation offer a significant amount of power.

TIBET 5.0 lets you maximize your leverage of each of these technologies.

# Supported Platforms

TIBET 5.0 is designed from the ground up for today's rapidly evolving web, a web
that extends from your desktop to your phone and from your tablet to your TV. As
a result only browsers with native support for CSS3 and HTML5 are supported.

In addition to focusing exclusively on HTML5-capable platforms, we focus on
supporting those browsers which have market share figures large enough to
justify the engineering effort necessary to truly support the platform...and by
support we mean offering [commercial support contracts](http://www.technicalpursuit.com/support/index.html) with QOS guarantees.

Current supported platforms include:

Chrome 1.0+
Firefox 15.0+
IE 10+
Safari 5.0+

# Milestones

In the old days we'd have offered a nice detailed and completely unrealistic
schedule of when you might expect to see different features and releases.

Our approach these days is to leverage the GitHub issues/milestones list for
specific milestones and their related tracking issues. We combine the
information from that list with a lean project management approach which
effectively boils down to "take the next thing on the top of the stack, work it,
test it, ship it."

That said, we hope to ship our initial [Minimum Viable Product](wiki/The-TIBET-Minimum-Viable-Product (MVP\)) of TIBET 5.0 no later than Feb 1, 2013.

Once we ship our MVP release all milestones and scheduling will be managed
through GitHub issues. If you're reading this and its a) after Feb 1, 2013, and
b) we haven't shipped the MVP, feel free to ping us for an updated schedule.

