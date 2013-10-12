Routing is the term used to define the process by which an incoming URL
request is matched to an appropriate handler. While this process has
existed for server-side processes for years it's relatively new to the
client-side of the web.

Before we describe how routing works in TIBET it's useful to review some
of the existing approaches to routing. Rails and Express provide a good
sampling of different approaches which have met with success in the
developer community on both sides of the wire.

### Routing References

The basic goals of every routing solution are simple:

- Find a handler (function or method) to dispatch the request to, 
- Map dynamic portions of URLs to parameters passed to the handler.

In Rails, where modern-day routing effectively originated, routes are
patterns you place in a single file, routes.rb, used by the entire
application. As each URL is requested an order-dependent search for a
matching entry is done. The first matching entry wins and the URL and
parameter data are passed to the controller#action pair for the route.

The Rails documentation on [routing](http://guides.rubyonrails.org/routing.html)
covers the majority of URL routing use cases. This is a great document
to absorb to get a sense of the full set of requirements for URL routing.

The Node.js-based Express framework approach is outlined at
<http://expressjs.com/api.html#app.routes>. The client-side Backbone.js
framework uses a variation on the Express approach. Other options such
as Path.js also exist and almost universally use an API-driven approach.

In essence the typical JavaScript framework approach to routing is to
respond to changes to the URL fragment (via onhashchange etc.) by
finding and triggering a handler function. These handler functions are
typically anonymous functions mapped via regular expression patterns.

### Routing In TIBET

In TIBET we wanted to avoid the maintenance problems associated with a
single large routing configuration file. At the same time we wanted to
avoid explicit API calls which could be scattered throughout the code
and which wouldn't drive any kind of naming consistency for handlers.

Our solution is to rely on the same patterns we've found effective for
signal processing, namely a responder chain and a Signal with a payload
where naming conventions are enforced by the framework itself.

One final consideration for TIBET routing is that we wanted a solution
that would work with a reasonable level of consistency on both sides of
the wire. The result of this third goal is that TIBET relies on a URL
formats in the client that mirror server-side URLs to a large degree.

Since client-side routing is designed to mirror how routing on a server
works let's start with an exploration of server-side routing in TIBET.

# Server-side Resource Requests (TIBET Server)

A standard server-side URL has the following basic structure:

    scheme://host[:port][/path[?params]]

In addition to the URL the server also has access to several other
pieces of information about the request:

- the verb (GET, POST, PUT, DELETE, PATCH, OPTIONS, HEAD, TRACE)
- request headers, in particular "Accept" and "Accept-Language".

We consider the URL first because that's the only one of the request
components which is end-user controllable.

### The scheme

For our purposes there are two schemes of primary interest: http and
https. A wide variety of other schemes exist and they should be
supportable but clearly the emphasis should be on http and https.

Given that the difference between http and https revolves around
security it's important that the scheme should be capable of supporting
both a unique responder chain and a clearly delineated signal.

We never want TIBET to route a secure request to a non-secure handler.

### The host

The host portion of a url provides us with an opportunity to help
developers organize functionality around domains and subdomains. By
using the host to inform a responder chain we achieve this goal. 

If we look at a domain of 'foo.xyzcorp.com' we can imagine that
the subdomain is a bit more specialized but that there may well be
common functionality which could be shared for all xyzcorp.com sites.
This realization means a URL of:

     http://foo.xyzcorp.com

Creates a partial responder chain (from most-specific to least-specific) of:

    FooXyzcorpCom -> XyzcorpCom

If the application changes URLs that's a reasonable thing to support
without requiring you to rename your controllers. One solution to this
problem is controller delegation, a second is type aliasing. 

### The port

At present we have no plans to include port values as part of the
routing process.

### The path

The 'path' portion of a URL is the portion from the '/' immediately following
the host[:port] segment up through any optional '?' signifying parameter data.

Processing the path is the most challenging part of routing since the path
can provide a random mix of controller, action, and implicit parameter data.

Most frameworks rely on pattern-based parsing/matching against the URL
to transform the URL into meaningful chunks.

Rails uses a colon-prefixed syntax to point to dynamic portions of a URL:

    get :controller(/:action(/:id))

Provided this was the first/only route any url with one, two, or three
segments would be mapped into controller, action, and id respectively.

Express and most JavaScript frameworks rely on regular expressions where
the dynamic portions are handled by syntax used to capture values from
the match.

These approaches work. But we've worked with Rails applications that had
hundreds, literally hundreds, of routing entries. That's a maintenance
headache no matter how you slice it and it tends to undo much of the
value of convention over configuration. Likewise, Express and other
regex-driven routers work great in small applications, but they don't
scale as well to applications with hundreds of screens and actions.

TIBET approaches the problem in a slightly different fashion. Rather
than trying to create unique route patterns and order them to get the
desired matching behavior TIBET relies on the natural ordering of the
components of the URL and segments in the path to define precedence.

In TIBET every inbound URL's path is split into segments and these
segments feed directly into the overall routing algorithm. There's no
pattern matching process involved during path parsing other than the
one which splits the path into segments based on standard URL syntax. As
you'll see shortly, there's also no pattern-matching in the routing
algorithm itself. We think it's better that way.

### The parameters

Explicit parameters for a request are provided by adding ? and the desired
key/value pairs to the URL in normal fashion.

    http://foo.corp.com/help?t=foo       => Help params: {t: 'foo'}

There may also be implicit parameters which are part of the path
portion of the URL. We'll discuss those shortly.

### The verb

TIBET uses the verb to construct a signal name. For readability reasons TIBET
provides a set of common mappings between HTTP verbs and CRUD-oriented terms:

    POST        => Create
    GET         => Retrieve (aka Read)
    PATCH/PUT   => Update
    DELETE      => Delete

As you may know, Rails has 4 mappings for GET based on additional criteria:

    GET wo/id   => List
    GET w/id    => Show
    GET w/new   => New
    GET w/edit  => Edit

We'll see how TIBET handles these variations (and others) as we look at
how the various pieces of data are used in the routing algorithm.

### The headers

Headers such as Accept and Accept-Language can provide useful data for
the client. In particular, many REST designs rely on the Accept header
to provide the desired mime type for the results. Common options for
application/xml and application/json are found in Rails for example.

TIBET tries to make use of header information as part of the signal name
to help ensure that if a request needs a specific data format the
processing of that format can be moved into a unique handler method.

# Client-side Resource Requests

In the client routing activity is triggered via notifications that
the browser URL has changed in some fashion. The common cases for this
are either an onhashchange handler firing or a handler for HTML5
popstate events. (See History.js for a raft of issues etc. etc.).

A URL change notification is also fired from TIBET's go2() function,
installed on link elements during tag processing as in:

    <a href="TP.go2({original-href})"></a>

For consistency reasons TIBET attempts to mirror the approach taken on the
server. The primary difference is that the client-side logic focuses on the
fragment portion of the url rather than the path portion. Processing of the
scheme, host, and port remain the same. The client simply assumes that any
path?parameter portion are relevant only for the server, not the client.

If effect the client processes a url of the form:

    scheme://host[:port]/path[?params][#fragment_path[?params]]

As if it were:

    scheme://host[:port]/#fragment_path[?params]

Explicit parameters (aka payload data) are provided by adding ? behind the
fragment specifier as if you were building a set of server-side parameters.

    http://foo.xyzcorp.com/books/help?t=foo       => Help params: {t: 'foo'}

Everything else about routing we've discussed is retained for the client-side.




# Routing Algorithm








Let's look at some example URLs in typical Rails form for context:

    http://xyzcorp.com
    http://foo.xyzcorp.com

    http://foo.xyzcorp.com/books
    http://foo.xyzcorp.com/books/new

    http://foo.xyzcorp.com/books/17
    http://foo.xyzcorp.com/books/17/edit

    http://foo.xyzcorp.com/books/17/authors
    http://foo.xyzcorp.com/books/17/authors/11
    http://foo.xyzcorp.com/books/17/authors/11/lname

The top two URLs are domain-only urls. TIBET addresses these by using the host
portion of the URL to help in responder-chain computation. A GET request to one
of these URLs would result in a signal name of "Retrieve" which is run through
the responder chain consisting of:

    FooXyzcorpCom -> XyzcorpCom -> Application

While we'll ignore these responders in the discussion which follows for clarity,
remember they're always part of the responder chain for a resource request.

Let's take a look at the rest of the URLs, the URLs with a path component.

Segment Routing
...............

Traditional routing approaches use routing tables containing patterns which are
used in an order-dependent search to find the first match to the URL's path.
In large applications it's not unusual to have hundreds or even thousands of
such routes in the application's route table.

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

Specializing
............

Our Books controller probably isn't the best place to implement this handler
since we can probably be a lot more efficient by querying directly from the
Author id. We can make that happen simply by implementing onRetrieve in an
Authors controller. In that case argv reduces to:

    var argv = [ 11, 'lname' ];

Note that we don't have to alter a routing table, we just implement the right
method in the right place and TIBET automatically routes it for us even though
_the URL didn't change_.

Named Parameters
................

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

