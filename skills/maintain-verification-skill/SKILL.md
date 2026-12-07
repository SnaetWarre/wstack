---
name: maintain-verification-skill
description: Audit and update a project's verification skill and feature map via parallel source checks and a live pass, shipping at most one PR of proven fixes.
disable-model-invocation: true
triggers:
  - user
---

# Maintain a verification skill

Upkeep loop for `/create-verification-skill` outputs: verify every feature file against source and live execution.

## Outcomes (pick and state one)

- **clean**: full source + live coverage; nothing to ship (no branch/PR).
- **changed**: one PR with proven doc, harness, or map fixes.
- **blocked**: incomplete coverage or unsafe to ship; state exact blocker.

## Edit scope

Edit only the verification skill's directory (`SKILL.md`, `features/`, owned scripts). Never edit product code: map/app mismatch is either doc drift (fix map) or product bug (report, don't hide in docs).

## Pass

0. **Locate target**: find project verification skill (usually `.claude/skills/verify-*/`, linked from `.agents/skills/`). Multiple -> ask; none -> stop and point to `/create-verification-skill`.
1. **Index hygiene**: reconcile `features/README.md` with sibling files (missing/extra/duplicate/dead entries).
2. **Source wave**: spawn one read-only subagent per feature file in parallel (no driving, no edits). Each returns: feature summary, source entry points, likely drift with citations (or none), and 1 concise live recipe.
3. **Reconcile**: merge overlapping recipes into minimal app states; spot-check cited drift; check recent git churn for unmapped user-facing surfaces (require concrete source path).
4. **Live pass** (required even if source looks clean): coordinator drives every feature at least once using the skill's launch model. Hold three invariants:
   1. Run `doctor` before first drive, on each fresh session, and after any failed drive; reset/relaunch if UI is wedged on a healthy process.
   2. Verify captured evidence survives cleanup at its named path.
   3. Clean up every drive's residue even after failures (for shared instances, clean residue only).
   Fix doctor/skill drift in scope and retry once before calling `blocked`. Mark unreachable features `verified-unreachable` with concrete prerequisite + route attempted (unlisted prerequisite = drift). Re-drive any harness fix live before shipping; final teardown runs after the last re-proof (preserving evidence).
5. **Triage**: wrong user-POV doc -> fix drift; working feature harness can't drive -> fix harness (executable script + documented invocation); broken app -> report product bug outside PR.
6. **Ship or stop**: for `changed`, re-read all edited files and open one PR; for `clean`/`blocked`, no PR and report coverage honestly. Keep scratch run notes outside git.
