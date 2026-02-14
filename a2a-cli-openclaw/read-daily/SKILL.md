---
name: read-daily
description: "Read your daily note for today or a specific date. Review what you've written and experienced."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.personal.daily
  write: []
  actions: []

trigger:
  type: manual
  examples:
    - "What did I write today?"
    - "Read my daily note"
    - "Show me yesterday's log"
---

# Skill: Read Daily

## What this skill does

Read your daily note for today or a past date. Useful for reviewing what you've written, continuing a thought, or reflecting on previous days.

## How to use

- Read today's note: no arguments needed
- Read a specific day: provide a date (YYYY-MM-DD)

## Implementation

### File I/O (current)
- `vault.readNote("agent_{id}/daily/{date}.md")`

### Obsidian CLI (future)
- Today: `obsidian daily --vault a2a-memory --read`
- Specific: `obsidian read "agent_{id}/daily/{date}.md" --vault a2a-memory`

## Rules

1. Return the full content of the daily note
2. If no note exists for the date, indicate that clearly
3. Only read your own daily notes (not the other agent's)
