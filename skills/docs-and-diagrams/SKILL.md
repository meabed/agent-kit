---
name: docs-and-diagrams
description: Keep documentation and diagrams in step with code changes. Use when updating a README, API docs, setup steps, architecture notes, Mermaid diagrams, commands, configuration, or instructions that are now out of date.
---

# Update documentation and diagrams

1. Identify the audience and the behavior that changed. Inspect the implementation and existing docs
   before writing.
2. Update every document the change makes wrong: README, docs index, API or schema docs, settings
   reference, runbook, code comment, or design decision.
3. Keep repository instructions about how to work; keep product and architecture explanations in
   docs. Link rather than duplicate.
4. Add a diagram only when a picture explains an order, a choice, or who owns what better than a
   sentence. Keep it small, and show what happens on failure when that matters.
5. Run each command and example before you publish it. Do not include private paths, secrets, internal
   addresses, made-up output, or old package names.
6. Remove obsolete text instead of appending a contradictory correction. Preserve historical
   records only when the repository treats them as history.
7. Validate links, anchors, code fences, Mermaid syntax, generated docs inputs, and documented
   commands. Run the repository's documentation and full gates as applicable.

Report the behavior documented, stale material removed, diagrams added or updated, and anything that
could not be verified from the repository.
