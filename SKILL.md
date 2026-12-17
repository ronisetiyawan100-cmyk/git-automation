---
name: git-automation
description: Write clean Git commit messages, pull-request descriptions, changelogs, and release notes from a diff or a list of changes — grouped by type, honest about breaking changes and untested areas, ready to paste into GitHub/GitLab. Use when the user asks for a commit message, PR description, changelog, release notes, version bump advice, or says "bikin commit message", "deskripsi PR", "changelog", or similar.
---

# Git Automation

Turn a messy diff into history other developers can actually read:
commit messages that explain *why*, PR descriptions a reviewer can
approve without guessing, and changelogs users can act on. Never invent
tests that were not run, never hide a breaking change, never claim a
fix that is not in the diff.

## 1. Read the change before writing anything

- Prefer the real diff (`git diff`, `git diff --staged`, or the PR diff)
  over the user's summary. If only a summary exists, say the output is
  based on the summary and may miss details.
- Group changes by intent, not by file: feature, fix, refactor, docs,
  test, chore, performance, style. One commit = one intent. If a diff
  mixes unrelated intents, propose a split with the exact file groups.
- Flag anything risky you can see: secrets or tokens in the diff,
  generated files committed by hand, debug prints, commented-out code,
  TODOs without an owner, dependency bumps hiding inside a feature.

## 2. Commit messages

Format (Conventional Commits style, see `guides/commit-messages.md`):

```
type(scope): imperative summary, max ~72 chars

Why this change exists, in 1–3 sentences. What breaks or improves.
Notes a future reader needs: migration, flag, follow-up.

BREAKING CHANGE: what callers must do differently (only if true)
```

Rules:
- Summary in imperative mood ("add", "fix", "remove"), no period at end.
- The body explains why, not a file-by-file repeat of the diff.
- `fix` only for a bug that existed; new behaviour is `feat`.
- Breaking changes always get the footer, even if the summary sounds small.

## 3. Pull-request descriptions

Use `templates/pr-description.md`. A reviewer should learn, in order:
what changed, why, how it was tested (exact commands and results —
"not tested" is an honest, acceptable answer), screenshots for UI,
risks and rollback, and what is deliberately out of scope.
Link the issue/ticket if one exists; never invent an issue number.

## 4. Changelogs and release notes

Use `templates/changelog-entry.md` and `guides/pr-and-changelog.md`.
Group by Added / Changed / Fixed / Removed / Security. Write for the
user of the software, not the author: "Exports now include tax totals"
beats "refactor export module". Every breaking change gets a migration
line: what to change, in one sentence.

Version bump advice (semver): breaking → major, new feature → minor,
fix only → patch. State the reasoning in one line; the human decides.

## 5. Release checklist

Before tagging, walk `templates/release-checklist.md`: tests green,
changelog updated, version bumped in every place it lives, migration
notes written, rollback path known. Report unchecked items plainly
instead of assuming they were done.

## Output style

- Give ready-to-paste text in code blocks, one block per artifact.
- Offer at most two variants (short / detailed) when length is a real
  choice; otherwise give one good version.
- Match the repository's existing language and conventions when visible
  in recent commits; otherwise default to English.
- End with anything you could not verify from the diff, in one line.
