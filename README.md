# Agents

Use a single workflow with your existing agent or install the whole collection. Each skill is self-contained, so you don't need a custom OpenCode setup.

**Available now:** [file-pr](skills/file-pr/SKILL.md) opens a GitHub pull request or GitLab merge request from your current branch. It checks for duplicates, returns the verified URL, and never merges. Try asking: “Open a PR for this branch against `main`.”

## Install for OpenCode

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

## Planned: an optional OpenCode setup

Skills describe **how to do a task**. Agents define **who does it** and what they can change. The plan is to keep both in this repository, with reusable roles in `agents/` (orchestrator, explorer, fixer, reviewer, designer) and an example configuration in `opencode/`.

The full setup will be a separate opt-in. Installing all skills won't install agents or replace your configuration. Keep credentials, private endpoints, and personal model preferences local.
