---
name: why
description: Investigate why code works the way it does (rationale, tradeoffs, regressions, postmortems, thresholds) by querying available MCPs in parallel with citations. Use `how` for runtime behavior.
disable-model-invocation: true
triggers:
  - user
---

# Why

Investigate the motivation and forces behind code (companion to `how`). Operate as a careful, precise investigator: separate verified facts from inferences per `references/epistemics.md`.

Spawn read-only subagents with full tool access (git, `gh`, MCPs; parent model unless specified). Neither investigators nor synthesizer ever edit files.

## 1. Understand target & question

Identify target (code/pattern/feature/decision) and question (rationale, tradeoff, edge case, external constraint, dead code, history). If vague, infer from context, state interpretation briefly, and proceed.

## 2. Build code anchor (inline)

Gather paths, line ranges, key symbols, recent commits, PR numbers (`(#1234)`), and linked ticket IDs:
```bash
git blame -L <start>,<end> <file>
git log --follow -p -- <file>
git log --oneline -20 -- <file>
git log -1 --format=%B <commit>
gh pr view <number> --json title,body,author,createdAt,mergedAt,labels,closingIssuesReferences,comments,reviews
```
Pass this seed context to all investigators.

## 3. Spawn parallel investigators

List available MCPs from your tool list (or `claude mcp list` / `codex mcp list`). Map each to one evidence category (pick primary if overlapping; note missing categories as gaps in one line instead of searching for them):
1. **Source control** (git + `gh`; always spawn) — review/implementation-time rationale.
2. **Issue tracker** (Linear, Jira, GitHub Issues, Plane, Shortcut) — product/business forcing functions.
3. **Long-form docs** (Notion, Confluence, Google Docs, Coda) — pre-code design rationale.
4. **Team chat** (Slack, Discord, Teams, Mattermost) — real-time deliberation never written to docs.
5. **Infra observability** (Datadog, New Relic, Honeycomb, Grafana, Splunk) — runtime/infra signals (timeouts, retries, rate limits).
6. **Error tracking** (Sentry, Rollbar, Bugsnag, Airbrake) — exceptions motivating defensive code.
7. **Analytics warehouse** (Databricks, Snowflake, BigQuery, ClickHouse, dbt, Redshift) — experiments, flags, migrations, data-backed thresholds.

Launch one read-only subagent per available category in a single message (one MCP per agent). Give each:
1. `references/investigator-prompt.md`
2. Matching `references/sources/<source>.md` adapted via `references/source-playbook.md`
3. `references/sources/incident-postmortem.md` if target code is defensive (null guards, retries, timeouts, rate limits, flags, OOM/egress guards)
4. Code anchor from Step 2 + user's question

**Skipping**: only with explicit written justification in "Sources Consulted": (a) no MCP available (flag as gap), or (b) provably irrelevant (e.g., error tracking for a build-only script). Rare inline shortcut: only for a trivial single-commit target where the PR body is complete and all other categories are provably redundant (state this explicitly).

Watch for **recency bias**: trace back past the latest commit.

## 4. Synthesize

Spawn one read-only subagent (with tool/MCP access to spot-verify citations) given: all investigator findings (including nulls and skips), code anchor, user question, `references/epistemics.md`, and `references/synthesizer-prompt.md`.

## 5. Present

Present synthesizer output without rewriting its confidence language. Keep sections from `references/synthesizer-prompt.md` intact (including 1-line-per-category `Sources Consulted`). If the user plans to change this code, append a `Preserve / Change / Avoid / Risk` constraint list.
