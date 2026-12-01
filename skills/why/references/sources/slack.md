# Slack Conversations

**Contains**: real-time deliberation, incident fire-drills, tradeoff threads, senior-engineer Q&A, post-merge discussions (DMs usually unsearchable).

## Search (inspect available Slack MCP schema first; stop and report gap on auth failure)
1. Author-bounded search around PR merge date.
2. Keyword search (feature, symbols, casual phrasings/misspellings).
3. PR URL (`/pull/<number>`) and error-string searches.
4. Channel-scoped: `#eng-*`, `#proj-*`, `#incident-*`, `#sev-*`, team/design channels.
5. Always fetch full threads (decisions live in replies).

## Pitfalls
Retention cliffs (note as gap); unsearchable DMs; casual jokes != decisions; single messages lose thread context; never fabricate on auth failure.

## Return
Channel, permalink/thread ID, participants, date range, verbatim key quotes with attribution, thread/incident context.
