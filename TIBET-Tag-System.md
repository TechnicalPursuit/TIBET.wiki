<img alt="Building Blocks" src="./images/authoring.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Componentize development within and across projects with reusable tags
- Speed up development through improved tooling and top-down workflows
- Minimize reliance on scalable pools of skilled JavaScript developers
- Integrate seamlessly with business and government XML standards
- Simplify onboarding and training of new developers and QA personnel

---

<a name="tldr" href="#"></a>
# tl;dr

TIBET lets you work with tags in a top-down, prototype-to-production fashion,
thanks to the Sherpa and its unique authoring model.

###  From the Sherpa

With the Sherpa loaded and active you can create new tags "from thin air" or
from existing elements in the page without reloading. Creating truly new
elements lets you build out new functionality. Coalesing elements lets you
refactor and modularize as you see fit.

#### from thin air...

Drag a new `tofu` element from the Sherpa's inspector toolbar and drop it into
your page where you'd like the new tag to reside. The `tofu` dispenser is the
white rectangle with the dotted top edge, resembling a sheet of paper towel
you'd tear off for use. _(Quick shout out to Lotus Improv, the best spreadsheet
you've never heard of, for UI inspiration here)_.

<br/>

<img alt="tofu" src="./images/sherpa_default_inspector.png" height="auto" width="80%"/>
---
<div width="100%" align="center">Sherpa Inspector w/Tofu</div><br/>

Once you drop the `tofu` element in the desired location you'll be prompted for
a tag name. Enter the namespace-qualified tag name such at `hello:newtag` and
click Ok. Once the new tag has been inserted, if it's truly a brand-new tag the
system isn't aware of, you'll see it render in the page looking similar to this:

<br/>
<img alt="tofu" src="./images/tofu_new.png" height="36px" width="auto"/>
<br/>

Click the link in the element and fill out the 'Type Assistant' dialog to
complete the new tag creation process. _(Note that the command line output just above the Cancel and Create Type buttons shows you what you could have typed in the TIBET Shell to create your tag)._

<br/>

<img alt="Type Assistant" src="./images/type_assistant.png" height="auto" width="80%"/>
---
<div width="100%" align="center">Type Assistant Dialog</div><br/>

Once the tag has been created the new code will automatically load and your new
tag display will refresh. _Note that your display will vary based on the
supertype you choose for your new tag and its implementation of `tagCompile`_.

#### from existing elements...

Start by using the `halo` to select the root element for your new tag template:

Right-click _inside the halo_ to bring up the halo's context menu and pick
"Make Custom Tag".

<br/>

<img alt="tofu" src="./images/halo_context_menu.png" height="auto" width="80%"/>
---
<div width="100%" align="center">Halo Context Menu</div><br/>

Fill in the 'Type Assistant' dialog (shown in the 'thin air' sample),
describing your new tag's supertype, namespace, etc. Click Create Type
to finish.

Once your type has been created your halo selection will be replaced with the
rendered output of your new tag. No additional editing and no reloads required.

### From the CLI

From inside your project use the `tibet type` command, the same one invoked by
the Sherpa to construct new tags on your behalf from within the UI of your
application.


```
# tibet type {{tagname}} --dna [templatedtag|compiledtag]

$ tibet type demo:sample --dna templatedtag
working in: /Users/ss/temporary/demo/_sample_
processing directories...
processing templates...
templating complete...
positioning files...
positioning complete...
adjusting package entries...
<script src="~app_src/tags/APP.demo.sample.js"/> (added)
<script src="~app_src/tags/APP.demo.sample_test.js"/> (added)
New configuration entries created. Review/Rebuild as needed.
Cleaning up working directory.
Type DNA 'templatedtag' cloned to ~app_src/tags as 'sample'.
```

If you're currently running the Sherpa within the same project you'll see your
new tag definitions automatically load into the client, ready for your use.

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

If the web had been forced to rely on JavaScript programming to produce web
sites, blogs, articles, etc. we'd have never seen a billion pages much less the
estimated 45-50 billion which exist today. The web grew to scale because it
relied on **markup** for authoring.

When we look at the millions of custom applications which need to be ported to
the web we can't help but think that we need to take the same approach to
application development - markup _augmented_ by JavaScript, not authored in it.

While some might feel HTML5 takes care of the issue we strongly disagree. The
markup needed for applications varies widely from markup for blogs and online
news. We're not writing articles in sections -- we're building _desktop class
applications_.

There are no elements in HTML5 for a menu bar, a toolbar, a status bar, tabs,
dialog panels, drawers, tree-grids, or enterprise-level data tables. There's no
markup for business graphics such as bar chart, line chart, etc. The gap is
huge. Building these out of native HTML5 is possible, but that's an
approach entirely devoid of leverage and semantics.

The TIBET Tag System is a layer of infrastructure built atop TIBET's <a
href="TIBET-OO">OO and Traits</a> functionality and loosely coupled via <a
href="TIBET-Signaling">TIBET Signaling</a> which supports creation, combination,
and reuse of application-level semantic markup in the form of 'smart tags'.

### Tags All The Way Down

We often say TIBET is 'tags all the way down'. We're not kidding. From the
moment your application starts you're running a system whose focus
is processing tags, starting with `<tibet:root/>`.

When we say 'tag' there are two halves to the story. There's the authored
markup complete with attributes and there's a matching TIBET Type responsible
for that markup. _For maximum power and flexibility TIBET is a strict
XHTML5 framework so we're talking XML tags._

Tags and their associated types provide a consistent, structured way
to assemble applications and reuse their components across projects. _The
upcoming <a target="TIBET-Tag-Store">TIBET Tag Store&#8482;</a> will make
sharing tags within your enterprise and the larger TIBET community even easier._

#### Tag Types

Most tags in TIBET inherit from `CompiledTag`, `TemplatedTag`, `ActionTag`, or
`InfoTag`. Ultimately all tags are subtypes of `TP.core.ElementNode` meaning
they all have an associated DOM element, but keep in mind not all DOM elements
are visual UI elements.

Templated tags, the most common form, do all their transformation through
external template files. Templates can be authored in XHTML, SVG, or other XML
dialects and can take advantage of all of the features of <a
href="TIBET-Templating">TIBET Templating</a>, from substitutions to formatters.

A compiled tag is a tag whose rendering is handled by a custom implementation of
the common `tagCompile` method all tags support. While a templated tag will
simply load a file in response to `tagCompile`, a compiled tag will produce a
new DOM element or fragment to replace the original tag in the page.

Action tags are tags without a UI which can be used to trigger or respond to
user actions. In a page context a common example is the `tibet:service` tag
which can communicate with a remote service in response to user actions. All
commands executed in the <a href="TIBET-Shell">TIBET Shell</a> are action
tags. For example `:help` actually executes the `tsh:help` action tag. This
feature means you can place TSH actions directly in pages and trigger them via
the UI.

Like action tags, info tags typically have no UI representation. Instead, they
provide data or other information to other tags in the page. Info tags are
particularly useful in holding shared data in support of <a
href="TIBET-Data-Binding">TIBET Data Binding</a>.

#### XML...plus

As an XHTML framework TIBET fully supports XML namespaces. Your application's
tags are automatically created in their own namespace to keep them separate and
sharable.

TIBET also ensures all rendering surfaces are XHTML surfaces, meaning TIBET can
render XML directly, without conversion or templating. This feature makes
integrating XML services almost frictionless. XML can also be used without
conversion as a data source or sink for <a href="TIBET-Data-Binding">Data
Binding</a>. With TIBET there's no need to convert ATOM or other XML formats for
use.

Finally, TIBET also handles namespaced attributes. TIBET recognizes prefixed
attributes and delegates their processing to the namespace's root type,
allowing "cross-cutting" behavior to be applied to your tags. The TIBET `on:`
namespace is the most common example of a cross-cutting attribute. The
TIBET `bind:` namespace is another great example.

### Tooling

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

