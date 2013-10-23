Routing maps an incoming URL request to an appropriate handler. While this
process has existed on the server-side for years it's relatively new to the
client-side, due largely to recent HTML5 History API adoption by browsers.

The basic goals of every routing solution are simple:

- find a handler (function or method) to dispatch the request to, and
- map dynamic portions of URLs to parameters passed to the handler.

Before we describe routing in TIBET it's useful to review some of the existing
approaches. Rails, Backbone.js, and Express/Path.js provide examples of routing
which have found success in the developer community on both sides of the wire.

### Routing References

In Rails routes are URL pattern mappings you place in a single file, routes.rb,
used by the entire application. As each URL is requested an order-dependent
search for a matching entry is done. The first match wins and the URL and any
dynamic parameter data are passed to the controller/action mapped to the route.

Rails routing patterns use a colon (:) prefix for dynamic portions of the URL.
These portions are treated as existence patterns, effectively `(.+)` patterns.
If the URL matches the pattern then the value for each colon-prefixed segment
matched is provided as a named parameter to the action being invoked. Optional
parameters are wrapped in parentheses and the values of each parameter can be
further constrained via regular expression as needed.

The documentation on [Rails Routing](http://guides.rubyonrails.org/routing.html)
covers the majority of URL routing use cases. This is a great document to absorb
to get a sense of the full set of requirements for URL routing.

The client-side Backbone.js routing approach is a subset of Rails routing with a
few minor variations. As with Rails, Backbone.js patterns use a colon prefix for
dynamic portions of the URL. If you want to match more than one path segment you
can use '\*' as the prefix. Optional parameters use parentheses as in Rails.
Unlike Rails however, the routes themselves are defined in a subtype of
Backbone.Router you create and load with your application code. Also, Backbone's
approach doesn't currently support ordering of route patterns.

Another popular JavaScript approach is the one embodied by Express (and Path.js
on the client-side). In that approach a form of "routing API" exists where you
register a route via function call. In Express the function call takes a RegExp
and a callback such that URLs which match the RegExp route to the callback.
This is a good lightweight approach but it has several maintanance issues for
larger-scale applications.

### Routing In TIBET

In TIBET we wanted to avoid the maintenance problems associated with a single
large routing configuration file or object. We also wanted to avoid explicit API
calls which could be scattered throughout the code and which can add to issues
of determinism for routes as well as handler reuse. One final consideration for
TIBET routing is that we wanted a solution that would work on client and server.

This latter requirement, working consistently on server and client, means TIBET
tries to normalize the differences between how a URL is processed between the
client and server while maintaining verb and header context on the client.

# URL Components

A standard URL has the following basic structure:

    scheme://host[:port]/path[?params][#fragment]

Browsers never send the fragment portion to the server, it's specifically for
the client. As a result the URL fragment has traditionally been used to drive
client-side functionality via onhashchange notifications etc.

A typical client-side TIBET url format would be:

    scheme://host[:port]/path[?params][#fragment_path[?params]]

Since the server portion would normally not be interesting to the client (and
vice versa) TIBET defaults to essentially ignoring the path[?params] portion and
focuses on the #fragment\_path[?params]] portion of the URL in the client.

A simple transformation in which the path?params portion is replaced by 
the #fragment\_path?parameters portion results in a consistent URL format whose
only identifying characteristic is the leading '#' on the client-side.

    scheme://host[:port]/#fragment_path[?params]

Regardless of whether you're using fragment-based client URLs or the more
recent HTML5 History-based URL approach TIBET looks at the URL components in a
consistent fashion, using each component as described below.

### The scheme

For our purposes there are two schemes of primary interest: http and https. A
wide variety of other schemes exist and they are all supportable but clearly
the emphasis is on http and https.

Given that the difference between http and https revolves around security it's
important that the scheme be considered when computing both a responder chain
and a signal type, particularly on the server. 

We never want TIBET to route a secure request to a non-secure handler.

### The host

The host portion of a url provides us with an opportunity to help developers
organize functionality around domains and subdomains. By using the host to
inform a responder chain we achieve this goal. 

If we look at a domain of 'foo.xyzcorp.com' we can imagine that the subdomain
is a bit more specialized but there may well be common functionality which
could be shared for all xyzcorp.com sites. This realization means a URL of:

    http://foo.xyzcorp.com

Creates a partial responder chain (from most-specific to least-specific) of:

    FooXyzcorpCom -> XyzcorpCom

It's possible that a URL might change and hence the controller name would
need to be altered. This is simple to do in TIBET either by factoring your code
into reusable controller delegates which are assigned to multiple domain types
or by aliasing your type to more than one name.

### The port

On the surface the port isn't particularly interesting but it can provide us
insight into whether a particular application is running in production, test, or
development mode if there's a mapping between port number and the related mode.

For example, we might assume port 80 is production (in the absence of other
configuration settings), port 8080 is perhaps test/staging, and ports 3000
and 5000 are development mode ports. These assumptions can easily be either
turned off, remapped, or overridden via explicit TIBET configuration flags.

### The path

The 'path' portion of a URL is the portion from the '/' immediately following
the host[:port] segment up through any optional '?' signifying parameter data.

Processing the path is the most challenging part of routing since the path can
provide a random mix of controller, action, and implicit parameter data. The
added complexity here for TIBET is that we want to try to normalize the URL
based on any optional fragment portion which may be present.

The typical approach to path processing is to create patterns which effectively
pull apart the URL and try to map portions of it to named parameters. The route
pattern also provides the necessary controller/action or callback reference.

Pattern-based approaches to routing have been very successful.

At the same time, we've worked with Rails applications that had hundreds and
hundreds of routing entries. That's a maintenance headache no matter how you
slice it and it dilutes much of the value of convention over configuration.

Likewise, regex-driven routers work great in small applications, but they don't
scale as well to applications with hundreds of screens and actions.

TIBET approaches the problem in a slightly different fashion.

In TIBET every inbound URL's path is split into segments and these segments feed
directly into a routing process whose goal is to transform the URL request into
an event and responder chain. There's no pattern matching process involved
during path parsing other than the one which splits the path into segments based
on standard URL syntax.

### The parameters

Explicit parameters for a request are provided by adding ? and the desired
key/value pairs to the URL in normal fashion.

  http://foo.corp.com/help?t=foo       => Help params: {t: 'foo'}

There may also be implicit parameters which are part of the path portion of the
URL. We'll discuss how those are determined in a few moments.

### The verb

TIBET uses the verb to refine the Request name. For readability reasons TIBET
provides a set of common mappings between HTTP verbs and CRUD-oriented terms
(based on the original QUEL language verbs):

    POST          => Create
    GET           => Retrieve
    PATCH/PUT     => Update
    DELETE        => Delete

As you may know, Rails has 4 mappings for GET based on additional criteria:

    GET wo id     => List
    GET w/ id     => Show
    GET w /new    => New
    GET w /edit   => Edit

In the client you might argue there's no request verb but that ignores the fact
that the client is the request origin for all server calls. The client clearly
must know what verb it would use for a request. We call this the "verb context".
TIBET uses the current verb context to provide it with a verb, even for
client-side URL changes.

### The headers

Headers such as Accept and Accept-Language can provide useful data for the
client. In particular, many REST designs rely on the Accept header to provide
the desired mime type for the results. Common options for application/xml and
application/json are found in Rails for example.

TIBET uses header information as part of the signal name to help ensure that
if a request needs a specific data format the processing of that format can be
moved into a unique handler method.

As with client-side "verb context" there's a "header context", the current list
of headers which would be appropriate if the server were doing all the work.
Using the current header context TIBET can appropriate refine the signal name.

# URL Event Taps

Regardless of which side of the wire you're on TIBET includes logic whose goal
is to ensure any URL requests (aka URL changes) are captured, processed, and
queued with the appropriate Event Hub.

### Server URL Tap

Server-side URL trapping is relatively simple. In the [TIBET
Server](The-TIBET-Server) all inbound HTTP or HTTPS requests are routed through
a single hook which represents the server-side URL Event Tap. The server-side
Tap logic takes the inbound URL, verb, headers, etc. and creates the proper
signal name and payload. The newly formed signal is then queued with the Hub.

The specifics of how the different URL components are leveraged to arrive at a
signal name and payload represent what we call the "routing algorithm", which
we'll discuss shortly.

### Client URL Tap

Client-side routing activity is triggered by notifications that the browser URL
has changed in some fashion. With the advent of HTML5 History the means by which
these events are triggered can vary but TIBET's approach remains consistent.

TIBET's low-level hook file process sets up observations for the various
low-level events such as onhashchange which can potentially cause the current
URL to be changed. Events like onbeforeunload are also part of this process
since they represent a form of URLWillChange event we want to be aware of.

A URL change notification is also fired from TIBET's go2() function which is
often installed on elements during tag processing:

    <a href="TP.go2({original-href})"></a>

The client-side URL Event Tap includes a set of APIs which provide it with the
proper event notifications related to HTML5 History changes. These are based on
the foundation provided by History.js. See that GitHub project for more info.

TIBET always retains its memory about which URLs were used to load your
application's kernel and source code so TIBET is also always in a position to
recognize when you've altered the original server path component of the URL.

# Routing Algorithm

The "routing algorithm", as we call it, is a simple set of rules for how we
process the URL components, verb context, and header context, to arrive at a
consistent signal name and signal payload. The rest of TIBET URL routing is
handled by the Event Hub and the various policies and types which it uses.

The implication here is that the routing algoritm is actually embodied in the
URL Event Tap, not the Event Hub, and not some disconnected "router" object.

### Sample URLs

Let's look at some example URLs in typical Rails format for context:

    http://xyzcorp.com
    http://foo.xyzcorp.com

    http://foo.xyzcorp.com/books
    http://foo.xyzcorp.com/books/new
    http://foo.xyzcorp.com/books/17
    http://foo.xyzcorp.com/books/17/edit

    http://foo.xyzcorp.com/books/17/authors
    http://foo.xyzcorp.com/books/17/authors/11
    http://foo.xyzcorp.com/books/17/authors/11/lname

The top two URLs are domain-only urls. These are known as 'root' requests in
Rails and they normally route to a default which returns the home page.

The second set of four URLs represent the four variations of a GET verb which
Rails will route by default (List, New, Show, and Edit respectively).

The last three URLs refer to a nested `authors` resource below the `books`
resource. These URLs typically require a routing entry to process correctly.

##### Best Practices For Nesting

Experience in the Rails community has shown that nesting resources any deeper
than a single level as shown here is not best-practice. Rather than nesting
deeper the preferred pattern is to move the nested resource up to the root of
the path so you can directly access that resource from the top level controller.
The final URL which references the lname property of author/11 would, in
best-practice form, be: 

    http://foo.xyzcorp.com/authors/11/lname

So our examples here define what could be considered the minimal list of
best-practice URLs a REST-oriented process would need to route effectively.

























In addition to the URL the server also has access to several other pieces of
information relative to a request. In particular:

- request verb (GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD, TRACE)
- request headers (Accept, Accept-Language, etc.)




### URL Component Naming


Segment Routing ...............

Traditional routing approaches use routing tables containing patterns which are
used in an order-dependent search to find the first match to the URL's path. In
large applications it's not unusual to have hundreds or even thousands of such
routes in the application's route table.

With TIBET we wanted to eliminate the routing table idea since it inevitably
becomes a source of maintenance issues. Coupling that goal with our desire to
drive the framework via naming convention, reflection, and type-specialization
led us to leveraging a common path transformation, signals, and type methods.

When there's at least one segment in the path TIBET splits the path and treats
each segment value as a potential responder. Using the last of our example URLs
above that results in the equivalent of:

    var segments = [ 'books', 17, 'authors', 11, 'lname' ]

With some simple text processing and name checks we can turn that into:

    var responders = [ 'Lname', 'Authors', 'Books' ];

Notice that the list is inverted from the original URL order. This is the result
of TIBET's assumption that the further down the path you go the more specialized
you get. In other words, assuming it exists, the Lname controller would be the
best choice, followed by the Authors controller, followed by the Books
controller. The first one that exists and handles the related request wins.

For our example let's assume you only have a Books controller. All other
segments of the path are collected as argv, an implicit parameter which
accompanies the request. For this case we'd have an argv equivalent to:

    var argv = [ 17, 'authors', 11, 'lname' ];

The Books controller would be checked for a 'onRetrieve' handler and that
handler would be invoked with a Retrieve signal whose payload included argv.

Specializing ............

Our Books controller probably isn't the best place to implement this handler
since we can probably be a lot more efficient by querying directly from the
Author id. We can make that happen simply by implementing onRetrieve in an
Authors controller. In that case argv reduces to:

    var argv = [ 11, 'lname' ];

Note that we don't have to alter a routing table, we just implement the right
method in the right place and TIBET automatically routes it for us even though
_the URL didn't change_.

Named Parameters ................

Using argv[0], argv[1], etc. instead of nice semantic names isn't particularly
friendly. TIBET's answer to this is to let the controller tell us what it wants
the mappings to be. Assume we've implemented:

    Authors.setArgvNames([ 'id', 'slot' ]);

In this case when TIBET invokes a handler on the Author controller the request
will include both argv (which is always present) as well as named slots for 'id'
and 'slot' containing the values from argv[0] and argv[1] respectively.

If you might be invoked with different numbers of parameters you can change the
mappings simply by providing different arrays for each unique argv length.

Named parameters are useful for another aspect of the dispatching process. When
you provide names for argv TIBET alters the signal name dynamically and attempts
to find the best method using those names.

To continue with our example, we have an Authors controller which maps argv[0]
to 'id' and argv[1] to 'slot'. Using the number of parameters as a guide TIBET
will optionally try to find handlers named:

    onRetrieveIdSlot -> onRetrieveId -> onRetrieve

This behavior provides us insight into how TIBET manages the different
variations which might be viable for GET:

    GET http://foo.xyzcorp.com/books/17/authors           -> onRetrieve
    GET http://foo.xyzcorp.com/books/17/authors/11        -> onRetrieveId
    GET http://foo.xyzcorp.com/books/17/authors/11/lname  -> onRetrieveIdSlot

Note however that this behavior isn't limited to the GET verb. You can similarly
specialize for any verb/arglist combination.



# Fallback Routing

What happens if none of what's been discussed handles the request? In that case
you have a few options. 

Recall that the Application and domain controllers are always a part of every
resource request. As you might imagine, the URI type is also a part of every
responder chain.

You can map routes at the URI type itself if you insist. When using this
approach you provide regular expressions in an order-dependent list much like
when using Express. The only difference is that you don't provide a callback,
you provide one or more type names which make up the dynamic portion of the
responder chain and the signal name to be used. The construction of argv is
still done and the responder types still define how to map slots to names.

