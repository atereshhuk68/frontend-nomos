# Code Style

Read when: naming things, shaping functions, reviewing general code quality.

## Naming

```
const marketSearchQuery = 'election';          // not q
function fetchMarketData(id: string) {}         // verb-noun, not market(id)
const isAuthenticated = true;                   // is/has prefix

// File naming: lowercase-hyphens (kebab-case), 2-5 words, descriptive
// ✅ fetch-market-data.ts   ❌ fetchMarketData.ts
```

## Code Smells

```
// Long func → split
function process(data) { return saveData(transformData(validateData(data))); }

// Deep nest → early return
if (!user || !user.isAdmin) return;

// Magic number → const
const MAX_RETRIES = 3;

// Unnecessary async — don't mark sync async "just in case"
// ❌ async function getConfig() { return defaultConfig; }
// ✅ function getConfig() { return defaultConfig; }
```

## Red flags

| Pattern | Fix |
|---|---|
| Barrel `index.ts` in app code | Direct import |
