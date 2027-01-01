# Install

There are three ways to install:

- The Claude Code plugin installs all skills and commands, and updates from inside Claude Code.
- `npx skills` installs skills, for any agent.
- `npx @meabed/skills` installs skills, commands, prompts, rules, and agent definitions, for the agent you name.

## Claude Code Plugin

```text
/plugin install meabed-agent-kit --marketplace meabed/agent-kit
```

Commands from the plugin start with its name: `/meabed-agent-kit:verify`.

## Skills Only

Use the official skills.sh installer:

```sh
npx skills add meabed/agent-kit --list
npx skills add meabed/agent-kit
npx skills add meabed/agent-kit --all
```

Install one skill for selected agents:

```sh
npx skills add meabed/agent-kit \
  --skill pyramid-communication \
  --agent codex \
  --agent claude-code \
  --yes
```

Add `--global` to make skills available in every project:

```sh
npx skills add meabed/agent-kit \
  --skill '*' \
  --agent '*' \
  --global \
  --yes
```

The skills.sh installer reads `skills/*/SKILL.md`. It does not install the commands, prompts, or
agent definitions stored elsewhere in this repository.

From inside this repository, force the official installer so `npx` does not choose the local
`skills` command:

```sh
npx --package=skills skills add meabed/agent-kit --list
```

## Full Collection

Run the npm package without adding it to the project:

```sh
npx @meabed/skills list
npx @meabed/skills install all --dry-run
npx @meabed/skills install all
```

There are no standalone agent definitions yet. Files added under `agents/` will be included in the
npm package automatically.

Install for one agent:

```sh
npx @meabed/skills install claude-code
npx @meabed/skills install codex
npx @meabed/skills install github-copilot
```

Install only one kind:

```sh
npx @meabed/skills install claude-code --type command
npx @meabed/skills install codex --type skill
npx @meabed/skills install github-copilot --type prompt
npx @meabed/skills install claude-code --type rule
npx @meabed/skills install claude-code --type agent
```

Install one named item, or leave one out:

```sh
npx @meabed/skills install codex pyramid-communication
npx @meabed/skills install all --exclude dependency-updater
```

Useful options:

| Option            | Meaning                                                 |
| ----------------- | ------------------------------------------------------- |
| `--cwd <path>`    | Install into another project folder                     |
| `--type <kind>`   | Choose `skill`, `command`, `prompt`, `rule`, or `agent` |
| `--exclude <ids>` | Leave out one or more comma-separated names             |
| `--dry-run`       | Print planned changes without writing files             |
| `--force`         | Replace different files that already exist              |

Without `--force`, the installer keeps existing files when their contents differ.

## Plugin Folders

Create a complete plugin folder:

```sh
npx @meabed/skills plugin claude-code --out ./plugins
npx @meabed/skills plugin codex --out ./plugins
```

The Claude Code folder contains commands, prompts as commands, skills, rules as skills, and agent definitions. The
Codex folder turns every item into a skill so Codex can load it.

## Where Files Go

Each agent uses different folders. For example:

- Claude Code commands go to `.claude/commands/`.
- Codex skills go to `.agents/skills/`.
- GitHub Copilot prompts go to `.github/prompts/`.
- Gemini CLI commands go to `.gemini/commands/`.
- Claude Code rules go to `.claude/rules/`, where every session loads them.

See [Installation paths](installation-paths.md) for the complete table.
