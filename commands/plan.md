---
description: Inspect the repository and plan a complex or unclear change before editing files.
argument-hint: <goal or change>
---

Write a plan based on what is in the repository. Do not edit files.

1. Read the applicable repository instructions and inspect the live implementation.
2. Write down the goal, what will change, what will not, and what will prove that it works.
3. Find everything the change touches: callers, APIs, generated files, tests, docs, and deployment.
4. List the smallest steps that make sense, with the files each one changes, what it waits for, and the
   check after each risky one. Prefer steps that can ship alone, and say which can run in parallel.
5. Separate facts, assumptions, decisions, and unresolved questions.
6. Ask only for decisions that cannot be discovered safely and would materially change the result.
   Ask them all together.
7. End with every check to run before the work counts as done.

Wait for confirmation when the user requested plan-first execution. Otherwise return the plan only.
