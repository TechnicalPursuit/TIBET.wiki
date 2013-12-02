The TIBET Console....

!!! TODO !!! Add standard "Goal Summary"

!!! TODO !!! Rework the content from the old guide and move it "above
the line"

!!! TODO !!! Properly quote embedded command text to set it off visually.


###########

Old console guide content below here 


### The TIBET™ Console in Perspective

As you may have read in other TIBET documentation, our first web project was
extremely ambitious. It was 1997 and the project involved porting roughly 100
order-entry screens covering 11 separate product lines from Delphi to the web.
By the time we were done with that project we’d learned a lot about what to do,
what not to do, and what tools were needed if you were going to work inside a
browser for any length of time. One obvious requirement was a “JavaScript
evaluator”.

If you’ve worked with Mozilla browsers you’re probably familiar with the
Mozilla JavaScript Console. Until we developed the TDC this was about the only
option we had for evaluating JavaScript:

```
TODO: Figure 0-1 Mozilla's "JavaScript Console"
```

Unfortunately, IE has no corollary tool and the Mozilla JavaScript Console is
severely limited. Other than running extremely simple JavaScript expressions
it’s essentially bankrupt of features.

We continually found ourselves wishing we had something that would let us
target different windows or frames with expressions; that would let us create
aliases or snippets so we could reduce typing; that would let us have a history
list; and much more. In essence, we missed the features we were used to from
years of development on NeXTs and other UNIX platforms. We wanted a “Web
Shell”.

The TIBET Developer Console and the TIBET shells are the result of that desire.

With features modeled on the Unix TCSH shell -- but expanded to offer a fully
Object-Oriented shell environment -- the TIBET Shell (TSH) offers you a new way
of interacting with the browser. 

Via the TDC you can log in to access your favorite user profile and begin
interacting with your application while it runs; altering everything from the
DOM, to CSS, to the logic in your event handlers and controller types. You can
then save some or all of these changes directly to disk where they are picked
up the next time you start your application. You can also use your favorite
editor to make the changes and then “source them in” without having to reload
your entire application.

Built using an MVC architecture, the TDC provides the View and Controller while
the shells provide a Model. This separation means you can use the shells
without the TDC, giving you one more way in which to develop your applications
– literally scripting the web by leveraging TIBET and the TSH.


# TDC Overview

If you’ve worked through the TIBET Installation Guide you’re probably familiar
with the TIBET Introduction page found at ${TIBET\_HOME}/index.html. Open this
page in your favorite browser and then click the link for TIBET Developer
Console (TDC) to start the TDC:

```
TODO: Figure 1-1 TIBET Introduction Page
```

As the TDC launches it will display progress to you in whichever mode you’ve
set as your preference. Once the console is ready you should see a display
similar to the following:

```
TODO: Figure 1-2 TIBET Developer Console (TDC)
```

As mentioned in the Introduction the TDC and shells are actually separate
components in an MVC design. The “view” and “controller” logic of the TDC are
designed to mirror the look and feel of a command line terminal, adjusted to
make that terminal more productive for a TIBET developer.

At the top is a menu bar containing several items from “File” to “Help”
(actually there are two in this display; the TDC’s menu is just below the
browser’s menu). Just below the TDC menu bar is a toolbar containing icons for
controlling some of the console’s common flags via the mouse.

At the bottom of the console is a status bar which displays a variety of
information including your evaluation context, the last command’s $RESULT
object (more on this in a moment), the clock and eval() times of the last
command, object creation counts for the last execution, $STATUS, etc.

### Objects In / Object Out

One of the most valuable aspects of the TDC interface is the $RESULT display,
which helps you see what kind of object you’ve been returned in response to
your command input.

Notice we said “object”, not “string”. While it’s certainly true that some of
the objects returned from commands are strings it’s important to remember that
such strings are String instances. That means they’re capable of being messaged
and manipulated like any other object.

TIBET’s shells are object shells, using objects as their input and output data
types.

When you evaluate 1+2 in the TDC the result isn’t the string “3”, it’s the
Number instance 3. That Number can be messaged or manipulated using any method
Number objects respond to. When constructing pipes or other command sequences
in the shell it’s important to keep this in mind. 

With that understanding it might be more clear how the $RESULT display is
critical to using the TDC effectively – it tells you what kind of object you’re
dealing with so you can message it effectively.

### Hypertext Output

A second important aspect of the TDC which might not be immediately apparent –
particularly if you’re used to text-based consoles -- is that the TDC is a
hypertext console, not a text console. This has powerful implications for what
might be returned in response to your command input.

When you evaluate 1+2 you see “3” and, although the previous discussion tells
you that’s a Number rather than a String, it doesn’t do much to show off
hypertext as a result format.

When you use the :flags command however, you’re offered content that not only
lets you see the current flag settings, it lets you set them via HTML controls.
That’s a big jump from having static text returned via a normal shell – it
means TDC output is effectively application content.

In essence, the TDC is a “hypertext object shell for the web” -- an AJAX
application whose command results can be anything from a collection of objects
to fully interactive “mini-applications”; all capable of altering state,
accessing web services, or doing anything else you’d care to script from a
browser.

Sort of shifts the argument about command-line vs. GUI. Then again, with TIBET
we’ve always thought it was silly to argue about “or” when you could have
“and”.

### Menu Operation

One final aspect of the TDC that may be a shift from what you expect is that
the menus you see often simply invoke shell commands. In this regard the TDC is
a working example of an application whose functionality is defined as much by
“TIBET shell scripts” as by JavaScript or XML constructs.

As a nice side effect of this design, when you use the TDC’s menus you’ll see
each shell command echo in the console, teaching you what shell commands you’d
use to support various operations.

### Logging In

When the TDC starts it has to connect to a shell to have a valid “model” to
work with. By default the TDC starts up with a TSH instance which handles the
majority of your requests. Before handling your requests however, the shell
makes a request of its own so it can determine what profile information to make
use of. The TDC responds to this “user input request” by showing a username
prompt followed by a dynamic password prompt which reflects the username you
enter:

```
username: demo [Shift-Return]
demo password: **** (demo) [Shift-Return]
```

If you’ve entered demo/demo successfully here and pressed Shift and Return
simultaneously after each entry you should now see a message about being logged
in, followed with the TSH prompt:

```
tsh» 
```

By default the TSH simply compares the values you enter for username and
password and logs you in if the values are the same. While not secure, this is
sufficient to be sure of the profile to load. If there was a problem logging in
you can restart the login sequence by issuing the :login command:

```
tsh» :login [Shift-Return]
```

NOTE: Commands in this document use a “:” (colon) prefix. A colon prefix tells
the shell to use the default command namespace. For example, the :login command
here is really the tsh:login command, but we can leave off the leading “tsh”
when running in that shell. For more on this subject see the discussion on the
colon prefix in a later section.

# The Input Cell

The TDC provides you with an “input cell” to enter command text. So far we’ve
treated the input cell as a single-line text field. It’s actually a dynamic
control capable of multi-line input.

### Entering Multi-line Commands

The TDC’s input cell is flexible and will grow to fit your command input as you
type. Just use the [Return] key as you would in a standard text editor and the
TDC will adjust to fit. For example:

```
TODO: Figure 1-3 Multi-line Input
```

Within the input cell you can also use the [Tab] key to indent text so it’s
easier for you to see what you’re working with. When you’re ready to evaluate
the cell contents just press [Shift-Return]:

```
TODO: Figure 1-4 Multi-line Evaluation
```

We’ve already mentioned using [Shift-Return] as a way of causing command
evaluation to occur. Since the TDC is providing the controller logic in our MVC
design let’s look at a few more of the command key sequences it supports.

### Key Sequences

The TDC uses a number of keyboard sequences to support common operations. Most
TDC keyboard mappings make use of the Shift key to avoid overlap with the Ctrl
and/or Alt mappings found in the common browsers. This approach means the
standard navigation keys such as Home, End, etc., will work within the input
cell as you’d expect, as will the various arrow keys. It’s important to keep in
mind that the console handles these key mappings, not the shells. The shells
are unaware of the UI, responding only to requests to run scripts by creating
responses and signaling their completion.

```
Shift-Return    Sends the current input cell text to the current responder for
                processing. This can be altered if a command makes a
                UserInputRequest, thereby gaining control over subsequent
                input. See Shift-Esc for more info. 

Shift-Delete    Clears the current input cell text. (Similar to Ctrl-U in UNIX
                environments).

Shift-Esc       Cancels the current command or request controlling input
                handling. When a command wants input it can make a
                UserInputRequest to gain control over subsequent Shift-Return
                input. Until the command completes or Shift-Esc is executed all
                input is passed to the command rather than the current responder.

Shift-Up        Shifts the current responder’s history list index down by one
                (decrements it) and returns the history list entry at that index. 

Shift-Down      Shifts the current responder’s history list index up by one
                (increments it) and returns the history list entry at that index. 

Shift-Right     Shifts the responder index down by one (decrements it) and
                makes the responder at that index the current responder. 

Shift-Left      Shifts the responder index up by one (increments it) and makes
                the responder at that index the current responder.
```

<center>Table 1-1 (common key sequences)</center>

We’ll cover the last two items listed here a little later; in the meantime
let’s take a closer look at the sequences you’ll use consistently in the
various shells. 

### Evaluating Command Input

As you’ve seen, [Shift-Return] “Sends the current input cell text to the
current responder for processing”. That’s a fancy way of saying your input gets
processed by the current shell (with a few caveats that don’t apply at this
point). How that processing really occurs is covered in detail in the sections
on the shells themselves but for the moment you can think of it as a JavaScript
eval().

### Clearing the Input Cell

The [Shift-Delete] sequence lets you clear a long line of input with a simple
command sequence, much like the Ctrl-U sequence in a UNIX command line
environment. This can be very helpful when you’ve mistakenly opened the input
cell on a function or other object you realize isn’t what you wanted to edit. A
quick [Shift-Delete] will clear the input cell so you’re ready to go again.

### Cancelling an Input Request

[Shift-Escape] is a little different, but useful when dealing with the shell’s
interactive prompting. 

When a shell needs input from the user (that’s you) it makes a
UserInputRequest, literally signaling via TIBET’s event system that it needs
data from the user to continue. The TDC, as a UserIOService, observes these
requests and displays the request’s prompt string. You can think of this
sequence as TIBET’s signaling equivalent of the JavaScript “prompt” or
“confirm” functions.

While processing a modal request of this form the console “stops listening” to
your commands until you’ve responded via [Shift-Return]. Of course sometimes
the response you want to give is “Cancel”. That’s where [Shift-Escape] comes
in. [Shift-Escape] cancels the current input request, returning control to the
shell so you can resume your tasks.

### Accessing Command History

[Shift-Up] and [Shift-Down] mirror the Up/Down arrow key sequences most command
environments support for moving through your command history. Since the input
cell is multi-line and the arrow keys need to move you within the text itself
we require the Shift key to trigger history traversal. Each entry is placed in
the input cell so you can edit it as needed, then use [Shift-Return] to (re)run
it.

We’ll talk about history in a lot more detail in a later section.

### Responders

As mentioned earlier the TDC lets you interact with multiple shells, what we
call “responders”, from the same command line. This feature is supported by the
TDC as part of the functionality of the controller since in essence what this
lets you do is dynamically switch the underlying model.

Responder functionality is accessed via an @ prefix which is processed by the
console, not the shell:

```
@[?|anIndex|shellID]

anIndex Number    A numerical responder index
shellID String    A shell ID such as ‘YAK’ or ‘TSH’
```

To display the current responder identifier use the zero argument form:

```
@
```

To display the available responders use the single argument form with a ?:

```
@?
```

To select a specific responder use the one argument form with an ID string:

```
@TSH
```

NOTE: Each new shell instance is registered with a unique ID. This ID not only
allows you to access a responder from the console, it lets you target a shell
when using the shell() function. For more on the shell() function see the next
section.

To select the first responder use the one argument form with an index:

```
@0
```

At this point we’ve covered the major elements of the TDC UI including the
input cell, status bar, and menu mechanism. We’ve also looked at the
controller-supported event handling such as keyboard hooks and how the TDC lets
you switch shells as you need to access different functionality.

That pretty much wraps up TDC-specific functionality. What remains is the
functionality offered by the individual shells you choose to interact with.
We’ll look at those next.

# Shell Overview

The previous section introduced you to the TDC console, the component providing
the View and Controller logic that defines much of the TDC’s user interface. In
this section we’re going to spend some time introducing you to the “Models”,
the shells which respond to your input and provide the TDC with its content. In
particular we’ll introduce you to the TPShell, TSH, TDB, and YAK™ shells.

These shells are your primary interface to TIBET and your applications. In this
section we’ll discuss the common features of these shells, what variables
control their operation, how they interpret your command inputs, and how you
can configure them to get the most out of the console environment.

As we alluded to earlier, to support command-style interaction TIBET provides a
TPShell supertype along with specific subtypes for processing different forms
of command input. The TIBET Shell (TSH) and TIBET Debugging Shell (TDB) handle
interactive web development tasks and are modeled on the TCSH from UNIX. The
YAK™ shell, on the other hand, isn’t a command shell per se; it’s a “chat
shell” supporting interactive chat (IM) based on the XMPP (Jabber) protocol.
You can create custom shells simply by creating new subtypes of the TPShell
type supplied with TIBET.

### TPShell

The TPShell is the parent of all current TIBET shell types. This shell provides
command processing infrastructure along with several pre-built commands to
support useful features such as aliasing, history tracking, and context
management. Login, logout, and environment variable management are also handled
by this shell type.

##### TPShell specific commands include:

```
about     returns the shell's announcement and introduction data 
alias     returns or updates shell command aliases
bugs      accesses the current bug tracking system 
cd        alters the shell's path list and updates the current path index 
clear     clears the display, a shell list (history etc.), or a TIBET log 
context   returns or updates the current command evaluation or “target” context 
demos     returns a list of available demos 
docs      returns a list available documentation
help      returns a list of available help topics, or help on a single topic 
history   returns the history list, or a specific history entry 
login     logs in as a specific user 
logout    logs out of the current shell, saving profile data and changes
ls        lists the contents of the current path or a specified path 
ns        returns or updates the command namespace
paths     returns the current path list 
popd      pops a path off the path list 
printenv  returns the shell environment data 
pushd     pushes a new path on the current path list 
quit      logs out of the current shell without saving any profile changes 
resize    resizes the console for proper fit to the enclosing window
save      saves an object to a target path, usually profile data
set       returns or updates the value for a shell variable 
snippet   returns or updates the snippet list 
```

As you can see, the features of the TPShell type revolve around profile
management i.e. managing aliases, history, paths, variables, and snippets –
features all the shells leverage to some extent. Providing you with alternative
forms of help content is another common theme of these commands.

Let’s take a closer look at some of the more useful productivity features
supported by the TPShell.

##### Aliases

Aliases are essentially simple text substitutions where the first word in
command is tested for any replacement text you may have associated with it. So
rather than using :clear I might create an alias of cls to make the :clear
operation feel more like Windows.

##### Contexts

The :context command lets you define the “target” for any text you enter. Since
the TSH and TDB are dealing with an environment in which different windows or
frames can have different JavaScript functionality, “where” a command executes
can alter the results you get. For JS shells the default context is the TIBET
code frame, top.tibet. In the YAK™ shell the context is the target JID.

##### Help

The :help command displays help on any topic/subtopic you give it. This help
text can be loaded from external HTML files located on a MANPATH (again
inspired by UNIX) or from text coded directly into the shells themselves. You
can also use a ? to invoke the :help command.

##### Paths

The :cd, :pushd, :popd, and :ls commands are inspired by UNIX commands of the
same name. Since much of what you do in TIBET is work with URIs these commands
let you manage a default location so you don’t have to enter complete, and
potentially difficult to type, URIs repeatedly.

##### Persistence

The :save command lets you send any string, produced by evaluating a line of
script you enter, to any target URI. Presumably that URI is either a file
reference or a URI which can process a PUT request. WebDAV-enabled servers are
a good example. You can use :save to store changes you’ve made to your CSS,
XHTML, or JavaScript by leveraging TIBET functions for consistent
serialization.

##### Snippets

A :snippet is a special form of history entry. Since command history is
constantly changing it’s not truly persistent. The :snippet command lets you
define command chunks, in a sense “mini-scripts” in a list that’s easily
accessible from the console. Using snippets is a great way to speed up
development. For example, when iterating on a particular element of your
application you can create a set of snippets, then remove them when you
complete that phase of your work. In the interim you get the speed advantage of
being able to customize your command set in a lightweight fashion.

As this discussion has shown, the base TPShell type offers a lot of behavior
each shell can leverage. Now let’s take a quick look at the TSH, which adds
development-specific commands to this baseline.

### The TIBET Shell (TSH)

The TSH is the standard TIBET development shell. This shell adds a number of
commands and processing options which are specific to developing JavaScript or
TIBET applications. Everything from loading source code to processing XSLT
transforms is handled by the TSH command set.

The TSH draws a lot of inspiration from the TCSH (the “T C-Shell”) from UNIX,
meaning many of the commands, variables, and processing operations will be
familiar to you if you’ve ever worked with the TCSH or CSH shells. For those of
you who aren’t familiar with those environments we hope you’ll appreciate some
of the power of the features they inspired in the TSH.

For example, when you want a command to “fork” so it runs via setTimeout or
setInterval you add a trailing & or && to the command line. You can then use
the :jobs command to list jobs and :kill to stop a job from running. Unlike
many other toolkits, or JavaScript itself, TIBET tracks asynchronous operations
that are currently running and lets you manage them via the TSH.

Constructs based on UNIX pipes are also available so you can perform input and
output redirection to move data between URI endpoints. When coupled with
TIBET’s XPointer support this means you can target any UI element with any
subset of data you can access via a URI, or vice versa.

The TSH pipe constructs also let you transform data from one form to another as
it passed through the pipe. XSLT chaining is a common example of this. Since
TIBET’s shells operate on objects you get the benefit of being able to use
messaging and polymorphism to assist you in transforming data.

Because the focus is on web development tasks, the TSH has built-in support for
recognizing URIs and markup as representing first-class objects.

When you enter input that starts with < and ends with > the TSH will
automatically treat it as markup and will process it accordingly. The result of
this processing step is then returned to you for use in the next stage of
processing, or for display if that’s your goal.

Likewise, when you enter a URI in any form TIBET recognizes, TIBET will
automatically create an instance of the TPURI type so it can be used in object
form.

By combining these constructs with the TSH command set you get a truly powerful
web shell that can potentially revolutionize how you think about browser-based
application development.

##### TSH commands include:

```
base          defines the current xml:base for URI expansion
change        creates a new entry in the current change set 
colors        displays a table of the web-safe color chart with hex keys
counts        displays a table of object creation counts for TIBET
display       produces a visual representation of an object
edit          displays an object editor for a specific object 
entities      displays a table of the HTML entities and their character 
flags         displays a table of TIBET control flags 
globals       displays available global variables, functions, or types 
halo          configures the TIBET Halo on a target document 
implementers  lists types which implement a particular method name
import        imports a file, type, or a TIBET source module target 
inspect       displays an object inspector for a specific object 
instrument    instruments a window with basic TIBET interaction hooks 
interests     displays all registered XML Event interests (observations) 
jobs          displays a table of active timeouts and alarms 
kill          kills a specific job in the job list (an alarm or timeout)
line          displays a line, or range of lines from a file 
lint          runs a quality control check for common JavaScript coding errors 
load          loads a URI, reading in either XML or text content 
log           displays one of the various TIBET activity logs 
reflect       displays dynamically generated documentation on an object 
source        imports the file of source code which loaded a type or method 
sync          synchronizes a target file relative to a source file 
test          displays or executes available TIBET unit tests 
tidy          runs the W3C's tidy service against a URI 
validate      runs the W3C's validation service against a URI 
xpath         displays visual results of running an XPath on a file or node 
xslt          transforms a file or node using an XSLT file or node 
```

The next section goes into detail on the TSH so we’ll defer discussing these in
detail until then.

### The Debug Shell (TDB)

The TDB Shell is our debugging shell. Eventually we envision integrating the
TDB command line with the JavaScript debugger native to Mozilla -- much like
Venkman does. Until then, and for browsers without JS-accessible debugger
hooks, we offer a small subset of commands which emulate certain debugging
processes such as setting breakpoints, watchpoints, etc. This functionality is
based on TIBET’s ability to generate function wrappers in a variety of forms.
These wrappers let you encapsulate an existing function so you can access its
parameters, log its performance, track call counts, etc.

##### TDB commands include:

```
break     creates a debugger launch wrapper on a function 
profile   creates a profiling wrapper on a function 
stats     displays statistics from a specified (profiled) function 
trace     creates a tracing wrapper on a function 
unwatch   stops observing and reporting change notifications
unwrap    removes a tracing or profiling wrapper on a function 
watch     starts observing and reporting change notifications
```

These commands are in addition to those in the TSH, but are separated
specifically since their functionality would be replaced by a native debugger
interface, should that become available.

The TDB is actually a subtype of the TSH type, meaning it has all the
capabilities of the TSH, with a debugging command set added on. This allows you
to operate within the context of the TDB full time without sacrificing any of
the TSH’s features if using the debugging commands appeals to you.

### The YAK™ Shell (YAK)

The YAK Shell is an interactive shell for instant messaging via the XMPP
(Jabber) protocol. The YAK shell exercises TIBET's XMPP types to support
zero-applet, zero-plugin chat in the browser. 

Unlike the other TIBET shells the XMPP shell doesn't actually 'evaluate' most
input; it sends it along to the currently targeted JID (Jabber ID) as the text
of your chat message. The YAK™ shell is also interesting in that it makes
extensive use of asynchronous event processing to manage inbound messages. The
YAK™ shell is provided primarily as a demonstration and developer community
tool.

YAK commands include:

```
available     makes the current JID available with a status of Online 
away          sets the current JID’s status to away with the message provided 
debug         sets or displays the current debugging status (for xml logging) 
js            executes a string of JavaScript or TIBET source code 
roster        displays the current JIDs roster with subscription information 
secure        enables encryption to and from a particular JID 
send          sends a message from the current JID to a target JID 
status        displays the current status for all known JIDs 
subscribe     sends a subscription request to a particular JID 
to            sets the current IM target to a JID, or messages a JID once 
unavailable   makes the current JID unavailable with a status of 'away' 
unsecure      disables encryption to and from a particular JID 
unsubscribe   sends an unsubscription request to a particular JID 
```

Of particular interest is the :js command, which allows you to be in the YAK
Shell yet interact with the external JS/TIBET environment, perhaps to run a
quick command in the TSH or TDB shell.

##### Summary

Each of the concrete shell types (TSH, TDB, and YAK) is covered in detail in a
later section so we’ve just tried to summarize them here to give you an overall
picture of what’s available. To complete that process we need to look at
features they all inherit from the TPShell. We’ll start with shell variables.

### Shell Variables

Shell variables come in two types: built-in and custom. Built-in variables work
like parameters, controlling how the shells operate. Custom variables are
define by you as a way of controlling your scripts or providing other
functionality. The key to leveraging variables is the :set command.

##### The :set Command

Using :set you can view or update the values for one or more shell variables. 

NOTE:  shell variables are not the same as the environment variables defined by
the boot system. 

The syntax of the :set command is simple:

###### Command Syntax:

```
[tsh]:set [variable] [value]
```

As you can see, :set takes two optional parameters, a variable name and a
variable value. If you leave off these parameters :set will display the list of
variables whose values are not defaulted.

###### Command parameters:

```
variable  String  The name of the variable you want set or clear.
value   String  The value to assign, or empty to  clear the variable.
```
 
TIBET's use of variables is different than that of the TCSH on which it was
modeled. In TCSH you can refer to the variable WIDTH as $WIDTH or ${WIDTH} but
TIBET only supports the latter syntax to retain compatibility with JavaScript
variable naming conventions. In JavaScript (and therefore in TIBET) the
variable $WIDTH and the variable WIDTH would be two different variables since a
leading $ is a legal part of a variable name in JavaScript and hence in TIBET.

When setting a variable you don’t need to use the $ or {‘s, just use the
variable name. When referring to a variable in a shell expression you should
use the ${VARNAME} syntax so the shell knows you want to substitute the
variable’s value at that location.

To list all variable definitions use the zero argument form:

```
tsh» :set [Shift-Return]
```

To set a variable value use the two argument form:

```
tsh» :set HOME http://www.technicalpursuit.com [Shift-Return]
```

To clear a variable value use the one argument form:

```
tsh» :set HOME [Shift-Return]
```

Table 3-1 on the following pages lists the shell variables, their default
values, and their effects on console and shell operation. Variables of interest
are shown in bold text.

### TDC / TSH Control Variables

```
BUFFER_LENGTH         The number of output cells to retain before trimming the
                      console cell count. Default is 100.

CHANGES               True if the console should attempt to log input as change
                      set entries. Default is false. 

CHANGE_SET_PREFIX     The filename prefix to use for change set files. Defaults
                      to the current appname with timestamp. 

COMMAND_NS            The current command namespace. Used for “:” (colon)
                      commands.

COMPUTE_COSTS         True if computation of milliseconds, object creations,
                      and other stats should occur. Default is false.

  
DEMOINDEX             The URI of the TPI demonstrations index page, shown when
                      the :demo command is run.

DEMOPATH              The default path(s) used when searching for locally
                      installed demos.

DISCARD               True if change set content should be discarded when
                      exiting the shell. Default is false. 
  
DOCINDEX              The URI of the TPI documentation index page, shown when
                      the :docs command is run.

DOCPATH               The default path(s) used when searching for locally
                      installed documentation.
  
ECHO                  True if command input should be echoed back to the
                      console as part of the output process. Default is true.

EXPAND_NODES          True if node output should be shown in expanded form
                      rather than [Object HTMLDocument] format. Default is true.

FORK_DELAY            A millisecond count of how long background tasks using
                      the & suffix will wait before triggering. Default is 3000
                      milliseconds.

HISTDUP               'prev' if sequential duplicates should be removed. 'all'
                      if the entire list should be uniqued. Default is 'prev'

HISTLIT               True if history entries should be stored in their literal
                      form instead of their expanded form. Default is true. 

HISTSIZE              Maximum size of the history list. Default is 100. 
  
HOME                  The path used when the :cd command is executed without a
                      parameter.

INLINE                True if the output from requests should be placed in an
                      inline IFRAME by default. Default is true.

INLINE_SCROLLABLE     True if the inline IFRAMEs are allowed to contain
                      scrollbars. Default is false.

LOG_HALO_FOCUS        False will turn this feature off, otherwise $HALO
                      settings will be logged.

MANPATH               The default path(s) used to search for help files within
                      the :help command.

PATHDUP               'prev' if sequential duplicates should be removed. 'all'
                      if the entire list should be uniqued. Default is 'prev'

PATHSIZE              Maximum size of the list of path entries. Default is 100. 

RAISE                 True will cause eval exceptions to raise() in addition to
                      normal logging. Default is false.

RENDER                True if the output from requests should be rendered as
                      markup by default. Default is true.

$REQUEST              The last request object, containing information on the
                      last shell request.

$RESULT ($_)          The result of the last command execution. You can use
                      this to store references to the last command results if
                      you forget to assign them.

SAVEALIAS             True if alias data should be saved on logout. Default is
                      true. 

SAVEDIRS              True if path data should be saved on logout. Default is
                      true. 

SAVEHIST              True if history data should be saved on logout. Default
                      is true. 

SAVESNIPS             True if snippet data should be saved on logout. Default
                      is true. 

SAVEVARS              True if shell variable data should be saved on logout.
                      Default is true. 

$STATUS               The status code from the last execution. Usually SUCCESS
                      or FAILURE.

TARGET                The current target, either a shell such as the TSH or a
                      JID in the case of the XMPP shell.

TREE_NODES            True if node display should attempt to render in
                      expandable tree format. Default is false.

USER                  The current user ID as defined when you logged in.
  
WIDTH                 The width in characters of the console. Text output will
                      attempt to split at this width. Default is 80.
```

<center>Table 3-1 (console and shell variables)</center>

### Command Prefixes

The shells and console controller use a number of prefixes to assist with
proper command processing. In particular, @, \*, #, and : are used to tell the
controller or shell there is something special about the input cell's content.
Prefix processing happens early in the command handling sequence so
understanding how to leverage prefixes is an important element of getting the
most out of the TDC. 

##### @ (commat) -- Responder content

The TDC allows you to manage multiple shells via what is known as the
"responder list". This list is an ordered list of shells which have been
created within the context of the current console. In other words, you can
create a TSH shell, a YAK shell, and other shell instances within the console
and then switch between them via responder commands prefixed with an @ symbol.
(Future versions may also support tabbed access to multiple shells). 

The @ symbol is actually handled by the console controller rather than any
particular shell. The controller captures this prefix so it is never seen by an
underlying shell. Rather, the controller uses the information provided to set
the current responder to a particular shell instance.

The @ prefix works much like a history prefix in that it can refer to a
specific responder, a specific index, or a relative index into the responder
list. @TSH will set the current responder to the shell whose ID is 'TSH', @0
will set the responder to the one at index 0 in the responder list, and @+1
will increment the responder index by 1. The Shift-Right and Shift-Left keys
also shift responder indexes.

You can view the responder list by using @? (commat-quest). 

##### \* (ast) -- Non-rewritable content

The TSH and other shells perform what we call 'command rewriting' where
aliases, history events, command substitutions, etc. are expanded into the
command text before it is passed along for evaluation. In certain circumstances
this is "a bad thing", like when you're editing method text which contains
characters the shell would otherwise alter during command rewriting.

To tell the shell that it should not perform any command rewriting you can use
the \* prefix. You'll notice that the console does this automatically when you
use the :edit command for a method.

##### `# (num) -- History reference

The TSH provides complete support for history event specification. Using the #
prefix (or using # anywhere in a command line for that matter) will tell the
shell to replace the #N:W reference with the content of that history event. You
can escape this with a leading \ (backslash) to protect it.

As with the Unix CSH/TCSH a history event can include a word specifier
signified by a leading colon directly after the #N event reference. For
example, #23:2 is a reference to word 2 of event 23 where word numbering starts
with 0. 

NOTE: History expansion ignores #’s not followed by a number, presuming they’re
URI fragments.

You can view the entire history list using #? (num-quest)

##### : (colon) – NS-qualified action

A leading colon is syntactic sugar for specifying a namespace-qualified command
(Action).

Actions are essentially a way of replacing JavaScript expressions with XML
“macros”. XForms is a W3C standard that uses this approach extensively as a way
of reducing the need for scripting. For example, in XForms you’d use
<xforms:setfocus control=”inputField” /> to replace the equivalent JavaScript
call to document.getObjectById(‘inputField’).focus().

We extended the concept of actions to support what you think of as shell
commands. 

In truth, the commands supported by each shell are action tags – tags you could
just as easily place in your pages. When you write custom tags to condense
common scripts into manageable XML you’re also extending the power of the shell
since you can use any action tag as part of a command line.

To keep action sets organized we made them namespace-qualified tags, then
allowed you to leave off the prefix to default it to the canonical prefix for
the current ${COMMAND\_NS}. To keep parsing faster we still require you to put a
leading colon on actions to tell the shell that what follows is an action
rather than standard JavaScript, hence the appearance that commands start with
a “:” (colon). 

A command’s full name is the canonical prefix for that command’s
namespace followed by the colon and action name. For example, the :help
command is really the tps:help command.

You can view a shell’s action list via :? (colon-quest)

### Command Suffixes

The TSH uses certain command suffixes to control command processing. In
particular, the & and ! suffixes control how command execution will
occur -- either immediately or with some delay. The % symbol tells the
shell to place the input into the command input cell. These features are
often needed when invoking shell commands via the command line or from
an embedded link.

##### & (amp) -- Run via fork(), aka setTimeout/setInterval

Although the major browser JavaScript engines aren't truly threaded you
can achieve some of the behavior of threading by leveraging the
setTimeout and setInterval functions. Unfortunately, managing these
commands can sometimes be a challenge, particularly when you're trying
to run multiple jobs. TIBET allows you to request asynchronous command
execution via the & (amp) suffix. This is similar to the behavior of a
trailing & in a UNIX shell. 

When using the & suffix a new TPAlarm is created and the resulting job
is placed in TIBET's job list. The job will be run after FORK\_DELAY
milliseconds have expired and will repeat after FORK\_REPEAT milliseconds
if you provided two &&’s as the suffix. You can view the job list by
using the jobs command. This is particularly useful for intervals since
you can easily view and manage polling.

##### ! (excl) -- Run now, do not rewrite the input cell

Any time the shell rewrites a command the default behavior is to replace
the input cell content with the rewritten content without executing it.
This allows you to review the altered command text before execution. You
can override this behavior by entering a trailing “!” after the command
text. For example, #23 will cause the input cell to display event 23's
text for editing and evaluation. #23! will run history event 23
immediately.

##### % (percnt) -- Rewrite the input cell with the command text

Not all shell invocations come via the command line. The TDC’s menu
items, in particular, use the shell() command to invoke TIBET shell
scripts in response to a click. Of course, in the TDC it’s sometimes
necessary for shell commands invoked in this fashion to rewrite the
input cell so the user can perform final editing on the command line
before actual execution. You can place a % (percent) sign at the end of
the command text to force this behavior. See the file menu options for
examples.

### Command Rewriting

Like the TCSH on which it was modeled, the TSH includes features such as
alias, history, variable, and command substitution. The TSH also adds
markup and URI rewriting which assist with certain browser-specific
operations. All of these features rely on command rewriting --
processing which occurs before your input is evaluated by the JavaScript
interpreter.

##### Order of operations

Rewriting in the TSH occurs in the following order:

```
prefix processing
suffix processing
history ^ processing
history # processing
alias substitution
variable substitution
command substitution
markup rewriting
URI rewriting 
```

##### Prefix processing

Prefix processing takes care of any leading @, :, \* or other prefix
aliases and updates the command request as needed. If the \* prefix is
found no other processing takes place and the command input is passed
along for evaluation. 

See :help prefixes for more information. 

##### Suffix processing

Suffix processing removes the suffix text from the command and updates
flags on the command request which control execution. This includes the
fork (&) and execute (!) flags which control how soon a command is
evaluated – if at all.

See :help suffixes for more information. 

##### History ^ processing

Like UNIX shells, the syntax ^foo^bar will cause the prior command
line's references to foo to be replaced with bar. In TIBET this syntax
can be expanded using the regular expression flags 'g' or 'i' as in
^foo^bar^gi to make the replacement global and case-insensitive. This is
essentially a form of history processing since it operates on the last
command input text.

See :help history for more information.

##### History \# processing

History events using a # prefix are processed next. These may occur at
any location on the command line and follow the standard rules for UNIX
history events. History events follow the form #N:W where N is a history
event index and W is a word index (where word indexing starts with 0). 

When enclosed in single quotes no substitution is performed. When
enclosed in double quotes substitution proceeds as normal. When the #
isn’t followed by a number, +, or – it is ignored.

See :help history for more information.

##### Alias substititution

The shells support simple command aliasing where the first word of any
input is checked for an alias definition. Alias definitions can be made
recursively so exercise care in their definition. The final result of
alias translation is substituted for the alias within the command line.

See :help alias for more information. 

##### Variable substitution

The various shells support variable definition much like the UNIX
shells. You can use the set command to set a variable, or display
variable values. You can replace content in a command line with the
value of a variable using the syntax ${VARNAME} where VARNAME is the
case-sensitive name of the variable you want to use. Note that unlike
UNIX shells you cannot use the $VARNAME syntax since $ is a valid
character for JavaScript identifiers, you must include the “{“ and “}”.

When enclosed in single quotes no substitution is performed. When
enclosed in double quotes substitution proceeds as normal. 

##### Command substitution

Command substitution is a powerful feature that lets you inject the
results of one command into the text of another. TIBET's syntax for this
operation matches that of UNIX shells, using the 'backtick' or accent
grave character `. This syntax is also used by TIBET's ACP processing
with respect to attribute values as in <mytag
color="`this.get('defaultColor')`" />. 

Don't forget to include external "s when you need to replace a portion
of a string in context. For example, if you want to set a window
location to a file using a relative path you might enter:

```
window.location= "`uri('~/TIBET-INF/help/TPShell/substitutions.html').getLocation()`"; 
```

Note that the preceding command would not work properly without the
enclosing double quotes. As another example, here's how you would use
the shell's ability to expand paths to create a new TPURI for the
alias.html help file:

```
myuri=uri("`this.expandPath('~/TIBET-INF/help/TPShell/alias.html')`")!
```

When enclosed in single quotes no substitution is performed. When
enclosed in double quotes substitution proceeds as normal. 

##### Markup rewriting

The shell recognizes content which starts with < and ends with > as
markup. Markup strings are processed using TIBET’s tag processing
machinery so you can test tag sets via the console. See the
processContent() method on TPURI for more information on content
processing in TIBET.

##### URI rewriting

Whenever you enter something TIBET recognizes as a URI into the system
TIBET will attempt to resolve that URI in a way that’s consistent with
how the browser might resolve it. That’s fine for many situations, but
it doesn’t do much to reduce typing of complex URI strings. To help with
this problem the shells support an xml:base command which defines the
current base URI to use when resolving relative paths. By default this
is set to ensure browser-compatible behavior.

### Pipes

One particularly powerful feature of the TSH hasn’t been covered yet --
its ability to process “pipes” and “redirects” much like a UNIX shell. 

A UNIX pipe is made up of a series of commands that are “chained” such
that each command in the pipe uses the output from the prior command as
its input. A “redirect” lets you specify a source or sink for the pipe,
typically in the form of a file of input data or a file used to capture
the output.

By combining individual commands that “do one thing well” a pipe lets
you create the shell equivalent of using well-factored object methods –
creating powerful functionality through reuse.

Using TSH you might run an XML document through an XSLT chain
and send the result to a DIV in the user interface using the following
command line:

```
source.xml .| first.xsl .| second.xsl .> tibet://window1/#div_id
```

This pipe is perhaps the simplest form since all its segments represent
URIs. Since TIBET allows virtually every object to be addressed via URI
it’s not necessary to have separate syntax for a redirect. You can
read/write files simply by adding their URIs at the proper location in
the pipe.

One thing worthy of note is the last URI in the sample pipe above. The
last URI is a tibet: URI, a URI scheme which provides a way to uniquely
address an element in the browser using a URI. This is difficult or
impossible to do using a traditional file: or http: URI since neither of
those forms support window references. TIBET URIs are discussed in
detail in the TIBET Developer Kit (TDK) Guide. 

TIBET pipes make use of a special variable, $\_, to maintain continuity
between commands. To be “well behaved” a pipe segment must read $\_ as
its input object and write $\_ as its output object. The various shells
also automatically use $\_ as a synonym for $RESULT, ensuring commands
have a default data source to read from when no other input is provided.
This means a sequence of normal shell command entries which don’t define
an input object works just like a pipe.

### Command History

Next to pipes, command history may be the shell feature you come to
appreciate most since it’s a feature that can provide you with a lot
more development speed if you leverage it effectively. Command history
is also interesting in that it’s the only shell feature that has
specific keyboard mappings in the TDC’s controller logic (Shift-Up and
Shift-Down access history list entries).

You can look at your current history list using the :history command or
\#? as in:

```
tsh» :history [Shift-Return]
```

```
TODO: Figure 1-5 History List (Empty)
```

When your history is empty you’ll see a display to that effect. When you
have history entries your display will show those entries in a panel,
allowing you to access them quickly via the mouse:

```
TODO: Figure 1-6 History List
```

Each command in the history list is numbered. In the display above we
see command [0] was 1+2, while command [1] was our :history command.
Depending on the output format you’ve chosen you may also see links
allowing you to re-execute a command, edit a command, make a command
into a snippet, add a command to the current change set (we’ll discuss
this later), or delete it.

What you’ll find if you work with the TDC for any period of time is that
you’ll cycle through small sets of commands repeatedly. By bringing up
the history display you can quickly re-run a sequence of commands simply
by clicking their associated links. If you have a command you use all
the time you can click the “S”nippet link to make it a snippet,
protecting it against aging off your history list.

# TDC Walkthrough

Before we dive into the shells more deeply we’re going to work through a
series of examples that focus on basic aspects of the development
process and how you accomplish them in the TDC. One thing you should be
aware of is that the TDC isn’t TIBET-specific; you can use it with any
project.

We built the TDK to support a specific type of web-based application
(Client/SOA) and that profile doesn’t match all web-based projects. At
the same time, the typical web development cycle and its requirement for
inspecting and manipulating your HTML, CSS, and JavaScript to create
applications doesn’t change just because you’re not using the TDK. What
we’ve found is that the TDC can help you with the web development
process regardless of which underlying platform you’re using.

There are two general approaches to using the TDC with your apps:
“external” and “embedded”. 

In “external” mode you’ll start the console by launching it as an
independent TIBET application. You then open one or more windows to load
your target application code or web site. The external console approach
allows you to keep the console’s code independent from your application
and also allows you to use the console with web content that you don’t
control or that isn’t TIBET-based.

In “embedded” mode you include the TDC’s configuration data in your
application’s tibet.xml file (see the TIBET Boot System Guide for more
info). In the embedded model the console isn’t displayed until you
activate it, typically in response to pressing a command key mapped to
the tibet.tshkey boot property (Escape by default). This can be a useful
way to work when building applications where you may want to optionally
open the console for debugging.

In this walkthrough we’ll be using “external” mode, running the console
independently of any specific TIBET application. You can start the TDC
in this fashion directly from the TIBET Introduction page.

### HTML/CSS Manipulation

To help demonstrate how the TDC might be useful for standard web
development we’ll start with a very simple example focused on inspection
and manipulation of HTML and CSS in a running page.

To keep things moving along we’ve created a simple page containing the
basic HTML elements and placed it in the console’s demo directory
(~/TIBET-INF/demo/html\_elements.html). This page forms the basis of our
simple exploration of the console’s features so to start our work we
want to get it displayed in a window accessible to the TDC. 

In the examples which follow we’ll be using some snippets of TIBET
syntax particular to aiding the development process. Don’t worry if
these don’t seem familiar to you, the focus here is on getting used to
using the command line as a way of gaining control over your
application, not on learning TIBET syntax -- that’s a subject for
another document ;).

### Step 1 – Create a Window

Our first step in working with an external console is to create a new
window we can use to work on our “application”. We do that by creating
an instance of TIBET’s TPWindow type:

```
tsh» win=TPWindow.create(); [Shift-Return]
```

This will return a TPWindow instance, placing it in the variable “win”
for later reference. It will also automatically name our window with a
unique identifier  for easy identification (window\_1 for the first
window, window\_2 for the second, and so on). We now have a “canvas” to
work with.

### Step 2 – Load a Page

The next step in our process is to load a file (application page) into
our working canvas. We do that with the setLocation() method of
TPWindow, a variant of the window.location=”url” call:

```
tsh» win.setLocation(‘~/TIBET-INF/demo/html_elements.html’); [Shift-Return]
```

Notice that we’re using a URI format prefixed with ~/TIBET-INF here.
This format is one of the nicer features of TIBET, allowing you to refer
to files regardless of whether you launched from the file system or the
web. Notice that we didn’t say file:// or http:// here. The leading ~
without any additional text refers to the current application’s “home”,
in this case the TDC’s home.

NOTE: TIBET URIs are discussed in detail in the TIBET Developer Kit
(TDK) Guide and they’re used extensively in TIBET development and
console interactions since they avoid a lot of headaches about file
locations. We’ll be using ~/TIBET-INF/demo as a prefix in this guide a
lot since it points to the TIBET-INF/demo directory under the TDC’s
home, where all the TDC demonstration pages reside.

If you’ve done these steps successfully your console should now have
output similar to Figure 2-1:

```
TODO: Figure 2-1 (open/set window content)
```

You should also have a window displaying the basic HTML elements with
the element IDs as labels:

```
TODO: Figure 2-2 (html_elements.html)
```

### Step 3 – Select an Element

Now that we’ve got a page loaded we want to interact with it. There are
a lot of things we might do, but in the simplest case we want to
interact with an element in the DOM via JavaScript.

If you know the IDs of the various elements on the page (in our demo
page the IDs are the labels), you can get a handle to them using either
standard JavaScript syntax or the TIBET equivalent:

```
tsh» textfield=win.getDocument().getElementById('textfield'); [Shift-Return]
```

OR to work from native JavaScript first get the “native window” and then
use standard JS:

```
tsh» nativeWin = win.getNativeWindow(); [Shift-Return]
tsh» textfield = nativeWin.document.getElementById(‘textfield’); [Shift-Return]
```

Presuming you used the first syntax, working via the TIBET “wrapper”
objects, your console should now contain output reflecting both your
command input and the text field element you’ve acquired:

```
TODO: Figure 2-3 (getElementById)
```

The display format for the text field element itself may vary based on
how your console is configured. The output shown here reflects what
you’ll see if the console’s EXPAND\_NODES variable is set to true, and
the TREE\_NODES variable is set to false. You can alter these using the :set
command:

```
tsh» :set TREE_NODES true [Shift-Return]
tsh» textfield [Shift-Return]
```

Here’s the output:

```
TODO: Figure 2-4 (TREE_NODES output)
```

With only one node to display it’s not particularly impressive, but if
you select a larger-scale object you’ll see the benefit of this display
mode. Below we’ve acquired the \<body\> element by accessing the native
document’s body property via win.getNativeDocument().body:

```
TODO: Figure 2-5 (document.body TREE_NODES)
```

As you can see, the TDC can help you visualize both your HTML and XML
content more effectively. 

NOTE that the TREE\_NODES setting requires EXPAND\_NODES to be true or
you’ll continue to see simple text output. If EXPAND\_NODES is false, or
you get an Array or other collection back (i.e. a nodelist) you may
still see output that is simple text. This is where the status bar can
come in handy. By looking at the type of object returned you’ll quickly
get used to working with command results. 

If you forget to store your command results in a variable you can use
the shell’s $RESULT variable (updated with each execution) to get a
handle to it for storage into a more persistent variable:

```
tsh» myVar = $RESULT; [Shift-Return]
```

### Step 4 – Inspect an Element

Once you have a handle to an element you can inspect or manipulate it as
you like. The :inspect command provides an easy way to get a property
sheet for an element.

The display from the :inspect command may vary depending on the output
formatter you use in your command line. In the display below it consists
of a table containing keys and collapsible “cells” which allow you to
view the values for the element’s properties. In the following Figure
we’ve returned to our textfield element and used :inspect to view its
attributes:

```
tsh» :inspect textfield [Shift-Return]
```

```
TODO: Figure 2-6 (:inspect output)
```
The screen here shows the basic inspector output, with the Expand All
and Collapse All links to the top right. Clicking Expand All will open
all the cells, letting you view the values for all attributes.

Here’s a short selection of fields from expanded mode, this time looking
at the ‘select’ element:

```
TODO: Figure 2-7 (:inspect w/expanded cells)
```

You can enter new values directly in the property cells to alter their
value and the changes take effect immediately, updating the object (and
possibly the user interface) automatically.

### Step 5- Manipulate an Element

Once you’ve got an element handle you can interact with it just as you
would from standard JavaScript. For example, we can alter the value of
our text field by using the following command:

```
tsh» textfield.value=”hello world!”; [Shift-Return]
```

You can manipulate any value accessible to the JavaScript environment in
this fashion, so you could alter the style of the textfield using a pair
of commands as in:

```
tsh» textfield.style.color=”white”; [Return]
textfield.style.backgroundColor=”#336699”; [Shift-Return]
```

Note the use of [RETURN] on the first line above. 

As mentioned earlier, the TDC’s input cell is multi-line so you can
enter two commands (or more) in a single command entry:

```
TODO: Figure 2-8 (multiple commands)
```

With our changes the textfield now looks like this:

```
TODO: Figure 2-9 (altered text field)
```

It’s actually a lot of fun once you realize that you can access anything
and everything in your application in this fashion. The TDC is a great
tool for finalizing the layout of your pages by manipulating CSS
properties in your target browser to get things just right.

The nice thing about the TDC is that it’s running along with your
application’s pages so you get true WYSIWYG behavior. You’re not working
by “remote control” in an external editing environment and then
reloading the page to see if you got the changes right, you’re
“Developing where you Deploy” as we like to say, and the difference is
pretty dramatic as you can see.

### Lather, Rinse, Repeat

Let’s say you wanted the field background to be “green” instead, or
you’d like to at least see how it’d look before deciding. You have
several options for redoing your manipulation with minimal typing.

First, using [Shift-Up] will place your command back into the input cell
for editing. Just update the backgroundColor entry to ‘green’ and press
[Shift-Return]. Your text field should now be white text on a green
background.

Second, you can click the command number using the mouse (or enter # and
the command number followed by [Shift-Return]). In the figure below
we’ve done that with command #75:

```
TODO: Figure 2-10 (using command history)
```

As you can imagine, you can repeat this operation quickly and
efficiently until you like the results.

### Selection Revisited

In the previous sequence we used the getElementById() call to get a
handle to our textfield. There’s just one thing -- not all elements have
IDs, and without them it’s hard to get to things.

What do you do when you don’t know the element’s ID, or it doesn’t have
one? The TSH integrates one of the central elements of our graphical UI
builder to help you with this situation.

As you may have read in some of our other documents, we started out as
NeXT developers, did a short stint with Smalltalk, then started working
with the web and JavaScript. As a result, our vision for TIBET has been
influenced heavily by the NeXT/Apple InterfaceBuilder tool and the
“morphic” interface from Smalltalk/Self/Squeak.

If you’re familiar with any of those tools you may have an inkling of
what we’re about to discuss, and if not we hope you’ll be pleased with
where we’re headed, both with our current discussion of TDC features and
with some of the vision we’ll present here for how our graphical IDE
functions.

First, you have to imagine that your browser _is_ an IDE. What would
that be like? Well, you’d be able to just bring up pages, manipulate
them until they were correct, and save the results. As you just saw, the
TDC already lets you do that but in a fairly “manual” way -- by entering
commands. 

If you’re like us you’d say “Cool, but I don’t want to type that much,
can’t I just point at stuff?” 

Yes, you can, thanks to the halo command.

### The halo command

The “halo” is our version of the Self/Squeak morphic context menu. In
morphic you can simply right-click on anything in the UI and manipulate
it. We took that approach with the TDC as the first step in expanding
our development tools into a full-scale graphical toolset. To use this
feature you have to first configure the document you want to operate on
by invoking the :halo command:

```
tsh» :halo win.getNativeDocument(); [Shift-Return]
```

In response to the :halo command you may not see any visible alteration
of the document. But a simple right-click should result in something
other than the typical context menu.

If the halo has been properly activated on your document you should see
a display similar to the following if you right-click over the text
field:

```
TODO: Figure 2-11 (:halo display)
```

What you’re seeing here is a TIBET variation on the morphic context
menu. The element itself is shown slightly shaded by the halo while each
colored dot represents an event trigger.

As you continue to right-click over the text field the halo will
successively walk the DOM tree outward until it reaches the body of the
document. This lets you point at something visible like the text field,
then right click out until you reach a non-visible element such as the
<TR> in which it resides:

```
TODO: Figure 2-12 (:halo DOM traversal)
```

If you look closely at the status bar for the window in Figure 2-12
you’ll see TIBET is updating it with a text version of the element
hierarchy so you can view the elements. Each element is shown with the
element name, a hash (#) and the element’s ID (either the one specified
in markup, a generated ID care of TIBET, or null if no ID is found). 

The nice thing about all this is that the TSH and halo work together so
that each time you focus on an element the shell’s $HALO variable gets
set to that element. If you refer to $HALO in a command you’ll be
talking to that element, so we can alter the <TR> using the following
command:

```
tsh» $HALO.style.backgroundColor=”purple”; [Shift-Return]
```

The current $HALO value is also echoed to the console so you can see it
alter as you select new elements if your value for the shell variable
LOG\_HALO\_FOCUS isn’t set to false:

```
TODO: Figure 2-13 ($HALO logging)
```

As you can imagine, the halo is a great way to get a handle to an
element, even one that’s not directly visible. Just point to a child
element that is visible, and then walk the tree by successively
right-clicking until the status bar shows you that you’re on the element
you want. Once you’ve focused on the element, use the $HALO variable in
the shell to manipulate or inspect it.

To cancel the halo simply left-click in the document. The halo will
disappear and your application will be right where you left it, still
running, but with the halo only a right-click away as long as you don’t
replace the document element of the window. If the document element
itself changes just rerun the :halo command to reestablish it as the
context menu for that document.

### GUI-IDE

The halo is more than just a way to focus on an element. What we want to
do most of the time is manipulate the element graphically – we want a
“GUI Builder” – and the halo is the core of that tool.

To refresh our memory, here’s our text field with the halo active:

```
TODO: Figure 2-14 (texfield :halo)
```

The halo’s UI controls, seen here as colored dots, map to commands. In
combination with the Shift, Alt, and Control keys you use the mouse on
specific “triggers” to copy, move, resize, redistribute,  delete,
palletize, inspect, or edit the $HALO element. A drag-and-drop palette
of objects completes a basic GUI Builder, allowing you to visually
define the layout of your pages.

To take TIBET’s GUI Builder to the next level – the TIBET level  -- the
halo is augmented by “connectors”, graphical elements that let you
define connections (relationships) between elements. As with the halo,
the specific nature of the relationship implied by a connector can be
changed via modifier keys. Some common relationships in TIBET
development are XML Event target/handler relationships and data
dependencies (data bindings). By leveraging connectors you can often
define the behavior of your pages graphically, just as the halo let you
define how those pages look.

### Altering Behavior

In the previous sequences we looked at how you work with the HTML and
CSS aspects of your application. But client-side applications are also
about behavior, in particular the behavior encoded in JavaScript. Since
the various elements of JavaScript are also accessible to the TDC you
can again manipulate them on-the-fly to assist with your development
process.

As a simple example let’s put a standard JavaScript change handler on
our text field. 

Depending on whether you were using TIBET syntax or native syntax your
textfield variable will either display “Object” or “html:input” as its
type in the TDC status bar:

```
tsh» textfield; [Shift-Return]
```

```
TODO: Figure 2-15 (textfield status bar display)
```

If your status bar says “Object” then you’re talking to a native
element. You can confirm this using the TIBET isNode() function which
should return true if you have a native node:

```
tsh» isNode(textfield); [Shift-Return]
```

If you don’t have a native node you can acquire one from its TIBET
wrapper (html:input) by using the getNativeNode() method:

```
tsh» nativeField = textfield.getNativeNode(); [Shift-Return]
```

Once you have a native node you can manipulate its JavaScript properties
just as you normally would in native JavaScript. To set a change handler
you can simply update the onchange property:

```
tsh» textfield.onchange=function(){return alert(‘changed!’)}; [Shift-Return]
```

Now if you alter the content of the textfield you should see an alert.
You can use this approach to manipulate existing handlers as well. Now
let’s update our function. This is the approach you might use when
working with your application code, taking an existing function and
altering it on the fly.

You’ll use the TSH’s :edit command this time. Enter :edit and the name
of the function you want to alter, as in:

```
tsh» :edit textfield.onchange; [Shift-Return]
```

The TDC’s input cell will load with the function source (prefixed with a
\* to keep the TDC from parsing it as command text). You can edit the
function in any fashion you like, then enter [Shift-Return] to save it.
For simple functions like this one you’ll need to add the
textfield.onchange= portion as the target yourself, in other words
you’ll want the input cell to look like this:

```
TODO: Figure 2-16 (textfield.onchange)
```

Now if you change the textfield you’ll see it alter the alert as you’ve
requested.

Let’s do something more interesting, updating the textarea value from
the textfield value. Even in this simple example we’ll start to run into
some of the cross-platform issues that led us to build TIBET, but we’ll
stick with standard JavaScript for now. 

As you may know, IE won’t pass any arguments to a handler, whereas
Mozilla-based browsers will pass the event object. We leverage this
difference to set our target object based on whether we got a parameter.
The remaining line of our handler is cross-platform, at least for the
platforms TIBET currently supports. As we’ll see in later discussions
TIBET provides alternatives to this approach that are more maintainable
and more extensible, but this is how you’d do it using standard
JavaScript:

```
TODO: Figure 2-17 (updating textarea onchange)
```

With this change we’re now updating one field from another. Although
this might not seem like much, the important point is that we’re able to
work with these elements while the page is live.

### Saving Objects

Having made changes to various objects you may want to save their new
state. This applies to virtually anything from the HTML DOM structures
of your pages to the JavaScript event handlers or other functions you’ve
manipulated. To do this you’ll be leveraging the :save command.

NOTE this only works with file-based consoles or consoles connecting to
WebDAV-enabled HTTP servers so for this example we’ll presume you
launched TIBET from the file system.

To initiate the save process, enter :save and press [Shift-Return].
TIBET will prompt you with an object: prompt which defaults to $RESULT
so you can save the last command output easily:

```
tsh» :save [Shift-Return]
```

```
TODO: Figure 2-18 (:save interactive)
```

What you typically want to do in response to this prompt is to provide a
string representation of the object you want to save, to ensure that it
can be written to your target file properly. TIBET provides several
primitives which can give you string representations. Two examples are
stringValueOf() and sourceValueOf() which attempt to produce the best
printable string and source code strings.

For this example enter “sourceValueOf(textfield.onchange)” for the
object, and press [Shift-Return]. NOTE that TIBET is going to evaluate
your input here to produce the actual string:

```
TODO: Figure 2-19 (:save filename prompt)
```

Once it’s ready, TIBET will echo your object specification and prompt
you for a filename as shown above. Enter
“~/TIBET-INF/tmp/textfield\_handler.js” and press [Shift-Return]. As with
all shell commands the :save command can work with TIBET URI syntax to
keep things simpler.

If you’ve been successful in entering the object and file specifications
and saving your changes to disk your console should display output
similar to the following:

```
TODO: Figure 2-20 (:save completion)
```

Examining the file should show you the text of your function, tucked
safely away where you can either include it directly into your
application via a \<tibet\_script\> element in your tibet.xml file or
integrate it with a larger source file using your favorite editor.

### Saving Markup

Let’s repeat that process quickly with the markup of our document. This
time we’ll have to work a little harder to get a proper string
representation since how markup is serialized varies between browser and
document type. XML and HTML documents don’t follow the same rules even
within the same browser so you have to ask “nicely” to get a usable
string representation in these cases.

Start by entering :save and pressing [Shift-Return].

```
tsh» :save [Shift-Return]
```

Now enter
$elementGetOuterContent(win.getNativeDocument().documentElement). This
time we’re using a TIBET primitive that lets you get the outer content
in a cross-browser fashion. The result is a fairly consistent
representation of our current markup from the window. 

Enter a filename such as ~/TIBET-INF/tmp/testfile.html for the filename
and press [Shift-Return]. This time you can check your results by
entering win.setLocation(‘~/TIBET-INF/tmp/testfile.html’) to display
your saved markup in the window for visual inspection.

### Summary

Hopefully this brief walkthrough has helped you understand the basic
operations of the console and how it might help you interact with a
running application. In the next few sections we’ll go deeper into the
various shells so you can take advantage of their features to speed your
development.

# The Web Shell (TSH)

The previous sections introduced the common commands, variables, and
input processing steps used by the TDC and TPShell. In this section
we’ll take things a bit further and dig deeply into the TIBET Shell
(TSH), the primary shell you’ll use in your day-to-day work with TIBET.

As part of our walkthrough of the TSH we’ll also be covering the
commands it inherits from TPShell in detail, giving you a complete
picture of the functionality available via the TSH.

We start off with a look at the concepts and commands that help you set
up your work environment so you can be your most productive.

### Working with Profiles

As mentioned in an earlier section, each of the TIBET shells make use of
a login process which, at the very least, helps them determine which
“user profile” you want to load.

As with all other TIBET configuration files, user profile data is stored
in an XML format making it easier to process. The file name follows a
pattern of .SHELL\_username\_login.xml where SHELL is the shell name (TSH,
TDB, YAK) and username is replaced with your username. For a TSH login
using the username “demo” this means the shell looks for the file
.TSH\_demo\_login.xml in the TIBET-INF directory of the TDC application to
locate your profile data.

You can use the :save command to save some or all of your profile data
at any time but normally this data is saved when you :logout of the
shell (subject to certain variable settings). To avoid saving profile
data you can use the :quit command to exit the shell rather than :logout.

The important thing to keep in mind is that none of the login/logout
processing in the TSH has any security implications – it is used solely
to help you manage user profile data.

##### :login
  logs in as a specific user
##### :logout
  logs out of the current shell, saving profile data and changes
##### :quit
  logs out of the current shell without saving any profile data or changes 
##### :save
  saves profile data (or objects)
##### :set
  profile-specific shell variables

### Controlling Your Environment

##### :set  
  sets or shows the value for a shell variable 
##### :flags  
  displays a table of TIBET control flags 
##### :printenv 
  prints the shell environment data 

### Managing the Display

##### :clear  
  clears the display 
##### :resize 
  resizes the console for proper fit to the enclosing window

### Getting Help

##### :help 
  displays a list of available help topics, or help on a single topic 
##### :docs 
  displays a list available TIBET documentation
##### :demos  
  displays a list of available demos 
##### :bugs
  opens a window on the TPI bug tracking system 

### Reducing Typing

##### :alias  
  displays or manipulates shell command aliases 
##### :history  
  displays the history list, or a specific history entry 
##### :snippet  
  manipulates or displays the snippet list 
##### :halo
  configures the TIBET Halo on a target document 
##### :clear  
  clears a shell list

###  Working with Code

##### :globals  
  displays available global variables, functions, or types 
##### :implementers
    returns a list of objects which implement a particular method
##### :source 
  imports the file of source code which loaded a type or method 
##### :import 
  imports a file, type, or a TIBET source module target 
##### :lint 
  runs a quality control check for common JavaScript coding errors 
##### :test 
  displays or executes available TIBET unit tests 

### Working with “Content”

##### :load 
  loads a URI, reading in either XML or text content 
##### :save 
  saves an object to a target path 
##### :sync 
  synchronizes a target file relative to a source file 

### Compiling Pages

##### :compile  
  TODO

### Expiring Content Caches

##### :expire 
  TODO

### Cleaning Up HTML

##### :tidy
  runs the W3C's tidy service against a URI 

### Validating Content

##### :validate 
  runs the W3C's validation service against a URI 

### XPath Visualization

##### :xpath
  displays visual results of running an XPath on a file or node 

### XSLT Processing

##### :xslt 
  transforms a file or node using an XSLT file or node 

### Working with Objects

##### :edit 
  displays an object editor for a specific object 
##### :inspect  
  displays an object inspector for a specific object 
##### :reflect  
  displays dynamically generated documentation on an object 
##### :save 
  saves an object to a target path 

### Working with Paths

##### :base
  TODO
##### :cd 
  alters the shell's path list and updates the current path index 
##### :ls 
  lists the contents of the current path or a specified path 
##### :paths  
  displays the current path list 
##### :popd 
  pops a path off the path list 
##### :pushd  
  pushes a new path on the current path list 

### Working with Windows

##### :context  
  sets or displays the current evaluation context (TPShell)
##### :instrument 
  instruments a window with basic TIBET interaction hooks
##### :halo 
  configures the TIBET Halo on a target document 
##### :highlight
  TODO!!! highlights based on a CSS selector query

### Leveraging the Logs

##### :clear  
  clears a TIBET log 
##### :log  
  displays one of the various TIBET activity logs 
##### :flags
  log-specific flags
##### :line 
  displays a line, or range of lines from a file 

### Managing Change Sets

##### :change 
  creates a new entry in the current change set 
##### :logout / :quit revisited

### Building A Deployment Package

##### :package
  TODO

### Managing Background Tasks

##### & and &&
  forking and polling
##### :jobs 
  displays a table of active timeouts and alarms 
##### :kill 
  kills a specific job in the job list (an alarm or timeout)

### Running OS Commands

##### :execute  
  TODO

### Viewing Reference Materials

##### :keys
  TODO
##### :colors 
  displays a table of the web-safe color chart with hex keys
##### :entities 
  displays a table of the XHTML entities and their characters 
##### :specs
  TODO!!! W3C Specifications

### Viewing TIBET Metadata

##### :counts 
  displays a table of object creation counts for TIBET
##### :interests  
  displays all registered XML Event interests (observations) 
##### :reflect  
  displays dynamically generated documentation on an object 

### Reflection

Perhaps the most powerful, yet often under-utilized, feature of the TSH
is the :reflect command. 

Using the :reflect command you can explore TIBET, or get information
about the interfaces available on the current object you’re holding. For
example, when you get an object back from a command you can use :reflect
to see what methods you can use to interact with it. This is a great way
to learn about TIBET’s capabilities as you interact with the objects in
your applications.

The reflection capabilities of TIBET are leveraged extensively by
\:reflect to produce documentation whose endpoints provide direct access
to the running code. By browsing to a desired method or attribute you
can edit it directly within the TSH, saving your changes as needed.

TIBET's documentation is generated directly from the source in a manner
similar to that of javadoc, but we feel TIBET's functionality is far
more powerful in that a) it is automatically updated as you edit the
code and that b) it can interact directly with the source -- running TSH
commands directly from links in the documentation itself.

### Dynamic Loading

In addition to :reflect you’ll probably find yourself using the :source
command quite often in your daily TIBET development work.

The :source command allows you to refer to a Type or Function and have
that object’s source code file re-imported. Since it’s often more
efficient to edit large source files outside of the browser this feature
lets you quickly re-import code, updating your runtime system without
having to reload the entire application or reenter data. Only the TIBET
code frame is affected, your UI remains intact.

There’s a lot more to the TSH as you’ll see, but you’ll find that
\:reflect and :source are two of your most powerful allies in getting
work done quickly and efficiently.

### The shell() Function

Shell functionality can be accessed via signaling a TPShellRequest or
via the executeShellScript command. Both approaches allow you to pass
"scripts" directly to a shell for processing without requiring that the
TDC serve as the user interface. This functionality is also found in the
shell() command available from instrumented windows, meaning
applications can call TIBET shell scripts. The TDC actually does this.
All of the TDC’s menu items invoke shell scripts to perform their tasks.

# Shell Hints and Tips

##### Hint #0: Use :context to leverage the TIBET TDC for all your web development.

Might sound more like marketing than a productivity hint but we're
serious. TIBET's Developer Console (TDC) functionality can be applied to
all web development -- whether you use the TIBET Development Kit™ (TDK)
or not.

You can use the TIBET console to work with your PHP, J2EE, or similar
applications by leveraging the :context command. First, launch the TIBET
TDC. Then open a window for your application using a command such as win
= TPWindow.open(). You now have a handle to a TIBET window wrapper for
your application window. Use the :context command to set your evaluation
context to that window via :context win; From this point forward,
everything you type will be evaluted in the context of that window.

Having set your context you can now load your application by entering
location='http://mysite/mypage.html'; To support certain TIBET
interactions with that window you may need to "instrument it" after
loading new pages via :instrument win; or by adding TIBET's onload
functionality to your page. Either way, what you type will now be
evaluated within that window. This allows you to interact with
third-party widget kits, Flash components, SVG, and any other content in
your page via the TDC. 

NOTE: based on your installation approach (chrome or non-chrome) in
certain versions of Mozilla you must load TIBET from the same domain as
your application code to avoid permission errors. See the TIBET Boot
System Guide for more information. 

##### Hint #1: Leverage the history list.

The shell's history list keeps track of each command input sequence. You
can access these history entries in a number of ways to reduce typing
repetitive sequences -- something that comes up quite often during
development and debugging. Executing the :history command or using #?
will display the history list. 

The : and # prefixes can both be used with a numeric index into the
history list. Putting a trailing ! on the entry will cause immediate
evaluation, while just using the number will cause the entry to be
placed in the input cell for editing and evaluation. You can also place
\#-prefixed entries anywhere on a command line, for example :snippet -a
\#23 ! adds the history entry at index 23 to the snippet list. As with
the Unix shells, entries in single quotes will not be expanded while
those in double quotes will. Using the form #N:W will index to a
specific word in entry N. Word indexes start at 0. 

You can also use the Shift-Up and Shift-Down arrows to move between
entries in the history list via the Up/Down arrow keys. 

See :help history for more information. 

##### Hint #2: Save common or repetitive operations as snippets.

The shell supports a snippet list which can hold commonly used commands.
When you execute the :snippet command the table of available snippets is
listed, providing you with links you can use to selectively execute the
snippets of your choice. You can add history entries to the snippet list
by simply clicking the "S" link in the history list. This is a great way
to save common commands after you've tested them in the shell. You can
also remove a snippet using the "D" link in the snippet display,
allowing you to manage your snippet list interactively via the mouse.

See :help snippet for more information.

##### Hint #3: Use the :source command when editing code externally

A common practice is to use a favorite editor such as vi or emacs to
edit your source code files, then want to update the running TIBET
application with your edits. This can be accomplished quickly via the
\:source command. The :source command takes a single argument, a typename
or function specification ([object.]functionName) and will attempt to
locate the file from which that type or function was loaded. If
successful, that file will be reimported, automatically updating your
running TIBET application. This is accomplished via TIBET's "load node"
tracking feature, which allows TIBET to perform a variety of functions
relative to source files. 

See :help source for more information. 

##### Hint #4: Use the :change command when editing code inside the console

TIBET has a powerful change management feature which allows you to add
any command text from your console session into your application's
change set. This means you can work interactively repairing a bug within
the console, then save the final code changes to disk so you don't have
to retype them within your normal editor.

Each time you save changes TIBET creates a new XML file in the
application's change directory, typically ~/TIBET-INF/src/changes.
Saving changes also automatically updates the tibet.xml file for your
application so the changes load automatically the next time you run the
application. Note that if TIBET.shouldLogChanges() is true your entire
session is tracked and each command entry will display a CHANGE: log
entry to advise you of this fact. You can toggle this setting using the
TIBET.shouldLogChanges() method with true or false as an argument.

You can save your current changes using the :save changes command, or by
logging out when the DISCARD variable is not set to true. 

When you exit the shell, the DISCARD variable controls whether your
changes are automatically saved. You can use the :quit command to exit
without saving any data from your current session (including history
etc).

See :help change for more information.

##### Hint #5: Leverage the TIBET logs and logging levels 

TIBET has several logs which can provide valuable information during
development. For example, all TIBET interaction with the server can be
found in the IO log. This log displays all HTTP information for SOAP,
XML-RPC, CGI, and XMPP traffic. Another valuable log is the inference
log. TIBET includes advanced features which can infer functionality from
the types and methods your code tries to invoke. In many cases TIBET can
correctly infer the desired behavior -- but at a price in performance.
When you see a performance slowdown one of the first things to check is
whether TIBET is inferring behavior. Of course, the error log is always
valuable and TIBET not only logs errors but can log a stack trace at the
location of the error to help you track down the source of your problem. 

See :help log for more information.

##### Hint #6: Use Shift-Delete to clear input cell content 

When you find yourself with content in the input cell you'd like to
remove quickly use the Shift-Delete key sequence. This will empty the
input cell.

See :help keys for more information. 

##### Hint #7: Use Home and End, or Up and Down arrows to move in the input cell

The browser's standard key mappings for moving within an input cell work
properly within the console. If you need to move quickly within a block
of text you can use these keys to speed you input process.

Use the :docs commmand to view the TIBET Documentation index for more
information. 

