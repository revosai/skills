---
name: actions
description: >
  Inspect, run, and debug RevOS actions — the operations an integration
  performs per table row (sync a company to NetSuite, enrich a contact, push
  a deal to HubSpot) — and their runs, through the RevOS MCP server. Use this
  whenever something failed, did not sync, or came out wrong ("why didn't
  this deal reach NetSuite?", "the sync is red", "how many deals have a
  sync error?", "what does this error mean?"), when the user wants to see
  which actions exist or what an action column did, wants an action run or
  re-run for some or all rows, or wants one record synced right now from an
  id or a link ("sync this deal", "push this company now") — even if they never say the word "action".
  Read it before the first api_read or api_write on the `action-runs`
  resource. Syncing a source system into RevOS ("sync HubSpot", "is our
  data up to date?") is the `connections` skill.
---

# Actions

Three things share the name, and telling them apart is most of the work:

- An **action** is one operation of an integration against one object:
  "NetSuite upsert customer", "Enrich name". The catalogue is the `actions`
  resource; each has an `id` and an `integrationName`.
- An **action column** is an action wired into a table: which action, its
  `params`, and the `input` mapping that says which of the row's columns
  feed it. It lives in the table's `objectsColumns` (the tables skill covers
  adding and changing one).
- An **action run** is one execution of one action column against one row.
  A run is stored once an attempt finishes, so its status is always
  `COMPLETED` or `FAILED` (the API's enum lists `ACTIVE`, `DELAYED`,
  `WAITING` too, but nothing saves a run with them: a run in flight is not
  in the list yet). Runs are kept for 14 days; a daily job removes older ones.

You reach them through the RevOS MCP server's generic tools:

| Call | What it does |
|---|---|
| `api_read { "resource": "actions", "params": { "fields": "id,name,integrationName" } }` | the catalogue; add `"onlyUsed": "true"` for the ones a table uses |
| `api_read { "resource": "actions", "id": "<action id>" }` | one action: `name`, `description`, `integrationName` |
| `api_read { "resource": "action-runs", "params": { … } }` | list runs: `filter`, `orderBy`, `fields`, `pageSize` |
| `api_read { "resource": "action-runs", "id": "<run id>" }` | one run, with its `input` and `result` |
| `api_read { "resource": "action-runs", "params": { …, "latestPerObject": true } }` | the latest run of each record: open errors and their count — see [How many records are failing](#how-many-records-are-failing) |
| `api_write { "resource": "action-runs", "data": { "tableId": "…", "columnId": "…" } }` | run an action column — see [references/run.md](references/run.md) first |

The calls in this skill are complete as written: go straight to them.
`api_search` and `api_details` are for when one of them is refused, or you
need a filter or field this skill doesn't name.

## Something failed: start from the run

Most questions here are "why did this fail". Work in levels and **stop at
the first one that answers the question**: a failure whose cause is already
named in the run's own result doesn't need the table's schema, and pulling
it anyway costs the user a slower answer buried in detail they didn't ask
for.

**Find the run.** The user may hand you a run id straight from the
action-run drawer in the UI. More often they name a record — "deal
31415926535", a company, a contact. That id is the row's `objectId`: a row
usually carries the id its record has in the source system. It is not
unique: the same record can be a row in several tables, and a row has an
action column per action (a sync to NetSuite next to a write-back to
HubSpot), each with its own runs. So list the record's newest runs first,
without their payloads (one run's `input` and `result` can be thousands of
tokens):

```json
api_read { "resource": "action-runs",
           "params": { "filter": "objectId == \"<record id>\"",
                       "orderBy": "createdAt desc", "pageSize": 5,
                       "fields": "id,actionId,columnId,modelId,objectName,status,createdAt" } }
```

Add `&& modelId == "<table id>"` to the filter when you know the table.
Then take the newest run of the action column the question is about
(`modelId`, `columnId`) and read that run by id. If it is `COMPLETED`, the
record is not failing any more: say so. If the runs span several tables or
action columns and the request doesn't say which one ("to NetSuite"), name
them and ask.

With neither a run id nor a record, list the failures without the
payloads:

```json
api_read { "resource": "action-runs",
           "params": { "filter": "status == \"FAILED\" && modelId == \"<table id>\"",
                       "orderBy": "createdAt desc", "pageSize": 10,
                       "fields": "id,actionId,columnId,modelId,objectId,objectName,status,attemptsMade,createdAt" } }
```

`modelId` is the table's id. Narrow with `columnId` or `objectId` when you
know them. This lists failed _runs_, not failing records: a record that
failed on every retry shows up once per retry, and one a later run fixed is
still in it. For "which records are failing" or "how many", use
[below](#how-many-records-are-failing).

Before you explain one of these failures or advise a fix, check that the
record is still failing: a later `COMPLETED` run in the same column means it
was fixed, so say it was fixed and when, and don't recommend a fix or a
re-run. For "which records failed most recently", list records rather than
runs: the [latest-run call below](#how-many-records-are-failing) with
`"orderBy": "createdAt desc"` gives the records whose latest run failed,
newest first.

**Read the run** by id. One call, and it carries the spine as well as both
payloads: `actionId`, `columnId`, `modelId`, `objectId`, `objectName`,
`status`, `attemptsMade`, `input` and `result`.

**Load the organization's skill for the action** — described
[below](#what-the-organization-wrote-about-its-errors) — right after reading
the run, however clear the error already looks. If none covers it, carry on
from the run.

**Where the error lives.** There is no separate error column. `result`
holds the whole run result, a union discriminated by `metadata.success`. On
a failure it carries:

- `metadata.error.message` — the message to trust and to quote. When it is
  a bare HTTP status line ("Request failed with status code 400"), the
  vendor's own message is in `error.details.response.data`; quote that;
- `metadata.error.aiMessage` — an AI rewording generated automatically when
  the failure was saved (paid plans, under a daily cap). The table cell
  shows it, as `❌ <aiMessage>`, so error text the user copied from a cell is
  usually this rewording, not the system's message. Never present it as the
  system's own error;
- `error` — a normalized object with `message`, `code`, `details`,
  `isUnrecoverable` and `retryAfter`.

`error.isUnrecoverable: true` means the framework stopped retrying: any HTTP
4xx other than 429, input that failed validation, or an action that said so.
Re-running unchanged fails the same way; it can work once the cause is
fixed.

A large share of failures are fully explained right here — credentials the
target system rejected, a permission, a validation message that already
names the field and the reason. When `result`, read together with the
organization's skill for the action, says something the user can act on,
**that is the answer**: quote it, say what to do, stop.

**When the id doesn't resolve.** `api_read` by id answers `data: null`
rather than a 404. (The id may also be the run's `jobId`, which the cell's
`metadata.jobId` carries — both resolve.) A table cell goes on showing a failure
long after the run behind it was removed, so an id can name a run older
than the 14-day window. Say so and stop — no page of `action-runs` can
contain it. If the user quoted the error text, that text is still worth
reading back to them. Then offer what does work: re-run the action and
diagnose the fresh failure.

**When the run alone doesn't answer** — the error is about a value that was
missing, empty or malformed, or the user asks where a value should have
come from — go on to [references/debug.md](references/debug.md): the
mapping, the lineage, and how to say where the fault is.

## How many records are failing

"How many deals have a sync error?" asks for the state now, not for what
failed along the way. An **open sync error** is a record whose _latest_ run
of an action column failed; a later `COMPLETED` run closes it. Count
records (`objectId`), never failed runs: a record fails again on every
retry (100 failed runs on one page were 4 deals, one of which had succeeded
since), so counting runs overstates the problem and names fixed records.

```json
api_read { "resource": "action-runs",
           "params": { "filter": "modelId == \"<table id>\" && columnId == \"<column id>\" && status == \"FAILED\"",
                       "latestPerObject": true, "pageSize": 1, "fields": "objectId" } }
```

- The number is `metadata.total`, the count of records. It does not depend
  on `pageSize`, and `data.length` is not it.
- `filter` must hold `modelId == "<table id>"` as a top-level `&&` term, or
  the API answers 400. There is no `actionId` here: use `columnId`, the
  column's current id (a run keeps the `columnId` it ran with, so a column
  that was replaced splits its history in two). Drop the `columnId` term to
  cover every action column of the table; a record that failed in two
  columns then counts twice.
- To list the records, raise `pageSize` (at most 100) and follow
  `metadata.nextPageToken` as `params.pageToken`. Keep `fields` narrow
  (`objectId,objectName`), and read `result` only for the records you
  explain (it is large).
- With `latestPerObject`, `createdAt >= X` means "latest run is since X"; it
  does not rewind to the state at X. Without it the same call returns runs,
  not records: don't count that way.

Say what the number is: "N records whose latest run failed". When you show
or read only part of a list (one page, or a list you cut), say how many you
read and that the total is `metadata.total`; for runs listed without
`latestPerObject`, that there may be more. Never present a page as the total.

Runs are kept 14 days, so a record whose last run failed longer ago and has
not run since is not in the list, and nothing here can tell you about it.
A question about history ("root causes over the last 30 days") can only be
answered for the last 14: say so rather than present the window as the
whole story.

## What the organization wrote about its errors

Organizations write down what their actions' errors mean and how they are
fixed: what a particular NetSuite error really means for them, who fixes
what, how a link to their CRM is built. They keep it in their own skills,
which you have next to this one under their own names. The one for a run is
the skill whose description covers the run's action or its integration;
load it once for each failed run you diagnose.

It often maps the error message straight to its cause and fix, and says who
fixes it. It is also where a convention that makes your obvious
recommendation wrong lives: when it gives wording, a link format, or an
owner for the fix, use theirs. If no skill covers the action, the
organization wrote nothing for it: carry on from the run.

## Running an action

Running acts on connected systems — it creates and updates records in the
customer's CRM or ERP — so only do it when the user asks, and read
[references/run.md](references/run.md) before the first `api_write` on
`action-runs`.

## Syncing

"Sync" means two things: **ingestion**, a connection pulling a source
system into RevOS ("sync HubSpot"), and **activation**, an action pushing a
row out ("sync this deal to NetSuite"). Ingestion is the `connections`
skill. For one record synced now from an id or a link, check the record in
its cube first. Ingest its source only if RevOS doesn't have it or the user
just changed it there, then run the action for that one row. Read
[references/sync-now.md](references/sync-now.md) for that.

## Adding or changing an action column

That is a change to the table, not to the action: the tables skill, its
column reference. The catalogue here tells you which `actionId` to use and,
through the action's `description`, what input it expects.

## Reporting back

Lead with the cause in the user's terms, then what to do about it and who
does it. Quote `metadata.error.message` verbatim when the fix involves a
third party — a paraphrased vendor error is worse than useless when the
user takes it to that vendor's support. Name the row by `objectName`, not
by id. Don't dump `input` or `result`.

A failure a later run has already cleared gets no offer: say it is resolved.
Otherwise end with a question offering what you can do about it, even when they
only asked why or said to run nothing (offering runs nothing):

- the cause can be cleared by running or syncing something (a related record
  not pushed yet, a value since fixed, a passing error): offer that run, or
  to wait and check;
- someone has to change data first: offer to sync, run again and check once
  they have;
- only another system's administrators can change it: offer to write them
  the message, with the ids and the error, not to run it again now.

A required value reported missing may be a related record not pushed yet:
check the input and mapping ([references/debug.md](references/debug.md))
before you say which of these it is.
