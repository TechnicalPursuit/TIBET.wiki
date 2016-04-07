...coming soon...

//  ---
//  introduction
//  ---

Part of the vision for TIBET is that it can help seamlessly integrate the
web browser into workflow-driven applications.

To make sure we're all working from the same starting point let's look at
a few definitions from the Workflow Management Coalition...

Workflow revolves around processing individual 'cases' in a meaningful way.
This is accomplished by moving each case through a 'process' made up of one
or more 'tasks'. In workflow terms, a task is a script for how to perform
a transactionally consistent unit of work. The events which drive workflow
processes through a series of tasks are known as 'triggers'.

A specific invocation of a task in response to a trigger is known as an
'activity'; however, before an activity can occur a 'work item', a request
binding a specific task to a specific case, must be constructed. This work
item can then be 'allocated' to an appropriate 'resource' capable of
performing the work.

To assist with resource allocation individual resources are often assigned
to groups.  When the group is functionally-oriented it is referred to as a
'role'. When it is organizationally-oriented it is known as a 'unit' (short
for organizational unit (i.e. "sales").

TIBET takes a very event-driven view of all this, mapping as much of the
workflow model just described into its object and signaling systems:

'case'          ->  Object (any object can represent a case to be processed)
'process'       ->  A defined/designed series of signals and their handlers
'task'          ->  A handler function (the template for doing atomic work)
'trigger'       ->  TP.sig.Signal (Change, TP.sig.Request, UISignal, etc)
'activity'      ->  A specific signal handler invocation
'work item'     ->  TP.sig.Request (i.e. "please perform a task on this
                    case")
'allocation'    ->  A lookup/binding of a specific TP.core.Resource to a
                    TP.sig.Request
'resource'      ->  Any object primarily responsible for servicing requests

In essence, when you need to make a request you can leverage a common
supertype, or create a specific subtype to manage that process. Likewise you
can create custom response types when there's advanced result manipulation
that you need to organize. The rest of the process is handled automatically
by TIBET's signaling system and the request/response matching that happens
automatically via the TP.core.Resource, TP.sig.Request, and TP.sig.Response
base types.

//  ---
//  keys and keyrings
//  ---

A common requirement in resource allocation is that work items be assigned
to resources which have not only the ability, but permission, to perform
the work. In web interfaces this shows up in terms of how different pages,
or portions of a page, are hidden from users without permission to view
and/or modify certain data. This can happen due to both "provisioning"
differences (you didn't buy that module), or data security restrictions.

From an authoring perspective it's problematic to define completely separate
pages to deal with all but the largest-grained cases. What we wanted TIBET
to support was something that would allow you to place permission
requirements on various UI elements and have the UI adjust -- preferably by
using nothing more than standard CSS. While that wouldn't support data
protection directly it would ensure the related UI would remain hidden.

To support easier construction of permission-sensitive UI TIBET uses the
concept of "keys" and "key rings". A "key" in this context is any string you
like, usually a two to four letter mnemonic for some permission. For
example, you might assign 'SLF' to the permission 'store local files'.
A collection of such keys, along with their full descriptions, is called a
"key ring". The intersection of the current user's keys and the various key
requirements you've authored on your UI element can be leveraged by CSS
selectors to alter the UI without the need for custom JavaScript logic.

//  ---
//  roles and units
//  ---

As mentioned earlier, workflow systems organize functional elements into
"roles" and organizational elements into "units". TIBET uses these elements
in managing permission-based behavior.

Key rings, which represent permissions in TIBET, are always associated
directly with a role or unit, and only indirectly with a user by way of the
role(s) and unit(s) to which they are assigned. This assignment is made by
assigning a vCard containing role and unit information to a TP.core.User
instance. As a result of this assignment TIBET will dynamically load and
associate the vCard's role and unit information with that user.

Permission-based behavior, e.g. logic in the application that differs based on
the user's role or unit affiliations, is managed in a similar fashion. Since
the role and user data is managed via types you can alter not only a set of
keys but the actual methods which are invoked based on role and/or unit.

When any role/unit-driven resource (service) is asked to perform a task it
delegates some of that responsiblity to the current role and unit types.
This happens automatically, allowing you to focus on messaging the resource
in a common way, while benefiting from permission-specific functionality.

//  ---
//  real vs. effective users
//  ---

One additional issue around permissions is that a number of applications
require the user to shift between roles of various permission levels. For
example,  developers, quality assurance personnel, operations personnel, and
administrators often need to emulate other users who have fewer permissions.
If this kind of emulation isn't managed properly it's possible for the user
to "lose permissions" during certain transitions and find some of their
control surfaces (user interface elements) are no longer accessible to them.

To deal with this common situation TIBET takes a cue from UNIX permissions
and allows both a "real" and "effective" user to be defined. The currently
defined real user determines the "real role" and "real unit", while the
current effective user determines the effective role and effective unit.

While many applications won't construct more than one user instance, hence
having the same real and effective user, those applications that need more
control can get it simply by creating a second TP.core.User instance and
associating it with the appropriate vCard(s).

As you shift between user profiles TIBET automatically updates the body
element of all open windows (at least those under TIBET's control) to
contain the user's real and effective keys. This augmentation of the body
element provides a hook that you can leverage in your CSS to automatically
control the display of the UI, showing or hiding elements as appropriate to
the current user.  More advanced transitions can be managed by simply
observing changes to the current user.

//  ---
//  security
//  ---

Obviously all this talk about permissions, keys, etc. is focused primarily
on managing the user interface in a meaningful way for the current user. As
always the server should validate user credentials with each call to
ensure that the user has permission to perform those server-side calls. The
value in TIBET's permission system is simply that it pushes much of the
common UI-specific permission-related work to the CSS and markup rather than
requiring custom JavaScript simply to show/hide UI.

If your security requirements need to go even further and conceal the fact
that certain UI elements exist when a user doesn't have permission to access
it's better to simply vend different UI templates from the server.



<?xml version="1.0"?>
<!DOCTYPE keyrings [
  <!ATTLIST keyring id ID #IMPLIED>
  <!ATTLIST key id ID #IMPLIED>
]>
<keyrings xmlns="http://www.technicalpursuit.com/1999/tibet">

  <!--
  A file of sample keyring entries, similar to those you might leverage
  as part of TIBET's TP.core.User type and its org/unit/role permission
  model.

  When a TP.core.Unit or TP.core.Role type is loaded it will typically
  assign one or more keyrings during the type initialize method. For
  example, the TP.core.Role type automatically assigns the keyring named
  "Guest" as a default set of keys all users will acquire.

  NOTE that in these entries we show a few examples of defining a keyring
  as containing one or more keys as well as one or more nested keyrings.
  This hopefully shows how you can avoid repeating blocks of permissions
  across different keyrings by placing common keys into "sub rings" that
  you assign to the more publicly visible keyrings.

  We also show an example of a "precompiled" set of keys, effectively a
  keyring element with a keys attribute containing the keys rather than
  child content. This is a more compact form that TIBET leverages both as
  a cacheing value and as a shorthand format.
  -->

  <!--  role-focused -->

  <keyring id="Guest">
    <key id="R" desc="read"/>
  </keyring>

  <keyring id="Administrator">
    <key id="C" desc="create"/>
    <key id="R" desc="read"/>
    <key id="U" desc="update"/>
    <key id="D" desc="delete"/>
  </keyring>

  <keyring id="Developer">
    <keyring ref="Development"/>
    <key id="B" desc="build"/>
  </keyring>

  <keyring id="QualityControl">
    <keyring ref="Development"/>
  </keyring>

  <keyring id="User">
    <key id="R" desc="read"/>
  </keyring>

  <!--  unit-focused -->

  <keyring id="Development">
    <keyring ref="Administrator"/>
    <key id="T" desc="test"/>
  </keyring>

  <keyring id="Operations">
    <keyring ref="Administrator"/>
  </keyring>

  <keyring id="Public">
    <key id="R" desc="read"/>
  </keyring>

  <!--
  A "precompiled" keyring, avoiding computation of nested key values. this
  is a good format to use when leveraging a web service to acquire
  keyrings by ID since it avoids space and computation overhead (at the
  expense of a little maintainability).
  -->
  <keyring id="Staff" keys="C R U"/>

</keyrings>



<?xml version="1.0"?>
<vCards xmlns="vcard-temp">
  <!--
  A file of sample vCard entries, similar to those you might leverage
  as part of TIBET's TP.core.User type and its org/unit/role permission
  model.

  These entries are based on the XMPP (Jabber) community XEP-0054 spec
  which is also used by TIBET's XMPP support. The FN element provides the
  "id" or "profile name" represented by the vCard. TIBET will use this
  value to locate/register a vCard instance. Note that by using FN in this
  fashion you can create either user-specific vCards or more general
  "user-profile" vCards that are reused by all users fitting that profile.

  Once a user has logged in you may find it useful to query for a vCard
  by ID and associate it with that user. The information in that vCard is
  used by TIBET to associate organization-specialized unit and role data
  with the user, effectively granting them the permissions found in the
  designated role and unit types.

  To avoid the requirement for a custom web service to vend unit and role
  information TIBET uses types, which can be autoloaded, to contain the
  specific role and unit data. The type names are qualified by the ORGNAME
  as a namespace to avoid conflicts while ORG and ROLE information is used
  as the "local" portion of the name.

  In the sample entries below we've defined the TP.core.Roles
  Public:Guest, TeamTIBET:Administrator, TeamTIBET:Developer,
  TeamTIBET:Manager, TeamTIBET:QualityControl, and TeamTIBET:User. (i.e.
  these are the unique combinations formed by looking at the
  <ORGNAME>:<ROLE> values.)

  We've also defined the TP.core.Unit types Public:Public,
  TeamTIBET:Operations, TeamTIBET:Development, TeamTIBET:Management, and
  TeamTIBET:Staff. (i.e. these are the unique combinations formed by
  <ORGNAME>:<ORGUNIT> values.)

  NOTE that according to the vCard 2.1 RFC, the VERSION, FN, and N
  elements are required in any valid vCard so we reflect that here. Also
  NOTE that the ORG content in a standard vCard is represented as a string
  of structured text of the form orgname;orgunit;orgunit;orgunit which
  allows the specification of unit hierarchy data. The XMPP vCard spec
  doesn't speak to that issue, but we follow that convention within the
  ORGUNIT text content, allowing you to define a semicolon-separated list
  of UNITS in top-down hierarchy order. Since this approach allows you to
  convey multiple unit assignments within a single vCard we extend ROLE
  to follow a similar convention, allowing you to define a set of roles
  as semicolon-separated values as well. The goal here is to avoid having
  to alter the schema defined by XMPP XEP-0054, while adding the support
  necessary to avoid having to create multiple vCards just to define
  multi-unit and/or multi-role assignments.
  -->

  <!-- sample guest account -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>demo</FN>
    <N>demo</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Guest</ROLE>
    <ORG>
      <ORGNAME>Public</ORGNAME>
      <ORGUNIT>Public</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample administrator -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>admin</FN>
    <N>admin</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Administrator</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Operations</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample developer login -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>devl</FN>
    <N>devl</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Developer</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Development</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample manager login -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>mgr</FN>
    <N>mgr</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Manager</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Management</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample QA login -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>qa</FN>
    <N>qa</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>QualityControl</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Development</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample "user" login -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>user</FN>
    <N>user</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>User</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Staff</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample user-specific login, showing single-role/single-unit -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>inforat</FN>
    <N>inforat</N>
    <JABBERID>inforat@localhost</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Evangelist</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Marketing</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample user-specific login, showing multi-role/multi-unit -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>idearat</FN>
    <N>idearat</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Manager;Developer</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Management;Development</ORGUNIT>
    </ORG>
  </vCard>

  <!-- sample user-specific login, showing multi-role/multi-unit -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>ss</FN>
    <N>ss</N>
    <JABBERID>{USER}</JABBERID>
    <X-PASSWORD>{USER}</X-PASSWORD>
    <ROLE>Manager;Developer</ROLE>
    <ORG>
      <ORGNAME>TeamTIBET</ORGNAME>
      <ORGUNIT>Management;Development</ORGUNIT>
    </ORG>
  </vCard>

  <!-- Server configuration vCards - like many you will find in the
    XMPP/Jabber world.

    NB: We've added some custom keys to vCard support in TIBET. These
    are used for vCard entries that point to server resources. They
    include:

    X-USERNAME      <key value>     Used as the 'username'
                      for servers that require login information.
    X-PASSWORD      <key value>     Used as the 'password'
                      for servers that require login information.
    X-AUTH        [BASIC|DIGEST]    What kind of authentication
                      the server uses to authenticate users. If this is known
                      beforehand, TIBET can perform the authentication itself to
                      avoid the initial roundtrip to the server to determine
                      authentication schemes.
    X-SECRET-KEY    <key value>     Used as the 'secret key'
                        for servers that require login information. This
                        complements the standard vCard 'KEY' key which is
                        the public key for these types of servers.
    X-IS-WEBDAV     [true|false]    Whether or not the server is
                        capable of processing WebDAV queries.
    X-XMPP-CONN-TYPE  [BINDING|POLLING] Used for XMPP servers.
                        Indicates whether the connection to the server
                        will use XMPP 'binding' or 'polling' (deprecated)
                        support.
  -->

  <!-- An XMPP server set up on 'localhost' and using an XMPP 'binding'
    (XEP-124) connection -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>XMPPServiceDefault</FN>
    <N>localhost</N>
    <DESC>The default Jabber server</DESC>
    <URL>http://localhost:5280/http-bind/</URL>
    <X-XMPP-CONN-TYPE>BINDING</X-XMPP-CONN-TYPE>
  </vCard>

  <!-- The Amazon S3 server's vCard -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>AmazonS3ServiceDefault</FN>
    <DESC>The Amazon S3 Service</DESC>

    <!-- Note no trailing slash here! -->
    <URL>http://s3.amazonaws.com</URL>

    <!-- The keys aren't supplied here ;-) -->
    <!-- Your Amazon key (prompt for it) -->
    <KEY>{USER}</KEY>
    <!-- Your Amazon secret key (prompt for it) -->
    <X-SECRET-KEY>{USER}</X-SECRET-KEY>
  </vCard>

  <!-- The WebDAV test server's vCard -->
  <vCard xmlns="vcard-temp">
    <VERSION>1.1</VERSION>
    <FN>WebDAVServiceDefault</FN>
    <DESC>The WebDAV test Service</DESC>
    <URL>http://localhost:1407/_tds/webdav/</URL>
    <X-IS-WEBDAV>true</X-IS-WEBDAV>
  </vCard>

</vCards>

