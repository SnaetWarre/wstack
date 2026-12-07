# Sentry Error History

**Contains**: grouped issues (counts, first/last seen, releases, comments), events (stack traces, tags, breadcrumbs), releases, replays. Primary signal: temporal correlation between issue lifecycle and PR release.

## Search (Sentry MCP)
1. Orient: `find_organizations`, `find_projects`.
2. `search_issues` by exception class, symbol, error string, or file path.
3. `search_issue_events`, `get_issue_tag_values`: check first-seen, last-seen, affected releases, frequency trajectory.
4. `get_sentry_resource` for full event stack traces/breadcrumbs/comments.
5. `find_releases` near commit date.
6. `analyze_issue_with_seer` sparingly (treat AI root-cause as secondary hypothesis, never primary evidence).

## Pitfalls
Grouping/fingerprint drift after refactors (check for new issues right after); releases contain many commits (verify exact commit); upstream fixes mimic local fixes; manual `resolved` != code fix; Seer hallucinations; event sampling skews counts.

## Return
Issue ID, title, org/project, first/last seen, event count (+ sampling if known), affected releases, verbatim stack trace excerpt, correlation with ship date, URL, author/resolution comments.
