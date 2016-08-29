As developers we've always found it invaluable to have an interactive command
line we could use for debugging and experimentation - a 'workspace' in Smalltalk
terms.

One of the first things we built in JavaScript was an interactive console for
evaluating JavaScript; nothing else existed circa 1997 ;). Simply eval'ing JS is
pretty limited though, so over the intervening years we added features like
history, aliases, variables, etc.

Eventually we found ourselves wanting a way to extend the shell's command set.
By that point we were starting to view tags as macros and we realized the
entire system could be unified via smart tags. The modern TSH was born.

What started out as a simple JavaScript evaluator has evolved into a powerful
way to script applications. Since TSH commands are just tags you can embed them
in applications, trigger them from your UI or code, and add your own commands.

TSH recognizes URLs as first-class objects and includes pipe and redirection
support that handles async operations seamlessly. Imagine telling your
application to load a table with employee data as simply as:

```
~/api/employee.json .| $_.sort() .| 'html:table' .> #empTable
```

Welcome to TSH.


### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Powerful object-oriented scripting with a constrained command set via tags.
- Access data via URL, pipe it, filter it, transform it, and redirect it to UI.
- Seamless integration with application code by embedding command tags.
- Fully-integrated with the <a target="_blank" href="TIBET-Command-Line">TIBET
  CLI</a>. Access TSH from CLI and vice versa.
- Easily extensible using a common development paradigm -- custom tags.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [Subject Cookbook](#cookbook)

---

<a name="tl" href="#"></a>
## tl;dr

Summary...

---
<img alt="TIBET {{title}}" src="./images/{{title}}_overview.png"/>
---
<div width="100%" align="center">{{title}} Overview</div><br/>

Restate advantages

---

<a name="cookbook" href="#"></a>
## Subject Cookbook

















================================================================================

================================================================================



# NOTE: This document needs review and may contain old concepts, commands, syntax and capabilities!

## TSH Concepts


The shell operates on XML but, like most developers, we don't like typing angle
brackets and quotes much. TSH provides for sugared input much like LESS,
CoffeeScript, HAML, and Markdown do for their respective target formats.

When you type:

```bash
:clear
```

you're really typing:

```xml
<tsh:clear/>
```

When you type:

```bash
:test suite=TSH -stop
```

you're really typing:

```xml
<tsh:test suite="TSH" stop="true"/>
```

In both cases the shell handles all the boilerplate for you, converting your
input into valid XML and then invoking execute() on the tag types found in your
input. (Note the `:` which appears to be a command prefix is really the `:` used
to separate a prefix and localname. The default prefix for tags in the shell is
`tsh`).

Why does the shell insist on XML?

Because it lets you do this...

Put `<tsh:clear/>` in a page and associate it with some trigger such as a button
and you can clear the command line using nothing but markup.

Take a moment to think about that. As you interact with the command line you're
interactively creating sequences of commands, scripts as it were, which are
ultimately expressable as tags and which can be used _without alteration_
inside your UI.

### Type-Driven Tag Processing

The TSH is at the center of markup processing in TIBET.

Every page your application loads is effectively run through the shell as if it
were a script. To the TSH it _is_ a script; a script composed of commands
expressed in the form of tags.

As the shell reads each tag it looks for a matching type and invokes methods on
that type to render, awaken (become live in a Window), etc. Attributes are
treated as parameters, as is the node itself.

By running the TSH on your content each page or template is transformed from dry
markup into a living script file which can perform operations far more complex
than most templating engines are capable of. More importantly, this logic
remains encapsulated in reusable tag types.

##### Custom Tags

When you find repeating sequences in your applications, for example a common
header, footer, or widget across all your pages, you can quickly factor that
sequence in a reusable custom tag:

```xml
<example:header title="Hi!"/>
```

We can implement this via:

```js
TP.core.UIElement.defineSubtype('example:header');

TP.example.header.Type.defineMethod('render', function(node) {
  return '<h1 t:tag="example:header">' +
    node.getAttribute('title') +
    '<hr/></h1>';
});
```

Here we've built a simple header which outputs an `h1` with an `hr`. Note how
everything is encapsulated related to the tag. We don't have to worry about ids
since TIBET can automatically associate elements with events.

##### Custom CSS

For CSS we can leverage standard 'CSS3 Namespace' syntax for namespaced elements
via the vertical bar (`|`). Our `example|header` rule will automatically ensure
that our header gets the right CSS. We don't have to invent arbitrary CSS
classes.

```css
/* style our custom tag */
example|header {
}

/* style the hr inside */
example|header hr {
}
```

When TIBET encounters UI tags during page or template processing it can
automatically ensure that the CSS for those tags is added to the page. As
always, standard methods on the tag type do what's right in the 80% case, and
you can override and customize to get the precise behavior your custom tag
requires.

##### ...or Custom Commands?

Earlier we pointed out that TSH commands are really just tags. The converse is
also true. Tags are TSH commands.

Using our `example:header` tag example you can type the following:

```bash
example:header title=Hi!
```

Thanks to the TSH desugaring process that becomes:

```xml
<example:header title="Hi!"/>
```

The TIBET Console, given that it is a web application with rendering capability,
executes instances of `TP.core.UIElement`s by rendering them (thanks to the
default implementation of `execute` on `TP.core.UIElement`... which you can
override as always).

In this case TIBET will render our tag for visual review directly in the
Console:

```xhtml
<h1 t:tag="example:header">Hi!<hr/></h1>
```

If I want to test the tag I can type:

```bash
:test example:header
```

In response, TIBET will run any unit tests found for the `example:header` type.
(Tests in TIBET are associated with types and their methods, making it easy to
check test coverage or to test a specific type or method by messaging it.)

The real point is that thanks to the TSH there's really no difference between a
custom command and a custom tag... it's all just tag types doing what is
appropriate based on the methods invoked on them by the TSH engine.

### Embedded Expression Processing

One more area where the TSH is leveraged is for runtime page actions.

We already discussed how TIBET processes your pages like scripts when they
initially load. During that initial load process the focus is on transforming
the page into renderable markup (or DOM nodes).

Once your page has loaded there are runtime operations which become relevant.
Perhaps the most important of these is [Data Binding](TIBET-Data-Binding),
tying your UI (views) to your data (models).

TIBET uses TSH expressions as binding expressions, giving you full access to the
Shell in terms of URL resolution, object referencing, piping, filtering, and
redirection. A full discussion can be found in the data binding documentation.

It's useful to keep in mind that, since tags are commands, any custom tag you
create can be invoked within a runtime expression. So you can create advanced
logic, embed it in a tag, and invoke it easily via the shell at runtime.

### Objects, not Text

We've implied a bit of how the shell works but it's important to be clear about
one other feature of TSH.

The TSH is an _object shell_ in the sense that all content in the shell is
manipulated in object form, not string form. Methods on the objects being
manipulated help define the nature of the processing and the ultimate output of
each command.

When the Shell encounters a piece of text it does everything it can to turn that
text into an object of some type. Enter 2 and TIBET will turn that into the
Number `2`, not the String `'2'`. The same holds true for Booleans, RegExps, and
other types.

When processing individual components of your input TIBET is always looking for
a type and trying to invoke methods on that type, effectively using delegation
to provide the real engine behind TSH processing.

The TSH's delegation model coupled with TIBET's powerful OO system provide an
extensible engine you can leverage using common OO actions such as subtyping,
inheritance, and method overriding/overloading.

# TSH Usage

Input to the TSH can be provided in any form that ultimately leads to either XML
or sugared XML: a DOM node, an XML string, or a sugared string. When TIBET can't
produce a viable XML node it uses recognizers to attempt to discern the type of
input. If it looks like CSS TIBET will try to wrap it in a `<style
type="text/css">` tag and process that. If it looks like JavaScript TIBET will
wrap it in a `\<tsh:cmd\>` tag. The goal is to always find a tag type which can
be used to assist the shell in parsing and processing your input.

### Command Line Use

The TSH can be run at [the command line](TIBET-Command-Line) using
the `tsh` command installed with TIBET.

The trickiest part of command-line TSH is escaping the content you want to run
so native Unix or Windows command line processing doesn't interfere. As a result
the easiest way to run most TSH from the command line is to put the TIBET shell
commands into a file and run that.

The following example shows running the TSH as a command-line executable,
providing it with an input file named `some\_script\_file.tsh`:

```bash
tsh some_script_file.tsh
```

When executing at the command line in this form the TSH can check for a .xml
file of the same name. If found, that's the expanded form, a form with all
sugaring/expansion already completed, making the operation more efficient.

### Console/IDE Use

TIBET's client-side tools integrate a [TIBET Console](TIBET-Console) which
gives you full TSH access.

Using the standalone Console or the embedded console provided by the
[Sherpa&trade;](TIBET-Sherpa) you can enter any valid TSH command and see
the results immediately rendered in the client.

These two client-side tools are central to developing in TIBET and in getting
the most out of the TIBET Shell.

### Instance-Based Use

When using the TSH from within a TIBET application you create an instance and
invoke it on raw input or an input source using the following approach:

```js
var TSH = TP.require('tsh');
var tsh = TSH.construct();
var result = tsh.run(input);
```

You can provide environment/configuration settings to construct() to configure
your specific shell instance's operating parameters.

As mentioned earlier, `input` in the previous example can be anything the shell
can resolve into either plain or sugared XML form.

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

```html
@ &commat;
```

Load/execute TSH script URL. This is analoguous to the Oracle command line's use
of @ as a way of loading a SQL file and running it. In our case however the URL
must reference a valid resource containing TSH input.

```html
\ &bsol;
```

Escape character. Used to escape the first command character from shell
processing so you can enter lines starting with `@` or other symbols which might
otherwise cause special processing to occur. Anywhere else on the command line
this symbol is handled by the responder itself as an escape of the character
which follows, just as in standard JavaScript.

```html
` &grave;
```

Command substitution. If a command line includes unquoted backticks the contents
are extracted, processed, and the results are spliced back into the original
command before execution. This is similar to tcsh but is only performed when the
input is coming from an interactive user for security reasons.

NOTE: There is discussion of using this character in future versions of the
JavaScript language so its use may require prefixing, escaping, or other
adjustments once the new usage model has been finalized.

```html
# &num;
```

Fragment/barename prefix. We use a leading `#` in standard URI fragment fashion
to allow easy references to elements within the current target document (i.e.
the current 'ui canvas'). A pipe to one of these operators is very common.

### Unary Characters

The following characters are unary operators or valid as a leading character in
JavaScript but with rules that provided some opportunities for use in TSH. We
use them when they fit a pattern that wouldn't be found in valid JS or in cases
where they might be legal but are used so infrequently in interactive operation
that we require a leading \ to get the default JS operation.

```html
! &excl;
```

History prefix, imperative suffix. Equivalent to tcsh's normal history
prefixing, so `!23` means 'event 23'. Since `!` (exclamation point) is legal JS
but not as an lvalue we require an escape if `!` is used as the first character
of a line you wish to be evaluated as JavaScript rather than TSH.

```html
~ &tilde;
```

Path prefix. This is TIBET's virtual URI prefix by default; While tilde is valid
JavaScript syntax for a ones-complement transformation that transform isn't
common or expected as an lvalue. To get TSH to treat a start-of-line ~ as
ones-complement you have to escape it.

```html
. &period;
```

Path prefix, operator prefix. Used to delimit operators by placing a period
before the corresponding tcsh construct. For example, `.| `is a pipe in TSH.
Also used in path constructs since `../` and `./` aren't valid JS when found
outside of a quoted string.

### Binary/Trinary Characters

The following characters are valid operators but are binary or trinary in nature
so they are potentially useful when used as a leading or trailing character
since that wouldn't be valid JS.

```html
/ &sol;
```

Used in conjunction with `~` and `.` for paths as in `~/foo`, `./`, or `../`. In
most other cases presumed to be the intro to an inline RegExp instance provided
at least one additional `/` is found in the command line.

```html
= &equals;
```

Used at the start of a pipe segment as sugar for the `tsh:where` tag, which
serves as a filter on content.

```html
& &amp;
```

When prefixed (`.&`) this operator will pipe stderr rather than stdout. Also
used in certain combinations to signify that error data is flowing. Reserved as
a suffix for causing a command line to be forked into a worker thread.

```html
% &percnt;
```

Job access. When used alone this lists the current Job instances which are
running. By listing them you can then kill off pending/pesky ones. When used as
a unary prefix to a number that job is listed.

```html
^ &circ;
```

Used at start of line to perform simple RegExp replacements on prior command
line input. Similar to tcsh, but we also process trailing flags so `^foo^bar^g`
is a global replace and `^foo^bar^i` is case-insensitive.

```html
? &quest;
```

Used at the start of a line to ask for help on what follows. so `?alias` will
display help on the alias command. When added to a pipe symbol this signifies
`filter()` rather than `transform()` as the command to invoke on the object
which follows. Reserved for URI parameter syntax in other cases.

```html
$ $dollar;
```

A `${var}` is used to specify that var should be looked up in the shell's list
of variables. Shell variables are set using `:set var` and can be viewed by
entering the `:set` command with no variable name. `:unset` removes them.

```html
.< or .<<
```

Input redirection and 'here document' input. We modify these with a leading `.`
to keep parsing simpler between TSH and native JS.

```html
.> or .>>
```

Output redirection, with and without append semantics. We modify these with a
leading `.` to keep parsing simpler between TSH and native JS.

```html
.| Standard pipe.
```

Output from command preceding is piped to second command. We modify these with a
leading `.` to keep parsing simpler between TSH and native JS.

```html
.|| or .&&
```

Conditional execution combinators. We modify these with a leading `.` to keep
parsing simpler between TSH and native JS.

```html
* &ast;
```

Reserved for URI expansion.

```html
: &colon;
```

Namespace qualifier. When a command is entered it is always checked for a `:` to
determine whether a command is being entered or native JS.

This is a 'word modifier' if used in a history or variable substitution as in
`#3:2` which would refer to the third word in event #3.

If the first word in a statement has a colon (`:`) then that word is taken as
the tag/command name. The named tag is looked up and provided with the attribute
values from the statement. A leading `:` simply defaults the local tag name to
be in the current namespace (set via the TSH command line). The default shell
namespace is tsh so `:clear` is actually shorthand for `tsh:clear`.

### TSH Operators

With the previous set of characters at our disposal we then looked to how we
might leverage those characters to create more powerful operators for the shell
to leverage.

To simplify our tokenizer/parser operation we chose to prefix typical UNIX shell
symbols which are valid JS operators with a period (`.`). As a result UNIX's
vertical bar pipe symbol of `|` becomes `.|` in TSH.

The following are TSH operators:

```bash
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

Most of the operators should seem familiar, particularly once you ignore the
leading `.`, however the `\*` and `?` are TSH-specific additions. We cover these
two new symbols and their impact on the standard pipe syntax in the sections
which follow.

# Basic Processing

### Desugaring

TSH sugaring is intended to eliminate the need for entering brackets, quotes, or
other syntax to identify tags and attribute values. That means things like
`:clear` ultimately become `tsh:clear`, input such as `:source src=~code.js`
becomes `tsh:source src="~code.js"`, etc.

Typical command-line flag syntax using either a single or double dash prefix
also sugar into attribute forms. Using `-xyz` becomes `xyz="true"` while `--xyz`
becomes `xyz="xyz"`, making it easy to add attributes to tags quickly. (Note
that we do not support attributes without values per the XML standard so `-xyz`
does not simply add "xyz" without a value.)

Tag input lines (`foo:bar`, `:bar`, etc) are seen as their XML equivalent:

```xml
:clear  =>  <tsh:clear/>
```

Attribute parameters (named parameters) are quoted:

```xml
:source ref=blah  =>  <tsh:source ref="blah"/>
```

Switch parameters are expanded/quoted:

```xml
:lint -full  =>  <tsh:lint full="true"/>
```

Identity parameters are expanded/quoted:

```xml
html:checkbox --checked  =>  <html:checkbox checked="checked"/>
```

Positional parameters are placed in an `argv` attribute:

```xml
:lint a b c  =>  <tsh:lint argv="a b c"/>
```

### TSH Recognizers

One of the things which makes TSH powerful is the focus on objects and types
rather than strings. A perfect example of this is how the TSH handles URLs.

Imagine typing the following into a typical JavaScript console:

```bash
http://www.google.com
```

It's not a string since there are no quotes and it's clearly not valid,
executable, JavaScript. The typical JavaScript console will throw an exception.

To the TSH however, that is a URL clear and simple, and the result of typing
that into a TSH command line is that the content of that URL is accessed and
displayed using the shell's default formatter.

The TSH performs conversions such as these using what you might call
recognizers, methods on String any other types intended to help the TSH find
the best type to leverage when processing a command.

The TSH also recognizes CSS, HTML, XML and a number of other content types which
help it to do what you intend without forcing too much syntax on you.

### Command Rewriting

Like the TCSH on which it was modeled, the TSH includes features such as alias,
history, variable, and command substitution. The TSH also adds markup and URI
rewriting which assist with certain browser-specific operations. All of these
features rely on command rewriting -- processing which occurs before your input
is evaluated by the JavaScript interpreter.

##### Order of operations

Rewriting in the TSH occurs in the following order:

```js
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

Prefix processing takes care of any leading `@`, `:`, `*` or other prefix
aliases and updates the command request as needed. If the `*` prefix is found no
other processing takes place and the command input is passed along for
evaluation.

See :help prefixes for more information.

##### Suffix processing

Suffix processing removes the suffix text from the command and updates flags on
the command request which control execution. This includes the fork (`&`) and
execute (`!`) flags which control how soon a command is evaluated – if at all.

See `:help suffixes` for more information.

##### History ^ processing

Like UNIX shells, the syntax `^foo^bar` will cause the prior command line's
references to foo to be replaced with bar. In TIBET this syntax can be expanded
using the regular expression flags `g` or `i` as in `^foo^bar^gi` to make the
replacement global and case-insensitive. This is essentially a form of history
processing since it operates on the last command input text.

See `:help history` for more information.

##### History \# processing

History events using a `#` prefix are processed next. These may occur at any
location on the command line and follow the standard rules for UNIX history
events. History events follow the form `#N:W` where `N` is a history event index
and `W` is a word index (where word indexing starts with 0).

When enclosed in single quotes no substitution is performed. When enclosed in
double quotes substitution proceeds as normal. When the `#` isn’t followed by a
number, `+`, or `–` it is ignored.

See `:help history` for more information.

##### Alias substititution

The shells support simple command aliasing where the first word of any input is
checked for an alias definition. Alias definitions can be made recursively so
exercise care in their definition. The final result of alias translation is
substituted for the alias within the command line.

See `:help alias` for more information.

##### Variable substitution

The various shells support variable definition much like the UNIX shells. You
can use the set command to set a variable, or display variable values. You can
replace content in a command line with the value of a variable using the syntax
`${VARNAME}` where VARNAME is the case-sensitive name of the variable you want
to use. Note that, like UNIX shells, you can use the `$VARNAME` syntax. But just
like a UNIX shell, in the cases where you would need to disambiguate between a
`$`-ized JS variable and a shell variable, you should include the `{` and `}` to
refer to the shell variable.

When enclosed in single quotes no substitution is performed. When enclosed in
double quotes substitution proceeds as normal.

##### Command substitution

Command substitution is a powerful feature that lets you inject the results of
one command into the text of another. TIBET's syntax for this operation matches
that of UNIX shells, using the 'backtick' or accent grave character.

!!! TODO !!! We don't do this anymore. Need proper examples.

Don't forget to include external quotes when you need to replace a portion of a
string in context. For example, if you want to set a window location to a file
using a relative path you might enter:

```js
window.location="`uri('~/TIBET-INF/help/TPShell/substitutions.html').getLocation()`";
```

Note that the preceding command would not work properly without the enclosing
double quotes. As another example, here's how you would use the shell's ability
to expand paths to create a new TPURI for the `alias.html` help file:

```js
myuri=uri("`this.expandPath('~/TIBET-INF/help/TPShell/alias.html')`")!
```

!!! END TODO !!!

When enclosed in single quotes no substitution is performed. When enclosed in
double quotes substitution proceeds as normal.

##### Markup rewriting

The shell recognizes content which starts with `<` and ends with `>` as markup.
Markup strings are processed using TIBET’s tag processing machinery so you can
test tag sets via the console. See the documentation on
[tag processing](TIBET-Tag-System.md) for more information on content
processing in TIBET.

##### URI rewriting

Whenever you enter something TIBET recognizes as a URI into the system TIBET
will attempt to resolve that URI in a way that’s consistent with how the browser
might resolve it. That’s fine for many situations, but it doesn’t do much to
reduce typing of complex URI strings. To help with this problem the shells
support an `xml:base` command which defines the current base URI to use when
resolving relative paths. By default this is set to ensure browser-compatible
behavior.

# Pipes And Redirects

Specific pipe syntax examples include:

```bash
a .| b (pipe stdout)
a .& b (pipe stderr)
a .|& b (pipe stdout and stderr)

a .|| b (conditional pipe [if lvalue fails])
a .&& b (conditional pipe [if lvalue succeeds])
```

TSH only works on objects. When the shell sees a command such as `a .| b` it
will split the line into `a`, `.|`, and `b`. The line will then be conceptually
interpreted as `b.tshTransform(a)`.

```bash
a .| b   =>   b.tshTransform(a);
```

The result of this conceptual rewrite is that you can see that both 'a' and 'b'
must resolve to objects for the command to succeed.

You can also infer from this conceptual transformation that all pipe and
redirection symbols in TSH ultimately are sugar for a method name that all
objects used in a shell command must implement.

NOTE that for a number of reasons commands are NOT actually transformed into
such simplified method call forms, but it is a useful way of working through
what the shell is conceptually doing with your input.

### Splatted (\*) Pipes

For non-conditional pipe operators you can add a trailing `*` (splat) operation
to tell the pipe that you want to iterate across a collection rather than pass
the collection as the input value. An example might be:

```bash
a .|* b
```

In this example, assuming `a` was an Array, `b` will be invoked on the items of
the array one at a time rather than the Array itself. The rewrite for a splatted
pipe would conceptually resemble:

```bash
foreach(i in a) { b.tshTransform(i) };
```

Again, this specific translation is NOT how the shell actually works, but it is
useful in explaining how different pipe operators function.

### Query (?) Pipes

In addition to the splatting syntax which drives iteration there is a sugar for
filtering which allows strings/selectors to be placed inline in the pipe. When
using this syntax place the `?` directly after the standard pipe symbol and
before any trailing `*` (splat) operator:

```bash
a .|? b
```

This operation conceptually results in:

```bash
b.tshFilter(a);
```

Adding a splat changes things into an iteration variant:

```bash
a .|?* b
```

Results in:

```bash
foreach(i in a) { b.tshFilter(i) }
```

As you can imagine, filtering is a lot more interesting when combined with
splatting since it's a powerful way to work on a collection.

### Redirections

Redirects define values for stdin, stdout, and/or stderr relative to a segment.
As such they define simple pipes where there is an implied command
setting/getting content on a specified object (usually via a URI).

```bash
a .< b (redirect stdin w/getContent)
a .<! b (redirect stdin w/getContent and force refresh)

a .<< (here document...read block as input)

a .> b (redirect stdout w/setContent)
a .&> b (redirect stderr w/setContent)
a .>& b (redirect stdout and stderr w/setContent)

a .>> b (redirect stdout w/addContent)
a .&>> b (redirect stderr w/addContent)
a .>>& b (redirect stdout and stderr w/addContent)
```

For redirects you can also add a trailing `!` (commit) symbol which tells TIBET
that you want the data to be flushed from the local in-browser cache to the file
system, local storage or remote server. In other cases the data simply updates
the local URI cache content but doesn't send it to the server.

For example:

```bash
a .>! b (redirect stdout and commit)
```

One thing that is different about TSH is that there's no limit on the direction
of pipes in a command line. For example, the following is legal in TSH:

```bash
$FOO .< $BAR .> $BAZ;
```

The conceptual conversion here is clearly viable:

```bash
$BAZ.setContent($FOO.setContent($BAR));
```

Input redirections are processed first, followed by output redirections, which
allows the TSH to support more complex pipe constructions in a consistent
fashion.

### Multiple Commands (Statement Terminators)

Multiple commands and input can be mixed using `.;` as command terminator:

```bash
a .| b .> $X .; $X .|?* /foo/ .> $Y
```

In this sequence the shell will process the first 3-part script as an
independent command for purposes of history etc. The second segment which
filters `$X` into `$Y` will run after the first command completes.

When processing content in this fashion block constructs in JavaScript are
treated as a single command tag to avoid potential syntax errors from splitting
a block-level construct such as a function.

### Raw JavaScript

Raw JavaScript is wrapped as simple command tags with text contained in CDATA
blocks.

```xml
1 + 2  =>  <tsh:cmd><![CDATA[1 + 2]]></tsh:cmd>
```

NOTE that commands of this form will only execute when run via the interactive
tools. You cannot use commands of this form in pages or other input content
outside of the interactive command line for security reasons (eval only works
for the CLI).

### Asynchronous Pipes

Having a separate header for Asynchronous Pipes might imply that there's
something special and complicated about how you handle asynchronous code in TSH.

Psych! :)

Async 'just works' in TSH. No callback functions, no signal observation, nada.
Type in what you need and the TSH does the rest. Rather than having to write an
AJAX call and provide a callback you can do something trivial like:

```bash
jsonp://ajax.googleapis.com/ajax/services/search/web q=football v=1.0 .> gooData
```

JSONP is an asynchronous protocol, but that doesn't bother the shell. The URL
data will be accessed and the result placed in the variable specified without
any need for JavaScript coding.

# Summary

Hopefully this document has given you a good introduction into the purpose
behind the Shell, the basic ways in which it can be leveraged, and the core
syntax.

For examples of how to leverage the Shell in your development see
[TIBET Scripting](TIBET-Scripting).

