---
name: parallel-agent-execution
description: Split work between agents only when the user or repository rules ask for it. Use for tasks that can be divided into separate parts without agents editing the same files, then combine their work into one checked result.
---

# Run parallel agents

A large task is not a reason to split it. Use several agents only when the user or the repository allows
it, and at least two parts can be finished without waiting for each other.

1. Read enough of the repository to know which files each part will change, and what the parts share.
2. Give each part a clear result and its own files. Keep shared files with the main agent, or give them
   to exactly one other.
3. Tell each agent the goal, the repository rules that apply, the files it may change, the evidence to
   bring back, and when to stop. When you want an independent check, do not tell it your conclusion.
4. Keep sibling repositories and external systems read-only unless they are explicitly in scope.
5. Prevent two agents from editing the same file. Never revert or overwrite another agent's work.
   Agents that run the product need their own worktree, ports, and database. Run one full test suite
   or native build at a time on a machine.
6. Follow the progress, and tell an agent when something you learned changes its part.
7. Read every result and the combined diff yourself. Make names, types, tests, and docs agree, and
   finish what an agent left open.
8. Run the focused checks for each part, and every required check once after combining them.

Return one result, not a collection of agent reports. Say who changed what, what you had to bring in
line, which checks ran, and what could still go wrong between the parts.
