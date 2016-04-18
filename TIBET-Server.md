TIBET is at its heart a client-side framework, so much so it can run without a
server of any kind, launching directly from the file system, Electron, or a
sandboxed environment where server-side code development either isn't required
or is perhaps unsupported.

That said, there are good reasons to provide an optional full-stack server:

- Browser security limitations severely restrict file-launched applications.
- Traditional web servers are often encumbered by heavy templating engines.
- Department-level applications and sales demos don't need a heavy server.
- Our goals for interactive development benefit from Client/Server integration.

The TIBET Data Server (TDS) is our response; a production-ready Node.js
server optimized for use with a powerful, offline-capable client like TIBET.

The TDS is an **optional** part of TIBET's ecosystem. **TIBET is 100% server-agnostic**.

We use the TDS in our daily development and as the default server for our
Enterprise clients. **It might be optional but it's powerful,
extensible, and supported**.

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Powerful Node.js/Express server with modular, plugin-based architecture.
- Pre-configured plugins for security, authentication, logging, and more.
- Specialized plugins supporting interactive development via TIBET Sherpa.
- Fully integrated with CouchDB, allowing for easy "full stack" development.
- Fully supported as part of the overall TIBET ecosystem.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [TDS Cookbook](#cookbook)

##### [Operation](#ops)
- [Starting The TDS](#start)
- [Stopping The TDS](#stop)
- [Configuring The TDS](#tdscfg)
- [Changing The Port](#port)
- [Changing Logging Level](#level)

#### [TDS Concepts](#concepts)
- [Configuration](#config)
- [Structure](#struct)
- [Core Plugins](#coreplugs)
- [Development Plugins](#devplugs)

---

<a name="tl" href="#"></a>
## tl;dr

---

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

info: hello 0.1.0 (development) running on TIBET at http://127.0.0.1:1407
```

---

<a name="cookbook" href="#"></a>
## TDS Cookbook

<a name="start" href="#"></a>
#### Starting The TDS

Use the `tibet start` command to start the TDS.

You can use `tibet start --help` to get the current set of options:

```text
$ tibet start --help

TIBET-START(1)                                                                            TIBET-START(1)

NAME
       tibet-start - starts the project's TIBET Data Server

SYNOPSIS
         tibet start

DESCRIPTION
       Starts the project's TIBET Data Server, if available.

       Many TIBET dna templates provide a simple Node.js-based server. If
       the current project contains either a server.js file or can invoke
       'npm start' this command will try to start that server.

       The optional --env parameter lets you specify an environment setting
       such as development or production. The default is development.
       The current setting is announced in the server startup banner

       The --tds.port parameter lets you specify a port other than
       the registered TIBET Data Server port (which is port 1407).

       If your server includes TDS features you can optionally add
       command-line parameters to provide the various modules of the TDS
       with config data. All values for the tds are supported. See the
       output of tibet config tds for a list of current options.

                                               April 2016                                 TIBET-START(1)
```

By default the TDS uses port `1407` and will output the current application
name, version, and 'environment' (env), along with the launch URL:

```
$ tibet start

...snipped...

info: hello 0.1.0 (development) running on TIBET at http://127.0.0.1:1407
```

<a name="stop" href="#"></a>
#### Stopping The TDS

The server doens't require any special process to stop it. You can use `^C` or
whatever is appropriate for your particular platform:

```bash
$ ^C
```

<a name="tdscfg" href="#"></a>
#### Configuring The TDS

Use the `tibet config` command to query or configure TDS settings.

##### Query A Value

Supply a single value to the `tibet config` command:

```
$ tibet config tds.port
1407
```

Use the `--env` flag of `tibet config` to specify a particular 'environment'
block.


##### Query All Values

Querying for all TDS settings via `tibet config tds`:

```
$ tibet config tds
{
    "tds.auth.strategy": "tds",
    "tds.cli.uri": "/_tds/cli",
    "tds.color.alert": "yellow",
    "tds.color.crit": "red",
    "tds.color.data": "grey",
    "tds.color.debug": "green",
    "tds.color.emerg": "red",
    "tds.color.error": "red",
    "tds.color.help": "cyan",
    "tds.color.info": "green",
    "tds.color.input": "grey",
    "tds.color.notice": "yellow",
    "tds.color.prompt": "grey",
    "tds.color.silly": "magenta",
    "tds.color.verbose": "cyan",
    "tds.color.warn": "yellow",
    "tds.color.warning": "yellow",
    "tds.cookie.key1": "T1B3TC00K13",
    "tds.cookie.key2": "31K00CT3B1T",
    "tds.https": false,
    "tds.job.uri": "/_tds/jobs",
    "tds.log.count": 5,
    "tds.log.file": "~app_log/tds-{{env}}.log",
    "tds.log.format": "dev",
    "tds.log.level": "info",
    "tds.log.routes": false,
    "tds.log.size": 5242880,
    "tds.max_bodysize": "5mb",
    "tds.patch.root": "~",
    "tds.patch.uri": "/_tds/patch",
    "tds.port": 2345,
    "tds.pouch": "pouch",
    "tds.pouch.name": "tds",
    "tds.pouch.prefix": "./pouch/",
    "tds.pouch.route": "/db",
    "tds.secret.key": "ThisIsNotSecureChangeIt",
    "tds.session.key": "T1B3TS3SS10N",
    "tds.session.store": "memory",
    "tds.stop_onerror": true,
    "tds.use.cli": false,
    "tds.use.couch": true,
    "tds.use.mocks": false,
    "tds.use.patch": false,
    "tds.use.pouch": false,
    "tds.use.proxy": false,
    "tds.use.tasks": false,
    "tds.use.watch": true,
    "tds.use.webdav": false,
    "tds.watch.event": "fileChange",
    "tds.watch.heartbeat": 10000,
    "tds.watch.ignore": ["node_modules","TIBET-INF/tibet"],
    "tds.watch.root": "~app",
    "tds.watch.uri": "/_tds/watch",
    "tds.webdav.mount": "/",
    "tds.webdav.root": "~app",
    "tds.webdav.uri": "/_tds/webdav"
}
```

##### Set A Value

Set a value using `tibet config {{param}}={{value}}`:
```
$ tibet config tds.port=2345
2345
```

Use the `--env` flag of `tibet config` to specify a particular 'environment'
block. The default environment will be taken from your current shell.

The value you set should be echo'd back to the command line. If you don't see
the value echo properly it was not set for some reason.

When you supply a value for a `tds`-prefixed setting that value will be stored
in the `tds.json` file which is used only by the TDS. The client does not have
access to this file.

<a name="port" href="#"></a>
#### Changing The Port

You can change the port for one-time startup using the --tds.port option:

```
$ tibet start --tds.port 3456
```

To change the port for a project permanently use the `tibet config` command:

```
$ tibet config tds.port=3456
```

<a name="level" href="#"></a>
#### Changing Logging Level

To change the logging level for a single session use the --tds.log.level flag:

```
$ tibet start --tds.log.level DEBUG
```

To change the level for a project permanently use the `tibet config` command:

```
$ tibet config tds.log.level=DEBUG
```

---

<a name="concepts" href="#"></a>
## TDS Concepts

<a name="config" href="#"></a>
#### Configuration

The TDS draws its configuration data from two files: `tibet.json` and
`tds.json`. The `tibet.json` file contains TIBET's default configuration values
and information in that file is shared by both client and server. The `tds.json`
file is only available to the TDS.

For brevity we'll skip the `tibet.json` file. Here's a sample `tds.json` file.

```json
{
    "default": {
        "port": 1407,
        "pouch": "pouch"
    },
    "development": {
        "use": {
            "couch": true,
            "watch": true
        },
        "port": 2345
    }
}
```

As you can see here, the TDS configuration file is segmented by 'environment'.
Top-level keys must match the current Express `app.env` value or default
values will be used.

<a name="structure" href="#"></a>
#### Structure

The TDS is a `Node.js`-based server built on an `Express 4.0` foundation.

The TDS is assembled as a collection of configurable plugins which cover features
including request parsing, logging, compression, security, session management,
authentication, mocking, proxying, and error handling.

<a name="coreplugs" href="#"></a>
#### Core Plugins

The TDS is a highly modular server whose functionality is driven by a set of
prebuilt plugins you can adjust or replace to meet your needs:

```
//  ---
//  Plugins
//  ---

//  Shared options which allow modules to essentially share values like the
//  logger, authentication handler, etc.
options = {app: app, argv: argv, env: env};

require('./plugins/preload')(options);
require('./plugins/body-parser')(options);
require('./plugins/logger')(options);
require('./plugins/compression')(options);
require('./plugins/reconfig')(options);
require('./plugins/public-static')(options);
require('./plugins/session')(options);
require('./plugins/security')(options);
require('./plugins/view-engine')(options);
require('./plugins/authenticate')(options);
require('./plugins/private-static')(options);
require('./plugins/mocks')(options);
require('./plugins/routes')(options);
require('./plugins/pouchdb')(options);
require('./plugins/tds')(options);
require('./plugins/proxy')(options);
require('./plugins/fallback')(options);
require('./plugins/errors')(options);
```

Each TIBET project with a TDS component gets its own copy of these plugins,
allowing you to adjust their behavior as you see fit.

<a name="devplugs" href="#"></a>
#### Development Plugins

If you look at the prior list of plugins you'll see that there's a `tds` plugin
in that list.

The `tds` plugin provides access to a set of specific components
which support TIBET development and TIBET workflow support:

```
tds-cli.js
tds-couch.js
tds-patch.js
tds-tasks.js
tds-watch.js
tds-webdav.js
```

All of these plugins are controlled by <a target="_blank"
href="TIBET-Configuration">TIBET Configuration</a> settings.

You can list them using `tibet config tds.use`:

```
$ tibet config tds.use
    ...
    "tds.use.cli": false,
    "tds.use.couch": false,
    "tds.use.patch": false,
    "tds.use.tasks": false,
    "tds.use.watch": false,
    "tds.use.webdav": false,
    ...
```

As you can see, by default all of these plugins are disabled but
project-specific configuration files (esp. `development.xml`) will often
activate one or more.


###### tds-cli

The `tds-cli` plugin allows you to invoke `tibet` commands from the TIBET
Sherpa, a feature used by the Sherpa to support features like adding new tags or
types to your application. This feature requires you to log in to the TDS for
security.

###### tds-couch

The `tds-couch` plugin integrates the TDS with CouchDB, allowing you to build
applications that leverage both the TDS and CouchDB.

###### tds-patch

The `tds-patch` plugin provides the Sherpa with access to `patch` functionality
which supports pushing client-side code changes to the server for storage. When
you `push` a code, style, or template change in the sherpa the `patch` feature
is invoked.

###### tds-tasks

The `tds-tasks` plugin is the foundation of the <a target="_blank"
href="TIBET-Workflow">TIBET Workflow System (TWS)</a>, a lightweight workflow
engine driven by state changes in CouchDB relative to 'job' documents and their
related workflow and task definitions.

###### tds-watch

The `tds-watch` plugin provides the TDS with support for TIBET's 'live sourcing'
functionality as well as automatic push to CouchDB. When the watch plugin
detects a change it notifies any connected TIBET clients and those clients can
then optionally load the changes and refresh affected components. Full reloads
are _never_ done.

###### tds-webdav

The `tds-webdav` plugin provides simple WebDAV support. It's currently disabled.

<a name="summ" href="#"></a>
## Summary

While TIBET is primarily a client-side technology there are good reasons to
provide an optional full-stack server:

- Browser security limitations severely restrict file-launched applications.
- Traditional web servers are often encumbered by heavy templating engines.
- Department-level applications and sales demos don't need a heavy server.
- Our goals for interactive development benefit from Client/Server integration.

The TIBET Data Server (TDS) is our response; a production-ready Node.js
server optimized for use with a powerful, offline-capable client like TIBET.

