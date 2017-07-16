<img alt="Localization" src="./images/localize.png" height="128px" width="128px"/>

<a name="wins" href="#"></a>
# wins

---

<a name="tldr" href="#"></a>
# tl;dr

---

<a name="toc" href="#"></a>
# contents

## [concepts](#intro)

## [cookbook](#recipes)

- [Registering Strings (manually)](#regstrs)

## [code](#coder)

---

<a name="intro" href="#"></a>
# concepts

---

<a name="recipes" href="#"></a>
# cookbook

<a name="regstrs" href="#"></a>
### Registering Strings (Manually)

```
APP.fizzy.Application.Inst.defineHandler('AppDidInitialize',
function() {
    TP.core.Locale.registerStrings(
        {HELLO: 'Hello World!'});
});
```

---

<a name="coder" href="#"></a>
# code


