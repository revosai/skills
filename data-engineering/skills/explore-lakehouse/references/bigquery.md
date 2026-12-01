# BigQuery

The `bq` CLI, signed in with the project's service account (`revos init` provisions it).

## Connection

The organization's tables are in one dataset:

```bash
echo "Project: $GOOGLE_CLOUD_PROJECT"
echo "Dataset: $REVOS_BQ_DATASET"
```

- `$GOOGLE_CLOUD_PROJECT` — BQ project ID
- `$REVOS_BQ_DATASET` — default dataset (may be overridden by user)
- `INFORMATION_SCHEMA` queries: omit `--location` flag — use plain `bq query --nouse_legacy_sql`

## Commands

List tables in the org's dataset:

```bash
bq ls $REVOS_BQ_DATASET
```

List all datasets in the project (only if the user explicitly asks):

```bash
bq ls --project_id=$GOOGLE_CLOUD_PROJECT
```

Inspect a table schema (filter out internal columns):

```bash
bq show --schema --format=prettyjson $REVOS_BQ_DATASET.<table> | python3 -c "
import json, sys
cols = json.load(sys.stdin)
names = [c['name'] for c in cols if not c['name'].startswith('_airbyte')]
print('\n'.join(names))
"
```

Preview sample rows:

```bash
bq head -n 5 $REVOS_BQ_DATASET.<table>
```

Get row counts for a list of tables:

```bash
for table in table1 table2 table3; do
  echo -n "$table: "
  bq query --nouse_legacy_sql --format=csv \
    "SELECT COUNT(*) FROM \`$GOOGLE_CLOUD_PROJECT.$REVOS_BQ_DATASET.$table\`" 2>/dev/null | tail -1
done
```

Check null rates on a set of columns:

```bash
bq query --nouse_legacy_sql "
SELECT
  COUNTIF(col1 IS NULL) AS col1_null,
  COUNTIF(col2 IS NULL) AS col2_null,
  COUNT(*) AS total
FROM \`$GOOGLE_CLOUD_PROJECT.$REVOS_BQ_DATASET.<table>\`
"
```


## SQL dialect

GoogleSQL (standard SQL). What differs from Postgres and SQL Server:

| Need | BigQuery |
|---|---|
| Qualify a table | `` `project.dataset.table` `` (backticks) — in dbt, `{{ source(...) }}` / `{{ ref(...) }}` |
| Cast that returns NULL on failure | `SAFE_CAST(x AS INT64)` |
| Count matching rows | `COUNTIF(cond)` |
| Truncate a date | `DATE_TRUNC(d, MONTH)` / `TIMESTAMP_TRUNC(ts, MONTH)` |
| JSON field | `JSON_VALUE(col, '$.a.b')` |
| String concat | `CONCAT(a, b)` or `a \|\| b` |
| Row limit | `LIMIT 5` |
| Divide, NULL on zero | `SAFE_DIVIDE(a, b)` |
| Aggregate strings | `STRING_AGG(x, ', ')` |
| Unnest a JSON array | `UNNEST(JSON_VALUE_ARRAY(col))` |
| List a dataset's tables/columns | `` `<dataset>.INFORMATION_SCHEMA.TABLES` `` / `.COLUMNS` |
| Types | `INT64`, `FLOAT64`, `NUMERIC`, `STRING`, `BOOL`, `DATE`, `TIMESTAMP` |
