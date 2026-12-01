---
name: good-css
description: Modern CSS replacing breakpoint ladders, wrapper elements, and JS. Apply whenever writing, editing, or reviewing CSS, Tailwind, StyleX, CSS-in-JS, or UI styling.
---

# Good CSS

Prefer self-adapting CSS declarations over breakpoints, and CSS features over JS (use JS only for progressive enhancement). Express each technique in the project's styling system (CSS, Tailwind utilities/arbitrary properties, StyleX)—never fall back to breakpoints when a shorthand is missing.

## Universal rules

- Use logical properties (`inline`/`block`) over physical (`left`/`right`/`top`/`bottom`). In Tailwind: `mbs-`, `pe-`, `inset-bs-` (Tailwind <4.2: arbitrary properties like `[margin-block-start:theme(spacing.4)]`); never `mt-`/`pr-`/`top-`.
- Colors in `oklch()` (`none` hue for neutrals); derive hover/tint/alpha via `color-mix(in oklch, ...)`.
- Fluid screen-scaling sizes in one `clamp()` token.
- Wrap every `:hover` in `@media (hover: hover) and (pointer: fine)`.
- Focus via `:focus-visible` + `outline`; never `outline: none`.
- Every pressable element gets `:active`.
- Wrap movement/scale transitions in `@media (prefers-reduced-motion: no-preference)`; name properties (never `all`); never `ease-in`.
- Use `overflow: clip` for clipping; reserve `overflow: hidden` for script-scrolled containers.

## References (read only matching rows before writing)

| File | Read before writing |
| --- | --- |
| `references/foundations.md` | reset/base CSS, color tokens, dark mode, type/spacing scale |
| `references/layout.md` | page container, card grid, subgrid alignment, sidebar, container queries, overlapping layers, centered overflow |
| `references/spacing-and-shape.md` | section spacing, stacks, auto-margin push, nested radii |
| `references/text-and-media.md` | dynamic/CMS text or images, icon+label alignment, optical centering, tabular numbers |
| `references/interaction.md` | focus/hover/active states, small tap targets, clickable cards, form validation, auto-growing textarea, `:has()`, scroll lock |
| `references/motion.md` | easing/duration tokens, state-driven custom properties, hover shadows, view transitions, active tab indicator |
| `references/show-and-hide.md` | dialog, popover, dropdown menu, accordion |
| `references/scroll-and-viewport.md` | carousel, horizontal overflow, scroll shadows, sticky header anchors, desktop/mobile app shell |

## Avoid (see `references/foundations.md`)

Never use `text-box` trim on `*`, `text-rendering: optimizeLegibility`, or resets setting `display: contents` / shared grid cell on `*`.

## Browser support & motion

Check each entry's `Support:` line against project targets and flag gaps to the user. If Emil Kowalski's motion skills (`animate`, `review-animations`, `improve-animations`, `find-animation-opportunities`, `mobile-native`) are installed, defer motion decisions/values to them; otherwise follow entries as written without adding extra motion.
