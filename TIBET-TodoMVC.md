[TodoMVC](http://todomvc.com) is a simple todo list specification
whose solutions provide a way to compare JavaScript frameworks. The
specification [requirements](https://github.com/tastejs/todomvc/blob/gh-pages/app-spec.md)
span the most common operations found in modern web applications
such as data binding and routing.

Solutions for TodoMVC have been created in dozens of JavaScript frameworks. This
document provides a walkthrough of implementing TodoMVC in TIBET.

<a name="wins" href="#"></a>
## wins

- Build the application yourself using the TIBET Sherpa.
- Build and test the entire application in roughly 15 minutes.
- End up with a unit-tested and componentized code base.

#### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

---

<a name="toc" href="#"></a>
## toc

#### [tl;dr](#tldr)
#### [Recap](#recap)

---

<a name="tldr" href="#"></a>
## tl;dr

Here's a quick screenshot of the TIBET version of TodoMVC. This is your goal:

---
<img alt="TIBET TodoMVC" src="./images/todomvc_overview.png"/>
---
<div width="100%" align="center">TIBET TodoMVC</div><br/>

Follow the steps below to create your own version in roughly 15 minutes.

#### Create the Project

```bash
tibet clone todomvc
cd todomvc
tibet init
```

#### Start the Server

```bash
tibet start
```

#### Launch Project App

Open the `todomvc` app in an HTML5-compliant browser using the following URL.
The fragment parameters inform the [TIBET Loader](TIBET-Loader) we want a
developer launch.

```bash
http://127.0.0.1:1407/#?boot.profile=development#developer&boot.unminified&boot.unpackaged
```

#### Halo on `todomvc:app` Tag

Activate the [TIBET Sherpa](TIBET-Sherpa) `halo` tool by using
`Shift-Right-Click` in the center of the application home page. The UI should
adjust to look similar to:

---
<img alt="Halo App Tag" src="./images/halo_apptag.png"/>
---
<div width="100%" align="center">Halo on todomvc:app tag</div><br/>

#### Open the Halo contextmenu

With the halo open, `Right-Click` to bring up the halo's context menu:

---
<img alt="Halo Context Menu" src="./images/halo_contextmenu.png"/>
---
<div width="100%" align="center">Halo Context Menu</div><br/>

Select `Edit Structure` to open an editor on the tag's markup:

---
<img alt="App Tag Editor" src="./images/apptag_editor.png"/>
---
<div width="100%" align="center">todomvc:app Editor</div><br/>


#### Edit `todomvc:app` Tag Markup

In the tag's markup editor alter the content to read:

```html
<header>Todos</header>
<todomvc:todos/>
<footer>
    ...credits...
</footer>
```

Hit `apply` to update the UI.

You should see header and footer text and a link whose text is `<todomvc:todos/>`.

---
<img alt="App Tag Apply" src="./images/apptag_apply.png"/>
---
<div width="100%" align="center">todomvc:app Apply</div><br/>


If everything looks as expected hit `push` to save your changes to the
[TDS](TIBET-Server). The UI will not update a second time but if you were to
reload at this point your edits would persist.

#### Create the `todomvc:todos` Tag

When using the Sherpa any unknown tags are rendered as placeholder links. Our
next task is to replace our `todomvc:todos` placeholder with a real
implementation.

Click the `<todomvc:todos/>` link.

TIBET will open an assistant which allows you to specify parameters for a
[TSH](TIBET-Shell) `:tag` command which will create `todomvc:todos` and add it
to our project. The assistant should reflect a proposed command of `:tag
--name='todomvc:todos'`:


---
<img alt="New Tag Assistant" src="./images/tofu_editor.png"/>
---
<div width="100%" align="center">New Tag Assistant</div><br/>

Hit `Run` to trigger creation of the new tag.

In response to the `:tag` command TIBET will:

- Invoke the TIBET CLI remotely to run the `tibet tag` command.
- Create a new `*.js`, `*.xhtml`, `*.css`, and `*_test.js` file.
- Add our new tag and test files to the project configuration.
- Live-source the new tag definition into the running application.
- Replace the current placeholder tags in the UI with the new tag.

#### Edit the `todomvc:todos` Tag



---

<a name="recap" href="#"></a>
## Recap


