# TypeScript

Read when: designing types / type-level APIs, tsconfig, TS 6 / TS 7 upgrades, compiler API, typing non-TS files. React-specific typing → `react.md`.

## Core patterns

```ts
// Discriminated union — illegal states unrepresentable
type Req<T> = { status: 'idle' } | { status: 'loading' }
            | { status: 'success'; data: T } | { status: 'error'; error: Error };

// Branded type
type UserId = string & { readonly __brand: 'UserId' };

// Const assertion
const ROLES = ['admin', 'user'] as const;
type Role = typeof ROLES[number];

// Exhaustive switch
function process(s: Status): string {
  switch (s) { case "a": return "x"; case "b": return "y"; }
  const _: never = s; throw new Error(`unhandled ${s}`);
}

// tsconfig
{ "strict": true, "noUncheckedIndexedAccess": true, "noImplicitReturns": true }

// satisfies — validates without losing inference
const palette = { red: [255, 0, 0] } satisfies Record<string, readonly number[]>;

// unknown over any — forces validation
function parse(raw: unknown): Data { ... }

// Template literal types for routes, events
type Route = `/blog/${string}`;

// Prefer inferable generics — great APIs rarely need manual generic args
// Build types from existing types: Pick, Omit, Partial, Required
// Type predicates: function isUser(v: unknown): v is User { ... }

// Avoid enum — literal unions are simpler to refactor and serialize
// ❌ enum Role { Admin, User }
// ✅ type Role = 'admin' | 'user';
```

## Patterns people don't know exist

**Assertion functions**: narrow *caller's* scope, not just return boolean. Prefer over scattered `if (!x) throw`:

```ts
function assertIsDefined<T>(v: T): asserts v is NonNullable<T> {
  if (v == null) throw new Error('expected defined');
}
assertIsDefined(config); // config: NonNullable<...> from here on
```

**`as const satisfies`**: freeze literals AND validate. Either alone loses something:

```ts
export const ROUTES = {
  home: '/', markets: '/markets',
} as const satisfies Record<string, `/${string}`>;
// literal types preserved + typo/shape validated
```

## TS 6 migration traps

`strict: true` now default on. `types` defaults to `[]` (declare ambient globals explicitly). `baseUrl` deprecated → `paths` alone (resolves relative to tsconfig). Codemod: `npx ts5to6`.

## TS 7 — native compiler migration

TS 7.0 = Go-native compiler. Language unchanged. Full builds 7.7–11.9x faster (VS Code 125.7s → 10.6s; Playwright 12.8s → 1.47s).

- **New defaults**: `strict` and `noUncheckedSideEffectImports` on, `types: []`, `rootDir` = project root, stable type ordering always on.
- **Removed**: `baseUrl`, `node10`/classic resolution, `target: "es5"`, `downlevelIteration`.
- **No compiler API in 7.0** (back in 7.1, new shape): tools calling `ts.createProgram()` or custom transformers still need the TS 6 package.
- **Tooling that loads the TS API** (Vue/Astro/Svelte/MDX/Angular template checkers, lint plugins) may need TS 6 side by side: alias `@typescript/native` → 7.0, `typescript` → `@typescript/typescript6`. Verify which compiler each tool loads.
- **Editor**: new LSP-based language server. Retest diagnostics, completion, refactors.
- **Parallelism flags**: `--checkers`, `--builders`, `--singleThreaded`. Change one at a time, watch memory.

**TS 7.1** (stable, `latest` on npm since Dec 2026) → upgrade straight to 7.1, skip 7.0. 1.2–2.2x faster, 27–49% less memory than 7.0. Stable `--target es2026`.

- **Programmatic API**: `typescript/sync`, `typescript/async`, `typescript/fs`, `typescript/ast`. `API`, `Program`, snapshots hold Go-side memory the GC can't free → declare with `using` or `.dispose()` / `.close()`.
- **Check code before writing it to disk** (codegen, agents): `snapshot.update({ fileSystem: createFileSystemLayer([[file, code]]), ensurePrograms: [id] })` → `getSemanticDiagnostics()`. Doesn't replace tests.
- **Content mappers**: real types for `.vue`, `.svelte`, `.astro`, `.mdx`, `.module.css`, `.graphql`, `.sql` in stock `tsc` + editor; replaces `vue-tsc`-style wrappers and `.d.ts` codegen watchers. tsconfig `"contentMappers": [{ "package": "@vue/content-mapper" }]` + `--runExternalCode` (runs package code — trusted packages only). Types only: the bundler plugin is still needed. Some mappers are pre-release.

> [!warning] Breaking in 7.1
> Stricter type parameters in distributive conditional types: errors like "'B' is only assignable to the non-distributed 'A'". Regenerated DOM `lib.d.ts` may change results.

**Speed claims are vendor numbers**, 7.1 included; tsrs (experimental Rust port incubated by Cloudflare/VoidZero, not a fork) claims up to 8x. Measure on your repo.

**Migration steps**: record baseline build time and memory → audit compiler API use in tooling → review tsconfig against removed options → install side by side → benchmark clean, incremental and up-to-date builds on same hardware → pilot on a branch with CI and rollback criteria.

## Red flags

| Pattern | Fix |
|---|---|
| `any` without justification | Proper type / `unknown` |
