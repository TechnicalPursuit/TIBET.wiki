Routing maps an incoming URL request to an appropriate handler. This
functionality is a central feature of how web servers function but
routing remains relatively new on the client side.

Client or server, the basic goals of every routing solution are simple:

- find a handler (function or method) to dispatch the request to, and
- map various portions of URLs to parameters passed to the handler.

Before we describe routing in TIBET it's useful to review some of the existing
approaches. Rails, Backbone.js, and Express/Path.js provide examples of routing
which have found success in the developer community on both sides of the wire.

### Routing References

The documentation on [Rails Routing](http://guides.rubyonrails.org/routing.html)
covers the majority of routing use cases. This is a great document to absorb
to get a sense of the full set of routing requirements.

Rails routes are URL patterns you place in a single file, routes.rb,
used by the entire application. As URLs are requested an order-dependent
search for a matching entry is done. The first match wins and the URL
and any dynamic parameter data are passed to the controller/action
mapped to the route.

Rails route patterns use a colon (:) prefix for dynamic portions of the URL.
These values are treated as existence patterns, effectively `(.+)` regexes.
If the URL matches a pattern then the value for each colon-prefixed segment
is provided as a named parameter. Optional parameters are wrapped in
parentheses. Parameter values can be constrained via regular expression.

The client-side Backbone.js routing approach is a subset of Rails
routing with a few variations. To match more than one path segment you
use '\*' as the prefix. Routes themselves are defined in a subtype of
Backbone.Router you create and load with your application code. Also,
Backbone doesn't currently support ordering routes.

Another popular JavaScript approach is embodied by Express (and Path.js
on the client-side). In Express a routing API lets you register a route.
The API takes a RegExp and a callback such that URLs which match the
RegExp invoke the callback. This is a good lightweight approach but it
has several maintanance issues for larger-scale applications.

### Routing Reimagined

Our experience with other routing models led us to the conclusion that
they inevitably become a maintenance issue.

If you can imagine an application with over 500 distinct screens and
thousands of actions (yes, we've built them) then you can imagine how
quickly current approaches might become unweildy at the very least.

What we wanted for TIBET was something that would keep code organized
and easy to maintain regardless of the number of screens or actions.

With TIBET we decided to eliminate the need to ever define a mapping
between a URL and a handler in the same way we eliminated the need to
explicitly observe events. A URL request is an event after all. So we
treat it as one.


# URL Event Taps

Regardless of which side of the wire you're on TIBET includes logic
whose goal is to ensure any URL requests (aka URL changes) are captured,
processed, and queued with the appropriate Event Hub.

### Server URL Tap

In the [TIBET Server](The-TIBET-Server) all inbound requests are routed
through a single URL Tap function. The server-side Tap logic takes the
inbound URL, verb, headers, etc. and creates the proper signal name and
payload. The newly formed signal is then queued with the Hub.

The specifics of how the different URL components are leveraged to
arrive at a signal name and payload represent what we call the "routing
algorithm", which we'll discuss shortly.

### Client URL Tap

Client-side routing is triggered by notification the browser URL has
changed in some fashion. With the advent of HTML5 History the means by
which these events are triggered can vary but TIBET's approach remains
consistent.

TIBET's hook file sets up observations for low-level events such as
onhashchange which can cause the current URL to change. Events like
onbeforeunload are also tracked since they represent a URLWillChange
to be aware of.

URL change notifications are also fired from TIBET's go2() function
which is often installed on elements during tag processing:

    <a href="TP.go2({original-href})"></a>

The client URL Event Tap includes APIs which provide it with notifications
related to HTML5 History changes. These are based on the foundation
provided by History.js. See that GitHub project for more info.

Coupled with event awareness is TIBET's tracking of URLs which loaded your
application's kernel and source code. This metadata about the URLs which
make up the components of your application is managed by the TIBET
Loader.


# URL Components

A standard URL has the following basic structure:

    scheme://host[:port]/path[?params][#fragment]

Browsers never send the fragment portion to the server, it's specifically for
the client. As a result the URL fragment has traditionally been used to drive
client-side functionality via onhashchange notifications etc.

A typical client-side TIBET url would be structured as:

    scheme://host[:port]/path[?params][#fragment_path[?params]]

Since the server portion would normally not be interesting to the client (and
vice versa) TIBET defaults to essentially ignoring the path[?params]
portion and expects a client-specific path[?params] format for the fragment.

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

It's possible a domain might change and hence the controller would need
to be renamed. You can avoid this by factoring into controller delegates
or by using type aliasing to give types multiple names.

### The port

On the surface the port isn't particularly interesting but it can provide us
insight into whether a particular application is running in production, test, or
development mode if there's a mapping between port number and the related mode.

For example, we might assume port 80 is production (in the absence of other
configuration settings), port 8080 is perhaps test/staging, and ports 3000
and 5000 are development mode ports. These assumptions can easily be either
turned off, remapped, or overridden via explicit TIBET configuration flags.

### The path

Processing the path is the most challenging part of routing since the
path can provide a mix of controller, action, and implicit parameter
data. The added complexity for TIBET normalizing the URL based on any
fragment present.

Rather than relying on a set of patterns TIBET uses a single fixed
pattern for all URL processing. We simply pull the URL apart into its
components and pull the path apart into segments based on standard
separator characters.

### The parameters

Explicit parameters for a request are provided by adding ? and the desired
key/value pairs to the URL in normal fashion.

  http://foo.corp.com/help?t=foo       => Help params: {t: 'foo'}

Parameters can help determine the signal/handler in TIBET, particularly
when dealing with legacy URLs which don't follow a clean REST format.


# Request Verbs

TIBET uses the verb to refine the Request name. For readability reasons
TIBET provides a set of common mappings between HTTP verbs and
CRUD-oriented terms (based on the original QUEL language verbs):

    POST          => Create
    GET           => Retrieve
    PATCH/PUT     => Update
    DELETE        => Delete

As you may know, Rails has 4 mappings for GET based on additional criteria:

    GET wo id     => List
    GET w/ id     => Show
    GET w /new    => New
    GET w /edit   => Edit

Some argue these variations aren't particularly RESTy since they invoke
actions. We're not going to be pendantic either way. TIBET uses every
part of a request in a consistent manner, REST or not.

In the client you might argue there's no request verb. You're right of
course, But the client is the request origin for all server calls. The
client clearly must know what verb it would use for a request. We call
this the verb context.

The verb context is the verb which would be used if the current
client-side operation were to move to the server. That data is used by
TIBET to assist in routing.


# Request Headers

TIBET uses header information as part of the signal name to help ensure
that if a request needs a specific data format the processing of that
format can be moved into a unique handler method.

Examples are the Accept and Accept-Language headers which define the
type of data being manipulated and the end-user language desired. These
can assist in routing to data-format or language-specific handlers.

As with client-side verb context there's a header context, the current
list of headers which would be appropriate if the server were doing all
the work. TIBET relies on this header context to assist with routing.


# The Routing Algorithm

TIBET's routing algorithm is a simple set of rules for combining URL
components, verb context, and header context, to arrive at a predictable
and reasonable signal name and payload. From that point on routing
becomes [Signaling](TIBET-Signaling).











##### Sample URLs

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



























### URL Component Naming

##### Segment Routing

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

##### Specializing

Our Books controller probably isn't the best place to implement this handler
since we can probably be a lot more efficient by querying directly from the
Author id. We can make that happen simply by implementing onRetrieve in an
Authors controller. In that case argv reduces to:

    var argv = [ 11, 'lname' ];

Note that we don't have to alter a routing table, we just implement the right
method in the right place and TIBET automatically routes it for us even though
_the URL didn't change_.

##### Named Parameters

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






