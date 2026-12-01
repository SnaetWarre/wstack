# Search notes

Find notes by title or body, open a result, and distinguish empty results from broken search.

## Sub-features
- `search-open`: open from toolbar or `/`.
- `search-match`: title and body matches without mutating data.
- `search-open-result`: open result in editor.
- `search-empty`: explicit empty state on miss.
- `search-clear`: clears query, restores recent notes.
- `search-cli`: matching notes from terminal.

## How to get to it (user POV)
- Toolbar `Search` button | press `/` outside editable fields | `notes search <query>`.

## Driving it with control-notes
Preconditions: Notes healthy at `http://127.0.0.1:4173`; seeded `Quarterly plan` (body `Draft budget`) and `Grocery list`; `control-notes doctor` matches URL & data dir.

- **Toolbar**: `control-notes browser click --role button --name "Search"` -> `Search notes` dialog opens, focus in searchbox.
- **Keyboard**: close dialog, focus page, `control-notes browser press --key "/"` -> dialog opens, no `/` typed.
- **Title match**: `control-notes browser fill --role searchbox --name "Search notes" --value "quarterly"` -> results show `Quarterly plan`, not `Grocery list`.
- **Body match**: fill `budget` -> `Quarterly plan` visible with body excerpt.
- **Open result**: `control-notes browser click --role link --name "Quarterly plan"` -> dialog closes, editor heading `Quarterly plan`.
- **Empty**: reopen search, fill `volcano` -> `No matching notes` status appears.
- **Clear**: `control-notes browser click --role button --name "Clear search"` -> searchbox empty, `Recent notes` restored.
- **CLI match / miss**: `control-notes cli -- notes search "quarterly" --format json` -> exit 0, 1 result (`Quarterly plan`); `"volcano"` -> exit 0, `[]`.
- **Proof**: capture populated results via `control-notes browser snapshot --aria --path artifacts/search/results.aria.txt` and `control-notes browser screenshot --path artifacts/search/results.png`.

## Gotchas
- `/` inside editor/searchbox inserts text.
- Debounced results — wait for list or empty status, never fixed sleep.
- Archived notes excluded unless `Include archived` is on.
- Use `--format json` for stable CLI assertions; reopen search after opening a result.
