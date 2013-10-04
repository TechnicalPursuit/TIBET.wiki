The TIBET Client is a package of components specific to client-side devices.

The Client packages the TIBET MicroKernel, the Client/Server Kernel, and the UI
Kernel (all three layers of the [TIBET Kernel](The-TIBET-Kernel)). The
[TIBET Shell](The-TIBET-Shell) is also part of the core Client package.

Depending on your application requirements you can also include one or more tag
sets from the TIBET [Tag Library](The-TIBET-Tag-Library), although tag
libraries are often loaded dynamically rather than as part of the core Client.


    + --------------------------------------- +
    |             Client Tag Set              |
    + --------------------------------------- +
             ||                      ||
    + --------------- +     + --------------- +
    |   TIBET Shell   |=====|    UI Kernel    |
    + --------------- +     + --------------- +
             ||        \\            ||
             ||         \\  + --------------- +
             ||          \==|   C/S Kernel    |
             ||             + --------------- +
             ||                      ||
    + --------------------------------------- +
    |               MicroKernel               |
    + --------------------------------------- +
             ||                      ||
    + --------------------------------------- +
    |                Browser X                |
    + --------------------------------------- +


The Client's packaging approach is uniquely optimized for large, "transactional"
applications -- applications a user will typically start early in their day and
keep running. TIBET's loader, part of the MicroKernel, is also optimized around
this model, and around environments where multiple applications are being run.

Unlike other frameworks, TIBET literally "boots" into a client and stays there,
running in the background of the client web browser. You don't load TIBET with
each page, nor do you parse it with each page. There's a single load step (which
can leverage application caches, local storage, and other optimizations) and no
subsequent processing or parsing of the core Client package.

The TIBET Client is fully capable of running entirely offline -- in fact, TIBET
was developed entirely offline with no server whatsoever. The introduction of
the TIBET Server is a recent event and one which we've worked to ensure didn't
introduce any unwanted dependency on having a network connection available.




### Kernel Framing

For performance reasons TIBET leverages a unique multi-iframe design.

The browser's `top` window is used as a "code frame" where TIBET's
kernel and your application code reside. A separate "UI frame"
completely covers the visible surface of the window. This UI frame is
where your application renders all of its individual screens.

   +-----------------------------+
    \                             \
     \                             \
   +--\                             \
    \  \                             \
     \  \                             \
      \  \                             \
       \  \                             \
        \  \   ui frame (100% x 100%)    \
         \  +-----------------------------+
          \                             \ 
           \  window.top (kernel + app)  \
            +-----------------------------+

By separating the code from the UI frame TIBET allows you to completely
flush the UI without loss of shared page data and without the overhead
of additional cache checks or parsing of code. 

The [TIBET Loader](The-TIBET-Loader) handles all framing and source
code loading for you, you never have to configure any of this yourself.

