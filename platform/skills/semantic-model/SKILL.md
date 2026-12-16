---
name: semantic-model
description: >
  Answer business questions about the org's RevOS data in chat by querying its
  live semantic model over MCP ("how many orders…", "revenue by…", "top N…",
  "trend over time…", "compare X to Y…", "show me a chart"), and discovery
  questions ("what can I query", "describe a cube"). Use it whenever you would
  call api_read on the `cubes` resource, also when the question names a source
  system (HubSpot, Zammad, …): aggregate questions are answered from the
  semantic model, not a direct source connector.
---

# Semantic Model

Answer business questions by querying the org's live semantic model over the
`RevOS` MCP server and rendering the result in the chat. The semantic model is
reached through `api_read` on the `cubes` resource:

| Call | What you get |
|---|---|
| `api_read({ resource: "cubes", method: "meta", params: {…} })` | the compiled semantic model: every cube/view with its measures, dimensions, segments and joins |
| `api_read({ resource: "cubes", method: "query", body: { query: {…} } })` | rows |

`api_read({ resource: "cubes" })` with no `method` lists the *stored cube
definitions* (authored YAML), a different question: for business questions use
`meta`. `api_details({ resource: "cubes", operation: "query" })` is the
authority on what the endpoint accepts.

More when you need it:
- [references/joins.md](references/joins.md): **read before any query that
  spans more than one cube** or sets `joinHints`.
- [references/query.md](references/query.md): every query field, the filter
  operators, calls the endpoint rejects and their fix, more examples, the
  whole response. **Read it after a rejected call**, before retrying.

## Step 1: Discover what's queryable

Never guess a member name: read the catalogue, projected down, once:

```json
{ "resource": "cubes", "method": "meta", "params": { "fields": "name,title,description", "pageSize": 100 } }
```

`pageSize` goes up to 1000; a `metadata.nextPageToken` goes back as
`params.pageToken` for the rest. `params.filter` is a CEL expression over
`name`, `title`, `description` and `type` (`name.contains("invoice")`,
`type == "view"`); members are not filterable.

Prefer business-named cubes over internal ones: RevOS-generated cubes are
titled `[Table] …` or `[Segment] …` (names `model_stream_…___local`,
`segment_…`), views of tables are named `model_…`, and others stand out by a
sparse description or a mechanical name. The exception is a scored table's
`[Scores] …` cube (`model_stream_…___scores`): query it for anything about a
score. It holds each record's latest `points` out of `total_points`, its
`score` band (`low`, `medium`, `high`) and `scored_at`, in all and per group
and feature (members named after their ids, titled by name), and joins the cube
the table's rows come from; the table's view has the same members as
`scores__<member>`.

Then read the members of the cube the question needs, one cube at a time, and
always with `fields` (a whole definition runs to tens of kilobytes):

```json
{
  "resource": "cubes",
  "method": "meta",
  "params": { "filter": "name == \"gold_order_items_enriched\"", "fields": "name,title,meta,joins,measures.name,measures.type,measures.description,dimensions.name,dimensions.type,dimensions.description,dimensions.primaryKey,dimensions.granularities,segments.name,segments.description" }
}
```

Members are addressed as `<CubeName>.<member>`. If the question can't be
answered from what `meta` returns, say so; don't invent a field. If `meta`
returns no cubes, say the organization doesn't appear to have a semantic model
set up yet.

A pure discovery question ("what's in my semantic model", "list the cubes"):
summarize the cubes (and fields, if read) in prose or a short table and stop.
Don't run a query nobody asked for.

**Stay on the semantic model even when the question names a source system.**
"How many HubSpot owners have a contact" is an aggregate question: answer it
from the semantic model, never from a direct HubSpot/Zammad/other connector.
Such a connector pages through a partial live snapshot, so a count from it can
be wrong by orders of magnitude with no error. Keep a direct connector for a
point lookup of one already-identified record ("what's contact X's email").

## Step 2: Crossing cubes

Prefer a single-cube answer whenever the question allows it. When a query needs
two cubes, read [references/joins.md](references/joins.md) first: `joins` lists
only a cube's *outgoing* joins, a fabricated `joinHints` path is answered
without an error, and an ambiguous path is the user's to choose.

## Step 3: Build the query

The Cube.js query goes in `body.query` (the body is `{ "query": { … } }`). The
fields you'll use most: `measures`, `dimensions`, `segments` (named filters
from `meta`), `timeDimensions`, `filters`, `order` (`[[member, "desc"]]`),
`limit`, `total`, `timezone` (defaults to UTC); all of them in
[references/query.md](references/query.md).

**`timeDimensions`**: `[{ dimension, granularity?, dateRange? }]`.
`granularity` is `day`, `week`, `month`, `quarter` or `year`; omit it for one
total over the range. `dateRange` is a relative string (`"last quarter"`,
`"last 12 months"`, `"this month"`) or an `["2026-01-01", "2026-03-31"]` pair of
ISO dates. Only `dateRange` takes relative strings: the date operators in
`filters` (`inDateRange`, `beforeDate`, …) take ISO dates, worked out from
today's date. For "this month vs. last month", run one query per range;
`compareDateRange` fails.

**`filters`**: conditions `{ "member", "operator", "values": [...] }`, ANDed at
the top level, or nested `{ "or": [...] }` / `{ "and": [...] }` groups. Values
are strings (`["100"]` works for numbers). `set` / `notSet` take no `values`;
negate with `notEquals`, `notIn`, `notContains` (there's no `not`). "Not Won or
Lost" is one `notEquals` listing both stages, taken from a breakdown by the
stage dimension first (they differ per organization).

**Counting rows** ("how many deals"): use `<cube>.count` only when `meta`
lists a `count` measure for that cube. Without one, query the dimension `meta`
marks `primaryKey: true` with `limit: 0` and `total: true`, and answer with
`metadata.total` (`data` comes back empty: that's expected):

```json
{ "query": { "dimensions": ["hubspot_deals.id"], "limit": 0, "total": true } }
```

No primary key: say you can't count reliably. A breakdown ("how many per
stage") needs a `count` measure; without one, say the cube has none.

**Row limits**: always name the `limit` you want; with none, Cube applies a
warehouse-sized default that can pour thousands of rows into the chat. For
"top N", set `limit: N` with a matching `order`. `metadata.limit` in the
response is the limit actually applied; set `total: true` whenever you'll say
"showing 10 of N" or offer another page.

A time series, the chart-friendliest shape:

```json
{
  "resource": "cubes",
  "method": "query",
  "body": {
    "query": {
      "measures": ["gold_order_items_enriched.revenue"],
      "timeDimensions": [{ "dimension": "gold_order_items_enriched.order_date", "granularity": "month", "dateRange": "last 12 months" }],
      "limit": 24
    }
  }
}
```

## Step 4: Read the response

`{ data, metadata }`: `data` is the rows, keyed by the query's member names;
`metadata.annotation` gives each member's `shortTitle` (use it for headers) and
`type`; `metadata.total` is there only with `total: true`;
`metadata.lastRefreshTime` says how current the data is.

On an error, surface it plainly and read
[references/query.md](references/query.md) ("Common call mistakes") before
retrying. After a "not found" error, re-read the cube's `meta` and use only
members it lists: never retry name variants or put a dimension in `measures`.

## Step 5: Render the result

**Table, always**: a Markdown table, headers from `shortTitle`, numeric columns
right-aligned (`---:`), thousands separators, 2 decimals when not integral.

**Chart, when the shape allows**: exactly one measure and one dimension
(category or time), and not all zero or null. Then also create an artifact
with a real chart (bar for categories, line or bar over time), e.g. a small
self-contained SVG, labelled. No artifacts in this client: the table alone,
never a chart drawn in text. A single number: state it in prose with a one-row
table, no chart.

## Step 6: Explain briefly

1–3 plain sentences: what was measured, the highest/lowest bucket, any obvious
anomaly in the table (a missing period, one category dominating); no
speculation beyond the data. Say which join path you pinned, if any. Suggest
exactly **one** follow-up query.

## Rules

- Read-only: only `api_read`, never `api_write` or `api_delete`; no files, no
  YAML.
- Confirm every member against `meta`; never guess or hardcode one.
- Aggregates come from the semantic model even when a source system is named.
- Never silently pick an ambiguous join path; confirm every `joinHints` hop
  ([references/joins.md](references/joins.md)).
- Always set `limit`; set `total: true` for "N of M".
