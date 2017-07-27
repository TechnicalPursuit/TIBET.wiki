<img alt="CouchDB" src="./images/tibet_couchdb.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Turnkey NoSQL application architecture combining TIBET and CouchDB.
- Highly-scalable server with built-in conflict detection and replication.
- Offline operation with online syncing thanks to PouchDB integration.
- Integrated lightweight workflow via the <a target="_blank"
href="TIBET-Workflow">TIBET Workflow System (TWS)</a>.
- Command-line support via `tibet couch` and `tibet tws` commands.

---

<a name="tldr" href="#"></a>
# tl;dr

TIBET provides turnkey support for <a target="_blank"
href="http://couchdb.apache.org/">CouchDB</a>, making it easy to create
NoSQL-backed applications, including applications which boot directly from
CouchDB.

#### Create a CouchDB-bootable TIBET project

```bash
tibet clone {{appname}} --dna couch
cd {{appname}}
tibet init
```

#### Export Credentials

If your CouchDB installation requires authentication you should export the
proper environment variables to supply them for use by the CLI:

```bash
export COUCH_USER={username}
export COUCH_PASS={password}
```

#### Create Project Database

Use `tibet couch createdb` to prompt you and create a project database:

```bash
tibet couch createdb
...
```

#### Marshal Project Resources

All library and application resources need to be ready to launch so do a `build`
(to create application bundles) and a `freeze` to snapshot resources for upload:

```bash
tibet build                     # build application packages
...
tibet freeze --raw --force      # snapshot library resources
...
```

#### Populate/Update Database

Having marshalled your application and library via `build` and `freeze` you can
populate your CouchDB database via the `tibet couch pushapp` command:

```bash
tibet couch pushapp
...
application ready at http://127.0.0.1:5984/{{db_name}}/_design/{{appname}}/index.html
```

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

#### [Getting Started](#starting)
- [Installing CouchDB](#install)
- [Creating A TIBET+CouchDB Project](#clone)

#### [Database Operations](#db)
- [Confirm CouchDB Is Running](#confirmcouch)
- [Creating A Project Database](#createprojdb)
- [Pushing Your App To CouchDB](#pushapp)
- [Removing Your Project Database](#removedb)
- [Viewing Your App In CouchDB](#appincouch)

#### [Development](#dev)
- [Running Your CouchDB App](#start)
- [Freezing TIBET Library Code](#freeze)
- [Thawing TIBET Library Code](#thaw)
- [Adding Workflow Support](#workflow)
- [Adding CORS Support](#cors)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

Before the advent of the web most enterprise applications were built with a
Client/Server architecture. The servers? Relational databases like Oracle,
Sybase, and DB2. The clients? Desktop applications built with PowerBuilder,
Delphi, Visual C++, et. al. On the wire? Pure data sent on transactional
boundaries.

Today's terminology of microservices, REST APIs, and NoSQL tends to obscure it
but in many ways the web is returning to that Client/Server model, one where
powerful clients (HTML5 browsers) access server-side logic (RESTful
microservices) and the content on the wire (XML or JSON documents) is pure data
sent on transactional boundaries.

CouchDB was designed specifically for this "Web Client/Server" era. It's a
NoSQL database that communicates via HTTP and JSON. A database with built-in
replication, version-based conflict detection, and change notification. A
database whose views, queries, and procedures are written in JavaScript. A
database that can host web applications itself.

We're not suggesting that every web application is a suitable target for
this approach, but a surprising number of small business and department-level
applications formerly built using VisualBasic, Delphi, etc. are perfect
targets for TIBET+CouchDB.

---
<img alt="TIBET+CouchDB" src="./images/couchdb_launch.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Example</div><br/>

The screen above shows a default TIBET project startup page but a closer look
shows this application launched directly from CouchDB with no application
server or other components required. TIBET handles the client logic, including
running offline if needed. CouchDB handles the session, storage, clustering, and
replication. For customer-facing versions put it all behind <a target="_blank"
class="external" href="http://www.nginx.com">nginx</a> and you're good to go.

**Combining TIBET with CouchDB makes good technical and business sense.**

CouchDB provides scalability, clustering, versioning, replication, and change
notification. TIBET provides a framework powerful enough to build pure
Client/Server web applications.

With fewer moving parts your development, deployment, and production operation
are simplified. With a more distributed architecture you get increased
scalability, increased fault tolerance, faster development, and lower total cost
of ownership.

With TIBET+CouchDB you can progress seamlessly from prototype to production,
from demo app to department app to Cloud app.

<a name="recipes" href="#"></a>
# cookbook

<a name="starting" href="#"></a>
### Getting Started

<a name="install" href="#"></a>
#### Installing CouchDB

For local development purposes you can install the latest CouchDB for your
platform by following the instructions at the <a target="_blank"
href="https://couchdb.apache.org/">CouchDB Home Page</a>.

When you're done use `curl` or a similar command to confirm CouchDB is
ready:

```bash
$ curl -X GET http://127.0.0.1:5984

{"couchdb":"Welcome","version":"2.0.0","vendor":{"name":"The Apache Software Foundation"}}
```

<a name="clone" href="#"></a>
#### Creating A TIBET+CouchDB (CouchDB-bootable) Project

TIBET+CouchDB projects are built using TIBET's standard `tibet clone`/`tibet
init` approach. Simply add `--dna couch` to get a CouchDB-bootable project:

*A 'default' TIBET project can also connect to and observe change feeds
from CouchDB. Only use the 'couch' DNA if you also intend to launch your
application directly from CouchDB.*

```bash
$ tibet clone {{appname}} --dna couch
$ cd {{appname}}
$ tibet init
```


<a name="db" href="#"></a>
### Database Operations

<a name="confirmcouch" href="#"></a>
#### Confirming CouchDB Is Running

Use `curl` or a similar command to confirm CouchDB is accessible:

```bash
$ curl -X GET http://127.0.0.1:5984

{"couchdb":"Welcome","version":"2.0.0","vendor":{"name":"The Apache Software Foundation"}}
```

<a name="createprojdb" href="#"></a>
#### Creating A Project Database

Use the `tibet couch createdb` command to construct the project database.
Replace `{{appname}}` with your application name or whatever you want as the
application database name:

```bash
$ tibet couch createdb
CouchDB url [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
```

If you get an error stating that `You are not a server admin.` one option is to
adjust your parameter values to include a valid username/password combination
for a CouchDB administrator. We've used 'admin' and 'notsecure' below:

```bash
$ tibet couch createdb
CouchDB url [http://127.0.0.1:5984] ? http://admin:notsecure@127.0.0.1:5984
using base url 'http://admin:notsecure@127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
```

A more secure approach is to export `COUCH_USER` and `COUCH_PASS` environment
variables to keep from exposing authentication values directly.

```bash
export COUCH_USER={username}
export COUCH_PASS={password}
```


<a name="pushapp" href="#"></a>
#### Pushing Your App To CouchDB

To store your application code in CouchDB for execution you need to push your
application to the database. Before you can push and successfully launch your
application however you need to marshal the various resources necessary.

##### Application Resources

If you'll be launching out of CouchDB using a production (build) profile you'll
need to do a `tibet build` of your application to create the proper packages.

```bash
tibet build
```

##### Library Resources

To ensure all the various library packages are available for use by your
application you need to use `tibet freeze` to ensure a copy of the
TIBET code is available in the proper location for upload.

```bash
tibet freeze --raw --force
```

With your resources marshalled, use `tibet couch pushapp` to push to the
database:

```bash
tibet couch pushapp
CouchDB url [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [{{appname}}] ?
Application name [{{appname}}] ?
marshalling content for: http://127.0.0.1:5984/{{db_name}}/_design/{{appname}}
application loaded at http://127.0.0.1:5984/{{db_name}}/_design/{{appname}}
```

<a name="removedb" href="#"></a>
#### Removing Your Project Database

Before proceeding...are you SURE?

Really SURE?

Use `tibet couch removedb` and use the full word `yes` to confirm when prompted:

```bash
$ tibet couch removedb
CouchDB base [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [{{appname}}] ?
Delete database [http://127.0.0.1:5984/{{appname}}] ? Enter 'yes' to confirm: yes
deleting database: http://127.0.0.1:5984/{{appname}}
database removed.
```


<a name="appincouch" href="#"></a>
#### Viewing The CouchDB Design Document

When you push your application code to CouchDB it is stored in the form of a
CouchDB design document. You can view this document by navigating to a URL of
the form:  `http://127.0.0.1:5984/{{db_name}}/_design/{{appname}}`, replacing
`db_name` and `appname` appropriately.


<img alt="TIBET+CouchDB Design Doc" src="./images/couchdb_designdoc.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Design Doc</div><br/>

As the screenshot here shows, your application's resources are stored as
attachments to the design document. You normally don't need to interact with
your application in this environment however, TIBET's tools do all the heavy
lifting for you.


<a name="dev" href="#"></a>
### Development

<a name="start" href="#"></a>
#### Running Your CouchDB App

There are actually three (3) ways to run your application: from the file system,
via the TDS, and via CouchDB. The easiest during development is to leverage the
TDS and then push to your CouchDB database for testing but we'll cover all
three here.

##### File Launch

To run from the file system you'll need to follow the instructions found in the
<a target="_blank" href="TIBET-Zero-Server#startzero">Zero Server</a> document.
Your CouchDB project can be run (subject to JSON data access) from the file
system provided you are using TIBET's virtual URIs.

##### CouchDB Launch

Launching your application directly from CouchDB is a simple matter of accessing
`http://127.0.0.1:5984/{{db_name}}/_design/{{appname}}/index.html` from a
supported browser, provided that you've previously used `tibet couch pushapp` to
store a copy in the project database.

<img alt="TIBET+CouchDB" src="./images/couchdb_launch.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Example</div><br/>

##### TIBET Data Server (TDS) Launch

While TIBET can be configured to automatically push new changes on the file
system into the database we think it's a better idea to develop
on the TDS and push to the database intermittently, perhaps when you need to
integration test the application.

To run the application via the TDS first <a href="#confirmcouch">confirm CouchDB is
running</a>.

With CouchDB running use `tibet start` to run the TDS:

```bash
$ tibet start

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

info: {{appname}} 0.1.0 (development) running on TIBET at http://127.0.0.1:1407
```


<a name="freeze" href="#"></a>
#### Freezing TIBET Library Code

Normally you develop with TIBET being pulled into your application via a link to
the standard `node_modules` directory. Pushing all of this directory into your
database is clearly not a good idea so TIBET provides a way to `freeze` a copy
of the specific library code your application requires.

```bash
$ tibet freeze --raw --force

--force specified, cleansing/rebuilding target directory.
freezing packaged library resources...
freezing library dependencies...
freezing runtime library resources...
freezing raw library source...
freezing raw library tests...
freezing raw library demos...
updating embedded lib_root references...
updating project lib_root setting...
```

<a name="thaw" href="#"></a>
#### Thawing TIBET Library Code

If you want to return your project to working with a dynamic version of TIBET
you can `thaw` it via the `tibet thaw` command. Note that because it removes
files the `thaw` command requires use of the `--force` flag:

```bash
tibet thaw --force
updating embedded lib_root references...
updating project lib_root setting...
Application thawed. TIBET now boots from node_modules.
```

<a name="workflow" href="#"></a>
#### Adding Workflow Support

TIBET's CouchDB integration also includes a lightweight workflow engine as part
of the <a target="_blank" href="TIBET-Server">TIBET Data Server (TDS)</a> known
as the <a target="_blank" href="TIBET-Workflow">TIBET Workflow System (TWS)</a>.

To run the TWS you must be running the TDS as part of your application
architecture, however you can choose the configuration. In other words, you can
launch your application directly from CouchDB and leverage the TDS purely for
its workflow capabilities or you can use a more traditional approach and launch
your application from the TDS, keeping CouchDB behind the app/workflow server.
Either model will work.

See the documentation on the <a target="_blank" href="TIBET-Workflow">TIBET
Workflow System (TWS)</a> for details.


<a name="cors" href="#"></a>
#### Adding CORS Support

See `https://github.com/pouchdb/add-cors-to-couchdb`

---

<a name="coder" href="#"></a>
# code

There are a number of areas of integration between TIBET and CouchDB.

The TIBET CLI commands `tibet couch` and `tibet tws` provide command line access
to general CouchDB functionality and TWS functionality respectively. You'll find
these commands in `~lib/src/tibet/cli`.

The TIBET Workflow System (TWS) is a combination of command line tools, TIBET
Data Server (TDS) plugins, and prebuilt template files.

The TDS plugin most responsible for TWS operation is the `tasks.js` plugin found
in `~lib/tds/plugins`. There's also a `couch.js` plugin for the TDS which
handles CouchDB change feed monitoring and other operations not directly
associated with the TDS.

TIBET's TDS plugins and CLI commands make heavy use of the helpers
found in `~lib/etc/helpers/couch_helpers.js`.

Template files for both "couchapps" and the TWS can be found in the library DNA
directories for couch and default projects in `~lib/dna` under the `couch`
directories for each DNA type. In a TIBET project you'll find this `couch`
directory at the top level.
