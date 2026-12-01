---
name: explore-lakehouse
description: >
  Inspect the RevOS warehouse (BigQuery, Postgres or SQL Server — whichever this project's
  organization uses): list tables, introspect table schemas and column types, preview sample
  rows, assess data layers (bronze/silver/gold), and check data completeness and null rates.
  Also the reference for which warehouse engine this project runs on and its SQL dialect.
  Required companion skill for create-dbt-transformations and create-cubes — load before
  generating dbt models or cube definitions to introspect warehouse columns and types. Use when
  asked to: explore the lakehouse or warehouse, list tables, inspect a table schema, preview
  data, check raw source tables, assess data quality, check null rates, understand available
  data, or perform schema introspection.
---

# Explore Lakehouse

## Which warehouse

Every command below depends on the engine this project's organization stores its data in.
Find it first:

```bash
echo "${REVOS_WAREHOUSE_ENGINE:-bigquery}"
```

`REVOS_WAREHOUSE_ENGINE` is set by the dev container (`revos init`). A project scaffolded
before it existed has none, and is on BigQuery. Any other value than the three below: stop and
tell the user this skill does not know that warehouse yet. On Postgres or SQL Server, an empty
`$REVOS_DB_SCHEMA` means the dev container is missing its environment: stop and tell the user
to rebuild it (or re-run `revos init`), rather than reporting an empty warehouse.

Then read the reference for that engine — it has the commands for listing tables, a table's
schema, sample rows, row counts and null rates, and the SQL dialect notes the other skills
point to:

| Engine | Reference | Where the organization's tables are |
|---|---|---|
| `bigquery` | [references/bigquery.md](references/bigquery.md) | dataset `$REVOS_BQ_DATASET` in project `$GOOGLE_CLOUD_PROJECT` |
| `postgres` | [references/postgres.md](references/postgres.md) | schema `$REVOS_DB_SCHEMA` in database `$REVOS_DB_NAME` |
| `mssql` | [references/mssql.md](references/mssql.md) | schema `$REVOS_DB_SCHEMA` in database `$REVOS_DB_NAME` |

Below, "the organization's schema" means the dataset on BigQuery and the schema on Postgres
and SQL Server. Look only there unless the user explicitly asks about something else: on
Postgres and SQL Server the database holds other organizations' schemas too, and they are
not this project's to read.

If the connection fails on Postgres or SQL Server (no `REVOS_DB_HOST`, or a login error), the
warehouse login is missing: the DBA hands it out, and the user sets `REVOS_DB_HOST`,
`REVOS_DB_PORT`, `REVOS_DB_USER` and `REVOS_DB_PASSWORD` on their machine and rebuilds the
dev container. Say so and stop.

## Workflows

### "What's in my database?" / general overview

1. List the tables in the organization's schema
2. If it is empty (no tables), tell the user:
   - They can add data sources by running `revos sources create` to open the RevOS UI
   - They can view existing sources with `revos sources list`
   - If those commands fail because the install syncs no sources (some installs on Postgres or
     SQL Server), the data arrives through the customer's own loading process instead — say so
     rather than pointing at `revos sources`
   - Stop here — no further exploration is possible without data
3. Infer the data source and domain from table name prefixes (e.g. `salesforce_*`, `stripe_*`, `hubspot_*`)
4. Group tables by source/domain
5. Return: sources found, table count per source, table types (TABLE/VIEW), one-line description per group

### "What layer is this data?" / bronze–silver–gold assessment

1. Check dbt model folders: `find dbt/models -type f | sort`
2. If folders contain only `.gitkeep` → that layer hasn't been built yet
3. Assess the tables themselves:
   - **Bronze indicators:** raw source-prefixed names, many flat columns with source-system naming (e.g. `properties_*`, `fields_*`), no aggregations, no joins visible in schema
   - **Silver indicators:** cleaned column names, deduplicated, conformed types, `_id` foreign keys
   - **Gold indicators:** aggregated metrics, wide fact tables, business-named columns (`arr`, `churn_rate`, `ltv`)
4. Report which layers exist and which are missing

### "Is data complete?" / data quality check

1. List the tables in the organization's schema
2. For each table, fetch its schema to discover actual column names
3. Identify the business-critical columns from the schema — look for:
   - **Identity/key columns:** anything named `id`, `*_id`, `email`, `name`
   - **Date columns:** `created_at`, `*_date`, `*_at`
   - **Relationship columns:** foreign keys linking to other objects
   - **Core metric columns:** amounts, statuses, stages, owner assignments
4. Run a single null-count query per table covering those columns (the reference has the form for your engine)
5. Where a source uses an `archived` / `is_deleted` flag, filter it out: `WHERE archived = false OR archived IS NULL` (on SQL Server: `archived = 0`)
6. Present results per table:

| Field | Nulls | % Missing | Status       |
| ----- | ----- | --------- | ------------ |
| ...   | ...   | ...%      | ✅ / ⚠️ / ❌ |

Status thresholds: ✅ < 5% · ⚠️ 5–50% · ❌ > 50%

7. Summarise findings: which tables are well-populated, which have critical gaps, and what that means for downstream use

### "What's in a specific table?"

1. Its schema — full column list (omit `_airbyte_*` columns)
2. Its row count
3. Five sample rows
4. Identify and highlight the most important business columns from the schema

## Output rules

- Never mention Airbyte — it is an internal ETL mechanism invisible to users
- Do not reference `_airbyte_*` columns by name or explain their origin; omit them from schema summaries
- Describe data freshness neutrally: "updated daily" not "partitioned on `_airbyte_extracted_at`"
- Do not use phrases like "via Airbyte", "Airbyte's flat-column pattern", or "Airbyte artifact"
- Always discover table structure dynamically from the schema — never assume column names from a previous session
- Group output by integration source when listing many tables
- Note small row counts (< 100 rows) as a possible indicator of sandbox or test data
