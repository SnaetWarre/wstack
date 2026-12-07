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

Use the repo template when present. Write the title, body, commit messages, and your final report with the `unslop` skill. Open the description with the problem the way the user met it, in one or two sentences, then the approach; never lead with a list of changed files or functions. Then the visible result, validation, and material risks or follow-ups. Use a small diagram only when it makes a non-obvious flow easier to review. Put measurements and evidence directly in the PR and keep claims tied to what was actually verified.

### ClickUp ticket

When the work comes from a ClickUp ticket (the user gave a ClickUp task link or ID), link the two both ways:

- Put the ticket link on the first line of the PR body: `ClickUp: <ticket URL>`.
- After the PR exists, read the ticket's comments (`clickup_get_task_comments`, plus threaded replies where `reply_count > 0`) and its linked PRs (`clickup_get_task` with `include: ["git_links"]`). If the PR URL appears in none of them, post a comment on the ticket (`clickup_create_comment`) with the bare PR URL and one line on what it covers. Don't post it twice.
- If the ticket names a different repo from the current checkout, work in that repo.
- If the ClickUp tools are missing or fail, say so in the report and leave the ticket link in the PR anyway.

Create or update the PR with `gh` or the available native GitHub action. On GitHub, use `gh pr create` or `gh pr edit` with `--body-file` and repeated `--attach` flags for temporary screenshots. Put local image references such as `![Before](./before.png)` in the body file so `gh` replaces them with uploaded asset URLs in place. If an attachment command partly fails, inspect the PR before retrying to avoid duplicate uploads. Open a real PR, not a draft, so review bots run. Open the resulting PR and check its title, body, base/head, and image links.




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
