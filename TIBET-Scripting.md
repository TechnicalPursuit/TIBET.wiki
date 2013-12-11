TIBET's Shell, coupled with the CLI and Console, let you approach
development in an entirely new way.

!!! TODO !!!

Goals:

!!! TODO !!!


# Object Resolution

!!! TODO !!!


# Standard Recognizers

!!! TODO !!!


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




