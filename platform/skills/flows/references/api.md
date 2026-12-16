# Flows API through the hub tools

`params` and `data` are JSON text. `api_details` is the authority on a body.

## Flows

| Call | Tool arguments |
|---|---|
| List | `api_read {"resource":"flows"}`; filter on `name`, `ownerUserId`, as `"params":{"filter":"name == \"…\""}` |
| Get | `api_read {"resource":"flows","id":"…"}` |
| Create | `api_write {"resource":"flows","data":{name, instructions, goal}}` |
| Change | `api_write {"resource":"flows","id":"…","data":{…}}` |
| Delete | `api_delete {"resource":"flows","id":"…","data":{flowName}}` |

Creating, changing and deleting are not available in a Flow run session.

## Flow runs

| Call | Tool arguments |
|---|---|
| List | `api_read {"resource":"flow-runs","params":{"view":"needs_me"}}`; `view` is `needs_me`, `mine` or `all`; filter on `flowId`, `recordId`, `recordLabel`, `ownerUserId` as `"params":{"filter":"recordLabel == \"Example GmbH\""}` |
| Get | `api_read {"resource":"flow-runs","id":"…"}` |
| Start (chat only) | `api_write {"resource":"flow-runs","data":{…}}` |
| Destination | `api_write {"resource":"flow-runs","id":"…","data":{destination}}` |
| Delete (chat only) | `api_delete {"resource":"flow-runs","id":"…","data":{flowName, recordLabel}}`; completed or cancelled only |

Everything else is `api_write {"resource":"flow-runs","id":"…","method":"…","data":{…}}`:

| `method` | Route | `data` |
|---|---|---|
| `journal` | `POST /flow-runs/{id}/journal` | `{text}` |
| `completeStep` | `POST /flow-runs/{id}/complete-step` | `{stepId, result?, asAssignee?}` (`asAssignee: true` only in a colleague's own chat, for their own step: no card) |
| `wait` | `POST /flow-runs/{id}/wait` | `{for, until, note}` |
| `finishWait` | `POST /flow-runs/{id}/wait/done` | `{result?}`; never completes a step, refused while `wait.forStep` |
| `editPlan` | `PUT /flow-runs/{id}/plan` | `{planRevision, steps}` |
| `addResult` | `POST /flow-runs/{id}/results` | `{kind, title, action, system?, url?, text?}`; own step session only |
| `outcome` | `POST /flow-runs/{id}/outcome` | `{result: "met" \| "not_met", reasoning, summary?}` |
| `pause`, `resume`, `cancel` | `POST /flow-runs/{id}/pause` … | names only |

`status` is never written: pausing, resuming and cancelling are these methods.

The person approving a change sees only what the call says, so **every** change
to a run also names it: add `flowName` and `recordLabel` (its `subject.label`),
and, for `completeStep`, `wait` and `finishWait`, `stepTitle` (the current
step's). Copy them from the run as you read it; a wrong one is refused.

Where `api_details` asks for the step id differently (a path parameter), follow it.

### Bodies

Start:

```json
{
  "flowId": "…",
  "flowName": "…",
  "subject": { "recordId": "…", "label": "Example GmbH", "sourceType": "table", "sourceId": "…" },
  "plan": [
    { "title": "Collect the record's figures", "assignee": { "type": "agent" } },
    { "title": "Hold the meeting", "assignee": { "type": "person", "userId": "…" }, "dueIn": { "days": 10 } },
    { "title": "Sign the order", "assignee": { "type": "external", "label": "Their buyer" }, "dueIn": { "hours": 36 } }
  ],
  "destination": "slack"
}
```

`plan` has 1 to 30 steps; `title` up to 200 characters, `instructions` up to
2000. `dueIn` is one unit, `minutes`, `hours` or `days`, from 1 minute to 90 days
(default 2 days). `destination` is `slack`, `teams` or
`app`; leave it out for the default. `flowName` is the flow's name as RevOS has
it, shown on the approval card; a wrong one is refused. A `userId` here, in a
wait and in a plan edit may be `"me"`.

Wait (`until` is a future time with an offset):

```json
{ "for": { "type": "time" }, "until": "2026-03-12T09:00:00Z", "note": "Their reply with a meeting date" }
```

Edit plan:

```json
{
  "planRevision": 2,
  "steps": [
    { "id": "s3", "title": "The current step, kept first", "assignee": { "type": "agent" } },
    { "title": "A new step", "assignee": { "type": "agent" } }
  ]
}
```

`planRevision` is the run's as you read it. `steps` replaces every step not done
or skipped, the current one included, in order. A step keeps its `id`; a new one
has none, and RevOS refuses an id the plan doesn't have; `"skip": true` marks one skipped. Per step send only `id`, `title`,
`instructions`, `assignee`, `dueIn` and `skip`. `title` and `assignee` are
required on every step, kept ones too; `instructions` or `dueIn` left out of a
kept step is removed from it. A changed `dueIn` on the step awaited counts from
now. Done and skipped steps are
kept by RevOS: don't send them.

Limits: `result` 2000, `note` 500, journal `text` and `reasoning` 4000, `summary` 400; a result's `title` 200, `url` 2048, `text` 4000, 100 results a run.

### Reading a run

`status` is `active`, `waiting` (for a person), `sleeping` (until a time),
`paused`, `completed` or `cancelled`. In an active run the current step reads
`in_progress` or `waiting`; otherwise, and for later ones, `pending`. Journal entries name the step they are about
(`stepId`). An `external` assignee is a name only: no user, no task, no message
from RevOS.

## Changing and deleting a flow

`api_write {"resource":"flows","id":"…","data":{…}}` and
`api_delete {"resource":"flows","id":"…","data":{…}}`: put `flowName`, the
flow's current name as you read it, in `data`. It is what the person reads on
the card; a wrong one is refused.

## Refusals

| Code | Meaning | Then |
|---|---|---|
| `flow_run_exists` | the record has a live run of this flow | read that one |
| `step_not_current` | the plan moved | read again |
| `flow_run_changed` | someone changed it meanwhile | read again, then decide |
| `plan_changed` | the plan was edited since your `planRevision` | read again, redo the edit on it |
| `flow_run_closed` | completed or cancelled | stop |
| `flow_run_live` | deleting one not completed or cancelled | say it has to be cancelled first |
| `not_waiting` | there is no wait to finish, or every step is done | read again; with every step done, leave it to the evaluation session (or add a step) |
| `wait_is_step` | the wait is the step itself | if the step is done, `completeStep`; if not, leave the wait |
| `session_closed` | this session is over | stop, and say so |
| `invalid_plan`, `invalid_wait` | the body is wrong | fix it from the message |
| `flow_name_mismatch` | `flowName` isn't that flow's current name | read the flow again |
| `shown_mismatch` | `flowName`, `recordLabel` or `stepTitle` isn't the run's | read the run again |
| `not_allowed` | only the owner or an Admin (an awaited person: journal and finish their part) | say who can |
