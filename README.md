# Agent Kit

[![npm](https://img.shields.io/npm/v/@meabed/skills?label=npm)](https://www.npmjs.com/package/@meabed/skills)
[![skills.sh](https://skills.sh/b/meabed/agent-kit)](https://skills.sh/meabed/agent-kit)

The skills, commands, prompts, and rules I use with coding agents to plan a change, test it, review it, find
the cause of a bug, and ship. They are plain Markdown files. Read one before you install it.

Each has a page on [mo.ca/ai](https://mo.ca/ai), with the same request run with and without it.

## Install

**Claude Code, all skills and commands.** Type this in Claude Code:

```text
/plugin install meabed-agent-kit --marketplace meabed/agent-kit
```

**One skill, for any agent.** Run this in your project:

```sh
npx skills add meabed/agent-kit --skill writing-tests
```

It asks which agents to install for. Add `--global` to have the skill in every project.

**One command or prompt.** Name your agent, then the command:

```sh
npx @meabed/skills install claude-code verify
```

**My working rules.** Six short files that the agent follows in every task, from code style to
testing and commits. The files are yours after the install, so edit or delete what does not fit:

```sh
npx @meabed/skills install claude-code --type rule
```

**Everything, for another agent.** See which files it writes first, then run it without `--dry-run`:

```sh
npx @meabed/skills install codex --dry-run
```

The agents are `claude-code`, `codex`, `github-copilot`, `gemini-cli`, `opencode`, `cline`,
`roo-code`, and `devin`. The installer never replaces a different file with the same name, unless
you add `--force`. Restart the agent after an install.

[All install options](docs/install.md) · [Where the files go](docs/installation-paths.md)

### Ask your agent to do it

```text
Install the writing-tests skill from https://github.com/meabed/agent-kit in this project.
Run: npx skills add meabed/agent-kit --skill writing-tests --yes
Then read the installed SKILL.md and tell me in two sentences when you will use it.
```

## Use

- A **skill** loads by itself when your request matches its description. Ask as usual: "Write tests for
  `cancelOrder`." To be sure, name it: "Use the writing-tests skill."
- A **command** starts when you type it: `/verify`, or `/plan add invoice export`. From the Claude Code
  plugin it is `/meabed-agent-kit:verify`. Codex and Devin have no command files, so there it is
  installed as a skill.
- A **prompt** is text you start with. Agents with commands run it like one: `/postmortem`.
- A **rule** is always on in Claude Code, GitHub Copilot, Cline, and Roo Code. The other agents have no
  folder for rules, so there it is installed as a skill. The Claude Code plugin cannot carry rules;
  use the command above.

## Skills

| Skill                                                                      | What it does                                                                                                  |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [`agents-md`](skills/agents-md/SKILL.md)                                   | Create or clean up AGENTS.md files that tell coding agents how to work in a repository.                       |
| [`compress-worklog`](skills/compress-worklog/SKILL.md)                     | Turn long work logs or session notes into a short record another agent can continue from.                     |
| [`daisyui-design-conventions`](skills/daisyui-design-conventions/SKILL.md) | Build or review a user interface in a project that already uses DaisyUI and Tailwind CSS.                     |
| [`dependency-updater`](skills/dependency-updater/SKILL.md)                 | Update packages safely and run every required check before the change lands.                                  |
| [`design-md`](skills/design-md/SKILL.md)                                   | Create or update design.md with clear rules for colors, type, spacing, motion, and components.                |
| [`docs-and-diagrams`](skills/docs-and-diagrams/SKILL.md)                   | Keep documentation and diagrams in step with code changes.                                                    |
| [`incident-copilot`](skills/incident-copilot/SKILL.md)                     | Track what happened during an incident using logs, alerts, releases, measurements, and actions taken.         |
| [`maintain-open-source`](skills/maintain-open-source/SKILL.md)             | Triage, update and release open-source libraries end to end.                                                  |
| [`migration-parity-check`](skills/migration-parity-check/SKILL.md)         | Check that a replacement keeps the behavior that must not change.                                             |
| [`migration-review`](skills/migration-review/SKILL.md)                     | Review database migrations and data backfills before deployment.                                              |
| [`parallel-agent-execution`](skills/parallel-agent-execution/SKILL.md)     | Split work between agents only when the user or repository rules ask for it.                                  |
| [`pg-explain`](skills/pg-explain/SKILL.md)                                 | Read PostgreSQL EXPLAIN or EXPLAIN ANALYZE output and suggest query or index changes supported by the plan.   |
| [`pyramid-communication`](skills/pyramid-communication/SKILL.md)           | Rewrite a message so the main answer comes first, followed by two to four clear reasons and supporting facts. |
| [`remove-trivial-tests`](skills/remove-trivial-tests/SKILL.md)             | Find tests that look useful but cannot catch a real bug, then remove or rewrite them.                         |
| [`root-cause-investigation`](skills/root-cause-investigation/SKILL.md)     | Find why a bug or failure happens before changing code.                                                       |
| [`spec-scaffold-tests`](skills/spec-scaffold-tests/SKILL.md)               | Turn an agreed behavior description into a small code outline and failing tests before implementation.        |
| [`ui-visual-verification`](skills/ui-visual-verification/SKILL.md)         | Test a user-interface change in a real browser and collect screenshots, browser errors, and logs.             |
| [`writing-tests`](skills/writing-tests/SKILL.md)                           | Write or review tests that can catch real bugs.                                                               |

## Commands

| Command                                            | What it does                                                                                              |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| [`align`](commands/align.md)                       | Bring this repository in line with a pattern that recently changed in a sibling repository.               |
| [`apply-everywhere`](commands/apply-everywhere.md) | Find every matching case and apply the same fix across the repository.                                    |
| [`audit`](commands/audit.md)                       | Inspect a repository without changing it and report clear findings with file locations.                   |
| [`commit-push-pr`](commands/commit-push-pr.md)     | Commit the completed work, push it, and open a pull request only when requested.                          |
| [`holistic-pass`](commands/holistic-pass.md)       | Review the whole change one last time and fix any remaining related issues.                               |
| [`plan`](commands/plan.md)                         | Inspect the repository and plan a complex or unclear change before editing files.                         |
| [`report`](commands/report.md)                     | Summarize what changed, what was checked, key decisions, and any remaining blockers.                      |
| [`security-review`](commands/security-review.md)   | Check dependencies, sign-in rules, secrets, and automated build or release changes for security problems. |
| [`verify`](commands/verify.md)                     | Run every required check, fix related failures, and prove the change works.                               |

## Prompts

| Prompt                                                       | What it does                                                                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [`commit`](prompts/commit.prompt.md)                         | Write a conventional commit message and pull request description from the actual work.                        |
| [`commit-attribution`](prompts/commit-attribution.prompt.md) | Set commit rules that keep you as the author, record why the change was made, and leave out tool attribution. |
| [`postmortem`](prompts/postmortem.prompt.md)                 | Write a factual, blameless incident report from the available evidence.                                       |
| [`review`](prompts/review.prompt.md)                         | Review a diff for bugs, security problems, and changes that could break existing behavior.                    |

## Rules

| Rule                                              | What it does                                                                           |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [`change-discipline`](rules/change-discipline.md) | Keep each change as small as the task allows, and finish every part of it.             |
| [`code-style`](rules/code-style.md)               | Write simple, direct code with clear names and honest types.                           |
| [`design-patterns`](rules/design-patterns.md)     | Put logic where it belongs, check untrusted data once, and make repeated writes safe.  |
| [`read-and-align`](rules/read-and-align.md)       | Learn how the repository already works before changing it.                             |
| [`testing-and-ci`](rules/testing-and-ci.md)       | Run the right check at the right time, and write only tests that can catch a real bug. |
| [`workflow`](rules/workflow.md)                   | Split work into finished parts, verify each one for real, and report what was seen.    |

## Update and remove

```sh
npx skills update                 # skills installed with npx skills
npx skills remove writing-tests
```

In Claude Code, `/plugin` updates or removes the plugin. For files from `npx @meabed/skills`, run the
install again with `--force`, or delete them.

## Change something

```sh
git clone https://github.com/meabed/agent-kit.git
cd agent-kit
bun install
bun src/cli.ts install claude-code --cwd /path/to/project --dry-run
```

[How to write instructions](docs/authoring.md) and [how a release works](docs/releasing.md). The rules for
this repository are in [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
