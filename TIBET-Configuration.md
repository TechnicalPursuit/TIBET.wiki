<a name="tl" href="#"></a>
## tl;dr

TIBET provides a unified configuration system shared by the client, server, and
command line tools.

Project-specific values can be set in each project's `tibet.json`, `tds.json`
and <a href="TIBET-Loader#packagefiles">loader package files</a>. Default values
are kept in the library's `tibet_cfg.js` file.

#### From the CLI

Use `tibet config` to set/get configuration data from the CLI.

```
tibet config {name}[={value}]
```

#### From the Client

Use `TP.sys.[get]cfg` and `TP.sys.setcfg` to access client-side configuration
data.

```
top.console.log(TP.sys.cfg('boot.profile'));
// or
TP.sys.setcfg('feature.newstuff', true);
```

#### From the Server

Use `TDS.getcfg` and `TDS.setcfg` in TDS mocks, routes, or plugins.

#### From the URL

Use the URL fragment "query" portion to set client-side configuration
parameters. The format mirrors that of the server-side portion of a URL
(`#[/routepath]?param&param&...`):

```
http://127.0.0.1:1407#/?boot.unminified&boot.unpackaged
```

#### From a TIBET package

Use a `property` tag in a TIBET package file to set properties in load packages.

```xml
    <property name="log.level" value="DEBUG"/>
```

---

<br/>

<a name="wins" href="#"></a>
## wins

- Single unified configuration system for client, server, and CLI.
- Separate server-only configuration file for improved security.
- URL access to alter client-side configuration on startup.
- Can disable URL parameter reads for more security.
- Command-line access to set/get configuration values.

---

<br/>

<a name="overview" href="#"></a>
## Overview

Large applications benefit from configurability. From adjusting logging levels
to enabling or disabling features and modules, being able to configure your
application is a fundamental requirement for managing large-scale development
and deployment.

TIBET uses an integrated configuration subsystem that shares configuration data
between the command line tools, client stack, TIBET Data Server, and
TIBET shell.

The `tibet_cfg.js` file provides library-level defaults. Your project's
`tibet.json` file provides client settings and the optional `tds.json` file
provides server settings. Common `setcfg` and `getcfg` routines provide access
to configuration data along with the `tibet config` command:

---
<img alt="TIBET Configuration" src="./images/configuration_overview.png"/>
---
<div width="100%" align="center">Configuration Overview</div><br/>

---

<br/>

<a name="toc" href="#"></a>
## In Depth

#### [Configuration Cookbook](#cookbook)

##### [CLI Access](#commandline)
- [The `config` command](#cliconfig)
- [Setting A Value](#clisetting)
- [Reading A Value](#cliread)
- [Reading Multiple Values](#clireadmulti)
- [Reading All Values](#clireadall)

##### [URL Parameters](#urlparams)
- [Setting A Single URL Parameter](#urlsingle)
- [Setting Multiple URL Parameters](#urlmulti)
- [Disabling URL Parsing](#urldisable)

##### [Boot Profiles](#bootprofiles)
- [Setting a profile property.](#profileset)

##### [Launch Parameters](#launch)
- [Setting A Launch Value](#launchset)

##### [Client-Side Configuration](#clientside)
- [Reading A Runtime Client Value](#clientread)
- [Reading Multiple Runtime Client Values](#clientreadmulti)
- [Setting A Runtime Client Value](#clientset)

##### [Server-Side Configuration](#serverside)
- [Reading A Runtime TDS Value](#serverread)
- [Reading Multiple Runtime TDS Values](#serverreadmulti)
- [Setting A Runtime TDS Value](#serverset)

#### [Configuration Files](#configfiles)
- [tibet.json (client)](#tibet.json)
- [tds.json (server)](#tds.json)
- [tibet\_cfg.js (defaults)](#tibetcfg)

#### [Configuration Resolution](#resolution)

#### [Configuration Keys](#configkeys)

---

<br/>

<a name="cookbook" href="#"></a>
## Configuration Cookbook

<a name="commandline" href="#"></a>
#### CLI Access

<a name="cliconfig" href="#"></a>
##### The `config` command

The primary command line interface to the configuration system is the `tibet
config` command, part of the [TIBET CLI](TIBET-Command-Line). The `config`
command gives you complete control over project configuration by managing data
in your project's [tibet.json](#tibet.json) and [tds.json](#tds.json) files.

You can see the full options for the `config` command in your version of TIBET
using the `tibet help` command or the `--help` option of the `config` command:

```bash
TIBET-CONFIG(1)                                             TIBET-CONFIG(1)

NAME
       tibet-config - manages and displays TIBET configuration data

SYNOPSIS
         tibet config [property[=value]] [--env <env>]

DESCRIPTION
       The config command can output one or more configuration values to the
       console based on current configuration data for your application or
       update a particular value to a string, number or boolean value.

       You can view the entire configuration list by leaving off any specific
       value. You can view all values for a particular prefix by listing just
       the prefix. You can view a specific value by naming that value directly.

       You can dump virtual paths by quoting them as in: '~app' or '~lib' as
       needed by whichever native shell you may be using.

       For set operations you can specify an optional environment value. In the
       current implementation this applies only to TDS settings (tds.* values).

       NOTE that if you use this command to set values it will rewrite
       tibet.json by using the beautify npm module to process the stringified
       JSON content. As a result your file may not retain its appearance after
       updates.

       Configuration data can also be updated by adding an = and value to
       a properly defined property name.

EXAMPLES
   List all configuration values:
         tibet config

   List all path values:
         tibet config '~'

   List all boot.* values:
         tibet config boot

   List a single value:
         tibet config boot.level

   Set a value (foo.bar to true here):
         tibet config foo.bar=true

February 2016                                            TIBET-CONFIG(1)
```

<a name="clisetting" href="#"></a>
##### Setting A Value

To set a configuration value simply use a `key=value` syntax:

```
$ tibet config demo=true
true
```

To set a value that's nested use a dot-separated path:

```
$ tibet config test.setting=fluffy
fluffy
```

You can quote values as needed depending on your shell:
```
$ tibet config test.setting="fluffy stuff"
fluffy stuff
```

Boolean and numeric values are automatically converted to their proper form so
they work correctly. All numeric conversions use a radix of base 10.

NOTE: If you use the command line `tibet config` command to set a value  with a
`tds.` prefix that value will be stored in the `tds.json` file rather than the
`tibet.json` file to keep it from being exposed to the client.

<a name="clireading" href="#"></a>
##### Reading A Value

Reading values is simple, just name the value on the command line:

```
$ tibet config test.setting
fluffy stuff
```

<a name="clireadmulti" href="#"></a>
##### Reading Multiple Values

You can see all the settings for a particular configuration prefix by using
the prefix alone.

For example, you can list all the `tibet`-prefixed values as follows. Note that
the output in these cases is JSON:

```
$ tibet config tibet
{
    "tibet.apptag": null,
    ...
}
```

<a name="clireadall" href="#"></a>
##### Reading All Values

To view all known configuration values just leave off any parameters:

```
$ tibet config
{
    "~": "{path}/demo",
    ...
    ...
    "websocket.timeout": 15000
}
```

<a name="urlparams" href="#"></a>
#### URL Parameters

One of the key features of the TIBET configuration subsystem is the ability to
alter any parameter via the browser URL on startup.

When you launch a TIBET application by default your URL will normally look like:

```
http://127.0.0.1:1407
```

When you use a URL of this form your application will run with whatever settings
are the defaults based on your [tibet.json](#tibet.json) file or `TP.sys.launch`
call.


<a name="urlsingle" href="#"></a>
##### Setting A Single URL Parameter

You can alter TIBET configuration variables on the URL by adding a fragment
specifier and parameter section to that fragment:

```
http://127.0.0.1:1407#?boot.showlog=true
```

NOTE the `#` symbol on that URL above.

TIBET only uses the "client-specific" portion of the URL, aka the URI fragment,
processing that as a combination of path and parameter data.

In the example above there is no path data (that's used for routing in the
client) but there is a parameter section as signified by the `?`. TIBET takes
that segment and processes it just like a server might process normal
parameters.

Note that you don't need to specify `=true` to set boolean flags to true, you
can just mention the flag directly:

```
http://127.0.0.1:1407#?boot.showlog
```

<a name="urlmulti" href="#"></a>
##### Setting Multiple URL Parameters

As you might imagine, you use `&` to add additional parameters to the URL:

```
http://127.0.0.1:1407#?boot.showlog=true&boot.level=trace
```

The only limit is the size of URL allowed by the user's browser.

<a name="urldisable" href="#"></a>
##### Disabling URL Parsing

For production deployment and other circumstances you may not want TIBET to
parse the URL for parameters. You can make that a reality by setting
`boot.nourlargs` to true in `tibet.json` file or your launch parameters as
described in the discussion below.

<a href="#" name="bootprofiles"></a>
#### Boot Profiles

When your application launches it reads `boot.profile` and `boot.config`
configuration values to determine which application package to load. These
values ultimately point to a TIBET `package` and a specific `config` within that
file to load.

One aspect of a package config is that it can contain `<property/>` tags, tags
which define key/value pairs used as part of the TIBET configuration for that
package.

For example, here's a segment of the default `development.xml` file which
describes the configurations and properties for the development profile.

``` xml
<?xml version="1.0"?>

<package xmlns="http://www.technicalpursuit.com/1999/tibet"
    name="fluffy" default="base" basedir="~app_cfg">

<config id="properties" if="boot.phaseone">
    <property name="tibet.sherpa" value="true"/>
    <property name="debug.use_debugger" value="true"/>
    <property name="log.level" value="DEBUG"/>
</config>

<config id="base">
    <config ref="properties"/>
    <package src="standard.xml" config="base"/>
</config>

...

</package>
```

Note the `<property/>` tags above which turn on the Sherpa, allow the debugger
keyword to trigger the debugger, and set logging to the DEBUG level.

<a href="#" name="profileset"></a>
##### Setting a profile property.

You can set any valid configuration property by adding a valid `property` tag to
one or more `config` entries in your application package files.

For example, we can set the `log.level` value to `DEBUG` with the following
entry:

```xml
    <property name="log.level" value="DEBUG"/>
```


Package properties are used in addition to settings in your `tibet.json` file
whenever you launch that package/config.


<a name="launch" href="#"></a>
#### Launch Parameters

Launch parameters are values you set directly in the `TP.boot.launch` command
which triggers the [TIBET Loader](TIBET-Loader) to start running.

Launch parameters are checked prior to reading the URL which allows you to use a
launch parameter to turn off URL parsing as one example.

By default your project's `index.html` file will invoke `TP.boot.launch` without
any options passed as a parameter:

```
TP.boot.launch();
```

<a name="launchset" href="#"></a>
##### Setting A Launch Value

You can configure your application parameters by passing a JavaScript object
(not JSON) to this call:

```
TP.boot.launch({
    boot: { nourlargs: true }   // Turn off url argument processing.
});
```

As with the rest of TIBET's configuration system there are no restrictions on
what values you provide as configuration properties. TIBET's configuration
system will happily let you set any value without complaint.

<a name="clientside" href="#"></a>
#### Client-Side Configuration

At runtime your TIBET application has full access to, and control over, your
application configuration using the `TP.sys.getcfg` and `TP.sys.setcfg` calls.

<a name="clientread" href="#"></a>
##### Reading A Runtime Client Value

The `TP.sys.cfg` command gives you access to configuration data from inside your
application. For example, you can read the value for `boot.level` as follows:

```
var level = TP.sys.cfg('boot.level);
```

<a name="clientreadmulti" href="#"></a>
##### Reading Multiple Runtime Client Values

Just like the command line options, you can read multiple values by providing
just the prefix for a set of values:

```
var bootparams = TP.sys.cfg('boot');
```

In this latter case the result is a TP.lang.Hash object, a dictionary whose
methods give you the ability work with the parameters in a sensible fashion.

You can access the entire configuration dictionary using `TP.sys.cfg` without
parameters:

```
var cfg = TP.sys.cfg();
```

<a name="clientset" href="#"></a>
##### Setting A Runtime Client Value

The `TP.sys.setcfg` method lets you set a configuration value at runtime. Values
set in this fashion are transient, they don't persist in your project's
`tibet.json` file, but they affect your application during runtime.

For example, you might temporarily enable code for an experimental feature with:
```
TP.sys.setcfg('featureX', true);
```

If you've wrapped that feature's code with `if (TP.sys.cfg('featureX')) {...}`
you now have a "feature flipper" for that code.


<a name="serverside" href="#"></a>
#### Server-Side Configuration

The TIBET Server shares configuration data with the rest of TIBET and
augments the standard `tibet.json` file with a `tds.json` file which is only
readable from the server.

<a name="serverread" href="#"></a>
##### Reading A Runtime TDS Value

The `TDS.getcfg` command gives you access to configuration data from inside your
server. For example, you can read the value for `tds.log.level` as follows:

```
var level = TDS.getcfg('tds.log.level);
```

<a name="serverreadmulti" href="#"></a>
##### Reading Multiple Runtime TDS Values

Just like the command line options, you can read multiple values by providing
the prefix for a set of values:

```
var bootparams = TDS.getcfg('tds.use');
```

In this latter case the result is a raw JS object containing the keys and values
for the properties in question (TIBET isn't present so neither is TP.core.Hash).

You can access the entire configuration dictionary using `TDS.getcfg()`:

```
var cfg = TDS.getcfg();
```

<a name="serverset" href="#"></a>
##### Setting A Runtime TDS Value

The `TDS.setcfg` method lets you set a configuration value at runtime. Values
set in this fashion are transient, they don't persist in your project's
`tibet.json` or `tds.json` file, but they affect your server during runtime.

For example, you might temporarily enable code for an experimental feature with:
```
TDS.setcfg('featureX', true);
```

NOTE: If you use the command line `tibet config` command to set a value  with a
`tds.` prefix that value will be stored in the `tds.json` file rather than the
`tibet.json` file to keep it from being exposed to the client.

<a name="configfiles" href="#"></a>
## Configuration Files

<a href="#" name="tibet.json"></a>
#### tibet.json (client)

Every TIBET project contains a configuration file, `tibet.json`, which is a JSON
file containing project-specific configuration data. This file is the target for
any `tibet config` operations which set persistent configuration values for the
client.

Here's a simple example `tibet.json` file set up to boot the project with a full
development profile that includes unminified code and unpackaged (single-file)
loading.

```
{
    "tibet": {
        "dna": "/Users/ss/dev/TPI/TIBET/dna/default"
    },
    "boot": {
        "profile": "development#developer",
        "unminified": true,
        "unpackaged": true
    }
}
```

You normally don't need to edit the `tibet.json` file yourself, that's what
`tibet config` is for, but you can if you like.

<a href="#" name="tds.json"></a>
#### tds.json (server)

When using the TIBET Data Server (TDS) your project DNA will typically include a
top-level `tds.json` file of the form:

```json
{
    "default": {
        "port": 1407,
        "pouch": "pouch"
    },
    "development": {
        "use": {
            "watch": true
        }
    }
}
```

As you can see, the `tds.json` file includes a set of `default` values as well
as environment-specific blocks. In the example above the typical Express
application `env` value of `development` would trigger the server to set
`tds.use.watch` to true.

NOTE: **The `tds` prefix is implied for all values in the `tds.json` file.**

Using the `tibet config` command with a `tds.` prefix will cause the
entire set of config flags to be checked for reads, but only the `tds.json` file
will be used for storage of new values. The `tds.json` file is not vended by the
TDS to the client so values in the `tds.json` file are hidden from the client.


<a href="#" name="tibetcfg"></a>
#### tibet\_cfg.js (defaults)

If the `tibet.json` and `tds.json` files are so sparsely populated where do the
rest of the configuration values come from?

The answer is the `tibet_cfg.js` file found in your version of TIBET. This file
is typically found in the `src/tibet/boot` directory of your TIBET installation.

The `tibet_cfg.js` file is a series of calls to `TP.sys.setcfg` which define
the default configuration values for TIBET.

When you run the CLI a `TP.sys.setcfg` method is built so calls in
`tibet_cfg.js` run properly. This allows both the CLI and client-side
runtime to share baseline configuration data. All environments load your
`tibet.json` file. Only the TDS loads `tds.json`.

##### NOTE: Do not edit `tibet_cfg.js`. Edit `tibet.json` or `tds.json` instead.

<a href="#" name="resolution"></a>
## Configuration Resolution

If you look back you'll see that you can configure TIBET via:

- `tibet config` (aka the tibet.json file).
- Your application's startup URL.
- The TP.boot.launch() method.
- <property> tags in the application profile.

So who "wins" when these sources conflict?

Here's the processing order. Note that last one to set a particular value wins:

- `tibet config` (aka the tibet.json file).
- <property> tags in the application profile.
- Any TP.boot.launch() method options.
- Your application's startup URL parameters (if boot.nourlargs !== true)

NOTE that the application's URL parameters are read only after launch()
parameters and other values so `boot.nourlargs` will turn them off.


<a href="#" name="configkeys"></a>
## Configuration Keys

Below is a list of default configuration values at the time of this writing:

``` json
{
    "~": "/Users/ss/tmp/hello",
    "~app": "~/public",
    "~lib": "/Users/ss/tmp/hello/node_modules/tibet",
    "NOTE": "TIBET project file. Set configuration parameters here.",
    "_": ["config"],
    "api.lint_keys": false,
    "array.max_contains_loop": 50,
    "bind.value_separator": ";",
    "boot.console_log": false,
    "boot.context": "nodejs",
    "boot.defer": true,
    "boot.delta_threshold": 50,
    "boot.error_max": 20,
    "boot.fatalistic": false,
    "boot.karma_offset": "../../../../..",
    "boot.karma_root": "/base",
    "boot.level": "INFO",
    "boot.libcomp": "script",
    "boot.loader_offset": "../../..",
    "boot.moz_xpcom": false,
    "boot.no_tibet_file": false,
    "boot.no_url_args": false,
    "boot.parallel": false,
    "boot.pause": false,
    "boot.pause_on_error": false,
    "boot.phantom_offset": "../../..",
    "boot.reporter": "console",
    "boot.rootcomp": "tibet_dir",
    "boot.show_ide": false,
    "boot.show_log": false,
    "boot.stop_onerror": false,
    "boot.supported": true,
    "boot.supported_browsers": {"ie":[{"major":11}],"chrome":[{"major":39}],"firefox":[{"major":34}],"safari":[{"major":7}]},
    "boot.supported_contexts": ["browser","electron","phantomjs"],
    "boot.tibet_dir": "node_modules",
    "boot.tibet_file": "tibet.json",
    "boot.tibet_inf": "TIBET-INF",
    "boot.tibet_lib": "tibet",
    "boot.tibet_loader": "tibet_loader",
    "boot.tibet_pub": "public",
    "boot.toggle_key": "TP.sig.DOM_Alt_Up_Up",
    "boot.two_phase": true,
    "boot.uiboot": "UIBOOT",
    "boot.uichunked": "~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~",
    "boot.uicommand": "BOOT-COMMAND",
    "boot.uiconsole": "BOOT-CONSOLE",
    "boot.uihead": "BOOT-HEAD",
    "boot.uiimage": "BOOT-IMAGE",
    "boot.uiinput": "BOOT-INPUT",
    "boot.uilog": "BOOT-LOG",
    "boot.uipercent": "BOOT-PERCENT",
    "boot.uiprogress": "BOOT-PROGRESS",
    "boot.uisection": "================================================================================",
    "boot.uisubhead": "BOOT-SUBHEAD",
    "boot.uisubsection": "--------------------------------------------------------------------------------",
    "boot.unminified": false,
    "boot.unpackaged": false,
    "boot.use_login": false,
    "cli.help.viewer": "man",
    "color": true,
    "content.max_replace": 30,
    "content.max_traversal": 2500,
    "content.retain_originals": true,
    "content.use_caches": true,
    "content.use_checkpoints": false,
    "debug": false,
    "debug.cache": false,
    "debug.capture_errors": true,
    "debug.css": false,
    "debug.http": false,
    "debug.node": false,
    "debug.path": true,
    "debug.register_loggers": false,
    "debug.report_parse_errors": false,
    "debug.throw_evaluations": false,
    "debug.throw_exceptions": false,
    "debug.throw_handlers": false,
    "debug.trap_recursion": false,
    "debug.use_debugger": false,
    "env": "development",
    "escodegen.format.compact": true,
    "fork.delay": 10,
    "fork.interval": 5000,
    "fork.requeue_delay": 10,
    "help": false,
    "http.simple_cors_only": false,
    "http.timeout": 15000,
    "http.use_webdav": true,
    "import.check_404": "false",
    "import.chunks": false,
    "import.manifests": false,
    "import.metadata": false,
    "import.packages": false,
    "import.source": "local",
    "import.use_dom": true,
    "job.delay": 0,
    "job.heartbeat_interval": 10,
    "job.heartbeat_threshold": 100,
    "job.interval": 10,
    "job.max_interval": 600000,
    "job.track_stats": false,
    "jsonp.delay": 1000,
    "jsonp.frame_id": "JSONP",
    "karma.boot.profile": "app#contributor",
    "karma.boot.unminified": false,
    "karma.boot.unpackaged": false,
    "karma.load_path": "TIBET-INF/tibet/lib/src",
    "karma.load_script": "tibet_loader.min.js",
    "karma.port": 9876,
    "karma.proxy": 9877,
    "karma.script": ":test",
    "karma.slot": "__karma__",
    "karma.timeout": 15000,
    "keyboard.shortcut_cancel_delay": 500,
    "log.activities": true,
    "log.appender": "TP.log.BrowserAppender",
    "log.awaken_content": false,
    "log.bind_binding": false,
    "log.bind_refresh": false,
    "log.bootcfg": false,
    "log.bootenv": false,
    "log.buffer_size": 5,
    "log.code_changes": false,
    "log.color.debug": "magenta",
    "log.color.delta": "grey",
    "log.color.error": "red",
    "log.color.fatal": "red",
    "log.color.info": "white",
    "log.color.mode": "terminal",
    "log.color.severe": "red",
    "log.color.slow": "yellow",
    "log.color.system": "cyan",
    "log.color.time": "grey",
    "log.color.trace": "grey",
    "log.color.verbose": "grey",
    "log.color.warn": "yellow",
    "log.console_signals": false,
    "log.content_transform": false,
    "log.css_processing": false,
    "log.default_factory": "TP.log.Logger",
    "log.default_format": "tsh:pp",
    "log.dom_focus_signals": false,
    "log.dom_loaded_signals": false,
    "log.errors": true,
    "log.history": false,
    "log.hook": false,
    "log.inferences": false,
    "log.io": false,
    "log.jobs": false,
    "log.keys": false,
    "log.level": "INFO",
    "log.links": false,
    "log.load_signals": false,
    "log.max_size": 1000,
    "log.node_detachment": true,
    "log.node_discarded": true,
    "log.null_namespaces": false,
    "log.privilege_requests": false,
    "log.raise": true,
    "log.request_signals": false,
    "log.routes": false,
    "log.scans": false,
    "log.security": true,
    "log.signal_stack": false,
    "log.signals": false,
    "log.stack": true,
    "log.stack_file_info": true,
    "log.tsh_desugar": false,
    "log.tsh_execute": false,
    "log.tsh_phase_nodes": false,
    "log.tsh_phase_skips": false,
    "log.tsh_phases": false,
    "log.tsh_run": false,
    "log.tsh_signals": false,
    "log.tsh_tokenize": false,
    "log.tsh_xmlify": false,
    "log.user_io_signals": false,
    "log.xpaths": false,
    "mouse.click_delay": 0,
    "mouse.drag_delay": 100,
    "mouse.drag_distance": 3,
    "mouse.hover_delay": 300,
    "mouse.hover_repeat": 100,
    "oo.$$cache_children": true,
    "oo.$$cache_cnames": true,
    "oo.$$cache_parents": true,
    "oo.$$cache_pnames": true,
    "oo.$$construct_dnus": true,
    "oo.$$invoke_inferences": true,
    "oo.$$traits_autoresolve": true,
    "oo.$$use_backstop": false,
    "oo.$$use_inferencing": true,
    "oo.traits_warn": false,
    "oo.unique_types": true,
    "os.exec_async": true,
    "os.exec_delay": 1000,
    "os.exec_interval": 300,
    "pack.extension": "_c",
    "path.app": "~app_root",
    "path.app_bin": "~app/bin",
    "path.app_boot": "~app_inf/boot",
    "path.app_build": "~app/build",
    "path.app_cache": "~app_tmp/cache",
    "path.app_cfg": "~app_inf/cfg",
    "path.app_change": "~app_src/changes",
    "path.app_cmd": "~app_inf/cmd",
    "path.app_dat": "~app_inf/dat",
    "path.app_deps": "~app/deps",
    "path.app_dna": "~app_inf/dna",
    "path.app_etc": "~app/etc",
    "path.app_inf": "~app/TIBET-INF",
    "path.app_lib": "~app/lib",
    "path.app_log": "~/log",
    "path.app_media": "~app/media",
    "path.app_npm": "~/node_modules",
    "path.app_schema": "~app/schema",
    "path.app_src": "~app/src",
    "path.app_styles": "~app/styles",
    "path.app_test": "~app/test",
    "path.app_tmp": "~app_inf/tmp",
    "path.app_tsh": "~app_inf/tsh",
    "path.app_xhtml": "~app/xhtml",
    "path.app_xml": "~app_inf/xml",
    "path.app_xmlbase": "~app_xhtml",
    "path.app_xsl": "~app_inf/xsl",
    "path.blank_page": "~lib_xhtml/blank.xhtml",
    "path.boot_media": "~app_boot/media",
    "path.boot_styles": "~app_boot/styles",
    "path.boot_xhtml": "~app_boot/xhtml",
    "path.ide_root": "~lib_src/tibet/tools/sherpa",
    "path.ide_src": "~ide_root/src",
    "path.iframe_page": "~app_boot/xhtml/blank.xhtml",
    "path.lib": "~lib_root",
    "path.lib_bin": "~lib/bin",
    "path.lib_boot": "~tibet_src/boot",
    "path.lib_build": "~lib_lib/src",
    "path.lib_cfg": "~lib_lib/cfg",
    "path.lib_cmd": "~lib_lib/cmd",
    "path.lib_dat": "~lib_lib/dat",
    "path.lib_demo": "~lib/demo",
    "path.lib_deps": "~lib/deps",
    "path.lib_dna": "~lib/dna",
    "path.lib_etc": "~lib/etc",
    "path.lib_inf": "~lib/TIBET-INF",
    "path.lib_keyrings": "~lib_dat/keyrings.xml",
    "path.lib_lib": "~lib/lib",
    "path.lib_media": "~lib_lib/media",
    "path.lib_npm": "~lib/node_modules",
    "path.lib_schema": "~lib_lib/schema",
    "path.lib_src": "~lib/src",
    "path.lib_styles": "~lib_lib/styles",
    "path.lib_test": "~lib/test",
    "path.lib_tsh": "~lib_lib/tsh",
    "path.lib_vcards": "~lib_dat/vcards.xml",
    "path.lib_version_file": "http://www.technicalpursuit.com/tibet/latest.js",
    "path.lib_xhtml": "~lib_lib/xhtml",
    "path.lib_xml": "~lib_lib/xml",
    "path.lib_xsl": "~lib_lib/xsl",
    "path.npm_dir": "node_modules",
    "path.npm_file": "package.json",
    "path.sherpa_screen_0": "~boot_xhtml/home.xhtml",
    "path.start_page": "~app/index.html",
    "path.tdc_root": "~lib_src/tibet/tools/tdc",
    "path.tdc_src": "~tdc_root/src",
    "path.tds_file": "~/tds.json",
    "path.tds_plugins": "~/plugins",
    "path.tds_tasks": "~/tasks",
    "path.tibet": "~lib_root",
    "path.tibet_file": "~app/tibet.json",
    "path.tibet_inf": "TIBET-INF",
    "path.tibet_lib": "tibet",
    "path.tibet_src": "~lib_src/tibet",
    "path.uiboot_page": "~app_boot/xhtml/UIBOOT.xhtml",
    "path.uiroot_page": "~app_boot/xhtml/UIROOT.xhtml",
    "path.xpath_parser": "~lib_deps/xpath-tpi.js",
    "path.xslt_boilerplate": "~lib_src/tsh/xsl/tsh_template_template.xsl",
    "perform.max_instrument": 100,
    "project.name": "hello",
    "route.fragment_only": true,
    "route.onstart": true,
    "security.request_privileges": false,
    "sherpa.auto_login": true,
    "sherpa.console_prompt": "sherpaPrompt",
    "sherpa.default_format": "sherpa:pp",
    "sherpa.enabled": true,
    "sherpa.eval_mark_time": 5000,
    "sherpa.num_screens": 1,
    "sherpa.readout_mouse_reset_time": 1000,
    "sherpa.silent": false,
    "sherpa.toggle_key": "TP.sig.DOM_Alt_Up_Up",
    "signal.dom_focus_signals": true,
    "signal.dom_loaded": true,
    "signal.duplicate_interests": false,
    "signal.ignore_via_flag": false,
    "signal.max_stats": 1000,
    "signal.queue_load_signals": false,
    "signal.track_stats": false,
    "sse.max_errors": 10,
    "stack": false,
    "stack.max_backtrace": 30,
    "stack.max_descent": 10,
    "stack.max_recursion": 30,
    "tdc.bubble_fade_time": 2000,
    "tdc.default_format": "tsh:pp",
    "tdc.default_template": "stdio_bubble",
    "tdc.expanded_cells": 3,
    "tdc.highlight": "border",
    "tdc.max_command": 70,
    "tdc.max_notice": 120,
    "tdc.max_status": 40,
    "tdc.silent": false,
    "tdc.toggle_key": "TP.sig.DOM_Alt_Up_Up",
    "tdc.type_collections": true,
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
    "tds.couch.app.root": "public",
    "tds.couch.app_name": "app",
    "tds.couch.host": "127.0.0.1",
    "tds.couch.port": "5984",
    "tds.couch.scheme": "http",
    "tds.couch.watch.empty": "\n",
    "tds.couch.watch.feed": "continuous",
    "tds.couch.watch.filter": "*",
    "tds.couch.watch.heartbeat": 500,
    "tds.couch.watch.ignore": ["node_modules","TIBET-INF/tibet"],
    "tds.couch.watch.initial_retry_delay": 1000,
    "tds.couch.watch.max_retry_seconds": 360,
    "tds.couch.watch.response_grace_time": 5000,
    "tds.couch.watch.root": "~app",
    "tds.couch.watch.since": "now",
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
    "tds.port": 1407,
    "tds.pouch": "pouch",
    "tds.pouch.name": "tds",
    "tds.pouch.prefix": "./pouch/",
    "tds.pouch.route": "/db",
    "tds.secret.key": "ThisIsNotSecureChangeIt",
    "tds.session.key": "T1B3TS3SS10N",
    "tds.session.store": "memory",
    "tds.stop_onerror": true,
    "tds.tasks.db_app": "tws",
    "tds.tasks.db_name": "taskdb",
    "tds.tasks.host": "127.0.0.1",
    "tds.tasks.port": "5984",
    "tds.tasks.scheme": "http",
    "tds.tasks.watch.feed": "continuous",
    "tds.tasks.watch.heartbeat": 500,
    "tds.tasks.watch.inactivity_ms": null,
    "tds.tasks.watch.initial_retry_delay": 1000,
    "tds.tasks.watch.max_retry_seconds": 360,
    "tds.tasks.watch.response_grace_time": 5000,
    "tds.tasks.watch.since": "now",
    "tds.use_cli": false,
    "tds.use_couch": false,
    "tds.use_mocks": false,
    "tds.use_patch": false,
    "tds.use_pouch": false,
    "tds.use_proxy": false,
    "tds.use_tasks": false,
    "tds.use_watch": true,
    "tds.use_webdav": false,
    "tds.watch.event": "fileChange",
    "tds.watch.heartbeat": 10000,
    "tds.watch.ignore": ["node_modules","TIBET-INF/tibet"],
    "tds.watch.root": "~app",
    "tds.watch.uri": "/_tds/watch",
    "tds.webdav.mount": "/",
    "tds.webdav.root": "~app",
    "tds.webdav.uri": "/_tds/webdav",
    "test.anti_starve_timeout": 10,
    "test.case_mslimit": 5000,
    "test.fail_on_error_log": true,
    "test.running": false,
    "test.suite_mslimit": 30000,
    "tibet.debug": true,
    "tibet.dna": "default",
    "tibet.hostlang": "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd",
    "tibet.offline": false,
    "tibet.plugins": false,
    "tibet.space_after_function_name": false,
    "tibet.tdc": false,
    "tibet.uicanvas": "UIROOT",
    "tibet.uiroot": "UIROOT",
    "tibet.uiroot_framed": false,
    "tibet.uiroot_multi": false,
    "tibet.uiscreenprefix": "SCREEN_",
    "tibet.uiscreens": "UISCREENS",
    "tibet.verbose": true,
    "tibet.version": "v5.0.0-dev.7",
    "tsh.default_format": "tsh:pp",
    "tsh.default_sleep": 3000,
    "tsh.ignore_eval_errors": false,
    "tsh.max_lint_series": 600000,
    "tsh.max_lint_step": 10000,
    "tsh.max_sleep": 3000,
    "tsh.max_test_series": 600000,
    "tsh.max_test_step": 15000,
    "tsh.split_commands": false,
    "tsh.trace_commands": false,
    "tsh.warn_extra_help": false,
    "uri.handler.default": "TP.core.URLHandler",
    "uri.handler.file": "TP.core.FileURLHandler",
    "uri.handler.http": "TP.core.HTTPURLHandler",
    "uri.keybindings_fallback": false,
    "uri.mapper": "TP.core.URIMapper",
    "uri.process_remote_changes": false,
    "uri.remote_watch": true,
    "uri.remote_watch_sources": ["~app_src","~app_styles","~app_cfg"],
    "uri.rewriter": "TP.core.URIRewriter",
    "uri.router": "TP.core.URIRouter",
    "uri.style_fallback": true,
    "uri.template_fallback": true,
    "usage": false,
    "user.cookie": "username",
    "user.default_keyring": "Public",
    "user.default_name": "Guest",
    "user.default_org": "Public",
    "user.default_role": "Public",
    "user.default_unit": "Public",
    "verbose": false,
    "websocket.timeout": 15000
}
```

Descriptions for the majority of these are sparse, but usually sufficient. See
the `tibet_cfg.js` file for more information.
