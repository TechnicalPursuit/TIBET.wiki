# Overview

When working in the client we found it invaluable to have an interactive tool we
could use to support debugging and experimentation. A 'workspace' in Smalltalk
terms. But simply eval'ing JS was pretty limiting so over time we added little
features like command history, variables, and substitution.

As our use of the shell grew we found ourselves wanting a modular way to
extend the command set. We were already processing tags as macros and at some
point we realized the entire system could be coalesced as higher-level XML
scripting. That's today's TSH...UNIX meets sugared XML.

Since many developers, ourselves included, don't like typing XML syntax we use a
number of sugars, similar to the way HAML, SASS, and CoffeeScript have sugared
their respective web content formats.

You can extend the shell by creating custom tag types, unifying how you extend
the shell with how you extend your TIBET environment in general. The majority of
XML syntax is hidden from you during interactive use thanks to shell sugars.

Today's TSH is effectively the heart of the TIBET 5.0 system. When you load
content it is processed by running your page through the shell as a script.
There is literally no difference between a "page" and a "script" in TSH -- tags
are commands regardless of where they are found. 

### The TSH
 
The TIBET Shell (TSH) is a lightweight web-content interpreter. The TSH is also
an "object shell" in the sense that all content in the shell is manipulated in
object form, not string form. Methods on the objects being manipulated help
define the nature of the processing and the ultimate output of a command.

Input to the TSH can be provided as a DOM node, a serialized DOM node, a raw
string, or a "sugared" string. Shell input can be loaded from a URL provided
that URL's resource/content can be resolved into one of the TSH's valid input
formats.

Once the TSH recognizes a format (CSS, HTML, XML, etc.) it invokes a handler for
that content. The most interesting handler is the TSH's default handler, which
can process either XML or the TSH's own sugared input format.

The TSH leverages XML tag implementations, written in JavaScript, as a command
set. By using tags as its input format the TSH unifies command processing, page
processing, and templating in a single, extensible, web macro engine.

The TSH relies on the TMK for core services but has no other TIBET dependencies.
This allows the TSH to be used on the command line, within a TIBET server, or
within a TIBET client without code changes. All that's necessary is that the
command tags being referenced be loadable and executable in the target
environment. The TMK helps maximize such platform independence.

The following example shows running the TSH as a command-line executable,
providing it with an input file named some\_script\_file.tsh:
 
    $ tsh some\_script\_file.tsh  # === to $ node tsh.js some\_script\_file.tsh
  
When executing at the command line in this form the TSH can check for a .xml
file of the same name. If found, that's the "compiled" form, a form with all
sugaring/expansion already completed, making the operation more efficient.

When using the TSH from within a TIBET application you create an instance and
invoke it on raw input or an input source using the following syntax:

    var tsh = TP.require('tsh');
    var result = tsh.run(input);

TSH syntax and operation includes support for Unix-style pipes and redirections
where the sources and sinks can be URLs or JavaScript objects. The example below
shows the execution of a TSH pipe on the command line. When run from the command
line in this fashion the command may need to be quoted and/or escaped to get it
past your native shell's parsing process:

    $ tsh 'http://www.google.com?q=football | /Raiders/ | ... > file://...'

By running the TSH on page content each page is transformed from dry markup into
a living "script file" which can perform operations far more complex that most
templating engines are capable of. Thanks to the TSH, in TIBET, tags are macros.

### TSH Character Usage

We obviously try to sugar things as much as possible so you don't have to deal
with the verbose syntax of XML very often, in fact most shell input looks like
normal JavaScript -- but you can always entered it as strict XML. This is
useful since it means a CDATA block can always be used to escape tricky input.

From a syntax perspective a primary goal is to evaluate native JavaScript.
As a result we decided to sugar TSH using characters that are either illegal in
JS, or in the context within which they appear in a particular TSH command line.

##### Unallocated Characters

The following characters are not part of the JS operator set, meaning they are
never valid in unquoted portions of JS source. That being the case we've used
them as somewhat primary tokens.

    @ &commat;

Load/execute TSH script file. This is analoguous to the Oracle command line's
use of @ as a way of loading a SQL file and running it. In our case however the
file must be a valid file containing...more TSH :).

    \ &bsol;

Escape character. Used to escape the first command character from shell
processing so you can enter lines starting with @ or symbols which might
otherwise cause command processing to occur. The result is therefore the same as
sending the command line without the leading backslash directly to the current
responder. Anywhere else on the command line this symbol is handled by the
responder itself as an escape of the character which follows.

    ` &grave;

Command substitution. If a command line includes unquoted backticks the contents
are extracted, processed, and the results are spliced back into the original
command before execution. This is similar to tcsh but is only performed when the
input is coming from an interactive user. 

NOTE: There is discussion of using this character in future versions of the
JavaScript language so it's use is tentatively deprecated :(. [I really wish
they'd stick to the promises made in earlier versions of the spec regarding
keywords, reserved words, and character usage instead of breaking things.]

    \# &num;

Fragment/barename prefix. We use a leading # in standard URI fragment fashion
allowing easy reference to elements within the current target document. A pipe
to one of these operators is very common.

##### Unary Characters

The following characters are unary operators (or valid as a leading character
like '.'), but with rules that provided some opportunities for specific pattern
usage. We use them when they fit a pattern that wouldn't be found in valid JS or
in cases where they might be legal but are used so infrequently that we require
a leading \ to get the default JS operation.

    ! &excl;

History prefix, 'imperative' suffix. Equivalent to tcsh's normal history
prefixing, so !23 means event 23. Since ! (not) is legal JS but not typical
outside of assignment or testing we require an escape to say something like
\!varname.

    ~ &tilde;

Path prefix. This is TIBET's "virtual URI" prefix by default; an escape must be
used to have a line start with a one's complement JS operation.

    . &period;

Path prefix, operator prefix. Used to delimit operators by placing a period
before the corresponding tcsh construct. For example, .| is a pipe in TSH. Also
used in path constructs since ../ and ./ aren't valid JS when found outside of a
quoted string.

##### Binary/Trinary Characters

The following characters are valid operators, but are binary or trinary in
nature so they are potentially useful when used as a leading or trailing
character since that wouldn't be valid JS.

    / &sol;

Used in conjunction with ~ and . for paths. Also used as prefix for shell flags
such as /tsh.log\_execute etc.

    = &equals;

Used at the start of a pipe segment as sugar for the tsh:where tag, which serves
as a filter on content.

    & &amp;

When prefixed (.&) this operator will pipe stderr rather than stdout. Also used
in certain combinations to signify that error data is flowing. Reserved as a
suffix for fork().

    % &percnt;

Job access. When used alone this lists the current TP.core.Job instances which
are running. By listing them you can then kill off pending/pesky ones. When used
as a unary prefix to a number that job is listed.

    ^ &circ;

Used at start of line to perform simple regex replacements on prior command line
input. Similar to tcsh, but we also process trailing flags so ^foo^bar^g is a
global replace and ^foo^bar^i is case-insensitive.

    ? &quest;

Used at the start of a line to ask for help on what follows. so ?alias will
display help on the alias command. When added to a pipe symbol this signifies
"filter" rather than "transform" as an operation. Reserved for URI expansion in
all other cases. 

    $ $dollar;

${var} is used to specify that var should be looked up in the shell's list of
variables. Shell variables are set using :set var and can be viewed by entering
:set with no variable name. :unset removes them.

Note that unlike standard shells you must use the bracketed notation since $ is
valid JS as part of an identifier, but it can only be followed by a-z, A-Z, 0-9,
and underscore in that form.

    < or <<

Input redirection and "here document" input. We modify this with a leading '.'
to keep parsing simpler between TSH and native JS.

    > or >>

Output redirection, with and without append semantics. We modify this > with a
leading '.' to keep parsing simpler between TSH and native JS.

    | Standard pipe.

Output from command preceding is piped to second command. We modify this with a
leading '.' to keep parsing simpler between TSH and native JS.

    || or &&

Conditional execution combinators. We modify this with a leading '.' to keep
parsing simpler between TSH and native JS.

    * &ast;

Reserved for URI expansion.

    : &colon;

Namespace qualifier. When a command is entered it is always checked for a : to
determine whether a command is being entered or native JS. If the first word in
a statement has a colon (:) then that word is taken as the tag/command name and
that tag is looked up and provided with the attribute (parameter) values from
the statement. A leading : simply defaults to the current namespace which can be
set via the TSH's command line. This is typically the namespace of the current
shell.

Word modifier if used in a history or variable substitution as in #3:2 which
would refer to the third word in event #3.

### TSH Operators

    '.|', '.&', '.|&',          //  pipe w/wo stderr
    '.|*', '.&*', '.|&*',       //  pipe w/wo stderr (iterate/splat)
    '.|?', '.&?', '.|&?',       //  pipe w/wo stderr
                                //  (filter follows)
    '.|?*', '.&?*', '.|&?*',    //  pipe w/wo stderr
                                //  (splatted filter)

    '.||', '.&&',               //  conditional pipes

    '.>', '.&>', '.>&',         //  output w/wo stderr
    '.>!', '.&>!', '.>&!',      //  output w/wo stderr (save)
    '.>>', '.&>>', '.>>&',      //  output and append w/wo stderr
    '.>>!', '.&>>!', '.>>&!',   //  output and append w/wo stderr
                                //  (save)

    '.<',                       //  input redirection
    '.<!',                      //  input redirection with refresh
                                //  true

    '.<<',                      //  'here document'

    '.;',                       //  pipe segment terminator

    '.((', '.))',               //  nested tsh:script with own
                                //  request
    '.{{', '.}}',               //  nested tsh:script with shared
                                //  request
    '.[[', '.]]',               //  CDATA content sugar

    '<?', '?>',                 //  XML processing instruction
    '<![', ']]>',               //  XML CDATA open and close
    '</', '/>'                  //  XML tag close operators


### TSH Sugars

TSH sugaring is intended to eliminate the need for entering brackets or
extraneous information to identify tag attribute values. That means things like
:clear ultimately become <tsh:clear/>, while input such as :source url=~code.js
become <tsh:source url="~code.js"/>.

Pipes define command line partitions which are relevant for history and aliasing
since those can focus on start-of-command in their processing. NOTE that during
command execution when history/alias expansion is being performed each expanded
command is repartitioned as needed, but those partitions don't create individual
history entries.

Specific pipe syntax processed by this command includes:

    a .| b (pipe stdout)
    a .& b (pipe stderr)
    a .|& b (pipe stdout and stderr)

    a .|| b (conditional pipe [if lvalue fails])
    a .&& b (conditional pipe [if lvalue succeeds])

For the non-conditional pipe operators you can add a trailing \* (splat)
operation to tell the pipe that you want to iterate across a collection rather
than pass the collection as the input value. An example might be:

    a.|\* b (pipe stdout and iterate over it)

In addition to the splatting syntax which drives iteration by those
commands/tags which support it there is a sugar for 'query' which
allows strings/selectors to be placed inline in the pipe for use as
extended conditionals. When using this syntax place the ? directly
after the standard pipe symbol and before any trailing \* (splat)
operator:

    a .|? b (pipe stdout and query it via b)
    a .|?\* b (pipe stdout and query each item via b)

Redirects define values for stdin, stdout, and/or stderr relative to
a command. As such they define simple pipes where there is an implied
command setting/getting content on a specified object (usually via a
URI). The object side of the redirect does not have history or alias
expansion, it is mapped to a parameter which can subsequently undergo
variable, uri, and substitution processing at runtime.

    a .< b (redirect stdin w/getContent)
    a .&lt;! b (redirect stdin w/getContent and refresh true)

    a .&lt;&lt; (here document...read block as input)

    a .> b (redirect stdout w/setContent)
    a .&> b (redirect stderr w/setContent)
    a .>& b (redirect stdout and stderr w/setContent)

    a .>> b (redirect stdout w/addContent)
    a .&>> b (redirect stderr w/addContent)
    a .>>& b (redirect stdout and stderr w/addContent)

For redirects you can also add a trailing ! (commit) symbol which
tells TIBET that you want the data to be flushed from the local
in-browser cache to the file system or remote server. In other cases
the data simply updates the TP.core.URI content but doesn't send it
to the server. For example:

    a .>! b (redirect stdout and 'commit')

Tag (action) input lines (foo:bar, :bar, etc) are updated to their
XML equivalents, removing simple sugaring for XML.

    :clear <tsh:clear/>

// attribute parameters (named parameters) :source ref=blah
    
    <tsh:source ref="blah"/>

// 'switch' parameters :lint -full

    <tsh:lint full="true"/>

// 'identity' parameters html:checkbox --checked

    <html:checkbox checked="checked"/>

// positional parameters :lint a b c

    <tsh:lint argv="a b c"/>

All other lines (without pipe, redirect, or other split or tag
sugaring) are wrapped as simple command tags with text contained in
CDATA blocks.

    1+2 (simple command)

    <tsh:cmd><![CDATA[1+2]]></tsh:cmd>

Multiple commands and input can be mixed using semicolons as
statement terminators. Pipe and redirect symbols also act as
statement terminators. When processing content in this fashion block
constructs in JavaScript are treated as a single command tag to avoid
potential syntax errors from splitting a block-level construct such
as a function.

NOTE that these transforms are all compile time conversions. See
the TP.tsh.cmd type for processing specific to runtime processing
of shell input.

