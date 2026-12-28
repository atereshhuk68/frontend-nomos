# frontend-nomos

> An agent skill that enforces modern frontend conventions — **React, TypeScript, CSS, browser-native APIs, accessibility, performance, and security** — so AI coding agents write and review frontend code the way a senior engineer would.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent skill](https://img.shields.io/badge/agent-skill-orange.svg)](#install)
[![React 19](https://img.shields.io/badge/React-19-61dafb.svg)](frontend-nomos/references/react.md)
[![Accessibility](https://img.shields.io/badge/a11y-first-6a5acd.svg)](frontend-nomos/references/a11y.md)

`frontend-nomos` is a skill folder — a small `SKILL.md` router plus topic files in `references/` — that plugs into **Claude Code, opencode, Codex, Cursor, and any `AGENTS.md` / `CLAUDE.md`-compatible agent**. It turns "make this component" into a review-ready result: correct hooks, native HTML/CSS before JavaScript, real accessibility, and no hallucinated state-management boilerplate.

## Why use it

AI agents default to `div`-based buttons, `useEffect` for everything, manual `useMemo` spam, and reinvented browser features. `frontend-nomos` encodes the opposite bias:

- **Browser primitives over JS** — `<dialog>`, Popover API, `<details>`, `base-select`, `:has()`, container queries, scroll-driven animation, scroll-snap carousels.
- **React fundamentals** — effects vs. events, derived state, render boundaries, immutable updates, React Compiler, React 19 `use()` / `useFormStatus` / `useActionState` / `useOptimistic`.
- **Accessibility as a default** — keyboard navigation, focus management, `inert`, native semantics, `:focus-visible`, contrast.
- **Security that holds** — CSP nonces, DOMPurify, HttpOnly cookies, CSRF, trust-boundary validation.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add atereshhuk68/frontend-nomos -g
```

Or copy the whole skill folder by hand. `SKILL.md` alone is not enough: it only routes the agent to the rules in `references/`.

```bash
git clone https://github.com/atereshhuk68/frontend-nomos.git
cd frontend-nomos

# Claude Code
mkdir -p ~/.claude/skills
cp -R frontend-nomos ~/.claude/skills/

# Codex, opencode / agents that read ~/.agents/skills
mkdir -p ~/.agents/skills
cp -R frontend-nomos ~/.agents/skills/
```

No build step, no dependencies — it is plain Markdown.

**Codex:** name the skill in the prompt, e.g. `$frontend-nomos review app/orders`. Codex CLI 0.178 lists skills to the model by name only, without the description, so smaller models may not open it on their own.

## What it covers

| Area | Key patterns enforced |
|------|-----------------------|
| **React** | Composition, compound components, error boundaries, render boundaries, hooks, React Compiler setup and gotchas, React 19 `use()`, `useFormStatus`, `useActionState`, `useOptimistic` |
| **TypeScript** | Branded types, discriminated unions, `satisfies`, exhaustive switch, template-literal types, type predicates |
| **Browser primitives** | `<dialog>` + `showModal()`, Popover API, `<details>`, `appearance: base-select`, `:has()`, container queries, `light-dark()`, `contrast-color()`, `@starting-style`, scroll-driven & scroll-snap |
| **Performance** | State locality over memo, render boundaries, LCP with `fetchpriority`, CLS, INP, `sizes="auto"`, high-frequency/real-time rendering (workers, `SharedArrayBuffer`) |
| **Accessibility** | Semantic HTML, keyboard nav, focus return, `inert`, `aria-live`, labels, contrast |
| **Data** | TanStack Query invalidation, TanStack Router prefetching via Route Context, no server state in `useState` |
| **Security** | CSP nonces, DOMPurify for `dangerouslySetInnerHTML`, HttpOnly/Secure/SameSite cookies, CSRF tokens |
| **Testing** | Vitest, Playwright, property-based (fast-check), mutation testing |
| **Tooling** | Vite, Turborepo, React Hook Form, TanStack Form, shadcn/ui, Tailwind v4, Vercel AI SDK |

## Anti-patterns it catches

Derived state in effects · event logic in effects · state lifted too high · `useEffect` for what render or a handler should do · `key={index}` · `React.FC<Props>` · component-inside-component · barrel `index.ts` in app code · `<div onClick>` instead of `<button>` · unsanitized `dangerouslySetInnerHTML` · missing `alt` or unlabeled controls · copying query data into `useState` · mutating props/state in place · speculative `async`.

## Example prompts

Once installed, the skill is meant to trigger on prompts like these (in Codex, name it explicitly — see [Install](#install)):

- "Build an accessible modal — no dependencies."
- "Why does this list re-render on every keystroke?"
- "Review this component for React 19 patterns and a11y issues."
- "Refactor this dark-mode toggle to use native browser features."
- "Convert this custom carousel to CSS scroll-snap."

## FAQ

**Which agents support this skill?**
Any agent that reads a `SKILL.md` or follows `AGENTS.md` / `CLAUDE.md` instructions — Claude Code, opencode, Codex, and similar. It is plain Markdown with YAML frontmatter.

**Does it require a specific framework?**
No. It is framework-agnostic within the frontend — React, TypeScript, HTML, and CSS. TanStack Query/Router and Vite appear as defaults, not requirements.

**Do I need extra dependencies?**
No. The skill is plain Markdown. It may *recommend* libraries (DOMPurify, Vitest, Playwright), but installs nothing itself.

**Is it opinionated?**
Yes, deliberately. It encodes a "browser first, simplest correct solution" bias so agents stop over-engineering UI with JavaScript.

**How do I keep it current?**
Installed with the CLI: `npx skills update frontend-nomos -g`. Copied by hand: pull the latest, delete the old `frontend-nomos` folder from your skills directory, then copy the new one — copying over the old folder leaves removed files behind.

## Topics

`react` · `typescript` · `css` · `accessibility` · `a11y` · `frontend` · `web-performance` · `agent-skill` · `claude-code` · `opencode` · `ai-coding-assistant` · `coding-standards` · `browser-apis`

## License

[MIT](LICENSE) © 2026 Oleksandr Tereshchuk
