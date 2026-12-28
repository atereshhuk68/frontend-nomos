# Real-Time & High-Frequency Data

Read when: pushing frequent updates (charts, tickers, streams), using WebSockets/SSE. Request races / abort → `data-fetching.md`.

## Rendering ladder (only above ~30 updates/sec per stream)

Below that: RAF-coalesce `setState`, stop. 1kHz per-sample setState ≈ 19k renders/s; batch ~16 samples per frame = 60 renders/s. Whole trick.

Above: promote stepwise: external store w/ typed ring buffer (Float32Array, not React state) → split *shape* (React state, rare changes) from *values* (never touch React) → Worker + transferable buffers → SharedArrayBuffer/Atomics → offscreen canvas → decimation (min-max per pixel column, biggest CPU win) → WebGL only if Profiler proves Canvas is bottleneck.

SharedArrayBuffer needs cross-origin isolation (`Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp`). Breaks 3rd-party embeds that don't opt in.

## Things people get wrong

- **Full jitter, not just "backoff".** Equal jitter (`base/2 + rand(0..base/2)`) still herds clients into overlapping windows. Full jitter: `delay = random() * min(cap, base * 2^attempt)`. Reset attempt counter only after connection *held*. Flapping link must not pin everyone at attempt 0.
- **Browsers cannot send WebSocket ping frames.** Half-open TCP connections fail silently: socket stays OPEN, route dead. App-level heartbeat (~15s, 2 missed pongs = close + reconnect) = only real liveness signal.
- **Delivery is at-least-once.** Dedupe by sequence number. After reconnect, request snapshot/reset; don't stitch diverged state.
- **Backpressure is real.** Check `ws.bufferedAmount` before send. State-shaped data: conflate (keep latest, drop stale), don't queue.
- **SSE is underrated for one-way streams.** Server never reads from client? `EventSource` gives HTTP semantics, auth, auto-reconnect free. (Built-in reconnect has no jitter; text-only. At true firehose rates binary WS cheaper. Also consider pushing server-side downsampled buckets, not raw samples.)
- **Generation guards.** Stale callbacks from superseded socket must not corrupt new state. Compare generation id before acting.
