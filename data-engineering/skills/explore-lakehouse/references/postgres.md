# Postgres

`psql`, signed in with the login the DBA gave the user. The dev container sets libpq's own
variables (`PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`) from it, so `psql`
needs no connection flags.

## Connection

```bash
echo "Database: $REVOS_DB_NAME"
echo "Schema:   $REVOS_DB_SCHEMA"
```

- `$REVOS_DB_SCHEMA` — the organization's schema (`org_<id>`); every table of theirs is in it
- `$REVOS_DB_NAME` — the database; it holds other organizations' schemas too, which are not
  this project's to read

## Commands

List tables and views in the organization's schema (dbt models are often views):

```bash
psql -c "
SELECT table_name, table_type
FROM information_schema.tables
WHERE table_schema = '$REVOS_DB_SCHEMA'
ORDER BY table_name"
```

Inspect a table schema (filter out internal columns):

```bash
psql -At -c "
SELECT column_name || '  ' || data_type
FROM information_schema.columns
WHERE table_schema = '$REVOS_DB_SCHEMA' AND table_name = '<table>'
  AND column_name NOT LIKE '\_airbyte%'
ORDER BY ordinal_position"
```

Preview sample rows:

```bash
psql -c "SELECT * FROM \"$REVOS_DB_SCHEMA\".\"<table>\" LIMIT 5"
```

Get row counts for a list of tables:

```bash
for table in table1 table2 table3; do
  echo -n "$table: "
  psql -At -c "SELECT COUNT(*) FROM \"$REVOS_DB_SCHEMA\".\"$table\""
done
```

Check null rates on a set of columns:

```bash
psql -c "
SELECT
  COUNT(*) FILTER (WHERE col1 IS NULL) AS col1_null,
  COUNT(*) FILTER (WHERE col2 IS NULL) AS col2_null,
  COUNT(*) AS total
FROM \"$REVOS_DB_SCHEMA\".\"<table>\""
```

## SQL dialect

PostgreSQL. What differs from BigQuery:

| Need | Postgres |
|---|---|
| Qualify a table | `"schema"."table"` — quote names with capitals or odd characters; in dbt, `{{ source(...) }}` / `{{ ref(...) }}` |
| Cast that returns NULL on failure | none built in: guard it, e.g. `CASE WHEN x ~ '^-?[0-9]+$' THEN x::bigint END` |
| Count matching rows | `COUNT(*) FILTER (WHERE cond)` |
| Truncate a date | `date_trunc('month', ts)` |
| JSON field | `col ->> 'a'` (text), `col -> 'a' ->> 'b'` for nested; `col::jsonb` first if it is text |
| String concat | `a \|\| b` or `concat(a, b)` (NULL-safe) |
| Row limit | `LIMIT 5` |
| Divide, NULL on zero | `a / NULLIF(b, 0)` (BigQuery: `SAFE_DIVIDE(a, b)`) |
| Aggregate strings | `string_agg(x, ', ')` |
| Unnest a JSON array | `CROSS JOIN LATERAL jsonb_array_elements_text(col::jsonb) AS e(value)` (BigQuery: `UNNEST(JSON_VALUE_ARRAY(col))`) |
| List a schema's tables/columns | `information_schema.tables` / `.columns` `WHERE table_schema = '<schema>'` (BigQuery: `` `<dataset>.INFORMATION_SCHEMA.TABLES` ``) |
| Booleans | `true` / `false` |
| Types | `bigint`, `double precision`, `numeric`, `text`, `boolean`, `date`, `timestamp[tz]` |
