---
description: Set commit rules that keep you as the author, record why the change was made, and leave out tool attribution.
---

# Commit attribution

Add the rules below to the instruction file that every session loads: `CLAUDE.md`, `AGENTS.md`, or
the equivalent for the agent in use.

Before writing, read the existing instruction files and the repository's contribution policy. Update a
commit rule that already exists instead of adding a second copy. When a project or employer requires
disclosure of AI assistance, keep its rule and leave out the conflicting line below.

## Rules to add

```md
## Git

- Commit as the owner: the author and committer are the person whose repository identity is
  configured. Do not change `user.name` or `user.email`.
- No `Co-Authored-By` line for a tool, no "Generated with" line, and no tool prefix in branch names.
  Name the branch after the task.
- The commit message must make sense to someone who never saw the chat. The subject says what
  changed. Below it, write only the lines that have something to say:
  - Why: the request or the problem, in a few words.
  - Decided: the choice made, and what was rejected.
  - Checked: each command or live check that ran, with its result.
  - Left open: what is unfinished or unverified.
- When the work continues or reverses an earlier commit, name that commit.
- To pick up earlier work, read it back first: `git log --format='%h %s%n%b' -- <path>`.
- Never put secrets, customer data, private URLs, or pasted chat in a message.
- One scoped commit per finished change. Stage only the files this task changed.
- Never use `--no-verify` to get past a failing hook.
```

## Turn off the tool's own lines

An instruction asks; a setting enforces. For Claude Code, set this in `settings.json`:

```json
{
  "attribution": { "commit": "", "pr": "", "sessionUrl": false }
}
```

For another agent, find the matching setting in its current documentation. Do not guess a key.

## Link a commit to its session (optional)

Do this only when the user wants to reopen the session behind a commit. Let Git write the line, so no
agent has to remember it. Git 2.54 or later runs hooks from its configuration, next to the
repository's own hooks:

```sh
git config --global hook.agent-session.event prepare-commit-msg
git config --global hook.agent-session.command 'f() { id=${CLAUDE_CODE_SESSION_ID:-$CODEX_THREAD_ID}; [ -z "$id" ] || git interpret-trailers --in-place --if-exists doNothing --trailer "Session: $id" "$1"; }; f'
```

Then add this rule: "A Git hook adds the `Session` trailer. Do not write it, edit it, or remove it."

## Check it

1. Ask before changing global Git configuration or a settings file that other people share.
2. In a throwaway repository, make one commit from an agent session and one from a plain terminal.
3. Read both with `git log --format='%an <%ae>%n%B'`. Both name the owner and neither names a tool.
   With the hook, only the agent's commit has a `Session` line.
4. Report the files changed, the previous rule each edit replaced, and the two messages.
