# Testing

Read when: choosing test tools, writing or reviewing tests, test strategy, visual / cross-browser checks, verifying agent UI work.

```
// Vitest > Jest (faster, Vite-native), Playwright for E2E
// Property-based testing (fast-check) asserts over arbitrary inputs
// Mutation testing (Stryker) — catches weak test coverage
// Human-owned acceptance tests: deny agent write access via settings
```

## Strategy — maintenance cost decides

Tests you can afford ∝ 1 / per-test maintenance. Every mocked line a test boundary cuts breaks the test when it changes.

- Unit-test at the **minimal cut**: the smallest, most stable domain-level API that encloses logic worth testing (whole route-calculation module, not its helper). Not one test per function/component.
- Asserting internals you don't care about → wrong level.
- Component tests are expensive and break on every UX change → extract logic into plain functions, test those.
- Integration tests around stable inputs, adding a test = dropping a file (spec JSON → screenshot; seed + query → snapshot).
- Mix: unit for complex logic, few integration for key parts, a couple of E2E smoke flows — never edge cases in E2E.
- Rule of thumb (one source): >~50% coverage from hand-written frontend unit tests = over-investment.

## Agent UI work — state coverage

Agent checked one state (signed in as Owner) and reports "done". Viewer still saw Delete: header had a role check, table didn't.

```tsx
// Lift display-relevant state (role, plan, billing, flags) to a view boundary, pass as props: ui = fn(state)
const s: DashState = { role: 'Viewer', plan: 'Free', billing: 'Paid', beta: 'Off' };
const { getByText } = await render(<Dashboard s={s} />);
await expect.element(getByText('View only')).toBeInTheDocument();
```

- Render the combination grid (4 inputs × 2 = 16 screens) instead of mocking hooks or creating 16 accounts.
- Prompts: name the states ("Owner and Viewer, Free and Pro") and require evidence per state.

## Visual regression (local, Playwright)

```ts
await expect(page).toHaveScreenshot(); // first run writes baseline; failure writes *-actual.png + *-diff.png in test-results/
```

- Pixels differ macOS vs Linux CI (fonts) → run in `mcr.microsoft.com/playwright:v<ver>-noble`, `platform: linux/amd64`; image version must equal lockfile `@playwright/test`.
- Agent runs it after every visual change and reads the PNG diffs itself; `--update-snapshots` only when the diff matches the request — catches silent side-changes (a "colour only" edit that removed an effect).
- Cost: committed PNGs bloat Git forever (or sync baselines from S3).

## Cross-browser — what Node / Chrome device mode miss

| Check | Why |
|---|---|
| Date parsing in real browsers | `new Date('10-03-2024')`: Oct 3 in Chrome/Firefox/Node, Invalid Date in Safari. Only ISO 8601 is specified |
| No horizontal scroll (`scrollWidth - clientWidth === 0`) at 320–1920px | Grid track overflow; `100vw` + Windows classic scrollbar → 15px sideways scroll |
| Pinned / full-height UI on real phones | `100vh` hides 40–82px behind expanded toolbar → `svh` / `dvh` |
| Inputs `font-size >= 16px` | Safari zooms on focus below 16px |
| No `navigator.userAgent` branching | UA frozen; feature-detect (`requestIdleCallback`, `scheduler` missing in Safari) |
| Embedded login / payment / chat survives reload in Safari + Firefox | Third-party cookies blocked / partitioned |
| Text at 200% without loss | WCAG 1.4.4 |

Chrome device mode ≠ Safari (missing APIs). Safari reports LCP / INP only from 26.2; CLS is Chromium-only data. Smoke checks per commit, real-device + visual nightly; investigate flakes before retries.
