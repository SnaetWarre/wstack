# Create a note

Save a titled note from browser or CLI, cancel a draft, and confirm persistence from a second view.

## Sub-features
- `create-open`: blank editor from browser entry points.
- `create-save`: persists title and body.
- `create-cancel`: discards unfinished browser draft.
- `create-cli`: creates same note shape from terminal.

## How to get to it (user POV)
- Toolbar `New note` button | press `n` outside editable fields | `notes create --title <title> --body <body>`.

## Driving it with control-notes
Preconditions: Notes healthy at `http://127.0.0.1:4173`; no note titled `Release checklist`; `control-notes doctor` matches URL & disposable data dir.

- **Open**: `control-notes browser click --role button --name "New note"` -> `Note editor` form opens, focus in `Title`.
- **Fill**: `control-notes browser fill --role textbox --name "Title" --value "Release checklist"` and `... --name "Body" --value "Tag and publish"` -> `Save note` enabled.
- **Save**: `control-notes browser click --role button --name "Save note"` -> `Note saved` status; heading `Release checklist`.
- **Persist**: `control-notes browser click --role link --name "All notes"` then `... --name "Release checklist"` -> both saved values visible.
- **Cancel**: open `New note`, fill `Title` with `Discard me`, click `Cancel` -> returns to list without `Discard me`.
- **CLI**: `control-notes cli -- notes create --title "CLI note" --body "Created from terminal" --format json` -> exit 0, JSON has ID + title.
- **Proof**: from `All notes`, run `control-notes browser snapshot --aria --path artifacts/create-note/list.aria.txt` and `control-notes browser screenshot --path artifacts/create-note/list.png` -> both show `Release checklist` and `CLI note`.

## Gotchas
- `n` inside a textbox types `n`.
- Titles trim on save — assert rendered title.
- Save toast alone is not proof; reopen from list.
- Delete `Release checklist` and `CLI note` in cleanup; keep artifacts.
