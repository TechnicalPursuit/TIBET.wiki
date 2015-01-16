First, thank you for your decision to spend a bit of time trying TIBET!

We know there are innumerable choices in the market for web development tools so
we're grateful you're taking a little time to explore TIBET at ground level.

If you choose to use TIBET for your project that's awesome. If not, we'd ask you
to spend a tiny bit of time and <a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20think%20TIBET%20needs%20...%0A%0A%0AThanks!%0A%0A">tell us what we could do to improve it</a>
so you might be able to use it on a future project.

##### TIBET Is A Framework, Not A Library

Before we dig in you should know that TIBET is a different kind of JavaScript
framework. In fact, TIBET is a true framework in that TIBET code calls you, not
the other way around as you may expect if you've used most JavaScript libraries.

Like Rails, TIBET offers a convention-over-configuration approach to building
web front ends. These conventions help structure your work, help keep code
organized, and assist TIBET's tools in providing more intelligent assistance.

Designed specifically for large-scale Enterprise and Government-class web
application development, TIBET is more like Smalltalk than Scheme, bringing
advanced OO support and immersive development tooling to JavaScript.


##### A Little Context Goes A Long Way

You're welcome to skip right to coding your way through this guide but to get
the most out of your time we highly recommend reading through our whitepapers.
These documents provide invaluable context for the content that follows.

- [The Origins Of TIBET](www.technicalpursuit.com/docs/TheOriginsOfTIBET.pdf) -
  The technical and organizational challenges that have driven TIBET's design
over the years. Not all problems are technical.

- [The Axes Of TIBET](www.technicalpursuit.com/docs/TheAxesOfTIBET.pdf) -
A discussion of architecture and authoring model and their impact on how web
applications, include TIBET, are evolving.

- [The Zen Of TIBET](www.technicalpursuit.com/docs/TheZenOfTIBET.pdf) -
TIBET's design priorities and philosophy. If you're a developer and you're only
going to read one whitepaper make it this one.

With all that introductory stuff out of the way let's get started.

# First Steps

### Installation

You can install TIBET via either `npm` or `git` depending on your needs.

If you're installing via `npm` it's simple:
<pre>
    npm install -g tibet
</pre>

If you're installing via `git` see the instructions in <a target="_blank"
href="http://github.com/TechnicalPursuit/TIBET#installation">the TIBET
README</a>.

Once you have TIBET installed the `tibet` command gives you access to a wide
range of tools to help streamline your development workflow. We'll look at
perhaps the most important of those commands next.

### Getting Help

You can get help on the `tibet` command and its options via `tibet help`:

<pre>
    $ tibet help

    Usage: tibet <command> <options>

    The tibet command can invoke TIBET built-ins, custom commands,
    tibet makefile.js targets, grunt targets, or gulp targets based
    on your project configuration and your specific customizations.

    <command> built-ins include:

        cache clone config context echo freeze help init lint
        make package quickstart reflect rollup start test thaw
        tsh version

    Project <commands> include:

        sample

    makefile.js targets include:

        build checkup clean rollup

    <options> always include:

        --help         display command help text
        --usage        display command usage summary
        --color        colorize the log output [true]
        --verbose      work with verbose output [false]
        --debug        turn on debugging output [false]
        --stack        display stack with error [false]

    Configure default parameters via 'tibet config'.

    tibet@v5.0.0-dev.7 /Users/ss/.nvm/v0.10.28/bin/tibet
</pre>
<br/>
The `tibet help` command lists usage information as well as all the built-in
commands, custom commands, and `tibet make` targets it can find. This list will
vary from project to project depending on that project's specific command addons
and makefile.js targets. In this case we're viewing the default list.


### Quickstart

The `tibet quickstart` command outputs version-specific instructions on how
to clone, initialize, and start your first TIBET application.

<pre>
    $ tibet quickstart

    Welcome to TIBET! This quickstart content is intended to get you up and running
    with a minimum of overhead so we'll be working with a limited set of commands
    and using their default options. Once you're done, check out the development wiki
    at https://github.com/TechnicalPursuit/TIBET/wiki to dive deeper into TIBET.

    CREATE A NEW PROJECT

    The 'tibet clone' command is your first step in creating a TIBET project.

    Before using clone navigate to a directory to hold your new project content
    and select a name for your new project. The name will be used as a directory
    name so it should be a valid directory name on your platform.

    Type 'tibet clone {appname}', replacing {appname} with your project name:

        $ tibet clone test
        TIBET dna 'default' cloned to test as app 'test'.

    INITIALIZE THE PROJECT

    With your new project in place you need to initialize it to install any code
    dependencies specific to the template you cloned (we used the default here).
    Navigate to your project and then type 'tibet init' to initialize it:

        $ cd test
        $ tibet init
        Initializing new default project...
        installing project dependencies via `npm install`.
        Project initialized successfully.

    START THE DEMO SERVER

    The 'default' template used by clone includes a simple Node.js-based HTTP
    server we call the TIBET Development Server or TDS. By default the TDS will
    use port 1407 so assuming that port isn't busy on your system you can start
    the server using 'tibet start' without any parameters:

        $ tibet start
        Starting server at http://0.0.0.0:1407/index.html

    Congratulations! Your new TIBET project is running. Open the web address
    for your project in an HTML5 browser and you should see text directing you
    on how to take the next step in your TIBET journey.

    For more info visit http://github.com/TechnicalPursuit/TIBET/wiki.
</pre>
<br/>

We're going to follow those steps next to get our first project started.

##### tibet clone

The `tibet clone` command creates a new TIBET project by cloning a template
directory, what we call 'dna', into a target directory. Normally you provide a
directory name as the target and this becomes your new project's name.

Before issuing the `tibet clone` command you should move to a location where the
creation of your new project directory will take place. In the example below
we're moving to a tmp directory under our current user's home directory:

<pre>
    $ cd ~/tmp
</pre>
<br/>
Create your new project:

<pre>
    $ tibet clone hello
    TIBET dna 'default' cloned to hello as app 'hello'.
</pre>
<br/>
In this example TIBET has cloned the dna template named 'default' and created a
new 'hello' directory containing the files for our 'hello' project.

##### tibet init

The next step is to initialize our new project. The `tibet init` command ensures
that all dependencies in the project's package.json file are loaded and ready.

NOTE: if you installed TIBET via `git` you MUST use `tibet init --link`.

<pre>
    $ cd hello
    $ tibet init
    Initializing new default project...
    installing project dependencies via 'npm install'.
    Project initialized successfully.
</pre>
<br/>
If all goes well you'll see output saying your project has successfully
initialized. With our project initialized we're almost there...

##### tibet start

The 'default' dna we cloned includes code for running the TIBET Development
Server or TDS. The TDS is a Node.js Express-based server used for simple
projects and to provide server-side tooling support for TIBET's Sherpa IDE.

TIBET does NOT require you to run the TDS. You can run TIBET with any
HTTP-accessible server, or directly from the file system if you desire. We
provide the TDS for convenience and as a starting point for creating
Node.js applications.

To start the server use `tibet start`
<pre>
    $ tibet start
    Starting server at http://0.0.0.0:1407/index.html
</pre>
<br/>
By default the TDS uses port 1407 so you should see a message that the server
has started on that port.

##### http://127.0.0.1:1407

The final step in our project startup is to open our project's index.html file
from a supported browser (TIBET supports most modern HTML5 browsers).

Enter the url http://127.0.0.1:1407 in a supported browser and hit return. You
should see TIBET begin its startup sequence and, if all goes well, you'll be
rewarded with the following output in your browser:

<img src="./images/hello_startup.png"/>
<br/>
Congratulations! You're running your first TIBET application. TIBET's equivalent
of "hello world" as it were. In the sections which follow we'll walk through how
to customize your new application by authoring your first TIBET code.

# Authoring Basics


# More...

The <a href="https://github.com/TechnicalPursuit/TIBET/wiki"
target="_blank">TIBET Wiki</a> provides extensive tutorials, screencasts,
whitepapers, and other conceptual and design documentation for TIBET.

API documentation is generated from within TIBET itself via `tibet reflect` at
the command line and via `:reflect` from within the TIBET shell/Sherpa.

For information on TIBET-related services see <a href="http://www.technicalpursuit.com" target="_blank">www.technicalpursuit.com</a>.


