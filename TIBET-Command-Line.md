With any application development process there are inevitable administrative
tasks to perform. You need to create your application, you need to configure
its components, you need to test it, you need to deploy it into production.

The `tibet` command provides you with an interface to perform all the common
tasks involved in creating, testing, packaging, and deploying your application.

Task runners such as Grunt or Gulp provide support for a lot of these common
tasks, and you're welcome to use them with TIBET, but we prefer the `tibet`
command.

Unlike a typical task runner, the `tibet` command provides access
to runtime information from your application including the
types, methods, and resources your application uses. This metadata is
leveraged by `tibet` commands to optimize your workflow.

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- No installation of additional components, packages, or modules.
- Fully supported component of the TIBET ecosystem.
- Fully integrated with the TIBET client and server (TDS).
- Full access to runtime metadata and TIBET Shell commands.
- Extensible via custom commands, 'tibet make', Grunt, or Gulp.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tldr)

#### [Subject Cookbook](#cookbook)

---

<a name="tldr" href="#"></a>
## tl;dr

Summary...

---
<img alt="TIBET {{title}}" src="./images/{{title}}_overview.png"/>
---
<div width="100%" align="center">{{title}} Overview</div><br/>

Restate advantages

---

<a name="cookbook" href="#"></a>
## Subject Cookbook













### Getting Started

The `tibet` command is installed automatically when you install TIBET. If you
haven't installed TIBET yet first make sure you've installed Node.js 0.10 or
higher. With Node.js installed can use `npm install -g` to install TIBET:

```bash
npm install -g tibet
```

Once the installation completes you can verify everything by typing `tibet
help`:

```bash
$ tibet help

Usage: tibet <command> <options>

TIBET <command> choices include:

	clone config echo help init lint make package
	rollup start version

Common <options> include:

	--help         display command help text
	--usage        display command usage summary
	--color        colorize the log output [true]
	--verbose      work with verbose output [false]
	--debug        turn on debugging output [false]
	--stack        display stack with error [false]

Configure default parameters via tibet.json

tibet@5.0.0 /Users/ss/.nvm/v0.10.24/lib/node_modules/tibet
```


# Application Development

In the context of the CLI, application development refers to the
lifecycle events all applications require including:

- application creation
- application execution
- application testing
- application packaging
- application deployment

### Application Creation

<a name="clone" href="#"></a>
To create a new application you use `tibet clone`. Let's take a look at the help
for that command:

```bash
$ tibet help clone

Usage: tibet clone <appname> [--dna <template>]

Clones a TIBET application template from a TIBET 'dna' directory.
<appname> is required and must be a valid directory name to create.
The optional --dna parameter lets you clone any valid template in
TIBET's 'dna' directory or a directory of your choosing. This latter
option lets you create your own reusable custom application templates.

--dna <template>       Provides for cloning any directory or template.

```bash
The `tibet clone` command builds a new application named {appname} by cloning a
template directory and running its files through a templating engine to replace
any content templates. The default template is a directory named `default` in
TIBET's `dna` directory but you can use any template you like.

Currently supported templates include:

* `default` - A simple `connect` server configuration for basic development.
* `ghpages` - Creates a TIBET web application that can be hosted on GitHub Pages.
* `couchdb` - Creates a "direct-to-database" TIBET+CouchDB web application.
* `noserver` - Uses a "NoServer" configuration for standalone applications.

##### Default

The default template uses a simple Node.js `connect` server instance. You can
use this as a starting point by typing:

```bash
# Clone the template to create a new project
tibet clone <appname>

# cd into the project and initialize it for TIBET
cd <appname>
tibet init

# start the simple server and open your new app in your default browser
tibet start
open http://127.0.0.1:1407/index.html
```

##### CouchDB

TIBET can leverage CouchDB as a server and run your application as a
CouchApp. To use CouchDB:

- Make sure your CouchDB server is running
- Note the URL of your CouchDB server

```bash
# Clone the template to create a new project, specifying the 'couchapp' dna
tibet clone <appname> --dna couchapp

# cd into the project and initialize it for TIBET
cd <appname>
tibet init

# 'freeze' a copy of TIBET into your project, ready for pushing into CouchDB
tibet freeze

# create a Couch database
tibet createdb

# push TIBET and your app over into it
tibet pushdb

# open your new app in your default browser
open http://0.0.0.0:5984/<appname>/_design/app/index.html
```

##### NoServer

TIBET supports launching applications directly from the file system without a
server of any kind. To create a TIBET application of this form use:

```bash
# Clone the template to create a new project, specifying the 'noserver' dna
tibet clone <appname> --dna noserver

# cd into the project and initialize it for TIBET
cd <appname>
tibet init

# Open your new no-server application in your default browser
open index.html

# OR, in a browser:
file://<path-to-appname-dir>/index.html
```

###### File-based Security

NOTE that some browsers have security constraints which may interfere
with launching from the file system. Depending on your deployment
requirements you can choose to configure your browser to allow
file-system launching, install your application as a browser extension,
or use a temporary HTTP server to bootstrap your application into
browser storage where it can then run offline.

Firefox requires the following to allow file-system launching:

- enter `about:config` in the URL bar
- set the `security.fileuri.strict_origin_policy` preference to `false`.

Chrome requires the following to allow file-system launching:

- Execute Chrome from the command line with the `--allow-file-access-from-files`
  flag.

At the time of this writing, Safari and Internet Explorer do not require any
special configuration to execute TIBET from the file system.

##### GitHub Pages

TIBET supports launching applications from GitHub Pages - an environment that
supports only plain web pages and has no application server capability. To use
GitHub Pages as a TIBET deployment environment, first follow the instructions
here:

<a href="https://pages.github.com" target="_blank">GitHub Pages</a>

Then, after you've cloned the repository and pushed the initial index page,
follow these steps:

```bash
# Remove the initial index.html to make way for the TIBET index.html
rm index.html

# Clone the template to create a new project, specifying the 'ghpages' dna
tibet clone . --name <appname> --dna ghpages

# Initialize the project for TIBET
tibet init

# 'freeze' a copy of TIBET into your project, ready for pushing into GitHub
# pages
tibet freeze

# Verify that your app works locally off of the file system before pushing it to
# GitHub Pages
tibet start

# Commit and push TIBET and your app into GitHub pages
git commit -am "Initial TIBET baseline"
git push origin master
```

Note that, as stated on the GitHub Pages web site, you may have to wait a few
minutes after the first time you push to a new GitHub Pages site for your site
to be accessible. This is due to how GitHub Pages works and is not
TIBET related.

##### Apache et. al.

In virtually all other cases you can simply link TIBET into the proper
directory for your server and add a reference to `tibet.js` to your
index.html. When you open your index.html file TIBET will attempt to
boot using the URL it was loaded from to find application resources.

Link TIBET into your server's directory tree using:

```bash
npm link tibet
```


<a name="customdna" href="#"></a>
##### Custom DNA

<a name="make" href="#"></a>
### `tibet make`

```js
/**
 * TIBET platform makefile. Key targets here focus on packaging the various
 * portions of the platform for inclusion in TIBET applications.
 */

(function() {

'use strict';

var sh = require('shelljs');


/**
 * Canonical `targets` object for exporting the various target functions.
 */
var targets = {};


/**
 */
targets.all = function(make) {
    targets.test(make);
};


/**
 */
targets.clean = function(make) {
    make.log('removing build artifacts...');

    if (sh.test('-d', './build')) {
        sh.rm('-rf', './build/*');
    }

    targets.clean.resolve();
};


/**
 */
targets.changes = function(make) {
  make.log('building CHANGES file...');
  targets.changes.resolve();
};


/**
 */
targets.docs = function(make) {
  make.log('generating docs...');
  throw new Error('finish me');
};


/**
 */
targets.lib = function(make) {
    make.log('assembling library components...');

    targets.clean(make);

    // init target is boot, cfg, hook code for index.html pages.
    make.log('rolling up init');
    sh.exec('tibet rollup --no-headers --package \'~lib_cfg/TIBET.xml\' --config init',
        {silent: true},
        function(code, output) {
            if (code !== 0) {
            } else {
                output.to('./build/tibet_loader.min.js');
            }
        });

    // hook target is just hook code for TIBET-enabled pages.
    make.log('rolling up hook');
    sh.exec('tibet rollup --no-headers --package \'~lib_cfg/TIBET.xml\' --config hook',
        {silent: true},
        function(code, output) {
            if (code !== 0) {
            } else {
                output.to('./build/tibet_hook.min.js');
            }
        });

    // base target is the smaller kernel+workflow package.
    make.log('rolling up base');
    sh.exec('tibet rollup --package \'~lib_cfg/TIBET.xml\' --config base',
        {silent: true},
        function(code, output) {
            if (code !== 0) {
            } else {
                output.to('./build/tibet_base.min.js');
            }
        });

    // full target is the classical 'whole enchilada' build
    make.log('rolling up full');
    sh.exec('tibet rollup --package \'~lib_cfg/TIBET.xml\' --config full',
        {silent: true},
        function(code, output) {
            if (code !== 0) {
            } else {
                output.to('./build/tibet_full.min.js');
            }
        });
};


/**
 */
targets.test = function(make) {
  make.log('testing...');
};


/**
 */
targets.a = function(make) {
  make.info('task a entry...');

  var func = function() {
    make.info('task a resolve...');
    targets.a.resolve();
    //targets.a.reject('a');
  };

  setTimeout(func, 3000);
};


/**
 */
targets.b = function(make) {
  make.info('task b entry...');

  targets.a(make).then(
    function() {
        make.info('task b (a then b) resolve');
        make.log(JSON.stringify(make.argv));
        targets.b.resolve();
    },
    function() {
        make.info('task b (a then b) reject');
        targets.b.reject('b');
    });
};

targets.circular1 = function(make) {
    targets.circular2(make).then(
    function() {
        make.debug('then circular1 resolve');
        targets.circular1.resolve();
    },
    function() {
        make.debug('then circular1 reject');
        targets.circular1.reject();
    }
    );
};

targets.circular2 = function(make) {
    targets.circular1(make).then(
    function() {
        make.debug('then circular2 resolve');
        targets.circular2.resolve();
    },
    function() {
        make.debug('then circular2 reject');
        targets.circular2.reject();
    }
    );
};

targets.testErr = function(make) {
    targets.testErr.reject(new Error('foo'));
}

targets.testErrStr = function(make) {
    targets.testErrStr.reject('FAILURE!!!');
}


targets.testObj = function(make) {
    targets.testObj.resolve({foo: 1, bar: 2});
}

targets.testObjStr = function(make) {
    targets.testObjStr.resolve('SUCCESS!!!');
}

//  ---
//  export
//  ---

module.exports = targets;

}());
```

### Application Execution



### Application Testing

<a name="test" href="#"></a>
### `tibet test`



### Application Packaging

<a name="rollup" href="#"></a>
### `tibet rollup`


### Application Deployment


<a name="release" href="#"></a>
### `tibet release`


<a name="deploy" href="#"></a>
### `tibet deploy`



### Integrating Grunt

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


```
module.exports = function(grunt) {

    //  Capture package information and expand it fully for use.
    var Package = require('tibet/etc/cli/tibet-package');
    var package = new Package({linting: true});

    package.expandPackage();

    grunt.initConfig({

        pkg: grunt.file.readJSON('package.json'),

        eslint: {
            target: package.listPackageAssets()
        },

    grunt.loadNpmTasks('grunt-eslint');

    grunt.registerTask('linty', ['eslint']);
};
```

### Integrating Gulp



```
/**
 * Sample gulpfile.js
 *
 * TIBET's cli will fall back to Gulp if you add 'gulp' and the gulp task
 * modules appropriate to your tasks to package.json and npm install them.
 */

var gulp = require('gulp');

// Canonical default task.
gulp.task('default', function() {
  console.log('TIBET gulp fallback active.');
});

// 'tibet gulp' runs this :)
gulp.task('gulp', ['default']);
```




