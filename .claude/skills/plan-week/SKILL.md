---
name: plan-week
description: Build your weekly plan. Reads last week's plan, recent day notes, and your 90-day priorities; if priorities are unclear or tasks lack direction, it interviews you FIRST, then plans. Produces a full detailed plan plus a glanceable TL;DR view. Trigger on "plan my week", "plan-week", "let's plan the week", "weekly plan", or as a Monday ritual.
---

# Plan Week

The weekly planning skill. It reads history, groups work by project, orders by
priority, and, critically, **refuses to plan on top of ambiguity**. If the
inputs are unclear, it interviews first.

This skill opens the daily loop: `plan-week` sets the week, `start-day` turns it
into a concrete today, `update-day` keeps today on course, `end-day` closes the
books.

## Where things live

**Reads:**
- `context/priorities.md` : your 90-day priorities. Every week plan must trace
  back to these.
- `context/about-me.md` + `context/about-business.md` : who you are, what you
  sell, your stated top pain. Use them to weigh tradeoffs.
- `decisions/log.md` : recent decisions (what shipped, what was chosen).
- `planning/weeks/` : the last 1-3 weekly plans (prior runs of this skill).
- `planning/days/` : recent daily notes (what actually happened; written by
  `start-day` / `update-day` / `end-day`).

**Writes:** `planning/weeks/<YYYY>-W<WW> - Week Plan.md` (ISO week number,
e.g. `2026-W34 - Week Plan.md`).

> **First run:** if `planning/`, `planning/weeks/`, or `planning/days/` do not
> exist yet, create them silently and proceed. With no history to read, Phase 0
> falls back to `context/priorities.md` plus whatever the user tells you in the
> Phase 1 interview. That is a perfectly good first week plan.

## Execution

### Phase 0 : Gather history (always)

Pull the last 1-3 week plans and recent daily notes. Build the raw candidate
set: everything open, everything carried over, everything the priorities say
should be moving. Note what slipped last week and why. Carryover is the first
input to this week, not an afterthought.

### Phase 1 : Gap check, then interview (the gate)

Before planning, judge whether the inputs are actually plannable. A task is
**clear** when it has: a defined outcome (what "done" looks like), a rough
priority relative to its siblings, and enough detail to name a first action. A
project is clear when its items are ordered.

If anything fails that bar (unclear priority, no direction, vague scope,
missing detail, or two projects competing for the same hours), **do not plan
yet.** Instead:

1. Name each gap precisely: which project, which task, what is missing.
2. Develop the *right* questions. Specific, decision-forcing, grouped by
   project. Not "what do you want to do?" but "X and Y both want Monday; which
   ships first, or does one slip to next week?"
3. Ask the user. Iterate until the gaps are filled. Keep it brief: a handful of
   sharp questions beats a long survey.

Only when the picture is clear do you proceed. This interview is the point of
the skill. A plan built on guessed priorities is worse than no plan.

### Phase 2 : Build the plan

Group by **project**, order by **priority** (highest-leverage first). Derive
the project buckets from `context/priorities.md`: typically one bucket per
90-day priority, plus a bucket for recurring operations if needed.

For each item: the outcome, the first action, due date if any, and
dependencies. Weigh everything against the user's real constraint: their time
is the bottleneck. Flag any week that is over-committed and propose what slips.

### Phase 3 : Two outputs

Write BOTH into the week file, and show the simple one in chat:

**(1) Full detailed plan** : the body. Per project, ordered: each task with
outcome, first action, dates, dependencies, and the tradeoffs surfaced in
Phase 1.

**(2) Simple view** : a `## TL;DR - Simple View` section at the top of the
file: projects, then task groups, then the main steps, as a tight nested
bullet list. No prose. This is the glanceable version the user reads daily and
`start-day` pulls from every morning.

End by naming the week's **single most important outcome**: the one thing
that, if only it ships, makes the week a win. If a real decision was made
during the interview, suggest logging it in `decisions/log.md`.
