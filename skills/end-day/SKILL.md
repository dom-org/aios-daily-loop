---
name: end-day
description: Light end-of-day close. Quick done / not-done pass against today's day note, names the carryover for tomorrow, and closes the note. Deliberately minimal; no post-mortem, no tomorrow planning. Trigger on "end my day", "end-day", "wrap up", "done for today", or as an evening ritual.
---

# End Day

The light bookend to `start-day`. A fast pass: what got done, what didn't,
what rolls to tomorrow. Deliberately minimal.

Part of the daily loop: `plan-week` sets the week, `start-day` opens the day,
`update-day` keeps it on course, **`end-day` closes it**.

## Where things live

**Reads:**
- `planning/days/<YYYY-MM-DD>.md` : today's `## Start` section (what was
  planned) and any `## Update` sections (what changed). If there is no note for
  today, say so; offer to log a quick freeform close instead, but do not invent
  a plan to grade against.
- `planning/weeks/<YYYY>-W<WW> - Week Plan.md` : only to note, in one line,
  whether the week's most important outcome moved today.

**Writes:** appends a short `## End - <time>` section to today's daily note.

## Execution

1. **Done / not-done.** Walk today's planned items (Start plan, as revised by
   any Updates). Mark each done or not. One line each, no post-mortem.
2. **Carryover.** List what rolls to tomorrow: started-not-finished items and
   anything the user explicitly pushes forward. This list is exactly what
   `start-day` reads tomorrow morning, so make it self-explanatory (a stranger
   should know what each line means).
3. **Write the End section.** Short: done items, carryover, one line on
   whether the week's key outcome moved. If a real decision was made today and
   is not yet in `decisions/log.md`, suggest logging it now.

That's it. Stop. No tomorrow plan (that is `start-day`'s job), no weekly
retrospective (do that when you run `/plan-week` on Monday, which reads the
week's day notes). If the user asks for a fuller reflection, do it in chat,
but keep the note itself lean.
