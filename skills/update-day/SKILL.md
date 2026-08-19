---
name: update-day
description: Mid-day optimizer. Re-reads today against the morning kickoff, marks what is done / in-progress / not-started, asks what changed since the morning, forces clarity on any decision that is stalling momentum, and re-plans the remaining hours. Runs as many times a day as needed; appends a timestamped update each time. Trigger on "update my day", "update-day", "mid-day check", "where am I", "what changed", or any time the day feels off-plan.
---

# Update Day

The mid-flight bookend, between `start-day` and `end-day`. `start-day` sets the
plan; `end-day` closes the books. **`update-day` optimizes the day while it is
still happening**: it catches drift early, forces the decisions that are
quietly blocking progress, and re-plans the hours that are left.

It is not a status log. Its job is to make the rest of today better than it
would have been. Re-runnable: run it once after lunch, or three times on a
chaotic day; each run appends a new timestamped update.

## Where things live

**Reads:**
- `planning/days/<YYYY-MM-DD>.md` : today's note: the `## Start` section (the
  morning plan) and any earlier `## Update` sections from today. If there is no
  Start section yet, say so and offer `/start-day` first.
- `planning/weeks/<YYYY>-W<WW> - Week Plan.md` : this week's plan, for the
  focus frame and the "single most important outcome."
- **The user.** In the base kit there is no automatic feed of new signal, so
  the user IS the signal source: ask directly what changed since the morning
  (new requests, new blockers, priority shifts, anything that landed). If
  `connections.md` shows a wired inbox, calendar, or task tool, check it too.

**Writes:** appends a `## Update - <time>` section to today's daily note. May
also adjust today's block plan in place. Adjusting the **week plan** is
offered, not automatic: surface the change and let the user approve it.

## Execution

1. **Progress delta.** Walk the morning's planned items and mark each:
   **done**, **in-progress**, or **not-started**. Fast, one line each.

2. **What changed since morning.** Ask, then listen. Surface anything that
   should reshape the day: a new priority declared, a fresh request, a task
   that just landed, a commitment that moved. This is where a day silently goes
   off-plan; name it out loud.

3. **Decisions that need making.** Find the open decision points that are
   stalling momentum: the "I'll figure it out later" forks that are actually
   blocking a task from moving. Force each one: state the decision, the
   options, the tradeoff, and a recommendation. **Bringing clarity to today's
   decisions is the core mission.** An unmade decision is the most expensive
   thing on the board. When one gets made, suggest logging it in
   `decisions/log.md`.

4. **Blockers.** For every not-done item, name what is actually stalling it:
   waiting on someone, missing input, an unmade decision (from step 3), or a
   technical wall. For each, name the unblock: the specific next move.
   Distinguish *blocked* (cannot proceed) from *not-started* (could, just
   hasn't).

5. **Re-optimize the rest of the day.** Given the delta, the changes, and the
   decisions just made, lay out revised blocks for the hours that remain,
   reordered by updated priority and honest about how much time is actually
   left. Protect what the week plan says matters most; drop or slip what no
   longer fits.

6. **Write the update.** Append a timestamped `## Update - <time>` section:
   progress delta, what changed, decisions (made or still open), blockers plus
   unblocks, and the revised plan for the rest of the day.

End by naming the **one thing to land before `end-day`**: the single item
that, if it ships before the day closes, keeps the week's most important
outcome on track. If step 2 surfaced a change big enough to break the week
plan, say so and offer to re-run `/plan-week`.
