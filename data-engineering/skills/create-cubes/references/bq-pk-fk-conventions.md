# BigQuery PK / FK Conventions

> SQL here is BigQuery's (`` `<dataset>.table` ``, `SAFE_CAST`, `JSON_VALUE`, `COUNTIF`, …). On Postgres or SQL Server, qualify tables and translate functions with the dialect table in `explore-lakehouse/references/<engine>.md`, and use the `sql_table` form from SKILL.md.

Conventions and patterns for primary keys, foreign keys, and type handling in
BigQuery-backed Cube.dev cube definitions.

---

## Primary key rules

### Single-column PK

Expose with `primary_key: true`:

```yaml
dimensions:
  id:
    sql: "${CUBE}.id"
    type: string
    primary_key: true
```

### Composite PK (no natural single key)

Use a synthetic `CONCAT` or string concatenation dimension:

```yaml
dimensions:
  id:
    sql: "${CUBE}.deal_id || '_' || ${CUBE}.contact_id"
    type: string
    primary_key: true
```

Use `||` (SQL string concat) not `CONCAT()` — both work in BigQuery but `||` is
more portable. Always cast non-string parts:

```yaml
sql: "${CUBE}.issue_id || '_' || CAST(${CUBE}.sprint_id AS STRING)"
```

### No natural PK

When no unique column exists, use `ROW_NUMBER()` in the cube `sql:` view or
document the absence clearly. Warn the user — Cube.js fan-out protection
depends on a correct PK.

---

## FK type casting

BigQuery enforces strict type matching in JOINs. Common mismatches:

| Situation                   | Fix                                                   |
| --------------------------- | ----------------------------------------------------- |
| `id` is STRING, FK is INT64 | `CAST(fk_col AS STRING) = id`                         |
| `id` is INT64, FK is STRING | `SAFE_CAST(id AS INT64) = fk_col`                     |
| Both sides uncertain        | `SAFE_CAST(... AS STRING) = SAFE_CAST(... AS STRING)` |
| JSON object storing ID      | `JSON_VALUE(col, '$.id')`                             |

Use `SAFE_CAST` (not `CAST`) when the FK can contain non-numeric values —
`SAFE_CAST` returns NULL on failure instead of throwing.

---

## JSON column patterns

### Extracting a scalar value

```sql
-- From a top-level field
JSON_VALUE(col, '$.fieldName')

-- From a nested object
JSON_VALUE(col, '$.parent.child.id')
```

### Extracting an array of scalars (for UNNEST)

```sql
-- Array of plain strings/numbers (association IDs):
UNNEST(JSON_VALUE_ARRAY(col)) AS element

-- Array of JSON objects (pipeline stages):
UNNEST(JSON_QUERY_ARRAY(col)) AS obj
-- then: JSON_VALUE(obj, '$.fieldName')
```

Rule of thumb: `JSON_VALUE_ARRAY` for scalar arrays, `JSON_QUERY_ARRAY` for object arrays.

---

## sql_table vs sql

| Approach                                       | When to use                            |
| ---------------------------------------------- | -------------------------------------- |
| `sql_table: "\`<dataset>.<table>\`"`           | Raw table, no transformation needed    |
| `sql: "SELECT ... FROM \`<dataset>.<table>\`"` | Derived view (UNNEST, JOIN, aggregate) |

On BigQuery, wrap table names in backticks inside YAML; on Postgres and SQL Server use the `sql_table` form in SKILL.md. In YAML double-quoted
strings you must escape backticks: `"\`dataset.table\`"`. In block scalars (`>`or`|`) no escaping needed:

```yaml
# Double-quoted — must escape backticks:
sql_table: "`my_project.my_dataset.my_table`"

# Inside sql block scalar — no escaping:
sql: >
  SELECT id FROM `my_project.my_dataset.my_table`
```

---

## refresh_key patterns

On BigQuery a cube's key reads table metadata, never the data:

```yaml
refresh_key:
  sql: >-
    SELECT MAX(last_modified_time) FROM `<dataset>.__TABLES__`
    WHERE table_id IN (
      '<raw_table_1>',
      '<raw_table_2>'
    )
```

**Why not `SELECT MAX(_airbyte_extracted_at) FROM <dataset>.<table>`.** Cube runs
the key's SQL on every cache check.

- Over a view (dbt gold models often are views), the check evaluates the whole
  view. One gold view over NetSuite item tables scanned 86 MB per check.
- Over a table it reads one column, but on-demand pricing bills at least 10 MB
  for every table a query references.
- A `__TABLES__` query bills 0 bytes. BigQuery does not answer it from its query
  cache, so it always sees the latest change.
- On Airbyte-synced tables, `last_modified_time` moves within minutes of the
  newest `_airbyte_extracted_at` (the same sync writes both). Caches reset as
  often as with the column key.

**Which tables to list.**

1. Every dataset table the cube's SQL names: `sql_table`, the cube's `sql`, and
   the `sql` of its dimensions, measures, segments and joins. A dimension such as
   ``EXISTS (SELECT 1 FROM `<dataset>.hubspot_deals` d WHERE …)`` reads
   `hubspot_deals` on every query that uses it, so that table is listed too.
2. A dbt model built as a **view** is never listed itself: its
   `last_modified_time` changes when its definition is replaced, not when its
   data does. List the tables it is built from instead. Follow its `ref()`s,
   model by model, down to the `source()`s; a source's table in the warehouse is
   its `identifier` if set, else its `name`.
3. A dbt model built as a **table** (or incremental) is listed itself: dbt
   rewrites it after its sources change. `bq ls <dataset>` shows which names are
   tables and which are views.
4. A view not built by dbt has no `ref()` to follow: list the tables its query
   reads (`bq show --format=prettyjson <dataset>.<view>`, field `view.query`).
5. Tables reached only through a join (`${other_cube}`) are not listed. That cube
   has its own key, and Cube checks the key of every cube in a query.
6. One name per line, sorted, so a diff shows which table was added or removed.

**Other rules.**

- An `every:` next to the SQL is kept: it sets how often Cube runs the check.

  ```yaml
  refresh_key:
    sql: >-
      SELECT MAX(last_modified_time) FROM `<dataset>.__TABLES__`
      WHERE table_id IN (
        'jira_issues'
      )
    every: 3 hour
  ```

- A cube that `extends` another and has no SQL of its own inherits that cube's
  key: give it none.
- The table list goes stale when a model's sources change or a cube's SQL names
  another table. A project can generate the keys from dbt's `ref`/`source` graph
  with a script that also has a `--check` mode for CI (e.g.
  `scripts/sync_refresh_keys.py`, described in the project's CLAUDE.md or
  AGENTS.md). If the project has one, run it after writing or changing a cube
  instead of writing the key by hand.

### Postgres and SQL Server

There is no `__TABLES__` and no per-byte billing. Key on a timestamp column of
the cube's own table, in that engine's quoting, in this priority:

1. `_airbyte_extracted_at` — present on all Airbyte-synced tables
2. `updated_at` / `modified_at` / `lastModifiedDate` — CDC streams
3. `created_at` — insert-only facts
4. `every: 1 hour` — only when **no timestamp column exists**, with a YAML comment

```yaml
# Pattern 1 (preferred), Postgres:
refresh_key:
  sql: 'SELECT MAX(_airbyte_extracted_at) FROM "<schema>"."<table>"'

# Pattern 4 (last resort):
refresh_key:
  every: 1 hour  # no timestamp column available in this table
```

For derived cubes (`sql:` based, not `sql_table:`), the key reads the
**underlying source table**, not the derived view.

---

## Common dimension types in Cube.dev

| BigQuery type             | Cube type | Notes                                      |
| ------------------------- | --------- | ------------------------------------------ |
| STRING                    | `string`  | default for most IDs, names                |
| INT64, FLOAT64, NUMERIC   | `number`  | use for metrics                            |
| BOOL                      | `boolean` |                                            |
| TIMESTAMP, DATETIME, DATE | `time`    | enables time drill-downs                   |
| JSON                      | `string`  | expose extracted subfields individually    |
| ARRAY                     | —         | use UNNEST in a bridge cube or `sql:` view |

---

## Naming conventions

| Item                    | Convention                                |
| ----------------------- | ----------------------------------------- |
| Cube name               | `gold_` prefix stripped; snake_case       |
| File name               | same as cube name + `.yml`                |
| Dimension/measure names | snake_case                                |
| Computed dimensions     | descriptive name, not `col_json_value`    |
| Bridge cubes            | `<entity_a>_to_<entity_b>`                |
| Table aliases           | `<entity>_<role>` (e.g. `users_assignee`) |

---

## BigQuery-specific SQL tips

```sql
-- Safe division (avoid divide-by-zero)
SAFE_DIVIDE(numerator, denominator)

-- Null-safe equality
${CUBE}.col IS NOT DISTINCT FROM other_col

-- Date truncation for time series
DATE_TRUNC(${CUBE}.created_at, MONTH)

-- String aggregation
STRING_AGG(${CUBE}.name, ', ')
```
