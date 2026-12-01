# Incident & Postmortem Context

Cross-cutting angle — apply **only** when target code looks defensive (null guards, retries, timeouts, rate limits, feature flags, egress/OOM guards):
- **Notion**: postmortems mentioning target file, feature, or error string.
- **Linear**: tickets labeled `incident`, `sev-*`, `postmortem-action-item`, `reliability`.
- **Slack**: `#sev-*` / `#incident-*` channels around the commit date.
- **Git**: "fix for incident", "add defensive check", revert -> re-apply commits.
- **Datadog**: `search_datadog_incidents`, postmortem monitors/dashboards.
- **Sentry**: issues whose first/last-seen aligns with PR ship date, stack traces through target.
- **Databricks**: error-classifying product events spiking during incident and dropping post-PR.

Fetch full postmortems (especially Action Items). Multi-source corroboration (incident ID -> ticket -> postmortem -> Slack -> PR -> metric drop) is high-strength evidence.
