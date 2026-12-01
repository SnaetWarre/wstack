## The reset

Use on new projects (in existing projects, adopt rule by rule since `min-width: 0` and font rules change layout).

```css
*, *::before, *::after { box-sizing: border-box; min-width: 0; }
:root {
  interpolate-size: allow-keywords;
  scrollbar-gutter: stable;
  text-wrap: pretty;
  overflow-wrap: break-word;
  font-synthesis: none;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  -webkit-text-size-adjust: 100%;
  -webkit-tap-highlight-color: transparent;
}
body { margin: 0; min-height: 100svh; }
h1, h2, h3, h4 { text-wrap: balance; }
img, svg, video { display: block; max-width: 100%; height: auto; }
input, textarea, select { font-size: max(16px, 1rem); }
button, a, [role="button"] { touch-action: manipulation; }
button, [role="button"] { user-select: none; -webkit-user-select: none; }
```

Rules:
- Load all weights/styles (`font-synthesis: none` stops fake bold).
- Give sized images/icons/avatars in flex rows `flex: none` (preventing `min-width: 0` shrink).
- Every pressable needs `:active` (tap highlight removed). Never disable zoom (`user-scalable=no`/`maximum-scale=1`).
- Never put `user-select: none` on `body` or links. Set `text-wrap: stable` on editable inputs if lines shift while typing.
- `svh` for documents/heroes; `height: 100dvh` for app shells with bottom-pinned UI.
Support: `text-wrap: pretty` (Ch 117, Saf 26); `scrollbar-gutter` (Ch 94, FF 97, Saf 18.2); `interpolate-size` (Ch 129).

## Logical properties

Replace physical `left`/`right`/`top`/`bottom` in spacing, borders, offsets, alignment:
```css
.card { position: relative; padding-inline: 1.5rem; margin-block-end: 2rem; border-inline-start: 4px solid; text-align: start; }
.card .close { position: absolute; inset-block-start: 1rem; inset-inline-end: 1rem; }
```
Rule: 4-value `margin`/`padding`/`inset` stay physical; use `-inline`/`-block`. Support: Ch 87, FF 66, Saf 14.1.

## OKLCH color

Derive hover/tint/alpha via `color-mix(in oklch, ...)` instead of hardcoded hex/`rgba()`:
```css
:root {
  --primary: oklch(55% 0.15 250);
  --primary-hover: color-mix(in oklch, var(--primary), black 15%);
  --primary-subtle: color-mix(in oklch, var(--primary) 12%, transparent);
}
```
Rule: use `none` hue for neutrals (`oklch(98% 0 none)`); hue `0` pulls mixes toward red.

## Light/dark color tokens

```css
:root {
  color-scheme: light dark;
  --background: light-dark(oklch(1 0 none), oklch(0.145 0 none));
  --foreground: light-dark(oklch(0.145 0 none), oklch(0.985 0 none));
}
[data-theme="light"] { color-scheme: light; }
[data-theme="dark"] { color-scheme: dark; }
```
Rules: switch themes via `color-scheme` (never redefine tokens); add `<meta name="color-scheme" content="light dark">`; non-color theme swaps (images) need separate rules. Support: Ch 123, FF 120, Saf 17.5.

## Fluid sizes with `clamp()`

```css
:root {
  --text-body: clamp(1rem, 0.75rem + 1vw, 1.75rem);
  --space-section: clamp(3rem, 1rem + 6vw, 8rem);
}
```
Rules:
- Preferred value must be `rem + vw` (never bare `vw`, which ignores user font size); both bounds in `rem`.
- `slope = (max - min) / (wide - narrow)` (`vw = slope * 100`), `rem = min - slope * narrow`.
- Font sizes: `max <= 2.5 * min` (WCAG 1.4.4 zoom compliance). Put in tokens; don't repeat math in components.

## One fluid scale for type and space

Use for >3 font sizes (replace `100vw` with `100cqi` for container-driven scales):
```css
:root {
  --narrow: 20; --wide: 77.5;
  --size-narrow: 1.125; --size-wide: 1.25;
  --ratio-narrow: 1.2; --ratio-wide: 1.25;
  --fluid: clamp(0rem, (100vw - var(--narrow) * 1rem) / (var(--wide) - var(--narrow)), 1rem);
  --at-narrow: calc(var(--size-narrow) * (1rem - var(--fluid)));
  --at-wide: calc(var(--size-wide) * var(--fluid));
  --step--1: calc(var(--step-0) / var(--ratio-narrow));
  --step-0: calc(var(--at-narrow) + var(--at-wide));
  --step-1: calc(var(--at-narrow) * var(--ratio-narrow) + var(--at-wide) * var(--ratio-wide));
  --step-2: calc(var(--at-narrow) * pow(var(--ratio-narrow), 2) + var(--at-wide) * pow(var(--ratio-wide), 2));
  --step-3: calc(var(--at-narrow) * pow(var(--ratio-narrow), 3) + var(--at-wide) * pow(var(--ratio-wide), 3));
  --step-4: calc(var(--at-narrow) * pow(var(--ratio-narrow), 4) + var(--at-wide) * pow(var(--ratio-wide), 4));
  --space-s: var(--step-0); --space-m: calc(1.5 * var(--step-0));
  --space-l: calc(2 * var(--step-0)); --space-s-l: calc(var(--at-narrow) + 2 * var(--at-wide));
}
```
Rules: inputs must be unitless (Firefox rejects length/length division); change inputs in the rule declaring steps; derive steps <0 from `--step-0` and `--ratio-narrow`; top step must satisfy `(size-wide/size-narrow) * (ratio-wide/ratio-narrow)^n <= 2.5`; never use steep space pairs (`--space-s-l`) for font sizes. Support: Ch 120, FF 118, Saf 15.4 (`pow()`).

## Left out on purpose

Do not add: `* { grid-area: 1/1/1/1 }` or `display: contents` on `div`/sections (breaks breakouts and styled `div`s); `* { text-box: trim-both cap alphabetic }` (shrinks all text blocks—scope to labels only); `text-rendering: optimizeLegibility` (MDN recommends `auto`).
