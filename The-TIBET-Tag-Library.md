To simplify development and help start projects off with a more 'markup
first' mindset TIBET ships with a prebuilt set of common tags. This Tag
Library or taglib is effectively a stdlib of markup-encapsulated
functionality for your applications to leverage and extend as needed.

The primary goals of the Tag Library are to:
- focus your development around the use of standard and custom tags,
- provide for the 80% cases common to most web applications, and
- encourage creation, extension, and sharing of common functionality.

The primary clearinghouse for tags and tag sets is the TIBET [Tag
Store&trade;](The-TIBET-Tag-Store).

### What Exactly Is A Tag?

In TIBET a tag is a Type associated with markup. This association
is handled by a strict naming convention.

Each tag Type must be named using the tag's canonical prefix and local
name. As an example, the canonical prefix for HTML is 'html' and the
local name for a \<div\> is 'div'. TIBET therefore uses the 'html:div'
Type for HTML \<div\> tags.

Virtually everything for a tag is associated through the use of methods
on the tag types themselves. This allows each tag type to have complete
control over the tag during all phases and aspects of its use.

# Tag Classifications

There are three basic classifications of tags in TIBET, only one of
which implicitly renders in the UI:

- UI tags - Tags whose purpose is to generate and manage UI elements.
- Action tags - Tags whose purpose is to trigger application logic.
- Info tags - Tags whose purpose is to provide metadata.

### UI Tags

UI tag types serve a dual purpose in TIBET, serving as translators of their
macro representation into a final rendering format and as controllers for
any runtime events occuring with respect to that rendered form.

The split between different states/phases such as compile time and
runtime is managed by the tag type. Typically, compile time operations
are type methods and runtime operations are instance methods. 

_Aside: This split is made possible in part by TIBET's enhanced OO
infrastructure. Types can inherit just as instances can in TIBET,
allowing tag types to inherit behavior from their supertypes. As a
result TIBET leverages types much more heavily than systems where types
are limited to static methods with little or no inheritance._

During translation, which occurs before any UI is placed in a window, methods
on the tag types are invoked to transform the tag into its window-compatible
representation. These may produce HTML but they can also produce SVG or other
visual representations based on the nature of the target canvas.

At runtime the tag type is used as the default controller for rendered
UI elements. Any matching event handler invocations are processed by the
type, which can determine when and if to create a new instance to manage
the processing. _(For performance reasons many types make use of a
singleton instance.)_

##### Hello World

A simple example of a UI tag would be a 'Hello World!' tag:

    <example:hello/>

While we've left out a namespace declaration here, our tag uses an 'example'
prefix and has a local name of 'hello'. Presumbly the simplest implementation of
such a tag's rendering handler would write out some native HTML of the form:

    <h1>Hello world!</h1>

##### Tag Creation

To create this tag in TIBET we'd use the following addSubtype() call:

    UIElement.addSubtype('example:hello');

Here we've inherited from UIElement, a typical root for UI-centric tags.
The type name we've provided contains both the prefix and localname of
our new tag type.

You might notice that, due to the embedded colon,  our new Type has a
name that isn't a legal JavaScript name. That's fine, TIBET lets you
work with that as you'll see in just a moment.

##### UI Tag Rendering

Our newly created example:hello tag doesn't yet know that we want
to produce an H1 element with Hello World! as its content. To teach it
that we need to give it a concrete rendering transform.

The default UIElement render() method looks for a template file in the
tag's bundle since this encourages better reuse and maintainability.
As a result, we could create a file in the same directory as the tag
type with the name example\_hello.{view\_engine} where {view\_engine} is
replaced with whatever templating engine we have configured. For
example, we might use handlebars by creating example\_hello.hb with the
following content:

    <h1 t:tag="example:hello">Hello World!</h1>

Note that in our code sample we keep the original tag name example:hello
as an attribute (t:tag). This backreference is necessary when you have
runtime logic you want to associate. Without a reference to
example:hello the system will default to `h1` rather than
`example:hello` for event processing.

If we have more complex rendering logic than we'd typically be able to
manage in a template we can override the 'render' method instead:

    'example:hello'.addTypeMethod('render', function(node) {
        return '<h1 t:tag="example:hello">Hello World!</h1>';
    });

Notice here how we simply quote the type name turning it into a String
before we send it the addTypeMethod message. In TIBET String instances
have been enhanced to think of themselves as type names for a number of
methods. The result is that you can keep code readable and maintainable
even when the type name you want wouldn't be legal normally.

##### UI Event Handling

Let's say we want our hello tag to respond to click events with an alert(). We
can implement the handler easily by following TIBET's naming convention
for event handlers as outlined in the [Grid](The-TIBET-Grid):

    'example:hello'.addHandler('onClick', function(node) {
        alert('Hello World!');
    });

Adding a method named 'on' + 'Click' tells TIBET we want to respond to
Click events by invoking this method. Any click on an example:hello tag
will now display 'Hello World!' in an alert without us having to ever
explicitly register for those events.

Now we have an example:hello tag we can use in any page, in any application. If
we decide we need to alter the functionality of our tag we change it in one
place, the type definition, and our entire application updates automatically.

More importantly, any TIBET developer knows exactly where to look for
the click handler for example:hello tags. It can only be in one place.

### Action Tags

Action tags have a singular purpose: to provide a markup-based hook to program
functionality. Action tags are not required to transform their representation so
they rarely implement rendering (the default render implementation sets
them to 'display: none'). Instead, they typically implement an execute()
method which is invoked any time the tag is activated.

A simple example of an action tag might be:

    <example:alert text="Hello World!"/>

To implement this tag fully we'd use the following code:

    ActionElement.addSubtype('example:alert');

    'example:alert'.addTypeMethod('execute', function(node) {
        alert(node.getAttribute('text'));
    });

Note that we can use the specific tag's DOM node, provided as a parameter, to
get access to the action tag's attribute data, child content,
containment hierarchy, etc.

By combining action tags of this form with tags that perform conditional
logic or which leverage event or data bindings it's possible to create
fairly complex applications by simply combining the right markup.

### Info tags

Similar to the \<meta\> tags of HTML, a TIBET \<info\> tag is used to provide
information which can be leveraged by other tags, or by the tag engine and
TIBET itself. Like action tags, info tags don't render visibly by
default. Unlike action tags however, info tags rarely activate. Instead,
they're referenced by other tags for their data.

An example might be a "drag:info" tag containing drag-and-drop metadata:

    <drag:info id="dnd_info" srctype="Foo" lock="horizontal"/>

This tag, whose id is dnd\_info, can be referenced by any element
wishing to be drag-enabled. The following div is an example:

    <div drag:info="dnd_info">I only drag vertically!</div>

In the previous example our div references drag:info which tells it that it's of
the source type "Foo" (useful for matching suitable drop targets) and that it's
locked in the horizontal dimension so it can only be dragged vertically.

Info tags of this type are used in TIBET for a variety of specific
purposes but the general purpose is to place common information on a
single element to avoid having to place repetitive data across elements,
reducing overhead. If we had a dozen items with identical drag
requirements we can use a single drag:info tag to collect the duplicate
attributes, reducing overhead and improving maintainability.

The most common info tag is the bind:info tag which helps to factor
binding metadata across multiple controls.

# Tag Bundles

The specific layout of a tag bundle can vary, but in all cases a tag bundle
includes the JavaScript file defining the tag type itself. Additional assets
such as related CSS, templating files, and other assets such as images can also
be a part of the bundle. The location of these resources is up to the tag type.

It's critical to reinforce that a tag bundle is _not_ a directory, it's
a resource manifest that can be either virtual or explicitly defined.

Methods on tag types are used to provide information on the resources
the tag needs to function properly. By default these methods will look
for a manifest file in the load directory of the tag, but you can
override a tag's bundle methods to provide logic of any complexity to
control what resources, including what tag manifest, the tag will use.

When you publish a tag to the Tag Store methods are used to query the
type for the list of resources that make up the manifest and the
resulting data is used to generate a physical manifest consumers can
view when evaluating the tag and its implications/features.

### Tag Type Files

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

### The Tag Type

The JavaScript file for a tag must, at a minimum, include a line of the form:

    {supertype}.addSubtype('{prefix}:{localname}');

This line declares the new tag type as being a subtype of 'supertype' so TIBET
knows how to construct the new type and what functionality it will inherit.

The common supertypes for the three tag classifications are:

- UIElement: UI tags whose render method should return HTML5, SVG, etc.
- ActionElement: Tags which don't display but which must execute().
- InfoElement: Tags which neither display nor execute. Metadata
  containers.

### Tag Inheritance

Tags across TIBET make use of a common pattern where they inherit from a root
element type, typically either UIElement, ActionElement, or InfoElement,
to get their core behavior and then mix in any behavior unique to their
namespace.

TIBET's namespace mixin approach allows tags with a common prefix to share logic
specific to the prefix while inheriting the behavior of their primary tag type.

From a bundle perspective the fact that tags mix in logic from their prefix
makes it easy for the prefix to provide default lookup logic for things like
shared CSS and image resources.

For example, you might use a single CSS sheet for every UI control in a
corporate widget namespace. Defaulting to logic on the namespace
provides tags with an easy way to share common functionality and
resources.

### Tag Home (~this)

The TIBET Loader ensures that every TIBET type is aware of the path it loaded
from regardless of where it might have been located. Referenced as
`~this`, this loader reflection data allows tags to rely on their load
path to find related assets.

If our example:hello tag had CSS it could assume the CSS file would be
found in its load path, and could load it via:
   
    var css = this.loadCSS();

By default TIBET would load the CSS file from ~this/{prefix}\_{localname}.css
where ~this resolves to "the home/load path of the current type" and the
prefix and localname are pulled from the type as well.

The resulting asset, a CSS style sheet in this case, can then be added to the
current page automatically as needed. This approach works for resources
of any type.

# Common UI Tags

### HTML and SVG Tags

A core part of the taglib, but one we don't describe explicitly tag by
tag, is built-in support for all HTML5 and SVG tags. These tags all have
types in TIBET under the canonical prefixes 'html' and 'svg' respectively.

### UI Chrome Tags

The chrome tags are core tags for desktop application framing. The key tags
in this set include:

- menubar - display for multiple, potentially hierarchical, menu items.
- toolbar - display of tools, buttons tied to action tags typically.
- statusbar - display of application state, flags, etc.

### UI Widget Tags

- tabset - display one panel from a set of panels.
- dialog - common alert, confirm, prompt framing.
- drawer - sliding panel widget, common in TIBET UI :)
- progress - busy, percent-complete, etc.

# Common Action Tags

### Config tags

Config tags are tags related to current application state and/or configuration.
Key tags in this set include:

- cfg:get - Get the value of a configuration flag.
- cfg:set - Set a configuration flag.
- env:get - Get the value of an environment flag (set via sniffer).
- state:set - Set the current state within a state machine context.
- state:get - Get the current state within a state machine context.

### Debug tags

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

### Data Structure Tags

The data structure tags are core tags for displaying common data structures
including lists, tables, and key/value pairs of various forms. The key tags in
this set include:

- list - Array: typically flat arrays.
- dict - Hash: typically single key/value pair depth.
- tree - Hash of Hashes: nested key/value pairs.
- grid - Array of Arrays: nested row/column data.
- treegrid - Hash of Array of Array: grouped grid data.

### Logic Tags

Logic tags are tags whose processing simulates that of standard program logic,
usually in support of templating-like functionality. Key tags in this set
include:

- tsh:if - Process child content if a test passes. Works with else/elseif tags.
- tsh:unless - Process child content if a test fails.
- tsh:while - Process child content while a test passes.
- tsh:for - Process child content a specified number of times.
- tsh:each - Process child content once for each item of a collection.

Note that the logic tags are part of the TSH command set.

# TSH Tags

We won't list them all here, but all tags built specifically to support commands
in the TSH are also part of the basic taglib. Some examples include:

- tsh:cmd
- tsh:script
- tsh:uri

# Summary

As you can see, the potential for tags is virtually endless. TIBET ships
with a set we feel addresses the 80% of functionality needed to build
typical single-page applications. The [Tag Store](The-TIBET-Tag-Store)
provides access to an open-ended set of tag-encapsulated functionality.
