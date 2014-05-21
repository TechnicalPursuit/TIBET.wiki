## Introduction

The [TIBET Shell](The-TIBET-Shell) and [Tag Library](The-TIBET-Tag-Library) give
you a lot of raw material for scripting your applications via markup. In this
document we'll explore some common scenarios which should help you get more out
of the shell and tag library.

To get the most out of this document you should be familiar with the
[Shell](The-TIBET-Shell), [Tag Library](The-TIBET-Tag-Library), and
[Console](The-TIBET-Console). If you haven't reviewed those documents we'd
recommend you do that before working through the examples presented here.

This document is presented in an expanded cookbook format and focuses on TSH. If
you'd like help with general TIBET recipes see the
[TIBET Cookbook](The-TIBET-Cookbook).

### Variables

!!! TODO !!!

#### Setting a variable:

In TSH there are two different kinds of variables, regular JS variables and
'shell variables'.

Setting a regular JS variable works like how you might think:

```js
x = 1;
```

Setting a shell variable works by using the TSH's built-in ':set' command:

```bash
:set y 100
```

It is important to note that the TSH will 'normalize' shell variables into a
uppercase word prefixed by a dollar sign (`$`). So the statement above will
produce a variable named `$Y`. It can be echoed to the console by:

```bash
$Y
```

### Tags As Commands

!!! TODO !!!

```xml
//  Draw a red circle
<svg:svg width="100" height="100"><svg:circle cx="50" cy="50" r="25" fill="red"/></svg:svg>
```

```xml
//  Draw a blue rect:
<svg:svg width="100" height="100"><svg:rect x="25" y="25" width="50" height="50" fill="blue"/></svg:svg>
```

```xml
//  Invoke a rich text editor:
<xctrls:richtext/>
```

```xml
//  Invoke a Google Map:
<xctrls:map type="google"/>
```

It is also possible to use a JavaScript variable as a value to an argument of a
tag. This tag can either be a custom tag or a platform-supported tag, as it is
here with an XHTML `<img>` tag:

```js
//  Compute the MD5 hash of an email address
myID = TP.hash("bedney@technicalpursuit.com", TP.HASH_MD5);
//  Use it in the <img> tag to get a gravatar image
<html:img src="http://www.gravatar.com/avatar/${myID}"/>
```

### Formatting Output

TSH is an object shell. By design the internal machinery of TSH does no
formatting of output, but leaves that to whatever type the system has configured
to process output for display at the very end of the process of displaying
output.

TSH does allow you to control the output formatting of data - by using pipes
(`.|`) (i.e. the 'transformational' pipe syntax).

For more information about TIBET format expressions and TIBET Templating, see
[TIBET Templating](TIBET-Templating).

#### Formatting using String templates

There are a variety of ways to format output in TSH - the simplest is to use a
String as a template, using TIBET's templating syntax:

##### Numbers

```bash
#   Simply reflect the value into a template String with no formatting of the value itself
1 .| 'The number is: {{value}}'
```

```bash
#   Format the numeric value to always have two places after the decimal.
137.3 .| 'The number is: {{value .| #{##.00}}}'
```

##### Strings

```bash
'4582022' .| 'Phone: {{value .| @{@@@-@@@@}}}'
```

##### Dates

```bash
TP.dc() .| 'Today is: {{value .| %{dddd}}}'
```

##### Arrays

```bash
TP.ac(1, 2, 3) .| 'The numbers are: {{value}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, 3) .|* :as format="The numbers are: {{value}}"
```

```bash
TP.ac(1, 2, 3) .| 'The first number is: {{value.0}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, 3) .|* :as format="The first number is: {{value.0}}"
```

##### TP.lang.Hash

```bash
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| 'Hi {{value.foo}}'
TP.hc('firstName', 'Bill', 'phone', '458200') .| 'Hi there {{firstName}}. Your number is: {{phone .| @{@@@-@@@@}}}'
```

##### TP.core.ElementNode

```bash
TP.tpelem('<foo><baz bar="moo"/></foo>') .| 'The element with a bar attribute
is: {{./*[@bar] .| String}}'
TP.tpelem('<foo><baz bar="moo"/></foo>') .| 'The name of the element with a bar attribute is: {{./*[@bar] .| {{localName}}}}'
```

#### Formatting using TIBET types

!!! TODO !!!

##### Numbers

##### Strings

##### Dates

##### Arrays


Treat the entire collection as the item to format:

```bash
TP.ac(1, 2, "that's cool") .| '{{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, "that's cool") .| :as format=html:ul
```

Combining with literal text:

```bash
TP.ac(1, 2, "that's cool") .| 'Items are: {{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, "that's cool") .| :as format="Items are: {{value .| html:ul}}" [BUGGY]
```

Treat each item in the collection as the item to format and produce a single
String as the output (by embedding the auto-iterate in the format itself):

```bash
#   Note the embedded 'splat pipe' syntax in the formatting expression to trigger auto-iterate
TP.ac(1, 2, "that's cool") .| '{{value .|* html:ul}}'
#   OR (using the 'tsh:as' command - note the 'repeat' flag parameter to trigger auto-iterate):
TP.ac(1, 2, "that's cool") .| :as format=html:ul -repeat
```

Combining with literal text:

```bash
TP.ac(1, 2, "that's cool") .| 'Individual items are: {{value .|* html:ul}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, "that's cool") .| :as format="Individual items are: {{value .|* html:ul}}"
```

Treat each item in the collection as the item to format and produce an Array as
the output (by using the 'splat pipe' (`.|*`) in the shell itself and causing
each item to be run through the formatter separately):

```bash
#   Note the embedded 'splat pipe' syntax in the piping expression to auto-iterate
TP.ac(1, 2, "that's cool") .|* '{{value .| html:ul}}'
#   OR (using the 'tsh:as' command - no 'repeat' flag parameter needed here to auto-iterate):
TP.ac(1, 2, "that's cool") .|* :as format=html:ul
```

Combining with literal text:

```bash
TP.ac(1, 2, "that's cool") .|* 'Item at: {{$INDEX}} is: {{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.ac(1, 2, "that's cool") .|* :as format="Item at: {{$INDEX}} is: {{value .| html:ul}}" [BUGGY]
```

#### TP.lang.Hash

Treat the entire collection as the item to format:

```bash
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| '{{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| :as format=html:ul
```

Combining with literal text:

```bash
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| 'Items are: {{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| :as format="Items are: {{value .| html:ul}}" [BUGGY]
```

Treat each item in the collection as the item to format and produce a single
String as the output (by embedding the auto-iterate in the format itself):

```bash
#   Note the embedded 'splat pipe' syntax in the formatting expression to trigger auto-iterate
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| '{{value .|* html:ul}}'
#   OR (using the 'tsh:as' command - note the 'repeat' flag parameter to trigger auto-iterate):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| :as format=html:ul -repeat
```

Combining with literal text:

```bash
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| 'Individual items are: {{value.|*html:ul}}'
#   OR (using the 'tsh:as' command):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| :as format="Individual items are: {{value .|* html:ul}}" [BUGGY]
```

Treat each item in the collection as the item to format and produce an Array as 
the output (by using the 'splat pipe' (`.|*`) in the shell itself and causing
each item to be run through the formatter separately):

```bash
#   Note the embedded 'splat pipe' syntax in the piping expression to auto-iterate
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .|* '{{value .| html:ul}}'
#   OR (using the 'tsh:as' command - no 'repeat' flag parameter needed here to auto-iterate):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .|* :as format=html:ul
```

Combining with literal text:

```bash
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .|* 'Item at: {{$INDEX}} is: {{value .| html:ul}}'
#   OR (using the 'tsh:as' command):
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .|* :as format="Item at: {{$INDEX}} is: {{value .| html:ul}}" [BUGGY]
```

#### Formatting using 'as' methods

```js
'hi: {{foo .| escapedHTML}}'.transform(TP.hc('foo', '<bar/>'))
'hi: {{foo .| escapedXML}}'.transform(TP.hc('foo', '<bar/>'))
```

#### Formatting using embedded markup templates

##### JSON templates

```xml
jsonp://ajax.googleapis.com/ajax/services/search/web?v=1.0&q=football&start=10 .> gStuff

gStuff

.|

<tsh:transform id="GoogleNestedTransform" tsh:root_template="resultGroup">
    <tsh:template tsh:type="text/javascript" tsh:name="resultGroup" tsh:root="true">
        <![CDATA[
        <span class="googleResults" xmlns="http://www.w3.org/1999/xhtml">
            <span class="estimatedResultCount">\${data.responseData.cursor.estimatedResultCount}</span>
            <table>
            \{{data.responseData.results .|* resultRow}}
            </table>
        </span>
        ]]>
    </tsh:template>
    <tsh:template tsh:type="text/javascript" tsh:name="resultRow">
        <![CDATA[
        <tr class="googleResultRow" xmlns="http://www.w3.org/1999/xhtml">
            <td>\{{unescapedUrl}}</td>
            <td>\{{title}}</td>
            <td>\{{content}}</td>
        </tr>
        ]]>
    </tsh:template>
</tsh:transform>

.|

tibet://uicanvas/#myDiv
```

##### XML templates

```xml
TP.hc('firstName', 'Bill', 'lastName', 'Edney')

.|

<tsh:transform id="XMLTestTransform" tsh:root_template="main">
    <tsh:template tsh:type="application/xml" tsh:name="main" tsh:root="true">
        <span xmlns="http://www.w3.org/1999/xhtml">
            <h1>First Name: \${firstName}</h1><br/>
            <h1>Last Name: \${lastName}</h1><br/>
        </span>
    </tsh:template>
</tsh:transform>

OR

TP.hc('firstName', 'Bill', 'lastName', 'Edney') .| .~app_tsh/xml_test.tsh

-- JS templates --

TP.hc('firstName', 'Bill', 'lastName', 'Edney')

.|

<tsh:transform id="XMLTestTransform" tsh:root_template="main">
    <tsh:template tsh:type="text/javascript" tsh:name="main" tsh:root="true">
        <![CDATA[
        <span xmlns="http://www.w3.org/1999/xhtml">
            <h1>First Name: \{{firstName}}</h1><br/>
            <h1>Last Name: \{{lastName}}</h1><br/>
        </span>
        ]]>
    </tsh:template>
</tsh:transform>

OR

TP.hc('firstName', 'Bill', 'lastName', 'Edney') .| .~app_tsh/js_test.tsh
```

#### -asis flag

Sometimes you want to see markup rendered in the output instead of what it looks
like 'under the covers'. You can do this by specified the `-asis` flag to some
commands, most notably the `:as` command:

```bash
TP.ac(1, 2, "that's cool") .|* :as format=html:ul -asis
```

Sometimes you want to see rendered markup without further formatting. It is
possible to use the `-asis` flag without the `format` attribute:

```bash
TP.ac(1, 2, "that's cool") .|* '{{value .| html:ul}}' .| :as -asis
```

### Helpers:

!!! TODO !!!

```
TP.hc('foo', TP.hc('bar', TP.hc('goo', 'googoo', 'moo', 'moomoo'))) .| '<ul>{{:if foo.bar}}<li>{{goo}}</li><li>{{moo}}</li>{{/:if foo.bar}}</ul> and then there\'s: {{foo.bar.moo}}'

TP.hc('foo', TP.ac(TP.hc('goo', 'googoo1', 'moo', 'moomoo1'), TP.hc('goo', 'googoo2', 'moo', 'moomoo2'))) .| '<ul>{{:for foo}}<li><span>{{goo}}</span><span>{{moo}}</span></li>{{/:for}}</ul>'

```

### Useful formatting examples

#### Creating an XHTML \<select> element from a TP.lang.Hash

```
TP.hc('lastName', 'Edney', 'firstName', 'Bill') .| '<html:select>${value.|*html:option}<\/html:select>'
```

#### Creating an XHTML \<select> element from an Array

```
TP.ac(1, 2, "that's cool") .| '<html:select>${value.|*html:option}<\/html:select>'
```

#### Creating an XHTML \<form> element from a TP.lang.Hash

```
TP.hc('Last Name', 'Edney', 'First Name', 'Bill', 'Is Employee', true, 'Emp Number', 1, 'Hire Date', TP.dc(), 'Emp Level', TP.ac(1, 2, 3)) .| :as format=html:form -repeat
```

# Data Access

Note that all of the following examples, except for the ones that use the 'jsonp://' protocol, are accessing servers that have 'CORS' capability enabled.

For many of these examples, you may assume a CouchDB server running at http://www.technicalpursuit.com with a database named 'testdb'.

### Access a URL:

#### HTTP GET

```
http://s3.amazonaws.com/testbucket/testdata

//  Note the '-refresh' here to force a server fetch and not rely on the cache.
http://www.technicalpursuit.com/testdb/_all_docs -refresh
```

#### HTTP POST

```
http://www.technicalpursuit.com/testdb/testrecord tsh:verb="post" .[[ {"firstName": "scott", "lastName": shattuck"} .]]

//  An alternative to supplying the body like above is to redirect a variable
//  which stores the body content into the URL (note the '!' on the redirect,
//  forcing the flush to the server, and the omission of 'post' since that's the
//  default when redirecting into a URL):
dataStr = '{"firstName": "scott", "lastName": "shattuck"}';
dataStr .>! http://www.technicalpursuit.com/testdb
```

#### HTTP PUT

```
http://www.technicalpursuit.com/testdb/testrecord/shattuck tsh:verb="put" .[[ {"firstName": "spike"} .]]

//  An alternative to supplying the body like above is to redirect a variable
//  which stores the body content into the URL (note the '!' on the redirect,
//  forcing the flush to the server):
dataStr = '{"firstName": "spike"}';
dataStr .>! http://www.technicalpursuit.com/testdb/shattuck tsh:verb="put"
```

#### HTTP DELETE

```
http://www.technicalpursuit.com/testdb/testrecord/shattuck tsh:verb="delete"
```

#### File GET

```
file:///foofy.txt
```

#### JSONP GET

```
//  Query Google Search JSONP APIs for data on football
jsonp://ajax.googleapis.com/ajax/services/search/web?v=1.0&q=football&start=10

jsonp://www.google.com/calendar/feeds/c4o4i7m2lbamc4k26sc2vokh5g%40group.calendar.google.com/public/full?orderby=starttime&alt=json-in-script

jsonp://ajax.googleapis.com/ajax/services/feed/load?q=http%3A%2F%2Fwww.digg.com%2Frss%2Findex.xml&v=1.0

jsonp://ajax.googleapis.com/ajax/services/feed/load?q=http%3A%2F%2Fgroups.google.com%2Fgroup%2Fwave-protocol%2Ffeed%2Fatom_v1_0_msgs.xml&v=1.0

jsonp://ajax.googleapis.com/ajax/services/feed/load?q=http%3A%2F%2Fgroups.google.com%2Fgroup%2Fwave-protocol%2Ffeed%2Fatom_v1_0_msgs.xml&v=1.0&num=10&output=xml .> results

//  Query Yahoo YQL JSONP APIs for data on the weather
jsonp://query.yahooapis.com/v1/public/yql?v=1.0&format=json&q='select * from weather.forecast where location=63139'

//  Query Twitter tweets
jsonp://search.twitter.com/search.json?q=from:inforat
jsonp://search.twitter.com/search.json?q=from%3Ainforat
jsonp://search.twitter.com/search.json?q=from%3Ainforat&since_id=1479018795

jsonp://en.wikipedia.org/w/api.php?action=query&titles=Albert%20Einstein&prop=info&format=json
jsonp://en.wikipedia.org/w/api.php?action=query&titles=Albert%20Einstein&prop=links&format=json

//  CrunchBase
jsonp://api.crunchbase.com/v/1/search.js?query="cuil"

-- UN Data --

http://undata-api.appspot.com/data/index?user_key="3scale-833f2b2d0dff3913ea4dfa5a42c83ffd"
http://undata-api.appspot.com/data/query/Ratio%20of%20nurses%20and%20midwives%20to%20physicians?user_key="3scale-833f2b2d0dff3913ea4dfa5a42c83ffd"

-- Weather Underground --

http://api.wunderground.com/auto/wui/geo/GeoLookupXML/index.xml?query=63139

-- Google Finance --

http://finance.google.com/finance/converter?a=10&from=USD&to=GBP

http://finance.google.com/finance/converter?a=10&from=USD&to=GBP .> moneydata
moneydata .| /class=bld>(.+?)\</g .|* '${1}'
moneydata .| /">(.+?)<\/option/g .|* '${1}'

-- WebDAV --

'This is a test' .>! http://demo.sabredav.org/public/test.txt tsh:action=write tsh:username="testuser" tsh:password="test"

http://demo.sabredav.org/public/ tsh:action=listcoll
http://demo.sabredav.org/public/ tsh:action=read tsh:username="testuser" tsh:password="test"

http://demo.sabredav.org/public/footest tsh:action=makecoll -refresh

'This is some flubber!' .>! http://demo.sabredav.org/public/footest/flubber.txt tsh:action=write

http://demo.sabredav.org/public/footest/flubber.txt tsh:action=getprops -refresh

-- XMPP --

'This is' .>! xmpp:inforat@localhost?message;subject=A%20message%20for%20inforat;type=normal;id=message1;thread=7dae34
'This is' .>! xmpp:inforat@localhost?subject=A%20message%20for%20inforat;type=normal;id=message1;thread=7dae34 tsh:action=message

xmpp://testrat@localhost/inforat@infohost.com?subject=A%20message%20for%20inforat;type=normal;id=message1;thread=7dae34 tsh:action=message

-- GitHub --

http://develop.github.com/

jsonp://github.com/api/v2/json/user/search/bedney
jsonp://github.com/api/v2/json/user/show/bedney login=bedney token='8071cd66c2d219f754638619a21576d9'
jsonp://github.com/api/v2/json/repos/search/Foo-Project
jsonp://github.com/api/v2/json/repos/show/bedney

-- Amazon S3 --

'This is Bill. The time is: ' + TP.dc() .>! http://s3.amazonaws.com/theBucket/mystuff
'This is Jim. The time is: ' + TP.dc() .>! http://s3.amazonaws.com/jimBucket/jimStuff

http://s3.amazonaws.com/bedney/somestuff

http://s3.amazonaws.com/theBucket/mystuff
http://s3.amazonaws.com tsh:action="listBuckets"

http://s3.amazonaws.com/theBucket tsh:action="listKeysInBucket"

http://s3.amazonaws.com tsh:action="listBuckets" .> bucketInfo
firstElem = TP.tpelem(bucketInfo);
firstElem.get('//$def:Bucket/$def:Name/text()').collect(function (textNode) {return TP.val(textNode)});

-- Amazon SimpleDB --

'select * from myDomain' .>! https://sdb.amazonaws.com

https://sdb.amazonaws.com -refresh DomainName="myDomain" ItemName="myItem"

TP.hc('make', 'Chevy', 'model', 'Blazer') .>! https://sdb.amazonaws.com DomainName="myDomain" ItemName="myItem"

-- Google Docs --

http://docs.google.com docId="0Afwl9IpoPPh4ZHd2OGdqZ180ZGNiOHZ2aGM" .> docContent

'<h1>Merry Xmas from FoofyCat on: ' + TP.dc() + '!</h1>' .>! http://docs.google.com name="foofyCatXmas"

-- Freebase --

jsonp://www.freebase.com/api/service/mqlread?query=%7B%22query%22%3A%7B%22id%22%3A%22%2Fen%2Fnew_york%22%2C%22guid%22%3Anull%2C%22name%22%3Anull%2C%22%2Flocation%2Flocation%2Fcontainedby%22%3A%5B%5D%2C%22%2Flocation%2Fplace_with_neighborhoods%2Fneighborhoods%22%3A%5B%5D%7D%7D


```

#### Virtual URIs

!!! TODO !!!


```
~lib_tibet/json/html401_strict.json
```

### Access a URL - redirect output to a variable:

Content of any URL can be stored by redirecting into a variable:

```
//  Redirect the content of a virtual URI into a variable
~lib_tibet/json/html401_strict.json .> dtdInfo
```
```
//  Redirect the content of a 'jsonp://' URI into a variable
jsonp://ajax.googleapis.com/ajax/services/search/web?v=1.0&q=football&start=10 .> goodata
```
```
//  Redirect the content of an 'http://' URI into a variable
http://http://www.technicalpursuit.com/testdb/_all_docs -refresh .> dbsinfo
```

Note that URLs can refer to many different things in a TIBET application. By using a `tibet://` URL, you can refer to windows, documents and elements in a TIBET application. For instance, in the TDP, `top.UIROOT.screen_0` represents the first window in the TDP's set of windows it manages for application development. This can be accessed via the URL: `tibet://top.UIROOT.screen_0/`

Redirecting from this URL to a variable will capture all of the contents of the window's document into that variable:
```
tibet://top.UIROOT.screen_0/ .> winContent
```
Many times in a multi-screen application, it isn't desirable to 'hard code' that reference, but instead to use a reference that means 'the current UI canvas'. `tibet://` URLs use the `uicanvas` reference to mean 'current UI canvas'.
```
//  Equivalent to tibet://top.UIROOT.screen_0/ when 'screen_0' is the current UI
//  canvas
tibet://uicanvas/ .> winContent
```

It is also possible to redirect content into a Window, document or element. There are a variety of ways to refer to these items:
```
//  By XPointer bare name (i.e. ID)
'<b>Hey there guys!</b>' .> tibet://uicanvas/#top_background

//  By XPointer element() scheme - The body of an HTML document
'<b>Hey there guys!</b>' .> tibet://uicanvas/#element(/1/2)

//  By XPointer element() scheme - The first child of element with ID 'top_background'
'<b>Hey there guys!</b>' .> tibet://uicanvas/#element(top_background/1)

//  By XPointer xpointer() scheme - The body of an HTML document
'<b>Hey there guys!</b>' .> tibet://uicanvas/#xpointer(/html/body)

//  By XPointer css() scheme (the css() scheme is a TIBET extension) - The first child of element with ID 'top_background'
'<b>Hey there guys!</b>' .> tibet://uicanvas/#css(#top_background > *)

//  By canvas name (note that this will set the content of the entire document
//  so the examples above will no longer work).
'<b>Hey there guys!</b>' .> tibet://uicanvas
```

Sometimes, if you have a JavaScript reference to one of these items, you'll want to set or get the content **of the object referred to by the variable**.

Let's assume the following:

```
//  The TP.byId() call is a shortened form of document.getElementById()
backgroundElem = TP.byId('top_background');
```

Now, if we simply do:

```
'<b>Hey there guys!<\/b>' .> backgroundElem
```

that will just serve to set the backgroundElem to '\<b>Hey there guys!<\/b>'. It will *not* set the content of the element. To do that, we have to 'deference' the reference. In TSH, this is done by using curly braces: `{` and `}`:

```
'<b>Hey there guys!<\/b>' .> {backgroundElem}
```

Note that TIBET provides some special TSH variables that are preprogrammed to
commonly used constructs:

```
//  $CANVAS is set to the current UI canvas
'<b>Hey there guys!<\/b>' .> {$CANVAS}

//  From a file containing an HTML5 'canvas' test
~lib_tst/html5/xhtml_canvas.xhtml .> {$CANVAS}

```

!!!TODO!!!

To see more about the various kinds of URLs that TIBET can process, see...
To see more about the various special TSH variables, see...

------------------------

### Access a URL - pipe to Regex to filter:

By piping into a RegExp, we can filter the contents of a URL:

```
//  Load 'zips.txt' from the 'demo' directory and find all of those that are
//  located in any citie named 'WASHINGTON'
~/demo/zips.txt .| /WASHINGTON/g

//  Output only the data defined by the RegExp groups - this grouped data is
//  output onto the command line.
~/demo/zips.txt .| /"(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g
```

### Access a URL - pipe to Regex to filter - redirect output to a variable:

```
//  Only whole entries for locations in and around any cities named 'WASHINGTON'
//  redirected into 'anywashdata'
~/demo/zips.txt .| /WASHINGTON/g .> anywashdata

//  Only lat/lon entries for locations in and around any cities named 'WASHINGTON'
//  with the group data redirected into 'anywashlatlon'
~/demo/zips.txt .| /"(\d+)","(\S+)","WASHINGTON",([^,]+),([^,]+)/g .>
anywashlatlon

//  Only lat/lon entries for Washington, D.C. with the group data redirected
//  into dconlylatlon
~/demo/zips.txt .| /"(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .> dconlylatlon
```

### Access a URL - pipe to Regex to filter - format string for output

```
//  Data filtered into groups is supplied to the formatting string, which uses
//  numbered parameters to output the data into a particular format.

//  Print out all zip codes
anywashdata .|* 'Zip: ${1}'

//  Print out all zip codes, latitude and longitude data from Washington, D.C.
//  only
dconlylatton .|* 'Zip: ${2} Lat: ${3}, Long: ${4}'
```

### Access a URL - pipe to Regex to filter -  format string for output - write to a file in the 'TIBET-INF/tmp' directory (in the TDP):

```
 ~/demo/zips.txt .| /"(\d+)","(\d+)","DC","WASHINGTON",([^,]+),([^,]+)/g .|* 'Zip: ${2} Lat: ${3}, Long: ${4}' .>! http://localhost:8080/TIBET-INF/tmp/washziplatlon.txt
```

### Store the data variable value to a text file:

```
gooData .>! ~/demo/testdata.txt
```

### Pipe the data through a file holding an template:

```
//  The '@' symbol tells the shell to execute the content of the file (in this
//  case an 'executable template' tag):
goodata .| @gstuff_to_html.tsh
```

### Access a URL - and 'slice into' the data

```
//  Get the JSON data into a variable
~lib_tibet/json/html401_strict.json .> dtdInfo

//  All subtypes of TP.core.JSONContent (the object created from this URL) have
//  a 'data' property - so we must start there.

//  Slice into the data

//  1-level down slicing
dtdInfo .| 'data.entity'
dtdInfo .| 'data.element'

//  2-level down slicing
dtdInfo .| 'data.element.fieldset'

//  3-level down slicing
dtdInfo .| 'data.element.fieldset.attributes'

//  n-level down slicing - note the use of numeric indexes when we encounter
//  Arrayed data
dtdInfo .| 'data.element.fieldset.contentModel.expanded.0.sequenceGroup.children.0.orGroup.elements' .> fieldsetchildren
```
And another example:
```
//  Get the JSON data into a variable
jsonp://ajax.googleapis.com/ajax/services/search/web?v=1.0&q=football&start=10 .> gStuff

//  More slicing
gStuff .| 'data.responseData'
gStuff .| 'data.responseData.results'
gStuff .| 'data.responseData.results.0.unescapedUrl'

//  Using the slicing syntax within a formatting expression inside of a String.
//  Note the use of the indexing slice ([0:]). This causes an auto-iteration so
//  a collection of 'unescapedUrl' is returned.
gStuff .| 'All URLs: ${data.responseData.results.[0:].unescapedUrl}'

//  Store an intermediate result
gStuff.data.responseData.results .> theResults

//  Use a fancy formatting expression that will slice the first two items, get
//  their 'unescapedUrl' fields and pipe those through the 'html:td' element,
//  formatting them as table cells.
theResults .| 'A URL: ${[0:2].unescapedUrl.|*html:td}'
```

# 'Reflecting' on the TIBET system

#### Get the names of all instance methods on a TIBET type

It is possible to use TIBET calls to retrieve 'reflection' data about the running system. For instance, we can get all of the 'instance' methods on the TP.sig.Signal type:

```
TP.sig.Signal.getInstPrototype().getMethods()
```

This will return an Array of the actual JavaScript Function objects that are all of the instance methods on TP.sig.Signal. What you probably want is their actual name. As we learned earlier in accessing data as paths is that piping output through a JavaScript string will cause that String to act as a path access using `get()` (or format) of the data being piped. In this case, we want to go to each Function and execute `get('name')`. We do that this way (note that the multiple syntaxes for retrieving the methods are functionally identical):

```
TP.sig.Signal.getInstPrototype().getMethods() .|* 'name'
OR
TP.methods(TP.sig.Signal.getInstPrototype(), 'Inst') .|* 'name'
OR
TP.sig.Signal.getInstMethods() .|* 'name'
```

Note the use of the 'splat pipe' (`.|*`). This causes TSH to auto-iterate over whatever was handed to it as the data source (in this case the Array of Function objects representing instance methods on TP.sig.Signal).


#### Get the names of all instance methods on a TIBET type and filter to a particular list.

Many TIBET object types have quite a few methods. It would be nice to filter those down to a subset using a RegExp filter. The following TSH expression does that, filtering the list of instance methods down to ones starting with the word 'is':

```
TP.sig.Signal.getInstPrototype().getMethods() .|* 'name' .|?* /^is/
//  OR
TP.methods(TP.sig.Signal.getInstPrototype(), 'Inst') .|* 'name' .|?* /^is/
//  OR
TP.sig.Signal.getInstMethods() .|* 'name' .|?* /^is/
```

Note the use of the 'query splat pipe' (`.|?*`). This causes TSH to auto-iterate over whatever was handed to it as the data source and to use the supplied RegExp as a 'query' to filter the result set.

The 'TP' object in TIBET contains many methods, defined in files scattered throughout the system. It can be very useful to use reflection and filtering to find out which methods start with the word 'element':

```
//  For 'TP', it's best to use the 'getMethods' call, since all of it's methods
//  are considered local.
TP.getMethods() .|* 'name' .|?* /^element/
```

One last note on reflection. We might want to sort the end result list of our method names. We can do that by leveraging the `$_` variable, which allows 'regular JavaScript' to access the current input on the shell from a regular JavaScript expression:

```
//  Sort the result of querying 'TP' for it's methods starting with 'element'.
TP.getMethods() .|* 'name' .|?* /^element/ .| $_.sort()
```

# Custom Tags

In TIBET, writing a custom tag is one of the main ways of extending the system. Both custom GUI widgets and shell extensions are authored by writing a custom tag - because, in the end, that's what the TIBET shell is - a custom XML execution engine.

!!! TODO: Reference other documentation for authoring custom tags !!!

Once your custom tag is written, it can be loaded into a **running** TIBET engine via the ':import' command. This is necessary because the system had no knowledge of your new tag's code when it was started. Note that *any* TIBET code can be loaded in this fashion, not just custom tags (which are, after all, just chunks of TIBET code).

### Import a custom tag:

For this example, assume that our `app` directory has a subdirectory named `demo`. Also, assume that our custom tag is named `demo:sayhello` stored in the `TP.demo.sayhello.js` file and it has a supertype named `demo:Element` stored in the `TP.demo.Element.js` file.

Let's bring in the supertype for this custom tag type first:

```
:import href=~/doc/demo/demo_Element.js
```

Then import the tag itself

```
:import href=~/doc/demo/demo_sayhello.js
```

### Invoke a custom tag:

```
'Hi there' .| <demo:sayhello/>
```

## More examples of a custom tag:

### Encrypt a message:

```
"Hi there folks" .| <demo:encrypt key="Foo"/>

```

