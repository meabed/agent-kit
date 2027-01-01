---
name: writing-tests
description: Write or review tests that can catch real bugs. Use for unit, integration, API, or end-to-end tests, tests written before the code, tests for fixed bugs, failure cases, fragile mocks, or unsafe test cleanup.
---

# Write behavior-focused tests

Before writing a test, state the failure mode it protects. If the answer is only that an import,
typed value, export, or constant might not exist, leave that check to the compiler, schema, linter,
or build.

1. Look at the tests that exist: their kinds, fixtures, how they stay separate, and how to run them.
2. Choose the smallest kind of test that can see the real behavior without repeating the code.
3. For a bug, write a regression test that fails for the reported behavior before applying the fix.
4. Cover the main success case, then what can go wrong here: bad input, limits, permissions, a request
   sent twice, saved or parsed data, and cleanup. Skip what does not apply.
5. Replace an outside service with a local server or a realistic fake. A mock that only returns its own
   input proves nothing. Do not check the order of internal calls unless users depend on it.
6. Make data unique per test and clean up only what that test created. Never use an unbounded delete
   that can erase parallel test data.
7. Make each run give the same result. Control time, random values, and the network the way the
   repository already does, and wait for the expected state instead of sleeping.
8. Break the code on purpose and see the new test fail for the right reason. Then run the focused
   tests and every required check.

Report the pass counts, what each new or changed test protects, and the important risks that still
have no test.
