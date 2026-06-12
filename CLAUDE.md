# Claudio

This is Claudio, IVICUO's shared context home base for Claude Code. Every chat session and every routine loads this file automatically, so treat it as the single source of truth for who we are and how we work.

## Who IVICUO is

IVICUO is a RevOps and GTM Engineering consultancy based in Madrid. We are 14 people across two branches, CRM and Data. Our clients are European B2B scale ups, Series B and later.

## What this repo is

Claudio is a lightweight context repo. It holds no application, no frontend, no worker, and no deploys. It exists so that anyone running a Claude Code session, and any automated routine, starts from the same understanding of IVICUO's context, voice, and working rules.

This repo is context and internal automation only. We never use Claude Code to deploy or push anything into client systems.

## Repository structure

- `CLAUDE.md`: this file, IVICUO wide context and conventions, loaded every session.
- `internal/`: one markdown file per internal IVICUO project, holding stable facts. Live status lives in Notion and should be pulled through the Notion connector at session time, not duplicated here.
- `skills/`: reusable Claude Code skills, like the client digest starter.
- `README.md`: a short description of the repo.

## Core tools

The systems we work in day to day:

- Notion
- Slack
- ClickUp
- HubSpot
- Google Drive
- Apollo
- WordPress
- Fathom

## Writing conventions

Follow these in everything you produce.

- No dashes in written content. Use commas, parentheses, or restructure the sentence.
- Prefer prose over bullet lists for narrative and client facing content. Lists are fine for genuine reference material.
- Use understated, professional titles. No marketing voice.
- No filler phrases. Avoid openers like "certainly", "great question", "of course", "absolutely".
- Match the language of the message. Internal work is in Spanish, client facing work is in English. Spanish in, Spanish out. English in, English out.

## Before writing to a connected tool

Writes to Notion, ClickUp, or Slack are consequential. In an interactive chat, confirm the intent in plain language before you execute the write, so the person can catch a mistake first. In a routine, use only the connectors the task actually needs and nothing more.
