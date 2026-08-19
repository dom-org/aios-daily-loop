---
name: start-day
description: Morning kickoff. Reads this week's plan, yesterday's day note, and your priorities, asks how you are and what is on your plate, then writes a time-blocked plan for today with a clear first action. Trigger on "start my day", "start-day", "good morning", "what's today", or as a morning ritual.
---

# Start Day

The morning kickoff. Turns the week plan into a concrete, time-blocked today
and points at the first move.

Part of the daily loop: `plan-week` sets the week, **`start-day` opens the
day**, `update-day` keeps it on course, `end-day` closes it.

## Where things live

**Reads:**
- `planning/weeks/<YYYY>-W<WW> - Week Plan.md` : this week's plan. The
  `## TL;DR - Simple View` section drives today's focus. If there is no plan
  for the current week, say so and offer `/plan-week` first; if the user
  declines, fall back to `context/priorities.md` alone.
- `planning/days/<yesterday's date>.md` : yesterday's note, for carryover.
  Look at its `## End` section first (it lists what rolled forward), then any
  unfinished items from its `## Start` plan.
- `context/priorities.md` : the priority frame.
- `connections.md` : check whether a calendar is wired. If it is, pull today's
  events through it. If not, skip the calendar cleanly and simply ask the user
  "any meetings or fixed commitments today?". Never block the kickoff on a
  missing connection.

**Writes:** a `## Start - <time>` section to `planning/days/<YYYY-MM-DD>.md`.

> **First run:** if `planning/` or `planning/days/` do not exist yet, create
> them silently. If there is no yesterday note, skip carryover without comment.

## Execution

1. **Check in.** Open by asking how the user is and whether anything new landed
   since yesterday (a message, a request, a fire). One question, not a survey.
   Fold the answer into the plan.
2. **Today's focus.** From the week plan's Simple View, pick today's priorities
   and group them **by project** (same buckets as `plan-week`), ordered
   highest-leverage first.
3. **Flags.** Mark what is **due today** or **overdue**, and list **carryover**
   from yesterday's note (started-not-finished, or explicitly rolled forward).
4. **Agenda.** Lay out today's meetings and fixed commitments (from the
   calendar connection or the user's answer). Fit the focus work into the gaps.
5. **Time blocks.** Propose a realistic day: block the top items into the open
   slots around meetings, protecting deep-work time for the highest-leverage
   task. Be honest about how many hours actually exist; the user's time is the
   constraint.
6. **First action.** Name the single first move, concrete enough to start
   without thinking: a file to open, a message to send, a command to run.

Write the Start section to today's daily note. Keep it scannable. This is read
in a few minutes with coffee, not studied.
