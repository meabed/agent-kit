---
description: Write simple, direct code with clear names and honest types. Use when writing or editing code.
---

# Code style

The repository's formatter, linter, and consistent practice decide. These rules apply where they are
silent. The type examples use TypeScript.

## Simple and direct

- Write the simplest clean solution that fully meets the need. Add no option, layer, or file for a
  need that does not exist yet.
- Do not add code that only passes a call along: one-line wrappers, renamed exports, getters, or a
  factory with one product. Call the owner directly.
- Use a library or framework directly, the way the rest of the repository does.
- Convert a value once, at the boundary that needs the other form.

## Readable flow

- Handle the exceptional cases first and return early. Keep the main path flat.
- Use a conditional expression for one short choice and `switch` for several branches on one value.
- Use optional chaining for a parent that may be absent and `??` for a default that must keep `0`,
  `false`, and `''`. Never use either to hide a required value that is missing.
- Catch an error only where something useful can be done. Otherwise let it reach the boundary that
  reports it.

## Names

- Use one word for one concept in the code, the documentation, and the interface.
- Say what the value means: `isEnabled`, not `flag`; `desc`, not `-1`.
- Name a function by its action and object: `countDocuments`, `markRead`.

## Types

- No `any`, double casts, non-null assertions, or comments that silence the checker. Fix the type
  where it starts, or check the value and fail clearly.
- Infer types from schemas and reuse the library's own types. Do not declare the same type twice.

## Comments

- A comment explains why: a limit, a workaround, or the bug it prevents. Do not describe what the
  next line does.
