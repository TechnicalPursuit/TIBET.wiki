<img alt="TIBET Shell" src="./images/tsh.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
## wins

- Powerful object-oriented scripting with a constrained command set via tags.
- Access data via URL, pipe it, filter it, transform it, and redirect it to the
    UI.
- Seamless integration with application code by embedding command tags.
- Fully-integrated with the <a target="_blank" href="TIBET-Command-Line">TIBET
  CLI</a>. Access TSH from CLI and vice versa.
- Easily extensible using a common development paradigm -- custom tags.

<a name="tldr" href="#"></a>
## tl;dr

TIBET Shell, aka TSH, is a command interpreter whose normalized input form is
XML. When used interactively command input can be heavily sugared so you
are unaware of the XML. For example:
`~app/api/some.json .| 'xctrls:list' .> #list`.

Because it ultimately uses XML as an input format you can embed TSH in
application UI and trigger it via user events, allowing you to build up scripts
interactively and leverage them in your applications with minimal effort.

TSH supports input and output redirection as well as pipes which provide the
option for plucking, filtering, and transforming data between sources and sinks.

<img alt="TSH XML URL Pipe" src="./images/tdc_urlxmlpipe.png"/>
---
<div width="100%" align="center">Sample URL Pipe</div><br/>

In the example above we access an application package file URL and select the
value of the `data` slot for display in the TDC. This same script could just as
easily be triggered via a button in your UI, providing simple UNIX-like
scripting for your web applications.

TSH provides a built-in set of commands which you can view using `:help`.

<img alt="TSH Help" src="./images/tsh_help.png"/>
---
<div width="100%" align="center">TSH Help</div><br/>

In the sample above all built-in TSH commands appear to start with a colon (:).
In truth, they are all tags in the `tsh` namespace. The `tsh` namespace is the
default for interactive TSH, so the full names of the commands are `tsh:clear`,
`tsh:help`, and so on.

You can create your own commands simply by constructing one or more tags in your
own namespace(s) and ensuring they implement common TSH execution methods.



---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

As developers we've always found it invaluable to have an interactive command
line we could use for debugging and experimentation - a 'workspace' in Smalltalk
terms.

One of the first things we built in JavaScript was an interactive console for
evaluating JavaScript; nothing else existed circa 1997 ;). Simply eval'ing JS is
pretty limited though, so over the intervening years we added features like
history, aliases, variables, etc.

Eventually we found ourselves wanting a way to extend the shell's command set.
By that point we were starting to view tags as macros and we realized the
entire system could be unified via smart tags. The modern TSH was born.

What started out as a simple JavaScript evaluator has evolved into a powerful
way to script applications. Since TSH commands are just tags you can embed them
in applications, trigger them from your UI or code, and add your own commands.

Imagine telling your application to load a table with sorted employee data as
simply as:

```
~/api/employee.json .| $_.sort() .| 'html:table' .> #empTable
```

Welcome to TSH.

---

<a name="recipes" href="#"></a>
# cookbook

Coming soon...

---

<a name="coder" href="#"></a>
# code
