<img alt="Building Blocks" src="./images/authoring.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Componentize development with reusable smart tags
- Minimize amount of JavaScript coding required
- Simplify onboarding and training of new developers
- Integrate with business and government XML standards
- Reduce development and maintenance costs

---

<a name="tldr" href="#"></a>
# tl;dr

coming soon...

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

We often say TIBET is 'tags all the way down'. We're not kidding. From the
moment your application starts you're running a system whose focus
is processing tags, starting with `<tibet:root/>`.

When we say 'tag' there are really two halves to the story. There's the authored
markup complete with attributes and there's a matching TIBET Type which handles
behavior for that markup. _For maximum power and flexibility TIBET is a strict
XHTML5 framework so we're talking XML tags._

Tags and their associated types provide a consistent, reusable, structured way
to assemble applications and reuse their components across projects. _The
upcoming <a target="TIBET-Tag-Store">TIBET Tag Store&#8482;</a> will make
sharing tags within your enterprise and the larger TIBET community even easier._

#### Tag Types

Most tags in TIBET inherit from `CompiledTag`, `TemplatedTag`, or `ActionTag`.
Ultimately all tags are subtypes of `TP.core.ElementNode` meaning they all have
an associated DOM element.

A compiled tag is a tag whose rendering is handled by a custom `tagCompile`
method. Templated tags also rely on `tagCompile` but inherit a version which
finds and loads the tag's template file. Templates can be authored in XHTML,
SVG, or other XML dialects.

Action tags are tags without a UI which can be used to trigger or respond to
user actions. An example of an action tag is the `tibet:service` tag which can
communicate with a remote service in response to user actions. All commands
executed in the <a href="TIBET-Shell">TIBET Shell</a> are also action tags.

#### XML...plus

As an XHTML framework TIBET fully supports XML namespaces. Your application's
tags are automatically created in their own namespace to keep them separate and
sharable.

TIBET can render XML directly, without conversion or templating, making
integration with XML services almost frictionless. XML can also be used
without conversion as a data source or sink for <a
href="TIBET-Data-Binding">Data Binding</a>. With TIBET there's no need to
convert ATOM or other industry-standard XML.

Finally, TIBET can handle "namespaced attributes". Strictly speaking namespaces
don't apply to attribute names, however TIBET recognizes prefixed attributes and
delegates their processing to the namespace's root type,  allowing
"cross-cutting" behavior to be applied to your tags. The TIBET `bind:` namespace
is the most common example of a cross-cutting attribute namespace.

#### Tooling

TIBET does a lot of "sugaring" behind the scenes to keep your authoring simple and largely unburdened by XML's quirks. In addition, TIBET's <a href="TIBET-Command-Line">CLI</a> and <a href="TIBET-Sherpa">Sherpa&#8482;</a> make tags easy.

From the CLI you can use the `tibet tag` command to create new tags and add them
to your project. You can also use `tibet reflect` and `tibet apropos` to find
and learn new tags.

The Sherpa makes tag-based development even easier. With the Sherpa you can
create new tags directly in your UI, combine existing tags into new ones, edit
tag templates, styles, and behavior, and much more...all without a single
reload.

---

<a name="cookbook" href="#"></a>
# cookbook

coming soon...

---

<a name="coder" href="#"></a>
# code

