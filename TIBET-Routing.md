## Introduction

Routing maps an incoming URL request to an appropriate handler. This
functionality is a central feature of how web servers function and it's
a powerful way to help manage your client-side logic as well.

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

Rails routes use a colon (:) prefix for dynamic portions of the URL.
These values are treated as existence patterns, effectively `(.+)` regexes.
If the URL matches then the value for each colon-prefixed segment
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

### Semantic URLs

Most RESTful web services tend to use so-called [Clean
URLs](http://en.wikipedia.org/wiki/Clean_URL) or [Semantic
URLs](http://en.wikipedia.org/wiki/Semantic_URL) which rely entirely on
the path component to identify domain resources.

Most modern routing solutions reflect a strong bias toward these types
of URLs in that their matching process focuses (sometimes exclusively)
on the path component of a URL.

Let's look at some example URLs in typical Rails format for context:

    http://example.com
    http://foo.example.com

    http://foo.example.com/books
    http://foo.example.com/books/new
    http://foo.example.com/books/17
    http://foo.example.com/books/17/edit

    http://foo.example.com/books/17/authors
    http://foo.example.com/books/17/authors/11
    http://foo.example.com/books/17/authors/11/lname

The top two URLs are domain-only urls. These are known as 'root' requests in
Rails and they normally route to a default which returns the home page.

The second set of four URLs represent the four variations of a GET verb which
Rails will route by default (List, New, Show, and Edit respectively).

The last three URLs refer to a nested `authors` resource below the `books`
resource.

##### Resource Nesting

Experience in the Rails community has shown that nesting resources any deeper
than a single level as shown here is not best-practice. Rather than nesting
deeper the preferred pattern is to move the nested resource up to the root of
the path so you can directly access that resource from the top level controller.

The best-practice URL which references the lname property of author/11 would be:

    http://foo.example.com/authors/11/lname

Unfortunately, not all URLs are this straightforward.

### Legacy URLs

In contrast to Semantic URLs, what we call 'legacy' URLs often rely on 
both path and parameter components to target a resource. For example,
many legacy URLs use a variation on `?id="x"` rather than embedding IDs
in the URL.

To integrate effectively with legacy systems or external systems which
are not using Semantic URL formats it's important that you be able to
leverage parameter names as part of your routing.

Here are a few examples of legacy URLs which should route properly an
any viable solution:

    http://example.com/index.php?page=foo
    http://example.com/index.php?page=consulting/marketing
    http://example.com/products?category=2&pid=25
    http://example.com/cgi-bin/feed.cgi?feed=news&frm=rss
    http://example.com/services/index.jsp?category=legal&id=patents
    http://example.com/kb/index.php?cat=8&id=41
    http://example.com/index.php?mod=profiles&id=193

Ensuring TIBET can manage these URLs as well as semantic URLs is a
high-priority goal.

### Routing Reimagined

Our experience with other routing models led us to the conclusion that
they inevitably become a maintenance issue.

If you can imagine a web application with hundreds of distinct screens and
thousands of actions (yes, we've built them) you can imagine how quickly
current approaches can become unweildy.

What we wanted for TIBET was something that would scale well regardless 
of the number of screens or actions. Something that kept your code
organized and reusable even in the face of extremely large URL sets.

In the end we decided to eliminate the need to define mappings between
URLs and handlers in the same way we eliminated the need to explicitly
observe events. A URL request is an event after all. TIBET treats it as
one.


# URL Event Taps

Regardless of which side of the wire you're on TIBET includes logic
whose goal is to ensure any URL requests (aka URL changes) are captured,
processed, and queued with the appropriate Event Hub.

### Server URL Tap

In the [TIBET Server](The-TIBET-Server) all inbound requests are routed
through a single URL Tap function. TIBET's server-side Tap logic takes the
inbound URL, verb, headers, etc. and creates the proper signal name and
payload.

The specifics of how each URL component, verb, and header value contribute
to the responder, signal, and payload are covered in our discussion of
what we call the [routing algorithm](#algorithm).

### Client URL Tap

Client-side routing is triggered by notification the browser URL has
changed in some fashion. With the advent of HTML5 History the means by
which these events are triggered can vary but TIBET's approach remains
consistent.

TIBET's hook file sets up observations for low-level events such as
onhashchange which can cause the current URL to change. Events like
onbeforeunload are also tracked since they represent a URLWillChange
to be aware of.

The client URL Tap includes APIs which provide it with notifications of
HTML5 History changes based on the foundation provided by History.js.
Notifications are also fired from TIBET's go2() function which wraps
tag-level requests:

    <a href="TP.go2({original-href})"></a>

Once a URL change notification has been received TIBET processes it
based on its component parts.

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
portion and expects a client-specific variant of path[?params] in the fragment.

A simple transformation in which the path?params portion is replaced by 
the #fragment\_path?parameters portion results in a client-side URL format whose
only identifying difference is the leading '#' on the 'path'.

    scheme://host[:port]/path[?params]

vs:

    scheme://host[:port]/#fragment_path[?params]

Regardless of whether you're using fragment-based client URLs or the more
recent HTML5 History-based URL approach TIBET looks at the URL components in a
consistent fashion, using each component as described below.

### Scheme

For our purposes there are two schemes of primary interest: http and https. A
wide variety of other schemes exist and they are all supportable but clearly
the emphasis is on http and https.

Given that the difference between http and https revolves around security it's
important that the scheme be considered when computing both a responder chain
and a signal type, particularly on the server. 

We never want TIBET to route a secure request to a non-secure handler.

### Host

The host portion of a url provides us with an opportunity to help developers
organize functionality around domains and subdomains. By using the host to
inform a responder chain we achieve this goal. 

If we look at a domain of `foo.example.com` we can imagine that the subdomain
is a bit more specialized but there may well be common functionality which
could be shared for all example.com sites. This realization means a URL of:

    http://foo.example.com

Creates a partial responder chain (from most-specific to least-specific) of:

    FooExampleCom -> ExampleCom

It's possible a domain might change and hence the controller would need
to be renamed. You can avoid this by factoring into controller delegates
or by using type aliasing to give types multiple names.

### Port

On the surface the port isn't particularly interesting but it can provide us
insight into whether a particular application is running in production, test, or
development mode if there's a mapping between port number and the related mode.

For example, we might assume port 80 is production (in the absence of other
configuration settings), port 8080 is perhaps test/staging, and ports 3000
and 5000 are development mode ports. These assumptions can easily be either
turned off, remapped, or overridden via explicit TIBET configuration flags.

### Path

Processing the path is the most challenging part of routing since the
path can provide a mix of controller, action, and implicit parameter
data. The added complexity for TIBET is normalizing the URL based on 
any fragment present.

Rather than relying on a set of developer-supplied patterns TIBET uses a
single fixed pattern for all URL processing. We simply pull the URL
apart into components and pull the path apart into segments based on
standard separators.

Processing of the segment data is covered in the [routing
algorithm](#algorithm).

### Parameters

Explicit parameters for a request are provided by adding ? and the desired
key/value pairs to the URL in normal fashion.

    http://example.com/help?t=foo       => Help params: {t: 'foo'}

When dealing with client-side URLs the parameters can be provided in the
fragment using a pattern which mirrors that of server-side parameters.

Note that parameter names are leveraged by the [routing algorithm](#algorithm).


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
actions. We're not going to be pendantic about it either way. Instead
TIBET uses every part of a request in a consistent manner, REST or not.

In the client you might argue there's no request verb. You're right of
course. Still, the client is the origin for all server calls. The client
clearly must know what verb it would use for a request. We call this the
verb context.

The verb context contains the verb which would be used if the current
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


<a id="algorithm" href="#"></a>
# The Routing Algorithm

TIBET's routing algorithm is actually implemented by leveraging TIBET's
[Signaling](TIBET-Signaling) subsystem.

As the Signaling discussion points out, there are two dimensions to
every signaling match: responders and handlers. The specific responder
and handler computation is managed by policies determined by the signal
origin and type.

URL change notifications in TIBET create URLRequest signals. These
signals make use of specific responder and handler policies which
effectively result in the request being routed to the best responder and
handler possible.

### Responder Computation

The responder aspect of routing is driven by the clean portion of the
URL, the portion without any parameter data. This includes the scheme,
host, port, and path components.

##### Scheme

For HTTP requests the scheme is ignored and host:port/path are used to
determine responder(s).

TIBET considers the HTTPS scheme to be special. For HTTPS requests TIBET
requires a prefix of 'Secure' for all responder names. You cannot
respond to an HTTPS request using a controller which does not start with
'Secure'.

##### Host

As mentioned earlier, the host component is used to generate what we
call domain controller names. For example, a host of `foo.example.com`
will result in the computation of a responder chain which includes:

    FooExampleCom -> ExampleCom

For HTTPS requests this would be:

    SecureFooExampleCom -> SecureExampleCom

##### Port

Port numbers are normally ignored unless you've enabled TIBET's
port-to-environment mapping. In that case certain default ports are
mapped as follows:

<pre>
    80    =>    Production (Prod)
    8080  =>    Staging (Staging)
    \*    =>    Development (Devl)
</pre>

Production is the presumed default so no special naming is used when
routing in production environments. Staging and development will often
provide stub functionality which implies subtypes specific to those
environments.

Use of any port other than 80 or 8080 would yield:

    FooExampleComDevl -> ExampleComDevl

Use of port 8080 would result in:

    FooExampleComStaging -> ExampleComStaging

By default TIBET does _not_ use port number. You must enable port
mapping in your TIBET configuration. The specific mappings are also
configurable so you can adjust to the needs of your environment.

##### Path

When there's a path TIBET splits it and treats each segment value as a
potential responder in a somewhat "optimistic routing" model.

For `http://example.com/books/17/authors/11/lname` TIBET would produce:

    var segments = [ 'books', 17, 'authors', 11, 'lname' ]

With some simple text processing we can turn that into:

    var responders = [ 'Lname', 'Authors', 'Books' ];

Notice that the list is inverted from the original URL order. This is
the result of assuming the further down the path you go the more
specialized you get. Entries which aren't valid Javascript names are
removed.

When combined with scheme, host, and port we end up with a responder
chain of:

    Lname[Controller] ->
    Authors[Controller] ->
    Books[Controller] ->
    FooExampleCom ->
    ExampleCom

Note the Controller suffix is optional. TIBET will check for both
variants at each step.

A variation based on https would be:

    SecureLname[Staging|Controller] ->
    SecureAuthors[Staging|Controller] ->
    SecureBooks[Staging|Controller] ->
    SecureFooExampleCom[Staging|Controller] ->
    SecureExampleCom[Staging|Controller] 

Again, note the Secure prefix is _required_ for any https URL.

When Staging or Devl is being used they upstage Controller as the
optional suffix. If the Staging or Devl suffix version isn't found the
search continues for the Controller suffix and finally the bare name.

Extensions<br/>
...................

One final note. When a segment includes a standard extension such as
'aspx', 'php', etc. that extension is stripped from any computation. A
url of example.com/index.php?page=foo results in:

    Index[Controller] -> ExampleCom[Controller]

As with all urls the portion after the '?' is placed in the parameter
list.

### Handler Computation

The handler aspect of routing leverages any optional parameter data as
well as the current verb and header context. These inputs are fed to a
policy which checks for the best-possible handler name matches in the
responder chain.

The handler computation does _not_ alter the responder chain. It alters
the signal name and/or handler name being checked at any particular time
during the matching/dispatch process. In effect it has the ability to
define the action.

##### Verb (aka Action)

By default the current request verb (or verb context) is mapped to a
CRUD action as follows:

    POST          => Create
    GET           => Retrieve
    PATCH/PUT     => Update
    DELETE        => Delete

During matching, if the last path segment isn't matched as a controller,
TIBET will attempt to match the unmatched segment as an action. This
approach is based on the generic pattern implied by Rails' use of 'new'
and 'edit'.

For a GET on `http://example.com/books/new` the following responder chain
will be checked for onRetrieve:

    New[Controller] -> Books[Controller] -> ExampleCom

If TIBET detects a Books[Controller] but no New[Controller] it will
treat 'new' as an action specifier by checking for onNew rather than
onRetrieve:

    Books[Controller].onNew

This effectively mirrors Rails' behavior without making any particular
path segment value special.

##### Headers

There are an infinite number of potential request headers. TIBET
defaults to processing two: Accept and Accept-Language. These two
headers drive the format and language component of the request name
respectively.

For example, when the header context includes `Accept: application/json`
and `Accept-Language: fr` TIBET adds Json and French to the request name:

    Books[Controller].onNewJsonFrench

As with TIBET's other searches the matching process will successively
remove components in an attempt to find the best match:

    Books[Controller].onNewJsonFrench
    Books[Controller].onNewJson
    Books[Controller].onNew

TIBET treats the data format as slightly more important than the user
language. This is done to ensure the expected format is always provided
when available in an effort to reduce errors resulting from mismatched
data types.

##### Parameters

TIBET processes both explicit and implicit parameters derived from any 
URLRequest.

Explicit parameters are simply those provided by standard URL syntax:
    
    http://example.com/help?t=foo       => Explicit params: {t: 'foo'}

Implicit parameters are those created by TIBET as a result of processing
other portions of the URL, in particular the path.

Any time TIBET splits a path it creates an implicit parameter named
'argv' which contains the ordered list of segment values. For example,
our earlier URL of `http://example.com/books/17/authors/11/lname`
produces an argv of:

    var argv = [ 'books', 17, 'authors', 11, 'lname' ];

This implicit parameter is leveraged during matching and provided as
part of the signal payload for every URLRequest.

##### Parameter Mapping

Admittedly, using argv[0], argv[1], etc. instead of semantic names
isn't particularly friendly. That's perhaps the key feature of
pattern-driven routing, you get to map positions in URLs to names.

TIBET supports mapping URL components to parameters using regular
expression syntax coupled to an array of parameter names.

    URI.addArgvPattern(
      '/books/(\d+)/authors/(\d+)/(.+)', 
      ['bookId', 'authId', 'slot']
    );

Note that while this looks similar to a route it's not. The mapping
here has nothing to do with which controller is invoked, that's
determined by the responder computation (which for this example would
focus on 'books' and 'authors' controllers). The patterns here are used
purely to convert implicit argv parameters into named parameters.

##### Handler Specialization

One final specialization attempt is performed by TIBET when looking for
a matching handler to invoke. Each named parameter is treated as a
potential action suffix, modifying the signal name on the fly.

If we use our previous example and assume a GET verb context this
results in TIBET attempting to find handlers which match the following
alternative handlers (ignoring any origin or state filtering):

    onRetrieveAuthId
    onRetrieveBookId
    onRetrieveSlot

Again, keep in mind the responder chain is not being affected here. Only
the handler name is being altered by virtue of signal name variation.

### All Together Now

Given everything we've outlined so far let's take one final look at how
our `http://example.com/books/17/authors/11/lname` URL will actually route.

The responder chain computation based on scheme://host:port/path results
in:

    Lname[Controller] ->
    Authors[Controller] ->
    Books[Controller] ->
    FooExampleCom ->
    ExampleCom

On this list of potential responders TIBET will search for handlers
matching:

    onRetrieveAuthId
    onRetrieveBookId
    onRetrieveSlot
    onRetrieve

Combining our responder chain and handler list information we can
consider where to put the logic to respond to this URL request. (TIBET
provides a shell command which dumps this list for you for reference).

An LnameController frankly doesn't make sense. We could make it work but
lname is a leaf data item so it doesn't make a lot of sense to use since
we'd be forced to work through either book or author to find the data.

We could implement a handler on the BooksController. An onRetreiveBookId
handler could acquire the book, then follow the author ID to get the
lname. That approach violates recommended best practice for nested resources
though.

In the end the most logical handler seems to be:

    AuthorsController.addHandler('onRetrieveSlot', function(s) {
        var id = s.getParameter('authId');
        var slot = s.getParameter('slot');
        var data = this.getInstanceById(id).get(slot);

        return this.render(data);
    });

With this handler we've kept the function as focused on the specific
task as possible and hosted on the object most likely to be able to
efficiently access the data and return it in a properly rendered form.


# Fallback Routes

It's useful to keep in mind that the Application and URI types are part
of every responder chain. This means simple applications with a limited
number of URLs can easily rely on Application or a domain controller for
their handlers.

A second thing to remember is that TIBET is almost always using a
variation of our "call best method" pattern searching from most-specific
to least-specific for a good method. As a result you can often simply
override a generic handler such as onCreate, onRetrieve, onUpdate, or
onDelete to provide custom behavior without the need for special routes.

Given that TIBET will a) use Application and URI in all cases, and b)
TIBET will always ultimately route to a top-level generic handler, you
can inject your own routing logic by overriding the proper top-level
handlers if you must.

If that's not good enough, or if you find you really want to alter how
routing works, you can _carefully_ replace the policy functions associated
with URLRequest with your own policies, effectively supplying your own
routing algorithm logic.

