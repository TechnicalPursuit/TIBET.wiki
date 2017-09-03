<img alt="TIBET Shell" src="./images/sherpa.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Interactive, top-down development with zero reload/compilation downtime.
- Extremely fine-grained editing focused on tags and their functionality.
- Add new tags, types, etc. without leaving your running application.
- Source edits automatically sync between client and server without reload.
- Extensible development framework supporting new inspectors, editors, etc.

<a name="tldr" href="#"></a>
# tl;dr

_NOTE: The Sherpa is currently considered a "preview" release. Additional
features and functionality will be added throughout Q4 so stay tuned!_

Built to enhance your development experience, Sherpa&#8482; leverages
the TIBET platform's unique features to support a seamless
prototype-to-production development flow.

Launch TIBET with a development profile to load the Sherpa and use Alt-Up to
activate it. The Sherpa will slide in around your application, providing a
heads-up display of your app.

<img alt="Sherpa Overview" src="./images/sherpa_overview.png"/>
---
<div width="100%" align="center">Sherpa&trade; Overview</div><br/>

Corner elements of the Sherpa house modal tools which slide out diagonally to
expose functionality. In the sample below the About panel is open:

<img alt="Sherpa About" src="./images/sherpa_about.png"/>
---
<div width="100%" align="center">Sherpa&trade; Modal Corners</div><br/>

Vertical edges house the HUD's various functional aspects including the current
focal point's DOM chain, style rules, <a target="_blank"
href="TIBET-Signaling#responderoverview">responder chain</a>, and <a
href="TIBET-Binding">binding</a>
information. Clicking a sidebar item allows you to instantly operate on the
current element in a fine-grained fashion:

<img alt="Sherpa Edges" src="./images/sherpa_overview.png"/>
---
<div width="100%" align="center">Sherpa&trade; HUD Edges</div><br/>

The <a target="_blank" href="TIBET-Console">TIBET Developer Console (TDC)</a>, a
dynamically sized command input cell, is found at the bottom of the Sherpa. Via
the TDC you can execute JavaScript or run <a target="_blank"
href="TIBET-Shell">TSH</a> commands that make development easier and more
productive, commands like `:test`:

<img alt="TIBET Developer Console" src="./images/tdc_test.png"/>
---
<div width="100%" align="center">Sherpa&#8482; Console (tsh> :test)</div><br/>

Top-center is the Inspector, a dynamic browse/inspect/edit tool which lets you
view your application's DOM, types, methods, data sources, and much more:

<img alt="Sherpa Inspector" src="./images/sherpa_inspector.png"/>
---
<div width="100%" align="center">Sherpa&trade; Inspector</div><br/>

One of the more powerful ways to leverage the Sherpa is via the 'Halo', TIBET's
answer to 'inspect element'.

The Sherpa Halo is activated by using [Shift-Right-Click] on any element in the
UI. Use [Shift-Click] anywhere in the UI to dismiss the Halo.

Focusing an element via the Halo
gives you access to a context menu you can use to access the element's template,
style, tests, and other functionality:

<img alt="Sherpa Halo" src="./images/sherpa_halo.png"/>
---
<div width="100%" align="center">Sherpa&trade; Halo</div><br/>

Most TIBET development consists of iteratively shifting the halo and refining
the resulting target tag in terms of its structure, style, state, and behavior.

The Sherpa is built entirely in TIBET so each tool we've outlined here is simply
a TIBET tag. You can build your own tools and commands by creating your own
tags.

The best way to learn about the Sherpa is to [**see it in action**](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A).

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

The TIBET Sherpa&trade; is a client-side development framework modeled on
Smalltalk, Morphic, and similar environments. The goal of the Sherpa is to
support an immersive, in-situ development flow that eliminates reload
cycles and file-centric thinking.

The design of the Sherpa is centered around the concept of a "heads-up display"
or HUD. As you work, the HUD reflects updates to your DOM, CSS, signaling,
binds, etc. in real-time, allowing you to edit in a fine-grained,
context-sensitive fashion.

<img alt="Sherpa Halo" src="./images/sherpa_halo.png"/>
---
<div width="100%" align="center">Sherpa HUD</div><br/>

Edits you make in the client via the Sherpa can be applied temporarily to
the client for review and testing, then pushed to the server for permanent
storage.

Likewise, edits you make on the server can propagate immedidately to the client
and be applied without reloading the page or flushing client-side data.

With the Sherpa you build your application interactively, from the top down,
adding detail with each iteration, working with a running application the entire
time.

### Loading

The Sherpa is loaded when you launch an application profile which includes the
Sherpa tag set. This is the default behavior when you launch a standard TIBET
project using a `development` profile URL. (See <a href="TIBET-Loader">TIBET
Loader</a> for more information on boot profiles).

When starting an application with the Sherpa the initial display will be
identical to your normal application display with one exception -- a
small TIBET logo will appear in the lower-right corner of your application:

<img alt="Sherpa Halo" src="./images/sherpa_inactive.png"/>
---
<div width="100%" align="center">Sherpa (inactive)</div><br/>

While it may not be visually apparent, the Sherpa actually "contains" your
application. On startup all TIBET applications run by virtue of a
`<tibet:root/>` tag. This tag renders either a `<tibet:sherpa/>` tag or your
application's home page. Rendering of the `tibet:sherpa` tag results in
construction of one or more iframes which handle display for the Sherpa. Your
application is loaded into one of these iframe-based 'screens'.

_NOTE: In the preview edition of the Sherpa only one screen is active. Future
versions of the Sherpa will support loading and managing multiple screens
simultaneously._

### Show / Hide

Clicking the TIBET Logo at the lower-right of your application will
toggle display of the Sherpa's HUD and other tools. You can also use
`Alt-UpArrow` as a keyboard shortcut to toggle the Sherpa's display to give you
a clear view of your application.

You can minimize the extent of the vertical sidebars using the small
circled-arrow icons at the top/bottom of each sidebar. The result is a fairly
minimal "frame" around your application:

<img alt="Sherpa Halo" src="./images/sherpa_minimized.png"/>
---
<div width="100%" align="center">Sherpa w/Minimized Sidebars</div><br/>

### Tofu

The Sherpa is designed to support a "top-down" or "prototype-to-production"
development model. This design is most apparent when considering the
Sherpa's "tofu" element...a feature that lets you create new tags "out of thin
air".

In the image below the "tofu" dispenser is the small white rectangle with the
dotted top edge at the center of the inspector toolbar:

<img alt="Tofu Dispenser" src="./images/sherpa_default_inspector.png" height="auto" width="80%"/>
---
<div width="100%" align="center">The Tofu Dispenser</div><br/>

Dragging out a new `tofu` element shifts the display to show you the outlines of
the various elements you can target. Hold down the `Option` key and the display
will rotate as you drag, allowing you to drop into elements that otherwise might
be inaccessible. You can also drop the `tofu` element into the Sherpa's DOM
sidebar either onto or between elements (the top-left HUD sidebar in the image
below):

<br/>

<img alt="Tofu Positioning" src="./images/tofu_positioning.png" height="auto" width="80%"/>

<div width="100%" align="center">Tofu Positioning</div><br/>

Once you drop the `tofu` element in your desired location one of two things will
occur. If you dropped into a compiled tag context you'll be presented with that
tag's `tagCompile` method so your new tag can be produced within that method. If
you dropped into a templated tag context a dialog will prompt you for
information about the new tag you want to insert:

<br/>

<img alt="Tofu Insertion" src="./images/tofu_insertion.png" height="auto" width="80%"/>

<div width="100%" align="center">Insert New Tag Dialog</div><br/>

For templated updates the Sherpa will automatically locate the proper position
in the targeted template and update it, letting you edit template files directly
via drag-and-drop.

Entering a non-existent tag name in the new tag dialog _does not trigger an
error_, instead it causes the system to render placeholder "tofu" like the
following display:

<br/>
<img alt="tofu" src="./images/tofu_new.png" height="36px" width="auto"/>
<br/>
<br/>

This kind of response to new or unknown information is a central theme of
TIBET's design. Rather than throwing an error Sherpa will often simply prompt
you to _teach it_ about the new tag, type, test, or other element you intend to
build.

Once you define your new tag's details you can click 'Create Type' to build it:

<br/>

<img alt="Type Assistant" src="./images/type_assistant.png" height="auto" width="80%"/>
<div width="100%" align="center">Type Assistant Dialog</div><br/>

Once the tag has been created the new type's code will automatically load,
replacing the `tofu` placeholder with your new tag. There's no need for further
editing.

_Note that what you see will vary based on the supertype you choose for your new
tag and its implementation of `tagCompile`. For example, inheriting from a
button type will likely result in a default rendering of that button type_.

### Halo

The Halo is Sherpa's answer to "inspect element", providing both a focal point
for your development as well as a number of other helpful features.

Halo display is toggled by the "boxed A" icon on the inspector's
lower toolbar, via `Shift-Right-Click`, or by clicking an element in the
Sherpa's DOM sidebar.

<img alt="Sherpa Halo" src="./images/sherpa_halo.png" height="auto" width="80%"/>
<div width="100%" align="center">Halo / HUD Display</div><br/>

The currently selected node for the Halo is always reflected in <a
href="TIBET-Shell">TIBET Shell</a> via the `$HALO` variable so you can interact
with it via the console.

A more common approach to working with `$HALO` is to leverage the HUD sidebars
or to right-click _inside the Halo_ to bring up the Halo's context menu.

The items in the Halo context menu are provided by the object being inspected so
display will vary not only by TIBET version but by the target tag type.

A few common options include:

- Inspect: Focus the Inspector on this element's type.
- Empty: Remove any child content.
- Delete: Remove this element from the DOM.

One of the more interesting options is "Make Custom Tag", which allows you to
use the current selection's DOM structure to populate a new tag template.

<br/>

<img alt="tofu" src="./images/halo_context_menu.png" height="auto" width="80%"/>
<div width="100%" align="center">Halo Context Menu</div><br/>

As with the 'from thin air' case, when creating a new tag type via the context
menu you will be presented with the 'Type Assistant' dialog (shown in the 'thin
air' example) so you can describe your new tag's supertype, namespace, etc.

Once your type has been created your Halo'd selection will be replaced with a
version of the newly created tag, fully rendered and ready for additional
alteration via the Halo.

As you select elements with the halo the Sherpa's four core HUD sidebar panels
will automatically show you DOM position, style rules, signal responders, and
bindings.

For example, in the image below we've selected an `<html:div>` which is a child
of the app tag, itself a child of the body, which is a child of the html
element. This div has four style rules applied to it, 3 responders, and a data
binding reference:

<img alt="Sherpa Halo" src="./images/sherpa_halo.png" height="auto" width="80%"/>

Selecting elements in a sidebar will trigger a context-sensitive operation:

- Clicking a DOM element causes the halo to focus on that element.
- Clicking a style rule will take you to that rule, allowing you to edit it.
- Clicking a responder tile lets you view signal handlers on that responder.
- Clicking a binding reference lets you adjust the data bindings.

Each operation is context-sensitive and any edits you make can be applied
immediately without reloading, allowing you to work quickly and interatively.

Planned Sherpa features include performing true "GUI builder" operations such as
cloning, resizing, styling, and so on by leveraging the "handles" on the halo.

---

<a name="recipes" href="#"></a>
# cookbook

Coming soon...

---

<a name="coder" href="#"></a>
# code

Code for the Sherpa is found in `~lib/tools/sherpa` and its subdirectories.
(Recall that `~lib` is the TIBET virtual path reference for the root of your
TIBET library installation).

The Sherpa tag, `<tibet:sherpa>`, is found in
`~lib/tools/sherpa/src/TP.tibet.sherpa.js`. This is the tag injected by the
`tibet:root` tag when it detects the Sherpa is enabled.

The core Sherpa controller is found in
`~lib/tools/sherpa/src/TP.core.Sherpa.js`. A number of other utility objects are
also found in that directory.

The majority of Sherpa functionality is found in custom tags in the `sherpa`
namespace. Most of these tags have their own directories below
`~lib/tools/sherpa`.


