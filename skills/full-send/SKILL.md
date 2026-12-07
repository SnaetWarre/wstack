---
name: full-send
description: Take a change all the way to a merged PR unattended. Use when the user says "full send".
---

# Full send

Unattended run to a merged PR.

## Ship skill

Use the repo's `ship-*-pr` skill (or skill replacing `ship-pr`) if present; otherwise `ship-pr`. Run in `full-send` mode (or apply `ship-pr`'s "Modes" section if the repo skill lacks one).

## Permissions

Grants permission to:
- merge once all ship-skill merge checks pass;
- force-push this task's branch with `--force-with-lease` after rebase;
- run the app, browser, or captures for proof without asking.

Does **not** cover actions outside the repo (prod, deploy, release, deleting data, someone else's branch) — ask per `ship-pr`.

## Report

The PR link (and the ClickUp ticket link when there is one, with whether you posted the PR there), the merge commit you saw on the base branch, how you proved the change, review findings and what you did with them, and each decision you made on the user's behalf.
