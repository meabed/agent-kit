---
description: Split work into finished parts, verify each one for real, and report what was seen. Use for any task that changes code, and when committing or reporting.
---

# Workflow

## Finish the task

- Complete the work the request needs, including its tests, documentation, and cleanup. Leave no
  stubs or half-done parts.
- Ask only for decisions that belong to the user: a product choice, anything destructive, or a change
  outside the task. Ask them together, and continue with the parts that do not depend on the answer.
- Never expose or commit a secret, delete data, or change production, real money, or someone's access
  unless the user names that exact action. "Do everything" is not that permission.

## Split the work

- Cut the work into parts that each work alone: complete, tested, and safe to ship without the next.
  A rename or a data migration is one part.
- Start with what is broken or unsafe, then what other parts wait for. Leave polish for last.
- One failure does not stop the rest. Let the other checks finish, then fix the failing part by
  itself.
- After two fixes that did not work, stop guessing. Write down what you tried and saw, and get better
  evidence: a trace, a log, or a smaller case.

## Verify for real

- Before saying that it works, see it work. Run the tests, call the endpoint, or run the script. Open
  a changed screen on a wide and a narrow window.
- Do not guess about behavior you can check.

## Git

- Commit and push only when the user or the repository's rules ask for it.
- Make one commit for each finished part, with only the files this task changed. Never use
  `--no-verify`.
- The message makes sense without the chat. The subject says what changed. The body says why, what was
  decided, what was checked with its result, and what is still open.
- Update documentation in the same change as the behavior it describes.

## Report

- Keep it short and plain: what changed, where, what was checked, and what is left.
- Say when something failed, was skipped, or was not checked. Never report a check that did not run.
