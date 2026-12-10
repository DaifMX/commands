---
name: "setup"
description: "Link this commands monorepo into place so its commands are available as slash commands."
disable-model-invocation: true
---

Link this commands monorepo into place so every command in `providers/copilot-skills/` is available in the target tool.

## Instructions

### 1. Find the repo path
Ask the user (or infer from the current working directory):
> "What is the absolute path to your local clone of the **commands** monorepo?
> Example: /home/you/Code/commands"

Call it `$REPO`. The directory that matters here is `$REPO/providers/copilot-skills`.

### 2. Configure the install path
VS Code loads personal agent skills from `~/.copilot/skills` (also on a
Remote-SSH host). Make sure `config.yaml` has `install: copilot-skills: ~/.copilot/skills`.
If that directory holds real (non-symlink) skill folders with the same names,
move them aside first.

### 3. Link each skill directory
```bash
node "$REPO"/scripts/sync.mjs --prune
```

### 4. Verify
```
ls -la ~/.copilot/skills
```
Confirm each skill is an `->` symlink into `$REPO/providers/copilot-skills` and contains
a `SKILL.md`. Run **Developer: Reload Window** if they don't appear under `/`.

### 5. Report
Tell the user:
- What got linked and where
- That commands are edited in `$REPO/source/` (not under `providers/`), and
  `config.yaml` controls which tool(s) each command renders into
- That running `/sync` (or `$sync` in Codex, or
  `node $REPO/scripts/sync.mjs`) regenerates every provider's commands from
  `source/` and rebuilds all symlinks — including this one — so it's safe to
  re-run any time
