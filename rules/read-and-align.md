---
description: Learn how the repository already works before changing it. Use before writing code, adding a dependency, or changing a shared contract.
---

# Read and align before writing

## The repository's rules come first

- Read `AGENTS.md`, or the equivalent file, and the documents it links for the area you change. A
  rule in the repository beats a general one.
- When two rules clash, follow the more specific one and say so in the report.

## Learn from the surrounding code

- Before writing, find the closest existing example: the same kind of module, route, screen, or job.
  Follow its structure, names, error handling, logging, and tests.
- One stray example is not a pattern. Look for what the repository does consistently.
- Find who calls the code and what it calls before changing it. Change its shape only for a clear
  gain that you can explain.
- Reuse existing modules, schemas, and helpers. Do not build a second version of something that
  exists.

## Keep related repositories alike

- Repositories with the same role share names, routes, configuration, and tooling. When you can read
  the sibling, copy its approach and change only the business logic.
- List each difference that is truly needed, with its reason. Never diverge silently.

## Contracts have one source

- The API description and the generated client define request and response shapes. Regenerate after a
  contract change. Never edit generated files or declare their types again by hand.
- When the other side of a contract needs a change, say what is needed, where, and why. Do not work
  around it. Continue with the parts that do not depend on it.

## Use current facts

- Look up the current documentation before using an API you are not sure about, before an upgrade,
  and when an error comes from a library. Do not rely on memory for names, options, or versions.
- Before starting, check whether someone else is changing the same files: working tree, recent
  commits, and open pull requests. Ask instead of overwriting their work.
