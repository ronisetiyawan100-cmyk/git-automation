# PR descriptions and changelogs

## What a reviewer needs (PR)

1. **What** — one or two sentences, behaviour first.
2. **Why** — the problem, ticket, or user pain behind it.
3. **How tested** — exact commands and results. "Not tested: UI only,
   checked manually in Chrome" is honest and useful. Silence is not.
4. **Risk / rollback** — what could break, how to undo (revert commit,
   feature flag, migration down-step).
5. **Out of scope** — related things deliberately not done, so the
   reviewer does not hunt for them.

Screenshots or a short clip for any visual change, before/after when
the change is a fix.

## What a user needs (changelog / release notes)

- Grouped: Added, Changed, Fixed, Removed, Security.
- Written as outcomes: "Password reset links now work for 60 minutes"
  instead of "increase token TTL constant".
- Breaking changes first within their group, each with a migration
  line: what to change, in one sentence.
- No internal refactors unless they change behaviour, performance, or
  requirements (e.g. "now requires Node 20+").

## Semver bump

- Breaking change → **major**
- New feature, backward compatible → **minor**
- Fixes only → **patch**

State the bump and the one-line reason; a human makes the final call,
especially pre-1.0 where conventions vary.
