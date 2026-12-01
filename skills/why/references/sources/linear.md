# Linear Tickets

**Contains**: issues, attached project PRDs/specs, parent/sub-issue trees, comments, labels (`compliance`, `customer-request`, `perf`, `incident-followup`), milestones, linked PRs.

## Search (Linear MCP)
1. Fetch ticket IDs from commits/PRs first (`get_issue`, full comments).
2. Keyword search (`list_issues`) with feature name, symbols, business terms.
3. Walk up to parent issues (parents carry the "why").
4. Read project docs (`get_project` + attached specs).
5. Check labels and milestones for external drivers/deadlines.

## Pitfalls
Scope drift across reopenings; boilerplate "Why" templates; stale tickets superseded before ship; follow duplicate-of chains to canonical ticket; note private/inaccessible tickets as gaps.

## Return
Ticket ID, title, verbatim motivation quotes (description/comments), labels, parent/project, author, created/closed dates, URL.
