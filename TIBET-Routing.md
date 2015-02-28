## Introduction

Server-side routing maps an incoming URL request to an appropriate handler and
is a key feature of how many modern server-side web frameworks function.

Client-side routing similarly maps changes to the URL to a handler, however,
using routing in your client-side code is not something to undertake lightly.

When you design client-side routes you're really designing bookmarks. Each
route presents the user with a unique URL they can store and trigger directly.

To fully reproduce a client-side route's state your handler code may have to
authenticate the user, restore state, navigate among "screens", or perform other
tasks, all while taking into consideration whether the user is running offline.

TIBET provides the URL mapping and client-side persistence APIs needed
to implement routes in your applications but we encourage you to be very
deliberate in your use of routes since they represent deep links/bookmarks.

Designing effective routes/bookmarks for your applications starts with
knowing your options for routable URL formats and current best practices.

### Semantic URLs

RESTful web services tend to use so-called Clean URLs or Semantic URLs
which rely entirely on a URL's path component to identify domain resources.

Modern routing solutions reflect a strong bias toward semantic URLs
in that their matching process focuses (sometimes exclusively) on the path
component.

Let's look at some example URLs in typical Rails format for context:

```
http://example.com
http://foo.example.com

http://foo.example.com/books
http://foo.example.com/books/new
http://foo.example.com/books/17
http://foo.example.com/books/17/edit

http://foo.example.com/books/17/authors
http://foo.example.com/books/17/authors/11
http://foo.example.com/books/17/authors/11/lname
```

The top two URLs are domain-only urls. These are known as 'root' requests in
Rails and they normally route to a default which returns the home page.

The second set of four URLs represent the four variations of a GET verb which
Rails will route by default (List, New, Show, and Edit respectively).

The last three URLs refer to a nested authors resource below the books resource.

#### Resource Nesting

Experience in the Rails community has shown that nesting resources any deeper
than a single level as shown here is not best-practice. Rather than nesting
deeper the preferred pattern is to move the nested resource up to the root of
the path so you can directly access that resource from the top level controller.

The best-practice URL which references the lname property of author/11 would be:

```
http://foo.example.com/authors/11/lname
```

Unfortunately, not all URLs are this straightforward.

### Legacy URLs

In contrast to Semantic URLs, what we call 'legacy' URLs often rely on both path
and parameter components to target a resource. For example, many legacy URLs use
a variation on ?id="x" rather than embedding IDs in the URL.

Here are a few examples of legacy URLs:

```
http://example.com/index.php?page=foo
http://example.com/index.php?page=consulting/marketing
http://example.com/products?category=2&pid=25
http://example.com/cgi-bin/feed.cgi?feed=news&frm=rss
http://example.com/services/index.jsp?category=legal&id=patents
http://example.com/kb/index.php?cat=8&id=41
http://example.com/index.php?mod=profiles&id=193
```

As you can see, legacy URLs can be a difficult thing to map consistently so we
don't recommend them for your server-side routing designs.

A closer look at URL syntax and the properties of each typical URL segment helps
clarify how to think about URL formatting from a TIBET perspective.

## URL Components

A standard HTTP(S) scheme URL has the following basic structure:

```
scheme://host[:port]/path[?params][#fragment]
```

Browsers never send the fragment portion to the server, it's specifically
reserved for the client. As a result the URL fragment has traditionally been
used to drive client-side functionality via onhashchange notifications etc.

While it is possible to change the URL via the `pushState` call in HTML5
browsers, we don't recommend overloading the server portion of the URL with
client state bookmarks since it blurs server and client responsibilities.

Bookmarks which leverage the base path portion of a URL may trigger 404s
when the user accesses them since the server may not know about the path.
Avoiding this problem requires both your server and client to know about every
route, increasing maintenance overhead and server dependencies.

We recommend you use a structured URL fragment which clarifies which portion of
the URL is client-focused and which portion is intended for the server.

A client-side URL following our recommendation would be structured as:

```
scheme://host[:port]/path[?params][#[fragment_path][?boot_params]]
```

In many cases you can simplify that URL dramatically, reducing it to:

```
scheme://host/path#fragment_path
```

Regardless of whether you're using fragment-based client URLs or the more recent
HTML5 `history.pushState` approach, TIBET looks at the URL components in a
consistent fashion as described below.

#### Scheme

Scheme is a fixed aspect of the URL, even with `history.pushState` so we do not
use scheme values in the computation of client-side routes.

#### Host

Host (domain) is a fixed aspect of the URL, even with `history.pushState` so we
do not use scheme values in the computation of client-side routes.

#### Port

Port (domain) is a fixed aspect of the URL, even with `history.pushState` so we
do not use scheme values in the computation of client-side routes.

#### Path

If you're using `history.pushState` you can manipulate the path portion of your
application launch URL to be any value you like. As a result TIBET treats
the path portion as routable and can use it during signal construction.

As stated earlier, we don't recommend this practice. Instead we recommend you
rely solely on aspects of the URL fragment since that portion of the URL is
never sent to the server and keeps the semantic meaning clearer.

#### Parameters

Explicit parameters for a request are provided by adding ? and the desired
key/value pairs to the URL in normal fashion.

```
http://example.com/help?t=foo       => Help params: {t: 'foo'}
```

NOTE that these "legacy URL" forms are never routed by TIBET. Parameters in the
server portion of the URL are never used by the TIBET client.

#### Fragment

The URL fragment, often referred to as the "hash", is the recommended control
point for driving client-side routing activity in TIBET.

In the context of routing TIBET treats the fragment as a normal `path[?params]`
section. In other words, TIBET will take the fragment and split it at the first
'?' as if it were a standard URL path[?params] segment.

Any portion in front of the first '?' in the fragment is referred to as the
"fragment path" and any portion after that '?' is managed like typical URL
parameters and referred to as the "fragment parameters".

URLs containing "path-only" fragments follow a form similar to:

```
http://127.0.0.1:1407#path
http://127.0.0.1:1407#/path
http://127.0.0.1:1407#path/path
http://127.0.0.1:1407#/path/path
```

URLs containing "parameter-only" fragments look like this:

```
http://127.0.0.1:1407#?param
http://127.0.0.1:1407#?param=value
http://127.0.0.1:1407#?param=value&param2=value
```

Combining both fragment path and parameter values gives you URLs of the form:

```
http://127.0.0.1:1407#path?param=value
http://127.0.0.1:1407#/path?param=value
http://127.0.0.1:1407#path/path?param=value&param2=value
http://127.0.0.1:1407#/path/path?param=value&param2=value
```

##### Fragment Paths

Like many other routing solutions, TIBET allows you to map different fragment
path patterns to a handler. The syntax of these mapping patterns is similar to
that found in Rails, which pioneered much of modern web URL routing.

Explicit portions of a URL path can be named explicitly. Parameterized portions
of the path typically use "tokens", values which start with a colon.

For example, a mapping for http://foo.example.com/authors/11/lname might be:

```
/authors/:authorId/lname
```

With the pattern above the handler for our route will be invoked with a
parameter named authorId whose value is 11.

We'll cover URL mapping syntax and handler configuration in detail in a moment
but first let's discuss fragment parameters.

##### Fragment (Boot) Parameters

Fragment parameters are a concept based on treating the fragment as a url in
itself, one that can have its own path and parameter segments split by `?`.

Fragment parameters are never used for routing by TIBET. We only route based on
changes to the "clean" or "semantic" URL fragment path segment.

Fragment parameters are reserved for use during TIBET startup to configure the
application's configuration variables and startup sequence.

For example, you can turn on trace-level logging during startup using a fragment
parameter of `boot.level` as shown below:

```
http://127.0.0.1:1407#?boot.level=trace
```

In the URL above the `#` starts the fragment and the `?` starts the
fragment parameter section. Additional parameters are separated with `&` just as
with a standard server-side URL parameter syntax.

Production configurations never require boot parameters on the URL so you can
normally rely on just a clean semantic path being presented to users.

## Routing Components

Like other routing solutions, the basic goals of TIBET routing are simple:

- respond to notifications of URL changes in a consistent fashion,
- find a handler (function or method) to dispatch the request to, and
- map various portions of URLs to parameters passed to the handler.

Because it's TIBET we have one additional goal:

- keep the resulting code organized and maintainable over time.

As we'll see shortly this latter goal has some implications for how TIBET
manages the mapping and lookup process when a routing event is triggered.

Let's start with how we get notified of potential route changes.

### Routing Triggers

URL changes which can impact a TIBET route are limited to the path and the
fragment path. These two segments of the URL can be changed either by the user
or by your code via HTML5's `pushState` call.

Since both hashchange and popstate events can be used to trigger routing,
TIBET provides a configuration variable, `uri.route`, which takes either
`hashchange` or `popstate` to define which event to rely on.

By default TIBET routes `hashchange` notifications and ignores popstate for
routing. This default is based on our recommendation that you keep client routes
and bookmarks restricted to client-only portions of the URL.

TIBET's built-in handling of routing events is managed by the TP.core.History
type. This type is the default handler for all history-related activity and is
available via `TP.sys.getHistory()` or from the application via `getHistory()`.

When hashchange or popstate events occur TIBET will automatically invoke the
current application's router to handle the routing process. You can also trigger
routing by signaling LocationChange or by invoking the router's route() call.

### The Router

All TIBET-generated applications provide a default router available via either
`TP.sys.getRouter()` or from the application via `getRouter()`.

The default router is TP.core.URIRouter, a type which handles route definition
and resolution processing using an approach that helps simplify route definition
and keep route handler code organized efficiently.

As with the routing trigger you can configure your own Router type by using the
`uri.router` configuration parameter and naming the type. The only requirement
is that your router handle the `route` and `definePath` router methods.

The discussions which follow regarding route definition and route resolution
describe the TP.core.URIRouter version of routing.

### Route Signals

In typical JavaScript routing solutions you map a pattern to a function, usually
in an order-dependent fashion. The first pattern matched determines the function
to invoke and any dynamic portions of the pattern are provided as parameters.

The pattern-to-function mapping approach is simple and effective, particularly
for smaller applications, but our experience shows it doesn't scale as well
for large applications with dozens of screens and perhaps hundreds of routes.

Since finding a handler for a route is quite similar to finding a handler for
any other event we decided to keep things unified and have the default TIBET
router manage routing as a special form of signal handling.

When `route()` is invoked it processes the list of defined paths in order and
finds the first match, just like any other router might. The difference is that
the function invoked by default is one which converts the URL to a signal.

Once the match processing function has been invoked TIBET fires the returned
signal, seamlessly blending routing with normal TIBET signal handling, allowing
you to leverage the responder chain, state-sensitive handler lookups, and all
the other features of <a target="_blank"
href="https://github.com/TechnicalPursuit/TIBET/wiki/TIBET-Signaling">TIBET
Signaling</a> in support of your routing logic.


### Route Definition

Interest in a URL path is expressed using the `definePath` router method.

Assume we want to process routes of the form:

```
http://127.0.0.1:1407#all
```

TIBET can handle that route by default, but let's assume it couldn't. We define
our interest in that route as follows:

```
TP.sys.getRouter().definePath('/all');
```

You might be asking "Where's the handler function?"

The answer is "Where you'd expect it to be for a signal named 'RouteAll'",
namely somewhere on the current responder chain, or more specifically the
current application controller stack.

For simple applications that normally means the application controller itself:

```
TP.core.Application.Inst.defineHandler('RouteAll',
function(aSignal) {
    TP.info('handling ' + aSignal.getSignalName());
});
```

Leveraging the responder chain and signaling means your route handler functions
stay organized along with all your other event handlers. It also means you can
trigger them simply by signaling the appropriate RouteChange signal.

### Default Routes

TIBET's default route definitions can often handle simple routing patterns
without the need for you to do anything but define a signal handler.

Let's look at a few examples of default route usage.

#### Root Routes

The default route definitions are designed to handle "root" routes, eg. routes
without any path value, by mapping them to a signal name based on the value of
the router's 'root' property, which defaults to 'Home'.

Any time the URL path changes to an empty value a signal for Route{root}
will be fired. Since this is built in you can handle root route requests in
TIBET simply by defining a handler for that signal.

```
TP.core.Application.Inst.defineHandler('RouteHome',
function(aSignal) {
    TP.info('handling ' + aSignal.getSignalName());
});
```

If we want to tie our home route to our previous "/all" value we can do that by
changing the root value for the router:

```
TP.sys.getRouter().set('root', 'All');

TP.core.Application.Inst.defineHandler('RouteAll',
function(aSignal) {
    TP.info('handling ' + aSignal.getName());
});
```

Coupling the above definitions with `TP.sys.getRouter().definePath('/all');`
means either `/` or `/all` will now trigger our RouteAll handler.

#### Path Routes

For URLs with a valid path value TIBET will automatically convert the path into
a camel-cased signal name, extracting any segments which are not valid JS
identifier values and treating them like parameters.

For example:

```
http://127.0.0.1:1407#all/the/things
```

will signal `RouteAllTheThings', while:

```
http://127.0.0.1:1407#all/23/things
```

will signal 'RouteAllThings' and give it a payload containing a parameter
named 'arg0' with a value of 23.

Keep in mind this process happens without any need to actually define the path
in question. TIBET simply takes the path apart and assumes any string values are
part of the signal name and anything else is a parameter.

### Custom Routes

When a default route isn't enough TIBET gives you several options for defining
specific route patterns. The simplest of these leverages built-in support for
routing "tokens", path segments prefixed with a colon much like Rails.

#### Tokenized Routes

TIBET supports simple tokenized paths via definePath. Any token names in the
path are treated as parameter names for the values which match those segments.

```
TP.sys.getRouter().definePath('/all/:count/things');
```

With this route definition in place http://127.0.0.1:1407#all/23/things will
still signal RouteAllThings, but now the parameter name will be `count` rather
than `arg0`.

You can have as many unique tokens in a path as you require.

#### Token Patterns

If you have a token you want to use that requires special pattern processing you
can define that using the `defineToken` method.

For example, if we want to force our :count token to be numeric we might define
the following token pattern:

```
TP.sys.getRouter().defineToken('count', /\d+/);
```

With the token definition above our route of `/all/:count/things` will only
match if the value for count matches the regular expression we've defined for
that token.

#### Regular Expression Patterns

You can use defineToken to create regular expression "segments" but you can
also define an entire path as a regular expression:

```
TP.sys.getRouter().definePath(/\/(.+)\/(\d+)/);
```

In cases where you're using regular expressions each captured portion will be
assigned to arg{N} where N is the index of that capturing block.

For the path above that means our first match will be arg0 and the
one-or-more-digits portion of the match will be named arg1.

If none of the approaches presented so far is sufficient you can provide your
own pattern-to-signal conversion function.

### Pattern Processing

You can change how URLs are converted into signals by provided your own pattern
processing function to definePath.

For example, you might decide any path that's just a number is a "global
navigation ID" which should trigger navigation to a specific screen in
an application of dozens or more screens.

Let's define a path and match processing function for global navigation:

```
TP.sys.getRouter().definePath(/^\/(\d+)$/,
function(path, match, names) {
    return TP.ac('RouteToScreen', TP.hc('screen', match[1]));
});
```

In the example above we've defined a pattern consisting of a leading / for the
path followed by one or more digits. When the path matches this pattern our
function will be invoked to return signal and parameter data.

The function we provide for pattern processing is passed the original path, the
results of running the route's regular expression match() call, and a list of
any token names found while processing the original path.

In our example's case we don't have tokens so we can't name the parameter and
there's no text to help us define a signal name to fire. Our best choice is to
custom-build the signal/payload pair.

Our single-line implementation returns a signal name of `RouteToScreen` and
names the first match value `screen` since we want handlers to be provided with
the screen number to navigate to.

The handler function itself might be defined as:

```
TP.core.Application.Inst.defineHandler('RouteToScreen',
function(aSignal) {
    TP.info('handling: ' + aSignal.getSignalName() + ' screen: ' +
        aSignal.at('screen'));
});
```

### Signal Processing

There's nothing "special" about how TIBET processes routing signals but knowing
how they are constructed can help you do some interesting things as you define
your routes and handlers.

The match-handing function for a path is intended to return an ordered pair
containing a signal type name and a hash containing signal payload parameters.

TIBET takes the signal type name and attempts to find that type and construct an
instance of it. If the name doesn't represent a unique type then TIBET creates a
RouteChange signal and sets the signal name instead.

RouteChange signals, like all other Change signals in TIBET, are fired using
what we call inheritance firing, a dispatch policy which traverses the
inheritance chain of the signal looking for the best handler match.

An interesting implication is that you can create your own RouteChange signal
hierarchy and implement handlers at whatever levels make sense for your
application giving you either chaining or fallback processing as needed.

