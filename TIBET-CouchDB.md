Before the advent of the web, enterprise applications were built largely with a
two-tier architecture known as Client/Server. The servers? Relational databases
like Oracle, Ingres, and DB2. The clients? Desktop applications built with tools
like PowerBuilder, Delphi, Visual C++, etc. On the wire? Just data sent on
transactional boundaries.

Today's terminology of microservices, REST APIs, and NoSQL tend to obscure it,
but the web is slowly returning to a version of the Client/Server model, one
where powerful clients (HTML5 browsers) access server-side logic (RESTful
microservices) and the content on the wire (XML or JSON documents) is data sent
on transactional boundaries.

CouchDB was designed specifically for this Web Client/Server era. It's a
NoSQL database that communicates via HTTP and JSON. A database with built-in
replication, version-based conflict detection, and change notification. A
database whose views, queries, and procedures are written in JavaScript. A
database that can host web applications itself.

Now we're not suggesting that every web application is a suitable target for
this approach, but a surprising number of small business and department-level
applications formerly built using VisualBasic, Delphi, etc. are suitable
targets for TIBET+CouchDB running behind NGINX to provide secure proxying and
load balancing as needed.

---
<img alt="TIBET+CouchDB" src="./images/couchdb_launch.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Example</div><br/>

The screen above shows a typical TIBET project startup page but a closer look
shows this application launched directly from CouchDB, with no application
server or other components required. TIBET handles the client logic, including
running offline if needed. CouchDB handles the session, storage, clustering, and
replication. Add in an NGINX reverse proxy and you're good to go.

CouchDB's change feed can be leveraged to take the data managed via CouchDB and
pass it to backend services, legacy reporting databases, or anything else you
need to integrate with your larger ecosystem.

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Web Client/Server architecture which eliminates complexity and overhead.
- Cluster-capable server with built-in conflict detection and replication.
- Standalone-capable client with ability to run offline and sync when online.
- Integrated lightweight workflow via the <a target="_blank"
href="TIBET-Workflow">TIBET Workflow System (TWS)</a>.
- Fully supported as part of the overall TIBET ecosystem.

<a name="tl" href="#"></a>
## tl;dr

**Combining TIBET with CouchDB makes good technical and business sense.**

TIBET+CouchDB provides a pure Client/Server approach to modern web development.
CouchDB provides clustering, versioning, replication, and change notification.
TIBET provides client-side storage, offline operation, online sync'ing, and a
framework powerful enough to build Client/Server web applications from scratch.

You can launch TIBET applications directly from CouchDB, eliminating
the application server entirely. By leveraging NGINX for reverse proxying
and caching you get a simple, secure, scalable, web solution with minimum
complexity and maximum utility.

With fewer moving parts your development, deployment, and production operation
are simplified. With a more distributed architecture you get increased
scalability, increased fault tolerance, faster development, and lower total cost
of ownership. With TIBET's development approach you can progress seamlessly from
prototype to production, from demo app to department app to Cloud app.

Creating a TIBET+CouchDB project is as easy as:

```
tibet clone {{appname}} --dna couch
cd {{appname}}
tibet init
```

TIBET makefile targets provide support for creating, updating, and removing your
database as needed:

```
tibet createdb

tibet pushdb

tibet removedb
```

---

<a name="toc" href="#"></a>
## In Depth

#### [TIBET+CouchDB Cookbook](#cookbook)

##### [Getting Started](#starting)
- [Installing CouchDB](#install)
- [Creating A TIBET+CouchDB Project](#clone)

##### [Database Operations](#db)
- [Confirm CouchDB Is Running](#confirmcouch)
- [Creating A Project Database](#createprojdb)
- [Pushing Your App To CouchDB](#pushdb)
- [Removing Your Project Database](#removedb)
- [Viewing Your App In CouchDB](#appincouch)

##### [Development](#dev)
- [Running Your CouchDB App](#start)
- [Freezing TIBET Library Code](#freeze)
- [Thawing TIBET Library Code](#thaw)
- [Adding Workflow Support](#workflow)
- [Adding CORS Support](#cors)

#### [Summary](#summ)

---

<a name="cookbook" href="#"></a>
## TIBET+CouchDB Cookbook

<a name="starting" href="#"></a>
#### Getting Started

<a name="install" href="#"></a>
##### Installing CouchDB

For local development purposes you can install the latest CouchDB for your
platform by following the instructions at the <a target="_blank"
href="https://couchdb.apache.org/">CouchDB Home Page</a>.

When you're done use `curl` or a similar command to confirm CouchDB is
ready:

```bash
$ curl -X GET http://127.0.0.1:5984

{"couchdb":"Welcome","uuid":"7fc1109a1e23ff100270f46ee4afb887","version":"1.6.0","vendor":{"version":"1.6.0","name":"The
Apache Software Foundation"}}
```

<a name="clone" href="#"></a>
##### Creating A TIBET+CouchDB Project

TIBET+CouchDB projects are built using TIBET's standard `tibet clone`/`tibet
init` approach. Simply add `--dna couch` to get a CouchDB project:

```bash
$ tibet clone {{appname}} --dna couch
$ cd {{appname}}
$ tibet init
```

<a name="db" href="#"></a>
#### Database Operations

<a name="confirmcouch" href="#"></a>
##### Confirming CouchDB Is Running

Use `curl` or a similar command to confirm CouchDB is accessible:

```bash
$ curl -X GET http://127.0.0.1:5984

{"couchdb":"Welcome","uuid":"7fc1109a1e23ff100270f46ee4afb887","version":"1.6.0","vendor":{"version":"1.6.0","name":"The
Apache Software Foundation"}}
```

<a name="createprojdb" href="#"></a>
##### Creating A Project Database

Use the `tibet createdb` command to construct the project database. Replace
`{{appname}}` with your application name when prompted for database name:

```bash
$ tibet createdb
Delegating to 'tibet make createdb'
CouchDB base [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
Task success: 7400ms.
```

If you get an error stating that `You are not a server admin.` you'll need to
adjust your parameter values to include a valid username/password combination
for a CouchDB administrator. We've used 'admin' and 'admin' below:

```bash
$ tibet createdb
Delegating to 'tibet make createdb'
CouchDB base [http://127.0.0.1:5984] ? http://admin:admin@127.0.0.1:5984
using base url 'http://admin:admin@127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
Task success: 7400ms.
```

<a name="pushdb" href="#"></a>
##### Pushing Your App To CouchDB

To store your application code in CouchDB for execution you need to push your
application to the database. Before doing this step you need to use `tibet
freeze` to ensure a copy of the TIBET code is available in the proper location.

Perform the step(s) in <a href="freeze">Freezing TIBET Library Code</a> before
proceeding.

With a copy of TIBET tucked away, use `tibet pushdb` to push to the database:

```bash
tibet pushdb
Delegating to 'tibet make pushdb'
CouchDB base [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [d2d] ?
marshalling content for: http://127.0.0.1:5984/d2d/_design/app
application loaded at http://127.0.0.1:5984/d2d/_design/app
Task success: 8419ms.
```

<a name="removedb" href="#"></a>
##### Removing Your Project Database

Before proceeding...are you SURE?

Really SURE?

Use `tibet removedb` and use the full word `yes` to confirm when prompted:

```bash
$ tibet removedb
Delegating to 'tibet make removedb'
CouchDB base [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [d2d] ?
Delete database [http://127.0.0.1:5984/d2d] ? Enter 'yes' to confirm: yes
deleting database: http://127.0.0.1:5984/d2d
database removed.
Task success: 5181ms.
```


<a name="appincouch" href="#"></a>
##### Viewing Your App In CouchDB

When you push your application code to CouchDB it is stored in the form of a
CouchDB design document. You can view this document by navigating to the url
`http://127.0.0.1:5984/_utils/document.html?d2d/_design/app`:

<img alt="TIBET+CouchDB Design Doc" src="./images/couchdb_designdoc.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Design Doc</div><br/>

As the screenshot here shows, your application's resources are stored as
attachments to the design document. You normally don't need to interact with
your application in this environment however, TIBET's tools do all the heavy
lifting for you.


<a name="dev" href="#"></a>
#### Development

<a name="start" href="#"></a>
##### Running Your CouchDB App

There are actually three (3) ways to run your application: from the file system,
via the TDS, and via CouchDB. The easiest during development is to leverage the
TDS and then push to your CouchDB database for testing but we'll cover all
three here.

###### File Launch

To run from the file system you'll need to follow the instructions found in the
<a target="_blank" href="TIBET-Zero-Server#startzero">Zero Server</a> document.
Your CouchDB project can be run (subject to JSON data access) from the file
system provided you are using TIBET's virtual URIs.

###### CouchDB Launch

Launching your application directly from CouchDB is a simple matter of accessing
`http://127.0.0.1:5984/d2d/_design/app/index.html` from a supported browser,
provided that you've previously used `tibet pushdb` to store a copy in the
project database.

<img alt="TIBET+CouchDB" src="./images/couchdb_launch.png"/>
---
<div width="100%" align="center">TIBET+CouchDB Example</div><br/>

###### TIBET Data Server (TDS) Launch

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

info: d2d 0.1.0 (development) running on TIBET at http://127.0.0.1:1407
```


<a name="freeze" href="#"></a>
##### Freezing TIBET Library Code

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
##### Thawing TIBET Library Code

If you want to return your project to working with a dynamic version of TIBET
you can `thaw` it via the `tibet thaw` command. Note that because it removes
files the `thaw` command requires use of the `--force` flag:

```bash
tibet thaw --force                                                         1
updating embedded lib_root references...
updating project lib_root setting...
Application thawed. TIBET now boots from node_modules.
```

<a name="workflow" href="#"></a>
##### Adding Workflow Support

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
##### Adding CORS Support

See `https://github.com/pouchdb/add-cors-to-couchdb`

