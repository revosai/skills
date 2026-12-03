---
name: segments
description: >
  Create, edit, and troubleshoot RevOS segments — saved audiences defined over
  the org's semantic model — through the RevOS MCP server, and attach them to a
  table so its rows are scoped. Use this whenever the user wants to save,
  define, or change an audience or list ("companies with an active
  subscription", "deals over 50k in the EMEA pipeline", "users who ordered
  twice"), add or change a condition on an existing segment, show only some
  rows in a table ("only the stalled deals", "filter this table to…"), or asks
  why a segment is FAILED, empty, or showing the wrong rows — even if they
  never say the word "segment". Read it before the first api_write on the
  `segments` or `table-views` resource.
---

# Segments

A segment is a saved audience: one row per record of a **root cube**, kept
when it matches a **filter**. It's defined over the semantic model (cubes),
not over a table — tables only borrow a segment to scope their rows.

You reach it through the RevOS MCP server's generic tools on the `segments`
resource: `api_read` lists and gets, `api_write` creates (no `id`) and updates
(with `id`). `api_details({ resource: "segments", operation: "create" })` is
the authority on the body shape; this skill covers what that schema can't
tell you.

The thing to keep in mind throughout: **the server barely validates a
segment when you save it.** Member names, join paths, and whether a condition
makes sense for the root are only checked by the RevOS UI's segment editor —
and once a segment is attached to a table's default view, its conditions
are compiled into that table's view, so a bad member there can break the
org's model, not just the segment.
Over the API a broken segment saves with a 200 and then fails, or worse,
quietly matches the wrong records when it's evaluated. So the checks below
are yours to do before writing — and reading the segment back after writing
is how you find out what was actually saved.

## Calling the tools

The argument shapes matter more than usual here, because a key in the wrong
place is often **ignored rather than rejected** — a write with its body under
the wrong key can return success, bump the segment's version, and change
nothing.

```json
// List / get / named reads — `params` for query-string filters, `body` for a named read that takes one
api_read  { "resource": "segments", "params": { "filter": "name == \"Enterprise accounts\"" } }
api_read  { "resource": "segments", "id": "<segment id>" }
api_read  { "resource": "cubes", "method": "meta", "params": { "filter": "name == \"crm_deals\"", "fields": "name,title,meta,joins,measures.name,measures.type,measures.description,dimensions.name,dimensions.type,dimensions.description,dimensions.primaryKey,dimensions.granularities,segments.name,segments.description" } }
api_read  { "resource": "cubes", "method": "query",
            "body": { "query": { "dimensions": ["crm_deals.stage"], "limit": 20 } } }

// Create (no id) / update (with id) — the record always goes under `data`
api_write { "resource": "segments", "data": { "name": "…", "type": "DYNAMIC", "cubes": [ … ], "filter": { … } } }
api_write { "resource": "segments", "id": "<segment id>", "data": { "filter": { … } } }
```

`method` (not `operation`) selects a named read like `meta` or `query`; a
cubes query goes under `body.query`, never `params`.

## Creating a segment

### 1. Pick the root cube — it decides what one "member" is

"Companies that have a won deal" has companies as members; "won deals" has
deals as members. Same data, different audience. Choose the cube whose rows
are the things the user wants to end up with, and confirm with the user when
it's genuinely ambiguous. Don't change the root after creation — the API
won't stop you, but everything built on the segment assumes it; make a new
segment instead.

Read the catalogue first, then the root's members:

```json
{ "resource": "cubes", "method": "meta", "params": { "fields": "name,title,description", "pageSize": 100 } }
{ "resource": "cubes", "method": "meta", "params": { "filter": "name == \"crm_companies\"", "fields": "name,title,meta,joins,measures.name,measures.type,measures.description,dimensions.name,dimensions.type,dimensions.description,dimensions.primaryKey,dimensions.granularities,segments.name,segments.description" } }
```

That read gives you the members (always written
`<cube>.<member>`), each dimension's `type`, which dimension has
`primaryKey: true`, `meta.nameDimension` when the cube declares one, and the
cube's `joins`. Never guess a member name — they're per-organization.

Prefer business-named cubes over generated plumbing — helper cubes with a
sparse or missing description and a mechanical-looking name — unless the
user is clearly asking about one of those. One generated cube is the right
place for its own kind of condition: a scored table's `[Scores] …` cube for
anything about a score (see *Segment on a table's scores*).

### 2. Build `cubes` — the root first, then one entry per other cube you filter on

```json
"cubes": [
  { "joinPath": "crm_companies", "primaryKeyDimension": "id", "nameDimension": "name" },
  { "joinPath": "crm_companies.crm_deals" }
]
```

- `cubes[0]` is the root. Its `joinPath` is just the cube name. Set
  `primaryKeyDimension` to the root's primary-key dimension (the member
  name without the cube prefix) and `nameDimension` to `meta.nameDimension`
  when the cube declares one, otherwise to a dimension literally called
  `name` if the cube has it — table creation from a segment uses both to
  build its `id` and `name` columns. If the root has no
  primary-key dimension, say so: the segment will evaluate on `id`, which
  may not exist.
- Every other cube a condition references gets an entry whose `joinPath` is
  the **dotted path from the root** to it, following `joins`:
  `"root.middle.target"`. Check each hop against a cube's `joins` — and
  remember a cube only lists joins *it* declares, so if `A` doesn't list `B`,
  look at `B`'s joins too before concluding there's no path.
- When there are two genuinely different routes to the same cube, the path
  you pick changes the answer. Don't silently choose — ask which relationship
  the user means.

### 3. Write the filter — and watch for fan-out

`filter` is RevOS's own condition format (not a Cube.js query):

```json
"filter": {
  "combinationMode": "AND",
  "items": [
    { "member": "crm_companies.industry", "type": "EQUAL", "value": "Software" },
    { "filterType": "Group", "combinationMode": "OR", "items": [
        { "member": "crm_companies.country", "type": "EQUAL", "value": "DE" },
        { "member": "crm_companies.country", "type": "EQUAL", "value": "AT" } ] }
  ]
}
```

The operator vocabulary, which operators fit which member types, date values,
and the validation rules the JSON schema doesn't show are in
[references/filter-syntax.md](references/filter-syntax.md) — read it before
writing any condition beyond a simple `EQUAL`. Two rules come up constantly:
there is **no multi-value "in"** (`value` is one string or number, so "DE or
AT" is an OR group as above), and `IS`/`IS_NOT` only take `TODAY`,
`IN_THE_FUTURE`, or `IN_THE_PAST`.

**Check the stored values before any `EQUAL` / `NOT_EQUAL` on a string.**
Matching is exact and case-sensitive, and the user's words ("active",
"enterprise", "won") are often not how the source stores them (`ACTIVE`,
`Enterprise`, `closedwon`). A wrong value doesn't error — the segment just
comes out empty. One cheap query shows what's really there:

```json
api_read { "resource": "cubes", "method": "query",
           "body": { "query": { "dimensions": ["billing_subscriptions.status"], "limit": 20 } } }
```

Use the stored spelling, and if nothing matches the user's term, ask rather
than guess.

**Fan-out — the trap that saves fine and answers wrong.** If the root has
*many* of another cube, a **dimension** condition on that cube doesn't mean
"members that have at least one such row" in any reliable way — it fans the
root out across the child rows and the UI refuses to save it for exactly this
reason. The API won't stop you. The join may be declared on either side,
so read both cubes' `joins` (Cube accepts snake_case and camelCase):

| join found | root has… |
|---|---|
| root → other: `many_to_one`/`belongsTo` or `one_to_one`/`hasOne` | one |
| other → root: `one_to_many`/`hasMany` or `one_to_one`/`hasOne` | one |
| root → other: `one_to_many`/`hasMany` | **many** |
| other → root: `many_to_one`/`belongsTo` (e.g. `crm_deals → crm_companies`) | **many** |

Rephrase the condition as a **measure** on the child cube instead, which
aggregates per root row:

- "Companies with at least 3 deals" →
  `{ "member": "crm_deals.count", "type": "GREATER_THAN_OR_EQUAL", "value": 3 }`
- "Companies with any deal" → `crm_deals.count` `GREATER_THAN` `0`.

If the child cube has no measure that expresses the condition (e.g. "has a
deal in stage *won*" and there's no count-of-won-deals measure), don't write
the fanning dimension condition anyway. Tell the user plainly that the
semantic model doesn't support that condition from this root yet, and offer
what it does support — a segment rooted on the child cube instead (won
deals), or adding a measure to the cube.

Conditions on a cube the root has **one** of are fine as dimension
conditions.

### 4. Choose `type` — DYNAMIC unless the user insists

- **DYNAMIC** (use this by default): re-evaluated automatically by RevOS
  every 6 hours, so it follows the data.
- **STATIC** freezes the membership at evaluation time, and keeps it until
  its conditions change or someone presses *Evaluate* in the RevOS UI. While
  it isn't `READY`, a table scoped to it shows **all** rows, unfiltered. Only
  create one when the user explicitly asks for a frozen snapshot.

Either way RevOS evaluates a segment on its own as soon as it is created,
or its `filter` or `cubes` change: it shows `status: "PENDING"`, then
`EVALUATING`, then `READY` with its `objectCount` — usually within seconds,
longer on a big table. Nothing in these tools has to trigger it.

`type` can't be changed after creation.

### 5. Name it, write it, report back

`name` is required (1–255 chars); add a one-line `description` of the
audience in plain words. Before writing, check for a namesake —
`api_read({ resource: "segments", params: { filter: "name == \"…\"" } })`.
If one exists, ask whether they mean that segment before making a second.

Then `api_write({ resource: "segments", data: { name, description, type, cubes, filter } })`.

**Read it back** with `api_read` by the returned `id` and compare its
`cubes` and `filter` to what you sent. They should match; if they don't, the
write didn't land the way you intended — fix the call rather than reporting
success.

Then tell the user, in a sentence or two: the root (what one member is), the
conditions in plain language, the type, and that it's being evaluated —
`api_read` it again after a few seconds to report its `objectCount` once
it's `READY`. If you made a judgment call (a measure instead of a fanning
dimension, a particular join path), say which and why.

## Editing a segment

`api_write` with the segment's `id` and only the fields that change. The
catch: **each field you send replaces the stored one whole.** `filter` and
`cubes` are single fields — send a filter with one new condition and every
condition you left out is gone.

1. `api_read({ resource: "segments", id })` fresh, right before writing.
2. **Look up how any new value is stored** before you add it. The user's
   word for it ("startup plan", "churned", "EMEA") came from conversation,
   not from the data, and the existing conditions only prove how *their*
   values are spelled. Query the dimension the new condition is on:

   ```json
   api_read { "resource": "cubes", "method": "query",
              "body": { "query": { "dimensions": ["crm_companies.plan"], "limit": 20 } } }
   ```

   Use the stored spelling. If no stored value matches what the user said,
   ask instead of writing a condition that matches nothing.
3. Start from the current `filter` (and `cubes`) and change only what the
   user asked for.
4. If the new condition references a cube that isn't in `cubes` yet, add its
   `joinPath` entry and send the whole `cubes` array too. If you removed the
   last condition on some cube, drop that entry.
5. Don't send `type` — it isn't updatable — and don't change the root
   (`cubes[0]`): the API accepts it, but every table and card built on the
   segment assumes the old one. For a different root, create a new segment.
6. After the write, `api_read` the segment again and check the `filter` is
   the one you meant to save — a bumped `version` alone doesn't prove the
   change landed.

Every update bumps the segment's `version` (the UI can restore older
versions — worth mentioning if the user is nervous about an edit). A segment
goes back to `PENDING` when its filter or cubes change (a rename or a new
description doesn't count) and is evaluated again on its own. For a STATIC
one that rebuilds its frozen membership from today's data, and every table
scoped by it shows **all** rows until it's `READY` again — say so before such
an edit. If the segment scopes a
table's default view, check that `meta` still compiles after the edit.

## Segment on a table's scores

"Companies whose score fell below 30", "deals where the Engagement group is
low": a scored table's latest scores are their own cube,
`model_stream_<table id, - → _>___scores`, titled `[Scores] <table name>`,
one row per record scored today or yesterday (UTC). It exists only while
the table has scoring features. Its members:

| Member | Type | What |
|---|---|---|
| `points`, `total_points` | number | the record's points, out of the most it could get |
| `score` | string | its band: `low`, `medium` or `high` |
| `scored_at` | time | when it was scored |
| `group_<group id, - → _>_points`, `…_total_points`, `…_score` | | the same for one group of features |
| `feature_<feature id, - → _>_points`, `…_score` | | the same for one feature |

Group and feature members are named after the **id**, so a rename doesn't
break the segment; the name is in the member's `title` ("Revenue group:
score", "MRR: points"). Find the one the user means by its title in `meta`
filtered to the cube — never build a member name yourself. A group with no
features has no members, and deleting a feature or a group deletes its
members: a segment that names one then fails, and if it scopes a table's
view, the org's model stops compiling.

- **Root**: the one cube the scores cube joins (its `joins` in `meta`; its
  description names it too). That is the table's first stream, or its own
  cube `model_stream_…___local` for a table that stores its own `id`
  column. Not the scores cube: a record with no recent score isn't in it.
- **`cubes`**: the root, then `{ "joinPath": "<root>.model_stream_…___scores" }`.
- **Thresholds are in points**, and `total_points` is the scale. Query the
  distribution (`points` and `total_points`, or a count by `score`) before
  picking a number the user gave as a percentage, and say what it means in
  points.
- "Low score" without a number usually means `score` `EQUAL` `low`.

Scores are recomputed twice a day (03:00 and 15:00 UTC) and when someone
presses *Refresh* on the table in the app; the tools can't trigger it, and
editing a feature over the API doesn't either, so a new feature's members
stay empty until then. A DYNAMIC segment picks up new scores at its next
6-hourly evaluation. To have something happen when a record's score falls —
a routine on `segment.members.entered` — make it DYNAMIC: a segment a
routine watches is evaluated again a couple of minutes after each
recompute, and its first evaluation is a baseline, so records already
below the line don't fire.

## Scoping a table's rows with a segment

Tables don't carry filters; their **view** does. To make a table show only a
segment's members, point the table's default view at the segment:

1. `api_read({ resource: "table-views", method: "list", id: "<TABLE id>" })` —
   the list hangs off the table, so it's the table's id here. Take the entry
   with `isDefault: true`.
2. `api_write({ resource: "table-views", id: "<that VIEW's id>", data: { "segmentId": "<segment id>" } })`.

An attached segment overrides the view's own ad-hoc filter (which is kept,
and comes back on detach) — send `"filter": {}` with `segmentId` when the
view has one. `"segmentId": null` detaches it. Use a segment whose root cube
is the cube the table's rows come from (its main stream) — that's how the UI
pairs them, and the server doesn't check it. If the segment is STATIC and
not `READY`, warn that the table shows every row until its evaluation, which
runs on its own, has finished.
Then check that `meta` still compiles: the segment's conditions and joins
are now part of the table's view.

## Troubleshooting a segment

`api_read` the segment and look at `status`:

- `PENDING` — saved, its evaluation queued. Normal for a few seconds after a
  create or a change of conditions; it runs on its own. Still `PENDING` long
  after (an hour, say) means the evaluation never started — the next
  scheduled run (every 6 hours) picks it up, or the user can press
  *Evaluate* in the UI.
- `EVALUATING` — in progress, or retrying after a failed attempt; check back.
- `FAILED` — `evaluationError` has the reason, usually Cube's. The common
  causes, in order of likelihood: a member that doesn't exist (re-read the
  cubes' `meta` and correct the name), or a condition value of the wrong
  kind for its member. `FAILED` is set only once every retry has failed. Fix
  the segment with an edit as above; the edit queues a new evaluation.
- `READY` but the wrong members or count — the usual suspects are a fanning
  dimension condition (see step 3), a root cube that doesn't match what the
  user meant by "member", or a join path that took the other route — or
  one that isn't a real join at all: evaluation then silently drops the
  segment's join paths and counts along Cube's own route, rather than
  failing.

## Deleting

`api_delete({ resource: "segments", id })` removes a segment for good, and
for a STATIC one its snapshot of members too. There is no undo. Before the
call:

1. Read the segment and name it back: its type, root cube, conditions, and
   member count.
2. **A STATIC segment's cube.** Check this before anything else: it's what
   can make the delete impossible. A STATIC segment compiles into a cube,
   `segment_<id, - → _>`. Look for that name in:
   - the tables' `streams`, ids and `joinPath`s
     (`fields: "id,name,streams"`): a table started from the segment is
     rooted on its cube;
   - the other segments' `cubes` and `filter` (full records);
   - the stored cubes' `joins` (`api_read` on `cubes`,
     `fields: "name,definition"`).

   With the segment gone, any of these stops compiling, and the org's whole
   model goes down with it. Stop and report what you found, and don't
   change anything else for this delete yet.
3. **Views.** The delete is refused (`409`) while any table view has the
   segment attached. `usageCount` is the number of them — it's only on a
   `list`, not a get: `params: { filter: "name == \"<name>\"", fields: "id,name,usageCount" }`. At
   0, skip ahead. Otherwise find them: list the tables, then each table's
   views (`table-views`, `method: "list"`, the TABLE's id,
   `filter: "segmentId == \"<segment id>\""`), until you've found
   `usageCount` of them. Tell the user which tables it scopes. Detaching
   (`segmentId: null`) makes those tables show every row, so detach only
   with their yes.
4. **Dashboard cards.** Not counted in `usageCount` and not a reason for a
   `409`: a card keeps its `segmentId` after the segment is gone, and the
   dashboard shows it as unavailable. Find them with
   `api_read { "resource": "dashboard-cards", "params": { "filter": "segmentId == \"<segment id>\"" } }`
   and tell the user which dashboards lose which cards.
5. Ask for an explicit yes for **this** segment. Approval to delete one
   doesn't cover another.
6. `api_delete`, then check that `meta` still compiles and the segment is
   gone from the list. If `meta` fails, there's nothing to restore: read
   the error, find what still names the segment's cube (the places in step
   2), and tell the user what has to change.

A segment you created yourself in a failed attempt is no exception: say
so, and ask before deleting it.

A `403` on any write — create, update, delete, or attaching to a view — means
the user's role can't change segments; it needs Member. Not reachable
through these tools: re-evaluating a segment whose conditions didn't change,
duplicating, and restoring an older version — send the user to the RevOS UI.
