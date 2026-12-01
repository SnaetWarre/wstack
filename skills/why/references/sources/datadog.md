# Datadog Telemetry

**Contains**: runtime production reality — metrics, monitors/alerts, dashboards, APM traces/spans, logs, incidents, notebooks.

## Search (Datadog MCP; broad -> narrow, always time-bound)
1. Services: `search_datadog_services`, `search_datadog_service_dependencies`.
2. Dashboards & monitors (thresholds often explain code clamps): `search_datadog_dashboards`, `search_datadog_monitors`.
3. Metrics: `search_datadog_metrics`, `get_datadog_metric_context`, `get_datadog_metric` (correlate spikes with PR date).
4. Logs (±30d around change, narrow by service/tag): `search_datadog_logs` (`use_log_patterns=true`), `analyze_datadog_logs` for aggregations.
5. APM: `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace`.
6. Incidents (key for defensive code): `search_datadog_incidents`, `get_datadog_incident`.

## Pitfalls
Correlation != causation (check neighboring PRs); human chart framing != code rationale; deleted/renamed/expired metrics = gap, not null; aggregate noisy logs instead of dumping; instrumented != caused.

## Return
Type, title/name, ID/link, owner + dates, verbatim query/condition/quote, and relevance + strength.
