# Databricks Analytics & System Tables

**Contains**: product analytics (`your_warehouse.events.analytics_track_event`, typed dbt models `<your_analytics_db>.<schema>.stg_<source>_<event>`), usage/billing events, experiment/flag exposures (company-specific), system tables (`system.query.history`, `compute.warehouses`, `billing.*`, `access.audit`), dbt lineage. Notebooks are NOT queryable via SQL MCP (report as gap if suspected).

## Search
Tool: `execute_sql_read_only` (poll with `poll_sql_result` if `statement_id` returned).
1. **Orient first**: `SHOW TABLES IN <db>.<schema> LIKE '*<keyword>*';` and `DESCRIBE TABLE ...;`
2. **Always time-bound**: filter `_timestamp` or `start_time` (typically ±30d around ship date).
3. **Prefer typed dbt models** (`_timestamp`, `_id`, `_auth_id`, `_request_id`, `event_name`, `properties_<name>`, `context_team_id`, `context_client_version`, `context_country`, `context_client_os`); use raw tables only if no dbt model or within refresh lag (dedupe by `_id`).

**High-yield patterns**:
- Daily event counts ±30d around PR merge (0->steady = launch; decay->0 = deprecation; error drop = fix).
- `properties_<name>` distribution (median/p99/max) 14d pre-PR (check if p99 matches threshold constant).
- Experiment/flag exposure counts by variant near PR date.
- `system.query.history` filtered by `statement_text ILIKE '%<symbol>%'` (sort by `total_duration_ms`, `SUM(read_bytes)`).
- Hand dbt model git-history leads back to the git investigator.

## Pitfalls
Instrumented != caused (pair with git PR); silent instrumentation changes mimic ramps; schema drift (old data may be in raw `properties_json`); dbt refresh lag; confirm table existence first; retention cliff = gap, not null.

## Return
Type, fully-qualified table, exact query, time window, compact numeric summary (counts/percentiles/first-last seen; no raw row dumps), temporal correlation with ship date, relevance + strength.
