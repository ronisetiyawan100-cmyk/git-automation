# Release checklist

- [ ] Tests green on the release commit (note the command + result)
- [ ] Changelog entry written, breaking changes have migration lines
- [ ] Version bumped everywhere it lives (package file, docs, badges)
- [ ] Semver bump matches the changes (major/minor/patch + reason)
- [ ] Migrations tested up — and down, if a down-step exists
- [ ] No secrets, debug prints, or hand-edited generated files in diff
- [ ] Rollback path known and written in the release notes
- [ ] Release notes written for users, not authors
- [ ] Tag created from the exact commit that was tested
