# Commit messages

## Types

| Type | Use for |
|---|---|
| `feat` | New behaviour a user can see |
| `fix` | A bug that existed before this change |
| `refactor` | Same behaviour, different structure |
| `perf` | Faster / lighter, same behaviour |
| `docs` | Documentation only |
| `test` | Tests only |
| `chore` | Tooling, dependencies, housekeeping |
| `style` | Formatting only, no logic change |

## Scope

The area touched, in the repo's own vocabulary: `feat(auth):`,
`fix(export):`. Skip the scope if the change is truly global — a fake
scope is worse than none.

## Before / after

Bad: `update stuff`, `fix bug`, `wip`, `final final`

Good:

```
fix(export): include tax total in CSV rows

Invoices exported without tax, so accounting totals never matched
the dashboard. Tax is now computed per row from the stored rate,
not re-derived, so historical exports stay reproducible.
```

## Breaking changes

Any change that forces callers/users to act differently gets:

```
BREAKING CHANGE: `exportCsv()` now requires a `currency` argument.
```

…plus, in the changelog, one migration sentence. If you are unsure
whether it breaks, say so in the PR instead of staying silent.

## Splitting a mixed diff

Group files by intent and propose one commit per group, in dependency
order (refactor first, then the feature that uses it). Never propose
splitting a single logical change across commits just to look busy.
