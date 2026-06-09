---
title: Google Calendar + Tasks Workflow
---

# Google Calendar + Tasks Workflow

This workflow keeps the project documentation in GitHub Pages while using Google Calendar and Google Tasks for nudges, daily planning, and completion.

## Purpose

- GitHub Pages shows the project plan, logs, decisions, and documentation.
- Google Calendar protects project work time.
- Google Tasks tracks concrete next actions and completion.
- The Markdown logs remain the durable project record.

## Recommended Setup

1. Create a Google Calendar named **Sabbatical Project Blocks**.
2. Import [sabbatical-work-blocks.ics](../calendar/sabbatical-work-blocks.ics) into that calendar.
3. Keep the imported events as tentative work blocks and move them whenever family, IST 790, field school, or stakeholder needs require it.
4. Create a Google Tasks list named **Sabbatical Project**.
5. Each week, copy only that week's active checklist items into Google Tasks.
6. Add dates and reminders only to tasks that need a nudge.

## Calendar Rules

- Calendar blocks are containers for work, not promises that the exact task will happen at the exact minute.
- Keep all sabbatical blocks on a separate calendar so they can be hidden or moved as a group.
- Use 15-minute reminders on work blocks.
- Leave the August 10-August 21 buffer unscheduled unless it becomes necessary.
- During field school weeks, use evening/weekend blocks only for low-risk work.

## Google Tasks Rules

- Create tasks with verbs: **Export database**, **Confirm CTDA requirements**, **Draft stakeholder summary**.
- Avoid vague tasks such as **Work on migration**.
- Add task notes for links, blockers, or questions.
- Use due dates for real deadlines, not every possible task.
- Complete tasks in Google Tasks, then update the weekly checklist and work log during the weekly closeout.

## Weekly Routine

| Moment | Action |
|---|---|
| Start of week | Choose the 3-6 tasks that matter most this week. |
| Before each work block | Pick one task from Google Tasks and define a small finish line. |
| End of each work block | Mark completed tasks, capture blockers, and write the next action. |
| Midweek | Update risk, decision, design choice, or error/fix logs if anything changed. |
| End of week | Update the work log, move unfinished tasks, and plan the next week's first block. |

## Daily Work Block Template

Use this at the start of each project block:

| Prompt | Answer |
|---|---|
| What is the one finish line for this block? |  |
| What file, account, or site do I need open? |  |
| What is the rollback or pause point? |  |
| What should be recorded afterward? |  |

## What Not to Put on the Public Site

If the GitHub Pages site will be public, do not publish:

- Passwords, API keys, tokens, database credentials, or server paths.
- Registrar, DNS, hosting account, or admin access details.
- Private stakeholder contact information.
- Sensitive technical vulnerabilities before they are fixed.
- Any notes that should remain internal to the project team.

## When to Use Codex

Use Codex for:

- Turning weekly checklist items into task-sized work.
- Auditing code or documentation before a risky change.
- Drafting stakeholder summaries.
- Updating the planning logs after work sessions.
- Generating revised calendar blocks when the week changes.

Use Google Calendar and Tasks for:

- Reminders.
- Daily time blocks.
- Completion checkboxes.
- Mobile-friendly nudges.

