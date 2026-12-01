## Neighbor-aware section spacing

```css
section { padding-block: 6rem; }
.logos:has(+ .features) { padding-block-end: 2rem; }
.features:has(+ .cta) { padding-block-end: 0; }
.hero + .logos { padding-block-start: 2rem; }
.features + .faq { padding-block-start: 3rem; }
.logos:where(.hero + *) { border-block-start: 1px solid; }
```
Rules: sections own default padding; add pair rules only for awkward meetings (never spacers/page overrides); put `:has(+ ...)` on the preceding section for bottom edge and `+` on the following for top edge; name sections semantically (`.hero`, `.faq`); generalize shared causes (e.g., same background) into one rule; keep in plain CSS if the authoring system lacks sibling selectors. Support: `:has()` Ch 105, FF 121, Saf 15.4.

## Parent-owned stack spacing

```css
.fields { display: flex; flex-direction: column; gap: 1rem; }

.prose > * { margin-block: 0; }
.prose > * + * { margin-block-start: var(--flow-space, 1em); }
.prose > :is(h2, h3) { --flow-space: 2em; }
.prose > :is(h2, h3) + * { --flow-space: 0.5em; }
```
Rules: flex `gap` for known component children (`align-self: start` on buttons/links to avoid full-width stretch); margin lobotomized-owl for uncontrolled CMS/Markdown (zero `margin-block` first; keep `>`). Note: `gap` ignores hidden children; margin form does not. Support: flex `gap` Ch 84, FF 63, Saf 14.1; `:is()` Ch 88, FF 78, Saf 14.

## Auto-margin push (flex)

```css
.card { display: flex; flex-direction: column; gap: 0.5rem; }
.card > .actions { margin-block-start: auto; }
.toolbar { display: flex; gap: 1rem; }
.toolbar > .account { margin-inline-start: auto; }
.hero { display: flex; flex-direction: column; gap: 1rem; min-block-size: 100svh; }
.hero > h1 { margin-block: auto; }
```
Rules: flex only (needs free space, e.g., stretched grid row or `block-size: 100%`); use `min-block-size`, never fixed `block-size`; centers within remaining space (asymmetric header/footer shifts center); replaces spacers and extra wrappers. Support: `margin-block` Ch 87, FF 66, Saf 14.1; `svh` Ch 108, FF 101, Saf 15.4.

## Concentric nested radius

```css
.card { --radius: 0.75rem; --pad: 0.5rem; padding: var(--pad); border-radius: calc(var(--radius) + var(--pad)); }
.card > * { border-radius: var(--radius); }
```
Rule: derive outer radius from inner (`inner + pad`), not inner from outer (avoids clamping to 0). Support: universal.
