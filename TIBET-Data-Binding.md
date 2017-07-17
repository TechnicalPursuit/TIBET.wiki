<img alt="Data Binding" src="./images/bind_arrows.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

- Bind authoring happens almost entirely in markup.
- Bind references use standardized URI and Path syntax.
- ValueHolders for dynamic data are easy to create and manage.
- Signal-driven operation makes for easy testing and mocking.
- Clear syntax differentiates binds from templating logic.

---

<a name="tldr" href="#"></a>
# tl;dr

coming soon...

In the meantime, see <a target="_blank" href="https://github.com/TechnicalPursuit/TIBET/blob/develop/test/src/bind/TP.bind_Tests.js">TIBET's binding tests</a> for numerous examples of TIBET binding.

Each test will typically ensure a data source, a markup template, and test
criteria. The markup template will show you the particular bind syntax being
used while the data source will help you analyze how the bind paths are
accessing the data.

*NOTE that the bind attribute parsing tests are not particularly helpful in
understanding how to construct or use binds*.


---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

In the context of web applications, data binding is the common term used to
describe observation of changes to one or more Model objects by one or more View
objects in a user interface. As such, data binding is a central feature MV\*C
architectures and hence most modern web frameworks.

In TIBET, data binding is syntactic sugar for setting up observations of
`Change` signals coming from a source object. For a two-way bind there's a
second layer of sugaring which maps a `Change` in a View to a `set()` on a
target object. All binds are ultimately implemented via <a
href="TIBET-Signaling">Signals</a>.

TIBET implements one-way and bi-directional data binding via
attributes in the TIBET-specific `bind:` namespace. You can also create
binds using double-brackets `[[ ]]` within markup, particularly within attribute
values. For example, this markup uses both a `bind:scope` and `[[ ]]` syntax:

```xhtml
<input type="text" bind:scope="urn:tibet:currentEmployee" value="[[lname]]"/>
```

All `bind:` sources and sinks are represented by <a href="TIBET-URIs">TIBET
URIs</a>, a standard way to refer to resources in the web and in TIBET. All
specific references use standards-based <a href="TIBET-Paths">TIBET Paths</a>
such as JSONPath or XPath depending on the source data format.

Using TIBET's `bind:scope`, `bind:in`, `bind:out`, and `bind:io` attributes
along with more advanced options such as `bind:repeat`, you can quickly and
easily bind data to your UI regardless of whether it is JSON, XML, or a random
object.

To target specific aspects of your source or sink TIBET allows
you to use an appropriate query syntax for the data in question such as
JSONPath, CSS Queries, XPath, or expanded TIBET path syntax (see
[TIBET-Paths](https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Paths) for
details).

For attribute values such as `class=` you can use a double-bracket syntax `[[
]]` to create binds. You can also use this syntax within element content. We
use `[[ ]]` for binds to avoid conflicts with `{{ }}` syntax which is used for
[TIBET Templating](https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Templating).

```xhtml
<span bind:scope="urn:tibet:currentEmployee">[[lname]]</span>
```

The core machinery of data binding, namely `Change` signals triggered from
`set()` calls, is univeral in TIBET. All TIBET-derived objects automatically
implement `set()` and can trigger `Change` signals if desired. In TIBET there is
no unique `Model` type or associated inheritance requirement. Any object can
serve as a Model, provided you name it.

All binds in TIBET ultimately refer to a TIBET URI object. [TIBET
URIs](https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-URIs)
manage their data content including being able to snapshot data
for undo processing. A specific URI subtype, `TP.core.URN`, provides a way to
give any data a public name and a URI reference, allowing you to bind to any
object.

Data binding in TIBET is fully tooled. When you're using the Sherpa your current
bind information is automatically displayed in the Sherpa's HUD display for easy
reference and manipulation.

---

<a name="recipes" href="#"></a>
# cookbook

Coming soon...

---

<a name="coder" href="#"></a>
# code

