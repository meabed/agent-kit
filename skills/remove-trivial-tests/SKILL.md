---
name: remove-trivial-tests
description: Find tests that look useful but cannot catch a real bug, then remove or rewrite them. Use when reviewing tests changed on a branch, AI-written tests, fragile snapshots, tests that only repeat mock values, or when each test needs a keep, rewrite, delete, or flag decision.
---

# Remove trivial tests

Before editing, name the product, integration, permission, parsing, retry, data-write, or regression
behavior each touched test is intended to protect.

Give every test one verdict:

- **Keep:** it fails when meaningful behavior, a boundary, an integration, or a known regression
  breaks.
- **Rewrite:** it targets a useful risk but asserts structure, mocks, or incidental implementation
  instead of behavior.
- **Delete:** it only proves an import exists, a typed value is defined, a constant mirrors config, a
  mock returns its input, or a component renders without a user-visible outcome.
- **Flag:** the behavior matters, but the correct expectation or fixture cannot be discovered safely.

Do not use a coverage percentage as the verdict. Do not remove useful negative, permission,
idempotency, serialization, or integration coverage merely because it is expensive.

When rewriting, use the smallest kind of test that can see the real behavior, with the repository's
fixtures or a realistic fake. Clean up only the data the test created, so that tests running at the
same time keep theirs.

Run the changed tests first, then the checks the repository requires. Report what was removed, what was
rewritten, what each remaining test protects, and the risks that still have no test.
