# Performance

Read when: LCP, CLS, INP, images, fonts, third-party scripts, bundle size / CI gate, prefetch / prerender, profiling or trace numbers, memory leaks. React re-render cost → `react.md` (Render Boundaries). Replaceable libs → `javascript.md` (Ship less JS). `:has()` restyle cost → `css.md`. High-frequency streams → `realtime.md`.

```tsx
// LCP: fetchpriority="high" on above-fold images
<img src="hero.webp" fetchpriority="high" alt="" />

// Never lazy-load above-fold images — adds ~360ms delay
// sizes="auto" with srcset — browser determines sizes for lazy-loaded images
<img srcset="..." sizes="auto" loading="lazy" />
```

- `fetchpriority="high"` on the one real LCP image; everything high = nothing prioritised.
- Never LCP candidates in Chromium: `opacity: 0` elements (don't fade in the hero), full-viewport images, inline `<svg>`.
- The LCP element varies per visit: on phones a cookie banner or promo overlay often *becomes* it → test several viewports with the banner shown and dismissed; group field data by element (`web-vitals` attribution build).

## CLS — reproduce first, then fix

Lab runs never scroll, so shifts from lazy images far down or script-inserted content only show in the field. Only tap / click / key excuses a shift (`hadRecentInput`); **scrolling does not**.

1. Reproduce at the bad template + viewport (e.g. 390×844), clean cache: load → scroll → wait 3 s. Collect `layout-shift` entries (`value`, `hadRecentInput`, `sources` with `previousRect` / `currentRect`).
2. The trace names what *moved*; find what *grew* above it.
3. Test each fix under identical conditions, one change at a time; check computed style first (cached CSS = you measured the old page). Not reproducible → say so, don't ship a guess.

| Fix (late image in empty wrapper) | CLS |
|---|---|
| `aspect-ratio` injected late by a script | 0.237 — same as no fix, the jump only moves earlier |
| `min-height: 180px` | 0.061 — passes the threshold, links still jump 89px |
| `aspect-ratio: 4 / 3` in the page stylesheet, or `width` / `height` on `<img>` | 0 |

- DevTools CSS overrides apply from page load → they make a late-injected fix look perfect.
- Font swap: match the fallback with `size-adjust` + `ascent-override` / `descent-override` / `line-gap-override` (Safari 27.3+ too).

## Above-the-fold personalisation / A/B scripts — `blocking="render"`

```html
<script src="/recent-search.js" async blocking="render"></script> <!-- parser continues, first paint waits -->
```

- For a tiny script that reads `localStorage` and fills server-sent markup. Its whole run time is added to FCP + LCP.
- Block lifts at the first `await` → `fetch()` data is not waited for. Useless in client-rendered SPAs.
- Baseline since Dec 2026 (Chrome 105, Safari 18.2, Firefox 162); older browsers just shift.

## INP — which part is slow?

Input delay (main thread busy) + processing (handlers) + presentation delay (restyle / paint).

- High presentation delay with fast handlers → style invalidation, usually broad `:has()` → `css.md`.
- `async` GTM still executes on the main thread: triggers and variables run inside each click. Suspicious: > 60 tags / triggers / variables, > 40 ms of GTM work per click. Delete dead tags, read each `{{macro}}` once into a local, push static values to `dataLayer` instead of Custom JS.
- Chat / analytics widgets: load on `requestIdleCallback(load, { timeout })` (fallback `setTimeout`: Safari lacks it); load immediately if the user clicks the launcher.
- P75 can stay green while every fifth view breaks → also watch P90, and segment by country.

## Bundle regressions (CI gate)

- Agent-extracted module + barrel export (`@/shared/lib/utils`) → +153 KiB on a page from 7 KiB of new code; review missed it. Import from the module file, not the barrel — type-only imports included.
- Gate eager client JS/CSS per route in CI. Baseline = **PR merge-base, built in the same job** (base + head in two worktrees, `fetch-depth: 0`). "Latest green main" artifact → false failures (43% on branches 20+ commits behind) → people ignore the gate.
- Next.js 16.4+: `next analyze` exports routes/chunks/modules; `bundle-gate` (`snapshot` → `diff`, per-route limits like `+10%, <= 300 KiB`) builds on it. Analyzer always measures a Turbopack build; still experimental.

## Speculation rules (prerender: Chromium only; prefetch: + Safari 27.3)

```html
<script type="speculationrules">
{ "prefetch":  [{ "where": { "href_matches": "/*" }, "eagerness": "eager" }],
  "prerender": [{ "where": { "and": [{ "href_matches": "/*" }, { "not": { "href_matches": "/logout" } }] },
                  "eagerness": "moderate" }] }
</script>
```

- Prefetch = HTML only (cheap). Prerender = whole page **runs its JS** → exclude state-changing URLs (logout, cart); return 503 server-side on `Sec-Purpose: prefetch;prerender` for must-never URLs.
- Guard analytics: `document.prerendering` → track on `prerenderingchange`.
- Defaults: URL lists `immediate`, document rules `conservative`. `eager`/`moderate` keep only 2 prerenders (FIFO).
- Fails silently (bad JSON, skipped rules → no error) — check DevTools / Polypane.

## Measuring — traces lie

Same instrumentation on both sides of a comparison, or measure with DevTools closed:

- Timeline stack collection: timers look 6–26× costlier. Invalidation tracking: DOM inserts ~21×.
- CDP `Runtime.enable`: errors ~7×, `console.log(obj)` ~13× → agents skip it; use User Timing marks.
- `DOM.getDocument({depth:-1})` before the timed run: DOM insertion ~5× → snapshot after profiling.
- `Network.emulateNetworkConditions` splits bandwidth evenly (hides priority wins) and latency is a floor (hides server savings).
- DevTools CPU throttling skips workers. Playwright `page.route()` disables HTTP cache + bfcache even with plain `continue()`.

## Memory leaks — common patterns

- Module-level `new Error(...)` constant pins the init-time stack forever (14 MB from one constant) → create errors where thrown.
- Global listener per component instance (`visibilitychange` per timestamp) → one shared listener + `Set` of callbacks, `subscribe()` returns unsubscribe.
- Third-party widget/iframe SDK registries retain detached DOM → call SDK `.destroy()` on unmount.
- Portaled dropdowns on `document.body` escaping parent unmount; closures capturing whole `arguments`.
- Agent workflow: Chrome DevTools MCP (`--memoryDebugging=true`) → heap snapshot → compare → retaining paths to GC roots.
