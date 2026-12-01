## Long text: wrap, truncate, or clamp

```css
:root { overflow-wrap: break-word; }
.name { white-space: nowrap; overflow: clip; text-overflow: ellipsis; }
.excerpt { display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; overflow: clip; }
```
Rules:
- Apply truncation directly to the text element (not a flex/grid container); every ancestor flex item needs `min-inline-size: 0` (reset covers it).
- Clamp requires all 4 declarations; put padding on a wrapper (next line bleeds into bottom padding).
- Use `break-word` on `:root`, not `anywhere` (collapses intrinsic width); use `overflow-wrap: anywhere` on auto-layout table cells.
- Only truncate text available in full elsewhere.
Support: universal (`overflow: hidden` fallback if Firefox + `clip` untested); `anywhere` Ch 80, FF 65, Saf 15.4.

## Image box for arbitrary uploads

```css
.thumb { inline-size: 100%; block-size: auto; aspect-ratio: 16 / 9; object-fit: cover; background-color: var(--surface-muted, oklch(0.9 0 none)); }
.avatar { flex: none; inline-size: 3.5rem; block-size: 3.5rem; border-radius: 50%; object-fit: cover; outline: 1px solid light-dark(oklch(0 0 none / 0.1), oklch(1 0 none / 0.1)); outline-offset: -1px; }
```
Rules: keep one axis `auto`; `object-fit` needs both sizes or a ratio (`contain` for logos/products, `object-position` to shift crop); omit `background-color` on transparent images; fixed flex images need both dimensions; in Safari a broken `<img>` ignores `aspect-ratio` (put ratio on wrapper + `100%`/`100%` on `img` if layout stability matters); `light-dark()` requires `color-scheme`.
Support: `aspect-ratio` Ch 88, FF 89, Saf 15; rounded `outline` Ch 94, FF 88, Saf 16.4; `light-dark()` Ch 123, FF 120, Saf 17.5.

## Tabular numbers

```css
.price, td, time { font-variant-numeric: tabular-nums; }
```
Rules: don't set globally (proportional reads better in prose); requires font support. Support: Ch 52, FF 34, Saf 9.1.

## Optically centered labels with `text-box`

```css
.button { display: inline-block; padding: 0.75rem 1.25rem; text-box: trim-both cap alphabetic; }
.button-with-icon { display: inline-flex; align-items: center; gap: 0.5rem; padding: 0.75rem 1.25rem; }
.button-with-icon > span { text-box: trim-both cap alphabetic; }
```
Rules: doesn't work on flex/grid containers (put on inner `span`); reduces total height (increase padding to compensate); single-line labels only; never on `*`; no fallback needed. Support: Ch 133, FF 154, Saf 18.2.

## Text-sized icons

```css
.with-icon { display: inline-flex; align-items: baseline; gap: 0.5em; }
.with-icon > svg { flex: none; block-size: 1cap; inline-size: auto; }
.notice { display: flex; align-items: start; gap: 0.5em; }
.notice > svg { flex: none; inline-size: 1em; block-size: 1lh; }
```
Rules: never size icons in `px`; keep `flex: none`; SVG needs `viewBox`; bump to e.g. `1.2cap` if icon set has internal padding; never `align-items: center` on wrapping labels (OK with `text-box` single-line labels). Support: `cap` Ch 118, FF 97, Saf 17.2; `lh` Ch 109, FF 120, Saf 16.4.
