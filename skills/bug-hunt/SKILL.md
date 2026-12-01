---
name: bug-hunt
description: Hunt verified bugs across the codebase, fix each in its own T3 thread, ship via ship-pr, and merge on green CI.
disable-model-invocation: true
triggers:
  - user
argument-hint: "[min bugs, default 7] [optional focus area]"
---

# Bug hunt

Arguments: `$ARGUMENTS` (number = min bugs, default 7; other text = focus area). Find real, reproduced issues with clean fixes across backend/frontend/middleware; ship each in its own T3 thread via `ship-pr` and merge when CI is green.

## 1. Hunt (no search subagents)

- Read project docs (`README`, `docs/codebase-map.md`, `CLAUDE.md`/`AGENTS.md`) and recent `git log` to prioritize new code.
- Start with high-impact paths: data writes, race/timing flow, undo, startup/migrations, replication/failover, imports/exports, then UI.
- Run `npm test` and Playwright (`npm run build && node scripts/validation/run.mjs`) early to focus on untested paths.
- High-yield areas: concurrent/stale screens (two laptops, queued clicks), startup code bypassing replicated writes, undo edge sequences, client/server sort ties, rapid double-presses, real-world files (Excel ANSI CSV, short rows, accents), Excel exports.
- Skip style nits, speculative security issues without a realistic attacker, and documented intentional behavior.

## 2. Verify before counting

Reproduce every bug and record exact repro + actual vs expected output:
- **DB/server**: small `.mts` script outside repo importing `server/db.ts` with temp `DATA_PATH` and `NODE_ENV=test` (`node --import tsx`).
- **HTTP**: build, seed with `node --import tsx scripts/seed-test-db.mjs --scenario=live --data-path=$PWD/.test-data/<name>`, run `dist-server/server/index.js` on a spare port (`CLUSTER_ENABLED=false BACKUP_ENABLED=false`), test via `curl`.
- **UI**: headless Playwright (temp probe in `scripts/validation/`, delete after; never open visible windows).
- Track and kill servers by PID (never `pkill -f`/`pgrep -f`); clean up `.test-data/<name>`.

## 3. Fix (one T3 thread per bug)

Call `t3_thread_launch` with `workspaceStrategy: {"type":"worktree","baseRef":"main","branch":"fix/<slug>","startFromOrigin":false}` and a self-contained `message` containing: bug, verified repro + actual/expected, intended fix/scope, regression test, and these rules:
- Already in its own worktree; don't create another.
- Use `ship-pr` with repo PR template; call `link_pull_request` after creating PR.
- Lint/format with `oxlint`/`oxfmt` (`npm run lint`, `npm run format`), never ESLint/Prettier. Run `npm test`, `npm run check`, and `npm run test:e2e` for critical flows.
- Follow host attribution rules. Dutch user-facing text. No left accent borders.
- Headless GUI only; `unset ELECTRON_RUN_AS_NODE` before Electron; no `pkill -f`.
- Merge only when all required checks pass and `mergeStateStatus == CLEAN` (`gh pr merge --squash --delete-branch`). Rebase on `origin/main` on conflicts and re-check.
- If two bugs touch the same file, note it in both prompts to keep diffs isolated.

## 4. Report

List each bug, verification, thread, and PR/merge state. State plainly which threads are running or failed; never claim an unobserved merge.
