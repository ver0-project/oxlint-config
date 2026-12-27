# CLAUDE.md

## Commands

| Command      | Description          |
| ------------ | -------------------- |
| `vp install` | Install dependencies |
| `vp check`   | Format check + lint  |
| `vp fmt`     | Format (oxfmt)       |
| `vp lint`    | Lint (oxlint)        |
| `vp test`    | Run tests (vitest)   |

**Toolchain:** Vite+ (`vp`) over Yarn 4 (`nodeLinker: node-modules`). The `packageManager` field pins yarn; vp
delegates dependency management to it. Formatter options live in the `fmt` block of `vite.config.ts` — `vp fmt` does
not read `.oxfmtrc.json`.

Update Vite+ with the global `vp`: run `vp upgrade`, then `vp migrate`. Keep the `vite` resolution that it writes and
undo its other package-manager settings. Replace each `catalog:` with a plain version, because Dependabot cannot update
Yarn catalogs. Then remove the catalog and the added `npmPreapprovedPackages` entries from `.yarnrc.yml`, and any
`vitest` resolution or dependency. Run `vp install` last: it updates the lockfile. Keep the `oxlint` dev dependency,
which the tests and `.d.ts` files import.

No build step. The package ships plain JS.

## Project Overview

`@ver0/oxlint-config` is the oxlint counterpart of `@ver0/eslint-config` — shared oxlint configs for the VoidZero
stack. Each config module is imported individually by consumers into `oxlint.config.ts` (or the `lint` block of
`vite.config.ts`); `.oxlintrc.json` cannot extend npm packages.

**Exports map:** `"./*": "./configs/*"`.

## Architecture

```text
configs/              # Oxlint config modules (one per concern)
  javascript.js       # Core + unicorn/import/promise rules
  typescript.js       # TS rules, type-aware; typescriptUnsafe named export
  react.js            # react + react-hooks rules
  node.js             # Node env/globals + node plugin rules (ESM flavor)
  browser.js          # Browser env + confusing-globals restriction
  browser-globals.js  # Confusing browser globals list, consumed by browser.js
  vitest.js           # Test file rules
utils/
  globs.js            # Shared glob patterns (GLOBS.JS, GLOBS.TS, GLOBS.TEST)
```

## Conventions

Rules scoped to `configs/`, `utils/`, `package.json` and `.npmignore` live in `.claude/rules/` and load when a
matching file is read. Three invariants must hold before any file is read, because a new file is written, not read:

- A config module is one JSON-serializable `OxlintConfig` default export with a hand-written `.d.ts` sibling.
- A module that only adds an environment or scoped rules carries no top-level `plugins` or `categories`.
- A new module is registered in the composition test and the type-declarations test in `configs/configs.test.js`.

## Release

Automated via semantic-release: `release.yml` runs after the `CI` workflow succeeds on `master` (react-hookz
practices). npm publishing uses trusted publishing (OIDC) — no `NPM_TOKEN`; GitHub operations use the `GH_TOKEN` PAT
secret. Commit messages follow conventional commits (`fix:`, `feat:`, etc.).

`conventional-changelog-conventionalcommits` stays on major 9 until `@semantic-release/release-notes-generator` renders
with `conventional-changelog-writer` 9 — major 10 cannot render under writer 8, and `release.test.js` fails on it.
