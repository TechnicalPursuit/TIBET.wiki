Data binding is the common term used to describe mapping attributes of one or
more Model objects to one or more View objects in the user interface. As such,
data binding is a central feature MV\*C architectures and hence most modern web
frameworks.

In TIBET, data binding is essentially syntactic sugar for setting up
observations of `Change` signals coming from an underlying Model. For a two-way
bind there's a second layer of sugaring which maps a `Change` to a View to a
`set()` on the bound Model.

TIBET implements one-way and bi-directional data binding via
attributes in the TIBET-specific `bind:` namespace. You can also create
binds using double-brackets `[[ ]]`. This approach allows you to
define binds in markup for faster, more maintainable authoring.

Here's a simple example showing both a `bind:scope` and `[[ ]]` syntax:

```xhtml
<input type="text" bind:scope="urn:tibet:currentEmployee" value="[[lname]]"/>
```

Data binding in TIBET is also fully tooled. When you're using the Sherpa your
current bind information is automatically displayed in the Sherpa's HUD display
for easy reference.

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Bind authoring happens almost entirely in markup.
- Bind references use standardized URI and Path syntax.
- ValueHolders for dynamic data are easy to create and manage.
- Signal-driven operation makes for easy testing and mocking.
- Clear syntax differentiating binds from templating logic

<a name="tl" href="#"></a>
## tl;dr

Using TIBET's `bind:scope`, `bind:in`, `bind:out`, and `bind:io` attributes
along with more advanced options such as `bind:repeat`, you can quickly and
easily bind data to your UI regardless of whether it is JSON, XML, or a random
object.

To target specific aspects of your underlying Model object, TIBET allows
you to use an appropriate query syntax for the data in question such as
JSONPath, CSS Queries, XPath, or expanded TIBET path syntax (see
[TIBET-Paths](https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Paths) for
details).

For attribute values such as `class=` you can use a double-bracket syntax `[[
]]` to create binds. You can also use this syntax within element content. We
use `[[ ]]` for binds to avoid conflicts with `{{ }}` syntax which is used for
[TIBET templating](https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Templating).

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
object. TIBET URNs make great value holders.


---

<a name="toc" href="#"></a>
## In Depth

#### [Binding Cookbook](#cookbook)


---

<a name="cookbook" href="#"></a>
## Binding Cookbook

Coming soon...
