## Opt-in motion

```css
@media (hover: hover) and (pointer: fine) { .box:hover { transform: scale(1.2); } }
@media (prefers-reduced-motion: no-preference) { .box { transition: transform 300ms var(--ease-out, ease-out); } }
```
Rules: build state change first, add motion inside query (never strip motion with global `0.01ms` reset); opacity/color fades stay outside query; JS animations check `matchMedia`. Support: Ch 74, FF 63, Saf 10.1.

## Motion tokens

```css
:root { --ease-out: cubic-bezier(0.23, 1, 0.32, 1); --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1); }
.dropdown { transition: opacity 180ms var(--ease-out); }
```
Rules: never `ease-in` on UI; keep UI transitions <=300ms (press 100–160ms, tooltips/popovers 125–200ms, dropdowns 150–250ms, modals/drawers 200–500ms); never `transition: all`—name properties. Support: universal.

## Transition custom properties (`@property`)

```css
@property --progress { syntax: "<number>"; inherits: true; initial-value: 0; }
.card:focus-within { --progress: 1; }
@media (hover: hover) and (pointer: fine) { .card:hover { --progress: 1; } }
.card .icon { display: inline-block; rotate: calc(var(--progress) * 90deg); }
.card .bar { transform-origin: left; scale: calc(0.25 + var(--progress) * 0.75) 1; }
.card .more { opacity: var(--progress); }
@media (prefers-reduced-motion: no-preference) { .card { transition: --progress 0.3s var(--ease-out, ease-out); } }
```
Rules: `initial-value` required unless syntax is `"*"`; `rotate`/`scale`/`translate` need non-inline box; names are global (keep specific); JS sets variable only, CSS owns easing; also use `<length-percentage>`, `<angle>`. Support: Ch 85, FF 128, Saf 16.4.

## Non-repainting shadow lift

```css
.card { position: relative; isolation: isolate; }
.card::before, .card::after { content: ""; position: absolute; inset: 0; z-index: -1; border-radius: inherit; pointer-events: none; }
.card::before { box-shadow: 0 1px 4px oklch(0.3 0.05 250 / 0.1), 0 2px 10px oklch(0.3 0.05 250 / 0.08); }
.card::after { box-shadow: 0 4px 8px oklch(0.3 0.05 250 / 0.06), 0 12px 32px oklch(0.3 0.05 250 / 0.16); opacity: 0; }
@media (hover: hover) and (pointer: fine) { .card:hover::before { opacity: 0; } .card:hover::after { opacity: 1; } }
@media (prefers-reduced-motion: no-preference) { .card::before, .card::after { transition: opacity 0.3s var(--ease-out, ease-out); } }
```
Rules: `.card` needs its own background; uses both pseudo-elements (don't combine on same element with expanded hit area or stretched card link); for a single small element, transition `box-shadow` directly. Support: universal.

## Cross-document view transitions

```css
@view-transition { navigation: auto; }
```
Rules: include on both pages; default crossfade needs no reduced-motion guard (guard slides). Support: Ch 126, Saf 18.2.

## Sliding active indicator (CSS anchor)

```css
.tabs { anchor-scope: --active; }
.tabs ul { position: relative; display: flex; }
.tabs [aria-current="page"] { anchor-name: --active; }
.tabs ul::after {
  content: ""; position: absolute; position-anchor: --active;
  inset-block-end: 0; inset-inline-start: anchor(start);
  inline-size: anchor-size(inline); block-size: 2px; background: currentColor;
}
@media (prefers-reduced-motion: no-preference) {
  .tabs ul::after { transition: inset-inline-start 0.25s var(--ease-out, ease-out), inline-size 0.25s var(--ease-out, ease-out); }
}
```
Rules: keep `anchor-scope` on component root; `.tabs ul` needs `position: relative`; vertical navs swap to `inset-block-start: anchor(top)` and `block-size: anchor-size(height)`; give active item a second cue (weight/color) as fallback. Support: Ch 131, FF 147 (places, doesn't slide), Saf 26.
