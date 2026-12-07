## Focus ring with `:focus-visible`

```css
:focus-visible { outline: max(2px, 0.08em) solid currentColor; outline-offset: 0.25em; }
```
Rules: never `outline: none`; on filled buttons match outline to button bg if `currentColor` fails contrast; if using `box-shadow` for focus rings keep `outline-color: transparent` for forced-colors mode. Support: Ch 86, FF 85, Saf 15.4.

## Guarded `:hover`

```css
@media (hover: hover) and (pointer: fine) { .button:hover { background: var(--primary-hover); } }
```
Rules: write full query (Tailwind v4 `hover:` only checks `(hover: hover)`); pair with `:active` for touch. Support: Ch 38, FF 64, Saf 9.

## Press feedback

```css
.button:active { transform: scale(0.97); }
@media (prefers-reduced-motion: no-preference) { .button { transition: transform 160ms var(--ease-out, ease-out); } }
```
Rules: scale 0.95–0.98; required since reset removes tap highlight; JS feedback listens on `pointerdown`, not `click`. Support: universal.

## Expanded 44px hit area

```css
.icon-button { position: relative; }
.icon-button::after { content: ""; position: absolute; inset: min(0px, (100% - 44px) / 2); }
```
Rules: `overflow: hidden`/`clip` on button cuts hit area; `<input>` lacks pseudo-elements (wrap in `<label>`). Support: Ch 87, FF 66, Saf 14.1.

## Stretched card link

```html
<article class="card"><h3><a class="card-link" href="/reports/q3">Quarterly report</a></h3><p>Revenue grew.</p><button type="button">Save</button></article>
```
```css
.card { position: relative; }
.card-link::after { content: ""; position: absolute; inset: 0; }
.card-link:focus-visible { outline: 2px solid transparent; }
.card:has(.card-link:focus-visible) { outline: 2px solid currentColor; outline-offset: 2px; }
.card :is(button, a:not(.card-link)) { position: relative; z-index: 1; }
```
Rules: no positioned ancestors between `.card` and `.card-link`; use full `2px solid transparent` (Safari ignores `outline-color` alone); text under overlay is unselectable; put guarded hover on `.card:hover`. Support: Ch 105, FF 121, Saf 15.4.

## `:has()` parent & page state

```css
article:has(img) { grid-column: span 2; }
h2:has(+ p) { margin-block-end: 0; }
form:has(:focus-visible) { background: var(--surface-raised); }
html { scrollbar-gutter: stable; }
html:has(dialog:modal) { overflow: hidden; }
```
Rules: `:modal` matches `showModal()` only; keep `scrollbar-gutter: stable`; `:has()` cannot nest inside `:has()`. Support: Ch 105, FF 121, Saf 15.4.

## Inline validation (`:user-invalid`)

```css
input:user-invalid { border-color: var(--danger); }
input:user-valid { border-color: var(--success); }
```
Rules: pair color with text/icon; still validate server-side. Support: Ch 119, FF 88, Saf 16.5.

## Auto-growing textarea

```css
textarea { field-sizing: content; min-height: 3lh; max-height: 12lh; resize: none; }
```
To animate height: wrap in `<div class="field"><textarea></textarea></div>` with `.field { box-sizing: content-box; overflow: clip; }` + reduced-motion-guarded `transition: height 0.2s var(--ease-out, ease-out)` and sync via `new ResizeObserver(([e]) => { ta.parentElement.style.height = `${e.borderBoxSize[0].blockSize}px`; }).observe(ta)`.
Rules: bound with `min-height`/`max-height` (no fixed `height`); put border/bg on `.field`, leave textarea bare; keep `.field` `content-box`; no fallback needed. Support: Ch 123, Saf 26.2, FF 152.
