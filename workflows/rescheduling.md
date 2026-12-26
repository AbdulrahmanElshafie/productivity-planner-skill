# Rescheduling Workflow — Responding to Change

## Purpose

Use this workflow when circumstances change, work is missed, priorities shift, a task is blocked, or the user places work on hold. The objective is to protect the highest-priority goals while adapting to reality without erasing history or overloading the next period.

## Non-negotiable rules

- Read and analyze before proposing changes; no write before explicit approval.
- Do not assume “on hold” means cancelled, dropped, or completed.
- Do not automatically roll every unfinished task forward.
- Do not silently remove low-priority tasks. Dropping work requires explicit user approval.
- Do not alter existing fixed Calendar commitments unless the user separately approves that exact change.
- Use the TickTick CLI for every TickTick operation. Never use MCP/API/browser as a fallback.
- Preserve original plan versions and append a change entry to `templates/Change & Hold Log.md` or the user's equivalent log after approval.

## Step 1 — establish what changed

Identify:

- The affected task(s) and TickTick IDs.
- Parent goal, milestone, weekly/monthly plan, and any dependent tasks.
- Original date/time, current status, priority, and estimated effort.
- Related Obsidian documents and Calendar event IDs.
- What changed, when it changed, expected duration, and whether it is temporary or ongoing.

Use current data, not stale plan snapshots. Read TickTick through the CLI and relevant Obsidian/Calendar records through the authorized methods.

Ask only for missing details that materially affect the decision. For a hold with no inferable restart/review date, ask the user for the intended hold duration or a date to reassess. Never invent a restart date.

## Step 2 — assess impact and priorities

Revisit the original goal hierarchy before moving tasks:

1. Is the goal still relevant to the user's current values and priorities?
2. Is the deadline still valid?
3. Which milestones/tasks depend on the affected work?
4. Which tasks are now impossible, premature, or no longer valuable?
5. What fixed commitments and available capacity remain?
6. Is the obstacle personal, external, dependency-related, or a change in priority? Do not infer sensitive explanations; use the user's description.
7. Is the disruption expected to continue, and what uncertainty remains?

Classify each affected item:

| Classification | Meaning | Default treatment |
|---|---|---|
| Carry forward | Still relevant and feasible | Propose a new date/time |
| Rescope | Outcome remains relevant but scope is too large | Propose a smaller accepted outcome |
| Split | Task is too large or blocked by partial work | Propose smaller tasks and dependencies |
| Defer | Still relevant, but lower priority or capacity unavailable | Propose a later period/review date |
| Blocked | Cannot proceed until dependency/external condition clears | Record blocker and next check |
| Drop | No longer valuable or feasible | Recommend only; requires explicit approval |
| Unknown | Evidence or decision is missing | Ask the user; do not assume |

If a high-priority goal is affected, show how the change threatens the goal and propose the smallest realistic adjustment that protects it. If goals compete, present the opportunity cost and ask the user to choose.

## Step 3 — work placed on hold

When the user says to put work on hold:

1. Identify the exact task/project and related records.
2. Clarify restart date or review date only if it cannot be inferred from the user's instruction or current plan.
3. Identify dependent work, deadlines, and affected calendar blocks.
4. Propose the task's new status/date or review point and all affected downstream adjustments.
5. Preserve the old schedule and record the hold reason, decision date, previous date, proposed new date, dependencies, and user approval.
6. Explain if no feasible new slot exists and ask the user to choose among alternatives.

A hold is not complete until the approved new timing or review point is reflected in TickTick and the relevant Obsidian documents. Calendar blocks are changed only as approved and only for the affected events.

## Step 4 — re-plan at the smallest affected level

Recalculate from the lowest affected level upward:

- Daily tasks → weekly outcomes → monthly milestones → annual milestones.

Do not silently rewrite the agreed annual goal. If the annual objective itself should change, present a new planning decision and obtain approval.

For each proposed change, state:

- Original commitment and current status.
- Reason for change.
- New proposed date/time/scope/priority.
- Dependencies and impacts.
- What will be displaced or delayed.
- Effect on protected backup capacity and well-being.
- What will remain unscheduled.

Do not use backup capacity automatically. Explain remaining reserve and request approval if using it for catch-up work.

## Step 5 — approval preview

Present the complete change set before writing. The preview must identify exact TickTick task IDs, Obsidian notes, Calendar events, old values, proposed values, and any item proposed for dropping. Obtain explicit approval for all modifications. If the user approves only part, apply only that part and leave the rest unchanged.

## Step 6 — commit and verification

After approval:

1. Re-read affected tasks through the TickTick CLI.
2. Re-check Calendar availability and affected event IDs.
3. Update TickTick via CLI only.
4. Update relevant Obsidian plans/reports non-destructively; append the change/hold log.
5. Update only approved affected Calendar blocks, avoiding duplicates and preserving fixed commitments.
6. Re-read task state/date through CLI and verify Obsidian/Calendar references.
7. Report each successful, failed, and unverified change.

If one system fails, do not claim cross-system completion. Show the inconsistent records and propose a safe recovery action for approval.
