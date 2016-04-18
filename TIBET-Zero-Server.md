TIBET is at its heart a client-side framework, so much so it can run without a
server of any kind, launching directly from the file system, Electron, or a
sandboxed environment where server-side code development either isn't required
or is perhaps unsupported.

We've built TIBET by launching it from the file system rather than a web server,
in part to ensure we never became dependent on services or features that would
be unavailable should the network fail. That approach also makes TIBET "zero
server" capable.

TIBET comes with three prebuilt project DNA templates supporting a zero-server
approach to project or demo development: `electron`, `ghpages`, and `noserver`.


### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Avoid server overhead and complexity for sales demos and other offline apps.
- Build cross-platform desktop and web applications with a single framework.
- Leverage a large-scale framework built to run offline but fully HTTP-capable.
- Use interactive development tools for faster desktop app development.
- Fully supported as part of the overall TIBET ecosystem.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [Zero-Server Cookbook](#cookbook)

##### [Getting Started](#starting)
- [Creating An `electron` Project](#cloneelectron)
- [Creating A `ghpages` Project](#cloneghpages)
- [Creating A `noserver` Project](#clonenoserver)

##### [Development](#dev)
- [Running Your Electron App](#startelectron)
- [Running A `ghpages` or `noserver` App](#startzero)
- [Developing Your Zero-Server Application](#developing)
- [Testing Your Zero-Server App](#test)

##### [File-based Security](#security)

##### [Summary](#summ)

---

<a name="tl" href="#"></a>
## tl;dr

TIBET applications are fully capable of running offline full time. In support of
this functionality TIBET's `clone` command provides 3 'zero server' options for
your project DNA: `electron`, `ghpages`, and `noserver`.

Electron DNA lets you build desktop apps on top of the <a target="_blank"
href="http://electron.atom.io/">Electron platform</a>, a powerful combination of
Node.js and Chrome supporting Windows, Mac, and Linux.

Our `ghpages` (<a target="_blank" href="https://pages.github.com/">GitHub
Pages</a>) DNA lets you build lightweight applications or demos that can deploy
to and run from GitHub (an example of a sandboxed environment).

The `noserver` DNA is a browser-only DNA that lets you run a local desktop
application provided you adhere to the security restrictions of your particular
browser.

---
<img alt="TIBET+Electron" src="./images/electron_overview.png"/>
---
<div width="100%" align="center">TIBET+Electron Example</div><br/>

The sample above shows a TIBET application running in the Electron environment.

---

<a name="cookbook" href="#"></a>
## Zero-Server Cookbook

<a name="starting" href="#"></a>
#### Getting Started

<a name="cloneelectron" href="#"></a>
##### Creating An `electron` Project

TIBET+Electron projects are built using TIBET's standard `tibet clone`/`tibet
init` approach. Simply add `--dna electron` to get an Electron project:

```bash
$ tibet clone {{appname}} --dna electron
$ cd {{appname}}
$ tibet init
```

<a name="cloneghpages" href="#"></a>
##### Creating A `ghpages` Project

The first step in creating a GitHub Pages project is to create the remote
project on GitHub as described on the <a href="https://pages.github.com"
target="_blank">GitHub Pages</a> site.

Once you've created your pages project, clone the repository to a local
development directory and push the initial index page to kickstart the remote
service.

Next, follow these steps to add TIBET to your GitHub Pages project:


```bash
# Remove the initial index.html to make way for the TIBET index.html
rm index.html

# Clone the template to create a new project, specifying the 'ghpages' dna
tibet clone . --name {{appname}} --dna ghpages

# Initialize the project for TIBET
tibet init

# 'freeze' a copy of TIBET into your project, ready for pushing into GitHub
# pages
tibet freeze

# Verify that your app works locally off of the file system before pushing it to
# GitHub Pages
tibet start         # or open the index.html file in a file-capable browser.

# Commit and push TIBET and your app into GitHub pages
git commit -am "Initial TIBET baseline"
git push origin master
```

If `tibet start` produces a security error see the <a href="security">File-based
Security</a> section.

Note that, as stated on the GitHub Pages web site, you may have to wait a few
minutes after the first time you push to a new GitHub Pages site for your site
to be accessible. This is due to how GitHub Pages works and is not
TIBET related.

<a name="clonenoserver" href="#"></a>
##### Creating A `noserver` Project

'No Server' projects are built using TIBET's `tibet clone`/`tibet
init` approach. Simply add `--dna noserver` to get a browser-only project:

```bash
$ tibet clone {{appname}} --dna noserver
$ cd {{appname}}
$ tibet init
```

<a name="dev" href="#"></a>
#### Development

<a name="startelectron" href="#"></a>
##### Running An Electron App

How you launch your project depends on your Electron installation method and
platform. If you installed the `electron-prebuilt` package you should be able to
use:

```bash
$ cd {{appname}}
$ tibet start
Found electron.js. Launching Electron.
```

<img alt="TIBET+Electron" src="./images/electron_overview.png"/>
---
<div width="100%" align="center">Electron Overview</div><br/>

<a name="startzero" href="#"></a>
##### Running A `ghpages` or `noserver` App

To run the development copy of a `ghpages` or `noserver `application you need to
use a browser which can support loading from the file system. At the time of
this writing this includes Chrome and Firefox. Safari and IE will not load from
the file system.

We recommend creating an alias or shortcut to make starting applications
easier.

For example, to run Chrome in a file-load supporting fashion on the Mac
platform you might use an alias such as:

```bash
chrome='/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --disable-web-security --allow-file-access-from-files'
```

You can then start your application by launching Chrome via your alias and
opening the `index.html` file for your project.

<img alt="TIBET Zero Server" src="./images/ghpages_launch.png"/>
---
<div width="100%" align="center">file:// Launch</div><br/>

For a broader discussion see the <a href="#security">File-based Security</a>
section.

<a name="developing" href="#"></a>
##### Developing Your Zero-Server Application

Developing for a zero-server TIBET application is roughly identical to working
with an HTTP application thanks to a number of unique TIBET features.

The TIBET Loader loads your applications regardless of whether you're loading
from the file system, an HTTP server, or CouchDB for that matter.

TIBET's "virtual URI" approach means that file paths are automatically adjusted.
For example, referring to a JSON data file as `~app_dat/employee.json` works
identically for HTTP and `file://` launches, no code changes are needed.

All of TIBET's functionality is available to you, including all of TIBET's
interactive development tools, the TIBET command line, etc.

<a name="test" href="#"></a>
##### Testing Your Zero-Server App

Like any TIBET project, your TIBET zero-server project is testable right out of
the box using the `tibet test` command:

```bash
$ tibet test
# Loading TIBET via PhantomJS 2.0.0 at April 18, 2016 at 09:49:03 MDT
# TIBET loaded in 3291 ms. Starting execution.
# TIBET starting test run
# 1 suite(s) found.
1..3
#
# tibet test APP --suite='APP suite'
ok - Has a namespace.
ok - Has an application type.
ok - Has an app tag.
# pass: 3 total, 3 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
#
# PASS: 3 total, 3 pass, 0 fail, 0 error, 0 skip, 0 todo, 0 only.
# Finished in 3375 ms w/TSH exec time of 84 ms.
```

<a name="security" href="#"></a>
## File-based Security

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

- Execute Chrome with the `--allow-file-access-from-files` flag.

NOTE that these options may change from version to version. You should confirm
the requirements specific to the browser(s) you are targeting.

<a name="summ" href="#"></a>
## Summary

TIBET applications are fully capable of running offline full time. In support of
this functionality TIBET's `clone` command provides 3 'zero server' options for
your project DNA: `electron`, `ghpages`, and `noserver`.

Electron DNA lets you build desktop apps on top of the <a target="_blank"
href="http://electron.atom.io/">Electron platform</a>, a powerful combination of
Node.js and Chrome supporting Windows, Mac, and Linux.

Our `ghpages` (<a target="_blank" href="https://pages.github.com/">GitHub
Pages</a>) DNA lets you build lightweight applications or demos that can deploy
to and run from GitHub (an example of a sandboxed environment).

The `noserver` DNA is a browser-only DNA that lets you run a local desktop
application provided you adhere to the security restrictions of your particular
browser.

