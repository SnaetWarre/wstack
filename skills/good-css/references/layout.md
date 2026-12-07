## Content grid with breakouts

Replaces `section > .container` wrappers; lets any child sit at `content`, `breakout`, or `full-width`:
```css
.content-grid {
  --gutter: 1.5rem; --content: 64rem; --breakout: 80rem;
  display: grid;
  grid-template-columns:
    [full-width-start] minmax(var(--gutter), 1fr)
    [breakout-start] minmax(0, calc((var(--breakout) - var(--content)) / 2))
    [content-start] min(100% - var(--gutter) * 2, var(--content)) [content-end]
    minmax(0, calc((var(--breakout) - var(--content)) / 2)) [breakout-end]
    minmax(var(--gutter), 1fr) [full-width-end];
}
:is(.content-grid, .full-width) > * { grid-column: content; }
:is(.content-grid, .full-width) > .breakout { grid-column: breakout; }
:is(.content-grid, .full-width) > .full-width { grid-column: full-width; display: grid; grid-template-columns: inherit; }
```
Rules: every child must be placed (unplaced lands in gutter); wrap inline runs in one element; adjust width via `--content`. Without child selectors (StyleX/Tailwind), set `grid-column` on each child.

## Intrinsic grid

```css
.grid { display: grid; gap: 1rem; grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); }
```
Rule: use `auto-fill` instead of `auto-fit` when item count varies (e.g., filtered lists) so cards keep size. Support: Ch 79, FF 76, Saf 11.1.

## Subgrid rows across cards

```css
.cards { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); }
.card { display: grid; grid-row: span 3; grid-template-rows: subgrid; row-gap: 0.5rem; }
```
Rules: `span N` must match card part count; set `row-gap` on `.card` or it inherits parent gap. Support: Ch 117, FF 71, Saf 16.

## Auto-wrapping sidebar

```css
.with-sidebar { display: flex; flex-wrap: wrap; gap: 1rem; }
.sidebar { flex-basis: 20rem; flex-grow: 1; }
.main { flex-basis: 0; flex-grow: 999; min-inline-size: 50%; }
```
Rules: tune wrap point via `min-inline-size`; drop `flex-basis` for content-sized sidebar; sticky sidebar needs `align-self: start`; bare `img`/`video` side needs `align-items: start` on container. Support: Ch 84, FF 63, Saf 14.1.

## Container queries & `cqi` units

```css
.slot { container-type: inline-size; }
.card h2 { font-size: clamp(1.25rem, 1rem + 2cqi, 2rem); }
@container (width > 30rem) { .card { display: grid; grid-template-columns: 12rem 1fr; } }
```
Rules: container must be an ancestor (never self, never shrink-to-fit, never also a subgrid); `cqi` falls back to viewport with no container ancestor; never register `cqi` tokens with `@property` (computes once on `:root`). Support: Ch 105, FF 110, Saf 16.

## Stack layers with grid

```css
.stack { display: grid; }
.stack > * { grid-area: 1 / 1; }
.stack > .title { place-self: center; }
.stack > .badge { place-self: start end; }
```
Rules: later DOM child paints on top (`z-index` only to override); keep `position: absolute` if a layer must not affect container size.

## Safe alignment

```css
.tabs { display: flex; overflow-x: auto; justify-content: safe center; }
```
Rules: works on all `align-*`/`justify-*`/`place-*` (auto margins in flex are an older safe fallback). Support: Ch 115, FF 63, Saf 17.6.

## `overflow: clip` over `hidden`

```css
.hero { overflow-x: clip; }
```
Rules: apply to the overflowing element (not `html`/`body`); keep `hidden`/`auto` for script-scrolled or `resize` elements. Support: Ch 90, FF 81, Saf 16.
