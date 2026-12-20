---
description: Bring this repository in line with a pattern that recently changed in a sibling repository.
argument-hint: <sibling repo or path> [number of commits]
---

A sibling repository that plays the same role changed how it does something. Bring the current
repository in line with that change.

1. Read the recent commits in the named sibling (default 10). For each relevant one, state what
   changed, why, and the pattern the sibling follows now. Skip commits that only change business
   logic specific to that repository.
2. Read the current repository's instructions. A rule there beats the sibling's convention; report
   the conflict instead of overriding it.
3. Search the current repository for every place that should follow the new pattern: code, config,
   tests, docs, scripts, and generated clients. Count the matches before editing.
4. Apply the same approach, names, and structure. Only business logic may differ. Regenerate
   generated files through the repository's own workflow; never hand-edit them.
5. Remove what the old pattern left behind in the same change. Do not keep an alias, fallback, or
   compatibility path for the old way.
6. Treat the sibling as read-only. If it needs a change too, describe exactly what and where.
7. Run the focused checks, then the repository's full gate.
8. Report what changed here, every divergence you kept with its reason for the owner to decide,
   and what still differs from the sibling.

Example trigger: "I changed the CI cache setup in the API repo. Bring this one in line."
