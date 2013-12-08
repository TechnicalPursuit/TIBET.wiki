To simplify development and help start projects off with a more 'markup
first' mindset TIBET ships with a prebuilt set of common tags. This Tag
Library or taglib is effectively a stdlib of markup-encapsulated
functionality for your applications to leverage and extend as needed.

The primary goals of the Tag Library are to:

!!! TODO !!! These goals overlap with those in the Tag System document. Update.

- focus your development around the use of standard and custom tags,
- provide for the 80% cases common to most web applications, and
- encourage creation, extension, and sharing of common functionality.

The primary clearinghouse for tags and tag sets is the TIBET [Tag
Store&trade;](The-TIBET-Tag-Store).


!!! TODO !!!  Rework intro, expand on tags below, probably break them
out into chunks or by namespace...


# Common UI Tags

### HTML and SVG Tags

A core part of the taglib, but one we don't describe explicitly tag by
tag, is built-in support for all HTML5 and SVG tags. These tags all have
types in TIBET under the canonical prefixes 'html' and 'svg' respectively.

### UI Chrome Tags

The chrome tags are core tags for desktop application framing. The key tags
in this set include:

- menubar - display for multiple, potentially hierarchical, menu items.
- toolbar - display of tools, buttons tied to action tags typically.
- statusbar - display of application state, flags, etc.

### UI Widget Tags

- tabset - display one panel from a set of panels.
- dialog - common alert, confirm, prompt framing.
- drawer - sliding panel widget, common in TIBET UI :)
- progress - busy, percent-complete, etc.

# Common Action Tags

### Config tags

Config tags are tags related to current application state and/or configuration.
Key tags in this set include:

- cfg:get - Get the value of a configuration flag.
- cfg:set - Set a configuration flag.
- env:get - Get the value of an environment flag (set via sniffer).
- state:set - Set the current state within a state machine context.
- state:get - Get the current state within a state machine context.

### Debug tags

Debug tags are tags which are useful for injecting debugging, logging, or
tracing activity into a page. These tags are often found nested within logic
tags which control when they are processed/active. Key tags in this set include:

- log:trace
- log:info
- log:warn
- log:error
- log:fatal
- log:stack
- log:system
- debug:break

### Data Structure Tags

The data structure tags are core tags for displaying common data structures
including lists, tables, and key/value pairs of various forms. The key tags in
this set include:

- list - Array: typically flat arrays.
- dict - Hash: typically single key/value pair depth.
- tree - Hash of Hashes: nested key/value pairs.
- grid - Array of Arrays: nested row/column data.
- treegrid - Hash of Array of Array: grouped grid data.

### Logic Tags

Logic tags are tags whose processing simulates that of standard program logic,
usually in support of templating-like functionality. Key tags in this set
include:

- tsh:if - Process child content if a test passes. Works with else/elseif tags.
- tsh:unless - Process child content if a test fails.
- tsh:while - Process child content while a test passes.
- tsh:for - Process child content a specified number of times.
- tsh:each - Process child content once for each item of a collection.

Note that the logic tags are part of the TSH command set.

# TSH Tags

We won't list them all here, but all tags built specifically to support commands
in the TSH are also part of the basic taglib. Some examples include:

- tsh:cmd
- tsh:script
- tsh:uri

# Summary

As you can see, the potential for tags is virtually endless. TIBET ships
with a set we feel addresses the 80% of functionality needed to build
typical single-page applications. The [Tag Store](The-TIBET-Tag-Store)
provides access to an open-ended set of tag-encapsulated functionality.
