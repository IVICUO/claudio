# AI Infrastructure

The Claudio context repo and the automated routines that run on top of it.

**Type:** Internal platform project.

## Stable facts

- Owns Claudio, IVICUO's Claude Code context home base, read by every chat session and every routine.
- Covers the scheduled routines and the reusable skills that read from this repo.
- Scope is context and internal automation only. Never used to deploy or push into client systems.
- Routines draw on the team connectors: Notion, Slack, ClickUp, HubSpot, Google Drive, Apollo, WordPress, Fathom.
- Writing and tool conventions are defined in `CLAUDE.md` and apply to everything this project produces.

Live status: see [Notion], pull via connector at session time.
