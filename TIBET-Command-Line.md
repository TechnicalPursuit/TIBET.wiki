<img alt="Command Line" src="./images/cli.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Handle tasks from app creation to testing, building, and deploying.
- Uses application and library metadata for smarter command operation.
- Fully integrated with TIBET Shell (TSH) and the TIBET Data Server (TDS).
- Includes commands for the TIBET Workflow System (TWS) and CouchDB.
- Easily extended via custom command plugins, `tibet make`, Grunt, or Gulp.

---

<a name="tldr" href="#"></a>
# tl;dr

The `tibet` command installs with TIBET and supports every phase of devlelopment.

Use `tibet` or `tibet help` to see available command options:

```bash
$ tibet

Usage: tibet <command> <options>

The tibet command can invoke TIBET built-ins, custom commands,
tibet make targets, grunt targets, or gulp targets based on your
project configuration and your specific customizations.

<command> built-ins include:

    appcache apropos clone config context couch decrypt
    deploy doclint echo encrypt freeze help init lint make
    package path quickstart reflect release resource
    rollup start tds test thaw tsh tws type user version

`tibet make` targets include:

    build build_resources check_lint check_package
    check_tests checkup clean

<options> always include:

    --help         display command help text
    --usage        display command usage summary
    --color        colorize the log output [true]
    --verbose      work with verbose output [false]
    --debug        turn on debugging output [false]
    --stack        display stack with error [false]

Configure default parameters via 'tibet config'.

demo@0.1.0 /Users/ss/.nvm/v6.9.5/bin/tibet
```

Use `tibet help <command>` to view specific help on a command:

```
$ tibet help reflect


```

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

#### [Installation](#install)
- [Installing `tibet`](#installtibet)

#### [Command Help](#commandhelp)
- [List All Commands](#listall)
- [Specific Command Help](#specifichelp)

#### [Application Basics](#appcreation)
- [Create A Project](#cookbookclone)
- [Initialize A Project](#cookbookinit)
- [Start The Server](#cookbookstart)

#### [Application Development](#appdevelopment)
- [Creating A Tag](#cookbooktag)
- [Creating A Type](#cookbooktype)
- [Linting Your Code](#cookbooklint)

#### [Application Testing](#apptesting)
- [Testing With PhantomJS](#phantomtesting)
- [Testing With Karma](#karmatesting)

#### [Extending The CLI](#extending)
- [Creating A Command](#customcmds)
- [Using `tibet make`](#make)
- [Integrating Grunt](#grunt)
- [Integrating Gulp](#gulp)

## [reference](#commands)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

With any application development process there are administrative tasks to
perform. You need to create your application, you need to configure its
components, you need to test it, you need to deploy it into production. A
consistent, well-maintained toolchain is key.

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
extend it using `tibet make` targets, custom TIBET commands, Grunt, or Gulp.
We encourage you to <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/issues/new">submit a feature
request</a> if you think we overlooked something useful.

---

<a name="recipes" href="#"></a>
# cookbook

<a name="install" href="#"></a>
### Installation

<a name="installtibet" href="#"></a>
#### Installing `tibet`

The `tibet` command is installed automatically when you install TIBET. If you
haven't installed TIBET yet first make sure you've installed Node.js. With
Node.js installed can use `npm install -g` to install TIBET:

```bash
npm install -g tibet
```

<a name="commandhelp" href="#"></a>
### Command Help

<a name="listall" href="#"></a>
#### List All Commands

To list all available built-in commands, `tibet make` targets, and custom
commands within a project use the `tibet` command alone or `tibet help`:

```bash
$ tibet [help]

Usage: tibet <command> <options>

The tibet command can invoke TIBET built-ins, custom commands,
tibet make targets, grunt targets, or gulp targets based on your
project configuration and your specific customizations.

<command> built-ins include:

    appcache apropos clone config context couch decrypt
    deploy doclint echo encrypt freeze help init lint make
    package path quickstart reflect release resource
    rollup start tds test thaw tsh tws type user version

`tibet make` targets include:

    build build_resources check_lint check_package
    check_tests checkup clean

<options> always include:

    --help         display command help text
    --usage        display command usage summary
    --color        colorize the log output [true]
    --verbose      work with verbose output [false]
    --debug        turn on debugging output [false]
    --stack        display stack with error [false]

Configure default parameters via 'tibet config'.

demo@0.1.0 /Users/ss/.nvm/v6.9.5/bin/tibet
```

The output will show the current list of commands as well as any common command
options and the version of TIBET you're currently running.


<a name="specifichelp" href="#"></a>
#### Specific Command Help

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
### Application Basics

<a name="cookbookclone" href="#"></a>
#### Create A Project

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
#### Initialize A Project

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
#### Start The Server (or open the application)

All TIBET project DNA supports a `tibet start` operation, even if the project in
question doesn't include a server (ghpages, electron, noserver).

If you are using `default` or `couch` DNA your project will include support for
running the TIBET Data Server.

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

For projects which do not include a server `tibet start` is roughly equivalent
to invoking the `open` command on your platform to view the `index.html` file.
In the case of an Electron project your application will load inside Electron.

<a name="appdevelopment" href="#"></a>
### Application Development

<a name="cookbooktag" href="#"></a>
#### Creating A New Tag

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
#### Creating A New Type

For types which are not tags you can use the `tibet type` command:

``` bash
$ tibet type hello:controller
```

Unlike the `tibet tag` command this command will produce a single file and will
place it in the `~app_src` directory. Options on the command allow you to
specify a supertype.


<a name="cookbooklint" href="#"></a>
#### Linting Your Code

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
### Application Testing

<a name="phantomtesting" href="#"></a>
#### Testing With PhantomJS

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
#### Testing With Karma

TIBET also supports testing via the `karma` package.

See the instructions at <a target="_blank" href="https://github.com/TechnicalPursuit/karma-tibet">https://github.com/TechnicalPursuit/karma-tibet</a> for more.

<a name="extending" href="#"></a>
### Extending The CLI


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
project's `~app_cmd/make/` directory and can run any target found there.

Common targets include:
- build
- clean
- checkup

Here's a sample project make target, the `clean.js` file:

```js
/**
 * Sample TIBET-style make target (the 'clean' target in this case).
 */

(function() {
    'use strict';

    module.exports = function(make, resolve, reject) {
        var dir;

        make.log('removing build artifacts...');

        dir = make.CLI.expandPath('~app_build');
        if (make.sh.test('-d', dir)) {
            make.sh.rm('-rf', make.path.join(dir, '*'));
        }

        dir = make.CLI.expandPath('~app_log');
        if (make.sh.test('-d', dir)) {
            make.sh.rm('-rf', make.path.join(dir, '*'));
        }

        resolve();
    };

}());
```

Individual make targets are loadable modules which are provided the make
command (which gives access to CLI and environment), as well as a promise
resolver and rejector. All make targets run async and leverage the resolver and
rejector to pass/fail and signal the make engine they have completed.

<a name="grunt" href="#"></a>
#### Integrating Grunt

If you prefer to use the Grunt task runner as your CLI extension mechanism
that's fine too. The `tibet` command will automatically delegate unknown command
operations to `Grunt` provided it sees a standard `Gruntfile.js` file in your
project root.


```js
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

```js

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
```

<a name="gulp" href="#"></a>
#### Integrating Gulp

Coming soon...


<a name="commands" href="#"></a>
# reference

<dl class="toc">
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-clone.1.html">clone(1) </a></dt>
<dd>--  clones a project from a template directory</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-config.1.html">config(1) </a></dt>
<dd>--  manages and displays TIBET configuration data</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-context.1.html">context(1) </a></dt>
<dd>--  outputs current context information to stdout</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-couch.1.html">couch(1) </a></dt>
<dd>--  manage CouchDB databases and applications</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-decrypt.1.html">decrypt(1) </a></dt>
<dd>--  decrypt a string using the TDS.decrypt approach</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-deploy.1.html">deploy(1) </a></dt>
<dd>--  deploys an application via `shipit` or `tibet make`</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-doclint.1.html">doclint(1) </a></dt>
<dd>--  validates method comment content</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-echo.1.html">echo(1) </a></dt>
<dd>--  echo command line arguments to stdout</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-encrypt.1.html">encrypt(1) </a></dt>
<dd>--  encrypt a string using the TDS.encrypt approach</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-freeze.1.html">freeze(1) </a></dt>
<dd>--  freezes the current project's TIBET library</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-help.1.html">help(1) </a></dt>
<dd>--  displays help specific to TIBET</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-init.1.html">init(1) </a></dt>
<dd>--  initialize a TIBET project</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-lint.1.html">lint(1) </a></dt>
<dd>--  runs various lint tools on package files</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-make.1.html">make(1) </a></dt>
<dd>--  runs a TIBET makefile.js target</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-package.1.html">package(1) </a></dt>
<dd>--  list package assets either as asset paths or nodes</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-path.1.html">path(1) </a></dt>
<dd>--  resolve and print expanded virtual path value</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-phantomtsh.1.html">phantomtsh(1) </a></dt>
<dd>--  runs a TIBET Shell (TSH) expression in PhantomJS</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-quickstart.1.html">quickstart(1) </a></dt>
<dd>--  outputs first steps for new TIBET users</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-reflect.1.html">reflect(1) </a></dt>
<dd>--  reflects on TIBET objects and methods</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-release.1.html">release(1) </a></dt>
<dd>--  prep and tag a release of TIBET</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-resource.1.html">resource(1) </a></dt>
<dd>--  builds template/css/resource files and config entries</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-rollup.1.html">rollup(1) </a></dt>
<dd>--  concatenates a package#config's resources</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-start.1.html">start(1) </a></dt>
<dd>--  starts the project's TIBET Data Server</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-tds.1.html">tds(1) </a></dt>
<dd>--  starts the project's TIBET Data Server</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-test.1.html">test(1) </a></dt>
<dd>--  runs unit/functional tests on your application</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-thaw.1.html">thaw(1) </a></dt>
<dd>--  thaws a frozen project's TIBET library reference</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-tsh.1.html">tsh(1) </a></dt>
<dd>--  runs a TIBET Shell (TSH) expression</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-tws.1.html">tws(1) </a></dt>
<dd>--  manage CouchDB databases and applications</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-type.1.html">type(1) </a></dt>
<dd>--  creates a new TIBET type</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-user.1.html">user(1) </a></dt>
<dd>--  adds/updates user configuration data</dd>
<dt><a class="toc"
href="http://htmlpreview.github.com/?https://github.com/TechnicalPursuit/TIBET/wiki/doc/html/tibet-version.1.html">version(1) </a></dt>
<dd>--  displays the current project and TIBET version</dd>
</dl>

---

<a name="coder" href="#"></a>
# code

