---
name: migration-parity-check
description: Check that a replacement keeps the behavior that must not change. Use during rewrites, language migrations, service changes, or work based on a reference branch or sibling repository. Compare real behavior before removing the old path.
---

# Check migration parity

## Decide what must stay the same

Name exactly what you compare with: a commit, branch, release, set of fixtures, deployed service, or a
sibling repository that you only read. Before changing code, record what callers can see: results, edge
cases, errors, side effects, order, and generated files.

Treat sibling repositories as read-only unless the user explicitly includes them as write targets.
Do not infer that every internal detail must match. Separate:

- external behavior that must remain stable;
- intentional contract changes approved for the migration;
- internal implementation details free to change.

## Build evidence

Compare what users and other systems see: saved output files, API responses, database changes, command
output, screenshots, or generated files. For risky logic, write the comparison before the
replacement.

Write the new code for the current behavior directly. Do not add an alias or wrapper to hide callers
that have not moved yet. Remove the old code once the agreed switch is complete.

## Verify

Run both implementations or compare the reference and replacement against identical fixtures.
Explain every difference as intended, irrelevant, or a defect. Run focused parity tests, the full
repository gate, and a live check when the migrated behavior has a running interface.

Return a table of what was compared and its result, the intended differences, the old code removed, the
evidence, and what was not checked.
