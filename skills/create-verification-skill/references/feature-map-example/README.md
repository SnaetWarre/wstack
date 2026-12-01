# Notes verification map

Maintained source for verifying user-facing Notes behavior. Read this index, then run the matching feature recipe.

## Baseline preconditions
- Launch Notes at `http://127.0.0.1:4173` with `NOTES_DATA_DIR=/tmp/notes-verify-$RUN_ID` (never reuse an existing instance).
- Seed notes: `Quarterly plan` and `Grocery list`. Put `control-notes` and `notes` on `PATH`.
- `control-notes doctor` must confirm expected URL, data dir, and build revision.

## Conventions
- Start from baseline state unless preconditions state otherwise; restore seeded data after mutations (keep proof artifacts).
- Prefer ARIA roles/names over CSS selectors; treat commands verbatim.
- Browser via `control-notes browser`; CLI via `control-notes cli -- <cmd>`.

## Proof & skips
- Capture action + resulting state: UI = ARIA snapshot + screenshot (app identity visible); CLI = command, stdout, stderr, exit code; mutations = read-only second view.
- Tag artifacts with feature ID + entry point. Report unreachable paths with attempted command + unmet precondition (never mark verified via another path).

## Feature entry contract
H1 title + 1-sentence behavior, then 4 H2s in order: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>` (`Preconditions:` + labeled action/command/result bullets), `Gotchas`. User paths and observable proof only — no implementation details.

## Features
- [Create a note](./create-note.md) — browser/CLI create, cancel, persistence, cleanup.
- [Search notes](./search.md) — toolbar, keyboard, CLI search; match, empty, clear.
