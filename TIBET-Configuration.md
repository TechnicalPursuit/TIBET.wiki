## Introduction

Large applications benefit from configurability. From adjusting logging levels
to enabling or disabling features and modules, being able to configure your
application is a fundamental requirement for managing large-scale development
and deployment.

TIBET uses an integrated configuration subsystem that shares configuration data
between the command line tools, the client stack, and the client-side IDE and
shell.

---

## Configuration Options

### The `config` command

The primary command line interface to the configuration system is the `tibet
config` command, part of the [TIBET CLI](The-TIBET-Command-Line). The `config`
command gives you complete control over project configuration by managing data
in your project's [tibet.json](#tibet.json) file.

You can see the full options for the `config` command in your version of TIBET
using the `tibet help` command or the `--help` option of the `config` command:

```
$ tibet help config

Usage: tibet config [property[=value]]

Manages and/or displays the current TIBET configuration data.

The config command can output one or more configuration values to the
console based on current configuration data for your application or
update a particular value to a string, number or boolean value.

You can view the entire configuration list by leaving off any specific
value. You can view all values for a particular prefix by listing just
the prefix. You can view a specific value by naming that value directly.

You can dump virtual paths by quoting them as in: '~app' or '~lib'.

Configuration data can also be updated by adding an '=' and value to
a properly defined property name.

Examples:

tibet config -> list all configuration values.
tibet config '~' -> list all path values.
tibet config boot -> list all boot.* values.
tibet config boot.level -> list a single value.
tibet config foo.bar=true -> set foo.bar to true.

NOTE that if you use this command to set values it will rewrite tibet.json
by using the beautify npm module to process the stringified JSON content.
As a result your file may not retain its appearance after updates.

For more visit http://github.com/TechnicalPursuit/TIBET/wiki.

```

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

#### Reading A Value

Reading values is simple, just name the value on the command line:

```
$ tibet config test.setting
fluffy stuff
```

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

### Integration

All of TIBET's command line tools use the configuration data managed by the
`tibet config` command. TIBET's configuration subsytem doesn't stop there
however. The same configuration data is used by the client-side stack and can be
managed at both startup and during application execution.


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

#### Setting Multiple URL Parameters

As you might imagine, you use `&` to add additional parameters to the URL:

```
http://127.0.0.1:1407#?boot.showlog=true&boot.level=trace
```

The only limit is the size of URL allowed by the user's browser.


#### Disabling URL Parsing

For production deployment and other circumstances you may not want TIBET to
parse the URL for parameters. You can make that a reality by setting
`boot.nourlargs` to true in `tibet.json` file or your launch parameters as
described in the discussion below.

### Launch Parameters

Launch parameters are values you set directly in the `TP.boot.launch` command
which triggers the [TIBET Loader](The-TIBET-Loader) to start running.

By default your project's `index.html` file will invoke `TP.boot.launch` without
any options passed as a parameter:

```
TP.boot.launch();
```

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

### Client-Side Configuration

At runtime your TIBET application has full access to, and control over, your
application configuration using the `TP.sys.cfg` and `TP.sys.setcfg` calls.

#### Reading A Runtime Value

The `TP.sys.cfg` command gives you access to configuration data from inside your
application. For example, you can read the value for `boot.level` as follows:

```
var level = TP.sys.cfg('boot.level);
```

#### Reading Multiple Runtime Values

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

#### Setting A Runtime Value

The `TP.sys.setcfg` method lets you set a configuration value at runtime. Values
set in this fashion are transient, they don't persist in your project's
`tibet.json` file, but they affect your application during runtime.

For example, you might temporarily enable code for an experimental feature with:
```
TP.sys.setcfg('featureX', true);
```

If you've wrapped that feature's code with `if (TP.sys.cfg('featureX')) {...}`
you now have a "feature flipper" for that code.


## Configuration Files

<a href="#" name="tibet.json"></a>
#### tibet.json

Every TIBET project contains a configuration file, `tibet.json`, which is a JSON
file containing project-specific configuration data. This file is the target for
any `tibet config` operations which set persistent configuration values.

Here's a simple example `tibet.json` file set up to boot the project with a full
development profile that includes unminified code and unpackaged (single-file)
loading.

```
{
    "//": "TIBET project file. Set configuration parameters here.",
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

#### tibet\_cfg.js

If the `tibet.json` file is so sparsely populated where do the rest of the
configuration values come from?

The answer is the `tibet_cfg.js` file found in your version of TIBET. This file
is typically found in the `src/tibet/boot` directory of your TIBET installation.

The `tibet_cfg.js` file is a series of calls to `TP.sys.setcfg` which define all
the default configuration values for TIBET.

When you run the CLI a `TP.sys.setcfg` method is built so calls in
`tibet_cfg.js` run properly. This allows both the CLI and client-side
runtime to share baseline configuration data. Both environments also load your
`tibet.json` file.

##### NOTE: You should not edit tibet_cfg.js. Edit your tibet.json file instead.

#### Boot Profiles

When your application launches it reads `boot.profile` and `boot.config`
configuration values to determine which application package to load. These
values ultimately point to a TIBET package and a specific config within that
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

Package properties are used in addition to settings in your `tibet.json` file
whenever you launch that package/config.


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


## Configuration Keys

Below is a list of default configuration values at the time of this writing:

``` json
{
    "~": "/Users/ss/tmp/fluffy",
    "~app": "/Users/ss/tmp/fluffy",
    "~lib": "/Users/ss/tmp/fluffy/node_modules/tibet",
    "//": "TIBET project file. Set configuration parameters here.",
    ".": ["config"],
    "api.lint.keys": false,
    "array.contains.loop.max": 50,
    "boot.assets": null,
    "boot.config": null,
    "boot.consolelog": false,
    "boot.context": "nodejs",
    "boot.defer": true,
    "boot.delta.threshold": 50,
    "boot.error.max": 20,
    "boot.fatalistic": false,
    "boot.level": "INFO",
    "boot.libcomp": "script",
    "boot.live": true,
    "boot.loadoffset": "../../..",
    "boot.moz.xpcom": false,
    "boot.notibetfile": false,
    "boot.nourlargs": false,
    "boot.package": null,
    "boot.package.default": "standard.xml",
    "boot.parallel": true,
    "boot.pause": false,
    "boot.pause.on.error": false,
    "boot.phaseone": true,
    "boot.phasetwo": false,
    "boot.profile": "development#developer",
    "boot.reporter": "console",
    "boot.rootcomp": "tibetdir",
    "boot.show.ide": false,
    "boot.showlog": false,
    "boot.stop.onerror": false,
    "boot.tibetdir": "node_modules",
    "boot.tibetfile": "tibet.json",
    "boot.tibetinf": "TIBET-INF",
    "boot.tibetlib": "tibet",
    "boot.tibetload": "tibet_loader",
    "boot.toggle.on": "TP.sig.DOM_Alt_Up_Up",
    "boot.twophase": true,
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
    "boot.uselogin": false,
    "break.awaken.binds": false,
    "break.awaken.content": false,
    "break.awaken.dom": false,
    "break.awaken.events": false,
    "break.awaken.info": false,
    "break.awaken.style": false,
    "break.bind.base": false,
    "break.bind.change": false,
    "break.bind.refresh": false,
    "break.bind.stderr": false,
    "break.bind.stdin": false,
    "break.bind.stdout": false,
    "break.change": false,
    "break.content.cache": false,
    "break.content.finalize": false,
    "break.content.process": false,
    "break.content.substitute": false,
    "break.content.templating": false,
    "break.content.transform": false,
    "break.css.processing": false,
    "break.device.invoke": false,
    "break.device.observe": false,
    "break.device.redirect": false,
    "break.device.signal": false,
    "break.dnu": false,
    "break.document.loaded": false,
    "break.document.unloaded": false,
    "break.duplicate.attribute": false,
    "break.duplicate.constant": false,
    "break.format": false,
    "break.formatter": false,
    "break.gobi": false,
    "break.html.content": false,
    "break.http.timeout": false,
    "break.http.wrapup": false,
    "break.infer": false,
    "break.invoke": false,
    "break.locale.localize": false,
    "break.locale.parse": false,
    "break.main": false,
    "break.metadata": false,
    "break.node.bypath": false,
    "break.node.construct": false,
    "break.node.detachment": false,
    "break.node.discarded": false,
    "break.node.xslt": false,
    "break.query": false,
    "break.query.css": false,
    "break.rendering": false,
    "break.request.wrapup": false,
    "break.require": false,
    "break.response.content": false,
    "break.shell.execute": false,
    "break.signal": false,
    "break.signal.arm": false,
    "break.signal.dispatch": false,
    "break.signal.domfiring": false,
    "break.signal.exception": false,
    "break.signal.handler": false,
    "break.signal.notify": false,
    "break.signal.register": false,
    "break.stdout": false,
    "break.tdc.stderr": false,
    "break.tdc.stdin": false,
    "break.tdc.stdout": false,
    "break.tsh.action": false,
    "break.tsh.adder": false,
    "break.tsh.alias": false,
    "break.tsh.cmd": false,
    "break.tsh.compile": false,
    "break.tsh.desugar": false,
    "break.tsh.execute": false,
    "break.tsh.filter": false,
    "break.tsh.format": false,
    "break.tsh.getter": false,
    "break.tsh.history": false,
    "break.tsh.interpolate": false,
    "break.tsh.phase.exec": false,
    "break.tsh.pipe.adjust": false,
    "break.tsh.pipe.connect": false,
    "break.tsh.pp": false,
    "break.tsh.setter": false,
    "break.tsh.substitutions": false,
    "break.tsh.tag.exec": false,
    "break.tsh.transform": false,
    "break.tsh.uri": false,
    "break.tsh.xmlify": false,
    "break.unbound": false,
    "break.uri.cache": false,
    "break.uri.catalog": false,
    "break.uri.construct": false,
    "break.uri.content": false,
    "break.uri.entry": false,
    "break.uri.execute": false,
    "break.uri.filter": false,
    "break.uri.fragment": false,
    "break.uri.headers": false,
    "break.uri.load": false,
    "break.uri.map": false,
    "break.uri.mapping": false,
    "break.uri.mime": false,
    "break.uri.nuke": false,
    "break.uri.pack": false,
    "break.uri.parse": false,
    "break.uri.process": false,
    "break.uri.profile": false,
    "break.uri.resolve": false,
    "break.uri.resource": false,
    "break.uri.rewrite": false,
    "break.uri.routing": false,
    "break.uri.save": false,
    "break.uri.transform": false,
    "break.uri.virtual": false,
    "break.validate": false,
    "break.websocket.timeout": false,
    "break.websocket.wrapup": false,
    "break.window.location": false,
    "break.xctrls.replace": false,
    "break.xctrls.request": false,
    "break.xctrls.response": false,
    "break.xpath": false,
    "color": true,
    "content.replace.max": 30,
    "content.traversal.max": 2500,
    "content.use.caches": true,
    "content.use.checkpoints": false,
    "css.process.styles": false,
    "debug": false,
    "debug.cache": false,
    "debug.capture.errors": true,
    "debug.css": false,
    "debug.http": false,
    "debug.node": false,
    "debug.path": true,
    "debug.register.loggers": false,
    "debug.report.parse.errors": false,
    "debug.throw.evaluations": false,
    "debug.throw.exceptions": false,
    "debug.throw.handlers": false,
    "debug.trap.recursion": false,
    "debug.use.debugger": false,
    "fork.delay": 10,
    "fork.interval": 5000,
    "fork.requeue.delay": 10,
    "help": false,
    "http.simple.cors.only": false,
    "http.timeout": 15000,
    "http.use.webdav": true,
    "import.check.404": "false",
    "import.chunks": false,
    "import.manifests": false,
    "import.metadata": false,
    "import.packages": false,
    "import.source": "local",
    "import.usingdom": true,
    "job.delay": 0,
    "job.heartbeat.interval": 10,
    "job.heartbeat.threshold": 100,
    "job.interval": 10,
    "job.interval.max": 600000,
    "job.track.stats": false,
    "jsonp.delay": 1000,
    "jsonp.frame.id": "JSONP",
    "keyboard.shortcut.cancel.delay": 500,
    "log.activities": true,
    "log.appender": "TP.log.BrowserAppender",
    "log.awaken.content": false,
    "log.bind.binding": false,
    "log.bind.refresh": false,
    "log.bootcfg": false,
    "log.bootenv": false,
    "log.buffersize": 5,
    "log.code.changes": false,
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
    "log.console.signals": false,
    "log.console.threshold": undefined,
    "log.content.transform": false,
    "log.css.processing": false,
    "log.default.factory": "TP.log.Logger",
    "log.default.format": "tsh:pp",
    "log.dom.focus.signals": false,
    "log.dom.loaded.signals": false,
    "log.errors": true,
    "log.history": true,
    "log.hook": false,
    "log.inferences": false,
    "log.io": false,
    "log.jobs": false,
    "log.keys": false,
    "log.level": "INFO",
    "log.links": false,
    "log.load.signals": false,
    "log.node.detachment": true,
    "log.node.discarded": true,
    "log.null.namespaces": false,
    "log.privilege.requests": false,
    "log.raise": true,
    "log.request.signals": false,
    "log.routes": true,
    "log.scans": false,
    "log.security": true,
    "log.signal.stack": false,
    "log.signals": false,
    "log.size.max": 1000,
    "log.stack": false,
    "log.stack.file.info": false,
    "log.tsh.desugar": false,
    "log.tsh.execute": false,
    "log.tsh.phase.nodes": false,
    "log.tsh.phase.skips": false,
    "log.tsh.phases": false,
    "log.tsh.run": false,
    "log.tsh.signals": false,
    "log.tsh.tokenize": false,
    "log.tsh.xmlify": false,
    "log.user.io.signals": false,
    "log.xpaths": false,
    "mouse.click.delay": 0,
    "mouse.drag.delay": 100,
    "mouse.drag.distance": 3,
    "mouse.hover.delay": 300,
    "mouse.hover.repeat": 100,
    "npm.//": "fluffy npm package configuration.",
    "npm.dependencies.body-parser": "*",
    "npm.dependencies.chalk": "*",
    "npm.dependencies.compression": "1.0.6",
    "npm.dependencies.csurf": "*",
    "npm.dependencies.diff": "*",
    "npm.dependencies.eslint": "*",
    "npm.dependencies.express": "*",
    "npm.dependencies.express-session": "*",
    "npm.dependencies.grunt": "*",
    "npm.dependencies.grunt-contrib-sass": "*",
    "npm.dependencies.grunt-contrib-watch": "*",
    "npm.dependencies.js-beautify": "*",
    "npm.dependencies.minimist": "*",
    "npm.dependencies.morgan": "*",
    "npm.dependencies.phantomjs": "*",
    "npm.dependencies.serve-static": "*",
    "npm.dependencies.shelljs": "TechnicalPursuit/shelljs",
    "npm.dependencies.tibet": "*",
    "npm.dependencies.watch": "*",
    "npm.engines.node": ">=0.10",
    "npm.engines.npm": ">=1",
    "npm.name": "fluffy",
    "npm.preferGlobal": "false",
    "npm.private": true,
    "npm.version": "0.1.0",
    "oo.$$cache.children": true,
    "oo.$$cache.cnames": true,
    "oo.$$cache.parents": true,
    "oo.$$cache.pnames": true,
    "oo.$$construct.dnus": true,
    "oo.$$invoke.inferences": true,
    "oo.$$traits.resolve": true,
    "oo.$$use.backstop": false,
    "oo.$$use.inferencing": true,
    "oo.traits.warn": false,
    "oo.unique.types": true,
    "os.exec.async": true,
    "os.exec.delay": 1000,
    "os.exec.interval": 300,
    "pack.extension": "_c",
    "path.activity.file": "~app_log/activity.xml",
    "path.app": "~app_root",
    "path.app.bin": "~app/bin",
    "path.app.boot": "~app_inf/boot",
    "path.app.build": "~app/build",
    "path.app.cache": "~app_tmp/cache",
    "path.app.cfg": "~app_inf/cfg",
    "path.app.change": "~app_src/changes",
    "path.app.cmd": "~app_inf/cmd",
    "path.app.dat": "~app_inf/dat",
    "path.app.deps": "~app/deps",
    "path.app.dna": "~app_inf/dna",
    "path.app.etc": "~app/etc",
    "path.app.inf": "~app/TIBET-INF",
    "path.app.lib": "~app/lib",
    "path.app.log": "~app_inf/logs",
    "path.app.media": "~app/media",
    "path.app.npm": "~/node_modules",
    "path.app.schema": "~app/schema",
    "path.app.src": "~app/src",
    "path.app.styles": "~app/styles",
    "path.app.tmp": "~app_inf/tmp",
    "path.app.tsh": "~app_inf/tsh",
    "path.app.tst": "~app/test",
    "path.app.xhtml": "~app/xhtml",
    "path.app.xml": "~app_inf/xml",
    "path.app.xmlbase": "~app_xhtml",
    "path.app.xsl": "~app_inf/xsl",
    "path.blank.page": "~lib_xhtml/blank.xhtml",
    "path.boot.media": "~app_boot/media",
    "path.boot.styles": "~app_boot/styles",
    "path.boot.xhtml": "~app_boot/xhtml",
    "path.ide.root": "~lib_src/tibet/tools/sherpa",
    "path.ide.src": "~ide_root/src",
    "path.iframe.page": "~lib_xhtml/tp_launch_stub.xhtml",
    "path.index.page": "~/index.html",
    "path.keyring.file": "~lib_dat/keyrings.xml",
    "path.lib": "~lib_root",
    "path.lib.bin": "~lib/bin",
    "path.lib.boot": "~lib_inf/boot",
    "path.lib.build": "~lib_lib/src",
    "path.lib.cfg": "~lib_lib/cfg",
    "path.lib.cmd": "~lib_lib/cmd",
    "path.lib.dat": "~lib_lib/dat",
    "path.lib.deps": "~lib/deps",
    "path.lib.dna": "~lib/dna",
    "path.lib.etc": "~lib/etc",
    "path.lib.inf": "~lib/TIBET-INF",
    "path.lib.lib": "~lib/lib",
    "path.lib.media": "~lib_lib/media",
    "path.lib.npm": "~lib/node_modules",
    "path.lib.schema": "~lib_lib/schema",
    "path.lib.src": "~lib/src",
    "path.lib.styles": "~lib_lib/styles",
    "path.lib.tsh": "~lib_lib/tsh",
    "path.lib.tst": "~lib/test",
    "path.lib.version.file": "http://www.technicalpursuit.com/tibet/latest.js",
    "path.lib.xhtml": "~lib_lib/xhtml",
    "path.lib.xml": "~lib_lib/xml",
    "path.lib.xsl": "~lib_lib/xsl",
    "path.listener.file": "~lib_dat/listeners.xml",
    "path.login.page": "~app_xhtml/login.xhtml",
    "path.npm.dir": "node_modules",
    "path.npm.file": "package.json",
    "path.sherpa.screen.0": "~boot_xhtml/home.xhtml",
    "path.string.file": "~lib_dat/strings.tmx",
    "path.tdc.root": "~lib_src/tibet/tools/tdc",
    "path.tdc.src": "~tdc_root/src",
    "path.tibet": "~lib_root",
    "path.tibet.file": "~app/tibet.json",
    "path.tibet.inf": "TIBET-INF",
    "path.tibet.lib": "tibet",
    "path.tibet.src": "~lib_src/tibet",
    "path.uri.file": null,
    "path.vcard.file": "~lib_dat/vcards.xml",
    "path.xpath.parser": "~lib_deps/xpath-tpi.js",
    "path.xslt.boilerplate": "~lib_src/tsh/xsl/tsh_template_template.xsl",
    "perform.instrument.max": 100,
    "project.apptype": null,
    "project.homepage": null,
    "project.ident": null,
    "project.name": null,
    "project.rootpage": null,
    "project.version": null,
    "security.request.privileges": false,
    "sherpa.console.prompt": "sherpaPrompt",
    "sherpa.default.format": "sherpa:pp",
    "sherpa.edit.mark.time": 750,
    "sherpa.num.screens": 1,
    "sherpa.silent": false,
    "sherpa.toggle.on": "TP.sig.DOM_Alt_Up_Up",
    "signal.dom.focus.signals": true,
    "signal.dom.loaded": true,
    "signal.duplicate.interests": false,
    "signal.ignore.via.flag": false,
    "signal.queue.load.signals": false,
    "signal.stats.max": 1000,
    "signal.track.stats": false,
    "stack": false,
    "stack.backtrace.max": 30,
    "stack.descent.max": 10,
    "stack.recursion.max": 30,
    "tdc.bubble.fade.time": 2000,
    "tdc.default.format": "tsh:pp",
    "tdc.default.template": "stdio_bubble",
    "tdc.expanded.cells": 3,
    "tdc.highlight": "border",
    "tdc.max.command": 70,
    "tdc.max.notice": 120,
    "tdc.max.status": 40,
    "tdc.silent": false,
    "tdc.toggle.on": "TP.sig.DOM_Alt_Up_Up",
    "tdc.type.collections": true,
    "tds.404": "NotFound",
    "tds.500": "ServerError",
    "tds.cli.uri": "/tds/cli",
    "tds.patch.root": "~app_src",
    "tds.patch.uri": "/tds/patch",
    "tds.port": 1407,
    "tds.secret": "change this in your TIBET config",
    "tds.watch.event": "fileChange",
    "tds.watch.root": "~app_src",
    "tds.watch.uri": "/tds/watcher",
    "tds.webdav.root": "~app_src",
    "tds.webdav.uri": "/tds/webdav",
    "test.anti.starve.timeout": 10,
    "test.case.mslimit": 5000,
    "test.running": false,
    "test.setting": "fluffy stuff",
    "test.suite.mslimit": 30000,
    "tibet.apptag": null,
    "tibet.debug": true,

▽
    "tibet.dna": "/Users/ss/dev/TPI/TIBET/dna/default",
    "tibet.hostlang": "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd",
    "tibet.keyboard": null,
    "tibet.locale": null,
    "tibet.offline": false,
    "tibet.plugins": false,
    "tibet.sherpa": false,
    "tibet.tdc": false,
    "tibet.theme": null,
    "tibet.uibuffer": null,
    "tibet.uicanvas": "UIROOT",
    "tibet.uiroot": "UIROOT",
    "tibet.uirootframed": false,
    "tibet.uirootmulti": false,
    "tibet.uiscreenprefix": "SCREEN_",
    "tibet.uiscreens": "UISCREENS",
    "tibet.verbose": true,
    "tsh.default.format": "tsh:pp",
    "tsh.ignore.eval.errors": false,
    "tsh.lint.series.max": 600000,
    "tsh.lint.step.max": 10000,
    "tsh.sleep.default": 3000,
    "tsh.sleep.max": 3000,
    "tsh.split.commands": false,
    "tsh.test.series.max": 600000,
    "tsh.test.step.max": 15000,
    "tsh.trace.commands": false,
    "tsh.warn.extra.help": false,
    "uri.handler": "TP.core.URIHandler",
    "uri.keybindings.fallback": false,
    "uri.mapper": "TP.core.URIMapper",
    "uri.rewriter": "TP.core.URIRewriter",
    "uri.router": "TP.core.URIRouter",
    "uri.routing.onstart": true,
    "uri.routing.trigger": "hashchange",
    "uri.style.fallback": true,
    "uri.template.fallback": true,
    "usage": false,
    "verbose": false,
    "websocket.timeout": 15000
}
```

Descriptions for the majority of these are sparse, but usually sufficient. See
the `tibet_cfg.js` file for more information.
