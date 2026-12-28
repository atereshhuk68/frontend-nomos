# JavaScript Platform

Read when: choosing native-vs-library replacements, dates/formatting, new language features, vanilla DOM work, wrapping / logging errors, localStorage vs IndexedDB.

## Ship less JS — Baseline audit

Typical mid-size app still ships 60–90 KB gzipped of replaceable libs. Check quarterly vs Baseline status (webstatus.dev): `toSorted/toReversed/toSpliced/with` (lodash), `Object.groupBy`, `structuredClone` (cloneDeep), Set methods (`union/intersection/difference/isSubsetOf`), `crypto.subtle`, `AbortSignal.any()`.

Judgment matters, not list. Three gates before dropping lib: (1) audience in Baseline range? (2) polyfill heavier than lib? (3) native covers *actual* usage?

## Dates & formatting

**Temporal** is in every engine since Dec 2026 (Chrome 144, Firefox 139, Safari 27.3): immutable `PlainDate`/`ZonedDateTime`, DST-aware math, 1-based months. `add({ days: 1 })` keeps wall-clock time across DST, `add({ hours: 24 })` doesn't. Use natively where you control the runtime (internal tools, Node with Temporal). Public site still serving older Safari → the polyfill (19–44 KB) outweighs dayjs, wait. `Intl.DateTimeFormat` covers most formatting.

**Intl more capable than teams assume** (zero libs): `Intl.RelativeTimeFormat` (`numeric: 'auto'` → "yesterday"), `NumberFormat` (currency/`notation: 'compact'`/units), `ListFormat` ("a, b, and c"), `PluralRules`, `DisplayNames`, `DurationFormat`. Hoist formatter construction to module scope. Building formatter per render expensive; formatting cheap.

## ES2026 (know these exist)

`Map.getOrInsert/getOrInsertComputed` (memoization without dance), `Iterator.concat`, `JSON.parse(text, reviver, context)`: `context.source` gives raw text slice (parse snowflake IDs > 2^53 into BigInt losslessly), `JSON.rawJSON`, `Error.isError`, `Math.sumPrecise`, `Uint8Array.toBase64()/fromHex()`. Baseline since Dec 2026: `using` (runs `Symbol.dispose` at block end, even on throw), `Iterator.zip`. Caveat: `Array.fromAsync` sequential. Use `Promise.all` for parallelism.

## DOM Manipulation (vanilla contexts)

```
// Prefer modify over create: hide/show instead of destroy/create
// textContent > innerText (avoids reflow)
// insertAdjacentHTML > innerHTML (preserves existing DOM)
// Batch inserts: DocumentFragment, template + cloneNode
// WeakMap for DOM-associated data (auto-cleans on removal)
// AbortController to unbind groups of listeners
```

## Errors — keep the cause

```js
catch (cause) { throw new Error('Unable to load customer', { cause }); } // without { cause } the original code + stack are gone
```

- `JSON.stringify(err)` → `{}`: `message`, `stack`, `cause` are non-enumerable. Log through an allowlist function that reads them explicitly and follows `cause` / `errors` with a depth limit.
- Pino serializes errors only under the key `err`; `{ error: e }` loses message and stack.
- `structuredClone` / `postMessage` drop custom fields (`code`) → send a plain object.
- Caught value may not be an Error (`throw null`) → `unknown` + `Error.isError()` (`instanceof` fails across iframes).
- Retry logic reads `code` through the cause chain; never match on `message` (differs per engine).
- Never send `stack` to clients → `application/problem+json` (RFC 9457).

## Browser storage

- `localStorage` is synchronous and string-only: small preferences. Structured or large data → IndexedDB.
- Writes can throw (quota) → catch. Validate what you read back. The browser may evict it → server keeps the real copy. Tokens → `security.md`.
