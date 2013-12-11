As developers we've always found it invaluable to have an interactive
command line we could use to support debugging and experimentation with
whatever language we were using, a workspace in Smalltalk terms.

One of the first things we built for TIBET was an interactive console
for evaluating JavaScript. Simply eval'ing JS is pretty limited though,
so over time we added shell features like aliases, history, variables,
substitutions, pipes, and redirection to make it easier to interact with
live applications directly from the console.

Pretty soon we found ourselves wanting a modular way to extend the shell's
command set. By that point we were starting to view tags as macros and we
realized with the right approach the entire system could be unified
using tags. The modern TSH was born.

### Shell Goals

The goals of the TSH are to support:

- interactive development and debugging of live applications,
- type-driven tag processing aligned with web components, and
- embedded expression processing for data binding, etc.

### Interactive Development

Interactive use of the TSH is enabled through the [TIBET
CLI](The-TIBET-Command-Line-(CLI\)) and its client-side counterpart the
[TIBET Console](The-TIBET-Console).

The concrete user interface of the CLI and Console differs due to
platform differences however in both environments the UI provides a
[REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)
interface allowing you to interact directly with the shell.

The shell operates on XML but, like most developers, we don't like typing
angle brackets and quotes much. TSH provides for sugared input much like
LESS, CoffeeScript, HAML, and Markdown do for their respective target
formats.

When you type:

```
:clear
```

you're really typing:

```
<tsh:clear />
```

When you type:

```
:test suite=TSH -stop
```

you're really typing:

```
<tsh:test suite="TSH" stop="true" />
```

In both cases the shell handles all the boilerplate for you, converting
your input into valid XML and then invoking execute() on the tag types
found in your input. (Note the ':' which appears to be a command prefix
is really the ':' used to separate a prefix and localname. The default
prefix for tags in the shell is `tsh`).

Why does the shell insist on XML? 

Because it lets you do this...

Put `<tsh:clear/>` in a page and associate it with some trigger such as
a button and you can clear the command line using nothing but markup. 

Take a moment to think about that. As you interact with the command line
you're interactively creating sequences of commands, scripts as it were,
which are ultimately expressable as tags and which can be used _without
alteration_ inside your UI.

### Type-Driven Tag Processing

The TSH is at the center of markup processing in TIBET.

Every page your application loads is effectively run through the shell as
if it were a script. To the TSH it _is_ a script; a script composed
of commands expressed in the form of tags.

As the shell reads each tag it looks for a matching type and invokes
methods on that type to render, awaken (become live in a Window), etc.
Attributes are treated as parameters, as is the node itself.

By running the TSH on your content each page or template is transformed
from dry markup into a living script file which can perform operations
far more complex than most templating engines are capable of. More
importantly, this logic remains encapsulated in reusable tag types.

##### Custom Tags

When you find repeating sequences in your applications, for example a
common header, footer, or widget across all your pages, you can quickly
factor that sequence in a reusable custom tag:

```
<example:header title="Hi!"/>
```

We can implement this via:

```
UIElement.addSubtype('example:header');

'example:header'.addTypeMethod('render', function(node) {
  return '<h1 t:tag="example:header">' +
    node.getAttribute('title') +
    '<hr/></h1>';
});
```

Here we've built a simple header which outputs an `h1` with an `hr`.
Note how everything is encapsulated related to the tag. We don't have to
worry about ids since TIBET can automatically associate elements with
events.

##### Custom CSS

For CSS we can leverage standard CSS syntax for namespaced elements via
the vertical bar (|). Our `example|header` rule will automatically
ensure that our header gets the right CSS. We don't have to invent
arbitrary classes.

```
/* style our custom tag */
example|header {
}

/* style the hr inside */
example|header hr {
}
```

When TIBET encounters UI tags during page or template processing it can
automatically ensure that the CSS for those tags is added to the page.
As always, standard methods on the tag type do what's right in the 80%
case, and you can override and customize to get the precise behavior
your custom tag requires.

##### ...or Custom Commands?

Earlier we pointed out that TSH commands are really just tags. The
converse is also true. Tags are TSH commands.

Using our `example:header` tag example I can type the following:

```
example:header title=Hi!
```

Thanks to the TSH desugaring process that becomes:

```
<example:header title="Hi!"/>
```

The TIBET Console, given that it is a web application with rendering
capability, executes UIElements by rendering them (thanks to the default
implementation of `execute` on UIElement...which you can override as
always).

In this case TIBET will render our tag for visual review directly in the
Console:

```
<h1 t:tag="example:header">Hi!<hr/></h1>
```
    
If I want to test the tag I can type:

```
:test example:header
```

In response, TIBET will run any unit tests found for the example:header
type. (Tests in TIBET are associated with types and their methods,
making it easy to check test coverage or to test a specific type or
method by messaging it.)

The real point is that thanks to the TSH there's really no difference
between a custom command and a custom tag...it's all just tag types
doing what is appropriate based on the methods invoked on them by the
TSH engine.

### Embedded Expression Processing

One more area where the TSH is leveraged is for runtime page actions.

We already discussed how TIBET processes your pages like scripts when
they initially load. During that initial load process the focus is on
transforming the page into renderable markup (or DOM nodes).

Once your page has loaded there are runtime operations which become
relevant. Perhaps the most important of these is [Data
Binding](TIBET-Data-Binding), tying your UI (views) to your data
(models).

TIBET uses TSH expressions as binding expressions, giving you full
access to the Shell in terms of URL resolution, object referencing,
piping, filtering, and redirection. A full discussion can be found in
the data binding documentation.

It's useful to keep in mind that, since tags are commands, any custom
tag you create can be invoked within a runtime expression. So you can
create advanced logic, embed it in a tag, and invoke it easily via the
shell at runtime.

### Objects, not Text

We've implied a bit of how the shell works but it's important to be
clear about one other feature of TSH.

The TSH is an _object shell_ in the sense that all content in the shell
is manipulated in object form, not string form. Methods on the objects
being manipulated help define the nature of the processing and the
ultimate output of each command.

When the Shell encounters a piece of text it does everything it can to
turn that text into an object of some type. Enter 2 and TIBET will
turn that into the Number 2, not the String '2'. The same
holds true for Booleans, RegExps, and other types.

When processing individual components of your input TIBET is always
looking for a type and trying to invoke methods on that type,
effectively using delegation to provide the real engine behind TSH
processing.

The TSH's delegation model coupled with TIBET's powerful OO system
provide an extensible engine you can leverage using common OO actions
such as subtyping, inheritance, and method overriding/overloading.

# TSH Usage
 
Input to the TSH can be provided in any form that ultimately leads to
either XML or sugared XML: a DOM node, an XML string, or a sugared
string. When TIBET can't produce a viable XML node it uses recognizers
to attempt to discern the type of input. If it looks like CSS TIBET will
try to wrap it in a `style` tag and process that. If it looks like
JavaScript TIBET will wrap it in a \<tsh:cmd\> tag. The goal is to
always find a tag type which can be used to assist the shell in parsing
and processing your input.

### Command Line Use

The TSH can be run at [the command line](The-TIBET-Command-Line-(CLI\))
using the `tsh` command installed with TIBET.

The trickiest part of command-line TSH is escaping the content you want to
run so native Unix or Windows command line processing doesn't interfere.
As a result the easiest way to run most TSH from the command line is to
put the TIBET shell commands into a file and run that.

The following example shows running the TSH as a command-line executable,
providing it with an input file named some\_script\_file.tsh:

``` 
$ tsh some_script_file.tsh  
``` 

When executing at the command line in this form the TSH can check for a .xml
file of the same name. If found, that's the expanded form, a form with all
sugaring/expansion already completed, making the operation more efficient.

### Console/IDE Use

TIBET's client-side tools integrate a [TIBET Console](The-TIBET-Console)
which gives you full TSH access.

Using the standalone Console or the embedded console provided by the
[TIBET IDE](The-TIBET-Immersive-Development-Environment-(IDE\)) you can
enter any valid TSH command and see the results immediately rendered in
the client.

These two client-side tools are central to developing in TIBET and in
getting the most out of the TIBET Shell.

### Instance-Based Use

When using the TSH from within a TIBET application you create an instance and
invoke it on raw input or an input source using the following approach:

```
var TSH = TP.require('tsh');
var tsh = TSH.construct();
var result = tsh.run(input);
```

You can provide environment/configuration settings to construct() to configure
your specific shell instance's operating parameters.

As mentioned earlier, `input` in the previous example can be anything
the shell can resolve into either plain or sugared XML form.

# TSH Syntax

From a syntax perspective a primary goal of TSH is to support native JavaScript.
As a result we decided to sugar TSH using characters that are either illegal in
JS or illegal in the context within which they appear in a TSH command line.

We obviously try to sugar things as much as possible so you don't have to deal
with the verbose syntax of XML very often, in fact most shell input looks like
normal JavaScript, but you can always enter it as strict XML. This is useful
since it means a CDATA block can always be used to escape tricky input.

### Unallocated Characters

The following characters are not part of the JS operator set, meaning they are
never valid in unquoted portions of JS source. That being the case we've used
them as primary tokens.

```
@ &commat;
```

Load/execute TSH script URL. This is analoguous to the Oracle command line's
use of @ as a way of loading a SQL file and running it. In our case however the
URL must reference a valid resource containing TSH input.

```
\ &bsol;
```

Escape character. Used to escape the first command character from shell
processing so you can enter lines starting with @ or other symbols which might
otherwise cause special processing to occur. Anywhere else on the command line
this symbol is handled by the responder itself as an escape of the character
which follows, just as in standard JavaScript.

```
` &grave;
```

Command substitution. If a command line includes unquoted backticks the contents
are extracted, processed, and the results are spliced back into the original
command before execution. This is similar to tcsh but is only performed when the
input is coming from an interactive user for security reasons.

NOTE: There is discussion of using this character in future versions of the
JavaScript language so its use may require prefixing, escaping, or other
adjustments once the new usage model has been finalized.

```
# &num;
```

Fragment/barename prefix. We use a leading # in standard URI fragment fashion
to allow easy references to elements within the current target document. A pipe
to one of these operators is very common.

### Unary Characters

The following characters are unary operators or valid as a leading
character in JavaScript but with rules that provided some opportunities
for use in TSH. We use them when they fit a pattern that wouldn't be
found in valid JS or in cases where they might be legal but are used so
infrequently in interactive operation that we require a leading \ to get
the default JS operation.

```
! &excl;
```

History prefix, imperative suffix. Equivalent to tcsh's normal history
prefixing, so !23 means event 23. Since ! (exclamation point) is legal JS
but not as an lvalue we require an escape if ! is used as the first character
of a line you wish to be evaluated as JavaScript rather than TSH.

```
~ &tilde;
```

Path prefix. This is TIBET's virtual URI prefix by default; While
tilde is valid JavaScript syntax for a ones-complement transformation
that transform isn't common or expected as an lvalue. To get TSH to treat a
start-of-line ~ as ones-complement you have to escape it.

```
. &period;
```

Path prefix, operator prefix. Used to delimit operators by placing a period
before the corresponding tcsh construct. For example, .| is a pipe in TSH. Also
used in path constructs since ../ and ./ aren't valid JS when found outside of a
quoted string.

### Binary/Trinary Characters

The following characters are valid operators but are binary or trinary in
nature so they are potentially useful when used as a leading or trailing
character since that wouldn't be valid JS.

```
/ &sol;
```

Used in conjunction with ~ and . for paths as in ~/foo, ./, or ../. In most
other cases presumed to be the intro to an inline RegExp instance
provided at least one additional / is found in the command line.

```
= &equals;
```

Used at the start of a pipe segment as sugar for the tsh:where tag, which serves
as a filter on content.

```
& &amp;
```

When prefixed (.&) this operator will pipe stderr rather than stdout. Also used
in certain combinations to signify that error data is flowing. Reserved as a
suffix for causing a command line to be forked into a worker thread.

```
% &percnt;
```

Job access. When used alone this lists the current Job instances which are
running. By listing them you can then kill off pending/pesky ones. When used as
a unary prefix to a number that job is listed.

```
^ &circ;
```

Used at start of line to perform simple RegExp replacements on prior command
line input. Similar to tcsh, but we also process trailing flags so ^foo^bar^g is
a global replace and ^foo^bar^i is case-insensitive.

```
? &quest;
```

Used at the start of a line to ask for help on what follows. so ?alias will
display help on the alias command. When added to a pipe symbol this signifies
filter() rather than transform() as the command to invoke on the object
which follows. Reserved for URI parameter syntax in other cases. 

```
$ $dollar;
```

${var} is used to specify that var should be looked up in the shell's list of
variables. Shell variables are set using :set var and can be viewed by entering
:set with no variable name. :unset removes them.

Note that unlike standard shells you must use bracketed notation for TSH shell
variables since $ is valid JS as part of an identifier, but it can only
be followed by a-z, A-Z, 0-9, and underscore in that form.

```
.< or .<<
```

Input redirection and 'here document' input. We modify these with a leading '.'
to keep parsing simpler between TSH and native JS.

```
.> or .>>
```

Output redirection, with and without append semantics. We modify these with a
leading '.' to keep parsing simpler between TSH and native JS.

```
.| Standard pipe.
```

Output from command preceding is piped to second command. We modify these with a
leading '.' to keep parsing simpler between TSH and native JS.

```
.|| or .&&
```

Conditional execution combinators. We modify these with a leading '.' to keep
parsing simpler between TSH and native JS.

```
* &ast;
```

Reserved for URI expansion.

```
: &colon;
```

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

With the previous set of characters at our disposal we then looked to
how we might leverage those characters to create more powerful
operators for the shell to leverage.

To simplify our tokenizer/parser operation we chose to prefix typical
UNIX shell symbols which are valid JS operators with a '.' period. As a
result UNIX's vertical bar pipe symbol of | becomes .| in TSH.

The following are TSH operators:

```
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

.<< XYZ               //  'here document'

.;                    //  pipe segment terminator (start new command)

.((  .))              //  nested tsh:script with new request
.{{  .}}              //  nested tsh:script with shared request
.[[  .]]              //  CDATA content sugar

<?  ?>                //  XML processing instruction
<![  ]]>              //  XML CDATA open and close
</  />                //  XML tag close operators
```

Most of the operators should seem familiar, particularly once you ignore
the leading '.', however the \* and ? are TSH-specific additions. We
cover these two new symbols and their impact on the standard pipe syntax
in the sections which follow.

### TSH Sugars

TSH sugaring is intended to eliminate the need for entering brackets,
quotes, or other syntax to identify tags and attribute values. That
means things like :clear ultimately become tsh:clear, input such as
`:source url=~code.js` becomes `tsh:source url="~code.js"`, etc. 

Typical command-line flag syntax using either a single or double dash
prefix also sugar into attribute forms. Using -xyz becomes xyz="true"
while --xyz becomes xyz="xyz", making it easy to add attributes to tags
quickly. (Note that we do not support attributes without values per the
XML standard so -xyz does not simply add "xyz" without a value.)

Tag input lines (foo:bar, :bar, etc) are seen as their XML equivalent:

```
:clear  =>  <tsh:clear/>
```

Attribute parameters (named parameters) are quoted:

```
:source ref=blah  =>  <tsh:source ref="blah"/>
```

Switch parameters are expanded/quoted:

```
:lint -full  =>  <tsh:lint full="true"/>
```

Identity parameters are expanded/quoted:

```
html:checkbox --checked  =>  <html:checkbox checked="checked"/>
```

Positional parameters are placed in an argv attribute:
 
```
:lint a b c  =>  <tsh:lint argv="a b c"/>
```

### TSH Recognizers

One of the things which makes TSH powerful is the focus on objects and
types rather than strings. A perfect example of this is how the TSH
handles URLs.

Imagine typing the following into a typical JavaScript console:

```
http://www.google.com 
```

It's not a string since there are no quotes and it's clearly not valid,
executable, JavaScript. The typical JavaScript console will throw an
exception.

To the TSH however, that is a URL clear and simple, and the result of
typing that into a TSH command line is that the content of that URL is
accessed and displayed using the shell's default formatter.

The TSH performs conversions such as these using what you might call
recognizers, methods on String any other types intended to help the
TSH find the best type to leverage when processing a command.

The TSH also recognizes CSS, HTML, XML and a number of other content
types which help it to do what you intend without forcing too much
syntax on you.

# Summary

Hopefully this document has given you a good introduction into the
purpose behind the Shell, the basic ways in which it can be leveraged,
and the core syntax.

For examples of how to leverage the Shell in your development see our
[Scripting](TIBET-Scripting) documentation.

