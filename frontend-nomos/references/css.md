# CSS

Read when: layout, selectors, positioning tooltips/popovers, animating dialogs, theming, custom selects, grid, masonry, slow `:has()`, `@layer`, replacing JS with CSS, browser support, choosing a styling approach. Element behavior → `html.md`. User-controlled CSS → `security.md`. Contrast → `a11y.md`.

## Browser primitives over JS

CSS does more — browser does the work; drop the React state + handlers. Gotchas for starred (★) items in sections below.

```
// ★ :has() — parent state toggling, no JS classList
// ★ container queries — replaces ResizeObserver; @container (width > 40em) {}
//   + container-name for scoping (name-only containers, no size cost)
// ★ style queries — @container style(--variant: outline)
// ★ anchor positioning — tooltip placement with zero JS
// ★ view transitions
// scroll-driven animations — replaces JS scroll listeners (Baseline Oct 2026)
// linear(0, 1.15 50%, 0.97 78%, 1) — springs / overshoot, no JS library; numbers multiply the distance travelled
// animation-timeline: view() + animation-range — reveal on scroll (wrap in @supports)
// scroll-snap + scroll-marker-group + ::scroll-button() + ::scroll-marker — carousel, no JS
// scrollbar-gutter: stable — no JS scrollbar width calc
// light-dark(lightVal, darkVal) — no @media color-scheme duplication
// :has(#toggle:checked) + color-scheme — dark mode without Context/re-render (persist with tiny JS)
// text-wrap: balance / pretty — no JS text balancing
// @starting-style — animate elements entering display:block (dialogs, popovers)
// align-content: center — single-child centering without flexbox/grid
// ★ appearance: base-select + ::picker(select) + <selectedcontent> — customizable native select
```

```css
/* In-n-out animation: 3-state system (3→2→1 source order) */
dialog {
  transition:
    1s opacity,
    1s display allow-discrete,
    1s overlay allow-discrete;
  &:not(:open) {
    opacity: 0;
  }
  &:open {
    opacity: 1;
  }
  @starting-style {
    &:open {
      opacity: 0;
    }
  } /* must be last */
}

/* Name-only container scoping — no build, no specificity boost */
ds-card {
  container-name: ds-card;
}
@container ds-card {
  .title {
    /* scoped */
  }
}
```

In-n-out details:

- Exit animates in Chrome / Safari; Firefox closes instantly. `overlay` is Chromium-only. Nothing breaks without support → delete `setTimeout` / `transitionend` code whose only job is to delay `close()`.
- Backdrop: `dialog[open]::backdrop`. Nesting `&[open]` inside `dialog::backdrop {}` matches nothing.
- `linear()` overshoot: on `translate` / `scale` / `rotate`; `opacity` clamps and hides it. Give `opacity` its own easing. Edge overshoot gets clipped by `overflow`. Off under `prefers-reduced-motion`.

## Replacing JS with CSS — one owner

- CSS owns presentation derived from size or DOM structure; JS owns app state and async. Migrating → delete the observer, the class and every selector using it, else two breakpoints disagree.
- Compare Recalculate Style before / after with production-size data; a smaller diff is not a faster page.

## `:has()` — cost and specificity

Cost = what the rule *styles*, not its specificity. On any class change below the anchor Chromium restyles all targets, even if the match didn't flip; one rule ending in `*` widens every such rule. Shopify: ~7,700 of 9,300 elements restyled per tap; writing the state as an attribute → mobile INP −20%.

```css
/* ❌ */ body:has(.menu-open) .card {}      main:has(section.active) *  {}
/* ✅ */ body[data-menu-open] .card {}      .field:has(> :invalid) {}
```

1. Sibling can carry the state? `input:checked + label`. 2. Platform can? `:focus-within`, `details[open]`. 3. Code that changes state can write an attribute? 4. Only then `:has()`: smallest anchor, style the anchor itself, no trailing `*`, no generic `.active` / `.open` inside.

- Diagnose: slow taps, fast handlers → Performance → Recalculate Style → **Elements affected** (6× CPU throttle).
- The argument adds specificity: `.card:has(img) p` (0-1-2) beats `.comment p` → `.card:has(> img) > p`.

## Container queries — gotchas

- `@media` = page layout, preferences, device; `@container` = any component used in more than one place.
- A container can't query itself → `container-type` on a wrapper.
- `container-type` on a content-sized element (inline-block, `fit-content`, non-stretched flex item) → width 0. `container-type: size` without a height → height 0.
- It creates a block formatting context: margins stop collapsing.
- `@container (min-width: var(--bp))` never works.
- Fluid type in components: `clamp(1rem, .5rem + 3cqi, 2rem)`, not `vw`.

## Cascade layers

- Order once, weakest first: `@layer vendors, base, layout, components, pages, helpers;`. Layer order beats specificity.
- **Unlayered beats layered**: new code in `@layer` next to unlayered legacy → legacy wins every conflict. Layer both or neither. `!important` reverses the order.
- Third-party CSS: `@import url("x.css") layer(vendors)`; `<link>` can't be layered.

## Anchor positioning — failure modes

Syntax (`anchor-name` → `position-anchor` + `position-area` + `position-try-fallbacks: flip-block, flip-inline`) is table stakes. What bites:

- Any `position` **or `transform`** on ancestor breaks anchor link → wrap in `display: contents` or move tip so no transformed ancestor intervenes.
- Anchor must lay out BEFORE positioned element — DOM order matters; `z-index` can't fix DOM-order issues.
- Safe centering: `margin: auto` with `anchor-center`, not manual `calc()`.

## View Transitions — the close-interception gotcha

Animating dialog close needs hook *before* close:

- `'close'` fires **after** dialog left top layer — too late to animate. Intercept `'request-close'` (or `cancel` for Esc) → `preventDefault()` → `document.startViewTransition(() => dialog.close())`.
- Mutation must happen synchronously INSIDE `startViewTransition` callback — that's what gets captured.
- Top-layer elements can't pair as element-level transitions → animate on `::view-transition-old/new(root)`, `object-fit: cover`.
- Cross-document: `@view-transition { navigation: auto }` (`<meta>` deprecated); 4-second render timeout skips transition; `<link rel="expect" blocking="render">` holds paint for hero image.
- Suppress own CSS transition while VT active, else double animation.
- Cross-document is Baseline since Dec 2026 (Firefox 162). List → detail morph without per-item names: `[id] { view-transition-name: attr(id type(<custom-ident>)); }`; put the `id` on the inline text, not the full-width heading. Typed `attr()` has narrower support → still navigates, just doesn't morph.
- `element.startViewTransition()` (Chrome 147+) keeps the rest of the page interactive; it throws where missing → check `'startViewTransition' in Element.prototype`. Modals: use `document`, they live in the top layer.
- Wrap in `@media (prefers-reduced-motion: no-preference)`.

## Style queries — string vs numeric matching

```css
/* ⚠ style(--n: 3) is STRING matching — calc is never evaluated: calc(6/2) does NOT match "3" */
@container style(--n = 3) { /* = for numeric comparison */ }
```

Typed custom properties unlock numeric form: `@property --n { syntax: '<length>'; inherits: false }` — validated, animatable, measurable. Also: `container-type` applies *style* containment, silently scopes counters.

## Layout gotchas

- `1fr` = `minmax(auto, 1fr)`: long URL / `<pre>` blows the track → `minmax(0, 1fr)`, plus `min-inline-size: 0; overflow-wrap: anywhere` on items.
- `repeat(auto-fit, …)` stretches the few items left; `auto-fill` keeps their size → catalogs and search results use `auto-fill`. Safe minimum: `minmax(min(240px, 100%), 1fr)`.
- Fixed `span 2` in a one-column grid creates an implicit column and overflows → gate it with a container query.
- A non-rectangular `grid-template-areas` is dropped entirely, no warning.
- `subgrid` does nothing unless item declares `grid-row: span N` (or `grid-column: span N`) — card with no span has nothing to subgrid into.
- Root scroller theft: `height: 100vh; overflow: auto` wrapper (or `overflow-x: hidden` on html/body) becomes scroller → loses scroll restoration, keyboard scroll, mobile toolbar collapse. Fix: `min-height: 100svh` + `overflow-x: clip`.
- Viewport units: default `svh`; `dvh` resizes mid-scroll as mobile toolbars animate. `field-sizing: content` auto-sizes form controls.

## Customizable select — rule-discard gotcha

Browsers not knowing `::picker()` discard **entire rule** containing `appearance: base-select` — isolate that declaration in own block. Opt behind `@media (hover: hover) and (pointer: fine)`; fallback = `appearance: none` + arrow `background-image`.

## Grid Lanes (native masonry)

Masonry is Grid with independent lanes: keep `repeat()`, `minmax()`, `gap`, spans; change only `display`.

```css
.masonry {
  display: grid-lanes;
  grid-template-columns: repeat(auto-fill, minmax(14rem, 1fr));
  gap: 1rem;
}
.featured { grid-column: span 2; }
```

- Tracks on columns → waterfall (vertical stacking). Tracks on rows → brick layout.
- Browser places each item in the shortest lane; no height math. Explicitly placed/spanning items go first, then auto-placed.
- `fit-tolerance` (Safari 27.2+; renamed from `flow-tolerance`): `0` = always shortest lane (tightest); `1em` (default) = lanes within 1em tie, source order wins; `infinite` = strongly prefers source order.
- Safari 26.4+ only; other engines in progress; spec is Editor's Draft. Obsolete syntax: `display: masonry`, `display: inline masonry`, `grid-template-rows: masonry`.
- Visual order ≠ DOM order → `a11y.md`. `reading-flow` is the future fix.
- Fallback: plain `display: grid` base, upgraded inside `@supports (display: grid-lanes)` — pattern not from source, verify once other engines ship.

## Not Baseline yet (checked against MDN data, Dec 2026)

Chrome + Safari 27.3, no stable Firefox: `@function`, `if()`, `corner-shape` (squircle / bevel / notch / scoop). Customizable select: Chrome + Safari 27, Firefox behind a flag. `inherit()`: Safari 27.3 only. Safari 27.3 shipped 2026-12-14 → most Safari users don't have it yet.

Chromium only:

| Feature | What it does |
|---|---|
| `border-shape` | Custom border geometry |
| Anchored container queries | Style by whether anchored element flipped to fallback |
| Scroll-triggered animations | Animation starts at a scroll point |
| `reading-flow` / `reading-order` | Tab order follows visual layout |
| `interpolate-size` / `calc-size()` | Animate to/from `auto` |
| Gap decorations (`rule`, `row-rule`, `column-rule`) | Lines between grid cells |
| Scroll-state container queries | Style when sticky is stuck / container can scroll |

- Guard every one with `@supports`; the fallback path must be complete without them.

## CSS architecture choice (2026)

Decide by where styling work happens (build vs runtime) and what ships to the browser. Static or zero-runtime wins for performance-sensitive UI; measure in DevTools before blaming the styling layer.

| Approach | How it works | Limits |
|---|---|---|
| Native CSS | Custom properties, nesting, cascade layers, container queries, `@scope` | Team owns naming and organisation conventions |
| CSS Modules | Build-time scoped class names, zero runtime; dynamic values via custom properties | No built-in tokens or variants |
| Tailwind (v4; + shadcn/ui) | Utilities in markup; build emits CSS for detected classes | Long markup; class names must be full strings, never assembled at runtime |
| Runtime CSS-in-JS (Emotion, styled-components) | Styles injected while JS runs | JS overhead; styled-components in maintenance mode since 2025 — red flag for new projects |
| Zero-runtime CSS-in-JS (vanilla-extract, Linaria, Panda CSS) | TS-authored, extracted at build, typed variants | Compile-time limits on dynamic selectors / media queries |

- Small content site → native CSS. Component-based app → CSS Modules. Fast-moving product → Tailwind. Large typed design system → vanilla-extract. Existing runtime CSS-in-JS → keep unless migration clearly pays.
- Always: account for SSR and FOUC, centralise design tokens, define explicit component variants.

**Tailwind v3 → v4**: `npx @tailwindcss/upgrade` renames classes but misses four visual changes, no build error. After it, check on screen:

| Silent change | Fix |
|---|---|
| `bg-opacity-50` not generated → solid colour | `bg-brand-500/50` |
| Focus ring = `currentColor` → white ring on white-text buttons | `focus:ring-3 focus:ring-blue-500/50` |
| Buttons lose `cursor: pointer` | `cursor-pointer` |
| Placeholder = text colour at 50% | `placeholder:text-gray-400` |

Also: `bg-[--brand]` → `bg-(--brand)` (old form compiles to invalid CSS). Needs Safari 16.4 / Chrome 111 / Firefox 128. No Sass / Less.

## Dark mode

- Declare `color-scheme` in `<head>` / CSS, never from late JS. `light-dark()` and dark system colours do nothing without it.
- Safari 27.3 can auto-darken (user opt-in) light sites that declare nothing. `color-scheme: light dark` + own styles = untouched; `light only` = opt out. Not detectable from JS.

## Micro-UX details

- `font-variant-numeric: tabular-nums` — counters/dashboards stop width jitter per digit.
- Concentric rounding: `outer = inner + gap` — nested radii look intentional.
- Transitions interruptible, keyframe animations not — use transitions for interaction feedback.
- Tooltip delay asymmetry: `transition-delay` only in hover-in rule so hover-out instant (rule on base selector makes exit inherit delay).

## Bidirectional text

Directionality is content-level: `dir="auto"`, `<bdi>` in markup. CSS `unicode-bidi` never fixes copy/paste or text extraction.
