# Reviews Workflow — Daily, Weekly, Monthly, Annual

## Purpose

Establish what actually happened, record evidence and human context, identify variances, and produce the next decision. A review is not a motivational summary. It must distinguish verified outcomes from assumptions and unknowns.

Every report/review write requires the user's approval of the exact draft and any linked changes before saving. Reading records and preparing a draft do not require approval.

## Daily review — 10 minutes

Run when requested or when the daily review block begins.

### 1. Read TickTick first

- Discover the installed TickTick CLI and actual supported commands/help if this environment has not already been verified.
- Use the CLI to retrieve completed tasks for the reporting date and relevant planned, overdue, and still-open tasks.
- Apply supported date filters and pagination; do not assume the first result page is complete.
- Do not substitute MCP, API, browser automation, or manual assumptions.

### 2. Reconcile evidence

Compare TickTick results with the daily Obsidian plan and previous notes. A task is complete only when TickTick reports completion or the user explicitly confirms the outcome. Do not infer completion because a block passed.

Potential conflicts include:

- TickTick says complete but the plan says open (or vice versa).
- Completion date differs from the reporting date.
- Duplicate or ambiguous task names.
- User-reported results conflict with recorded status.
- A task is partial/blocked but has no clear note.

Show the exact discrepancy and ask the user to resolve it. Do not silently choose a source, alter status, or finalize the conflicting report entry.

### 3. Ask for daily human context

After presenting the verified task summary, ask the user about:

- Positive things that happened today.
- Negative or difficult things that happened today.
- How those experiences affected energy, focus, motivation, mood, stress, or well-being.
- Unexpected events, interruptions, blockers, decisions, or changes in routine.
- What helped productivity and what made it harder.
- What could have made the day better.
- What should be repeated, avoided, or practiced tomorrow.

Invite optional self-report ratings, if useful:

- Energy (1–5).
- Focus (1–5).
- Stress/overwhelm (1–5).

The user may skip any question. Never infer an answer from silence, assign a diagnosis, or turn a personal disclosure into an action item without discussing it. Keep well-being observations user-reported and respectful.

### 4. Draft the daily report

Combine confirmed task outcomes with the user's context. Distinguish Done, Partial, Not done, Blocked, Dropped, and Unknown. Include actual result/evidence, estimated versus actual time where known, reason for variance, positive/negative events and their reported effects, recovery/well-being observations, and carry-over recommendations.

### 5. Propose schedule adjustments

Classify unfinished work as carry forward, rescope, split/re-estimate, defer, blocked, drop (approval required), or unknown. Do not automatically roll everything into tomorrow. Check dependencies, deadlines, remaining capacity, routine, current TickTick state, and Calendar availability. Use `rescheduling.md` for material changes.

### 6. Preview, approval, commit

Present the report and all proposed task/date/time changes together. Resolve conflicts and obtain explicit approval. Then update the daily Obsidian report and relevant plans, apply approved task changes through TickTick CLI, and update only affected approved Calendar blocks.

Re-read affected TickTick tasks through the CLI and verify document/calendar updates. If the user is unavailable to provide context or resolve a material discrepancy, leave the report provisional and pending; do not save speculative conclusions.

## Weekly review — 45 minutes

At the end of the configured week:

1. Read the weekly plan, daily reports, TickTick task states/completion history through the CLI, and relevant Calendar commitments.
2. Assess each weekly goal against measurable acceptance criteria: Achieved, Partial, Not achieved, or Unknown.
3. Compare planned versus actual effort, time estimates, task completion, and goal outcomes separately.
4. Review backup capacity used/remaining and why it was consumed.
5. Ask about positive/negative events, the effects on the user, blockers, routine changes, energy/focus, and what should change.
6. Identify personal and external obstacles separately, using the user's description. If an external disruption may continue, ask about its expected duration.
7. Prepare a next-week recommendation based on priorities and current capacity.
8. Complete the next weekly commitment-confirmation and scheduling workflow. Fixed commitments must be checked again even if last week's inventory was complete.

Do not treat task completion rate as goal achievement. If a weekly review reveals significant underperformance, use the evaluation workflow after the cause is understood.

## Monthly review — 60 minutes

The previous month's review is a mandatory gate before finalizing the new monthly plan.

1. Read the monthly plan, weekly reviews, daily reports, TickTick evidence, and relevant Calendar history.
2. Resolve missing reports or unknown outcomes with the user. Do not label unknown as failure.
3. Compare every monthly goal against its metric, baseline, target, and definition of done.
4. Assess task completion, goal achievement, effort variance, estimate accuracy, and reserve consumption separately.
5. Ask about significant positive/negative experiences, their effects, personal/external blockers, changed priorities, and well-being.
6. Run `evaluation.md` to propose updates to the productivity profile and operating defaults.
7. Reassess remaining annual goals, dependencies, scope, priorities, and achievability.
8. Confirm that the previous-month review and evaluation are available before finalizing the new month's milestones.
9. At the start of the new month, check the routine, Google Calendar, and TickTick dated tasks for the entire month; present the fixed-commitment inventory and ask the user to confirm completeness. The weekly check must still happen separately.
10. Schedule a 60-minute monthly review/planning session at a feasible time in the approved calendar/task system.

If the previous-month review cannot be completed because required information is unavailable, state the blocker and leave the next monthly plan provisional. Do not bypass the gate silently.

## Annual review — 90 minutes

At year end:

1. Review the year's theme and all annual goals against measurable evidence.
2. Reconcile monthly outcomes, weekly reviews, daily reports, and TickTick task history.
3. Preserve Unknown outcomes and request retrospectives for material missing reports.
4. Review capacity, planned versus actual effort, estimate accuracy, routine changes, recurring interruptions, and backup use.
5. Ask what positive and negative experiences shaped the year and how they affected the user.
6. Identify goals that should continue, change, or end; dropping/changing goals requires user approval.
7. Run evaluation and prepare proposed profile/default updates.
8. Define next year's theme and measurable goals through the planning workflow.
9. Account for annual reserve as 104 day-equivalents derived from weekly reserve, without double-counting week boundary dates.
10. Schedule a 90-minute annual review/planning session after approval.

## Review quality rules

- Cite/source each factual outcome to TickTick, Obsidian, Calendar, or user confirmation.
- Define every percentage denominator and date range.
- Separate plan completion, task completion, and goal achievement.
- Preserve original plans and prior reports.
- Include what worked and should be repeated, not only problems.
- Balance learning with recovery; do not turn every negative experience into more work.
- Ask for user interpretation when cause is unclear.
