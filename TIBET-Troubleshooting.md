If you're having problems with TIBET this guide may help. We keep it updated
with the latest information about common issues and workarounds.

If you don't see an answer to your problem here be sure to take advantage of the
following support resources:

- search the <a target="_blank" href="https://groups.google.com/forum/#!forum/tibetjs">tibetjs group</a>,<br/>
- scan the <a href="https://github.com/TechnicalPursuit/TIBET/issues">TIBET issue list</a>,<br/>
- message us <a target="_blank" href="https://twitter.com/tibetjs">@tibetjs</a>,<br/>
- contact us via <a href="mailto:tibet@technicalpursuit.com?subject=TIBET&amp;body=Hi%2C%0A%0AI%20have%20a%20question%20about%20TIBET...%0A%0A%0AThanks!%0A%0A">email</a>.

We'll try to get you an anwser as quickly as possible.

---

<a name="toc" href="#"></a>
## Contents

#### [Installation](#install)
- [Installing From Git](#gitinstall)

#### [Packager](#pkgr)
- [Packager Fails To Complete](#pkgfail)

#### [PhantomJS](#phantom)
- [TypeError: undefined is not a constructor](#typeerror)

---

<a name="install" href="#"></a>
## Installation

<a name="gitinstall" href="#"></a>
#### Installing From Git

A common issue when deciding to install TIBET via Git is that the Git-based
installation and `npm` installation can conflict. The solution is to be sure to
uninstall any `npm` version of TIBET you've installed, then install following
the <a target="_blank"
 href="https://github.com/TechnicalPursuit/TIBET#gitinstall">instructions for Git installation</a>.


<a name="pkgr" href="#"></a>
## Packager

<a name="pkgfail" href="#"></a>
#### Packager Fails To Complete

The current TIBET packager doesn't like '%%' and rewrites them into strange
combinations, so break up sequences using a '+' such as:

Change this:

```
"%%",
```

To this:

```
"%" + "%"
```

<a name="phantom" href="#"></a>
## PhantomJS

<a name="typeerror" href="#"></a>
#### TypeError: undefined is not a constructor

This error is a favorite way for PhantomJS to report that you tried to invoke a
function that doesn't exist. A common example is using the wrong method name for
an assertion in unit tests:

```
TP.core.URIRouter.Type.describe('compilePattern',
function() {
    var router;
    this.before(function() {
        router = TP.sys.getRouter();
    });

    this.it('compiles simple strings', function(test, options) {
        var result;
        result = router.compilePattern('fluffy');

        //  NOTE: isEqual isn't the right one...it's isEqualTo
        test.assert.isEqual(result.first(), /fluffy/.toString());
    });
});

not ok - compiles simple strings error: TypeError: undefined is not a constructor (evaluating 'test.assert.isEqual(result.first(), /fluffy/.toString())').
```

