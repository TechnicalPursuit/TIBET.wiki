...coming soon...

---

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

-
-
-
-
-

<a name="tl" href="#"></a>
## tl;dr

---

<a name="toc" href="#"></a>
## In Depth

#### [Localization Cookbook](#cookbook)

---

<a name="cookbook" href="#"></a>
## Localization Cookbook



### Registering Strings (Manually)

```
APP.fizzy.Application.Inst.defineHandler('AppDidInitialize',
function() {
    TP.core.Locale.registerStrings(
        {HELLO: 'Hello World!'});
});
```

