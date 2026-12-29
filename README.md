# Productivity Planner Skill

<p align="center">
  <img src="assets/productivity-planner-cover.svg" alt="Productivity Planner — Plan with intent. Execute with focus. Learn and adapt." width="100%">
</p>

A portable Agent Skill for sustainable, evidence-based personal planning. It decomposes goals into milestones, creates one active week of realistic schedules at a time, coordinates Obsidian, TickTick, and Google Calendar, and improves planning through daily, weekly, monthly, and annual reviews and evaluation.

## How the skill works

<p align="center">
  <img src="assets/productivity-planner-workflow.svg" alt="Productivity Planner workflow: planning, scheduling, execution, reviews, evaluation, and rescheduling." width="100%">
</p>

1. **Plan:** Turn goals into SMART outcomes and measurable year/month/week milestones, grounded in historical results and available capacity.
2. **Schedule:** Confirm routine and fixed commitments first, then turn the next week's milestones into realistic daily tasks and calendar blocks.
3. **Execute:** Focus on up to two Main and two Secondary tasks per day, preserve transition breaks and backup capacity, and complete a short daily report.
4. **Review:** Reconcile completed tasks with the plan and capture positive and difficult experiences, their effects, blockers, and actual outcomes.
5. **Evaluate:** Learn from trends to recalibrate sustainable capacity, estimates, routine, and working defaults.
6. **Adapt:** When circumstances change, reassess goals and dependencies, propose a revised plan, and reschedule only after approval.

**User approval is required before every change.** The skill previews the exact updates, obtains approval, applies them, and verifies the results. It does not silently create, move, drop, or rewrite plans or tasks.

## Package structure

- `SKILL.md` — portable entry point, operating rules, workflow router, defaults, and approval policy.
- `workflows/` — planning, scheduling, rescheduling, reviews, and evaluation procedures.
- `references/` — integration discovery contract and shared data model.
- `templates/` — Obsidian-ready Markdown templates for routine, goals, plans, reports, performance, profile, and change history.
- `assets/` — editable SVG cover and workflow diagram used in this README.

## Install

1. Place the `productivity-planner-skill` directory in the skills directory supported by your agent.
2. Keep all folders and relative paths intact. The skill loads workflow/reference files on demand.
3. Give the agent authorized access to the Obsidian vault and Google Calendar.
4. Install/configure the TickTick CLI required by your environment. The skill strictly requires the CLI for every TickTick read and write; it will not fall back to MCP/API/browser access.
5. Confirm the Obsidian vault root, existing note folders, templates, TickTick CLI authentication, Calendar permissions, and Calendar timezone.
6. Complete/confirm `templates/Daily Routine.md` and `templates/Productivity Profile & Operating Defaults.md` in the vault, or map the skill to equivalent existing notes.
7. Let the agent inspect historical Obsidian plans/reports and TickTick completion records. Resolve missing retrospective reports before using those periods to rate achievability.

Agent-specific installation folders and tool discovery differ. Do not assume a universal CLI, MCP server, or plugin name. The agent must inspect current documentation/help and use only methods actually available and authorized.

## First run

The agent should:

1. Read the root `SKILL.md` and the relevant workflow module.
2. Discover the Obsidian and Google Calendar access methods and the installed TickTick CLI.
3. Audit vault folders, templates, task lists/projects, recurring commitments, timezone, and sync behavior.
4. Locate the routine, productivity profile, existing plans, reports, and historical records.
5. Ask for missing routine/commitment/history/goal information. Do not infer free time from an empty calendar.
6. Validate goal SMART status and assess achievability from evidence.
7. At a new month, complete the previous month's review/evaluation and confirm the new month's fixed commitments. At a new week, confirm that week's fixed commitments again.
8. Preview all proposed writes and obtain explicit user approval before making any changes.
9. Verify changes in each system and report partial failures honestly.

## Confirmed planning defaults

- Week: Saturday–Friday; configurable by the user.
- Year: January–December; month: calendar month.
- Timezone: read from Google Calendar; current user default is Africa/Cairo.
- Weekly reserve: 2 protected day-equivalents.
- Monthly reserve: normally 8–10 day-equivalents rolled up from weekly reserves.
- Annual reserve: 104 day-equivalents across 52 weekly cycles.
- Monthly and annual reserves are roll-ups, not additional capacity. Boundary weeks must be counted without double-counting.
- Daily structure: maximum 2 Main and up to 2 Secondary goal-work items.
- Between task blocks: 15–30 minutes.
- Daily report: 10 minutes, last planned productivity block of the day.
- Weekly review/planning: 45 minutes.
- Monthly review/planning: 60 minutes.
- Annual review/planning: 90 minutes.
- All writes and plan changes require approval of the exact proposal first.

## Critical implementation rules

- **TickTick CLI only:** discover and use the installed CLI for every TickTick operation. If it is unavailable, stop the affected action and disclose the blocker; never silently fall back.
- **Fixed commitments first:** inspect routine, Calendar, and dated TickTick tasks at every new week and month. Ask the user to confirm the inventory is complete before scheduling.
- **Monthly gate:** the previous month's review and evaluation must be completed before finalizing the new month's plan.
- **Daily report:** read completed TickTick tasks, reconcile conflicts, ask about positive/negative experiences and their effects, prepare the report and proposed changes, obtain approval, update, and verify.
- **Work on hold:** reschedule in TickTick and update related Obsidian documents and affected Calendar blocks after approval. Record the reason and old/new schedule.
- **Sustainable planning:** balance goal progress with sleep, recovery, personal commitments, and self-reported well-being.
- **History:** preserve original plans/reports and append material changes with the reason and approval.
- **Synchronization:** verify TickTick↔Calendar behavior before creating matching events; prevent duplicates.

## Validate the skill

The Agent Skills project provides a reference validator. From the parent directory, run:

```bash
skills-ref validate ./productivity-planner-skill
```

This package can also be checked manually for YAML frontmatter, directory/name agreement, and relative links. Availability of `skills-ref` depends on the local environment.
