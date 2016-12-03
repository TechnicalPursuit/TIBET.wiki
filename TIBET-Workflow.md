The TIBET Workflow System (TWS) is a unique and powerful feature of the [TIBET
Data Server (TDS)](TIBET-Server) supporting construction and choreography of
micro-service workflows.

The TWS couples unique features of [CouchDB](TIBET-CouchDB) (native
HTTP support, change notification, etc.) with features of the
TDS and TIBET to create a scalable and fault-tolerant foundation for
workflow-driven web services.

---
<img alt="TIBET Workflow" src="./images/workflow_overview.png"/>
---
<div width="100%" align="center">Workflow Overview</div><br/>

CouchDB provides the data storage and change notification features which drive
TWS operation. Storage of a new job document triggers flow activation. As each
task completes and updates the database a new change notification is generated
which triggers activation of the next task. All operation is done in response to
changes to persistent state in CouchDB so task and workflow state are never
lost.

Scripting together individual task (microservice) plugins in the form of
workflows allows you to leverage services in a highly-configurable and
composable fashion.

---

#### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Powerful, micro-service engine running on Node.js.
- Job state changes are persistent and trigger actions.
- Event-driven task and job transitions via change feed.
- Fully extensible via micro-services written in simple JS.
- Fully supported as part of the overall TIBET ecosystem.

<a name="tl" href="#"></a>
## tl;dr

The TIBET Workflow System (TWS) is a built-in feature of the TDS which supports
micro-service workflows or `flows`. Individual flows are composed of one or more
`tasks`. Tasks can take any form. Samples are sending email, storing data via
AWS, or performing credit card transactions. Writing your own tasks is simple,
letting you keep your server-side logic highly composable and customizable.

Once you've created the proper `task` and `flow` documents in CouchDB and
activated the TWS any new `job` document which is stored will trigger activation
of the associated `flow` and its related `task` operations.

Parameters can be passed in the `job` for individual `task` steps. Default
parameters are drawn from the `task` and `flow` document templates.

Each `job` gets a unique copy of the `task` and `flow` information so you have
full audit trails for every `job`.

---

<a name="toc" href="#"></a>
## In Depth

#### [TWS Cookbook](#cookbook)

##### Preliminaries
- [Create/init a TDS-enabled project](#createproj)
- [Enable the TDS tasks plugin](#enabletws)
- [Install task plugin dependencies](#installdeps)
- [Install CouchDB](#installcouch)
- [Confirm TDS parameters for CouchDB](#confirmparams)
- [Make sure CouchDB is running](#confirmcouch)
- [Create the task engine database](#createprojdb)
- [Create the task engine views](#createengineviews)
- [Start the TIBET Data Server](#starttds)

##### Tasks & Workflows
- [Define a Task](#definetask)
- [Define a Workflow](#defineflow)

##### Jobs
- [Submit a job via the TDS 'jobs' route](#submitviatds)
- [Submit a job directly to CouchDB](#submitviacouch)

#### [Concepts](#concepts)
- [Definition](#definition)
    - [Tasks](#tasks)
    - [Flows](#flows)
- [Execution](#execution)
    - [Job Requests](#jobrequests)
    - [Job Updates](#jobupdates)
    - [Job Initialization](#jobinitialization)
    - [Task Execution](#taskexecution)

#### [Internals](#internals)
- [Views](#internalviews)
- [Tasks](#internaltasks)
- [Flows](#internalflows)
- [Jobs](#internaljobs)

---

<a name="cookbook" href="#"></a>
## TWS Cookbook

#### Preliminaries

<a name="createproj" href="#"></a>
##### Create/init a TDS-enabled project

Create a TDS-enabled TIBET project using the typical steps:

```bash
$ tibet clone {{appname}}
$ cd {{appname}}
$ tibet init
```

Alternatively you can create a CouchDB-focused project via:

```bash
$ tibet clone {{appname}} --dna couch
$ cd {{appname}}
$ tibet init
```

<a name="enabletws" href="#"></a>
##### Enable the TDS tasks plugin

With your project initialized, enable the TDS `tasks` plugin:

```bash
$ tibet config tds.use_tasks=true
```

<a name="installdeps" href="#"></a>
##### Install task plugin dependencies

Depending on the tasks you intend to use you will need to add certain package
dependencies to your project.

###### mail-smtp

The built-in `mail-smtp` task uses `nodemailer` to send mail via an SMTP host.
If you want to use that task in your workflows install the dependencies via:

```bash
npm install --save nodemailer
```

###### s3-upload

The built-in 's3-upload' task uses `aws-sdk` (Amazon AWS NodeJS) to communicate
with S3. Install that package using:

```bash
npm install --save aws-sdk
```

<a name="installcouch" href="#"></a>
##### Install CouchDB

If you don't have a copy of CouchDB running (or a cloud-based instance available
from Cloudant or a similar hosting service) you need to install CouchDB first.

Follow the instructions at http://couchdb.apache.org/ to install and configure
CouchDB, or the instructions at the cloud-based hosting service of your choice.

<a name="confirmparams" href="#"></a>
##### Confirm TDS parameters for CouchDB are set

The TWS relies on a CouchDB database to store flow, task, and job documents and
their associated views. CouchDB connection and database information is specified
by TIBET configuration parameters and/or environment variables.

There are 4 commonly used environment variables which override any settings
found in the TIBET configuration values.

NOTE: Environment variables are recommended for anything involving a username or
password since they are less likely to be checked in to a repository
inadvertently.

``` bash
COUCH_URL       //  a full URL including any user/pass information

COUCH_USER      //  optional username for basic authentication
COUCH_PASS      //  optional password for basic authentication

COUCH_DATABASE  //  the name of the database to connect to

COUCH_APPNAME   //  TIBET-specific. What _design/{{application name}} ?
```

If you're running a local instance that doesn't require authentication data you
can rely entirely on TIBET configuration values. These include:


```
TDS.getcfg('tds.couch.scheme') || 'http'
TDS.getcfg('tds.couch.host') || '127.0.0.1';
TDS.getcfg('tds.couch.port') || 5984;

TDS.getcfg('tws.db_name') || TDS.getcfg('tds.couch.db_name') || TDS.getcfg('npm.name');
TDS.getcfg('tws.db_app') || TDS.getcfg('tds.couch.db_app') || 'tibet';
```

You can list (and adjust) the various settings using `tibet config`:

```bash
$ tibet config tws
{
    "tws.db_app": "tws",
    "tws.db_name": "taskdb",
    ...snipped...
}

$ tibet config tds.couch
{
    "tds.couch.db_app": "tibet",
    "tds.couch.host": "127.0.0.1",
    "tds.couch.port": "5984",
    "tds.couch.scheme": "http",
    ...snipped...
}
```

<a name="confirmcouch" href="#"></a>
##### Make sure CouchDB is running

Use `curl` or a similar command to confirm CouchDB is accessible:

```bash
$ curl -X GET http://127.0.0.1:5984

{"couchdb":"Welcome","uuid":"7fc1109a1e23ff100270f46ee4afb887","version":"1.6.0","vendor":{"version":"1.6.0","name":"The
Apache Software Foundation"}}
```

<a name="createprojdb" href="#"></a>
##### Create the task engine database

If you're comfortable with `curl` you can use a simple command to create your
database. Just substitute your scheme://host:port/etc below:

```
curl -X PUT http://127.0.0.1:5984/{{task_db_name}}
```

If you are in a TIBET CouchDB-enabled project (--dna couch) you can
use the `tibet createdb` command to construct the target database.

For a project where you'll use different databases for your application and the
task engine (recommended) you will run this command once for each database:

```bash
$ tibet createdb
Delegating to 'tibet make createdb'
CouchDB base [http://127.0.0.1:5984] ?
using base url 'http://127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
Task success: 7400ms.
```

If you get an error stating that `You are not a server admin.` you'll need to
adjust your parameter values to include a valid username/password combination
for a CouchDB administrator. We've used 'admin' and 'admin' below:

```bash
$ tibet createdb
Delegating to 'tibet make createdb'
CouchDB base [http://127.0.0.1:5984] ? http://admin:admin@127.0.0.1:5984
using base url 'http://admin:admin@127.0.0.1:5984'.
Database name [{{appname}}] ?
creating database: http://127.0.0.1:5984/{{appname}}
database ready at http://127.0.0.1:5984/{{appname}}
Task success: 7400ms.
```

<a name="createengineviews" href="#"></a>
##### Create the task engine views

For proper operation you need to ensure that your target CouchDB database
includes definitions for the [Views](#views) described in the
[Internals](#internals) section.

Take a moment and confirm that you have the simple views for querying `jobs`,
`tasks`, and `flows` or create them as defined in the interals section.

_NOTE that a future release will include TIBET CLI/makefile support for managing
the initial database creation and configuration for the TWS._

<a name="starttds" href="#"></a>
##### Start the TIBET Data Server:

```bash
$tibet start
```

#### Tasks & Workflows

<a name="definetask" href="#"></a>
##### Define a Task:

Tasks are JSON documents stored in CouchDB and used as steps in a Flow.

```json
{
    "type": "task",
    "name": string,
    "params": [JSON],
    "error": [string],
    "timeout": [number=15000],
    "retry": [number=0],
    "flow": [string],
    "plugin": [string]
}
```

Each concrete task must include a `type` of `task`, and a unique `name`.

Each task `name` must match a TWS plugin from the project's `tasks` directory.
Use `plugin` to reference a different TWS plugin to process this task type.
Built-in tasks include 'mail-smtp' and 's3-upload' among others.

###### mail-smtp

As a concrete example, here's a task definition for the built-in `mail-smtp`
plugin:

```json
{
    "_id": "a01afc4bf5eb289e82d543331e000874",
    "_rev": "6-3e0f637833a3f1042c19f4c4fc744012",
    "type": "task",
    "name": "mail",
    "plugin": "mail-smtp",
    "params": {
        "smtp": {
            "service": "gmail",
            "auth": {
                "user": "someuser@yourdomain.com"
                "pass": "tibetencryptoutputforpassword"
            }
        },
        "from": "mailer@yourdomain.com",
        "html": "<code>{{json params}}</code>"
    }
}
```

Using Futon or Fauxton to create a new document you can cut/paste the content of
the above document, leaving out the `_id` and `_rev` portions and adjusting the
specifics to match your particular SMTP server requirements.

Be sure to _save the document_.

**For security reasons the value for `params.smtp.auth.pass` should always
be stored in encrypted form.** See `tibet help encrypt` for more information on
how to use the TIBET CLI to produce an encrypted password value you can store
safely. (The TDS will automatically decrypt these values using environment
values to drive the decryption).

**NEVER STORE UNENCRYPTED CREDENTIALS IN COUCHDB.**

If you need more information on the `smtp` parameter options see the
documentation on `nodemailer`, the underlying SMTP transport used for this task.
Common alterations would be to change the `service` or use a specific `host` and
`port`.


###### s3-upload

Another concrete example for the built-in `s3-upload` plugin is shown below:

```json
{
   "_id": "a01afc4bf5eb289e82d543331e010506",
   "_rev": "3-5eb48f250eeebe057b351bb666e20921",
   "type": "task",
   "name": "s3",
   "plugin": "s3-upload",
   "params": {
       "auth": {
           "id": "870e53f68dfa6b2fd7144762b8460ccf07a54b79",
           "secret": "ff337df0a69f044ba5260672be7d1dc01aa57b7e4a0c1b51d059d98d0448ff958ebf2bbc21c3ca2b"
       },
       "region": "us-east-1",
       "bucket": "default",
       "key": "",
       "body": ""
   }
}
```

As shown in our example above you can also provide values for the other
parameters used by the `s3-upload` task including the region, bucket name, key,
and body (which can be a handlebars template which will be merged with the task
parameter data).

As with the `mail-smtp` plugin the auth values shown here for `id` and `secret`
are the result of running `tibet encrypt` on your actual S3 credential values.

**NEVER STORE UNENCRYPTED CREDENTIALS IN COUCHDB.**


See the <a href="#tasks">full Tasks documentation</a> for more details on task
documents.


<a name="defineflow" href="#"></a>
##### Define a Workflow:

Workflows (flows) are CouchDB documents defining one or more tasks to be run
when a job referencing that workflow is initiated.

```json
{
    "type": "flow",
    "name":  string,
    "owner": string,
    "tasks": JSON,
    "params": [JSON],
    "error": [string],
    "timeout": [number=60000],
    "retry": [number=0],
    "enabled": [boolean=true]
}
```

Each workflow must include a `type` set to `flow` as well as a `name` and `owner`
which combine to form a unique composite key for job triggering. The owner value
is often correlated to unique client IDs in environments which support multiple
clients.

In addition to the composite key values each flow requires a `tasks` object
defining a `structure` and associated task configuration.

At the present time the only valid `structure` is `sequence`, meaning an ordered
list of tasks. Future releases will support additional structure types allowing
you to create AND, OR, and JOIN conditions for more complex choreography.

As a concrete example, here's a flow definition which will test our previously
defined `mail` task:

```json
{
   "_id": "a01afc4bf5eb289e82d543331e00231b",
   "_rev": "3-a51bac441850ff8ea665f3cf4dbb658d",
   "type": "flow",
   "name": "mailtest",
   "owner": "Team TIBET",
   "tasks": {
       "structure": "sequence",
       "sequence": [
           "mail"
       ]
   }
}
```

As with our previous example, you can simply cut/paste the content here into a
new document using Futon/Fauxton, skipping the `_id`, and `_rev` portions.

Be sure to _save the document_.

See the <a href="#flows">full Flows documentation</a> for more details on
flow documents.


#### Jobs

Actual processing of tasks via workflows is done by creating a "job" by creating
a document whose `type` is `job`.

```json
{
    "type": "job",
    "flow": string,
    "owner": string,
    "params": [JSON]
}
```

Each job must include a `flow` name and `owner` value which match a known
workflow name and owner combination. If no matching flow/owner is found the job
will fail.

An optional `params` block can also be provided to pass parameters to the
various tasks in the workflow. For flows with unique task names you can simply
provide the name. For flows with multiple invocations of a task you can qualify
the name with an index number as in `{{task-N}}` as the examples below show.

NOTE you should adjust the `to` value and `taskdb` database name to match your
configuration:

```json
curl -X POST \
     -H 'Content-Type: application/json' \
     -d '{"type":"job", "flow":"mailtest","owner":"Team TIBET","params": "mail": {"to": "your@email.here", "subject": "TWS mail check"}}}' \
     http://127.0.0.1:5984/taskdb

curl -X POST \
     -H 'Content-Type: application/json' \
     -d '{"type":"job", "flow":"mailtest","owner":"Team TIBET","params": "mail-0": {"to": "your@email.here", "subject": "TWS mail check"}}}' \
     http://127.0.0.1:5984/taskdb
```

---

<a href="#" name="concepts"></a>
## Concepts

TWS operation is driven by documents and views stored in CouchDB which
reference and trigger invocation of TWS plugins kept in
the `~tds_tasks` directory of your project.

(FUTURE) Pages vended from the `/_tds/admin` route provide a simple way to manage
tasks, workflows, and jobs without interacting directly with CouchDB but you can
always do so, provided you know the schema of the documents the TWS
relies upon.

TWS-related documents fall into two broad categories: definitions and
executions.

Definitions are relatively static documents which define the
individual tasks and workflows the system is configured to execute. Executions
are documents containing runtime execution state and history. We'll start out
looking at the definition documents.

<a href="#" name="definition"></a>
### Definition

<a href="#" name="tasks"></a>
#### Tasks

A task is a single atomic step in a larger workflow. All flows are defined as
a set of 0-N tasks. Individual tasks are defined in documents with the following
form:

```json
{
    "type": "task",
    "name": string,
    "params": [JSON],
    "error": [string],
    "timeout": [number=15000],
    "retry": [number=0],
    "flow": [string],
    "plugin": [string]
}
```

Only `type` and `name` are required.

##### type

The required `type` field must always be `task` for a task definition.

##### name

The required `name` field must be a string identifying the task. The value here
is used as a key in Flow definitions and cross-checked in `params` fields for
any parameter values which should be defaulted or passed to the task.

NOTE: the `name` field must match a known TWS plugin in your project's
`~tds_tasks` directory. If not, you must use the `plugin` field to point to
to the proper plugin.

##### params

The optional `params` field should contain JSON-formatted data for default
values. This field's values are copied into the individual step execution
documents for the task.

##### error

The optional `error` field specifies a task to run if the named task fails.
Failure can occur due to timeout, retry exhaustion, or other situations. If you
want to perform multiple steps on error you can reference a task which points to
a flow. See the `flow` property.

##### timeout

The optional `timeout` field defines a millisecond count during which a job
running this task must complete the task or cause the job to time out. The
default is `15000` milliseconds (15 seconds).

##### retry

The optional `retry` field defines how many times this task can be retried if it
fails for any reason. The default value is 0 meaning tasks do not retry by
default. Note that this is a `retry` count, not a "total attempts" number, in
other words, a retry count of 2 means the task will be attempted a total of 3
times (the initial attempt and two retry attempts).

##### flow

(FUTURE) The optional `flow` field lets you specify that this task definition is
actually a reference to a named flow, meaning the task is run by running the
flow in question as a job step. When this field is specified only the `type`,
`name` and `error` fields are used, the `plugin`, `retry`, and `timeout` fields
are ignored and the flow's task values are used.

##### plugin

The optional `plugin` field lets you define the file name of the task's plugin.
This file will always be found in the project's `path.tds_task` directory and
defaults to task `name`.

---

<a href="#" name="flows"></a>
#### Flows

Flows, or more accurately "workflows", define a configuration of tasks to be
executed in response to Job requests. A flow is defined as follows:

```json
{
    "type": "flow",
    "name":  string,
    "owner": string,
    "tasks": JSON,
    "params": [JSON],
    "error": [string],
    "timeout": [number=60000],
    "retry": [number=0],
    "enabled": [boolean=true]
}
```

Only `type`, `name`, `owner`, and `tasks` are required.

##### type

The required `type` field must always be `flow` for a flow definition.

##### name

The required `name` field must be a unique string identifying the flow. The
value here is used by a Job request's `flow` value to identify the workflow
which should run.

##### owner

The required `owner` field defines the owner of the workflow definition. The
combination of flow name and flow owner creates a composite key. Job requests
much match both the name and owner of a valid flow definition to trigger a
workflow to execute.

##### tasks

The required `tasks` entry contains a JSON string defining the structure of the
workflow. During job execution a copy of this field is made in the `job`
document so that jobs run independently of the workflow and maintain their
script for logging/auditing.

```json
{
    "structure": "sequence",
    "sequence": array
}
```

As shown above, the `tasks` field takes an object defining a `structure` which
currently must be set to `sequence` and a matching `sequence` key containing an
array of task names. Future versions will support other `structure` values.

##### params

(FUTURE) The optional `params` field should contain JSON-formatted data for
default values. As with `task` parameters a flow's `params` field contains
default values for the tasks it contains. To pass parameters from a
flow to a task you can use keys matching the step names. Step names follow a
format of {{taskname}}-N so a workflow invocation of a task `fluff` as the
second job step can be parameterized using a key of 'fluff-2'.

##### error

The optional `error` field specifies a task to run if the named flow fails.
Failure can occur due to timeout, retry exhaustion, or other situations. If you
want to perform multiple steps on error you can reference a task which points to
another flow.

##### timeout

(FUTURE) The optional `timeout` field defines a millisecond count during which a
job running the entire flow must complete the flow or cause the job to time out.
The default is `60000` milliseconds (1 minute). Note that for flows this figure
is not a hard cutoff but instead is treated as a cutoff for new task startup. In
other words an in-process task may exceed this limit and, if it's the final
task, cause the job to run successfully even though it may have taken slightly
longer. No new tasks will trigger beyond the timeout value however.

##### retry

The optional `retry` field defines how many times this flow can be retried on
failure. The default value is 0 meaning flows do not retry by default. Flows
are not atomic so setting this value to a non-0 value will cause
the flow's last uncompleted task to be retried.

##### enabled

(FUTURE) The optional `enabled` field can be used to disable a workflow so no
jobs for that workflow will run. Jobs requesting the flow will fail until it is
re-enabled. Enabled defaults to true.

---

<a href="#" name="execution"></a>
### Execution

TWS execution is initiated by storage of a Job document. The document stored to
trigger a job request is updated throughout execution and notification of those
persistent state changes drives each subsequent step in task execution.

By triggering and tracking execution via document storage and change
notification the TWS ensures that job state is never lost due to process
failures and that task execution can be handled across multiple observing
TDS/TWS processes.

<a href="#" name="jobrequests"></a>
#### Jobs

Like tasks and flows a job is essentially just a JSON document stored in
CouchDB. The difference is that a job document is updated during workflow
execution to track the current state of a specific workflow invocation. An
initial job request includes:

```json
{
    "type": "job",
    "flow": string,
    "owner": string,
    "params": [JSON]
}
```

Note that `params` are optional but certain tasks may require them and will fail
if the job does not specify appropriate values. See the documentation for
specific task runners for more information.


##### type

The required `type` field must always be `job` for a job request.

##### flow

The required `flow` field must identify a specific flow to be executed. In
combination with the `owner` field this must match an enabled flow definition.

##### owner

The required `owner` field must identify a specific flow owner. In combination
with the `flow` value this must match an enabled flow definition.

##### params

The optional `params` field should contain JSON-formatted data which is parsed
then used by the various tasks in a workflow as needed.

<a href="#" name="jobupdates"></a>
#### Job Updates

During execution a Job's document is modified to contain the current state of
execution for a particular workflow invocation. Fields in an active job document
include:

```json
{
    "type": "job",
    "flow": string,
    "owner": string,
    "params": JSON,
    "tasks": JSON,
    "start": number,
    "state": string,
    "steps": array,
    "exit": number,
    "end": number
}
```

The first four fields, `type`, `flow`, `owner`, and `params` were described
earlier as a Job Request however note that in an active job the
`params` field always contains a value combining the expanded defaults and any
optional paramters passed to the job.

##### tasks

The `tasks` field is a copy of the `flow`'s JSON task string at the moment the
job is initialized. This allows jobs to run independently of `flow` edits.

##### start

The `start` field contains the JavaScript `Date.now()` value captured at the
moment the job is initialized. This value supports timeout checks and
elapsed time calculation.

##### state

The `state` field contains the current job state. The state value depends on the
task `structure` and task execution results however there are a few fixed states
which are used by the engine internally. These states use a `$$` prefix and
include:

```js
$$ready     - Job or step entry
$$timeout   - Job or step entry
$$error     - Job or step entry
$$complete  - Job or step entry

$$cancelled - (FUTURE)

$$active    - Step entry only
```

Jobs start out without a state field and have this value set to `$$ready` on
completion of job initialization. Jobs with a `$$ready` state can be picked
up by TWS task runners.

While a job has unprocessed tasks and has not failed or timed out the state
is determined by the task(s) being run. By default the engine will set the state
to `{{taskname}}-N` where N is a step count. This value provides "progress"
information of a sort.

When the job has finished for any reason it will have a `$$complete` state and
the `exit` field will contain an exit code defining success or failure.

If a task or flow times out the engine sets the state to `$$timeout`. This
state triggers retry logic which looks at which level (task or flow) timed
out and its `retry` count.

##### steps

The `steps` field is an array containing an entry for each task run by the job.

Upon completion of a job the `steps` array contains the sequence of actual tasks
run by the job regardless of how the original flow definition may have been
defined. In other words, it represents the specific path the job took through
the workflow structure.

Each item in the `steps` array consists of an execution entry of the form:

```json
{
    "task": string,
    "pid": number,
    "params": JSON,
    "state": string,
    "start": number,
    "end": number,
    "exit": number,
    "result": string
}
```

A step entry's `task` field contains the name of the task being run.

Each step entry has  `pid` assigned by the TWS process which is running the
task. This pid value locks the task so only that process can run it. If the task
times out the retry logic will determine if the `pid` can be cleared to support
retry.

The `params` field of a step entry contains any parameter data passed to the
task which was run for that step. This value is assembled from job `params` and
default data.

The `state`, `exit`, `start`, `end` fields are used just as they are for a job,
containing the individual step's state, exit code, and timing data.

The `result` field of a step entry contains any data returned by task execution.

##### exit

The `exit` field is set upon job completion to a value similar to that used by
Node.js. A `0` represents a successful job. A non-zero value represents a
failed job of some type.

##### end

The `end` field contains the JavaScript `Date.now()` value captured at the
moment the job is completed (set to the `$$complete` state).

<a href="#" name="jobinitialization"></a>
#### Job Initialization

When the TWS machinery is triggered by a new job document any TWS-enabled
process can respond to that request. Before actual task processing begins
however, the job must be initialized so its tasks, parameters, and state
tracking slots are in place.

To minimize thrashing due to a flurry of document updates job initialization is
done in a single document update which sets the following fields:

```
state  - $$ready
start  - the current Date.now() value
tasks  - copy of the job flow's tasks slot (snapshot of workflow script)
params - expanded JSON representation of job and task params data values
steps  - an empty array [] for holding individual task execution records
```

When the job is saved with these updates all observing TWS processes are again
notified of a document change and task execution begins.

_Note that each job automatically gets a unique id (`_id`)  via CouchDB._

<a href="#" name="taskexecution"></a>
#### Task Execution

##### Acceptance

The first check in each job update cycle is to see if the job is on a "task
boundary". This is inherently true when the job is `$$ready` but once the first
task begins processing the job's last step entry `state` is checked and treated
as the current job state.

Jobs on task boundaries trigger the current TWS processes to compete for work by
"accepting" individual tasks, signifying which process will run each one. In the
current `sequential` structure only one task at a time can be active but future
versions of the TWS should support parallel task execution depending on task
and flow compatibility.

Before accepting a task the TWS process first computes the 'next task' to be
run, then ensures it has the proper plugin for the task. If the process does not
have the required plugin no action is taken. This check allows you to configure
different TWS processes to have specific "task profiles" so you can distribute
work across processes or hosts.

If no TWS processes are registered for a task the job will eventually time out.

Accepting a task occurs upon creation of a step entry with a `state` of
`$$ready` and a `pid` value set to the Node.js `process.pid` value of the TWS
process. Since CouchDB won't allow two processes to update the same version of a
job document the first TWS process to save the entry "wins" and becomes
responsible for running the task.

##### Invocation

When a TWS process receives a job update that's not on a task boundary, one with
an unfinished step it owns (via `pid`), it takes action based on the current
step `state`.

A `state` of `$$ready` means the task plugin needs to be loaded and invoked. In
response, the entry's `start` value is set to `Date.now()`, the `state` is
set to `$$active`, and the task entry is invoked. The document is then saved,
triggering another notification cycle.

A `state` of `$$active` is essentially ignored since it's just notification of
the job's being activated. The interesting activity at this point is happening
in the task plugin.

With the task plugin running the owning TWS process is essentially waiting on
either a timeout condition or a response from the plugin. Either will
result in the TWS process acquiring new information it needs to save to the step
entry.

If the task runs successfully the return data is used to set the `result` value,
the `state` is set to `$$complete`, `end` is set to `Date.now()`, and the job is
saved. Notification of this change will trigger the execution cycle to repeat
with the job back on a task boundary.

##### Exceptions

$$timeout

If a task times out the step `state` is set to `$$timeout` and the document is
saved.

Receiving a `$$timeout` state triggers a retry attempt.

A `$$timeout` state represents a task boundary, meaning that all TWS processes
can act in response. This approach helps load balance in response to timeouts.

If the last step entry state is `$$timeout` the 'next task' computation
machinery checks the `retry` data for the task. If a retry is appropriate the
computation returns the same task, essentially repeating the step and letting
all TWS processes compete for the new step.

If retry is not appropriate the step's `state` is set to `$$error`, the `exit`
value is set to reflect a timeout error, and the document is saved, triggering
error flow processing. NOTE: this update is only done by the owning `pid`
process to minimize potential conflicts. If the original `pid` process is no
longer running the overall job will eventually time out.

$$error

If a task throws an error the `state` is set to `$$error` and the document
is saved.

Receiving an `$$error` state triggers error flow processing.

A `$$error` state represents a task boundary, meaning that all TWS processes
can act in response. This approach helps redistribute work in response to
errors.

If the last step state is `$$error` and the related task definition includes
an `error` field that field's value is returned by the 'next task' computation
machinery. All TWC processes are free to compete for this task, which can
potentially 'recover' the step.

If there is no `error` field for the task itself the computation machinery looks
to the job's flow definition and returns any `error` task found there. If there
is no `error` task for the job the job state is set to `$$complete` along with
an `exit` value that is non-0.

Note that a job's final `state` and `exit` values are determined by the last
step executed and that may be a step in an `error` task flow. This implies that
`error` tasks should be designed to consider their final step exit values.

##### Lather, Rinse, Repeat

In all cases once a termination event (success or failure) occurs the `end`
timestamp, `state` field and `exit` code are updated to reflect the step's final
resolution.

If the job has more tasks to run this cycle will continue, with a TWS process
accepting the next task, and the next, until the job completes in some fashion.

<a href="#" name="internals"></a>
## Internals

<a href="#" name="internalviews"></a>
### Views

The TWS interacts with CouchDB by manipulating documents and querying the
document store for information. **The queries used by the TWS rely on a small
set of CouchDB view definitions which must exist in the target database.**

To create each view we'll use the Futon application which comes built in to
CouchDB.

Navigate to the task engine database (`tasker` in our example here`) and select
'Temporary View...' from the View: menu as shown below.

---
<img alt="Futon View Creation" src="./images/task_futon_views.png"/>
---
<div width="100%" align="center">Futon View Creation</div><br/>

Using the JavaScript source in each of the sections below as the 'Map
Function' copy and paste each view's definition into place and use the 'Save
As...' button to Save each view using the name provided in each section. Note
you need to use `app` as the 'Design Document' name as shown in the screenshot
below:

---
<img alt="Futon Save View As" src="./images/task_view_saveas.png"/>
---
<div width="100%" align="center">Futon Save View As...</div><br/>

<a href="#" name="internaltasks"></a>
#### Tasks

A view on the 'app' design document named 'tasks' for task name filtering:

```js
function(doc) {
    if (doc.type === 'task') {
        emit(doc.name, doc);
    }
}
```

<a href="#" name="internalflows"></a>
#### Flows

A view on the 'app' design document named 'flows' for flow name filtering:

```js
function(doc) {
    if (doc.type === 'flow') {
        emit(doc.name + '::' + doc.owner, doc);
    }
}
```

#### Jobs

A view on the 'app' design document named 'jobs' for job-by-flow filtering:

```js
function(doc) {
    if (doc.type === 'job') {
        emit(doc.flow + '::' + doc.owner, doc);
    }
}
```

