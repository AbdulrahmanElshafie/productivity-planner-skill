# Planning Workflow — Goals to Milestones

## Purpose and boundary

Use this workflow when the user introduces a goal, asks for an annual/monthly plan, requests SMART validation, or needs a goal decomposed into milestones. Planning determines **what outcomes** should be achieved and **when**. It does not create a fully time-blocked calendar; detailed scheduling belongs to `scheduling.md`.

## Required context

Read the relevant records before finalizing a plan:

1. Daily Routine and Productivity Profile & Operating Defaults.
2. Current annual, monthly, and weekly plans that relate to the goal.
3. Historical Performance and comparable daily/weekly/monthly/annual reports.
4. Current TickTick tasks and completion history using the TickTick CLI only.
5. Relevant dependencies, project records, constraints, and user-stated priorities.

Use `references/integration-registry.md` to discover available access methods. Do not assume a tool, path, CLI flag, or connector exists.

### Missing-history protocol

- If plans or work records exist without a corresponding report/review, identify the missing period and ask the user for a retrospective account before using it as evidence of success or failure.
- Ask about intended result, actual result, work completed, time spent, blockers, changes in circumstances, and confidence in the recollection.
- Keep unsupported outcomes as **Unknown**, not failed or achieved.
- If no usable history exists, set achievability to **Not rateable** and explain what evidence is missing. Ask the user to provide records or confirm how they want to proceed without a historical rating. Do not invent an achievability score.

## Goal intake

For each goal, capture or confirm:

- Goal statement and desired outcome.
- Why it matters and which value, theme, or higher-level priority it serves.
- Start date, target date, and duration.
- Baseline/current state and measurable target.
- Metric, evidence source, and definition of done.
- Scope, deliverables, and quality requirements.
- Dependencies and sequencing constraints.
- Resources, skills, budget, and external constraints.
- Estimated effort and realistic available hours.
- Priority relative to other active goals.
- What must not be sacrificed (sleep, recovery, commitments, quality, budget, etc.).

When several goals compete for the same capacity, surface the conflict and ask the user to rank or choose a trade-off. Do not assume all goals are equally important.

## SMART validation

Assess each dimension independently. Use `Pass`, `Needs information`, or `Revise`.

| Dimension | Test | Evidence required |
|---|---|---|
| Specific | Is the outcome clear and bounded? | Scope, deliverable, definition of done |
| Measurable | Can progress and completion be verified? | Baseline, target, metric, source |
| Achievable | Does history, skill, capacity, and resource availability support it? | Comparable outcomes, effort, capacity, dependencies, risks |
| Relevant | Does it serve the user's current theme, values, and priorities? | Explicit alignment and reason |
| Time-bound | Is there a deadline and credible sequence? | Start/end dates and intermediate checkpoints |

A goal is ready for normal decomposition only when all five dimensions pass. If a dimension needs information or revision, explain the gap and propose wording or evidence needed. Do not silently rewrite the user's goal.

### Achievability rating

Use a 1–5 evidence-based assessment and a separate confidence label. It is a planning judgment, not a probability.

- **5 — Strongly supported:** comparable results are consistently achieved and effort fits demonstrated capacity with manageable risk.
- **4 — Supported:** capacity and evidence support the goal; ordinary risks remain.
- **3 — Plausible but constrained:** requires trade-offs, improved execution, or contingency.
- **2 — At risk:** pace/effort exceeds demonstrated capacity or important constraints remain.
- **1 — Not currently feasible:** current capacity, dependencies, or constraints make it unrealistic without substantial change.
- **Not rateable:** insufficient or unreliable evidence.

Always show:

- Comparable goals reviewed and sample size (`n`).
- Observed goal-achievement rate and its exact definition/period.
- Planned-versus-actual effort where reliable.
- TickTick task-completion data as supporting evidence only.
- Missing reports and unknown outcomes.
- Available capacity, principal constraints, dependencies, and risk.
- Rating, confidence (high/medium/low), and rationale.

Do not compare unlike goals without explaining the limitation. A small sample lowers confidence. Do not overreact to one period; evaluate trends across comparable periods. Ratings 1–2 require a clear risk flag and alternatives such as smaller scope, longer timeline, resources, or a user-selected trade-off. A rating of 3 requires a contingency. The user decides whether to proceed when evidence is weak or constraints are significant.

## Goal decomposition

Use practical calendar units and preserve actual start/end dates:

| Horizon | Outcome decomposition |
|---|---|
| Multiple years | Years → months → weeks |
| One year | Months → weeks |
| Several months / quarter | Calendar months or meaningful phases → weeks |
| One month | Weeks → days/outcomes |
| One week | Days → actionable outcomes |
| One day or shorter | Ordered actions and dependencies |

For nonstandard durations, explain the chosen units. Keep milestones aligned with the final deadline. Each milestone needs:

- Stable milestone ID and parent goal/milestone ID.
- Measurable outcome and acceptance criteria.
- Start date and target date/range.
- Estimated effort and assumptions.
- Dependencies and sequencing.
- Priority and risk.
- Verification source.
- Status and decision history.

Make milestones outcome-oriented. Avoid vague labels such as “work on project” or “study more.” A milestone should describe an observable result.

## Capacity and backup

Use the user's current profile and history to determine whether the milestone load is plausible. Do not allocate the whole available calendar. Respect routines, fixed commitments, breaks, recovery, and protected capacity.

Default reserve: two day-equivalents per planning week. The monthly 8–10 and annual 104 day-equivalent figures are roll-ups of that same weekly reserve, not additional reserves. Actual accounting must use explicit dates/capacity and avoid double-counting cross-month or cross-year weeks. See the master skill for the complete policy.

## Period plans and dependencies

- Annual plans define the theme, annual outcomes, and monthly milestones.
- Monthly plans define measurable monthly outcomes and weekly milestones.
- Weekly plans define measurable outcomes to be scheduled in the next weekly scheduling cycle.
- Daily plans define actionable tasks only when the scheduling workflow is used.

Do not time-block future months or weeks prematurely. Detailed time blocks are made one active week at a time using current commitments and the latest review.

## Output and approval

Prepare the relevant Obsidian document using its existing location/template:

- Goal intake: `templates/Goal Intake & SMART Assessment.md`
- Annual plan: `templates/Yearly Planning & Review.md`
- Monthly plan: `templates/Monthly Planning & Review.md`
- Weekly milestone plan: `templates/Weekly Planning & Review.md`

Present a preview containing goals, SMART results, evidence-based achievability, hierarchy, dates, dependencies, priorities, capacity assumptions, reserve accounting, unresolved questions, and exact proposed document changes.

**Do not save or modify anything until the user approves the exact preview.** After approval, create/update the plan non-destructively and verify its location and links. If the requested next step is scheduling, continue with `scheduling.md` only after the plan is approved.
