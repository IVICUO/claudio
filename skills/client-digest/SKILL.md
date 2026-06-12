---
name: client-digest
description: Use when someone asks for a weekly status summary of a client project, or wants a week of ClickUp activity turned into a Notion ready update. Reads the project's ClickUp activity for the last seven days and produces a concise status summary in IVICUO style, ready to paste into the project's Notion page.
---

# Client digest

Turn a week of ClickUp activity for one client project into a short status summary written in IVICUO style, ready to drop into the project's Notion page.

## When to use this

Reach for this when someone asks for a weekly update, a status note, or a "where are we" on a specific client project, and the underlying record of work lives in ClickUp. If no project is named, ask which one before continuing.

## Inputs you need

- The client project name, and its ClickUp list. If you cannot resolve the list from the name, ask.
- The window. Default to the last seven days unless the person gives a different range.

## Steps

1. Pull the ClickUp tasks for the project list that changed within the window: completed, moved status, newly created, or commented on. Note assignees and due dates where they matter.
2. Group what you find into three buckets: what shipped this week, what is in progress, and what is blocked or waiting on someone. Keep the client's perspective, not an internal task dump.
3. Draft the summary as prose, not a task list. Two to four short paragraphs. Lead with outcomes and momentum, then flag anything blocked and who needs to act. Name dates plainly.
4. Apply IVICUO writing conventions from `CLAUDE.md`: no dashes, understated tone, no filler. Write in English for a client facing update, Spanish if the digest is internal.
5. Close with a single line on what comes next, so the reader knows the immediate direction.

## Output

Return the finished summary as plain text or Markdown that can be pasted straight into Notion. Do not write to Notion yourself. If the person wants it posted, confirm the target page first, then follow the tool write rule in `CLAUDE.md`.

## Keep in mind

- Summarize, do not transcribe. A reader should understand the week in under a minute.
- If the week was quiet, say so honestly rather than padding.
- Leave out internal task IDs and tool mechanics. The reader cares about the work, not the tracker.
