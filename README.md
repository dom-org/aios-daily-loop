# aios-daily-loop

4 skills that complete the daily loop of the [AIS-OS](https://github.com/nateherkai/AIS-OS) kit: week, day, mid-day, end of day.

| Skill | What it does |
|---|---|
| `/plan-week` | Plans your week: reads the previous plan, the daily notes, and your priorities, interviews you if anything is vague, and writes the week plan. |
| `/start-day` | Opens the day: reads the week plan and yesterday's note, asks how you are, and writes today's plan in time blocks with a clear first action. |
| `/update-day` | Adjusts mid-day: compares what got done against the morning plan, asks what changed, unblocks stalled decisions, and re-plans the remaining hours. |
| `/end-day` | Closes the day: a quick done / not-done pass, lists what rolls over to tomorrow, and closes the note. |

All four skills write to a `planning/` folder (`planning/weeks/` and `planning/days/`), created automatically on first run. The kit already anticipates this kind of growth in its `EXPANSIONS.md`; this is a natural extension of the structure.

## Install (recommended): by prompt

Open your AI agent inside your AIS-OS workspace and paste:

```
Install the skills from this repository into my workspace, following its INSTALL.md: https://github.com/lpanchorra/aios-daily-loop
```

The agent will clone the repository, read [INSTALL.md](INSTALL.md), and apply the variant for its own host: Claude Code (`.claude/skills/`), Cursor, GitHub Copilot, Codex CLI, or the universal fallback (skills folder + a trigger table in your `AGENTS.md`). Works with any agent that can read files and follow instructions.

## Manual install

Download this repository (Code > Download ZIP), then:

- **Claude Code:** copy the 4 folders from `skills/` into `.claude/skills/` of your AIS-OS.
- **Any other agent:** copy `skills/` into your workspace as `agent-skills/` and add the trigger table from [INSTALL.md](INSTALL.md) to your agent's instructions file (`AGENTS.md` or equivalent).

## Requirements

- The [AIS-OS](https://github.com/nateherkai/AIS-OS) kit installed.
- Onboarding completed (`/onboard`), so that `context/priorities.md` and the other context files exist.

## How to use

The cycle:

- **Monday:** `/plan-week`
- **Every morning:** `/start-day`
- **Mid-day (as many times as needed):** `/update-day`
- **Every evening:** `/end-day`

## Credits

Skills created by DOM as an extension of [Nate Herk's AIS-OS kit](https://github.com/nateherkai/AIS-OS), companion to his masterclass. MIT license, same as the kit.
