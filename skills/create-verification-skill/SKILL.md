---
name: create-verification-skill
description: Generate a project-local verification skill driving the real app like a user. Use for /create-verification-skill or when a repo lacks scripted end-to-end proof.
disable-model-invocation: true
triggers:
  - user
---

# Create a verification skill

Generate `.claude/skills/verify-<app>/` (symlinked at `.agents/skills/verify-<app>`) so future agents reading cold can launch, drive, prove, and clean up the app.

## 1. Interview the repo (ask user only what's unobservable)

- **Surface**: web UI, CLI/TUI, desktop, API, mobile, library (pick primary, note rest).
- **Run**: repo's documented dev command, ports, env vars, seed data, auth.
- **Drive**: existing harnesses first (Playwright/Cypress, expect, PTY, curl, debug port), else CDP/headless browser, tmux/PTY, or HTTP.
- **Observe**: screenshots, transcripts, responses, logs, exit codes, DB state.
- **Off-screen**: GUIs/browsers must run headless/offscreen/hidden workspace; document exact flags.
- **Known lessons**: incorporate `CLAUDE.md`, `AGENTS.md`, and memory launch gotchas (env vars to unset, processes not to kill).
- **Isolation**: whether parallel instances work (ports/dirs/profiles); if not, explicitly forbid double-driving.

Fix (or report) broken build/startup before generating. Temporary missing non-essential startup assets may be scaffolded clearly and removed in cleanup.

## 2. Generate `.claude/skills/verify-<app>/SKILL.md`

Include YAML frontmatter (`name: verify-<app>`, `description` naming app, surface, and trigger) and concrete sections (no placeholders):
- **Launch**: exact start command, readiness signal (log/port/prompt), teardown. Short-lived CLIs: build once, run each drive in isolated PTY/tmux.
- **Doctor**: read-only health check (process up, right build, owned port, valid auth) run first when anything looks off.
- **Drive**: real repo selectors/commands (prefer ARIA, data attributes, prompts, routes over coordinates/tab order).
- **Evidence**: capture paths and proof rules — real user paths (not internal setters), action + resulting state + side effects (files/DB/network), mocks only at production external boundaries. Verify dry-run/test modes actually skip side effects.
- **Cleanup**: kill only PIDs you started (never by process name); remove scratch state while preserving evidence at its named path.
- **Helpers**: any bundled script must be executable with exact invocation shown.

## 3. Seed feature map

Create `.claude/skills/verify-<app>/features/README.md` + 3–5 top user-facing feature files matching [`references/feature-map-example/`](references/feature-map-example/), each with H2s: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, `Gotchas`.

## 4. Prove end-to-end & link

Execute the generated skill once: launch -> doctor -> drive 1 mapped feature -> capture evidence -> clean up -> verify evidence survived cleanup. Run cleanup after failed iterations too. Fix anything that breaks.

Link for Codex: `mkdir -p .agents/skills && ln -s ../../.claude/skills/verify-<app> .agents/skills/verify-<app>`.

## 5. Handoff

Point user to `/maintain-verification-skill` for upkeep (suggest cadence only if asked).
