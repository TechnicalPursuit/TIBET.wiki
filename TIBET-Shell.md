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

Imagine telling your application to load a table with employee data as simply as:

```
~/api/employee.json .| $_.sort() .| 'html:table' .> #empTable
```

Welcome to TSH.

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Powerful object-oriented scripting with a constrained command set via tags.
- Access data via URL, pipe it, filter it, transform it, and redirect it to UI.
- Seamless integration with application code by embedding command tags.
- Fully-integrated with the <a target="_blank" href="TIBET-Command-Line">TIBET
  CLI</a>. Access TSH from CLI and vice versa.
- Easily extensible using a common development paradigm -- custom tags.

<a name="tl" href="#"></a>
## tl;dr

Summary...

---

<a name="toc" href="#"></a>
## In Depth

#### [TSH Cookbook](#cookbook)

---

<a name="cookbook" href="#"></a>
## TSH Cookbook
