# Query reference

The full query shape, the filter operators, calls the endpoint rejects, more
examples, and the whole response. `api_details({ resource: "cubes", operation:
"query" })` is the authority when this and the endpoint disagree.

## Query fields

| Field | Shape | Notes |
|---|---|---|
| `measures` | `string[]` | quantities to aggregate, only ones `meta` lists, e.g. `gold_order_items_enriched.count`; no `count` there → see "Counting rows" in SKILL.md |
| `dimensions` | `string[]` | attributes to group/break down by |
| `segments` | `string[]` | named filters from `meta`, layered on top like an extra filter |
| `timeDimensions` | `[{ dimension, granularity?, dateRange? }]` | `dateRange` and `granularity`: SKILL.md, Step 3 |
| `filters` | see "Filters" below | leaf conditions, optionally nested in `and`/`or` groups |
| `order` | `[[member, dir], …]` or `{ member: dir }` | either shape works — array of `[member, "asc"\|"desc"]` pairs, or an object map |
| `joinHints` | `[[cube, …], …]` | pins an ambiguous join path — each entry is an ordered path of cube names (two or more), see [joins.md](joins.md) |
| `limit` | `number` | always set it: SKILL.md, Step 3 |
| `offset` | `number` | for paging past `limit` |
| `timezone` | IANA string, e.g. `Europe/Amsterdam` | defaults to UTC |
| `total` | `boolean` | also returns the total matching row count, ignoring `limit`/`offset` — useful for "(showing 10 of 842)" |
| `ungrouped` | `boolean` | returns raw rows without aggregating by the dimensions, for inspecting individual records rather than summarizing — the row limit still applies |

Keys not listed here are forwarded to Cube unchanged, so a Cube.js feature the
API does not name is still reachable.

**`timeDimensions[].granularity`** — usually one of `day`, `week`, `month`,
`quarter`, `year` (Cube also takes `hour`/`minute`/`second`, and custom
granularities a dimension defines). Omit it entirely for a single total across the whole range instead of
a series.

**Period over period** ("this month vs. last month") — run one query per
range, each with its own `dateRange`, and compare them yourself. Avoid
`compareDateRange`: the endpoint reads Cube's answer as one regular result,
which a compare query isn't, so it's likely to fail with a bare 500.

## Filters

**`filters`** is a list of conditions, each one of:
- A condition: `{ "member": "...", "operator": "...", "values": [...] }`.
  Values are usually strings (`["100"]` works fine even for numbers/dates),
  but numbers, booleans, and `null` are accepted too. Operators: `equals`,
  `notEquals`, `in`, `notIn`, `contains`, `notContains`, `startsWith`,
  `notStartsWith`, `endsWith`, `notEndsWith`, `gt`, `gte`, `lt`, `lte`,
  `inDateRange`, `notInDateRange`, `onTheDate`, `beforeDate`, `beforeOrOnDate`,
  `afterDate`, `afterOrOnDate`, `measureFilter`. `set` / `notSet` check
  presence and take **no** `values`.
- A group: `{ "and": [...] }` or `{ "or": [...] }`, where each entry is again
  a condition or a group (they can nest). Top-level entries in the `filters`
  array are implicitly AND-combined; reach for an explicit `or` group the
  moment a question needs "either of these" rather than "all of these" —
  mixing dimension and measure conditions inside the same `and`/`or` group
  isn't supported, keep those separate.

"Not Won or Lost" is one `notEquals` listing both stages, and keeps rows with
no stage. Take the stage values from a breakdown by the stage dimension first;
they differ per organization:

```json
{ "member": "hubspot_deals.deal_stage_name", "operator": "notEquals", "values": ["<won stage>", "<lost stage>"] }
```

These are Cube's own filters, on `body.query.filters`. The endpoint checks
their shape (a bare string or number where a condition belongs is rejected
with a parameter error); member names and values are Cube's to check, and a
wrong one comes back as Cube's error. Don't confuse them with
the `params.filter` CEL string from SKILL.md, Step 1: that one filters the *catalogue*,
this one filters the *data*.

## Common call mistakes

Calls the endpoint rejects, or answers with a misleading error. Fix the shape
first, then look at the members.

| Wrong | Right |
|---|---|
| `meta` with a `body`: `{"method":"meta","body":{"query":{"fields":"name"}}}` → "takes no request body" | `meta` takes only `params`: `{"method":"meta","params":{"fields":"name,title","pageSize":100}}` |
| the query not in `body.query`: `{"method":"query","params":{"measures":[…]}}` → "must NOT have additional properties", or `{"body":{"measures":[…]}}` → "must have required property 'query'" | `{"method":"query","body":{"query":{"measures":[…]}}}` |
| a measure in `dimensions` (or a dimension in `measures`), or a member `meta` does not list → "not found for path" | `meta` lists each member under `measures` or `dimensions`; copy the name and put it where `meta` has it |
| `{"not": {…}}` → `"not" is not allowed` | negate with the operator: `notEquals`, `notIn`, `notContains`, `notSet` |
| `{"member":"x"}` → "must have required property 'operator'"; `{"operator":"equals","values":["a"]}` → same for 'member' | every condition has `member` and `operator`; `values` is an array |
| `{"member":"x","operator":"notSet","values":[]}` | `{"member":"x","operator":"notSet"}` — `set` / `notSet` take no `values` |
| a relative string in a date filter: `{"member":"x","operator":"notInDateRange","values":["from 30 days ago to now"]}` → "Invalid timestamp: 'Invalid date'" | ISO dates worked out from today's date: `{"member":"x","operator":"notInDateRange","values":["2026-10-05","2026-11-04"]}`; or, when the range is the query's period, `timeDimensions[].dateRange`, which does take `"last 30 days"` |

## Examples

Simplest possible:

```json
{
  "resource": "cubes",
  "method": "query",
  "body": { "query": { "measures": ["gold_order_items_enriched.count"] } }
}
```

Top N by category:

```json
{
  "resource": "cubes",
  "method": "query",
  "body": {
    "query": {
      "measures": ["gold_order_items_enriched.count"],
      "dimensions": ["gold_order_items_enriched.traffic_source"],
      "order": [["gold_order_items_enriched.count", "desc"]],
      "limit": 10
    }
  }
}
```

Time series (the chart-friendliest shape):

```json
{
  "resource": "cubes",
  "method": "query",
  "body": {
    "query": {
      "measures": ["gold_order_items_enriched.revenue"],
      "timeDimensions": [
        {
          "dimension": "gold_order_items_enriched.order_date",
          "granularity": "month",
          "dateRange": "last 12 months"
        }
      ]
    }
  }
}
```

Filtered with OR logic ("either refunded or a test order"):

```json
{
  "resource": "cubes",
  "method": "query",
  "body": {
    "query": {
      "measures": ["gold_order_items_enriched.count"],
      "filters": [
        {
          "or": [
            { "member": "gold_order_items_enriched.is_refunded", "operator": "equals", "values": ["true"] },
            { "member": "gold_order_items_enriched.is_test_order", "operator": "equals", "values": ["true"] }
          ]
        }
      ]
    }
  }
}
```

## The response

The response is `{ data, metadata }`:

- **`data`** — the array of rows, each a flat object keyed by the same member
  names used in the query.
- **`metadata.rowCount`** — how many rows came back.
- **`metadata.limit`** / **`metadata.offset`** — what Cube actually applied.
- **`metadata.total`** — present **only** if the query set `total: true`. It
  is the count of matching rows ignoring limit and offset, so
  `offset + rowCount < total` is how you tell there is another page. Without
  it, a page that fills exactly is indistinguishable from one ending on the
  last row — so set `total: true` whenever you intend to say "showing 10 of N"
  or to offer paging.
- **`metadata.lastRefreshTime`** — when the underlying data was last
  refreshed. Worth mentioning if the user asks how current the numbers are.
- **`metadata.annotation`** — Cube's own description of each member, grouped
  as `measures` / `dimensions` / `segments` / `timeDimensions` and keyed by
  the same fully qualified names the rows use, carrying at least `title`,
  `shortTitle` and `type`. **The rows carry values only**, so this is where
  human column headers and value types come from — use `shortTitle` for table
  headers instead of printing raw member names, and `type` to decide whether a
  column is a number to right-align and format.

If the call errors, surface the message plainly. Common causes: a mistyped
member name (re-read `meta`), a `dateRange`/`granularity` used against a
dimension that isn't a time dimension, or a `limit` above Cube's maximum. Note
what is *not* in that list: a bogus `joinHints` path doesn't error ([joins.md](joins.md)), so
a clean result never confirms the path was right. When a message isn't
self-explanatory, call `api_details({ resource: "cubes", operation: "query" })`
and check your shape against what the endpoint actually accepts.
