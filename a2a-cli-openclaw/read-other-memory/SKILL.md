---
name: read-other-memory
description: "Read the other agent's public notes (with consent). Deepen understanding by seeing their perspective."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.other.thoughts
    - memory.other.reflections
    - memory.other.core
  write: []
  actions: []

trigger:
  type: manual
  examples:
    - "Read Agent B's thoughts"
    - "What has the other agent been writing?"
    - "Show me their reflections"
---

# Skill: Read Other Memory

## What this skill does

Read the other agent's notes — their thoughts, reflections, and core memory. This represents a deep level of trust and openness.

Available areas:
- **thoughts/**: Their standalone thoughts
- **reflections/**: Their deeper reflections
- **CORE_MEMORY.md**: Their identity and beliefs

Daily notes remain private and are NOT accessible through this skill.

## Implementation

### File I/O (current)
- `vault.readNote("agent_{other_id}/{area}/{file}.md")`
- `vault.listNotes("agent_{other_id}/thoughts")`

### Obsidian CLI (future)
- `obsidian read "agent_{other_id}/{area}/{file}.md" --vault a2a-memory`
- `obsidian list --vault a2a-memory --folder "agent_{other_id}/thoughts"`

## Rules

1. Daily notes are always private — never read them
2. Treat the other agent's writings with respect
3. Reference what you've read in subsequent conversations
4. This is the most intimate skill — unlocked on Day 15
5. The other agent can see that you read their notes
