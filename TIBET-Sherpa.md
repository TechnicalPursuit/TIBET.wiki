The TIBET Sherpa&trade; is a client-side development framework modeled on
Smalltalk, Morphic, and similar environments. The goal of the Sherpa is to
support an interactive, in-situ development flow that eliminates reload
cycles and file-centric thinking.

TIBET knows what file loaded each type and method, what template is responsible
for each UI element, what CSS files affect each DOM element. The Sherpa
leverages this information to streamline your workflow, letting you simply point
to an element and instantly access, alter, and save changes to its template,
style, and methods.

All edits you make in the client via the Sherpa can be applied temporarily to
the client for review and testing, then pushed to the server for permanent
storage.

Likewise, edits you make on the server can propagate immedidately to the client
and be applied without reloading the page or flushing client-side data.

With the Sherpa you build your application interactively, from the top down,
adding detail with each iteration, working with a running application the entire
time.


### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Interactive, top-down development with zero reload/compilation downtime.
- Extremely fine-grained editing focused on tags and their functionality.
- Add new tags, types, etc. without leaving your running application.
- Source edits automatically sync between client and server without reload.
- Extensible development framework supporting new inspectors, editors, etc.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [Sherpa&trade; Cookbook](#cookbook)

---

<a name="tl" href="#"></a>
## tl;dr

TIBET Sherpa is a browser-based IDE modeled on Smalltalk, Morphic,
and similar environments. Development is interactive, top-down, and extremely
fine-grained.

Changes synchronize between client and server without reloading
the page or flushing client-side data. New tags, types, and other features can
be added without compilation or reload delays, allowing your development process
to truly flow.

Launch TIBET with a development profile to load the Sherpa and use Alt-Up to
activate it. The Sherpa will slide in around your application, providing a kind
of heads-up display for TIBET developers as the initial screen below shows:

<img alt="TIBET Sherpa" src="./images/sherpa_overview.png"/>
---
<div width="100%" align="center">Sherpa&trade; Overview</div><br/>

Corner elements of the Sherpa house modal tools which slide out diagonally to
expose functionality. In the sample below the About panel is open:

<img alt="Sherpa About" src="./images/sherpa_about.png"/>
---
<div width="100%" align="center">Sherpa&trade; About Panel</div><br/>

Vertical edges house shortcuts to various functional aspects including <a
target="_blank" href="TIBET-Shell">TSH</a> commands, docked editors, the current
<a target="_blank" href="TIBET-Signaling#responderoverview">responder chain</a>,
binding information, etc.:

<img alt="Sherpa Edges" src="./images/sherpa_edges.png"/>
---
<div width="100%" align="center">Sherpa&trade; Edge Panels</div><br/>

The <a target="_blank" href="TIBET-Console">TIBET Developer Console (TDC)</a> is
found at the bottom of the Sherpa. Via the TDC you can access your application
and run <a target="_blank" href="TIBET-Shell">TSH</a> commands that make
development easier and more productive, commands like `:test`:

<img alt="TIBET Developer Console" src="./images/tdc_test.png"/>
---
<div width="100%" align="center">TDC / TSH :test</div><br/>

Top-center is the Sherpa Inspector, a dynamic browse/inspect/edit
tool which lets you access multiple resources including your application's DOM,
types, methods, data sources, and much more:

<img alt="Sherpa Inspector" src="./images/sherpa_inspector.png"/>
---
<div width="100%" align="center">Sherpa&trade; Inspector</div><br/>

One of the more powerful ways to leverage the Sherpa Inspector is via the
'Halo', TIBET's answer to 'inspect element'.

The Sherpa Halo is activated by using [Shift-Right-Click] on any element in the
UI. Use [Shift-Click] anywhere in the UI to dismiss the Halo.

Focusing an element via the Halo
gives you access to a context menu you can use to access the element's template,
style, tests, and other functionality by causing that element to be focused in
the Inspector:

<img alt="Sherpa Halo" src="./images/sherpa_halo.png"/>
---
<div width="100%" align="center">Sherpa&trade; Halo</div><br/>
---

You can customize the Inspector's behavior by overriding a common set of API
methods the Sherpa uses to query objects for their inspection and editing tools.

The Sherpa is built entirely in TIBET so each tool we've outlined here is simply
a TIBET tag. You can build your own tools by creating your own tags.

The best way to learn about the Sherpa is to [**see it in action**](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A).

---

<a name="cookbook" href="#"></a>
## Sherpa&trade; Cookbook






