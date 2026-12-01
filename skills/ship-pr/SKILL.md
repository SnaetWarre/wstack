---
name: ship-pr
description: Ship an authorized change as a reviewable PR with evidence and CI checks. Repo-specific `ship-*-pr` skills override this.
---

# Ship PR

If the repo has a `ship-*-pr` skill, use it instead.

Ship in the current checkout with one agent on a normal Git branch (never a worktree). Follow repo instructions; preserve unrelated changes; stage only task files.

## Modes (`full-send` / `full-stop`)

In both modes nobody is watching; ending a turn without an active PR watch stops the work.

- **Full send**: ship through merge (the request grants merge permission).
- **Full stop**: stop once all merge checks pass; note in the report that base can move before merge.
- **Default**: merge/deploy only if authorized by the user or repo instructions.
- Stay active until merged, ready (`full-stop`), or blocked.
- Ask only when blocked: cannot prove the change, non-task CI failure, action outside repo (prod, release, someone else's branch, data deletion), ambiguous request with divergent outcomes, or superseded by another PR. Use the host question tool (`AskUserQuestion`, `request_user_input`, etc.) with PR link, blocker, and options (your pick first). If unavailable or unanswered, leave PR open/unmerged and open the final message with the question.
- Decide everything else yourself and list each decision in the report.

## Prepare

1. Design changes require user mockup approval first (`frontend-design`); otherwise show the design and wait.
2. `git fetch`; inspect status, branch, base, diff, existing PR, and PR template. Reuse existing branch/PR. Use `modernize` for stale PRs, `takeover` for someone else's.
3. Keep the diff minimal: fix the real case; list extra guards/tests/edge cases as 1-line follow-ups.
4. Run checks exercising real user paths; record exact commands/results (distinguish local, CI, deploy).
5. Review diff for scope, secrets, noise, and `git diff --check`; make a focused commit.
6. Run a fresh second review of `origin/<base>...HEAD`: use host review (`/code-review high origin/<base>...HEAD` in Claude Code, `codex review --base origin/<base>` in Codex) or `independent-review`. Verify findings against code, fix real ones, re-test, and re-review (max 3 rounds). Explain any unfixed finding in 1 line in the PR.
7. Push branch; follow host commit/PR attribution rules (omit if optional).

## Evidence (when needed)

Store captures/measurements in one temp dir outside the checkout (`mktemp -d "${TMPDIR:-/tmp}/ship-pr.XXXXXX"`). Upload as PR attachments; delete only that temp dir after verifying the PR. Never commit evidence files. Skip screenshots/benchmarks that add no clarity.

- **UI changes**: capture matching base/head states (same route, data, viewport, scroll, interaction; include narrow viewport for responsive changes; avoid stealing focus). Show before/after together with scenario; verify rendering. If upload is unavailable, note it instead of committing files.
- **Motion / timing / streaming / recovery**: record matching base/head clips under the same scenario and convert to short, focused inline-sized GIFs (e.g., `ffmpeg`), not raw video. Always include both before and after GIFs (unless it's a brand-new surface with no prior state).
- **Callouts**: on base and head screenshots, draw 1–3 numbered red rings over changed elements (in Playwright, top-layer popover over `boundingBox()`, screenshot, remove), verify placement, and add 1 short line per number under the table.
- **Performance**: benchmark base and head on the same machine, build mode, data, workload, warm-up, and sample count (prefer >=5 runs for short benchmarks). Report metric, units, base, head, delta, spread, command, env, revisions, and correctness checks. Treat within-noise deltas as inconclusive.

## Open / update PR

Use repo template if present; apply `unslop` to title, body, commits, and report. Lead with the user-facing problem (1–2 sentences) and approach (never a file list), then visible result, validation, evidence, and risks/follow-ups. Add a small diagram only for non-obvious flows.

Use `gh pr create`/`gh pr edit` (or native GitHub tool) with `--body-file` and `--attach` for temp screenshots/GIFs referenced as `![Before](./before.png)` / `![After](./after.gif)`. Inspect before retrying partial attachment failures to avoid duplicates. Open a real PR (not draft) so review bots run; verify title, body, base/head, and image links.

## CI and reviews

Wait without polling loops:
- **T3 Code**: call `watch_pull_request` and end turn; on wake, verify required checks and `gh pr view <n> --json mergeStateStatus`. Call `unwatch_pull_request` before stopping for any non-merge reason.
- **Other hosts**: run `<this-skill-dir>/scripts/pr-wait` (`--until ready` for Greptile/Macroscope repos, else `--until green`) via host monitor/background runner. On exit 1, handle the reported blocker (failing checks, conflicts, or review threads) before restarting; also restart after pushing or resuming. For repos without CI, rely on local proof and merge-state checks.
- Know late-arriving required checks before calling CI green. If a wake needs no action, end turn silently (never say "still waiting").

On check failure, read `gh run view --log-failed`, distinguish code failures from infra flakes, fix in-scope issues, push, and re-wait. Act only on checks/comments newer than the latest push. Verify every human/bot review comment against code; fix real findings and reply to the rest using `leaving-pr-comments`.

## Merge

Merge only with clear permission (`full-send` or explicit approval) when all hold on latest commit:
- Required checks green and `mergeStateStatus == CLEAN`.
- Proof covers every diff change.
- Review bots finished; no unresolved human change requests.
- `git fetch && git rev-list --count HEAD..origin/<base>` is `0` (otherwise update branch and re-wait CI).

Use the repo's merge method (check recent merged PRs); never `--admin` or bypass. Confirm with `gh pr view <n> --json state,mergeCommit` and report the observed merge commit.

Final report: PR link, merge commit (or actual PR state), proof run, and decisions made.
