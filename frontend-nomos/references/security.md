# Frontend Security

Read when: rendering HTML/CSS from users or AI, auth tokens, cookies, CSP, CSRF, cross-frame messaging, Server Functions / RSC, Next.js patching.

## Baseline

```tsx
// XSS: JSX auto-escapes; for dangerouslySetInnerHTML always sanitize with DOMPurify
// Auth: HttpOnly cookies, never localStorage — any XSS reads localStorage
// Cookie: HttpOnly; Secure; SameSite=Strict
// CSP: script-src 'nonce-...' over 'unsafe-inline'; strict-dynamic for code-split chunks
// Test CSP with Content-Security-Policy-Report-Only before enforcing
// Validate external/user input at the trust boundary — TS only covers compile time
// Add CSRF tokens (X-CSRF-Token header) for state-changing requests
```

## Server Functions & RSC

- Every Server Function is a public endpoint: inside it authenticate → authorize → validate input (Zod `safeParse`) → parameterized query. A hidden button protects nothing.
- React2Shell (CVE-2025-55182, CVSS 10): RCE in the Flight decoder; merely *supporting* RSC was enough, zero Server Functions needed.
- Next.js **bundles its own RSC copy** → bumping `react` / `react-dom` patches nothing; bump `next` and redeploy. Safe floor Dec 2026: `next` ≥ 16.5.2 or ≥ 15.5.31; security releases are roughly monthly.
- Check: `npm ls next react-server-dom-webpack react-server-dom-turbopack react-server-dom-parcel`. Next 16.4+ warns about known-vulnerable versions in `dev` / `build`.
- Limit body size at the proxy and rate-limit: past DoS bugs needed one crafted POST.

## Untrusted / AI-generated HTML — sandboxed iframe

Sandbox limits what the frame can **touch**; CSP limits what it can **load or send**. Need both.

```tsx
// iframe starts empty, add tokens one at a time, each with a reason
<iframe sandbox="allow-scripts" srcDoc={html} />
// NEVER allow-scripts + allow-same-origin together (frame reaches host, sandbox gone)
// Do not grant allow-top-navigation by default
// CSP in the generated document blocks fetch/beacon exfiltration; srcdoc inherits host CSP and cannot loosen it:
// <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'">
// (header CSP is stronger than meta; default-src 'none' alone also kills inline scripts → frame renders dead)
// Frame can still navigate itself — high-value hosts: serve previews from throwaway origin
// postMessage from sandboxed frame: origin is "null" — never allowlist it; check
// event.source === iframe.contentWindow and validate payload shape
```

## CSS as an attack vector

User-controlled CSS can leak data from your origin — never render user CSS in your origin:

- `@font-face` unicode-range + font-height measurement = char-by-char oracle.
- `:has(option:checked)` selectors detect form state; remote `url()` image/font requests exfiltrate it.
- Pseudo-elements can intercept clicks; CSSOM hex-escapes (`\7d\2a`) bypass naive sanitizers.

Defenses: sandbox iframes for untrusted content, block remote fetches from user CSS, allow-list characters.

## Red flags

| Pattern | Fix |
|---|---|
| Unsanitized `dangerouslySetInnerHTML` | DOMPurify |
| `allow-scripts` + `allow-same-origin` on untrusted HTML | Empty sandbox, add per need |
| Server Function without auth check inside | Auth + validate in the function body |
