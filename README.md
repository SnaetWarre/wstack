# wstack

Token-lean agent skills for Claude Code, Codex, and Devin. Uses [T3 Code](https://github.com/pingdotgg/t3code) features when available, falling back to native tools.

## Skills

| Group | Skill | Trigger | What it does |
|---|---|---|---|
| Shipping | `ship-pr` | "make a PR" | Turns a change into a PR with proof (before/after screenshots, GIFs, timings) and waits for CI. Repo `ship-*-pr` wins. |
| Shipping | `independent-review` | (auto) | Read-only second review for `ship-pr` when no host review command exists. |
| Shipping | `full-send` | "full send" | Ships a change through merge unattended. |
| Shipping | `full-stop` | "full stop" | Same as `full-send`, stopping at a green open PR. |
| Shipping | `takeover` | "take over" | Finishes someone else's PR, branch, or thread while preserving credit. |
| Shipping | `modernize` | "modernize" | Rebases a stale PR and judges whether it should still exist. |
| Shipping | `leaving-pr-comments` | (auto) | Attributes and formats GitHub comments posted by an agent. |
| Shipping | `review-swarm` | `/review-swarm <PR> [device]`, "irl test this PR" | Reviews a PR with parallel DeepSeek V4.1 Flash agents and posts one verified review. When the PR needs it, also tests on a real device, fixes what fails, and stops at a green PR. |
| Shipping | `bug-hunt` | `/bug-hunt [count] [focus]` | Hunts, proves, and fixes real bugs in separate PRs. |
| Writing | `deletion-principles` | (auto) | Biases every change toward deletion and minimal diffs. |
| Writing | `diagnosing-bugs` | "diagnose", "debug this" | Reproduction-first debugging loop for hard bugs and perf regressions. |
| Writing | `frontend-design` | "design", "mock up" | Intentional UI design with mockup approval before code edits. |
| Writing | `good-css` | (auto) | Modern CSS replacing breakpoint ladders, extra wrappers, and scripts. |
| Understanding | `how` | `/how` | Explains how a subsystem works or where new code fits. |
| Understanding | `why` | `/why` | Traces historical rationale across git, tickets, chat, docs, and telemetry with citations. |
| Understanding | `teach` | `/teach` | Combines `how` and `why` into one plain explanation. |
| Understanding | `swarm` | `/swarm <question>` | Investigates a question with parallel DeepSeek V4.1 Flash workers on separate angles, then one strong pass that checks their claims. |
| Testing | `create-verification-skill` | `/create-verification-skill` | Builds a project-local user-POV verification skill and feature map. |
| Testing | `maintain-verification-skill` | `/maintain-verification-skill` | Audits and fixes a project's verification skill in one PR. |
| Prose | `unslop` | (auto), `/unslop` | Strips AI writing patterns from user-facing text. |
| Prose | `humanizer` | `/humanizer` | Rewrites AI-sounding prose into natural human writing. |
| Prose | `bro` | `/bro` | Restates the last answer in plain words. |

`(auto)` loads automatically when relevant; `/name` runs when invoked. Dependencies: `full-send`/`bug-hunt`/`modernize`/`takeover` -> `ship-pr` -> `independent-review`; `full-stop` -> `full-send`; `review-swarm` -> `leaving-pr-comments` + `independent-review` (finding format) + `full-stop` (IRL test); `takeover`/`modernize` -> `leaving-pr-comments`; `teach` -> `how` + `why`.

## Install

Plugin manifests support Claude Code, Codex, Devin, and open Agent Plugins (exposed as `/wstack:<skill>`). Use symlink install for bare names.

- **Devin**: `devin plugins install SnaetWarre/wstack` (or `devin plugins install --local ~/wstack`)
- **Claude Code**: `/plugin marketplace add SnaetWarre/wstack` then `/plugin install wstack@wstack`
- **Codex**: `codex plugin marketplace add SnaetWarre/wstack` then `codex plugin add wstack@wstack`
- **Symlinks**:
  ```bash
  git clone https://github.com/SnaetWarre/wstack ~/wstack
  ~/wstack/install.sh                        # Claude Code
  ~/wstack/install.sh ~/.agents/skills       # Codex / open agent skills
  ~/wstack/install.sh ~/.config/devin/skills # Devin (without plugin)
  ```
  (`install.sh` skips non-symlink directories; `git pull` updates all linked machines. Or `cp -R ~/wstack/skills/* ~/.claude/skills/`.)

## Requirements

- Authenticated [`gh`](https://cli.github.com) for PR skills.
- MCP servers (issue tracker, chat, docs, telemetry) for `why`.

## Credits & License

- `takeover`, `modernize`, `leaving-pr-comments`, and `skills/ship-pr/scripts/pr-wait` (`pr-wait.LICENSE`): adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).
- `deletion-principles`: combines pstack principles.
- `humanizer`: [blader/humanizer](https://github.com/blader/humanizer) by Siqi Chen (MIT, `skills/humanizer/LICENSE`).
- `frontend-design`: based on Anthropic's [frontend-design](https://github.com/anthropics/skills) (Apache 2.0, `skills/frontend-design/LICENSE.txt`).
- Everything else: [MIT](LICENSE).
