# SQL Server

`sqlcmd`, signed in with the login the DBA gave the user. The dev container sets
`SQLCMDPASSWORD`, so the password is never typed on a command line. Define this helper once
per shell — it adds `-C` (trust the server certificate) only when the user set
`REVOS_DB_TRUST_CERT=true`:

```bash
q() {
  sqlcmd -S "$REVOS_DB_HOST,$REVOS_DB_PORT" -U "$REVOS_DB_USER" -d "$REVOS_DB_NAME" \
    $( [ "$(echo "${REVOS_DB_TRUST_CERT:-false}" | tr A-Z a-z)" = true ] && echo -C ) \
    -W -s '|' -Q "SET NOCOUNT ON; $1"
}
```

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
q "SELECT TABLE_NAME, TABLE_TYPE FROM INFORMATION_SCHEMA.TABLES
   WHERE TABLE_SCHEMA = '$REVOS_DB_SCHEMA' ORDER BY TABLE_NAME"
```

Inspect a table schema (filter out internal columns):

```bash
q "SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS
   WHERE TABLE_SCHEMA = '$REVOS_DB_SCHEMA' AND TABLE_NAME = '<table>'
     AND COLUMN_NAME NOT LIKE '[_]airbyte%'
   ORDER BY ORDINAL_POSITION"
```

Preview sample rows:

```bash
q "SELECT TOP 5 * FROM [$REVOS_DB_SCHEMA].[<table>]"
```

Get row counts for a list of tables:

```bash
for table in table1 table2 table3; do
  echo -n "$table: "
  q "SELECT COUNT(*) FROM [$REVOS_DB_SCHEMA].[$table]" | tail -1
done
```

Check null rates on a set of columns:

```bash
q "SELECT
  SUM(CASE WHEN col1 IS NULL THEN 1 ELSE 0 END) AS col1_null,
  SUM(CASE WHEN col2 IS NULL THEN 1 ELSE 0 END) AS col2_null,
  COUNT(*) AS total
FROM [$REVOS_DB_SCHEMA].[<table>]"
```

## SQL dialect

T-SQL. What differs from BigQuery:

| Need | SQL Server |
|---|---|
| Qualify a table | `[schema].[table]`; in dbt, `{{ source(...) }}` / `{{ ref(...) }}` |
| Cast that returns NULL on failure | `TRY_CAST(x AS bigint)` |
| Count matching rows | `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` |
| Truncate a date | `DATETRUNC(month, d)` (SQL Server 2022+), else `DATEFROMPARTS(YEAR(d), MONTH(d), 1)` |
| JSON field | `JSON_VALUE(col, '$.a.b')` |
| String concat | `CONCAT(a, b)` (NULL-safe) or `a + b` |
| Row limit | `SELECT TOP 5 …` (no `LIMIT`) |
| Divide, NULL on zero | `a / NULLIF(b, 0)` (BigQuery: `SAFE_DIVIDE(a, b)`) |
| Aggregate strings | `STRING_AGG(x, ', ')` |
| Unnest a JSON array | `CROSS APPLY OPENJSON(col) AS e` → `e.value` (BigQuery: `UNNEST(JSON_VALUE_ARRAY(col))`) |
| List a schema's tables/columns | `INFORMATION_SCHEMA.TABLES` / `.COLUMNS` `WHERE TABLE_SCHEMA = '<schema>'` (BigQuery: `` `<dataset>.INFORMATION_SCHEMA.TABLES` ``) |
| Booleans | no boolean type: `bit` (1/0); compare with `= 1` |
| Types | `bigint`, `float`, `decimal(p,s)`, `nvarchar(max)`, `bit`, `date`, `datetime2` |
