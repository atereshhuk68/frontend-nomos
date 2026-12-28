# React

Read when: writing/reviewing components, hooks, effects, state, re-render perf, SSR/hydration, React 19 APIs. Fetching → `data-fetching.md`. High-frequency streams → `realtime.md`.

## Component Patterns

```tsx
// Composition
function Card({ children, variant = 'default' }: { children: ReactNode; variant?: string }) {
  return <div className={`card-${variant}`}>{children}</div>;
}
function CardHeader({ children }: { children: ReactNode }) {
  return <div>{children}</div>;
}

// Compound — Context-based tabs
const TabsCtx = createContext<{ active: string; set: (t: string) => void } | undefined>(undefined);
function Tabs({ children, defaultTab }: { children: ReactNode; defaultTab: string }) {
  const [active, setActive] = useState(defaultTab);
  return <TabsCtx.Provider value={{ active, set }}>{children}</TabsCtx.Provider>;
}

// Error boundary
class ErrorBoundary extends React.Component<{ children: ReactNode }, { hasError: boolean; error: Error | null }> {
  state = { hasError: false, error: null };
  static getDerivedStateFromError(e: Error) {
    return { hasError: true, error: e };
  }
  render() {
    return this.state.hasError ? <div>Error: {this.state.error?.message}</div> : this.props.children;
  }
}

// useState(null) infers the type as null — useState<User | null>(null) or delete the dead state
```

## Effects & Anti-Patterns

Effects sync with systems outside React (title, timers, listeners, connections, non-React widgets). Nothing outside React involved → no effect.

```tsx
// Derived state in effect → compute during render
// ❌ useEffect(() => setFull(first + last), [first, last])
// ✅ const full = first + last;

// Derived from props in state → compute during render
// ❌ const [filtered, setFiltered] = useState(() => heavy(items));
// ✅ const filtered = useMemo(() => heavy(items), [items]);

// Event logic in effect → handler
// ❌ useEffect(() => { if (x) notify(); }, [x]);
// ✅ function handleClick() { notify(); }

// Reset state when a prop changes → remount with key
// ❌ useEffect(() => setDraft(''), [userId]);
// ✅ <Editor key={userId} />

// Effect needs latest props but must not re-run on them → useEffectEvent (React 19.2+)

// Mutation → immutable
// ❌ items.push(x); setItems(items);
// ✅ setItems([...items, x]);
```

## Render Boundaries First (perf)

Most perf problems come from **state too high**, not missing memo. Three failure modes: too wide (half page re-renders), too frequent (keystroke propagates through heavy trees), too expensive (heavy work on hot path).

```
// ❌ Page owns search + selection + modal state → every keystroke re-renders table
// ✅ SearchSection(search), DataTable(selection), Modal(visibility)
```

Before `useMemo`, ask: (1) What changed? (2) Why did it reach this component? (3) Can state move lower? (4) Oversized objects in props?

**`React.memo` silently does nothing** when any prop is a fresh object/array/function — one inline arrow defeats the rest (measured: 300-row table, memo with inline props → 3,004 renders/keystroke, stable props → 2). Never looks slower, just doesn't help. Verify: DevTools Profiler → "Record why each component rendered" → click the "Memo" component → changed props listed. Fix: constant → module level; derived → `useMemo`; callback → `useCallback`. Put `memo` where it will actually skip (list items), not everywhere.

**Context cost**: provider value change re-renders EVERY consumer; `memo` can't stop it (Context bypasses props). `useContextSelector` never shipped. Ladder — measure with Profiler first, an extra cheap render isn't a problem:

| Need | Do |
|---|---|
| Unrelated provider re-renders | `useMemo` the value |
| Write-only consumers re-render | Split state / actions contexts |
| Per-field subscription | Stable store in Context + `useSyncExternalStore` per field |
| Selectors without custom code | Zustand or similar |

```ts
// Field-level: Context holds a STABLE store (created once in useRef); value never changes
function useField<K extends keyof T>(key: K) {
  const store = useStore();
  const subscribe = useCallback((l) => store.subscribe(key, l), [store, key]); // stable, else resubscribe every render
  const getSnapshot = useCallback(() => store.get()[key], [store, key]);     // return existing value, never fresh object → loop
  return useSyncExternalStore(subscribe, getSnapshot, () => initialState[key]);
}
// set(patch) notifies only keys whose value changed (Object.is); updates immutable — nested mutation skips notify
// useSyncExternalStore, not useState+useEffect: prevents tearing under concurrent render
// Trade-off: store updates can't be transitions — startTransition(() => store.set()) does not defer
// SSR: never a module-level mutable store on server — leaks between users' requests
```

**Same-value `setState` may still call the component** — React can run it, see unchanged state (`Object.is`) and discard the output. A console log firing ≠ DOM update; count commits in the Profiler. Return `prev` from the updater to keep the reference: `setX(p => p.on ? p : { ...p, on: true })`.

## `React.lazy` — hidden 300 ms

`lazy` always suspends on first render, even with the chunk cached, and React reveals suspended content no sooner than 300 ms after a fallback last appeared. Measured: scripts ready at ~100 ms, widgets visible at ~380 ms, main thread idle. Pre-calling `import()`, `startTransition` and a smaller bundle don't help.

- Content ready almost instantly (dashboard widgets) → don't suspend on code: module-level loader cache + `useState`, render a fixed-size placeholder as ordinary content, swap on load. Keep Suspense + error boundary around it.
- Network data arriving at random times → keep Suspense; the throttle prevents pop-in.
- `lazy(() => import('./Heavy'))` defers nothing if any module in the same bundle imports `./Heavy` statically.

## SSR & Browser-Only State (Next.js)

Server and client must agree on first render. localStorage/window exist only in browser.

```tsx
// ❌ read storage during render → ReferenceError on build/SSR (even in 'use client')
const [theme] = useState(() => localStorage.getItem('theme'));
// ❌ typeof window guard in render → server 'light', client 'dark' → hydration mismatch
// ✅ useSyncExternalStore: server snapshot = default, client = stored value; no mismatch
const theme = useSyncExternalStore(subscribeTheme, getTheme, () => 'light');
// subscribe must also fire on same-tab writes: `storage` event skips the writing tab
// ✅ zero-flash: read cookie on server → <html data-theme={theme}>, pass initialTheme to client
// ✅ React 19.3: use(browser()) inside Suspense → subtree client-only, fallback ships in SSR HTML
// useSyncExternalStore still flashes default; only cookie / browser() avoid it
// suppressHydrationWarning only for inherently different content (timestamps, extension attrs), never to hide storage bugs
// Don't wrap whole subtrees in typeof window — tree-shape mismatches are harder to debug
// Verify with `next build && next start`; dev hydration behaves differently
```

## Server Components (`"use client"` boundary)

`"use client"` = bundle boundary ("this file + its imports ship to the browser"), NOT browser-only — Client Components still render on the server for SSR.

- **Props across boundary must serialize** — JSON + Promise, BigInt, Date, Map/Set. Functions fail unless Server Actions; class instances lose prototype.
- **Imports one-way** — Server can import Client; Client can't import Server (it joins the client bundle). Pass server content as `children` slot: `<Collapsible><HeavyDbList /></Collapsible>`.
- ❌ `"use client"` at page/feature root → drags heavy children (charts) into bundle for one `useState`. ✅ Push boundary to leaves.
- ❌ `new Date()` / random in render → hydration mismatch, server HTML discarded. Defer to after mount.

## Server Actions

Rule: works before JS **only while the server action itself is the `<form action>`**.

```tsx
const [state, action, pending] = useActionState(serverAction, null); // ✅ pass server action directly
// ❌ useActionState(async (p, fd) => serverAction(p, fd)) — client wrapper → works after hydration only
const [optimistic, setOptimistic] = useOptimistic(state);
const enhanced = (fd: FormData) => { setOptimistic({ name: fd.get('name') }); action(fd); };
<form action={hydrated ? enhanced : action}> // client-defined action before hydration breaks pre-JS submit
```

- Plain function in `<form action>`: submits run concurrently (three fast submits all read `count = 0`), and setters after `await` need their own `startTransition`. `useActionState` queues submits in order and passes each result to the next.
- Uncontrolled fields reset after the action finishes, validation errors included → return the values and use `defaultValue={state.email}`.

| Situation | Use |
|---|---|
| Form submit / mutation | Server Action (one round trip: mutate + revalidate + redirect) |
| Page data load | Server Component fetch |
| On-demand data in Client Component | Route Handler (GET) |
| Many parallel / frequent requests (autosave, live search, toggles) | Route Handler — actions from one client are queued sequentially |
| Public API, webhooks, mobile | Route Handler — action IDs change per build; pre-deploy page can hit a missing action |

- POST only → no GET / CDN caching.
- `revalidatePath('/x', 'layout')` invalidates everything below; prefer narrowest `revalidateTag`.
- Actions are public endpoints → auth + validate inside (`security.md`).

## React Compiler

Build-time Babel plugin — auto-memoizes; drop manual `useMemo`/`useCallback`. Can't fix poor separation — boundary design still on you.

- **Keep `memo` on list items**: compiler caches `rows.map(...)` as one block → `selectedId` change recreates every row (measured 304 renders vs 5 with `memo(Row)`).
- **Silent bail-out**: a Rules-of-React break (e.g. writing a ref during render) makes the compiler skip the whole component with **no build warning**; same for values from unprocessed code (npm hook returning a new object each call). The lint rules below report it; or log `event.kind` via the `logger: { logEvent(filename, event) {} }` option.

```bash
npx react-compiler-healthcheck       # audit readiness before adopting
npm i -D babel-plugin-react-compiler eslint-plugin-react-hooks@latest   # compiler rules: `recommended-latest` preset
```

```js
// Vite, @vitejs/plugin-react 6+ (inline `babel` option removed):
//            plugins: [react(), babel({ presets: [reactCompilerPreset()] })]
//            babel from '@rolldown/plugin-babel', reactCompilerPreset from '@vitejs/plugin-react'
// Vite, plugin-react < 6:  react({ babel: { plugins: ['babel-plugin-react-compiler'] } })
// Next 16+:  reactCompiler: true          Next 15: experimental: { reactCompiler: true }
// Gradual:   { compilationMode: 'annotation' } → opt in per component with "use memo"
```

Manual control still needed: `useSyncExternalStore` (external stores), Web Workers / Canvas / imperative DOM via refs, `requestAnimationFrame` loops, class components (not processed).

```
// Gotcha: mutating during render breaks compiler caching — copy first
// ❌ items.sort(...)          ✅ [...items].sort(...)
```

## React 19

```tsx
// useFormStatus — must be in child of <form>, not the form component itself
function Submit() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>Send</button>;
}

// use() — pass promise from parent, never create in render
function C({ p }: { p: Promise<Data> }) {
  const d = use(p);
}

// useActionState — form action + error + pending in one
const [error, submitAction, pending] = useActionState(serverAction, initialState);

// useOptimistic — for overlapping writes, never build from stale rendered state
// ❌ each optimistic write derived from current rendered value → lost updates
// ✅ useActionState as an ordered async reducer (prev confirmed + change), layer useOptimistic on top;
//    on failure show the error and fall back to the last confirmed state
const [optimistic, addOptimistic] = useOptimistic(items, (cur, next) => [...cur, next]);
```

### React 19.3: `<ViewTransition>`, Fragment Refs

```tsx
// ❌ plain setState never animates — zero startViewTransition calls, no warning
// ✅ only updates inside startTransition / <Suspense> reveal / useDeferredValue
startTransition(() => setPage(next));

// enter/exit fire only when <ViewTransition> sits BEFORE any DOM node of the mounting subtree (outside your <div>)
// Calm Suspense: fallback instant, cross-fade to content, other children instant
<ViewTransition update="auto" default="none"><Suspense fallback={<Skeleton />}>…</Suspense></ViewTransition>
// Direction: addTransitionType('next') + enter={{ next: 'from-right', previous: 'from-left', default: 'none' }}
```

- Reduced motion **not** automatic — add `@media (prefers-reduced-motion: reduce) { ::view-transition-group(*), ::view-transition-old(*), ::view-transition-new(*) { animation: none !important } }`.
- Root cross-fades too (`::view-transition-old(root)`) on every transition.
- One mounted `<ViewTransition>` per `name`. Shared morph = moving snapshot; inner elements don't animate.
- Next.js App Router uses vendored React — needs `next@16.4.2+` (16.4.1 had critical RCEs), not your `package.json` version.
- Firefox 144–146: transitions without types → direction-aware needs 147.

Fragment Refs: `<Fragment ref>` → `FragmentInstance` (`focus()`, `focusLast()`, `scrollIntoView()`, `getClientRects()`, listeners, `observeUsing(observer)`) — group siblings without wrapper `<div>`. Not a focus trap (use `inert` / `<dialog>`). `<>` shorthand can't take a ref.

## Web components in React 19

React sets a **property** if the element has one, else an attribute. Props = initial values; read live state back through events.

- Import (define) elements in the app entry. Defined after first render → objects stick as `"[object Object]"` attributes.
- `onPlayStateChange` listens for `PlayStateChange`, silently never fires → name events lowercase (`playstatechange`) or attach via callback ref.
- SSR: `extends HTMLElement` crashes Node on import; hydration assigns no object props and no `on*` events → render on the client only.
- Keyed reorder fires `disconnectedCallback` + `connectedCallback` → don't destroy state there.

## Hooks

```ts
function useToggle(i = false): [boolean, () => void] {
  const [v, set] = useState(i);
  return [v, useCallback(() => set((p) => !p), [])];
}
function useDebounce<T>(v: T, d: number): T {
  const [db, set] = useState(v);
  useEffect(() => {
    const h = setTimeout(() => set(v), d);
    return () => clearTimeout(h);
  }, [v, d]);
  return db;
}
```

## Ecosystem (2026)

```
// Data: TanStack Query (server state) + TanStack Router (type-safe routing / prefetch) → data-fetching.md
// Client UI state: React-native first — useState/useReducer, URL, Context; add a store only when proven
// Forms: React Hook Form or TanStack Form
// Styling → css.md
// Build: Vite (default), Turborepo (monorepo)
// Auth: Better Auth, Auth.js
// AI: Vercel AI SDK (useChat hook, streaming UIs)
```

## Red flags

| Pattern | Fix |
|---|---|
| `eslint-disable react-hooks/exhaustive-deps` | Refactor |
| Component inside component | Move out |
| `key={index}` | Stable id |
| `React.FC<Props>` | Explicit props |
| `useEffect` for derived state / event logic | Render / handler |
| `localStorage` / `window` read in render | Post-mount sync store or cookie |
| `memo(X)` with inline object/arrow props | Stable refs, verify in Profiler |
| `"use client"` on page root | Move boundary to leaves |
| Server Action for data load / public API | Server Component fetch / Route Handler |
| `<ViewTransition>` + bare `setState` | `startTransition` |
| `React.lazy` for small, instantly-ready widgets | Placeholder + state swap (300 ms throttle) |
