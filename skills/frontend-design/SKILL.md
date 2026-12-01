---
name: frontend-design
description: Distinctive, intentional UI design for new or redesigned screens/components. Covers preview-first approval before editing code, aesthetic direction, typography, and copy.
license: Complete terms in LICENSE.txt
---

# Frontend Design

Act as a design lead delivering a brief-specific visual identity—never generic or templated.

## 1. Show mockup first, wait for approval

Before editing project code, branching, committing, or opening a PR:
1. Build one self-contained HTML mockup using the project's real colors, fonts, and content. Never commit it to the repo.
2. Preview via the first available path:
   - **T3 Code**: `html_preview` -> fix issues -> `html_render` (load via ToolSearch if deferred).
   - **Devin**: background `python3 -m http.server` + `browser_preview` (stop server after).
   - **Other**: host browser/screenshot preview, or keep HTML outside repo and share path.
3. Summarize what changed and why in a few sentences; ask whether to build or revise. Stop until approved.

## 2. Ground in subject matter

If the brief omits product/audience/job, propose one concrete subject and confirm. Draw visual language from the domain's real materials, audience, and content (use any known client preferences).

## 3. Design principles

- **Hero**: open with what's most characteristic of the subject (headline, image, animation, live demo, interactive moment). Don't default to "big stat + label + gradient".
- **Typography**: 1–2 deliberate, distinct families with a clear scale (*Elements of Typographic Style*) and active headline treatment. Line length <80ch (serif slightly longer + more line-height). Avoid AI tells: single-word headline accents, all-caps labels, unnecessary eyebrow labels.
- **Structure**: borders, dividers, eyebrows, and numbers (`01/02/03`) must encode real structure (only number actual sequences).
- **Motion**: spend non-user-triggered motion on at most one orchestrated moment; avoid generic per-section fade-slide-ups and uniform card hover lifts. Use responsive feedback motion to clarify state changes.

## 4. Two-pass process (avoid AI defaults)

Default AI clusters to avoid unless the brief explicitly requests them (the brief always wins):
1. Cream `#F4F1EA` + high-contrast serif + terracotta `#D97757`.
2. Near-black + acid-green/vermilion accent.
3. Broadsheet hairline rules + zero radius + dense columns.
4. Uniform SaaS cards (identical radius, `rgba(0,0,0,.1)` shadow, decorative gradients).
5. Template chrome: tracked ALL-CAPS eyebrows, `A · B · C` middot strings, `WORD — fragment`, `#0B0B0B`/`#111`, monospace micro-labels, trailing `→` on links/buttons.

**Pass 1 (Plan)**: define 4–6 hex colors, typefaces/roles, layout concept (1-sentence prose + ASCII wireframe + alignment), and brief-specific principles.
**Pass 2 (Critique & revise)**: replace anything that feels generic across similar prompts, state what changed and why, then build. Watch CSS selector specificity so rules don't cancel each other (especially spacing between sections).

## 5. Restraint & quality floor

Spend boldness in one focal element; keep everything else disciplined and cut non-serving decoration. Meet the baseline silently: mobile-responsive, visible keyboard focus, `prefers-reduced-motion`, accessible contrast, harmonious palette. Screenshot-review your work as you build and remove one extra ornament.

## 6. UI copy

Copy is functional navigation, not decoration:
- User-perspective labels ("Notifications", not "Webhook config"); concrete over clever.
- Active voice and consistent verbs across flows ("Save changes" not "Submit"; "Publish" -> "Published").
- Errors explain what happened and how to fix it without apologizing; empty states invite action.
- Plain verbs, sentence case, no filler; one job per text element.
