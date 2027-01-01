---
name: root-cause-investigation
description: Find why a bug or failure happens before changing code. Use when values are wrong, behavior changed, failures come and go, a problem needs to be reproduced, or a visible symptom may come from a deeper issue.
---

# Investigate root causes

1. Restate the observed behavior, expected behavior, affected environment, frequency, and available
   evidence. Separate confirmed facts from assumptions.
2. Reproduce the failure through the narrowest real interface available. Preserve logs, inputs,
   outputs, timestamps, and version or commit context.
3. Trace the execution and data path end to end inside the current repository. Cite exact
   `path:line` evidence and inspect recent history when it can explain intent.
4. Read sibling or reference repositories only when they are relevant; do not modify them unless the
   request explicitly includes them.
5. Write down the possible causes, and run the quickest check that can rule each one out. Do not
   change a timeout, add a retry, swallow an error, or loosen a check to make the symptom go away.
6. Search the in-scope repository for the same failure pattern after confirming the mechanism.
7. State the root cause as a chain that someone else can test: under this condition, this code does
   this, which causes what was seen, and here is the evidence.
8. If the user asked for a fix, make the smallest change that removes the cause, with a test that fails
   without it. Otherwise stop after the diagnosis.
9. Reproduce the original path after the fix and run the required repository gate.

Give the root cause first, then the evidence, the causes you ruled out, the other places it affects,
and what is still uncertain.
