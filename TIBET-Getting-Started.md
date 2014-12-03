# Welcome!!

Thank you for your decision to spend a bit of time with TIBET!

TIBET is a different animal from most of the JavaScript technologies out
there in terms of scope, architecture and authoring model. We encourage you to
check out the following 2 white papers. They explain TIBET at a 30,000 ft.
level.

[The Origins Of TIBET](www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf)
explains how TIBET came about and, more importantly, the problems that TIBET is
trying to solve.

[The Zen Of TIBET](www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) explains how
TIBET solves the problems that it was intended for.

We **highly** recommend that you read these white papers (yes, even if you're
not a manager - maybe especially if you're not a manager) as you will understand
much more why TIBET is built the way it is and why the design choices were made
the way they were.

# No Server Necessary!

It is **absolutely critical** to note that while this guide will show you how to
get started by using some NodeJS commands to clone a project and get
bootstrapped, the core TIBET library itself requires **no server**. In fact, the
vast majority of the functionality in TIBET was written while developing from
the file system (i.e.  `'file://'` URLs) with nary an HTTP server in sight. We
did this to achieve two specific goals:

1. This acted as a forcing function to keep us from relying on any specific
server functionality. Everything written in TIBET can run in the client. You use
the server technology that you're most comfortable with or have already made an
investment in.

2. TIBET is already 'offline ready'. There is no concept of "but then it needs
to talk to the server to do X and so", because there is no TIBET server
requirement.

# Getting Started

## Installation

Having said that, TIBET does use a few small NodeJS commands to assist with
creating a new project and starting a initial HTTP server (NodeJS running the
'Express' library) to get up and running quickly.

To get started with TIBET is very easy.

There are two ways to install TIBET:

1. Via `npm install`
2. Installing from the core TIBET GitHub repository for 'bleeding edge'
releases.


### Installing via `npm`

##### 1. Make sure you are running NodeJS 0.10.15 or higher. The latest releases can be found [here](http://nodejs.org)

##### 2. Install tibet as a \*\*global\*\* npm package from https://npmjs.org:

```
npm install -g tibet
```

Yes, TIBET installs 'globally' into your system. The reason for this is twofold:

- TIBET has a command line component. Installing globally allows you access the
command line from everywhere.
- TIBET has a library component. By installing TIBET globally and `npm link`ing
to it, you can share a single copy for development. For production purposes,
the TIBET CLI provides a command to 'freeze' a copy of the library into your
application before deployment.


### Installing via GitHub

##### 1.  Clone the repo into a directory named 'tibet5'

```
$ git clone https://github.com/TechnicalPursuit/TIBET.git tibet5
```

##### 2. `cd` into 'tibet5'
```
cd tibet5
```

##### 3. You will already be on the master branch - stay there

##### 4. npm link this into your global npm install
```
npm link .
```

## !!!Important facts to know about TIBET!!!

While it is tempting to just jump right in and fire up a quick test project, it
is highly recommended to take the 2 minutes required to read this section. TIBET
handles some things quite differently than many JavaScript frameworks. It really
is best to know these things before you proceed.

##### 1. There is no 'tibet.js' (repeat after me: "there is no tibet.js, there is no tibet.js").
For newcomers to TIBET, this is one of the most important facts to know. Early
testers of TIBET have gone in search of the ever-elusive `tibet.js` file -
we'll save you the trouble: there isn't one.

Oh yes, there is a file that gets loaded into the `index.html` page when you
first start (obviously). It is the initialization code that configures the
environment and then launches the TIBET 'booter'... which then begins the whole
boot process. And, for bundled applications, there are 1 (or more, depending on
how you configure your app), 'bundled packages' that contain TIBET. But these
are only a part of the story.

Why? Well, that leads to point #2:

##### 2. TIBET is a framework, not a library.

While the word 'framework' has, like many terms in the IT world, become
corrupted with use, we like the traditional definition of the term:

**A framework is software that calls your application software when it is ready to do something on your behalf, whereas a library is software that you call to perform an action on your behalf.**

TIBET is a framework - it already has quite a bit of pre-built code to manage
most of the 'grunge' work of building an offline-ready, client-side Web
application. It provides APIs that you implement in objects that you provide.
Those objects will be called upon by TIBET when required to 'get stuff done'.

## Creating your first project

Ok, so now that we've talked about TIBET and architecture (and, hopefully you've
read the PDFs linked above which talk about the *why* of TIBET architecture,
etc.), let's do a quick first project.

As a first project, let's clone the default TIBET template project and use it to
build a very simple TIBET application:

##### 1. `cd` into the directory where you want your project directory to reside. For this example, we've selected the `/tmp` directory:

```
cd /tmp
```

##### 2. Clone the default TIBET application template into a project with the name of the project:

```
tibet clone mytest
```

It is *not* necessary to install any npm packages or do any `npm link` ing to
the TIBET libraries from your application directory. The `tibet init` command
will handle all of that for you :-).

##### 3. `cd` into your project directory

```
cd mytest
```

##### 4. Initialize your TIBET project.

This is necessary to link TIBET into your project directory because, during
development, your project code has to know where to find TIBET. It also
installs a few `npm` modules that the TIBET Development Server (a small,
Node-based, convenience server provided for developers) uses.

Depending on how you installed TIBET (see above), you will use one of two
different forms of the `tibet init` command here:

If you installed TIBET via `npm`, you will simply use:

```
tibet init
```

If you installed TIBET via the GitHub repository, you will use a form that will
take care of linking TIBET in for you:

```
tibet init --link
```

##### 5. Start the TIBET Development Server (TDS)

For our simple test project here, we will be using the TDS. This is because it
provides several facilities which helps TIBET development. We'll see these
later.

```
tibet start
```

##### 6. Open your app in the browser.

```
open http://localhost:1407/index.html
```

You'll see TIBET run through a standard boot 'full debug mode' load sequence,
after which you'll see an introductory message rendered by your application's
root tag. From that point forward you develop by creating, connecting and
configuring tags.

## Modifying your project

!!! TODO: Content about using TIBET to build custom tags and eventually a whole app !!!
