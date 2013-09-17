The TIBET Tag Library or "taglib" is a set of common tags provided with TIBET,
a "stdlib" for the TIBET Shell to process, if you will.


# What Is A Tag?

A tag in TIBET is a collection of logic specific to particular markup. When your
application loads a page TIBET reads your markup and looks for matching types to
handle interactions with that markup.

The two most common interactions are requests to 'render' and 'awaken', which
correspond to requests to produce HTML for display and to do any post-rendering
work once the HTML is in a window. Those events are appropriate for tags which
are UI-centric, but not all tags are focused on display, at least not in TIBET.


# Tag Classifications

There are three basic classifications of tags in TIBET:

- UI tags - Tags whose primary purpose is to generate and manage UI elements.
- Action tags - Tags whose primary purpose is to trigger application logic.
- Info tags - Tags whose primary purpose is to provide metadata.

### UI Tags

UI tag types serve a dual purpose in TIBET, serving as translators of their 
macro representation into a final rendering format, and as controllers for
runtime events occuring with respect to that rendered form. The split between
different states/phases such as "compile time" and "runtime" is managed by the
tag type. Typically, compile time operations are type methods and runtime
operations are instance methods. This split is made possible in part by
TIBET's enhanced OO infrastructure which allows types to inherit
properties and behavior, not just their instances.

During translation, which occurs before any UI is placed in a window, methods
on the tag types are invoked to transform the tag into its window-compatible
representation. These may produce HTML, but they can also produce SVG or other
visual representations based on the nature of the target "canvas".

At runtime, unless overridden by an explicit controller specification,
the tag type is used as the default controller type for the rendered UI
elements. Any matching event handler invocations are processed by the 
type, which can determine when and if to create a new instance to manage
the processing. Many types handle things themselves as "singletons".

A simple example of a UI tag would be a 'hello world' tag:

    <example:hello/>

While we've left out the namespace declaration here our tag uses an 'example'
prefix and has a local name of 'hello'. Presumbly the simplest implementation of
such a tag's rendering handler would write out some native HTML of the form:

    <h1>hello world</h1>

##### Tag Creation

To create this tag in TIBET we might use the following code:

    'example:'.addSubtype('hello');

To go along with our new tag type we can leverage the 'render' method
which will ultimately convert our tag in a couple of ways.

##### Tag Rendering

We could create a file in the tag "bundle" (a default directory containing 
tag-related resources) with the name example\_hello.{view\_engine} where the
extension {view\_engine} is replaced with whatever templating engine you have
configured. For example, we might use handlebars with example\_hello.hb:

    <h1 t:tag="{{this.tagname}}">hello world</h1>

The default render() method looks for a template file in the tag's
bundle since this encourages better reuse and maintainability.

You can also override the 'render' method directly and return the result:

    'example:hello'.addTypeMethod('render', function(node) {
        return '<h1 t:tag="example:hello">hello world</h1>';
    });

Note that in our code sample we keep the original tag name as an
attribute (t:tag) which tells us the H1 tag originated as an
example:hello tag. This backreference is useful when you have runtime
logic you want to associate and it helps the system connect the
example:hello type for event processing.

##### Tag Event Handling

Let's say we want our hello tag to respond to click events with an alert(). We
can implement the handler easily by following TIBET's naming convention:

    'example:hello'.addTypeMethod('onClick', function(node) {
        alert('Hello!');
    });

Now we have an example:hello tag we can use in any page, in any application. If
we decide we need to alter the functionality of our tag we change it in one
place, the type definition, and our entire application updates automatically.

### Action Tags

Action tags have a singular purpose: to provide a markup-based "hook" to program
functionality. Action tags are not required to transform their representation so
they rarely implement a 'render' method as most UI tags do. Instead, they
typically implement 'execute', which is invoked any time the tag is run.

A simple example of an action tag might be:

    <example:alert text="Hello!"/>

To implement this tag fully we'd use the following code:

    'example:'.addSubtype('alert');

    'example:alert'.addTypeMethod('execute', function(node) {
        alert(node.getAttribute('text'));
    });

Note that we can use the specific tag's DOM node, provided as a parameter, to
get access to the tag's attribute data, child content, etc.

### Info tags

Similar to the \<meta\> tags of HTML, a TIBET \<info\> tag is used to provide
information which can be leveraged by other tags, or by the tag engine and
TIBET itself. Info tags don't render visibly by default, they provide metadata.

An example might be:

    <drag:info id="foo_info" srctype="Foo" lock="horizontal"/>

    <div drag:info="foo_info">I only move vertically!</div>

In the previous example our div references drag:info which tells it that it's of
the source type "Foo" (useful for matching suitable drop targets) and that it's
locked in the horizontal dimension so it can only be dragged vertically.

Info tags of this type are used in TIBET for a variety of specific purposes but
the general purpose is to place common information on a single element to avoid
having to place repetitive data across elements, reducing overhead.

# Tag "Bundles"

The TIBET [Tag Store&trade;](wiki/The-TIBET-Tag-Store) allows tags and their
associated resources to be shared quickly and easily provided they are built
to function as a proper tag "bundle".

The specific layout of a "tag bundle" can vary, but in all cases a tag bundle
includes the JavaScript file defining the tag type itself. Additional assets
such as related CSS, templating files, and other assets such as images can also
be a part of the bundle. The location of these resources is up to the tag type.

It's critical to reinforce that a tag bundle is _not_ a directory, it's
essentially a manifest that can be either virtual or explicitly defined.

Methods on tag types are used to provide information on the resources
the tag needs to function properly. By default these methods will look
for a manifest file in the load directory of the tag, but you can
override a tag's bundle methods to provide logic of any complexity to
control what resources, including what tag manifest, the tag will use.


### Tag File/Directory Naming Conventions

Tag type files are named using a convention of {prefix}\_{localname}.js where
prefix is the canonical prefix for the tag's true namespace. For example, tags
in the XMPP namespace use a canonical prefix of 'xmpp' so the TIBET tag for an
XMPP Stanza will be found in xmpp\_stanza.js.

An additional convention is that tags reside below your application's 'tags'
directory. For example, an application implementing a new foo:bar tag would, by
convention, place that tag's logic in:

    ~app/tags/foo_bar.js

For applications with large or multiple tag sets the tag files can optionally be
nested along with other tags sharing the same prefix under a prefix-specific
directory as in:

    ~app/tags/foo/foo_bar.js

These conventions allow TIBET to operate without specific loader metadata during
active development. Tags can be found by convention rather than configuration.

### Tag Resources

UI tags are commonly implemented as a JavaScript file, an optional CSS file,
and an optional template file. The important thing to note however, is that no
tag is ever used without consulting the type. This means that in TIBET the only
file that has to be findable by the framework is the type file. Logic in that
file is then invoked to access all assets related to that type.


# The Tag Type

The JavaScript file for a tag must, at a minimum, include a line of the form:

    {supertype}.addSubtype('{prefix}:{localname}');

This line declares the new tag type as being a subtype of 'supertype' so TIBET
knows how to construct the new type and what functionality it will inherit.

### Tag Inheritance

Tag supertypes should be a tag type of some form so the new tag inherits
default behavior for each of the core tag events.

Tags across TIBET make use of a common pattern where they inherit from a root
element type, typically either UIElement, ActionElement, or InfoElement. This
base type is then augmented via mixin to add logic specific to the tag's
namespace. This mixin approach allows tags with a common prefix to share logic
specific to the prefix while inheriting the behavior of their primary tag type.

From a bundle perspective the fact that tags mix in logic from their prefix
makes it easy for the prefix to provide default lookup logic for things like
shared CSS and image resources.

### Tag CSS Styles

The TIBET Loader ensures that every TIBET type is aware of the path it loaded
from, regardless of where it might have been located. This loader reflection
data allows tags to rely on their load path to find related assets.

For example, if our example:hello tag had CSS it could assume the CSS file would
be found in its load path, and could load it via:
   
    var css = this.loadCSS();

By default TIBET would load the CSS file from ~this/{prefix}\_{localname}.css
where ~this resolves to "the home/load path of the current type".

The resulting asset, a CSS style sheet in this case, can then be added to the
current page or otherwise used as needed. 

### Tag Templates

In our example:hello tag demonstration earlier we implemented the render
method by returning hard-coded HTML. That's OK, but it's far more maintainable
in many cases to use an external template file. As with CSS files, the tag's
loader reflection data can again help:

    var template = this.loadTemplate();

In the previous code the default templating engine extension is used to help
build the file name to load. If Handlebars was set as the engine then we could
assume we'd try to load ~this/example\_hello.hb as our template file.


# Common Tags

### Common UI Tags

A core part of the taglib, but one we don't define explicitly tag by tag, is 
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

