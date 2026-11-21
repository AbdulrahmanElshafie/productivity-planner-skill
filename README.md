# Productivity Planner Skill

A tool-agnostic productivity planning skill designed to run primarily alongside an Obsidian vault, with TickTick for actionable tasks and Google Calendar for time blocks and fixed events.

## Package contents

- `SKILL.md` — core behavior, goal decomposition, SMART validation, scheduling rules, approvals, reviews, and integration contract.
- `templates/` — Obsidian-ready Markdown templates for routine, goal intake, daily/weekly/monthly/yearly plans and reviews, and historical performance.

## Install

1. Place the `productivity-planner` folder in the skills directory recognized by the agent you use. Skill discovery and installation paths differ between agents; use that agent's current documentation rather than assuming a universal path.
2. Keep the `templates/` folder with the skill, or copy its contents into the Obsidian vault's templates folder.
3. Configure the agent with authorized access to:
   - the Obsidian vault (filesystem access or an Obsidian connector/API with read and write permissions);
   - TickTick (read tasks/history and create/update tasks);
   - Google Calendar (read events/availability and create events).
4. Confirm the vault path and the folders where existing plans and reports live. The skill should preserve the existing structure rather than moving files.
5. Fill in `templates/Daily Routine.md` in the vault and confirm that it is accurate. The assistant must not create a detailed schedule until this is complete.
6. Let the assistant inspect historical Obsidian reports and TickTick completion records. Resolve missing retrospective reports before using those periods to rate achievability.

## First run

The assistant should:

1. Locate the routine, plans, reports, and historical records.
2. Audit the current folder/template conventions and the connected TickTick and Google Calendar structures.
3. Ask for missing routine, schedule, history, timezone, or goal information.
4. Validate requested goals against SMART and assess achievability using evidence.
5. Build the requested hierarchy and draft the next active Saturday–Friday week.
6. Show the full draft and wait for explicit approval.
7. Only after approval, write the plan, create TickTick tasks, and create/verify Google Calendar time blocks.

## User-approved planning defaults

- Week: Saturday–Friday.
- Year: January–December; month: calendar month.
- Weekly reserve: 2 protected day-equivalents per week.
- Monthly reserve: 8–10 day-equivalents, rolled up from weekly reserves.
- Annual reserve: 104 day-equivalents across 52 weekly cycles.
- Daily structure: maximum of 2 Main and 2 Secondary goal-work items.
- Between new task blocks: 15–30 minutes.
- Daily report: 10 minutes, last productivity block of the day.
- Weekly review/planning: 45 minutes, near Friday.
- Monthly review/planning: 60 minutes.
- Annual review/planning: 90 minutes.
- Writes to Obsidian, TickTick, and Google Calendar require approval of the exact preview first.
- Historical assessment uses both Obsidian and TickTick.

## Important implementation notes

- The two weekly reserve days are the source of the monthly and annual reserve totals. Never add monthly or annual reserve dates on top of the weekly reserve.
- Saturday–Friday weeks cross calendar months and years. Store explicit period start/end dates. Do not rely on ISO week numbering to calculate the user's non-standard week boundaries.
- Before scheduling, verify whether TickTick syncs timed tasks to Google Calendar. Avoid creating duplicate calendar events.
- If the agent cannot read/write one of the three systems, disclose the limitation and do not claim the workflow was completed there.
- The assistant must re-check current calendar availability immediately before committing an approved plan.
