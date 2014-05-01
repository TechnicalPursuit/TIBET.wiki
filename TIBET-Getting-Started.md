# Welcome!!

Thank you for your decision to spend a bit of time with TIBET!

TIBET is a different animal from most of the JavaScript technologies out
there in terms of scope, architecture and authoring model. We encourage you to
check out the following 2 white papers. They explain TIBET at a 30,000 ft. level.

[The Origins Of TIBET](www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf) explains
how TIBET came about and, more importantly, the problems that TIBET is trying to
solve.

[The Zen Of TIBET](www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) explains how
TIBET solves the problems that it was intended for.

We **highly** recommend that you read these white papers (yes, even if you're
not a manager - maybe especially if you're not a manager) as you will understand
much more why TIBET is built the way it is and why the design choices were made
the way they were.

# No Server Necessary!

It is **absolutely critical** to note that while this guide will show you how to get
started by using some NodeJS commands to clone a project and get bootstrapped,
the core TIBET library itself requires **no server**. In fact, the vast majority of
the functionality in TIBET was written while developing from the file system (i.e.
`'file:///'` URLs) with nary an HTTP server in sight. We did this to achieve two
specific goals:

1. This acted as a forcing function to keep us from relying on any specific server 
functionality. Everything written in TIBET can run in the client. You use the server
 technology that you're most comfortable with.

2. TIBET is already 'offline ready'. There is no concept of "but then it needs
to talk to the server to do X and so", because there is no TIBET server
requirement.

# Getting Started

## Installation

Having said that, TIBET does use a few small NodeJS commands to assist with
creating a new project and starting a initial HTTP server (NodeJS running the
'Connect' library) to get up and running quickly.

To get started with TIBET is very easy.

***

[[THESE INSTRUCTIONS ARE FOR INSTALLING THE FINAL 5.0 PACKAGE FROM THE REPO. SEE
BELOW FOR TEMPORARY INSTRUCTIONS FOR INSTALLING A MIXED 3.0 AND 5.0 ENVIRONMENT.]]

##### 1. Make sure you are running NodeJS 0.10.15 or higher. The latest releases can be found [here](http://nodejs.org)

##### 2. Install tibet as a \*\*global\*\* npm package from https://npmjs.org:

```
npm install -g tibet
```

>IMPORTANT:

>Yes, TIBET installs 'globally' into your system. The reason for this is twofold:

>1. TIBET has a command line component. Installing globally allows you access the command line from
>everywhere.
>2. TIBET has a library component. By installing TIBET globally and `npm link`ing
>  to it, you can share a single copy for development. For production purposes,
>  the TIBET CLI provides a command to 'freeze' a copy of the library into your
>  application before deployment.
>
>3. There is no third step.

[[END FINAL 5.0 PACKAGE INSTRUCTIONS]]

***

[[TEMPORARY INSTRUCTIONS FOR INSTALLING A MIXED 3.0 AND 5.0 ENVIRONMENT]]

Thanks for putting up with this little extra shuffle until we get the final 5.0
package ready!

##### 1. Check out the TIBET 3.0 repo and link it:

```
# Clone the repo into a directory named 'tibet3'
git clone https://github.com/TechnicalPursuit/TIBET3.git tibet3
# `cd` into 'tibet3'
cd tibet3
# Check out the develop branch!!!
git checkout develop
# npm link this into your global npm install
npm link .
```

##### 2. Check out the TIBET 5.0 repo and link it:

```
# Clone the repo into a directory named 'tibet5'
git clone https://github.com/TechnicalPursuit/TIBET.git tibet5
# `cd` into 'tibet5'
cd tibet5
# Check out the develop branch!!!
git checkout develop
# npm link this into your global npm install
npm link .
```

[[END TEMPORARY INSTRUCTIONS]]

***

## Creating your first project

As a first project, let's clone the default TIBET template project and use it to
build a very simple TIBET application:

##### 1. `cd` into the directory where you want your project directory to reside. For this example, we've selected the `/tmp` directory:

```
cd /tmp
```

##### 2. Clone the default TIBET application template into a project with the name of the project:

```
# General form of: tibet clone {appname}
tibet clone mytest
```

It is *not* necessary to install any npm packages or do any `npm link` ing to the
TIBET libraries from your application directory. The `tibet start` command will
handle all of that for you :-).

##### 3. `cd` into your project directory

```
cd mytest
```

##### 4. Start the bootstrap NodeJS server.

```
tibet start
```

If any of the TIBET libraries need to be linked into your project, the `tibet
start` command will do that now.

##### 5. Open your app in the browser.

```
open http://localhost:1407/index.html
```

You'll see TIBET run through a standard boot sequence, after which you'll see 'Hello World!' rendered by your application's root tag. From that point forward you develop by creating, connecting and configuring tags.

## Modifying your project

!!! TODO: Content about using TIBET to build custom tags and eventually a whole app !!!