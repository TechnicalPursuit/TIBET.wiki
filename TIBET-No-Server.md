## Desktop

As mentioned earlier, TIBET is at its heart a client-side framework, so much so
it can run without a server of any kind, launching directly from the file system
or Electron and supporting standalone desktop applications built in pure
JavaScript.

We built TIBET by launching it from the file system rather than a web server, in
part to ensure we never became dependent on services or features that would be
unavailable should the network fail.

We've continued to follow this approach throughout our development process with
the result that TIBET is fully capable of launching and running offline full
time.

#### File System

One result of our offline-first approach is that you can create simple
file-based applications without a server. We've built personal finance managers
and bookmark processing tools this way. It's a great way to prototype new
functionality as well.

You can create applications that use only the file system with `noserver` dna:

```
tibet clone {{appname}} --dna noserver
```

Using `tibet start` with this dna will cause your system's `open` call to be
invoked on the index.html file for your application, opening it in your default
browser.

*NOTE: browser-specific security flags are often required for this approach.*

If you want to build a desktop application that doesn't have to worry about
browser security settings you can leverage the Electron platform.

#### Electron

Electron is a platform built from a combination of Node.js and Chrome, giving
you access to the "server-side" functionality of Node.js and the "client-side"
rendering capabilities of the Chrome browser. Electron applications run
on MacOS, Windows, and Linux.

To create a TIBET-based desktop application leveraging Electron just type:

```
tibet clone {{appname}} --dna electron
```

It's that simple.

Type `tibet start` and your new desktop application will start
running, giving you access to all of TIBET and Node.js to create powerful
desktop applications for Mac, Windows, and Linux using HTML5, CSS3,
and.Javascript.

