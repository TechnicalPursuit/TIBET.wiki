One of the long-standing problems in the IT industry is developing
cross-platform applications that run on Windows, Macs, and Linux/Unix platforms.

While we'd be the first to agree that web technologies were not initially
designed as an application platform, porting apps from historical platforms such
as PowerBuilder, Delphi, Visual Basic, etc. to the web is a direct response to
the cross-platform problem.

The <a target="_blank" href="http://electron.atom.io/">Electron platform</a>, a
combination of Node.js and the Chrome browser, is an emerging platform that
makes building cross-platform desktop applications possible using web
technology, one leveraged by popular desktop apps like <a target="_blank"
href="https://slack.com">Slack</a>.

TIBET, a framework with a sizeable library and powerful <a target="_blank"
href="TIBET-OO">Object-Oriented foundation</a>, a framework built entirely
offline, is the perfect framework for leveraging Electron.

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Build cross-platform desktop and web applications with a single framework.
- Leverage a large-scale framework built to run offline but fully HTTP-capable.
- Use interactive development tools for faster desktop app development.
- Fully supported as part of the overall TIBET ecosystem.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [TIBET+Electron Cookbook](#cookbook)

##### [Getting Started](#starting)
- [Installing Electron](#install)
- [Creating A TIBET+Electron Project](#clone)

##### [Development](#dev)
- [Running Your Electron App](#start)
- [Developing For The `main` Process](#main)
- [Developing For The `renderer` Process](#renderer)
- [Testing Your Electron App](#test)

##### [Summary](#summ)

---

<a name="tl" href="#"></a>
## tl;dr

TIBET lets you build cross-platform desktop applications via the Electron
platform. You can create a new Electron project via `tibet clone {{appname}} --dna electron`.

All of TIBET's functionality is available within your Electron applications,
including TIBET's interactive development tools and the `tibet` command line.

---
<img alt="TIBET+Electron" src="./images/electron_overview.png"/>
---
<div width="100%" align="center">Electron Overview</div><br/>

With it's powerful OO infrastructure and extensive class library TIBET may well
be the perfect framework for building large-scale applications on Electron.

---

<a name="cookbook" href="#"></a>
## TIBET+Electron Cookbook

<a name="starting" href="#"></a>
#### Getting Started

<a name="install" href="#"></a>
##### Installing Electron

To run a TIBET+Electron project you'll need to install Electron. Complete
installation instructions can be found at <a target="_blank"
href="https://github.com/electron/electron">the Electron GitHub repo</a>. The
short version is:

```
# Install the `electron` command globally in your $PATH
npm install electron-prebuilt -g
```

With this step concluded you should be able to confirm installation via:

```bash
$ electron --version
v0.34.1
```

<a name="clone" href="#"></a>
##### Creating A TIBET+Electron Project

TIBET+Electron projects are built using TIBET's standard `tibet clone`/`tibet
init` approach. Simply add `--dna electron` to get an Electron project:

```bash
$ tibet clone {{appname}} --dna electron
$ cd {{appname}}
$ tibet init
```

<a name="dev" href="#"></a>
#### Development

<a name="start" href="#"></a>
##### Running Your Electron App

How you launch your project depends on your Electron installation method and
platform. If you installed the `electron-prebuilt` package you should be able to
use:

```bash
$ cd {{appname}}
$ tibet start
Found electron.js. Launching Electron.
```

<a name="main" href="#"></a>
##### Developing For The `main` Process

Describing how to build additional functionality in the 'main process' (aka the
"server") is best left to the <a target="_blank"
href="http://electron.atom.io/docs">Electron Documentation</a>. TIBET+Electron
projects use an `electron.js` file which loads the TIBET framework just as it
loads for any "no server" project:

```js
var app,
    BrowserWindow,
    window;

app = require('app'); // Module to control application life.
BrowserWindow = require('browser-window'); // Module to create native browser window.

// Report crashes to our server.
require('crash-reporter').start();

// Keep a global reference of the window object, if you don't, the window will
// be closed automatically when the JavaScript object is GCed.
window = null;

// Quit when all windows are closed.
app.on('window-all-closed', function() {
    // On OS X it is common for applications and their menu bar
    // to stay active until the user quits explicitly with Cmd + Q
    //  TODO:   make this a preference.
    //if (process.platform !== 'darwin') {
        app.quit();
    //}
});

// This method will be called when Electron has finished
// initialization and is ready to create browser windows.
app.on('ready', function() {
    // Create the browser window.
    //window = new BrowserWindow({width: 1024, height: 768, show: false});
    window = new BrowserWindow({
        width: 1024,
        height: 768,
        show: true //,
        //'node-integration': false
    });

    window.webContents.on('did-finish-load', function() {
        //window.webContents.executeJavaScript("alert('Hello There!');");
    });

    // and load the index.html of the app.
    //  TODO:   read command line args for boot profile etc.
    window.loadUrl('file://' + __dirname + '/index.html');

    //  TODO: configurable
    // Open the devtools.
    //window.openDevTools();

    // Emitted when the window is closed.
    window.on('closed', function() {
        // Dereference the window object, usually you would store windows
        // in an array if your app supports multi windows, this is the time
        // when you should delete the corresponding element.
        window = null;
    });
});
```

<a name="renderer" href="#"></a>
##### Developing For The `renderer` Process

Developing for the `renderer` process is identical to developing for Chrome.
All of TIBET's functionality is available to you, including all of
TIBET's interactive development tools, the TIBET command line, etc. See the
documentation for those components for details.

<a name="test" href="#"></a>
##### Testing Your Electron App

Like any TIBET project, your TIBET+Electron project is testable right out of the
box using the `tibet test` command:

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

<a name="summ" href="#"></a>
## Summary

TIBET+Electron is a perfect platform for building cross-platform desktop
applications.

Electron provides a cross-platform foundation based on Node.js and
Chrome while TIBET provides a framework perfectly suited to building
large-scale desktop applications.

All of TIBET's tools, from the IDE to the CLI are available to you when you
build with Electron, it's just Node.js and Chrome after all.


