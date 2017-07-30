<img alt="Building Blocks" src="./images/authoring.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Componentize development within and across projects with reusable tags
- Speed up development through improved tooling and top-down workflows
- Integrate seamlessly with business and government XML standards
- Minimize risk associated with hiring and retaining JavaScript coders
- Simplify training and onboarding of your developers and QA personnel

---

<a name="tldr" href="#"></a>
# tl;dr

TIBET lets you work with tags in a top-down, prototype-to-production fashion,
thanks to the Sherpa and its unique authoring model.

Instead of opening a file, typing in code, compiling, reloading, and only then
seeing your new content, TIBET lets you build new elements with drag-and-drop
simplicity.

###  From the Sherpa

With the Sherpa loaded and active you can create tags "from thin air" or
from existing elements in the page. Creating new tags lets you build out new
functionality in a prototyping fashion. Coalesing existing tags lets you
refactor and modularize your UI as you go.

<a name="thinair" href="#"></a>
#### from thin air...

Drag a new `tofu` element from the inspector's lower toolbar and drop it in
your page where you envision the new tag. _The `tofu` dispenser is the white
rectangle with the dotted top edge at the bottom center in the image below:_

<br/>

<img alt="Tofu Dispenser" src="./images/sherpa_default_inspector.png" height="auto" width="80%"/>

<div width="100%" align="center">The ["tofu"] Dispenser</div><br/>

Once you drag off a new `tofu` element the display will shift to show you the
outlines of the various elements you can target. Hold down the `Option` key and
the display will rotate as you drag, allowing you to drop into elements that
otherwise might be inaccessible. You can also drop the `tofu` element directly
into the DOM sidebar either onto or between elements.

<br/>

<img alt="Tofu Positioning" src="./images/tofu_positioning.png" height="auto" width="80%"/>

<div width="100%" align="center">Tofu Positioning</div><br/>

Once you drop the `tofu` element in the desired location a dialog will prompt you for
information about the new tag via the "New Tag" panel:

<br/>

<img alt="Tofu Insertion" src="./images/tofu_insertion.png" height="auto" width="80%"/>

<div width="100%" align="center">Tofu Dialog</div><br/>

You can choose the DOM insertion point, attribute settings, and tag name to
insert. Entering a non-existent tag causes the system to render a placeholder
like the following one:

<br/>
<img alt="tofu" src="./images/tofu_new.png" height="36px" width="auto"/>
<br/>
<br/>

Click the link in the element and fill out the 'Type Assistant' dialog to
complete the new tag creation process. In this second stage you can define the
supertype, APP/LIB root, directory location, package name, config name, etc.
Click 'Create Type' to generate the tag type.

<br/>

<img alt="Type Assistant" src="./images/type_assistant.png" height="auto" width="80%"/>
<div width="100%" align="center">Type Assistant Dialog</div><br/>

Once the tag has been created the new code will automatically load and your
tag display will refresh. _Note that what you see will vary based on the
supertype you choose for your new tag and its implementation of `tagCompile`_.

<a name="existingdom" href="#"></a>
#### from existing elements...

Start by using the `halo` to select the root element for your new tag template.
The halo is activated by the "boxed A" icon on the inspector's lower toolbar,
via `Shift-Right-Click`, or by clicking an element in the Sherpa's DOM 'HUD'
panel found to the top-left of the display.

<img alt="Sherpa Halo" src="./images/sherpa_halo.png" height="auto" width="80%"/>

Right-click _inside the halo_ to bring up the halo's context menu and pick
"Make Custom Tag".

<br/>

<img alt="tofu" src="./images/halo_context_menu.png" height="auto" width="80%"/>
<div width="100%" align="center">Halo Context Menu</div><br/>

As with the 'from thin air' case, you will be presented with the 'Type
Assistant' dialog (shown in the earlier 'thin air' example) so you can describe
your new tag's supertype, namespace, etc.

Once your type has been created your halo'd selection will be replaced with a
version of the newly created tag, fully rendered and ready for action.

### From the CLI

From inside your project use the `tibet type` command, the same one invoked by
the Sherpa to construct new tags on your behalf from within the UI of your
application.


```bash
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

### From Code

Creating new tags is identical to creating new types...tags _are_ types. Message
your desired supertype (usually `TP.core.TemplatedTag`, `TP.core.CompiledTag`,
`TP.core.ActionTag`, or `TP.core.InfoTag`) via `defineSubtype` and provide the
target tag name, just be sure to include a previously defined namespace prefix
separated by either `:` (colon) or `.` (dot):

```javascript
TP.core.TemplatedTag.defineSubtype('new:tagname');
```

You should now have access to the new tag by its full type name or its
string alias:

```javascript
APP.new.tagname

// OR

'new:tagname'
```

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

#### [Tags](#templated)
- [Create A Templated Tag](#templated)
- [Create A Compiled Tag](#compiled)
- [Add A Signal Handler](#addhandler)

#### [Namespaces](#namespaced)
- [Define A New Namespace](#definens)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

If the web had been forced to rely on JavaScript programming to produce web
sites, blogs, articles, etc. we'd have never seen a billion pages much less the
estimated 4.6 billion indexed today. The web grew to scale because it
relied on **markup** for authoring.

When we look at the millions of custom applications which need to be ported to
the web we can't help but think that we need to take the same approach to
application development - markup _augmented_ by JavaScript, not authored in it.

While some might feel HTML5 takes care of the issue we strongly disagree. The
markup needed for applications differs dramatically from markup for blogs and
online news. We're not writing articles in sections -- we're building _desktop
class applications_.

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
is processing tags.

When we say 'tag' there are two halves to the story. There's the authored
markup complete with attributes and there's a matching TIBET Type responsible
for that markup.

Tags and their associated types provide a consistent, structured way
to assemble applications and reuse their components across projects.

### XHTML/XML

_For maximum power and flexibility TIBET is a strict
XHTML5 framework so when we say 'tag' we're talking XML tags._

As an XHTML framework TIBET fully supports XML namespaces. Your application's
tags are automatically created in their own namespace to keep them separate and
sharable.

TIBET ensures all rendering surfaces are XHTML surfaces, meaning TIBET can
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

### Tag Types

Most tags in TIBET inherit from `CompiledTag`, `TemplatedTag`, `ActionTag`, or
`InfoTag`. Ultimately all tags are subtypes of `TP.core.ElementNode` meaning
they all have an associated DOM element, but keep in mind not all DOM elements
are visual UI elements.

Templated tags, the most common form, do all their transformation through
external template files. Templates can be authored in XHTML, SVG, or other XML
dialects and can take advantage of all of the features of <a
href="TIBET-Templating">TIBET Templating</a>, from substitutions to formatters.

A compiled tag is a tag whose replacement element(s) are produced by its
implementation of the common `tagCompile` method all tags support. While a
templated tag gets its replacement element(s) from a template file, compiled
tags build them via code.

Action tags are tags without a UI which can be used to trigger or respond to
user actions. In a page context a common example is the `tibet:service` tag
which can communicate with a remote service in response to user actions.

All commands executed in the <a href="TIBET-Shell">TIBET Shell</a> are also
action tags. For example `:help` actually executes the `tsh:help` action tag.
This feature means you can place TSH commands in the form of action tags
directly in pages and trigger them via the UI. The Sherpa makes heavy use of
this feature, triggering TSH operations from much of its UI.

Like action tags, info tags typically have no UI representation. Instead, they
provide data or other information to other tags in the page. Info tags are
particularly useful in holding shared data in support of <a
href="TIBET-Data-Binding">TIBET Data Binding</a>. The can also be used to manage
shared attribute data.

### Phased Processing

TIBET's tag processing engine, the collected logic which converts your tag
"macros" into their runtime equivalents, works in a phased fashion.

At a large-grained level there are 3 primary conceptual phases: compilation,
attachment, and detachment. Within each large-grained conceptual phase TIBET has
specific phases it uses to process tags and it runs them in order to ensure
proper operation.

Here's the default list taken from the current codebase:

```javascript
//  A set of phase types used when 'attaching' content to a visual DOM
TP.core.TagProcessor.Type.defineConstant(
    'ATTACH_PHASES', TP.ac(
    'TP.core.AttachDOMPhase',       //  Late additions to the DOM needed for
                                    //  visual structuring
    'TP.core.AttachEventsPhase',    //  ev: namespace. NOTE others can generate
    'TP.core.AttachSignalsPhase',   //  on: namespace (for non-native events)
    'TP.core.AttachDataPhase',      //  model construct et. al.
    'TP.core.AttachInfoPhase',      //  other info tags (acl:, dnd:, etc)
    'TP.core.AttachBindsPhase',     //  data bindings in the bind: namespace
    'TP.core.AttachStylePhase',     //  CSS is near end so display: none can
                                    //  flip late
    'TP.core.AttachCompletePhase'
));

//  A set of phase types used when 'detaching' content from a visual DOM
//  Note how these are reversed from the attach phases, to give things that rely
//  on these phases chance to unwind in reverse order.
TP.core.TagProcessor.Type.defineConstant(
    'DETACH_PHASES', TP.ac(
    'TP.core.DetachStylePhase',
    'TP.core.DetachDataPhase',
    'TP.core.DetachBindsPhase',
    'TP.core.DetachInfoPhase',
    'TP.core.DetachSignalsPhase',
    'TP.core.DetachEventsPhase',
    'TP.core.DetachDOMPhase',
    'TP.core.DetachCompletePhase'
));

//  A set of phase types used when 'compiling' or transforming content from one
//  representation into another.
TP.core.TagProcessor.Type.defineConstant(
    'COMPILE_PHASES', TP.ac(
    'TP.core.IncludesPhase',        //  xi:includes, CSS @imports, etc.
    'TP.core.InstructionsPhase',    //  ?tibet, ?xsl-stylesheet, etc.
    'TP.core.PrecompilePhase',      //  conversion to compilable form
    'TP.core.CompilePhase',         //  tag/macro expansion (ACT)
    'TP.core.TidyPhase',            //  move non-DTD content out of html:head
                                    //  etc.
    'TP.core.ResolvePhase',         //  resolve xml:base TP.core.URI references,
                                    //  decode etc.
    'TP.core.LocalizePhase'         //  adjust for browser, lang, etc.
));
```

Looking at the `COMPILE_PHASES` we can see that TIBET first processes any
includes or imports which might alter the target DOM. We then handle any
processing instructions in the DOM chunk. Next is any pre-compilation needed to
get the DOM ready for the core tag conversion process. Tags are then converted.
Once that has completed the DOM can tidy up, resolve any URL-sensitive
attributes, and perform browser and/or language specific localizations.

Phase processing is delegated by the engine to the TIBET type associated with
each phase, for example `TP.core.CompilePhase`. Phase types typically provide a
`queryForNodes` method and a `targetMethod` to be invoked on nodes which match
back to the `TagProcessor`.

Tags which implement a phase's target method have it invoked during that phase,
allowing each tag type to control if and when it will be messaged.

Here's the core list of method names tag authors can leverage by default:

```javascript
tagAttachDOM
tagAttachEvents
tagAttachSignals
tagAttachData
tagAttachInfo
tagAttachBinds
tagAttachStyle
tagAttachComplete

tagDetachStyle
tagDetachData
tagDetachBinds
tagDetachInfo
tagDetachSignals
tagDetachEvents
tagDetachDOM
tagDetachComplete

tagIncludes
tagInstructions
tagPrecompile
tagCompile
tagTidy
tagResolve
tagLocalize
tagCompileComplete
```

Most tags only implement a handful of phase methods, `tagCompile`,
`tagAttachDOM`, and `tagDetachDOM` being the most common.

### Event Handling

TIBET tags are full participants in <a href="TIBET-Signaling">TIBET's signaling
system</a> and benefit from a number of unique aspects of that infrastructure.
To get a full sense of what's possible we recommend you read up on signaling in
TIBET, particularly the sections discussing DOM and Responder signaling.

As a quick summary:

- DOM signals in TIBET all start with `DOM` such as `TP.sig.DOMClick`. DOM
  signals use TIBET's `DOM_FIRING` policy which implements a full
capture/target/bubble "V" for signals.
- Responder signals can have any name, but common ones mapped to DOM events will
  start with `UI`. The `TP.sig.UIActivate` signal is TIBET's responder version
of a click event.
- You can map a DOM signal to a Responder signal using `on:`. For example:
  `<button on:click="Save">Save</button>`. No add/remove listener logic is
needed in this case. On a 'click' the responder chain will be checked for 'Save'
handlers, not 'click' handlers.
- The responder chain extends beyond the DOM and includes the application's
  current controller stack, the application object, and the Sherpa if it's
running. The responder chain also implements a full capture/target/bubble V for
handler invocation.
- The DOM portion of the responder chain is computed using any `tibet:ctrl` and
  `tibet:tag` values found from the target to the document along the ancestor
chain. DOM elements without `tibet:ctrl` or `tibet:tag` are skipped. The
`tibet:ctrl` value, if any, is invoked before any `tibet:tag` value to allow
custom controllers to be applied to any tag.

Using `defineHandler` you can create handlers on your various tag and controller
objects which will _automatically_ be invoked by TIBET for matching events,
eliminating event-related boilerplate and helping to organize
your code for better modularity and long-term maintenance.

**It's important to remember that responder signal handlers are almost always
invoked on _instances_ rather than types, so you want to target `.Inst` with your
handler:**

```javascript
APP.demo.Application.Inst.defineHandler('Aha', function(aSignal) {
    APP.info('Application: ' + aSignal.getSignalName();
});
```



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

<a name="tagged" href="#"></a>
## Tags

<a name="templated" href="#"></a>
### Create A Templated Tag

To create the tag along with a stub stylesheet, template, and test file, use
the `tibet type` command with `--dna templatedtag`:

```bash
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

Once your tag has been created edit the tag's default template file, usually
found in `~app/public/src/tags`, and provide the content you required. Note that
you can nest TIBET tags. Also, **be careful to use XHTML for authoring
templates**.

<a name="compiled" href="#"></a>
### Create A Compiled Tag

To create the tag along with a stub stylesheet and test file, use
the `tibet type` command with `--dna compiledtag`:

```bash
$ tibet type demo:sample --dna compiledtag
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
Type DNA 'compiledtag' cloned to ~app_src/tags as 'sample'.
```

Unlike templated tags, compiled tags require coding to generate their display.
You'll want to implement a proper `tagCompile` method for your compiled tag
which generates and returns a new element or fragment in response to the source
element in the page.

```javascript
APP.demo.sample.Type.defineMethod('tagCompile',
function(aRequest) {

    /**
     * @method tagCompile
     * @summary Convert instances of the tag into their XHTML form.
     * @param {TP.sig.Request} aRequest A request containing the tag element
     *     to convert along with other optional processing parameters.
     * @returns {Element|Array<Element>} The element(s) to replace the inbound
     *     element with in the final DOM.
     */

    return this.callNextMethod();
});
```

<a name="addhandler" href="#"></a>
### Add A Signal Handler

Signal handling for most tags should be done using responder signals and the
`defineHandler` syntax provided by TIBET. Responder signals are more powerful
then their DOM counterparts with respect to creating widgets and leveraging them
with reusable controllers.

```javascript
APP.demo.sample.Inst.defineHandler('Aha', function(aSignal) {
    APP.info('demo:sample received an ' + aSignal.getSignalName();
});
```

Assuming you put the following markup in place...

```html
<demo:sample on:click="Aha"/>
```

...clicking your `<demo:sample/>` tag should result in invocation of your handler.


<a name="namespaced" href="#"></a>
## Namespaces

<a name="definens" href="#"></a>
### Define A New Namespace

TIBET automatically creates a root `APP` global which serves as a containing
namespace for all application-level components. In addition, each new project
automatically gets a namespace specific to that project. For example, if you
create the `hello` project TIBET will ensure there's an `APP.hello` namespace
with a `hello` prefix.

If you want to create new types or tags in a separate namespace you can create
and register one using the following steps:

```
//  Create the namespace object itself.
TP.defineNamespace('APP.sample');

//  Register it via a URN and provide a canonical prefix.
TP.w3.Xmlns.registerNSInfo('urn:app:sample', TP.hc('prefix', 'sample'));
```

Once these steps are complete you can create new tags or types in that namespace
by using it or its prefix depending on context.

---

<a name="coder" href="#"></a>
# code

`~lib/src/tibet/kernel/TIBETDOMTypes.js` contains the base logic for all DOM
types in TIBET including `TP.core.ElementNode` which is the common root ancestor
for the four major tag types. You'll find ActionTag and InfoTag in that file.

`~lib/src/tibet/kernel/TIBETCoreTags.js` contains the base logic for the
UI-based tags, CompiledTag and TemplatedTag as well as their common supertype
'CustomTag'.

`~lib/src/tibet/kernel/TIBETWorkflowDOMTypes.js` contains the
`TP.core.TagProcessor` and the various phase definitions used for tag
processing.

`~lib/src/tibet/kernel/TIBETSignalTypes.js` contains a number of the more common
signals in the DOM and Responder hierarchy for reference.

Specific examples of custom tags of various forms can be found in the Sherpa
source tree rooted at `~lib/src/tibet/tools/sherpa`.
