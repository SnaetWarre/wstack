---
name: modernize
description: Bring an old PR up to date and decide if it should still exist. Use when asked to rebase or "modernize" a PR.
---

# Modernize

Adapted from `t3dotgg/tstack` (MIT). Update the idea, not just the branch.

## Rules

- `git fetch` first.
- Never stash/discard dirty working tree changes; if dirty, stop and report.
- Allowed: rebase and update PR branch. Not allowed without explicit permission: merge, close, retarget base, expand scope.
- Force-push only with `--force-with-lease=<branch>:<pre-rebase-head-sha>`.
- Post PR comments only if asked (use `leaving-pr-comments`).

## Assess

1. Record PR URL, state, base, head branch/SHA, author, checks, reviews, and merge base. Read title, body, linked issues, commits, threads, and diff. State the smallest goal in 1 sentence before judging code.
2. Inspect base commits since branch-off and related merged/open PRs. Check: already solved elsewhere? APIs/types/schemas/boundaries changed? Restores old behavior or duplicates paths? Touched code intentionally removed/simplified? Still worth its complexity? (No Git conflicts != current.)

## Verdict (pick before pushing)

- **Modernize**: goal valid, shape right -> rebase, resolve, test, push.
- **Rework**: goal valid, shape wrong -> describe smallest rewrite and stop (unless rework was requested).
- **Close**: superseded, outdated, wrong direction, or not worth it -> cite evidence and stop (never rebase a dead branch or close without permission).

Age alone isn't a reason to close; sunk effort isn't a reason to keep.

## Rebase (Modernize only)

1. Branch at recorded PR head; rebase onto fetched base.
2. Resolve conflicts by PR goal + base's newer rules; stop and reconsider verdict if a conflict reveals product/design disagreement.
3. Check `git range-diff` and final diff: no lost intent, no reverted base changes.
4. Run touched-area checks (and `ship-*-pr`/`ship-pr` proof if present); separate real failures from pre-existing/infra flakes.
5. Push with lease; if lease fails, fetch and re-inspect.

## Report

Start with **Modernize** / **Rework** / **Close** + reason. List relevant base changes, intent conflicts (or none), rebase/push outcome, checks run, remaining decisions + PR link. Separate facts from judgment; note what wasn't checked.
