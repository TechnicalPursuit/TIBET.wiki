<img alt="Configuration" src="./images/configuration.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Single unified configuration system for client, server, and CLI.
- Command-line access to set or get system configuration values.
- Separate server-only configuration file with environment support.
- Package-controllable to support environment-specific config values.
- URL-accessible to alter client-side configuration for development.

<a name="tldr" href="#"></a>
# tl;dr

TIBET provides a unified configuration system for its client, server, and
command line.

Project-specific values can be set in each project's `tibet.json`, `tds.json`
and <a href="TIBET-Loader#packagefiles">loader package files</a>. Default values
are kept in the library's `tibet_cfg.js` file.

### From the CLI

Use `tibet config` to set/get configuration data from the CLI.

```
tibet config {name}[={value}]
```

### From the Client

Use `TP.sys.[get]cfg` and `TP.sys.setcfg` to access client-side configuration
data.

```
top.console.log(TP.sys.cfg('boot.profile'));
// or
TP.sys.setcfg('feature.newstuff', true);
```

### From the Server

Use `TDS.getcfg` and `TDS.setcfg` in TDS mocks, routes, or plugins.

### From the URL

Use the URL fragment "query" portion to set client-side configuration
parameters. The format mirrors that of the server-side portion of a URL
(`#[/routepath]?param&param&...`):

```
http://127.0.0.1:1407#/?boot.unminified&boot.unpackaged
```

### From a TIBET package

Use a `property` tag in a TIBET package file to set properties in load packages.

```xml
    <property name="log.level" value="DEBUG"/>
```

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

#### [CLI Access](#commandline)
- [The `config` command](#cliconfig)
- [Setting A Value](#clisetting)
- [Reading A Value](#cliread)
- [Reading Multiple Values](#clireadmulti)
- [Reading All Values](#clireadall)

#### [URL Parameters](#urlparams)
- [Setting A Single URL Parameter](#urlsingle)
- [Setting Multiple URL Parameters](#urlmulti)
- [Disabling URL Parsing](#urldisable)

#### [Boot Profiles](#bootprofiles)
- [Setting a profile property.](#profileset)

#### [Launch Parameters](#launch)
- [Setting A Launch Value](#launchset)

#### [Client-Side Configuration](#clientside)
- [Reading A Runtime Client Value](#clientread)
- [Reading Multiple Runtime Client Values](#clientreadmulti)
- [Setting A Runtime Client Value](#clientset)

#### [Server-Side Configuration](#serverside)
- [Reading A Runtime TDS Value](#serverread)
- [Reading Multiple Runtime TDS Values](#serverreadmulti)
- [Setting A Runtime TDS Value](#serverset)

#### [Configuration Files](#configfiles)
- [tibet.json (client)](#tibet.json)
- [tds.json (server)](#tds.json)
- [tibet\_cfg.js (defaults)](#tibetcfg)

#### [Configuration Resolution](#resolution)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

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

<a name="recipes" href="#"></a>
# cookbook

<a name="commandline" href="#"></a>
### CLI Access

<a name="cliconfig" href="#"></a>
#### The `config` command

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
#### Setting A Value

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
#### Reading A Value

Reading values is simple, just name the value on the command line:

```
$ tibet config test.setting
fluffy stuff
```

<a name="clireadmulti" href="#"></a>
#### Reading Multiple Values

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
#### Reading All Values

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
### URL Parameters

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
#### Setting A Single URL Parameter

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
#### Setting Multiple URL Parameters

As you might imagine, you use `&` to add additional parameters to the URL:

```
http://127.0.0.1:1407#?boot.showlog=true&boot.level=trace
```

The only limit is the size of URL allowed by the user's browser.

<a name="urldisable" href="#"></a>
#### Disabling URL Parsing

For production deployment and other circumstances you may not want TIBET to
parse the URL for parameters. You can make that a reality by setting
`boot.nourlargs` to true in `tibet.json` file or your launch parameters as
described in the discussion below.

<a href="#" name="bootprofiles"></a>
### Boot Profiles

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
#### Setting a profile property.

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
### Launch Parameters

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
#### Setting A Launch Value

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
### Client-Side Configuration

At runtime your TIBET application has full access to, and control over, your
application configuration using the `TP.sys.getcfg` and `TP.sys.setcfg` calls.

<a name="clientread" href="#"></a>
#### Reading A Runtime Client Value

The `TP.sys.cfg` command gives you access to configuration data from inside your
application. For example, you can read the value for `boot.level` as follows:

```
var level = TP.sys.cfg('boot.level);
```

<a name="clientreadmulti" href="#"></a>
#### Reading Multiple Runtime Client Values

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
#### Setting A Runtime Client Value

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
### Server-Side Configuration

The TIBET Server shares configuration data with the rest of TIBET and
augments the standard `tibet.json` file with a `tds.json` file which is only
readable from the server.

<a name="serverread" href="#"></a>
#### Reading A Runtime TDS Value

The `TDS.getcfg` command gives you access to configuration data from inside your
server. For example, you can read the value for `tds.log.level` as follows:

```
var level = TDS.getcfg('tds.log.level);
```

<a name="serverreadmulti" href="#"></a>
#### Reading Multiple Runtime TDS Values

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
#### Setting A Runtime TDS Value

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
### tibet.json (client)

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
### tds.json (server)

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
### tibet\_cfg.js (defaults)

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


Descriptions for the majority of these are sparse, but usually sufficient. See
the `tibet_cfg.js` file for more information.

---

<a name="coder" href="#"></a>
# code

The configuration subsystem involves a common set of files for default values as
well as the code supporting the various setcfg/getcfg APIs in TIBET.

`~lib/src/tibet/boot/tds_loader_pre_template.js` and `~lib/tds/tds_base.js`
contain the core `setcfg` and `getcfg` methods used by the client and server.

Common configuration values are maintained in:

- `~lib/src/tibet/boot/tibet_cfg.js`      (TIBET client configuration)
- `~lib/tds/tds_cfg.js`                   (TDS configuration baseline)

Your project's loader configuration files, found in `~app_cfg` (for example the
`development.xml` file) often contain `<property>` tags for configuration
settings per boot config.


