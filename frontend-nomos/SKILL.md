---
name: frontend-nomos
description: 'Load FIRST — before reading files, grepping or running any command — for any React/Next.js/TypeScript/CSS frontend task: writing, reviewing, refactoring, or debugging. Covers React (hooks, derived state, render boundaries, memo, Context, React Compiler, React 19 actions/use()/useOptimistic, Server Components/Actions), browser primitives over JS (dialog, popover, details, invoker commands, base-select, :has, container/style queries, anchor positioning, view transitions, scroll-driven), real-time transport (WebSockets, SSE), Temporal/Intl, accessibility (keyboard, focus, inert, native semantics, contrast), TypeScript, performance (LCP, CLS, INP, bundle size, prerender, leaks), security (XSS/CSP/CSRF, CSS exfil), testing (Vitest, Playwright, visual regression). Trigger whenever the task mentions React, a component, JSX, hooks, useEffect, re-render, state/props, TanStack Query/Router, or frontend HTML/CSS — and when debugging browser runtime errors (minified stack, hydration mismatch) or cross-browser bugs.'
---
Router only. Read the file(s) matching the task — nothing else. Task spans topics → read each matching file.

| Task touches | Read |
|---|---|
| Naming, file names, function shape, nesting, magic numbers, async-by-default | `references/code-style.md` |
| Components, hooks, `useEffect`, derived state, re-renders, Context, `React.memo`, React Compiler, React 19 (`use`, `useActionState`, `useOptimistic`, `useFormStatus`), React 19.3 `<ViewTransition>` / Fragment refs, Server Components / `"use client"`, Server Actions, SSR, hydration mismatch, `localStorage` in Next.js, `React.lazy` / Suspense delay, web components in React, React ecosystem picks | `references/react.md` |
| TanStack Query / Router, loaders, prefetch, fetch races, `AbortController`, `AbortError` / `TimeoutError` | `references/data-fetching.md` |
| Charts / tickers / streams > ~30 updates/s, WebSocket, SSE, reconnect, heartbeat, backpressure | `references/realtime.md` |
| Types, generics, unions, `satisfies`, `enum`, tsconfig, TS 6 / TS 7 migration, compiler API, content mappers (`.vue`, `.sql`, CSS Modules types) | `references/typescript.md` |
| Native JS replacing libs (lodash, dayjs), ES2026, `Intl`, Temporal, vanilla DOM manipulation, error wrapping / logging / serialization, browser storage | `references/javascript.md` |
| Element choice, `<dialog>`, `popover`, `<details>`, invoker commands, `closedby`, tooltips (`popover="hint"`), on-screen keyboard, `hidden="until-found"` | `references/html.md` |
| Layout, selectors, `:has`, container / style queries, anchor positioning, view transitions, scroll-driven, carousel, custom select, grid overflow, masonry, theming / dark mode, `:has()` cost, `@layer`, replacing JS with CSS, browser support, CSS architecture / Tailwind / CSS-in-JS | `references/css.md` |
| Keyboard nav, focus, `inert`, ARIA state, labels, contrast, login / checkout forms (WCAG 2.2), AI chat UI, carets, video players | `references/a11y.md` |
| XSS, `dangerouslySetInnerHTML`, CSP, CSRF, auth cookies, untrusted CSS / HTML, sandboxed iframe, `postMessage`, Server Functions / RSC patching | `references/security.md` |
| LCP, CLS, INP, image loading, fonts, third-party tags / GTM, above-the-fold personalisation / A/B scripts, bundle size / CI gate, speculation rules (prefetch / prerender), profiling / trace accuracy, memory leaks | `references/performance.md` |
| Vitest, Playwright, test strategy, visual regression, cross-browser checks, verifying agent UI across states / roles | `references/testing.md` |

Common combos:

- Build / review a component or page → `react.md` + `html.md` + `a11y.md` (+ `data-fetching.md` if it fetches, + `realtime.md` if it streams)
- Modal, popover, tooltip → `html.md` + `css.md` + `a11y.md`
- Render user / AI-generated content → `security.md`
- "It's slow" → `react.md` (render boundaries) + `performance.md` (+ `css.md` if taps are slow but handlers are fast)
