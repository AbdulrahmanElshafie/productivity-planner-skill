# Integration Registry and Access Contract

## Purpose

This registry defines logical responsibilities and discovery rules. It does **not** assume a particular agent runtime, CLI name, MCP server, API, filesystem layout, or connector. At runtime, discover the authorized access methods available in the current environment and record the verified method in the user's configuration/profile if appropriate.

## Logical systems

| System | Source-of-truth responsibilities | Required capabilities |
|---|---|---|
| Obsidian | Goals, plans, templates, daily reports, reviews, decisions, routine, profile, history | Search/read notes; create/update Markdown; preserve links and history |
| TickTick | Tasks, lists/projects, priority, dates, status, completion history | List/search tasks; read completed/open/overdue tasks; create/update/reschedule tasks; verify task state |
| Google Calendar | Fixed commitments, event times, timezone, availability, approved work blocks | List events and recurring instances; inspect availability; create/update/cancel approved blocks; verify events |

## Discovery sequence

1. Inspect the current agent environment and available connected tools, plugins, CLIs, or authorized APIs.
2. Match available methods to the capabilities above. Read the method's actual documentation/help/schema before using it.
3. Use the user's existing configured method if valid and authorized. Do not ask the user to repeat a known working configuration.
4. Record method name, executable/connector identifier, required arguments, permissions, limitations, and verification method where the environment supports this.
5. If a required capability is missing, disclose the exact limitation. Do not simulate a successful operation or silently switch to an unauthorized method.

## TickTick — strict CLI-only rule

TickTick is the exception to generic discovery. Every TickTick action must use the installed TickTick CLI:

- Discover the actual executable and run its supported help/documentation before the first operation in a new environment.
- Use only commands, subcommands, flags, and output formats confirmed by that CLI.
- Use the CLI for reads and writes: lists/projects, active tasks, dated tasks, overdue tasks, completed-task history, create, update, complete, reschedule, and verification.
- Use supported pagination/date filters; do not assume the first page is complete.
- Never use TickTick MCP, API, browser automation, a connector, or a different CLI as a fallback.
- If the CLI is missing, unauthenticated, or cannot perform a required operation, stop the affected workflow and explain what is unavailable. Continue only with independent work that does not falsely depend on TickTick evidence.
- If the CLI cannot store start time or duration, disclose the limitation. Store the time block in Google Calendar and include it in the task details/description if the CLI supports that field.

## Obsidian — discover authorized access

Possible methods may include direct vault filesystem access, an Obsidian-specific CLI, MCP, or an authorized connector. Use only the method actually available and authorized. Before writing:

- Locate the vault root and existing folder structure.
- Search for equivalent notes/templates to avoid duplicates.
- Preserve YAML/frontmatter, note links, naming conventions, and existing user content.
- Use non-destructive edits and keep prior plan versions/change history.
- Verify saved note paths and links after approval.

If read/write capability differs, state exactly which operations are possible. Do not claim that Obsidian was updated when only a draft was produced in chat.

## Google Calendar — discover authorized access

Use the available authorized Calendar connector/API/CLI. Verify:

- Which calendars are in scope and authorized.
- Configured timezone.
- Whether recurring events are expanded for the requested date range.
- Whether free/busy and event details are available.
- Whether TickTick synchronization creates Calendar events and its direction/behavior.

An empty Calendar result is not proof that the user is free. Ask the user to confirm off-calendar commitments and schedule completeness. Never modify existing fixed events without separate explicit approval of the exact change.

## Cross-system synchronization and verification

- One approved work block must result in one actionable TickTick task and one visible Google Calendar block, unless verified synchronization already creates the second record.
- Never guess whether synchronization is enabled.
- Before retrying an ambiguous write, query for the possible existing task/event to prevent duplicates.
- Save stable TickTick task IDs and Calendar event IDs in the Obsidian plan when supported.
- After writes, re-read both sides and compare title, date, start/end, timezone, status, and references.
- If one side fails, report partial completion and the inconsistency. Do not claim the workflow completed end-to-end.

## Runtime integration register (fill only with verified values)

| Field | Verified value |
|---|---|
| Obsidian access method | Not yet configured / discover at runtime |
| Obsidian vault path | User configured |
| Obsidian read/write permissions | Verify at runtime |
| TickTick CLI executable | Discover at runtime |
| TickTick CLI version/help reference | Discover at runtime |
| TickTick CLI authentication | Verify at runtime |
| Google Calendar access method | Discover at runtime |
| Google Calendar timezone | Read from Calendar; current user default: Africa/Cairo |
| TickTick ↔ Calendar sync behavior | Verify before creating blocks |
| Last integration verification | Record date after successful check |
