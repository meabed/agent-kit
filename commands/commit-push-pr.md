---
description: Commit the completed work, push it, and open a pull request only when requested.
argument-hint: <optional branch or PR instructions>
---

Publish only the completed, in-scope work requested by the user.

1. Inspect the branch, status, diff, remote, and repository publication rules. Preserve unrelated
   user changes; another session may be editing the same checkout.
2. Run the required verification gate before committing.
3. Respect the requested branch and publication mode. Do not invent a branch or PR when the user
   explicitly requested direct publication, and do not push when publication was not requested. Name a
   new branch after the task, never after a tool.
4. Stage only files belonging to this task, and never a secret. Split commits only when the changes have genuinely
   independent purposes.
5. Write concise commits in the repository's message style. Say why the change was made, what was
   decided, what was checked, and what is left open. Keep the configured author, and add no co-author
   or "generated with" line for a tool unless the repository requires one.
6. Push the exact commit to the intended remote. Create or update one PR only when requested.
7. Verify the local and remote commit IDs, then read the CI result for the pushed commit. When it
   fails, read the failed log and fix the cause; do not rerun it hoping for a pass.
8. Report the branch, commit SHA, push status, PR URL when applicable, verification results, and CI
   result.
