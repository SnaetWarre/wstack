## Enter/exit transitions from `display: none`

```css
dialog, [popover] {
  opacity: 0;
  transition: opacity 0.2s var(--ease-out, ease-out), translate 0.2s var(--ease-out, ease-out), display 0.2s allow-discrete, overlay 0.2s allow-discrete;
}
dialog::backdrop {
  opacity: 0;
  transition: opacity 0.2s var(--ease-out, ease-out), display 0.2s allow-discrete, overlay 0.2s allow-discrete;
}
dialog[open], dialog[open]::backdrop { opacity: 1; }
[popover]:popover-open { opacity: 1; }
@starting-style { dialog[open], [popover]:popover-open, dialog[open]::backdrop { opacity: 0; } }
@media (prefers-reduced-motion: no-preference) {
  dialog, [popover] { translate: 0 0.5rem; }
  dialog[open] { translate: 0 0; }
  [popover]:popover-open { translate: 0 0; }
  @starting-style { dialog[open], [popover]:popover-open { translate: 0 0.5rem; } }
}
```
Rules: `@starting-style` must come after open-state rule; if scaling, start from `scale(0.95)` (never `0`); animate `::backdrop` identically; keep `[popover]:popover-open` in its own rule outside `@starting-style` so unknown selector doesn't drop `dialog[open]`; no fallback needed. Support: both directions Ch 117; entry only Saf 27/FF 129.

## Anchored popover

```html
<button popovertarget="menu">Options</button>
<div id="menu" popover><button>Rename</button><button>Delete</button></div>
```
```css
@supports (position-area: block-end) {
  [popover] {
    margin: 0; margin-block-start: 0.5rem;
    position-area: block-end span-inline-end;
    position-try-fallbacks: flip-block, flip-inline, flip-block flip-inline;
  }
}
```
Rules: use `span-*` (not `center`, which breaks flips); `margin-block-start` flips with popover; scripted open needs `menu.showPopover({ source: button })`; no fallback needed. Support: Ch 133, FF 147, Saf 26.

## Animated `<details>` accordion

```css
:root { interpolate-size: allow-keywords; }
details::details-content { height: 0; overflow: clip; }
details[open]::details-content { height: auto; }
@media (prefers-reduced-motion: no-preference) {
  details::details-content { transition: height 0.3s var(--ease-out, ease-out), content-visibility 0.3s allow-discrete; }
}
```
Rules: put padding on inner wrapper (not `::details-content`); share `name` across sibling `<details>` for exclusive open; hide marker with `summary { list-style: none; }` + `summary::-webkit-details-marker { display: none; }`; no fallback needed. Support: `::details-content` Ch 131, Saf 18.4, FF 143; `interpolate-size` Ch 129.

## `clip-path` panel reveal

```css
.menu { clip-path: inset(0 -3rem 100%); visibility: hidden; }
.menu.is-open { clip-path: inset(0 -3rem -3rem); visibility: visible; }
@media (prefers-reduced-motion: no-preference) {
  .menu { transition: clip-path 0.25s var(--ease-out, ease-out), visibility 0.25s; }
}
```
Rules: negative inset must exceed shadow blur + offset; for overlaid panels only (in-flow panels leave gaps—use `<details>` accordion); add `round <radius>` inside `inset()` if clipping rounded corners. Support: universal.
