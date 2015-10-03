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

TIBET's JSON support goes beyond the browser's built-in parsing and serialization.
TIBET fully supports JSON Schema, allowing you to generate and leverage validators
and formatters built automatically from JSON Schema definitions.

TIBET also includes full support for JSONPath, an XPath-like query language for
JSON data that provides standards-compliant syntax for binding to JSON content.

##### XML

If your server vends XML TIBET can save you the overhead of converting to JSON,
transporting JSON+template to the client, then merging them back into
markup.

TIBET lets you send XML to the client and use it as a model for data
binding or treat it as a "view" and either XSLT it into XHTML or render and
style it directly via CSS.

TIBET also supports both XML Schema and XPath, allowing you to
handle data validation using XML Schema and to bind your UI to XML
data using XPath expressions.

TIBET's XML support includes full support for XML namespaces and variety of W3C
XML standards allowing you to integrate seamlessly with legacy XML services.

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
- TIBET CouchApp

##### The TIBET-Express-CouchDB (TEC) Stack

The TEC Stack is an extremely scalable architecture that leverages the TIBET
client, the Node.js-based TIBET Data Server, and CouchDB.

The TIBET client and TDS integrate pouchdb so all three components of the TEC
stack support CouchDB's replication and changes feed for real-time
synchronization.

Depending on your requirements you can create a TDS-in-the-middle,
CouchDB-in-the-middle, or "peer" configuration where the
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

##### TIBET CouchApp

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
CouchDB clustering and replication.

#### Server Recap

TIBET offers some compelling server configuration options but remember:

**TIBET is 100% server-agnostic and can run standalone or with any HTTP server.**

<a name="servers" href="#"></a>

| Server Option | Video |
|:--------------|-------|
| Any HTTP Server | |
| <a href="The-TIBET-Server">TIBET Data Server (TDS)</a> |  |
| <a href="The-TEC-Stack">The TEC Stack</a> |  |
| <a href="TIBET-CouchDB">TIBET+CouchDB</a> |  |

Whatever your server, if it speaks HTTP it'll work with TIBET. Or skip
the server and build launch-from-the-desktop applications using TIBET and the
file system or Electron.

