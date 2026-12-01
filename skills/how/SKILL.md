---
name: how
description: Explain how code works, walkthroughs before edits, and placement/ownership/layering questions. Use `why` for motivation.
disable-model-invocation: true
triggers:
  - user
---

# How

Answer "how does X work?" at a senior-engineer onboarding level: enough for a working mental model, not line-by-line annotated source.

Spawn read-only subagents with the host's subagent tool (parent model unless user specifies). Explorers and explainer never edit files, run builds, or start servers.

## 1. Assess complexity

If scope is ambiguous, state your interpretation and proceed.
- **Simple** (single module, small utility, narrow function): skip explorers -> Step 2b.
- **Complex** (multi-file/service subsystem, cross-cutting feature, architectural overview): parallel explorers -> Step 2a.
When in doubt, take Simple.

## 2a. Explore (complex)

Split into 2–4 distinct exploration angles and spawn all read-only subagents in one message, each using `references/explorer-prompt.md` with its angle filled in. Then Step 3.

## 2b. Direct explain (simple)

Spawn one read-only subagent using `references/explainer-prompt.md` (without explorer findings). Then Step 4.

## 3. Synthesize (complex)

After all explorers finish, spawn one read-only subagent using `references/explainer-prompt.md` with all explorer findings.

## 4. Present

Present the explainer's output (light clarity/context edits only; do not rewrite). Sections from `references/explainer-prompt.md` (drop unused): Overview, Key Concepts, How It Works, Where Things Live, Gotchas.
