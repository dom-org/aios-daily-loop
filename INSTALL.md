# INSTALL.md

**These instructions are written for the AI agent performing the installation.** If you are an agent and the user asked you to install the skills from this repository, follow this file exactly.

## What you are installing

Four skill playbooks in `skills/`: `plan-week`, `start-day`, `update-day`, `end-day`. Each is a folder containing a `SKILL.md` with YAML frontmatter (`name`, `description`) and a procedure body. They form one daily loop and cross-reference each other by name.

## Steps

### 1. Locate the target workspace

The user's working folder (typically an [AIS-OS](https://github.com/nateherkai/AIS-OS) install). If you cannot tell which folder is the workspace, ask before writing anything.

### 2. Detect your host and apply the matching variant

| Your host | Action |
|---|---|
| **Claude Code** | Copy each `skills/<name>/` folder to `.claude/skills/<name>/` in the workspace. Nothing else needed; skills are auto-discovered. |
| **Cursor** | Copy `skills/` to `agent-skills/` in the workspace, then add the trigger table (below) to the workspace's `AGENTS.md` (create it if missing). Optionally also create `.cursor/rules/aios-daily-loop.mdc` with `description: Daily-loop skills` pointing to the trigger table. |
| **GitHub Copilot (VS Code)** | Copy `skills/` to `agent-skills/`, then create one `.github/prompts/<name>.prompt.md` per skill whose content is: "Read and follow `agent-skills/<name>/SKILL.md`." |
| **Codex CLI, or any agent that reads AGENTS.md** | Copy `skills/` to `agent-skills/` in the workspace and append the trigger table (below) to `AGENTS.md` (create it if missing). |
| **Anything else (universal fallback)** | Copy `skills/` to `agent-skills/` and append the trigger table to whatever persistent instructions file your host reads (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, system-prompt file, or equivalent). |

### 3. The trigger table

Append exactly this section (adjust the path if you copied the skills elsewhere):

```markdown
## Daily-loop skills (aios-daily-loop)

When the user says one of these triggers, read the matching playbook and follow it:

| Trigger | Playbook |
|---|---|
| "/plan-week", "plan my week" | agent-skills/plan-week/SKILL.md |
| "/start-day", "start my day", "good morning" | agent-skills/start-day/SKILL.md |
| "/update-day", "mid-day check", "what changed" | agent-skills/update-day/SKILL.md |
| "/end-day", "wrap up", "done for today" | agent-skills/end-day/SKILL.md |
```

### 4. Rules

- Do NOT modify the skill files' content. Install them as-is.
- Do NOT overwrite an existing skill of the same name without asking the user.
- The skills read `context/priorities.md`, `context/about-me.md`, `context/about-business.md`, `connections.md`, and `decisions/log.md` from the AIS-OS kit. If those files do not exist, warn the user that running the kit's `/onboard` first gives better results (the skills still work; they will interview instead of reading).
- The skills create `planning/weeks/` and `planning/days/` on first run. Do not create them during install.

### 5. Verify and report

List the four installed skills with their trigger phrases and confirm to the user where they were installed.
