---
name: spec-scaffold-tests
description: Turn an agreed behavior description into a small code outline and failing tests before implementation. Use when tests must be written first, or when defining repeated-request behavior, permissions, parsers, API rules, or a specification before coding.
---

# Generate tests from a specification

1. Read the applicable repository instructions and the agreed specification. Separate required
   behavior, explicit non-goals, open decisions, and acceptance evidence.
2. Stop for a material product decision the specification does not answer. Do not invent behavior
   merely to make a test writable.
3. Write only the empty functions, types, or routes that the tests need to call. Follow the module,
   naming, schema, and test conventions that exist.
4. Write the tests before the code. Cover the main rule, the cases that must be refused, repeated or
   simultaneous requests, and values at the limits.
5. Do not test types, imports, constants, or how mocks are connected. Test what a caller can see, not
   how often an internal function runs.
6. Run them and read each failure. It must come from the missing behavior, not from a mistake in the
   outline.
7. Write the real code only when the request includes it. Otherwise hand over the failing tests with
   the command that runs them and the behavior each one describes.
8. After the code is written, run the same tests and every required check, and confirm that the earlier
   failures now pass.
