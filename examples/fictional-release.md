# Fictional example (invented project, for illustration only)

Raw change list given by the developer:

> fixed csv export missing tax, added currency arg to exportCsv,
> bumped lodash, renamed a helper

Grouped by intent → three commits, not one:

```
fix(export): include tax total in CSV rows

Invoices exported without tax, so accounting totals never matched
the dashboard.
```

```
feat(export): require explicit currency in exportCsv

Exports silently assumed USD. Callers now pass the currency so
multi-currency shops stop getting mislabelled files.

BREAKING CHANGE: `exportCsv()` now requires a `currency` argument.
```

```
chore(deps): bump lodash to 4.17.21
```

The helper rename rides with the feature commit (same intent).
Changelog entry:

```markdown
## [2.0.0] - 2026-01-15

### Changed
- **BREAKING** CSV exports now require a currency to be chosen.
  Migration: pass `currency` (e.g. `"EUR"`) to `exportCsv()`.

### Fixed
- CSV exports now include the tax total per row.
```

Semver: **major** — the required `currency` argument breaks callers.
Testing note for the PR: "Unit tests: `npm test` — 142 passing.
Manual: exported a EUR invoice and checked totals against dashboard."
