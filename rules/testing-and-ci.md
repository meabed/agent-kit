---
description: Run the right check at the right time, and write only tests that can catch a real bug. Use when writing tests, running checks, or reading a CI failure.
---

# Testing and CI

## Run the right check

- While working, run the fastest check that covers the change: one test file, or the type check and
  lint of the files you touched.
- Run every required check once when the change is complete, before the commit.
- After a failure, rerun the failing test, then its suite once. Repeat everything only when the fix
  touches code that the passed checks cover.
- Use the repository's scripts. They carry the setup, isolation, and timeouts.
- Read the CI result after a push. Work with an unread result is not finished.

## Write tests that can fail

- Before writing a test, name the bug in this code that would make it fail. If there is none, do not
  write it.
- Do not test what the compiler proves, a constant restated, a mock returning what it was given, or
  the behavior of a library.
- Check the actual value the code produced. Cover branches, edge cases, permissions, errors, and
  saved effects.
- A change in behavior adds or updates a test. Never delete a test that protects real behavior.

## Make tests reliable

- Wait for the state you check. Never wait for a fixed time.
- Replace external services with test versions, not your own code.
- A test that passes on a second try is still broken. Find the cause.
- Remove only the data the test created. Never send a test email or payment to a real person.

## When a check fails

- Read the log and fix the cause. Do not rerun and hope, raise a timeout, add a retry, skip the test,
  or weaken what it checks.
- To learn whether the change caused it, run the same check on the unchanged commit in a separate
  worktree. If it fails there too, report it and fix it in its own commit.
