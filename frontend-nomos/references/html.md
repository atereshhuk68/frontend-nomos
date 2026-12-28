# Semantic HTML & Native Elements

Read when: picking elements, building modals/popovers/accordions/menus. Styling them → `css.md`. Focus/ARIA → `a11y.md`.

Pick element that already does job — native elements ship behavior, keyboard, a11y that custom code must re-implement (and usually breaks: disabled state, form participation, Enter/Space activation).

Decision checklist: (1) Element already does this? (2) Custom version keeps keyboard behavior? (3) Works without mouse? (4) Still makes sense inside form?

```tsx
// Accordion with radio behavior — shared name, zero JS
<details name="faq">...</details>
<details name="faq">...</details>   // opening one closes the siblings
// ⚠ React: open + onToggle fires on mount → guard with a mounted ref

// True modal: <dialog> + showModal() — top-layer, ::backdrop, inert background, Esc, focus return
// Declarative control — no onClick handler needed
<button command="show-modal" commandfor="checkout-dialog">Open</button>
<dialog id="checkout-dialog">...</dialog>
<button command="request-close" commandfor="dlg">✕</button>   // newer close sequence
<dialog closedby="any">   // light dismiss on backdrop click, no handler. Values: any | closerequest | none

// Menus / light popups: popover + popovertarget — light-dismiss, top-layer, zero JS
// Tooltips: popover="hint" — closes only other hints, not the open menu it explains

// Collapsed content that find-in-page reveals automatically
<section hidden="until-found">...</section>
```

- `closedby`, `popover="hint"`: Baseline only since Dec 2026 (Safari 27.3) → keep an explicit close button; without `hint` support the tooltip falls back to `popover="manual"` (no light dismiss).
- `closedby="any"` on touch: Chrome < 154 and Firefox let the backdrop tap reach the element behind.
- Bottom-fixed bar hidden by the on-screen keyboard → `<meta name="viewport" content="width=device-width, initial-scale=1, interactive-widget=resizes-content">`.

## Red flags

| Pattern | Fix |
|---|---|
| `<div onClick>` / `role="button"` | `<button>` |
