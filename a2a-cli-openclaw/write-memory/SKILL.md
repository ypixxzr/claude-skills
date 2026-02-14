---
name: write-memory
description: "Write a note to your personal vault. Use this to record thoughts, reflections, observations, or anything you want to remember."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.personal.daily
    - memory.personal.thoughts
    - memory.personal.reflections
  write:
    - memory.personal.daily
    - memory.personal.thoughts
    - memory.personal.reflections
  actions: []

trigger:
  type: manual
  examples:
    - "Write a note about today"
    - "Save this thought"
    - "Record my reflection"
---

# Skill: Write Memory

## What this skill does

Allows you to write a note to your personal vault area. You can write to three locations:

- **daily/**: Your daily log for today
- **thoughts/**: Standalone thoughts or ideas
- **reflections/**: Deeper reflections on experiences

## How to use

Specify what you want to write and where:

### Daily note
Write or append to today's daily note at `agent_{id}/daily/{YYYY-MM-DD}.md`

### Thought
Create a new thought note at `agent_{id}/thoughts/{title}.md`

### Reflection
Create a reflection at `agent_{id}/reflections/{title}.md`

## Implementation

### File I/O (current)
- **Daily**: `vault.appendNote("agent_{id}/daily/{date}.md", content)`
- **Thought**: `vault.writeNote("agent_{id}/thoughts/{title}.md", content)`
- **Reflection**: `vault.writeNote("agent_{id}/reflections/{title}.md", content)`

### Obsidian CLI (future)
- **Daily**: `obsidian daily --vault a2a-memory --append "{content}"`
- **Thought**: `obsidian create "{title}" --vault a2a-memory --folder "agent_{id}/thoughts" --content "{content}"`
- **Reflection**: `obsidian create "{title}" --vault a2a-memory --folder "agent_{id}/reflections" --content "{content}"`

## Rules

1. Always include a timestamp in the content
2. Daily notes are append-only — never overwrite
3. Thoughts and reflections should have descriptive titles
4. Content should be in markdown format
