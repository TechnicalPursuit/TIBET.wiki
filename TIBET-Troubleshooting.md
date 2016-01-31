# Common Errors

# PhantomJS

## TypeError: undefined is not a constructor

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

# Packager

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

