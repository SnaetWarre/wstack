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

PR link, observed merge commit on base, proof run, review findings + disposition, and decisions made.
