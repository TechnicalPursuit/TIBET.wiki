With any application development process there are administrative tasks to
perform. You need to create your application, you need to configure its
components, you need to test it, you need to deploy it into production. A
well-organized process is key.

The `tibet` command provides a fully-supported set of commands to perform all
the common tasks involved in creating, testing, packaging, and deploying
applications.

Unlike a typical task runner, the `tibet` command accesses
live runtime information from your application including the
types, methods, and resources your application uses. This metadata is
leveraged by `tibet` commands to optimize your workflow.

<img alt="CLI Overview" src="./images/cli_overview.png"/>
---
<div width="100%" align="center">CLI Overview</div><br/>


If you require functionality that isn't supported by the `tibet` command you can
extend it using TIBET `makefile` targets, TIBET custom commands, Grunt, or Gulp.
We encourage you to <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues/new">submit a feature
request</a> if you think we overlooked something useful.

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- No installation of additional components, packages, or modules.
- Fully integrated with the TIBET client and server (TDS).
- Full access to runtime metadata and TIBET Shell commands.
- Extensible via custom commands, 'tibet make', Grunt, or Gulp.
- Fully supported as part of the overall TIBET ecosystem.

<a name="tl" href="#"></a>
## tl;dr

The `tibet` command is installed with TIBET and is a fully-supported element of
the TIBET ecosystem. With the `tibet` command you can create, configure, test,
package, and deploy your applications out of the box. For certain
reflection-driven commands the `tibet` command relies on PhantomJS. No other
dependencies are required.

```bash
$ tibet

Usage: tibet <command> <options>

The tibet command can invoke TIBET built-ins, custom commands,
tibet makefile.js targets, grunt targets, or gulp targets based
on your project configuration and your specific customizations.

<command> built-ins include:

    appcache apropos clone config context doclint echo freeze
    help init lint make package quickstart reflect release
    resource rollup start tag test thaw tsh user version

makefile.js targets include:

    build checkup clean resource rollup

<options> always include:

    --help         display command help text
    --usage        display command usage summary
    --color        colorize the log output [true]
    --verbose      work with verbose output [false]
    --debug        turn on debugging output [false]
    --stack        display stack with error [false]

Configure default parameters via 'tibet config'.

demo@0.1.0 /Users/ss/.nvm/v0.10.36/bin/tibet
```

Take advantage of:

- `tibet help {{command}}` for details on each specific command.
- `tibet reflect` to view TIBET library types, methods, etc.
- `tibet apropos` to search for types/methods related to a topic.

---

<a name="toc" href="#"></a>
## In Depth

#### [CLI Cookbook](#cookbook)

##### [Installation](#install)
- [Installing `tibet`](#installtibet)
- [PhantomJS](#installphantom)

##### [Command Help](#commandhelp)
- [List All Commands](#listall)
- [Specific Command Help](#specifichelp)

##### [Application Basics](#appcreation)
- [Create A Project](#cookbookclone)
- [Initialize A Project](#cookbookinit)
- [Start The Server](#cookbookstart)

##### [Application Development](#appdevelopment)
- [Creating A Tag](#cookbooktag)
- [Creating A Type](#cookbooktype)
- [Linting Your Code](#cookbooklint)

##### [Application Testing](#apptesting)
- [Testing With PhantomJS](#phantomtesting)
- [Testing With Karma](#karmatesting)

#### [Extending The CLI](#extending)
- [Creating A Command](#customcmds)
- [Using `tibet make`](#make)
- [Integrating Grunt](#grunt)
- [Integrating Gulp](#gulp)

#### [Command Reference](#commands)

---

<a name="cookbook" href="#"></a>
## CLI Cookbook

<a name="install" href="#"></a>
#### Installation

<a name="installtibet" href="#"></a>
##### Installing `tibet`

The `tibet` command is installed automatically when you install TIBET. If you
haven't installed TIBET yet first make sure you've installed Node.js 0.10 or
higher. With Node.js installed can use `npm install -g` to install TIBET:

```bash
npm install -g tibet
```

<a name="installphantom" href="#"></a>
##### Installing PhantomJS

A few commands in the TIBET CLI rely on PhantomJS to operate properly (test,
tsh, reflect). Commands that rely on PhantomJS will prompt you to install
PhantomJS if you run them without PhantomJS installed.

To install PhantomJS follow the instructions at <a
target="_blank" href="http://phantomjs.org">http://phantomjs.org</a>.

<a name="commandhelp" href="#"></a>
#### Command Help

<a name="listall" href="#"></a>
##### List All Commands

To list all available built-in commands, `tibet make` targets, and custom
commands within a project use the `tibet` command alone or `tibet help`:

```bash
$ tibet [help]

Usage: tibet <command> <options>

The tibet command can invoke TIBET built-ins, custom commands,
tibet makefile.js targets, grunt targets, or gulp targets based
on your project configuration and your specific customizations.

<command> built-ins include:

    apropos cache clone config context doclint echo freeze
    help init lint make package quickstart reflect release
    resource rollup start tag test thaw tsh user version

makefile.js targets include:

    build checkup clean resource rollup

<options> always include:

    --help         display command help text
    --usage        display command usage summary
    --color        colorize the log output [true]
    --verbose      work with verbose output [false]
    --debug        turn on debugging output [false]
    --stack        display stack with error [false]

Configure default parameters via 'tibet config'.

demo@0.1.0 /Users/ss/.nvm/v0.10.36/bin/tibet
```

The output will show the current list of commands as well as any common command
options and the version of TIBET you're currently running.


<a name="specifichelp" href="#"></a>
##### Specific Command Help

To get help on a specific command use either `tibet help <command>` or `tibet
<command> --help`. In the sample below we're displaying help for the `tibet
apropos` command.

TIBET's CLI commands produce UNIX-style man pages for their help output:

<pre>
$ tibet help apropos

TIBET-APROPOS(1)                                                                                                  TIBET-APROPOS(1)

NAME
       tibet-apropos - list objects/methods related to one or more terms

SYNOPSIS
         tibet apropros <terms> [--comments] [--limit=N] [--no-ignorecase]

DESCRIPTION
       Runs the TSH :apropos command to find methods related to one or more topics.

       This is a good command to use when you know what you'd like to do conceptually
       but are unsure of what options TIBET may offer to support your goals.

       By default this command searches method names for matches to search terms.
       The terms provided can be simple strings or JavaScript-style RegExp literals.
       When you provide more than one term the terms are combined using and semantics
       meaning that all terms must match a result for it to be presented. You can use
       RegExp literal syntax with vertical bars (|) to create or conditions.

OPTIONS
       o terms :
         A space-separated list of separate terms to match. Each term can be either a
         simple string or a JavaScript RegExp literal.

       o --comments :
         Search comment text in addition to the method name. This will greatly expand
         the set of returned values depending on the term in question.

       o --limit :
         Set a minimum match count for success. Items which don't match the search
         term at least --limit number of times will be discarded. The default value is
         2.

       o --no-ignorecase :
         Use a case-sensitive search. Searches are normally case-insensitive to
         improve the chances you will find appropriate suggestions in the result list.

EXAMPLES
   Search for methods whose name matches a regular expression:
         $ tibet apropos '/nodeGetFirst/'

         Loading TIBET via PhantomJS 2.0.0 at September 26, 2015 at 11:14:56 MDT
         TIBET loaded in 3516 ms. Starting execution.
         - by name

         TP_Primitive_nodeGetFirstAncestorByAttribute
         TP_Primitive_nodeGetFirstAncestorByTagName
         TP_Primitive_nodeGetFirstChildByType
         TP_Primitive_nodeGetFirstChildContentNode
         TP_Primitive_nodeGetFirstChildElement
         TP_Primitive_nodeGetFirstDescendantByType
         TP_Primitive_nodeGetFirstElementByAttribute
         TP_Primitive_nodeGetFirstElementByTagName
         TP_Primitive_nodeGetFirstElementChildByAttribute
         TP_Primitive_nodeGetFirstElementChildByTagName
         TP_Primitive_nodeGetFirstSiblingElement

   Search for methods whose name includes a particular string:
         $ tibet apropos clip

         Loading TIBET via PhantomJS 2.0.0 at September 26, 2015 at 11:14:56 MDT
         TIBET loaded in 3516 ms. Starting execution.
         - by name

         TP_Primitive_elementSetClipRect (8)
         TP_Primitive_elementGetClipRect (7)

   Expand that search to include method comment text:
         $ tibet apropos clip --comments --limit 1

         Loading TIBET via PhantomJS 2.0.0 at September 26, 2015 at 11:14:56 MDT
         TIBET loaded in 3516 ms. Starting execution.
         - by name

         TP_Primitive_elementSetClipRect (8)
         TP_Primitive_elementGetClipRect (7)

         - by comment

   Expand that search to include method comments and only 1 match:
         $ tibet apropos clip --comments --limit 1

         Loading TIBET via PhantomJS 2.0.0 at September 26, 2015 at 11:14:56 MDT
         TIBET loaded in 3516 ms. Starting execution.
         - by name

         TP_Primitive_elementSetClipRect (8)
         TP_Primitive_elementGetClipRect (7)

         - by comment

         TP.core.MultiTransition_Inst_step (1)
         TP.xctrls.clipbox_Inst_setDisplayValue (1)
         TP_Primitive_elementWrapToContent (1)

ENVIRONMENT
SEE ALSO
       o reflect(1)

                                                            April 2016                                            TIBET-APROPOS(1)
</pre>

<a name="appcreation" href="#"></a>
#### Application Basics

<a name="cookbookclone" href="#"></a>
##### Create A Project

To create a new application you use `tibet clone`:

```bash
$ tibet clone hello
TIBET dna 'default' cloned to hello as app 'hello'.
```

In the above example we've created a simple `hello` application that uses the
`default` project dna which gives you everything you need to build a full-stack
TIBET application based on the TIBET Data Server.

You can list the available `dna` options using `tibet clone --list`:

```bash
$ tibet clone --list
couch
default
electron
ghpages
noserver
```

<a name="cookbookinit" href="#"></a>
##### Initialize A Project

Once a project has been created you need to initialize it to install the various
`npm` packages and dependencies for that particular project type.

```bash
$ cd hello
$ tibet init
Initializing new default project...
installing project dependencies via 'npm install', be patient.
Project initialized successfully.
```

<a name="cookbookstart" href="#"></a>
##### Start The Server

Start the TDS by typing `tibet start`:

```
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
  /////////;;,,_      //   ,//////////;,_
              `'/,_   '/              `'///,_
                 `'/,_ /                   '//,
                    '/,/,                    '/_
                      `/,                     `/,
                        '                      `/
                                               '/
                                                /

hello 0.1.0 (development) running on TIBET v5.0.0-dev.7 at http://127.0.0.1:1407
```

<a name="appdevelopment" href="#"></a>
#### Application Development

<a name="cookbooktag" href="#"></a>
##### Creating A New Tag

TIBET development is largely about creating, refining, and leveraging tags. For
example, you can create a new `hello:world` tag using:

``` bash
$ tibet tag hello:world
```

Running this command within a project will create a new tag type and
associated template file and ensure they'll load when TIBET launches the
application. Code for the new tag will be placed in `~app_src/tags/{{tagname}}`
and includes a controller, template, style sheet, and test file by default. Tags
normally use <a href="TIBET-Data-Binding">Data Binding</a> for model data.

<a name="cookbooktype" href="#"></a>
##### Creating A New Type

For types which are not tags you can use the `tibet type` command:

``` bash
$ tibet type hello:controller
```

Unlike the `tibet tag` command this command will produce a single file and will
place it in the `~app_src` directory. Options on the command allow you to
specify a supertype.


<a name="cookbooklint" href="#"></a>
##### Linting Your Code

TIBET projects include a `.eslintrc` file adhering to
<a target="_blank" href="TIBET-Coding-Standards">TIBET Coding Standards</a>. You
can obviously edit this file to match your specific requirements.

You can lint your project using `tibet lint`, which runs ESLint against the
subset of files TIBET knows make up your application:

```bash
$ tibet lint

0 errors, 0 warnings in 12 of 12 files.
```

<a name="apptesting" href="#"></a>
#### Application Testing

<a name="phantomtesting" href="#"></a>
##### Testing With PhantomJS

TIBET projects come ready to test. The `tibet test` command will test your
project by launching and running it within PhantomJS.

```bash
$ tibet test

# Loading TIBET via PhantomJS 2.0.0 at April 16, 2016 at 19:53:51 MDT
# TIBET loaded in 3161 ms. Starting execution.
# TIBET starting test run
# 2 suite(s) found.
1..3
#
# tibet test APP --suite='APP suite'
ok - Has a namespace.
ok - Has an application type.
# pass: 2 total, 2 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# tibet test APP.hello.app --suite='APP.hello:app suite'
ok - Is a templated tag.
# pass: 1 total, 1 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# PASS: 3 total, 3 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.

# Finished in 3247 ms w/TSH exec time of 86 ms.
```

<a name="karmatesting" href="#"></a>
##### Testing With Karma

TIBET also supports testing via the `karma` package.

See the instructions at <a target="_blank" href="https://github.com/TechnicalPursuit/karma-tibet">https://github.com/TechnicalPursuit/karma-tibet</a> for more.

<a href="extending" href="#"></a>
## Extending The CLI


<a name="customcmds" href="#"></a>
#### Creating A Command

Every TIBET project includes a `TIBET-INF/cmd` directory either at the top level
or within a `public` directory if it's a project that includes a server. This
directory is referred to by TIBET configuration data as `~app_cmd`.

To create a new command you can copy the TIBET library `echo` command to the
~app_cmd directory. Name it whatever you like, but be aware that commands in the
application will override commands in the TIBET library.

For example, from the root of our project we might do the following:

```
cp ./node_modules/tibet/src/tibet/cli/echo.js ./public/TIBET-INF/cmd/fluffy.js
```

If you use the `tibet` command to list available commands you'll see:

```
$ tibet
...snipped...

Project <commands> include:

    fluffy

...snipped...
```

TIBET commands inherit from a common supertype and have a number of default
behaviors which allow you to parse command line arguments, log, format, and do
other common operations. See the source for the various TIBET commands for
plenty of detailed examples. In most cases you just want to update `execute`.

Edit the `execute` method to perform whatever operations you desire:

```javascript
/**
 * Perform the actual command processing logic.
 * @returns {Number} A return code. Non-zero indicates an error.
 */
Cmd.prototype.execute = function() {
    if (this.options) {
        this.info('Options:');
        this.info(beautify(JSON.stringify(this.options)));
    }
};

```

<a name="make" href="#"></a>
#### Using `tibet make`

To create simple project-specific 'commands' you can leverage `tibet make`
instead of creating a custom command. The `tibet make` command reads your
project's `~app_cmd/makefile.js` file and can run any target found there.

Common targets include:
- build
- clean
- checkup

Here's a sample project `makefile.js` file:

```js
/**
 * Sample TIBET-style makefile. Target functions are converted to promise
 * objects so you can use then() to chain tasks easily. Use resolve or reject
 * to notify when the target has completed.
 */

(function() {

    'use strict';

    var sh,
        path,
        helpers,
        targets;

    path = require('path');
    sh = require('shelljs');
    helpers = require('tibet/etc/cli/make_helpers');

    /**
     * Canonical `targets` object for exporting the various target functions.
     */
    targets = {};

    /**
     */
    targets.build = function(make) {
        make.log('building app...');

        targets.clean().then(
            //targets.resource).then(
            targets.rollup).then(
            function() {
                targets.build.resolve();
            },
            function() {
                targets.build.reject();
            });
    };

    /**
     * Run lint and test commands to verify the code is in good shape.
     */
    targets.checkup = function(make) {
        var result;

        make.log('checking for lint...');

        result = sh.exec('tibet lint');
        if (result.code !== 0) {
            targets.checkup.reject();
            return;
        }

        make.log('running unit tests...');

        result = sh.exec('tibet test');
        if (result.code !== 0) {
            targets.checkup.reject();
            return;
        }

        targets.checkup.resolve();
    };

    /**
     */
    targets.clean = function(make) {
        var dir;

        make.log('cleaning...');

        dir = make.CLI.expandPath('~app_build');
        if (sh.test('-d', dir)) {
            sh.rm('-rf', path.join(dir, '*'));
        }

        dir = make.CLI.expandPath('~app_log');
        if (sh.test('-d', dir)) {
            sh.rm('-rf', path.join(dir, '*'));
        }

        targets.clean.resolve();
    };

    /**
     */
    targets.resource = function(make) {
        var dir;

        make.log('inlining resources...');

        helpers.resources(make, {

        }).then(
        function() {
            targets.resource.resolve();
        },
        function() {
            targets.resource.reject();
        });
    };

    /**
     */
    targets.rollup = function(make) {
        var dir;

        make.log('rolling up assets...');

        dir = make.CLI.expandPath('~app_build');
        if (!sh.test('-d', dir)) {
            sh.mkdir(dir);
        }

        helpers.rollup(make, {
            pkg: '~app_cfg/tibet.xml',
            config: 'base',
            phase: 'one',
            dir: dir,
            prefix: 'tibet_',
            headers: true,
            minify: false,
            zip: true
        }).then(function() {
            return helpers.rollup(make, {
                pkg: '~app_cfg/tibet.xml',
                config: 'base',
                phase: 'one',
                dir: dir,
                prefix: 'tibet_',
                headers: true,
                minify: true,
                zip: true
            });
        }).then(function() {
            return helpers.rollup(make, {
                pkg: '~app_cfg/main.xml',
                config: 'base',
                phase: 'two',
                dir: dir,
                prefix: 'app_',
                headers: true,
                minify: false,
                zip: true
            });
        }).then(function() {
            return helpers.rollup(make, {
                pkg: '~app_cfg/main.xml',
                config: 'base',
                phase: 'two',
                dir: dir,
                prefix: 'app_',
                headers: true,
                minify: true,
                zip: true
            });
        }).then(
        function() {
            targets.rollup.resolve();
        },
        function() {
            targets.rollup.reject();
        });
    };

    module.exports = targets;

}());
```

Targets in a TIBET `makefile.js` file are connected via `Promise` API which
allows you to build asynchronous command processes with ease.

<a name="grunt" href="#"></a>
#### Integrating Grunt

If you prefer to use the Grunt task runner as your CLI extension mechanism
that's fine too. The `tibet` command will automatically delegate unknown command
operations to `Grunt` provided it sees a standard `Gruntfile.js` file in your
project root.


```
/**
 * Sample Gruntfile.js
 *
 * TIBET's cli will fall back to Grunt if you add 'grunt-cli' and the grunt task
 * modules appropriate to your tasks to package.json and npm install them.
 */

module.exports = function(grunt) {
    grunt.initConfig({
        pkg: grunt.file.readJSON('package.json')
    });

    grunt.registerTask('grunt', 'TIBET fallback task test.', function() {
        console.log('TIBET grunt fallback active.');
    });

    grunt.registerTask('default', ['grunt']);
};
```

##### Using TIBET package metadata in Grunt

One of the advantages of the `tibet` command is that it knows a fair amount
about your application thanks to TIBET's package metadata. You can access this
metadata yourself via the `tibet` package.

```
module.exports = function(grunt) {

    //  Capture package information and expand it fully for use.
    var Package = require('tibet').Package;
    var package = new Package({boot: {phase_two: true}, linting: true});

    package.expandPackage();

    grunt.initConfig({

        pkg: grunt.file.readJSON('package.json'),

        eslint: {
            target: package.listPackageAssets()
        },

    grunt.loadNpmTasks('grunt-eslint');

    grunt.registerTask('linty', ['eslint']);
}

<a name="gulp" href="#"></a>
#### Integrating Gulp

Coming soon...


<a href="commands" href="#"></a>
## Command Reference

The current command list for `tibet` is listed below. To get detailed
information on a specific command use `tibet help <command>`:

<a name="apropos" href="#"></a>
- apropos     - lists TIBET types, methods, etc. related to a topic.

<a name="appcache" href="#"></a>
- appcache    - manages application cache manifest content.

<a name="clone" href="#"></a>
- clone       - clones project DNA to create a new project.

<a name="config" href="#"></a>
- config      - manages the TIBET configuration data for a project.

<a name="context" href="#"></a>
- context     - prints the current TIBET project/library context info.

<a name="doclint" href="#"></a>
- doclint     - runs documentation comment lint on your application code.

<a name="echo" href="#"></a>
- echo        - echoes command line arguments. useful an an example command.

<a name="freeze" href="#"></a>
- freeze      - freezes a copy of the TIBET library in a project directory.

<a name="help" href="#"></a>
- help        - produces help on the tibet command set or a specific command.

<a name="init" href="#"></a>
- init        - initializes a new TIBET project after cloning has been done.

<a name="lint" href="#"></a>
- lint        - runs ESLint on project assets as determined by package data.

<a name="make" href="#"></a>
- make        - runs a TIBET makefile.js target such as clean, build, etc.

<a name="package" href="#"></a>
- package     - outputs TIBET loader package information for a project.

<a name="quickstart" href="#"></a>
- quickstart  - prints help output for getting up and running quickly.

<a name="reflect" href="#"></a>
- reflect     - prints reflection data for the TIBET system or your app.

<a name="release" href="#"></a>
- release     - produces a release package with appropriate versioning.

<a name="resource" href="#"></a>
- resource    - lists and optionally builds inline resource files.

<a name="rollup" href="#"></a>
- rollup      - outputs rolled-up (concatenated) application packages.

<a name="start" href="#"></a>
- start       - starts the TIBET Data Server (TDS).

<a name="test" href="#"></a>
- test        - runs the TIBET test harness to test your application.

<a name="thaw" href="#"></a>
- thaw        - thaws a previously frozen application.

<a name="tsh" href="#"></a>
- tsh         - runs a TIBET Shell (TSH) command via PhantomJS + TIBET.

<a name="type" href="#"></a>
- type        - creates a new type (or tag type) and updates manifest.

<a name="user" href="#"></a>
- user        - configures simple TDS user accounts / passwords.

<a name="version" href="#"></a>
- version     - displays application and library version information.


