
!!! TODO !!!

Goals:

!!! TODO !!!

# Object Resolution

!!! TODO !!!


# Standard Recognizers

!!! TODO !!!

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
character for JavaScript identifiers, you must include the { and }.

When enclosed in single quotes no substitution is performed. When
enclosed in double quotes substitution proceeds as normal. 

##### Command substitution

Command substitution is a powerful feature that lets you inject the
results of one command into the text of another. TIBET's syntax for this
operation matches that of UNIX shells, using the 'backtick' or accent
grave character `. This syntax is also used by TIBET's ACP processing
with respect to attribute values as in <mytag
color="`this.get('defaultColor')`" />. 

Don't forget to include external quotes when you need to replace a portion
of a string in context. For example, if you want to set a window
location to a file using a relative path you might enter:

```
window.location="`uri('~/TIBET-INF/help/TPShell/substitutions.html').getLocation()`"; 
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


# Basic Pipe Operation

Specific pipe syntax examples include:

    a .| b (pipe stdout)
    a .& b (pipe stderr)
    a .|& b (pipe stdout and stderr)

    a .|| b (conditional pipe [if lvalue fails])
    a .&& b (conditional pipe [if lvalue succeeds])

TSH only works on objects. When the shell sees a command such as `a .|
b` it will split the line into `a`, `.|`, and `b`. The line will then be
conceptually interpreted as `b.tshTransform(a)`.
    
    a .| b   =>   b.tshTransform(a);

The result of this conceptual rewrite is that you can see that both 'a'
and 'b' must resolve to objects for the command to succeed.

You can also infer from this conceptual transformation that all pipe and
redirection symbols in TSH ultimately are sugar for a method name that
all objects used in a shell command must implement.

NOTE that for a number of reasons commands are NOT actually transformed
into such simplified method call forms, but it is a useful way of
working through what the shell is conceptually doing with your input.

### Splatted (\*) Pipes

For non-conditional pipe operators you can add a trailing \* (splat)
operation to tell the pipe that you want to iterate across a collection
rather than pass the collection as the input value. An example might be:

    a .|* b

In this example, assuming 'a' was an Array, 'b' will be invoked on the
items of the array one at a time rather than the Array itself. The
rewrite for a splatted pipe would conceptually resemble:

    foreach(i in a) { b.tshTransform(i) };

Again, this specific translation is NOT how the shell actually works,
but it is useful in explaining how different pipe operators function.

### Query (?) Pipes 

In addition to the splatting syntax which drives iteration there is a sugar for
filtering which allows strings/selectors to be placed inline in the
pipe. When using this syntax place the ? directly after the standard
pipe symbol and before any trailing \* (splat) operator:

    a .|? b

This operation conceptually results in:

    b.tshFilter(a);

Adding a splat changes things into an iteration variant:

    a .|?* b

Results in:

    foreach(i in a) { b.tshFilter(i) }

As you can imagine, filtering is a lot more interesting when combined
with splatting since it's a powerful way to work on a collection.

### Redirections

Redirects define values for stdin, stdout, and/or stderr relative to
a segment. As such they define simple pipes where there is an implied
command setting/getting content on a specified object (usually via a
URI).

    a .< b (redirect stdin w/getContent)
    a .<! b (redirect stdin w/getContent and force refresh)

    a .<< (here document...read block as input)

    a .> b (redirect stdout w/setContent)
    a .&> b (redirect stderr w/setContent)
    a .>& b (redirect stdout and stderr w/setContent)

    a .>> b (redirect stdout w/addContent)
    a .&>> b (redirect stderr w/addContent)
    a .>>& b (redirect stdout and stderr w/addContent)

For redirects you can also add a trailing ! (commit) symbol which
tells TIBET that you want the data to be flushed from the local
in-browser cache to the file system or remote server. In other cases
the data simply updates the local URI cache content but doesn't send 
it to the server.

For example:

    a .>! b (redirect stdout and commit)

One thing that is different about TSH is that there's no limit on the
direction of pipes in a command line. For example, the following is
legal in TSH:

    $foo .< $bar .> $baz;

The conceptual conversion here is clearly viable:

    $baz.setContent($foo.setContent($bar));

Input redirections are processed first, followed by output redirections,
which allows the TSH to support more complex pipe constructions in a
consistent fashion.

### Multiple Commands (Statement Terminators)

Multiple commands and input can be mixed using '.' + semicolon as
command terminator:

    a .| b .> $x .; $x .|?* /foo/ .> $y

In this sequence the shell will process the first 3-part script as an
independent command for purposes of history etc. The second segment
which filters $x into $y will run after the first command completes.

When processing content in this fashion block constructs in JavaScript
are treated as a single command tag to avoid potential syntax errors
from splitting a block-level construct such as a function.

### Raw JavaScript

Raw JavaScript is wrapped as simple command tags with text contained in
CDATA blocks.

    1+2  =>  <tsh:cmd><![CDATA[1+2]]></tsh:cmd>

NOTE that commands of this form will only execute when run via the
interactive tools. You cannot use commands of this form in pages or
other input content outside of the interactive command line for
security reasons (eval only works for the CLI).

# Asynchronous Pipes

Having a separate top-level header might imply that there's something
special and complicated about how you handle asynchronous code in TSH.

Psych!

Async 'just works' in TSH. No callback functions, no signal observation,
nada. Type in what you need and the TSH does the rest. Rather than
having to write an AJAX call and provide a callback you can do something
trivial like:

    jsonp://ajax.googleapis.com/ajax/services/search/web q=football v=1.0 .> gooData

JSONP is an asynchronous protocol, but that doesn't bother the shell.
The URL data will be accessed and the result placed in the variable
specified without any need for JavaScript coding.

<a id="examples" href="#"></a>
# Usage Examples

Access a URL:

    http://www.google.com
    http://localhost:8080/TIBET-INF/bin/test/zips.txt

Access a URL - redirect output to a variable:

    http://www.google.com .> goodata

Access a URL - pipe to Regex to filter:

    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /WASHINGTON/g
    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g

Access a URL - pipe to Regex to filter - redirect output to a variable:

    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /WASHINGTON/g .> washcodes
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .> washlatlon

Access a URL - pipe to Regex to filter - splat pipe (auto-iterate over Array) to format string for output

    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g .|* 'link text ${2}'
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}'

Access a URL - pipe to Regex to filter - splat pipe (auto-iterate over Array) to format string for output - write to a file in the 'TIBET-INF/tmp' directory (in the TAP):

    http://www.google.com .| /<a (.*?)>(.*?)<\/a>/g .|* 'link text ${2}' .>! http://localhost:8080/TIBET-INF/tmp/goolinks.txt
    http://localhost:8080/TIBET-INF/bin/test/zips.txt .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}' .>! http://localhost:8080/TIBET-INF/tmp/washziplatlon.txt

    myzips .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}' .>! file:///Users/bedney/dev/tibet/trunk/app/tap/demo/demozips.txt

Get the names of all methods on the Array 'instance prototype' (i.e. all Array instance methods)

    Array.getInstPrototype().getMethods() .|* 'name'

Get the names of all methods on 'TP', splat pipe (auto-iterate over Array) to ask each for their method 'name' and then splat-query-pipe that to filter for names that contain 'Content'

    TP.getMethods() .|* 'name' .|?* 'Content'

Invoke a custom tag:

    'Hi there' .| <demo:sayhello/>

Retrieve data from Google via JSON and put it into a variable

    jsonp://ajax.googleapis.com/ajax/services/search/web q=football v=1.0 .> gooData


Store the data variable value to a text file:

    gooData .>! ~/demo/testdata.txt

Draw a red circle:

    <svglite:svg width="100" height="100"><svglite:circle cx="50" cy="50" r="25" fill="red"/></svglite:svg>

Draw a blue rect:

    <svglite:svg width="100" height="100"><svglite:rect x="25" y="25" width="50" height="50" fill="blue"/></svglite:svg>

Invoke a rich text editor:

    <xctrls:richtext/>

Invoke a Google Map:

    <xctrls:map type="google"/>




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

### Working with "Content"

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


