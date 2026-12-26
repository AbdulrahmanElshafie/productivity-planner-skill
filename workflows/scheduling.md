# Scheduling Workflow — Milestones to Tasks and Time Blocks

## Purpose and boundary

Use this workflow to turn approved milestones into dated, actionable tasks and time blocks. Schedule **one active week at a time**. Do not generate a brittle fully time-blocked year or month.

## Mandatory gates

1. The relevant goal and milestone plan must exist and be approved.
2. The Daily Routine and Productivity Profile must be available and current.
3. The previous period's review must be completed when due. At the start of a new month, the previous month's review and evaluation are mandatory before finalizing the new monthly plan. At the start of a new week, review the previous week if due before scheduling the next one.
4. Fixed commitments must be checked and confirmed at the beginning of **every new month and every new week**. A monthly check does not replace a weekly check.
5. TickTick must be accessible through its installed CLI. If not, stop all affected TickTick actions; do not use another interface.
6. No writes occur before the exact schedule preview is approved.

## Cycle A — start of a new month

Run these steps in order:

1. Read the previous month's plan, weekly reviews, daily reports, and TickTick evidence.
2. If the previous-month review is missing, prepare a retrospective and request missing user context. Do not finalize the next monthly plan until the review is resolved.
3. Run the monthly review and evaluation workflows. Assess actual outcomes, priorities, capacity, well-being, and any changes in circumstances.
4. Read the current Daily Routine and Productivity Profile.
5. Check all relevant Google Calendar calendars for the complete new month, including recurring events where supported.
6. Check relevant dated TickTick tasks using the CLI.
7. Collect new/off-calendar commitments the user mentions (appointments, work shifts, sessions, travel, family events, training, deadlines, etc.).
8. Present the commitment inventory and ask the user to confirm completeness and identify any new or changed commitments.
9. Only after confirmation, revise monthly milestones and draft the first active week's schedule. Keep future weeks at milestone level.

## Cycle B — start of every new week

1. Read the parent annual/monthly plan and the current weekly milestone plan.
2. Read the previous week's review and open decisions. Resolve missing reviews or unknown outcomes.
3. Read the Daily Routine and Productivity Profile, noting last-confirmed dates and exceptions.
4. Query Google Calendar for the complete configured week range, including recurring instances and all authorized relevant calendars.
5. Query TickTick dated tasks, overdue tasks, and relevant lists through the CLI.
6. Inventory all predetermined items before adding goal work: routines, sessions, meetings, appointments, work shifts, classes, training, travel, family commitments, deadlines, and fixed personal/recovery periods.
7. Present dates, start/end times, timezone, source, fixed/flexible status, and conflicts. Ask the user to confirm that the inventory is complete for the week, including off-calendar commitments and changes since the last check.
8. If any source is unavailable, stale, contradictory, or incomplete, disclose the gap and ask for the missing facts. Do not infer free time from an empty calendar.
9. After confirmation, set the measurable weekly outcomes based on approved monthly/annual milestones and the latest review.

## Capacity calculation and reserve

- Use the configured week boundary from the Productivity Profile. Default: Saturday–Friday.
- Store explicit start/end dates. Week labels are display labels only; do not derive non-Monday week boundaries from ISO week numbers.
- Subtract fixed commitments, routine, travel/setup, meals, breaks, recovery, and personal boundaries before estimating goal-work capacity.
- Use historical sustainable capacity and actual effort data. Do not fill every apparent free slot.
- Select two actual dates or equivalent day-sized capacity blocks as protected weekly backup after reviewing fixed commitments. Choose dates that fit the real schedule; do not hardcode weekdays.
- Do not place ordinary goal work on protected backup. Daily reports, routine, fixed events, and the weekly review may remain. Catch-up work on reserve requires a user-approved decision.
- Monthly 8–10 and annual 104 day-equivalents are roll-ups of weekly reserve, never extra capacity. Count actual dates/capacity within period boundaries without double-counting.
- If the goals do not fit, show the capacity gap and offer scope/deadline/priority alternatives. Never silently compress breaks or recovery.

## Set weekly outcomes and build the daily schedule

1. Translate the approved weekly milestones into measurable outcomes and acceptance criteria.
2. Ensure each weekly outcome maps to a parent monthly/annual goal.
3. Estimate effort using comparable task history and the profile's calibration notes.
4. Place predetermined commitments first; never displace fixed events as routine planning.
5. Allocate the highest-priority goal work across execution days.
6. Per day, use at most **two Main items** (highest-priority must-do outcomes) and **two Secondary items** (useful, deferrable progress). This is a ceiling, not a target. Fewer tasks are valid.
7. Give each task a clear verb, observable result, parent goal/milestone ID, priority, exact date, start/end time, and realistic duration.
8. Leave 15 minutes between ordinary consecutive blocks and 30 minutes after demanding work, meetings, travel, or major context switches.
9. Add the 10-minute daily report as the last planned productivity block every day, including reserve days. Respect sleep and personal time.
10. Schedule a 45-minute weekly review/planning session near the end of the week, normally Friday, at a feasible time.
11. Check dependencies and deadlines. Do not schedule downstream work before its prerequisite.
12. Leave visible unscheduled capacity. Do not schedule all apparent availability.

## Validate the schedule

Before presenting it, verify:

- Every task contributes to an approved weekly outcome and parent goal.
- Collectively, tasks can satisfy the week's measurable milestones.
- Each task has an exact date, start/end time, duration, priority, completion criterion, and parent reference.
- No overlap exists with fixed events, routine, breaks, travel, recovery, or other blocks.
- 15–30-minute transition gaps are respected.
- The daily limit of two Main and up to two Secondary items is respected.
- Daily reports and the weekly review session are included.
- Two weekly backup day-equivalents remain protected.
- Capacity and estimates are consistent with historical evidence.
- The user's well-being and sustainable capacity are not sacrificed to meet an arbitrary task count.
- Calendar/ TickTick synchronization behavior is known well enough to avoid duplicate records.

If any check fails, revise the draft or present the trade-off. Do not conceal a shortfall.

## Approval preview

Show:

1. Weekly focus and measurable outcomes.
2. Fixed-commitment inventory, sources, and user confirmation.
3. Protected backup dates/capacity and reserve remaining.
4. Day-by-day schedule with exact local time blocks, Main/Secondary classification, transitions, daily reports, and weekly review.
5. Unscheduled capacity and tasks intentionally not scheduled.
6. Conflicts, assumptions, risks, and estimated effort.
7. Exact Obsidian files to create/update, TickTick tasks to create/update, and Calendar events to create/update.
8. Synchronization approach and any limitations.

Ask for explicit approval of this exact version. A request to “go ahead” after a preview may approve that preview, but any edits after approval require another preview and approval.

## Commit and verify

After approval:

1. Re-check calendar availability, relevant task state, and synchronization immediately before writing.
2. Read current tool schemas/help and use only supported capabilities.
3. Update Obsidian using the existing vault structure and stable references.
4. Create/update TickTick tasks through the CLI only. If the CLI cannot represent start times or durations, disclose the limitation and include the exact time block in task details where supported.
5. Create matching Calendar time blocks unless verified TickTick synchronization creates the corresponding event. Never guess about sync behavior.
6. Include task and Obsidian references in Calendar descriptions where supported.
7. Verify title, date, start/end, task state, and IDs on both sides.
8. Record IDs and verification results in the Obsidian plan.
9. Report success and partial failures accurately. Check for partial writes/duplicates before retrying.
