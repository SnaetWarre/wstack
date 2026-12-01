## Native scroll carousel

```css
.carousel {
  display: flex; gap: 1rem; overflow-x: auto;
  scroll-snap-type: x mandatory; scroll-padding-inline: 1.5rem; padding-inline: 1.5rem;
  overscroll-behavior-x: contain; scrollbar-width: none;
}
.carousel > * { flex: none; scroll-snap-align: start; }
@media (prefers-reduced-motion: no-preference) { .carousel { scroll-behavior: smooth; } }
```
For arrow buttons (`data-carousel-dir="-1|1"`): multiply by `getComputedStyle(c).direction === "rtl" ? -1 : 1`, call `c.scrollBy({ left: sign * dir * cardWidth })`, and disable prev/next via passive `scroll` listener checking `Math.abs(c.scrollLeft)` vs `c.scrollWidth - c.clientWidth`.
Rules: never move slides with `transform` or hijack wheel/touch; match `scroll-padding-inline` to `padding-inline`; use JS arrows until FF/Saf support `::scroll-button()`.

## Scrollable body between fixed header & footer

```css
.panel { display: flex; flex-direction: column; max-block-size: 80dvh; }
.panel-body { flex: 1; overflow-y: auto; overscroll-behavior: contain; scrollbar-gutter: stable; }
.panel-wrap { flex: 1; min-block-size: 0; display: flex; flex-direction: column; }
```
Rules: `.panel` needs a height/max-block-size; `.panel-wrap` only when wrapping intermediate elements; fixed-height header/footer needs `flex: none`; never add `min-height: 0` globally to the reset. Support: `scrollbar-gutter` Ch 94/FF 97/Saf 18.2; `overscroll-behavior` Ch 63/FF 59/Saf 16; `dvh` Ch 108/FF 101/Saf 15.4.

## Overflow-only edge fade (scroll timeline)

```css
@keyframes overflowing { from, to { --fade: 2rem; } }
.scroller {
  --fade: 0px; overflow-x: auto;
  animation: overflowing linear; animation-timeline: scroll(self inline);
  mask-image: linear-gradient(to right, transparent, #000 var(--fade), #000 calc(100% - var(--fade)), transparent);
}
```
For per-side fading (only fade edges with remaining content): register `@property --fade-start` and `--fade-end` (`syntax: "<length>"; inherits: false; initial-value: 0px;`), keyframe `from { 0px / 2rem }`, `10%, 90% { 2rem / 2rem }`, `to { 2rem / 0px }`, and use them in `mask-image`.
Rules: `animation-timeline` must follow `animation`; declare default outside keyframes; no fallback needed. Support: Ch 115, Saf 26 (FF Nightly).

## Anchor targets clearing sticky header

```css
html { scroll-padding-block-start: 5rem; }
@media (prefers-reduced-motion: no-preference) { html { scroll-behavior: smooth; } }
```
Rules: keep `scroll-padding-block-start` outside reduced-motion query; share a custom property with header height. Support: Ch 69, FF 68, Saf 14.1.

## Desktop rubber-band suppression

```css
html { overscroll-behavior-y: none; }
@media (any-pointer: coarse) { html { overscroll-behavior-y: auto; } }
```
Rules: set on `html`; use `-y` (never `-x`, which breaks swipe-back); give inner scroll containers `overscroll-behavior: contain` (never `touchmove` `preventDefault()`).

## Safe-area notch insets

Add `viewport-fit=cover` to `<meta name="viewport">`, then:
```css
.app-header { padding-block-start: env(safe-area-inset-top, 0px); }
.bottom-bar { padding-block-end: env(safe-area-inset-bottom, 0px); }
.sheet { padding-block-end: calc(1rem + env(safe-area-inset-bottom, 0px)); }
```
Rules: `viewport-fit=cover` is required; always pass `0px` fallback inside `calc()`; normal flow content needs none. Support: Ch 69, FF 65, Saf 11.1.
