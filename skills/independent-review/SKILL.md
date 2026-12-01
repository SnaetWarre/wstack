---
name: independent-review
description: Read-only diff review before opening/updating a PR when no host-native review command exists.
---

# Independent review

Read-only: never edit files, commit, comment, or change branches.

## Input

Expect: base ref/range, user goal/request, proof already run. If base is missing, use upstream default branch. If goal is missing, infer from commits/PR body and mark uncertain.

## Steps

1. Read applicable repo instructions (e.g., `AGENTS.md`).
2. Run `git merge-base HEAD <base>`, then inspect `git diff <merge-base>..HEAD` plus surrounding code, tests, and call sites.
3. Check separately:
   - **Defects**: correctness, security, data loss, real perf or maintainability regressions introduced by this diff.
   - **Intent**: missing/wrong requested behavior or unrequested material behavior.
4. Confirm every finding in code. Skip speculation, pre-existing issues, intentional changes, and tool-handled style nits.

## Report

Order findings by severity (`P0` blocker, `P1` urgent, `P2` normal, `P3` minor):

`[P1] Imperative title - path/to/file:line`

Follow with 1 short paragraph (scenario + evidence) tagged `defect` or `intent`.

If none, write `No findings.` End with material test gaps/residual risks (or state none).
