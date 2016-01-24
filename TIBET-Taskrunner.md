## Introduction

The TIBET Taskrunner is simple workflow-like task execution feature available
via the [TIBET Data Server (TDS)](TIBET-Server) and its built-in `tasks` plugin.
The Taskrunner is currently a simple sequence runner but it does support nested
sequences and error flows.

The current taskrunner relies on [CouchDB](TIBET-CouchDB) for storage of task
specifications, workflow definitions, and job status information. Simple
administration pages accessible via the `/tasks` route allow you to quickly
configure tasks, flows, and jobs.

---
## tl;dr

Create a TIBET+CouchDB project using the typical steps:

```bash
$ tibet clone tasker --dna couch
$ cd tasker
$ tibet init [--link]
```

With your project initialized, enable the TDS `tasks` plugin:

```bash
$ tibet config tds.use.tasks=true
```

Start the server:

```bash
$tibet start
```

Open the route `/tasks/admin` from any HTML5-compliant browser.

---
<img alt="Taskrunner Administration" src="./images/task_admin.png"/>
---
<div width="100%" align="center">Task Administration</div><br/>

---
## Cookbook


```json
{
    "type": "flow",
    "name": "mailbucket",
    "owner": "Team TIBET",
    "tasks": ["mail", "s3"]
}
```


---
## Concepts

Coming soon...







---
## Internals

Taskrunner operation is driven from documents and views stored in CouchDB.

The pages vended from the `/tasks` route provide a simple way to manage tasks,
workflows, and jobs without interacting directly with CouchDB but you can always
do so, provided you know the schema of the documents the taskrunner relies
upon.

### Definitions

Taskrunner documents fall into two general categories: definitions and
executions. Definitions are relatively static documents which define the
individual tasks and workflows the system is configured to execute while
executions are documents containing runtime execution state and history. We'll
start out with definitions.

---

#### Tasks

A task is a single atomic step in a larger workflow. All flows are defined as
a set of 0-N tasks. Individual tasks are defined in documents with the following
form:

```json
{
    "type": "task",
    "name": string,
    "plugin": [string],
    "error": [string],
    "timeout": [number=15000],
    "retry": [number=0],
    "flow": [string]
}
```

##### type

The required `type` field must always be "task" for a task specification. This
identifies the document as a task definition.

##### name

The required `name` field must be a string identifying the task. The value here
is used as a key in Flow definitions and, when combined with the optional `flow`
field value must create a unique composite key.

##### plugin

The optional `plugin` field lets you define the file name of the task's plugin.
This file will always be found in the project's `path.tds_task` directory and
defaults to task `name`.

##### error

The optional `error` field specifies a task to run if the current task fails.
Failure can occur due to timeout, retry exhaustion, or other situations. If you
want to perform multiple steps on error you can reference a task which points to
a flow. See the `flow` property.

##### timeout

The optional `timeout` field defines a millisecond count during which a job
running this task must complete the task or cause the job to time out. The
default is `15000` milliseconds (15 seconds).

##### retry

The optional `retry` field defines how many times this task can be retried if it
fails or times out for any reason. The default value is 0 meaning tasks do not
retry by default.

##### flow

The optional `flow` field lets you specify that this task definition is actually
a reference to a named flow, meaning the task is run by running the flow in
question as a job step. When this field is specified only the `type`, `name`
and `error` fields are used, the `plugin`, `retry`, and `timeout` fields are
ignored and the flow's task values are used.

---

#### Flows

Flows, or more accurately "workflows", define a set of tasks to be executed any
time a job specifying a particular flow name is invoked. A flow is defined as
follows:

```json
{
    "type": "flow",
    "name":  string,
    "owner": string,
    "tasks": array,
    "error": [string],
    "timeout": [number=60000],
    "retry": [number=0]
}
```

##### type

The required `type` field must always be "flow" for a flow specification.

##### name

The required `name` field must be a unique string identifying the flow. The
value here is used by Job requests to identify the workflow which should run.

##### owner

The required `owner` field defines the owner (or customer) responsible for the
workflow and its definition.

##### tasks

The required `tasks` field must contain an array of 0 to N task names to be run
in sequence. A task list of 0 tasks will always succeed but it won't do much :).

##### error

The optional `error` field specifies a task to run if the current flow fails.
Failure can occur due to timeout, retry exhaustion, or other situations. If you
want to perform multiple steps on error you can reference a task which points to
another flow. See the `flow` property of tasks for more information.

##### timeout

The optional `timeout` field defines a millisecond count during which a job
running the entire flow must complete the flow or cause the job to time out.
The default is `60000` milliseconds (1 minute). Note that for flows this figure
is not a hard cutoff but instead is treated as a cutoff for new task startup. In
other words an in-process task may exceed this limit and, if it's the final
task, cause the job to run successfully even though it may have taken slightly
longer. No new tasks will trigger beyond the timeout value however.

##### retry

The optional `retry` field defines how many times this flow can be retried if it
fails or times out for any reason. The default value is 0 meaning flows do not
retry by default. Unlike tasks, flows are not atomic so setting this value to a
non-0 setting can cause individual tasks for the flow to be run multiple times.
Use this with caution.


#### Jobs

Jobs represent individual invocations of workflows. A job is initially defined
as:

```json
{
    "type": "job",
    "name": string,
    "flow": string,
    "params": string
}
```

##### type

The required `type` field must always be "job" for a flow specification.

##### name

The required `name` field defines a unique job name. When a client requests the
taskrunner to perform work it does so by specifying a particular job name to
run.

##### flow

The required `flow` field must identify a specific flow to be executed.

##### params

The optional `params` field should contain JSON-formatted data which is parsed
then used by the various tasks in a workflow as needed. At the definition level
the `params` string represents default values.


### Views

#### Tasks

A view on the 'app' design document named 'tasks' for task name filtering:

```js
function(doc) {
    if (doc.type === 'task') {
        emit(doc.name, doc);
    }
}
```

#### Flows

A view on the 'app' design document named 'flows' for flow name filtering:

```js
function(doc) {
    if (doc.type === 'flow') {
        emit(doc.name, doc);
    }
}
```

---
### Execution

Taskrunner execution is initiated by storage of a Job document, one mirroring
the basic content of a Job definition:

```json
{
    "type": "job",
    "name": "some_job_name",
    "params": "{...}"
}
```

By triggering and tracking execution via document storage the taskrunner ensures
that job state is never lost due to process failures.

---

#### Jobs

During execution a Job's document is modified to contain a complete
representation of the current state of execution for a particular workflow
invocation.

The first job document modification performed relates to "job acceptance".

When the Taskrunner machinery is triggered by a new job document any Node.js
process can potentially respond so the first step is to assign a `pid` to the
job to take ownership of the job. The job `start` time is also updated so
timeout checks can begin.

Once the job has an owner the next step is to fill in any missing parameter data
from the associated job template `params` field and to fully expand the job's
`tasks` array. Once these tasks are complete the job `status` is set to ready.

Note that if the job owner fails to complete these initial tasks within the job
timeout the job can be reinitialized by another process.

Fields in an active job document include:

```json
{
    "type": "job",
    ...snipped...,

    "pid": string,
    "start": number,
    "end": number,
    "status": string,
    "tasks": array
}
```

##### pid

The `pid` field of a job instance contains the Node.js `process.pid` of the
process which first accepts the job and initializes it. Job initialization
results in a fully populated `tasks` array, a `ready` status, and a `start`
time. The `pid` value serves as a 'lock' on the job during initialization so the
job can only be initialized by one thread.

##### start

The `start` field contains the JavaScript `Date.now()` value captured at the
moment the new job is initialized. This value is used as part of computations
for total elapsed time and to help manage timeout processing.

##### end

The `end` field contains the JavaScript `Date.now()` value captured at the
moment the job is completed (regardless of status).

##### status

The `status` field contains the current job status. This will be a value from:

```js
ready
active
failure
timeout
success
```

Jobs start out without a status field and have this value set to `ready` by the
process that initializes the job. While a job has unprocessed tasks and has not
yet failed or timed out the status will be `active`. When the job is complete
the status will be set to either `failure`, `timeout`, or `success`.

##### tasks

The `tasks` field of a job is an array containing _cloned task specifications_.
When a job is initiated its `tasks` array is expanded to contain a full list of
the tasks (including those defined by nested flows) which must be run to
complete the job.

The objects in the job's task list are individually updated by their associated
plugins so the `tasks` array provides complete details on each step in the job.
See the execution-phase discussion of Tasks for more information.

---

#### Tasks

Job-instance tasks are _cloned task definitions_ which are placed in a Job's
task array for use in tracking individual task execution for that job instance.

Much like Jobs, Task instances in a job list can have an owner (`pid`), a
status, start/end time, and result. Additional fields are possible and are
considered task-specific.

```json
{
    "type": "task",
    ...snipped...,

    "pid": number,
    "status": string,
    "start": number,
    "end": number,
    "result": string
}
```

##### pid

The `pid` field contains the Node.js `process.pid` value of the Node.js process
that has accepted the particular task. As long as a task has a `pid` set and is
`active` no other task or process can interact with the job.

##### status

The `status` field for a task defines the status of the individual task. This
value can take on any value Job status value.

##### start

The `start` field contains the JavaScript `Date.now()` value captured at task
start.

##### end

The `end` field contains the JavaScript `Date.now()` value captured at task end.

##### result

The `result` field in a task contains any response data from the task plugin
which processed the task.


