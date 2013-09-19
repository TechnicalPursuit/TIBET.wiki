Since our earliest work with JavaScript back in 1997 we've found it
invaluable to have an interactive tool we could use to support debugging
and experimentation, a "workspace" in Smalltalk terms. But simply
eval'ing JS was pretty limiting so over time we added little features
like command history, variables, and substitution.

As our use of our "shell" grew we found ourselves wanting a modular way to
extend the command set. By that point we were already processing tags as macros 
we suddenly realized the entire system could be coalesced as smart XML tags.
That's today's TSH...UNIX meets sugared XML.

Since many developers, ourselves included, don't like typing in XML we use a
number of sugars, similar to the way HAML, SASS, and CoffeeScript have sugared
their respective web content formats. (HAML is a good XML shorthand btw).

Today's TSH is at the center of markup processing in TIBET. When you load
markup it is processed by running your page through the shell as a script.
There is literally no difference between a "page" and a "script" in TSH -- tags
are commands regardless of where they are found. 

By running the TSH on page content each page is transformed from dry markup into
a living "script file" which can perform operations far more complex that most
templating engines are capable of. Thanks to the TSH, in TIBET, tags are macros.

Most importantly, TIBET tags are _not_ just templating engines, they
also serve as the controller during runtime event handling and as such
are a key aspect of the native element's "responder chain" (See [The
Grid](wiki/The-TIBET-Grid) for more details.)


### The TSH
 
The TIBET Shell (TSH) is a lightweight web-content interpreter. The TSH is also
an "object shell" in the sense that all content in the shell is manipulated in
object form, not string form. Methods on the objects being manipulated help
define the nature of the processing and the ultimate output of each command.

Input to the TSH can be provided in any form that ultimately leads to either XML
or sugared XML: a DOM node, a serialized DOM node, an XML string, or a "sugared"
string. The shell's input can also be loaded from a URL provided that URL's
resource/content can be resolved into one of the TSH's valid input formats.

The TSH relies on the TMK for core services but has no other TIBET dependencies.
This allows the TSH to be used on the command line, within a TIBET server, or
within a TIBET client without code changes.

##### Command Line Use

The following example shows running the TSH as a command-line executable,
providing it with an input file named some\_script\_file.tsh:
 
    $ tsh some_script_file.tsh  

When executing at the command line in this form the TSH can check for a .xml
file of the same name. If found, that's the "compiled" form, a form with all
sugaring/expansion already completed, making the operation more efficient.

##### Instance-Based Use

When using the TSH from within a TIBET application you create an instance and
invoke it on raw input or an input source using the following syntax:

    var TSH = TP.require('tsh');
    var tsh = TSH.construct();
    var result = tsh.run(input);

You can provide environment/configuration settings to construct() to configure
your specific shell instance's operating parameters.

### TSH Character Usage

From a syntax perspective a primary goal is to evaluate native JavaScript.
As a result we decided to sugar TSH using characters that are either illegal in
JS, or in the context within which they appear in a particular TSH command line.

We obviously try to sugar things as much as possible so you don't have to deal
with the verbose syntax of XML very often, in fact most shell input looks like
normal JavaScript -- but you can always enter it as strict XML. This is useful
since it means a CDATA block can always be used to escape tricky input.

##### Unallocated Characters

The following characters are not part of the JS operator set, meaning they are
never valid in unquoted portions of JS source. That being the case we've used
them as somewhat primary tokens.

    @ &commat;

Load/execute TSH script URL. This is analoguous to the Oracle command line's
use of @ as a way of loading a SQL file and running it. In our case however the
URL must reference a valid resource containing TSH input.

    \ &bsol;

Escape character. Used to escape the first command character from shell
processing so you can enter lines starting with @ or other symbols which might
otherwise cause special processing to occur. Anywhere else on the command line
this symbol is handled by the responder itself as an escape of the character
which follows, just as in standard JavaScript.

    ` &grave;

Command substitution. If a command line includes unquoted backticks the contents
are extracted, processed, and the results are spliced back into the original
command before execution. This is similar to tcsh but is only performed when the
input is coming from an interactive user for security reasons.

NOTE: There is discussion of using this character in future versions of the
JavaScript language so its use may require prefixing, escaping, or other
adjustments once the new usage model has been finalized.

    # &num;

Fragment/barename prefix. We use a leading # in standard URI fragment fashion
to allow easy references to elements within the current target document. A pipe
to one of these operators is very common.

##### Unary Characters

The following characters are unary operators (or valid as a leading character
like "."), but with rules that provided some opportunities for specific pattern
usage. We use them when they fit a pattern that wouldn't be found in valid JS or
in cases where they might be legal but are used so infrequently in interactive
operation that we require a leading \ to get the default JS operation.

    ! &excl;

History prefix, "imperative" suffix. Equivalent to tcsh's normal history
prefixing, so !23 means event 23. Since ! (not) is legal JS but not typical
outside of an assignment or test we require an escape to say something like
`!varname` as in `\!varname`.

    ~ &tilde;

Path prefix. This is TIBET's "virtual URI" prefix by default; an escape must be
used in TSH to have a line start with a one's complement JS operation since
leading one's complement operations are extremely rare in interactive sessions.

    . &period;

Path prefix, operator prefix. Used to delimit operators by placing a period
before the corresponding tcsh construct. For example, .| is a pipe in TSH. Also
used in path constructs since ../ and ./ aren't valid JS when found outside of a
quoted string.

##### Binary/Trinary Characters

The following characters are valid operators but are binary or trinary in
nature so they are potentially useful when used as a leading or trailing
character since that wouldn't be valid JS.

    / &sol;

Used in conjunction with ~ and . for paths as in ~/foo, ./, or ../. In most
other cases presumed to be the intro to an inline RegExp instance.

    = &equals;

Used at the start of a pipe segment as sugar for the tsh:where tag, which serves
as a filter on content.

    & &amp;

When prefixed (.&) this operator will pipe stderr rather than stdout. Also used
in certain combinations to signify that error data is flowing. Reserved as a
suffix for fork().

    % &percnt;

Job access. When used alone this lists the current Job instances which are
running. By listing them you can then kill off pending/pesky ones. When used as
a unary prefix to a number that job is listed.

    ^ &circ;

Used at start of line to perform simple RegExp replacements on prior command
line input. Similar to tcsh, but we also process trailing flags so ^foo^bar^g is
a global replace and ^foo^bar^i is case-insensitive.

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

    .< or .<<

Input redirection and "here document" input. We modify these with a leading "."
to keep parsing simpler between TSH and native JS.

    .> or .>>

Output redirection, with and without append semantics. We modify these with a
leading "." to keep parsing simpler between TSH and native JS.

    .| Standard pipe.

Output from command preceding is piped to second command. We modify these with a
leading "." to keep parsing simpler between TSH and native JS.

    .|| or .&&

Conditional execution combinators. We modify these with a leading "." to keep
parsing simpler between TSH and native JS.

    * &ast;

Reserved for URI expansion.

    : &colon;

Namespace qualifier. When a command is entered it is always checked for a : to
determine whether a command is being entered or native JS.

Word modifier if used in a history or variable substitution as in #3:2 which
would refer to the third word in event #3.

If the first word in a statement has a colon (:) then that word is taken as the
tag/command name. The named tag is looked up and provided with the attribute
values from the statement. A leading : simply defaults the local tag name to be
in the current namespace (set via the TSH command line). The default shell
namespace is tsh so :clear is actually shorthand for tsh:clear.

### TSH Operators

To simplify our tokenizer/parser operation we chose to prefix typical
UNIX shell symbols which are valid JS operators with a "." period. As a
result UNIX's vertical bar pipe symbol of | becomes .| in TSH.

The following are TSH operators:

    .|  .&  .|&           //  pipe w/wo stderr
    .|*  .&*  .|&*        //  pipe w/wo stderr (splat means iterate)
    .|?  .&?  .|&?        //  pipe w/wo stderr (? means filter follows)

    .|?*  .&?*  .|&?*     //  pipe w/wo stderr (iterate and filter)

    .||  .&&              //  conditional pipes

    .>  .&>  .>&          //  output w/wo stderr
    .>!  .&>!  .>&!       //  output w/wo stderr (! means save/force)
    .>>  .&>>  .>>&       //  output and append w/wo stderr
    .>>!  .&>>!  .>>&!    //  output and append w/wo stderr (save/force)

    .<                    //  input redirection
    .<!                   //  input redirection with force refresh true

    .<< XYZ               //  "here document"

    .;                    //  pipe segment terminator (start new command)

    .((  .))              //  nested tsh:script with new request
    .{{  .}}              //  nested tsh:script with shared request
    .[[  .]]              //  CDATA content sugar

    <?  ?>                //  XML processing instruction
    <![  ]]>              //  XML CDATA open and close
    </  />                //  XML tag close operators


### TSH Sugars

TSH sugaring is intended to eliminate the need for entering brackets, quotes, or
other syntax to identify tags and attribute values. That means things like
:clear ultimately become <tsh:clear/>, input such as :source url=~code.js
becomes <tsh:source url="~code.js"/>, etc. 

Standard command-line flag syntax using either a single or double dash also
sugar into attribute forms. Using -xyz becomes xyz="true" while --xyz becomes
xyz="xyz", making it easy to add attributes to tags quickly. (Note that we do
not support attributes without values per the XML standard.)

Specific pipe syntax examples include:

    a .| b (pipe stdout)
    a .& b (pipe stderr)
    a .|& b (pipe stdout and stderr)

    a .|| b (conditional pipe [if lvalue fails])
    a .&& b (conditional pipe [if lvalue succeeds])

For the non-conditional pipe operators you can add a trailing \* (splat)
operation to tell the pipe that you want to iterate across a collection rather
than pass the collection as the input value. An example might be:

    a.|* b (pipe stdout and iterate over it)

In this example, assuming "a" was an array "b" will be invoked on the content
of the array item-by-item, not on the array itself. In that sense "*" is a form
of shorthand for "map".

In addition to the splatting syntax which drives iteration there is a sugar for
"filter" which allows strings/selectors to be placed inline in the pipe for use
as extended conditionals. When using this syntax place the ? directly after the
standard pipe symbol and before any trailing \* (splat) operator:

    a .|? b (pipe stdout and query it via b)
    a .|?* b (pipe stdout and query each item via b)

In this example "b" can be a regular expression or any other object
which implements the shell's filtering hook methods.

Redirects define values for stdin, stdout, and/or stderr relative to
a command. As such they define simple pipes where there is an implied
command setting/getting content on a specified object (usually via a
URI). The object side of the redirect does not have history or alias
expansion, it is mapped to a parameter which can subsequently undergo
variable, uri, and substitution processing at runtime.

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
it to the server. For example:

    a .>! b (redirect stdout and commit)

Tag (action) input lines (foo:bar, :bar, etc) are updated to their
XML equivalents, removing simple sugaring for XML.

    :clear <tsh:clear/>

// attribute parameters (named parameters) :source ref=blah
    
    <tsh:source ref="blah"/>

// "switch" parameters :lint -full

    <tsh:lint full="true"/>

// "identity" parameters html:checkbox --checked

    <html:checkbox checked="checked"/>

// positional parameters :lint a b c

    <tsh:lint argv="a b c"/>

All other lines (without pipe, redirect, or other split or tag
sugaring) are wrapped as simple command tags with text contained in
CDATA blocks.

    1+2 (simple command)

    <tsh:cmd><![CDATA[1+2]]></tsh:cmd>

NOTE that commands of this form will only execute when run via the
interactive tools. You cannot use commands of this form in pages or
other input content outside of the interactive command line for
security reasons (eval only works for the CLI).

Multiple commands and input can be mixed using semicolons as
statement terminators. Pipe and redirect symbols also act as
statement terminators. When processing content in this fashion block
constructs in JavaScript are treated as a single command tag to avoid
potential syntax errors from splitting a block-level construct such
as a function.

NOTE that these transforms are all compile time conversions. See
the TP.tsh.cmd type for processing specific to runtime processing
of shell input.

# Snippet Examples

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
