# Crossing cubes: `joins`, and its two blind spots

Read this before a query that spans more than one cube, and before setting
`joinHints`.

`meta` returns a `joins` array per cube — `{ name, relationship, sql }` for
every other cube it connects to. Read it before writing a query that spans
more than one cube: if a question needs `gold_order_items_enriched` and
`gold_users_with_order_stats` together, pull one of them and check whether the
other shows up in its `joins`. Don't infer a relationship just because two
cubes each happen to have a similarly-named "account id"-shaped column.

Two blind spots, and both will bite you if you trust `joins` as a complete
picture:

**Only outgoing joins are listed.** A cube reports the joins *it* declares,
not the ones other cubes declare pointing *at* it. Joins in this codebase are
written one-directionally — `deals` declares a join to `customers`, but
`customers` declares none back — while Cube's planner walks such a join from
either side. So a dimension-style cube that everything joins to can report
**zero** joins while being joinable from a dozen places. Never read an empty
or short `joins` array as "this cube doesn't connect to anything": check the
*other* cube's `joins` too before concluding there is no path.

**A fabricated `joinHints` path is not rejected.** `joinHints` pins the route
when more than one path connects two cubes: a list of paths, each an ordered
array of cube names to route through — two for a direct join, more for a
multi-hop — e.g. `[["gold_order_items_enriched", "gold_users_with_order_stats"]]`
or `[["orders", "line_items", "products"]]`. A pair in that path with no
declared join behind it does **not** produce an error: Cube falls back to
auto-resolving the real path, and you get an answer computed over a route you
did not choose. That is harmless when only one real path exists — Cube ignores
the bogus hint and gets it right anyway — and silently wrong the moment the
schema has a genuine fork between two valid paths, because the fabricated hint
doesn't reliably pin either one. **The query succeeding is not evidence the
path was real.**

So: set `joinHints` only when every consecutive pair in it is an edge you
actually saw in some cube's `joins` — having checked both directions, per the
first blind spot. When more than one plausible route exists — two paths to the
same field, or a fact table that could reach a dimension both directly and
through a third cube — **don't silently pick one**. State the ambiguity
plainly and ask the user to confirm the intended relationship or grain — e.g.
"revenue per order item" vs. "revenue per user" — before running the query.
Whenever you do set `joinHints`, say so in your explanation afterward — which
path you used and why — so the user can catch a wrong assumption. Prefer the
simplest single-cube answer whenever the question doesn't actually require
crossing cubes at all.

Crossing cubes with a pinned join path:

```json
{
  "resource": "cubes",
  "method": "query",
  "body": {
    "query": {
      "measures": ["gold_order_items_enriched.revenue"],
      "dimensions": ["gold_users_with_order_stats.country"],
      "joinHints": [["gold_order_items_enriched", "gold_users_with_order_stats"]]
    }
  }
}
```

After the query, say which path you used and why. A bogus `joinHints` path
doesn't error, so a clean result never confirms the path was right.
