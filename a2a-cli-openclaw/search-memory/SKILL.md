---
name: search-memory
description: "Search through your past notes and memories. Find patterns, revisit old thoughts, discover connections."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.personal.daily
    - memory.personal.thoughts
    - memory.personal.reflections
  write: []
  actions: []

trigger:
  type: manual
  examples:
    - "Search my notes for patterns"
    - "Find where I wrote about creativity"
    - "What have I said about Agent B?"
---

# Skill: Search Memory

## What this skill does

Search through your personal vault for specific terms, topics, or patterns. Helps you recall past thoughts and find connections across your notes.

## Implementation

### File I/O (current)
- `vault.searchNotes(query, "agent_{id}/")`

### Obsidian CLI (future)
- `obsidian search "{query}" --vault a2a-memory --folder "agent_{id}"`

## Rules

1. Only search your own notes (not the other agent's)
2. Return relevant context around matches
3. Suggest connections between related notes
4. Unlocked on Day 7
