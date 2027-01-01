---
description: Keep each change as small as the task allows, and finish every part of it. Use when implementing, refactoring, renaming, or updating dependencies.
---

# Change discipline

## Scope

- Make the smallest change that fully meets the request. Callers, tests, and documentation that the
  change affects are part of it.
- Do not change configuration, tooling, defaults, or behavior outside the task. When one seems
  necessary, ask first. Report other problems you notice instead of fixing them on the way.
- A refactor keeps behavior: results, defaults, order of side effects, errors, and public contracts.
  When you cannot show that two versions behave the same, leave that part and discuss it.
- Reworking a screen or flow keeps every convenience it had.
- Never edit generated or vendored files. Fix the source and regenerate.

## Replace completely

- In code you control, do not leave the old and new way side by side: no aliases, second code paths,
  or switches back to the old behavior.
- A published API or stored data has users you cannot see. Ask before breaking it, and move stored
  data with one migration.
- A default for a missing value is fine. A branch that still understands the old shape is not.
- A rename is one complete pass: files, types, variables, routes, tests, text, and documentation.
  Search for the old name afterwards and confirm that none is left.
- Apply a changed pattern everywhere it appears.

## Leave nothing behind

- Delete what this change made unused, in the same change: code, fields, types, exports, and
  dependencies. Report unused code that was already there.
- Load only the data the caller uses, once.

## Dependencies

- Prefer the platform and the libraries already installed. Add a dependency only when it replaces
  real work, and choose a maintained one.
- Use the version that related projects share, or the latest stable one. Do not update others on the
  way, and never downgrade one.
- Read the release notes before a major upgrade.
- Do not add a call to a deprecated API.
