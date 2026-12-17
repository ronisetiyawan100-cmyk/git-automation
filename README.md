# Git Automation

An agent skill that turns a diff into clean Git history: commit
messages, pull-request descriptions, changelogs, and release notes —
grouped by intent, honest about breaking changes and untested areas.

## What's inside

- `SKILL.md` — the main workflow: read the diff, group by intent,
  write the artifact, flag what could not be verified.
- `guides/commit-messages.md` — Conventional Commits types, scopes,
  breaking-change footers, and before/after examples.
- `guides/pr-and-changelog.md` — what reviewers and users each need,
  semver bump rules, migration lines.
- `templates/pr-description.md` — ready-to-paste PR template.
- `templates/changelog-entry.md` — Keep-a-Changelog style entry.
- `templates/release-checklist.md` — pre-tag checklist.
- `examples/fictional-release.md` — a labelled fictional example,
  from raw change list to finished artifacts.

## Principles

- One commit, one intent. Mixed diffs get a proposed split.
- Never invent tests, issue numbers, or fixes not in the diff.
- Breaking changes are always called out, with a migration line.
- "Not tested" is an acceptable, honest answer.

## License

MIT — see `LICENSE`.
