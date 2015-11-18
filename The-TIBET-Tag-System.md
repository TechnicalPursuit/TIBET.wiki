# NOTE: This document needs review and may contain old concepts, commands, syntax and capabilities!

## Introduction

If the web had been forced to rely on JavaScript programming to produce web
sites, blogs, articles, etc. we'd have never seen a billion pages. The web grew
to scale because it relied on **markup** as the primary authoring medium.

When we look at the millions of custom applications which need to be ported to
the web we can't help but think that we need to take the same approach to
application development - make markup the primary authoring medium.

While some might feel HTML5 takes care of the issue we strongly disagree. The
markup needed for applications varies widely from markup for blogs and online
news. We're not writing articles in sections -- we're building _applications_.

There are no elements in HTML5 for a menu bar, a toolbar, a status bar, tabs,
dialog panels, drawers, tree-grids, or enterprise-level data tables. There's no
markup for business graphics such as bar chart, line chart, etc. The gap is
huge. Building these out of native HTML5 is possible, but that's an
approach devoid of leverage and semantics.

The TIBET Tag System is a layer of infrastructure built atop the TIBET
[Kernel](The-TIBET-Kernel), [Grid](The-TIBET-Grid), and [Shell](The-TIBET-Shell)
which supports creation, combination, and reuse of application-level semantic
markup in the form of 'smart tags'.

### Tag System Goals

The primary goals of the Tag System are to:

- focus your development around the use of sematically relevant markup,
- encourage creation, extension, and sharing of common functionality,
- support an 'authoring pyramid' which matches the existing developer
  pool.

### What's A Tag?

In TIBET a 'tag' is a type associated with markup.

When you author in TIBET you place each tag's representation in your page or
partial template, just as you would with an HTML5 tag. TIBET processes tags by
treating them as potential macros. To expand each tag TIBET looks for a type.

Each tag type must be named using the tag's canonical prefix and local name. As
an example, the canonical prefix for HTML is `html` and the local name for a
`<div>` is 'div'. TIBET therefore uses the `html:div` type for HTML `<div>`
tags.

For a hypothetical `<example:hello/>` tag TIBET would look for a type
whose name is 'example:hello'. Once that type is found a set of standard
methods are invoked based on the current phase of tag processing.

Virtually everything for a tag is associated through the use of methods
on the tag types themselves. This allows each tag type to have complete
control over the tag during all phases and aspects of its use.

# Tag Classifications

There are three basic classifications of tags in TIBET:

- UI tags - Tags whose purpose is to generate and manage UI elements.
- Action tags - Tags whose purpose is to trigger your application logic.
- Info tags - Tags whose purpose is to provide metadata for other tags.

### UI Tags

UI tag types serve a dual purpose in TIBET, serving as translators of their
macro representation into a final rendering format and as controllers for
runtime events occuring with respect to that rendered form.

Typically, compile time operations are type methods and runtime operations are
instance methods. This approach allows the system to avoid instance creation
during pre-rendering while offering it at runtime when it may be a necessity.

This split is made possible in part by TIBET's enhanced OO infrastructure. Types
can inherit just as instances can in TIBET, allowing tag types to inherit
behavior from their supertypes. As a result TIBET leverages types much more
heavily than systems where types are limited to static methods with little or no
inheritance.

During translation, which occurs before any UI is placed in a window, methods
on the tag types are invoked to transform the tag into its window-compatible
representation. These may produce HTML but they can also produce SVG or other
visual representations based on the nature of the target canvas.

At runtime the tag type is used as the default controller for rendered UI
elements. Any matching event handler invocations are processed by the type,
which can determine when and if to create a new instance to manage the
processing. For performance reasons many tag types make use of a singleton. The
Grid is the primary subsystem at runtime.

##### Hello World

A simple example of a UI tag would be a 'Hello World!' tag:

```xml
<example:hello/>
```

While we've left out a namespace declaration here, our tag uses an 'example'
prefix and has a local name of 'hello'. Presumbly the simplest implementation of
such a tag's rendering handler would write out some native HTML of the form:

```xml
<h1>Hello world!</h1>
```

##### Tag Creation

To create this tag in TIBET we'd use the following defineSubtype() call:

```js
TP.core.UIElementNode.defineSubtype('example:hello');
```

Here we've inherited from UIElement, a typical root for UI-centric tags. The
type name we've provided contains both the prefix and localname of our new tag
type.

You might notice that due to the embedded colon our new type has a name that
isn't a legal JavaScript name. That's fine, TIBET lets you work with that as
you'll see in just a moment.

##### UI Tag Rendering

Our newly created `example:hello` tag doesn't yet know that we want to produce
an H1 element with Hello World! as its content. To teach it that we need to
give it a concrete rendering transform.

The default application tag generated by TIBET when you do a `tibet clone` is a
subtype of `TP.core.TemplatedApplicationTag`. The `tagCompile()` method
inherited from this type looks for a template file in the tag's bundle and
renders that content in place of the tag. This is the default, since having the
template in a separate file eases maintenance. We'll discuss tag bundles
shortly, just be aware they're not always tied to directories, the example below
notwithstanding.

If we have more complex rendering logic than we'd typically be able to manage in
a template we can override the `tagCompile` method instead:

```js
'example:hello'.Type.defineMethod('tagCompile', function(aRequest) {

    var elem,
        newElem;

    //  Make sure that we have a node to work from.
    if (!TP.isElement(elem = aRequest.at('node'))) {
        //  Maybe raise an exception?
        return;
    }

    newElem = TP.xhtmlnode('<h1 tibet:tag="example:hello">Hello World!</h1>');
    TP.elementReplaceWith(elem, newElem);
});
```

Notice here how we simply quote the type name turning it into a String before we
send it the `.Type.defineMethod` message. String instances in TIBET have been
enhanced to think of themselves as type names for a number of methods. The
result is that you can keep code readable and maintainable even when the type
name you want wouldn't be legal normally.

Also note that in our code sample we keep the original tag name `example:hello`
as an attribute (tibet:tag). This backreference is necessary when you have
runtime logic you want to associate. Without a reference to `example:hello` the
system will default to the TIBET type corresponding to `<h1>` rather than
`<example:hello>` for all kinds of processing, including dispatching signals
(events), etc.

##### UI Event Handling

Let's say we want our hello tag to respond to click events with an alert(). We
can implement the handler easily by following TIBET's naming convention
for event handlers as outlined in the [Grid](The-TIBET-Grid):

```js
'example:hello'.defineHandler('onClick', function(node) {
    alert('Hello World!');
});
```

Adding a method named `on` + `Click` tells TIBET we want to respond to Click
events by invoking this method. Any click on an `<example:hello>` tag will now
display 'Hello World!' in an alert without us having to ever explicitly register
for those events.

Now we have an `<example:hello>` tag we can use in any page, in any application.
If we decide we need to alter the functionality of our tag we change it in one
place, the type definition, and our entire application updates automatically.

More importantly, any TIBET developer knows exactly where to look for the click
handler for `<example:hello>` tags. It can only be in one place.

### Action Tags

Action tags have a singular purpose: to provide a markup-based hook to program
functionality. Action tags are not required to transform their representation so
they rarely implement rendering (the default `tagCompile` implementation sets
them to `display: none`). Instead, they typically implement a `tshExecute`
method which is invoked any time the tag is activated (so named because it
actually invokes the TIBET Shell).

A simple example of an action tag might be:

```xml
<example:alert text="Hello World!"/>
```

To implement this tag fully we'd use the following code:

```js
TP.core.ActionElementNode.defineSubtype('example:alert');

'example:alert'.Type.defineMethod('tshExecute', function(aRequest) {
    var elem;

    //  Make sure that we have a node to work from.
    if (!TP.isElement(elem = aRequest.at('node'))) {
        //  Maybe raise an exception?
        return;
    }

    //  This will alert the content of the tag.
    alert(elem.getContent());
});
```

Note that we can use the specific tag's DOM node, provided as a parameter, to
get access to the action tag's attribute data, child content, containment
hierarchy, etc.

By combining action tags of this form with tags that perform conditional logic
or which leverage event or data bindings it's possible to create fairly complex
applications by simply combining the right markup.

### Info tags

Similar to the `<meta>` tags of HTML, a TIBET `<info>` tag is used to provide
information which can be leveraged by other tags, or by the tag engine and
TIBET itself. Like action tags, info tags don't render visibly by default.
Unlike action tags however, info tags rarely activate. Instead, they're
referenced by other tags for their data.

An example might be a 'drag:info' tag containing drag-and-drop metadata:

```xml
<drag:info id="dndInfo" srctype="Foo" lock="horizontal"/>
```

This tag, whose id is `dndInfo`, can be referenced by any element wishing to
be drag-enabled. The following div is an example:

```xml
<div drag:info="dndInfo">I only drag vertically!</div>
```

In the previous example our div references drag:info which tells it that it's of
the source type 'Foo' (useful for matching suitable drop targets) and that it's
locked in the horizontal dimension so it can only be dragged vertically.

Info tags of this type are used for a variety of specific purposes but the
general purpose is to place common information on a single element to avoid
having to place repetitive data across elements, reducing overhead.

If we had a dozen items with identical drag requirements we can use a single
`<drag:info>` tag to collect the duplicate attributes, reducing overhead and
improving maintainability.

The most common info tag is the `<bind:info>` tag which helps to factor binding
metadata across multiple controls.

# Tag Bundles

The specific layout of a tag bundle can vary, but in all cases a tag bundle
includes the JavaScript file defining the tag type itself. Additional assets
such as related CSS, templating files, and other assets such as images can also
be a part of the bundle. The location of these resources is up to the tag type.

It's critical to reinforce that a tag bundle is _not_ a directory, it's a
virtual or explicit resource manifest.

Methods on tag types are used to provide information on the resources the tag
needs to function properly. By default these methods will look for a manifest
file in the load directory of the tag, but you can override a tag's bundle
methods to provide logic of any complexity to control what resources, including
what tag manifest, the tag will use.

When you publish a tag to the Tag Store methods query the type for the list of
resources that make up the manifest and the resulting data is used to generate
a physical manifest consumers can view when evaluating the tag and its features.

> Note: Tag Bundles as current described here are not currently supported in
> this release. A less formal mechanism of a bundle of tags that explicitly
> mention tags as types in a TIBET manifest has to be used.

### Tag Type Files

Tag type files are named using a convention of {prefix}\_{localname}.js where
prefix is the canonical prefix for the tag's true namespace. For example, tags
in the XMPP namespace use a canonical prefix of 'xmpp' so the TIBET tag for an
XMPP Stanza will be found in xmpp\_stanza.js.

An additional convention is that tags reside below your application's 'tags'
directory. For example, an application implementing a new foo:bar tag would, by
convention, place that tag's logic in:

```js
~app/tags/foo_bar.js
```

For applications with large or multiple tag sets the tag files can optionally be
nested along with other tags sharing the same prefix under a prefix-specific
directory as in:

```js
~app/tags/foo/foo_bar.js
```

These conventions allow TIBET to operate without specific loader metadata during
active development. Tags can be found by convention rather than configuration.

### The Tag Type

The JavaScript file for a tag must, at a minimum, include a line of the form:

```js
{supertype}.defineSubtype('{prefix}:{localname}');
```

This line declares the new tag type as being a subtype of 'supertype' so TIBET
knows how to construct the new type and what functionality it will inherit.

The common supertypes for the three tag classifications are:

- `TP.core.UIElementNode`: UI tags whose `tagCompile` method should return HTML5,
   SVG, etc.
- `TP.core.ActionElementNode`: Tags which don't display but which must implement
  `tshExecute`.
- `TP.core.InfoElementNode`: Tags which neither display nor execute. Metadata
  containers.

### Tag Inheritance

Tags across TIBET make use of a common pattern where they inherit from a root
element type, typically either `TP.core.UIElement`, `TP.core.ActionElement`, or
`TP.core.InfoElement`, to get their core behavior and then mix in any behavior
unique to their namespace using traits.

TIBET's namespace mixin approach allows tags with a common prefix to share logic
specific to the prefix while inheriting the behavior of their primary tag type.

From a bundle perspective the fact that tags mixin logic from their prefix makes
it easy for the prefix to provide default lookup logic for things like shared
CSS and image resources.

For example, you might use a single CSS sheet for every UI control in a
corporate widget namespace. Defaulting to logic on the namespace provides tags
with an easy way to share common functionality and resources.

### Tag Home (~this)

The TIBET Loader ensures that every TIBET type is aware of the path it loaded
from regardless of where it might have been located. Referenced as `~this`, this
loader reflection data allows tags to rely on their load path to find assets.

If our example:hello tag had CSS it could assume the CSS file would be found in
its load path, and could load it via:

```js
var css = this.loadCSS();
```

By default TIBET would load the CSS file from ~this/{prefix}\_{localname}.css
where ~this resolves to 'the home/load path of the current type' and the prefix
and localname are pulled from the type as well.

The resulting asset, a CSS style sheet in this case, can then be added to the
current page automatically as needed. This approach works for resources of any
type.

> Note: Tag homes as current described here are not currently supported in this
> release.

# Summary

As you can see, the potential for tags is virtually endless. TIBET ships with a
set we feel addresses the 80% of functionality needed to build typical
single-page applications. These are described in the
[Tag Library](The-TIBET-Tag-Library).


The [Tag Store](The-TIBET-Tag-Store) provides access to an open-ended set of
tag-encapsulated functionality.

