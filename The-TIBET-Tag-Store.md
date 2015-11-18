# NOTE: This document needs review and may contain old concepts, commands, syntax and capabilities!

The TIBET Tag Store&trade; is a hosted clearinghouse for tags built both by
Team TIBET and by the TIBET community at large.

The tag store is fully integrated with both the TIBET IDE and TIBET
Loader such that tags can be quickly searched and loaded into a running
TIBET application.

As a developer you interact with the Tag Store either via the Tag Store's web
interface, via the TIBET IDE, or more commonly via the `tibet` command line.
Each of these tools offers a way to search for tags and to add, remove, update,
or otherwise manage tags within your application(s).

# Tag Bundles

As mentioned in [The Tags](The-TIBET-Tag-Library) a tag bundle consists of
a JavaScript file for the tag type and zero or more additional asset files. This
collection of files makes up a tag bundle, a virtual collection of tag assets.

You may recall from other discussions that tags in TIBET are never used without
consulting the type itself. This rule applies not only to application use, but
to use of the tag with respect to installation, packaging, and the Tag Store.

When TIBET wants to do anything with a tag, from any tool, it first loads the
tag's type. Methods on the type are then invoked to perform the desired
operation. This approach allows each tag to control its destiny as it were,
such that it can organize its resources to match its specific requirements.

# Publishing a Tag

The Tag Store operates similarly to the npm registry for JavaScript modules, in
fact the Tag Store is ultimately a front-end to an npm registry backing store.

### Using NPM manually

Since the Tag Store ultimately is an NPM registry host the simplest thing to do
to publish a tag is to use the same npm commands you'd use to publish any npm
package, supplying the URL of the Tag Store's backing registry for the npm
registry URL.

The only caveat to using unvarnished npm commands is that you must manage the
creation and editing of a package.json file yourself, as well as organizing the
files to be packed such that they will be properly zipped into the package.

For the most part TIBET will work with default package.json content but it does
rely on the convention that the target tag _must_ be found in the package's
main js file -- the file referenced under main or in a top-level file
following the TIBET tag naming convention.

For example, for a foo:bar tag the package.json must include a main reference
pointing to the file containing the foo:bar type definition, or that file must
be named foo\_bar.js and exist at the top level of the package.

### Using `tibet pack tag`

For common cases it's easier to use the `tibet` command to manage the
creation of an npm tag package.

Given that action tags, info tags, and numerous UI tags may not have other
assets it's overkill to require a separate directory structure per tag. TIBET's
virtual bundle approach lets tag files reside next to each other inside the
application's tags directory, or in prefix-specific subdirectories. Publishing
from these locations is simple with TIBET's commands, but cumbersome with npm
since you have to create a directory, copy files, manage a package.json file,
etc. The `tibet pack tag` command handles all this for you.

    tibet pack tag 'foo:bar'

The previous command will locate the foo:bar type and ask it for information on
the associated assets it relies on at runtime. This is often an empty list, but
it can be anything the tag requires. The resulting manifest is then used to
construct a bundle directory and associated package.json file which describes
the tag. An npm pack command is run on the resulting directory and the directory
is removed, leaving only the newly created package file.

### Using `tibet publish tag`

Use the `tibet publish tag` command to publish a previously created package file
to the Tag Store.

    tibet publish tag 'foo:bar'

# Publishing a Tag Set

Let's say you build a set of TIBET UI tags and place them in a 'dark-knight'
namespace. You've created a single CSS file for all your widgets to share along
with a pair of image sprite files for day and night themes. And, of course,
you've also got a set of tag type files. Now you want to share your UI work.

In the case of a Tag Set such as this example it's recommended that you place
all the content in a prefix-specific subdirectory of the application's tags
directory:

    ~app/tags/dark-knight/*

Within this directory you can manage your package.json file yourself and use npm
commands directly to package and publish the package to either the public NPM
registry host or to the Tag Store's backing NPM registry host.

If you have a subset of a prefix you want to publish it's best to rely on the
TIBET command line and logic in your tag(s) pack() and publish() methods.

# Installing a Tag

Installing a tag, regardless of the tool being used, is at least a two-step
process. First the tag type must be found and validated, then the type's
'installTag' method is invoked with data specific to the target location.

    Note that the tag type must be trusted since it will be loaded and invoked.
    That's true for any npm package or other JavaScript you might download
    and ultimately include in your applications, not just TIBET tags.

## From the Tag Store

Finding a new tag involves searching the Tag Store or other locations for the
tag package. The Tag Store provides a REST API for accessing the store's feature
set. This API is leveraged by any tools which need to access the Tag Store.

If the desired tag is found in the Store it is installed locally via npm (tags
are published to the store as NPM packages) and then post processed by TIBET
to properly install the tag in your application. Once the newly located tag has
been processed the local node\_modules copy is removed.

Although TIBET works with NPM packages it's critical to note that TIBET does
_not_ search the node\_modules directory at runtime. Only the application's tags
directory tree is searched during runtime. If you've downloaded or otherwise
installed a tag package under node\_modules you can independently post-process
it using the commands in the following section.

## From an NPM package

If you want to use a package from the main NPM registry you need to tell TIBET
to use that registry when installing. The --npm flag tells TIBET you want to use
an NPM registry url, which will default to the main NPM registry url. If you
used a private registry just add the registry url after the --npm flag.

    tibet install tag foo:bar --npm [registry]

If you published to the Tag Store registry URL you can leave off the --npm
qualifier and simply use:

    tibet install tag 'foo:bar'

This command is equivalent to:

    tibet install tag 'foo:bar' --npm ~tagstore/registry

Finally, if you have the npm package in a tgz or in a local node\_modules
directory you can specify them just as you would on the npm command line:

    tibet install tag 'foo:bar' --npm ./foo_bar.tgz

OR

    tibet install tag 'foo:bar' --npm ./node_modules/foo_bar/

Internally all `tibet install tag` command variations ultimately invoke the
npm command line to download the package and then invoke the same logic that
would be used if you pointed them at a locally unwound package directory.

In each case, the npm command will place your package in a local node\_modules
directory. From there TIBET will look for the {target}.js file in the new
package's directory, the file containing your target type, and invoke its
install() method if found. Once the process has completed the target package in
node\_modules will be deleted if it was placed there by the currently running
command.

Regardless of the method invoked, the default implementations query the type for
manifest information and work from there to install the associated tag assets.


