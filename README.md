# Agents

Install a [standalone skill](#install-skills) or use a [team of native OpenCode agents](#set-up-the-opencode-team). Neither requires a plugin. Skills describe how to do a task; agents define who does it and which tools they can use.

**Available now:** [file-pr](skills/file-pr/SKILL.md) opens a GitHub pull request or GitLab merge request from your current branch. It checks for duplicates, returns the verified URL, and never merges. Try asking: “Open a PR for this branch against `main`.”

## Install skills

Choose one of the following [Skills CLI](https://github.com/vercel-labs/skills) commands. Both copy the selected skills globally. Omit `-g` to install in the current project instead.

**Only `file-pr`**

```sh
npx skills add begenchgeldyev/agents --skill file-pr -a opencode -g --copy
```

**All skills in this repository**

```sh
npx skills add begenchgeldyev/agents --skill '*' -a opencode -g --copy
```

For a manual install, copy the entire `skills/file-pr/` directory, including `references/`, into `~/.config/opencode/skills/`.

## Set up the OpenCode team

The [orchestrator](agents/orchestrator.md) handles small tasks directly. For larger tasks it can ask OpenCode's built-in `explore` agent to locate relevant code, then delegate only the work needed:

| Agent | Responsibility |
| --- | --- |
| [architect](agents/architect.md) | Compare approaches and risks without changing files. |
| [fixer](agents/fixer.md) | Implement a scoped change. |
| [designer](agents/designer.md) | Implement interface and interaction changes. |
| [reviewer](agents/reviewer.md) | Check the supplied diff against the goal without changing files. |
| [verifier](agents/verifier.md) | Check the result and request approval before running shell commands. |

Run `opencode debug agents` in the target project first. If a plugin or global config already defines these names, try the team in a clean profile instead of mixing roles. The fixer and designer request approval for edits; the architect and reviewer have no shell or edit tools.

From a checkout of this repository, set `project` to your target repository and copy the agent files. This is separate from installing skills. `-i` asks before overwriting a file.

```sh
project=/path/to/your/project
mkdir -p "$project/.opencode/agents"
cp -i agents/*.md "$project/.opencode/agents/"
```

Select `orchestrator` in OpenCode. To make it the default for new sessions, copy [opencode/opencode.jsonc](opencode/opencode.jsonc) into the project's `.opencode/` directory **only if you have no existing configuration**. Otherwise add `"default_agent": "orchestrator"` to your existing config. Skip this step to keep your current default.

Run `opencode debug agents` from the target project to check discovery. Try: “Find where this project validates input. Ask the reviewer to check the current diff for missing cases. Don't edit files.”

No models are pinned. Subagents inherit the session model unless you configure an override. Keep credentials, private endpoints, and personal model choices out of shared files. See [OpenCode agents](https://opencode.ai/docs/agents/) for global installation and permissions.
