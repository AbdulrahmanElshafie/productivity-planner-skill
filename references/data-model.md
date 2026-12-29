# Planning Data Model and Record Relationships

## Purpose

Use stable identifiers and explicit period dates so plans, tasks, reports, and evaluations can be linked across Obsidian, TickTick, and Google Calendar. Preserve user-facing titles and existing vault conventions; IDs are for traceability, not a reason to reorganize the vault.

## Identifier conventions

Use readable stable IDs unless the user's existing system has an established convention:

- Goal: `G-YYYY-NNN`
- Milestone: `M-YYYY-NNN`
- Period: `D-YYYY-MM-DD`, `W-YYYY-MM-DD` (week start date), `MO-YYYY-MM`, `Y-YYYY`
- Change: `CH-YYYYMMDD-NNN`
- Evaluation: `EV-YYYYMMDD-NNN`

Never reuse an ID for a different object. If the environment can generate IDs, use a collision-resistant method; otherwise search current records before assigning one.

## Goal record

Required fields:

- `goal_id`, title, statement, why/relevance, parent goal/theme.
- Start date, target date, baseline, measurable target, metric, verification source.
- Definition of done, scope, dependencies, resources, constraints.
- Priority, SMART statuses, achievability rating, confidence, evidence references.
- Status, owner, created date, last reviewed date.

## Milestone record

Required fields:

- `milestone_id`, `parent_id` (goal or milestone), title/outcome.
- Acceptance criteria, start date, target date/range, time unit.
- Estimated effort, dependencies, priority, risk, verification source.
- Status, linked period plan, change history.

## Task record and cross-system references

A task should carry or link to:

- Clear action title and completion criteria.
- Stable parent goal/milestone/period IDs.
- Exact scheduled date, start/end time and timezone when supported.
- Duration estimate, priority, current status, dependencies.
- TickTick task ID and list/project reference.
- Google Calendar event ID when a corresponding event exists.
- Obsidian plan/report link.

Task title alone is not a reliable identity when duplicates are possible. Reconcile with IDs, dates, project/list, and context.

## Period record

Every period plan/report must store explicit dates:

- Daily: `period_start` and `period_end` are the same local date.
- Weekly: exact configured week start and end dates, inclusive.
- Monthly: first and last calendar dates of the month.
- Yearly: first and last dates of the planning year.

Store `timezone`, `week_start_day`, `week_end_day`, and parent period/goal references where relevant. A week label is descriptive only; explicit dates define its identity. Do not calculate Saturday-Friday week ranges with ISO week numbering.

## Outcome states

Use consistent states:

- `Done` / `Achieved`: verified against task or goal acceptance criteria.
- `Partial`: some but not all acceptance criteria met.
- `Not done` / `Not achieved`: confirmed not achieved by the period end.
- `Blocked`: unable to proceed due to an identified dependency or external condition.
- `Dropped`: explicitly approved to stop pursuing.
- `Unknown`: insufficient evidence or missing user confirmation.

Do not convert Unknown to Not achieved or Achieved without evidence.

## Metric definitions

Every rate must define its period, scope, denominator, exclusions, and source.

- Goal achievement rate = achieved goals ÷ goals with known outcomes.
- Task completion rate = completed tasks ÷ in-scope tasks with known final states.
- Plan reliability = planned items completed as planned ÷ planned items with known outcomes (state how partials are handled).
- Estimate variance = actual effort − estimated effort; also report absolute variance where useful.
- Estimate error percentage = absolute(actual − estimated) ÷ estimated × 100, only when estimate > 0 and actual is known.
- Backup consumption = protected capacity used ÷ protected capacity allocated.

Unknown outcomes are excluded from denominators but counted and reported separately. Never hide the number of unknown records.

## Change and version history

For each material change, preserve:

- Change ID and timestamp.
- Affected goal/milestone/task/period.
- Previous value and proposed/new value.
- Reason and evidence.
- Dependencies/impact.
- User approval status and date.
- TickTick/Calendar IDs affected.
- Verification result.

Append change history; do not overwrite the original agreed commitment without retaining it.
