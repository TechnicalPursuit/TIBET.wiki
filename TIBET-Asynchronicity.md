As mentioned elsewhere, the three things a web application needs to communicate
with most: the user, the window, and the server, respond asynchronously.

Historically browsers relied on event registrations or callback functions
to provide developers with a way to respond to asynchronous notifications.

With the advent of HTML5 the async picture gets a little more complex.

New interfaces for HTTP access, worker threads, web sockets, and server-sent
events provide a mix of message-handling callbacks, event listeners, and
Promises. Generators, an upcoming API for specialized forms of asynchronous
processing will add even more variability to equation.

This document attempts to outline each of the sources of asynchronous
notification a web developer may encounter and then map them to alternatives. We
discuss pros and cons of each with respect to application requirements and then
provide a mapping to "best practices" for handling things uniformly via TIBET
APIs.

##### Note that this is a design draft, not documentation of existing TIBET APIs.

## TAP Events

The TAP is our general name for the collection of event listeners and other
event hooks TIBET uses to integrate with the event ecosystem in a general
fashion.

Through the TAP your applications can avoid worrying about low-level event
registration and de-registration. The TAP ensures that if a low-level event
occurs your TIBET-level listeners will be notified appropriately.

"TAP events" are therefore the various kinds of events which arise from browser
APIs as opposed to application-level triggers.

### Browser Events

Most activity we care about in a browser will throw off native events such as a
'Click' etc. These are handled easily by the TAP logic of the hook file which
traps everything at the document level.

The hook file's functions route all events from a document into the TIBET system
for dispatch in the form of Signal instances. Simple TIBET observe/ignore APIs
or the more recent defineHandler() API allow you to handle these events.

### Server-Sent Events

Since an SSE is an event we can respond to these as with normal signals, meaning
we simply trigger a mapped semantic event for the inbound SSE notification. The
current code uses a SignalSource subtype however this API is being updated to
leverage direct observation of the URI endpoint for the server. This latter API
is cleaner in that it keeps the focus on the URI rather than a specific service.

### Media Queries

Ultimately CSS media queries should trigger signals based on observations of
MediaQuery rules. See
http://tylergaw.com/articles/reacting-to-media-queries-in-javascript for a good
discussion and overview of the lower-level issues here.

### 'Monitored' Events

Some things that happen in a browser don't throw events, which is where a
'Monitor' comes in. A Monitor is a query set up to poll state and trigger an
event when a test function returns true. While they're not particularly
efficient depending on the polling interval there are cases where they may be
the only way to resolve a particular design issue.

## Programmatic Events

### Online/Offline
...

### Geolocation
...

### Web Sockets

Web sockets are connections to a url using either a ws: or wss: scheme, which
makes life easier for us given our URI subtype capabilities. Once you open a
connection to a web socket URI the resulting socket object will be messaged via
onmessage to signal inbound data. As with other "connection-oriented" URIs we
probably want to return a specific object from the open/connect method.

### Web Workers

Web workers are created by messaging the Worker object with a URI for a script
file to be run. Once the call is made a "worker" is returned which provides
postMessage and onmessage hooks for communication with the worker. By using a
common onmessage implementation which converts into signals we can TAP into any
worker created via our URI type.

### Change Notifications

These are standard TIBET signals so they're baked in to all the methods we use
for collections or other objects.

### Content Rendering

Some rendering operations are async and require observation of an event such as
DOMContentLoaded or onLoad. Routines in TIBET which require this kind of
processing currently tend to have a "loaded func" callback. The loaded func
option needs to be replaced with a common routine that throws signaling such
that we disconnect our API from any "pass me a callback" form.

### State Machine Events

State transitions are signaled by the StateMachine(s). These signals are
typically handled by a StateResponder which can be used by one or more types to
allow them to be made aware of state changes.

## Request/Response

### PouchDB

The pouchdb api makes extensive use of callback functions. As a result each
operation against a pouchdb instance represents a simple request/response
sequence. As with our other "TAP" operations our goal here should be to use
common handlers which trigger signaling/handler invocation rather than having
consumers pass custom callbacks to their DB calls.

Now returning promises (v3.x)

### Storage Access

Local and Session storage APIs are synchronous for both reads and writes via a
simple setItem/getItem interface.

IndexedDB APIs are proposed for synchronous and asynchronous use but at the time
of this writing only the asynchronous APIs have been implemented by the majority
of browsers.

IndexedDB async APIs rely on a pair of callbacks on a request object, namely
onerror and onsuccess. These should be hookable via our standard approach and
could use or localdb: scheme as a URI for signaling purposes.

### URL access

XHR calls and their "fallback" variants all function as a request/response.

The overwhelming use case is to fetch a single URL and then perform some action
with the content:

someURL.getContent().then(function() {...});

or...

URL.fetch(a).then(function() {...});

Other common case is to fetch multiple URLs and perform an action once all the
data has arrived:

URL.fetchAll([a, b, c]).then(function() {...});

One final option, for completeness, would be to fetch any of a set of possible
URIs (perhaps alternative locations for a single dataset) and proceed once any
of the potential sources returns the desired data:

URL.fetchAny([a, b, c]).then(function() {...});

# Promises vs. Service/Request/Response (SRR)

Promises are well-suited to the callback model found in the APIs we're trying to
encapsulate via request/response but they're not without their issues.

One downside to the Promise approach is that it encourages use of anonymous
functions. While Promises "flatten" the so-called pyramid-of-doom they don't
change the fact you're still relying on anonymous callback functions rather
than reusable types and methods.

A second issue is that then() enforces a single form of success and a single
form of failure. That's not always sufficient. For example, an HTTP call can
"succeed" in that it is able to contact the server and returns a valid HTTP
result code, but that code could be one of a few dozen various numbers, not all
of which are true success codes from an application perspective. This can make
the proper implementation of robust code via promises quite challenging.

A pure Promises/A+ spec implementation supports the following pattern, where
the return value from then() is always another Promise:

```
new Promise(function(resolver, rejector) {

  // do the async work. typically involves defining a callback you use to
  // either resolve or reject the promise via one of the parameters above...so
  // you're still defining the same async callback for the low-level calls.

}).then(onFulfilled, onRejected).then(...).....
```

If you think about it the pattern above is precisely what TIBET's SRR triplet
does but the three functions (work, success, failure) are in different places
and there are logical places for reusable try/catch/finally logic as well.

### Services

Services respond to certain Request types (which are signals) by performing
a pre-defined work function typically via their 'handleRequest' method (or a
variation specific to the request type). An example is the HTTPService which
handles all HTTPRequest processing via handleHTTPRequest. Service/Request
pairing is done via a lightweight but useful allocation process (see 'handle').

Relative to Promises, a Service's handleRequest method is essentially a reusable
Promise constructor callback, one you invoke once per Request instance, but one
that doesn't run at the point of request creation like Promises require.

```
Service.defineMethod('handleRequest', workFunction);
```

The service's logic for doing the work will ultimately resolve or reject the
request, to use Promise terminology, by invoking the $wrapupJob call which is
responsible for setting state, result data, and result codes and then invoking
handle() (and hence handleRequest{{status}}) on the request.

### Requests

A Promise then() clause's onFulfilled and onRejected functions are found on the
Request in the form of handleRequestSucceeded and handleRequestFailed. There are
no default implementations so it's somewhat analogous to Promises in that
a Promise without a then() does the work but never invokes a result handler.
Once you add a single then() call you have parity with handleRequest{{status}}.

```
Request.Inst.defineMethod('handleRequestSucceeded', function() {...});
Request.Inst.defineMethod('handleRequestFailed', function() {...});
```

Another concern with Promises is they can quickly disguise the real workflow
once you start adding try/catch/finally processing. For example, a full
implementation of the sequence "do A, then B" with try/catch/finally logic
added quickly devolves into:

```
new Promise(function(resolver, rejector) {
  // initial async task 'A' logic
}.then(undefined, catchA).
  then(finallyA, finallyA).
  then(stepB, undefined).
  then(undefined, catchB).
  then(finallyB, finallyB);
```

Some APIs (non-standard) let you sugar that a bit more to become:

```
new Promise(function(resolver, rejector) {
  // initial async task 'A' logic
}.catch(catchA).
  ensure(finallyA).
  then(stepB).
  catch(catchB).
  ensure(finallyB);
```

Requests can implement handleRequestCompleted which serves as a 'finally'
operation which is always invoked regardless of success or failure. A newly
proposed handleRequestException serves as a 'catch' function for any errors
which might be thrown by the success or failure function.


```
Request.Inst.defineMethod('handleRequestCompleted', function() {...});
Request.Inst.defineMethod('handleRequestException', function() {...});
```

In addition, logic on Request can route specific errors, cancellations, etc. to
specific handler functions. This varies from Promises in that a Promise only has
a single success/failure pair so any splitting of the handler logic ends up
embedded in the success/failure functions themselves further limiting reuse.

```
Request.Inst.defineMethod('handleRequestCancelled', function() {...});
Request.Inst.defineMethod('handleRequestTimeOut', function() {...});
Request.Inst.defineMethod('handle404', function() {...});
Request.Inst.defineMethod('handle500', function() {...});
```

Finally, as full objects, Request types can inherit behavior from supertypes.

### Responses

In TIBET the Request always makes use of a Response object which can be coded
specifically to handle things like parsing results etc. The Response is the
object returned by fire() as well as any asynchronous invocations of the URI
type's getContent/getResource calls.

While it's possible to "chain" requests it's not a particularly clean interface
at the moment due to a few mistakes made in the initial naming choices regarding
"joins". This is addressed in the content which follows.


# Workflow

Defining a workflow typically involves the use of one or more of four composable
"routing" structures: sequential, parallel, conditional, and iterative. TIBET
aims to support all four of these with a unified approach.

### Sequences

A -> B -> C

Promises make simple sequences appear trivial. And they can be provided you
don't need a lot of error handling.

```
A.then(B).then(C);
```

Requests support a similar API although we don't use 'then' to avoid confusion
and the object passed is not a function but a Request type or instance.

```
A.trigger(B).trigger(C);
```

As with Promises, the trigger() call will only trigger its request parameter if
the prior request successfully completed. Error handling is done by the request
experiencing the error as is any finally clause processing.

To create a flexible sequence you can message the request instances you use to
give them unique handlers. Note however that the syntax below does not place the
catch and ensure calls in the sequence itself, they instance-program request 'B'
rather than using a previously constructed type. This approach hopefully makes
it apparent that you can clean up this code by using
defineMethod('handleRequestException', ...) and
defineMethod('handleRequestCompleted', ...) rather than a "one off" request.

```
A.trigger(B.catch(function() {...}).ensure(function() {...}).trigger(C);
```

In other words, you can easily do a first step of defining how B should handle
errors and cleanup, and then express your workflow sequence cleanly:

```
B.catch(function() {...});
B.ensure(function() {...});

A.trigger(B).trigger(C);
```

### Splits/Joins

Parallel and conditional processing relies on a "split/join" approach where a
single process splits into multiple branches and eventually joins back into a
single process. These splits and joins use either "and" or "or" logic depending
on whether success requires "all" or "any" item to succeed to continue running.

Promises provide limited support for "and split/join" via Promise.all(). The "or
split/join" case isn't really supported although there is a Promise.race() that
offers an obscure use case of "first Promise to resolve or reject wins". There's
also no support for "inverted" logic such as "if all these fail then continue".

```
A.trigger(B).split(C, D).allTriggers(E);    //  'and'
A.trigger(B).split(C, D).anyTriggers(E);    //  'or'
A.trigger(B).split(C, D).oneTriggers(E);    //  'xor'
A.trigger(B).split(C, D).noneTriggers(E);   //  'not'
```

In the example above the split() call creates and returns a "RequestGroup" which
responds to methods specific to workflow join logic.

NOTE to self...the join logic can be removed from Request as a result of using
RequestGroup above, simplifying logic for individual requests re: wrapupJob.
Only a RequestGroup needs that and it can keep a single "condition" and a set of
requests which only need to know their group.

### Iteration

The concept of iteration and Promises doesn't make sense given that a Promise
will resolve once and only once. Iteration therefore would require construction
of a new Promise for each iteration, something that would likely require the use
of Generator API to manage cleanly.

Request iteration can be handled by writing iteration API for a request such
that you could imagine:

```
A.triggerWhile(B, condition);
A.triggerUntil(B, condition);
A.triggerFor(B, count);
A.triggerForIn(B, object);
A.triggerForEach(B, array);
```

The previous APIs work because Requests, like other Signal instances, can be
"reset" to an initial state and re-fired.

### Subrequests

We've found it's not at all uncommon to have asynchronous tasks that must
themselves process an asychronous task before they can be completed. The result
is effectively a "reverse ordering" ala C.then(B).then(A) that's complicated by
the fact that portions of A and B may need to happen to provide C with input.

In a Promise model a "subrequest" or "subpromise" has to be encoded in the
Promise's constructor callback aka its "work function". This is essentially
what happens in requests as well, although the work function is on the Service
and is therefore reusable and parameterized.

When a service's handleRequest call is invoked the Request is passed as the
first parameter. This gives the logic in the handler access to all the request
data and makes it possible for any nested request to connect itself to the outer
request so outer request resolution becomes dependent on subrequest resolution.

```
Service.Inst.defineMethod('handleRequest', function(aRequest) {

  aRequest.dependsOn(aSubrequest);

  // or

  aRequest.dependsOnAll(aSubrequest, anotherSubrequest);

  // or

  aRequest.dependsOnAny(aSubrequest, anotherSubrequest);

});
```

Note that the latter two examples above actually make aRequest dependOn a
RequestGroup made up of the individual subrequests provided.


# URIs

Mostly because they're the 90% case, or better... :)

New apis are on the way to make it possible to get a Promise back from an XHR.
This would allow you to write code of the form:

```
xhr.get(uri).then(onFulfilled, onFailed, onProgress);
```

All the discussion of prior sections on the limitations of this approach for
error handling or specific HTTP result code processing still hold true.

Our goal is to match something at least as sugary with respect to URI access
without losing the power and maintainability of our current APIs.

The simple answer would be:

```
uri.getContent().then(...);
```

The previous response would be sufficient provided we were ok with making
Response objects work as usable Promise wrappers. That may be the right way to
ensure that we can at least acheive full parity with whatever the Promise crowd
comes up with.






# Service/Request/Response Sugar

- reject(reason) could be sugar for fail()
- resolve(value) could be sugar for complete() (rename complete? pass? success?)
- timeout() should trigger a request to invoke its timeout logic.
- setTimeout() on a request should set the request's timeout value to a ms value
- delay() lets you trigger things at a point in the future. this could be a
  wrapper for fire() that waits for a time, or a condition.
- sugar for 'catch()' from promises which defines exception handler methods, the
  default being handleRequestException. could take a parameter for method name.
- ensure() might provide a sugared way to define handleRequestComplete.





If we get the HUB/Streams bit running then we can integrate some or all of the
concepts behind the reactive array stuff. To the degree that approach makes any
sense for a maintainable programming model. It's very "callback oriented" in a
sense given that you're passing functions to iterators.




State machine / event states. This needs to be clearer and easier than the
current wiki doc proposes. Keep thinking! Questions to answer include how to
update state directly from the UI, and how to perhaps use state to alter the
responder chain rather than to rely on handler naming. It'd be cleaner if we had
state-specific type-names rather than handler functions with states in the name,
or perhaps a clean way to combine those approaches.


