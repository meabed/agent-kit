# Installation Paths

The `@meabed/skills` command puts each file where the selected coding agent expects it.
The official `npx skills` command installs only `skills/*/SKILL.md`.

| Target           | Skills                 | Commands and prompts             | Specialist agents                 | Rules                                    |
| ---------------- | ---------------------- | -------------------------------- | --------------------------------- | ---------------------------------------- |
| `claude-code`    | `.claude/skills/*/`    | `.claude/commands/*.md`          | `.claude/agents/*.md`             | `.claude/rules/*.md`                     |
| `codex`          | `.agents/skills/*/`    | Installed as `.agents/skills/*/` | `.codex/agents/*.toml` plus skill | Installed as `.agents/skills/*/`         |
| `github-copilot` | `.github/skills/*/`    | `.github/prompts/*.prompt.md`    | `.github/agents/*.md`             | `.github/instructions/*.instructions.md` |
| `gemini-cli`     | `.gemini/skills/*/`    | `.gemini/commands/*.toml`        | `.gemini/agents/*.md`             | Installed as `.gemini/skills/*/`         |
| `opencode`       | `.opencode/skills/*/`  | `.opencode/commands/*.md`        | `.opencode/agents/*.md`           | Installed as `.opencode/skills/*/`       |
| `cline`          | `.cline/skills/*/`     | `.clinerules/workflows/*.md`     | Installed as `.cline/skills/*/`   | `.clinerules/*.md`                       |
| `roo-code`       | `.roo/skills/*/`       | `.roo/commands/*.md`             | Installed as `.roo/skills/*/`     | `.roo/rules/*.md`                        |
| `devin`          | `.agents/skills/*/`    | Installed as `.agents/skills/*/` | Installed as `.agents/skills/*/`  | Installed as `.agents/skills/*/`         |
| `all`            | Every skill path above | Every path, without duplicates   | Every agent path above            | Every rule path above                    |

Skills keep their supporting files, including `agents/openai.yaml`, references, scripts, and
assets.

Use `npx @meabed/skills plugin <claude-code|codex> --out ./plugins` to create a complete plugin
folder. The Claude Code folder turns prompts into commands and rules into skills. The Codex folder turns commands,
prompts, rules, and agent definitions into skills.
