# Overview

The TIBET Tag Library or "taglib" is a set of common tags provided with TIBET,
a "stdlib" for the TIBET Shell to process, if you will.

There are two basic types of tags in TIBET:

- UI tags - Tags whose primary purpose is to generate and manage UI elements.
- Action tags - Tags whose primary purpose is to invoke application logic.

# UI Tags

UI tags serve a dual purpose in TIBET, serving as translators of their macro
representation into a final rendering format, and as controllers for runtime
events occuring with respect to that rendered form.

During translation, which occurs before any UI is placed in a window, methods
on the tag types are invoked to transform the tag into its window-compatible
representation. 

At runtime, unless overridden by an explicit controller specification, the tag
type is used as the default controller type for the rendered UI elements.

A simple example of a UI tag would be a hello tag:

<pre>
    <example:hello/>        => <h1>hello world</h1>
</pre>

To implement this tag fully we'd use the following code:

<pre>
'example:'.addSubtype('hello');

'example:hello'.addTypeMethod('transform', function(node) {
    return '\<h1 t:tag="example:hello">hello world</h1>';
});
</pre>

Note that in our code sample we keep the original tag name as an attribute
(t:tag) which tells us this H1 tag originated as an example:hello tag. This
"backreference" is useful when you have runtime logic you want to associate.

Let's say we want our hello tag to respond to click events with an alert(). We
can implement the handler easily by following TIBET's naming convention:

<pre>
'example:hello'.addTypeMethod('onClick', function(node) {
    alert('Hello!');
});
</pre>

Now we have an example:hello tag we can use in any page, in any application. If
we decide we need to alter the functionality of our tag we change it in one
place, the type definition, and our entire application updates automatically.

### Common UI Tags

A core part of the taglib, but one we don't define explicitly tag by tag, is the
built-in support for all HTML and SVG tags. These tags all have types in TIBET.
We focus here on the tags which aren't found in HTML5, but which are consistent
representations of widgets most applications require.

##### UI Chrome Tags

The "chrome tags" are core tags for "desktop" application framing. The key tags
in this set include:

- menubar - display for multiple, potentially hierarchical, menu items.
- toolbar - display of tools, buttons tied to action tags typically.
- statusbar - display of application state, flags, etc.

##### UI Widget Tags

- tabset - display one panel from a set of panels.
- dialog - common alert, confirm, prompt framing.
- drawer - sliding panel widget, common in TIBET UI :)
- progress - busy, percent-complete, etc.

##### Data Structure Tags

The "data structure tags" are core tags for displaying common data structures
including lists, tables, and key/value pairs of various forms. The key tags in
this set include:

- list - Array: typically flat arrays.
- dict - Hash: typically single key/value pair depth.
- tree - Hash of Hashes: nested key/value pairs.
- grid - Array of Arrays: nested row/column data.
- treegrid - Hash of Array of Array: "grouped" grid data.

# Action Tags

Action tags have a singular purpose: to provide a markup-based "hook" to program
functionality. Action tags are not required to transform their representation so
they rarely implement a 'transform' method as most UI tags do. Instead, they
often implement a 'run' method which is invoked any time the tag is activated.

A simple example of an action tag might be:

<pre>
<example:alert text="Hello!"/>
</pre>

To implement this tag fully we'd use the following code:

<pre>
'example:'.addSubtype('alert');

'example:alert'.addTypeMethod('run', function(node) {
    alert(node.getAttribute('text'));
});
</pre>

Note that we can use the specific tag's DOM node, provided as a parameter, to
get access to the tag's attribute data, etc.

### Common Action Tags

##### Logic Tags

Logic tags are tags whose processing simulates that of standard program logic,
usually in support of templating-like functionality. Key tags in this set
include:

- tsh:if - Process child content if a test passes. Works with else/elseif tags.
- tsh:unless - Process child content if a test fails.
- tsh:while - Process child content while a test passes.
- tsh:for - Process child content a specified number of times.
- tsh:each - Process child content once for each item of a collection.

Note that the logic tags are part of the TSH command set.

##### Debug tags

Debug tags are tags which are useful for injecting debugging, logging, or
tracing activity into a page. These tags are often found nested within logic
tags which control when they are processed/active. Key tags in this set include:

- log:trace
- log:info
- log:warn
- log:error
- log:fatal
- log:stack
- log:system
- debug:break

##### State tags

State tags are tags related to current application state and/or configuration.
Key tags in this set include:

- cfg:get - Get the value of a configuration flag.
- cfg:set - Set a configuration flag.
- env:get - Get the value of an environment flag (set via sniffer).
- state:set - Set the current state within a state machine context.
- state:get - Get the current state within a state machine context.

##### TSH Tags

We won't list them all here, but all tags built specifically to support commands
in the TSH are also part of the basic taglib. Some examples include:

- tsh:cmd
- tsh:script
- tsh:uri

The tag library is expected to grow extensively over time. The primary
clearinghouse for new tags and tag sets is the TIBET [Tag
Store&trade;](wiki/The-TIBET-Tag-Store).
