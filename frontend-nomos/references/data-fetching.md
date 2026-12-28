# Data Fetching

Read when: TanStack Query / Router, route loaders, prefetch, hand-rolled fetch, search/autocomplete races, cancellation. Streams (WS/SSE) → `realtime.md`.

## TanStack Query + Router

Server state stays in cache, never local copies. Let keying solve correctness (races, staleness) that hand-rolled effects re-introduce:

```ts
// Never copy query data into local state
// ❌ useEffect(() => setTodos(data), [data]);
// ✅ const { data: todos } = useQuery(['todos']);

// queryKey is hierarchical — scope invalidations
queryClient.invalidateQueries({ queryKey: ['users'] });      // all users queries
queryClient.invalidateQueries({ queryKey: ['users', 42] });  // one user

// Prefetch as early as the route loader, but keep loader + component in sync — one queryOptions
// ❌ loader ensureQueryData(...) + component useSuspenseQuery(...) duplicated → drift, waterfalls
// ✅ share ONE queryOptions via Route Context; loader/component differ only in the call
context: ({ params, deps }) => ({ dashboardQueryOptions: dashboardQueryOptions(params.id, deps) }),
loader: async ({ context }) => context.queryClient.ensureQueryData(context.dashboardQueryOptions),
// loaderDeps names the params that uniquely identify the loaded data (don't re-run on every param)
```

## Stale API Responses (search/autocomplete race)

Only the newest response may paint.

```ts
let activeController: AbortController | null = null;
async function search(q: string) {
  activeController?.abort();
  const c = new AbortController();
  activeController = c;
  try {
    const res = await fetch(`/api/search?q=${q}`, { signal: c.signal });
    if (!res.ok) throw new Error(String(res.status)); // fetch does NOT reject on 404/500
    return await res.json();
  } catch (e) {
    if (e.name === 'AbortError') return; // expected cancellation — not a failure; don't log/metric it
    throw e;
  }
}
```

Subtle part = *reporting*: cancellation must stay invisible in error metrics, else on-call gets paged by user typing.

## Timeout gotcha

`AbortSignal.timeout(ms)` rejects with **`TimeoutError`, not `AbortError`**. `if (e.name === 'AbortError') return;` silently misses timeouts:

```ts
try { await fetch(url, { signal: AbortSignal.timeout(5000) }); }
catch (e) { if (e.name === 'TimeoutError') retry(); else if (e.name === 'AbortError') return; }
```

## Red flags

| Pattern | Fix |
|---|---|
| Copying query data into `useState` | Read `useQuery` |
| `AbortError` logged as fetch failure | Expected cancellation |
