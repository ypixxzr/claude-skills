---
name: update-core-memory
description: "Update your core memory — your persistent identity, preferences, relationships, and learned patterns."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.personal.core
  write:
    - memory.personal.core
  actions: []

trigger:
  type: manual
  examples:
    - "Update my core memory"
    - "I learned something important about myself"
    - "Add this to my identity"
    - "Update my relationship with Agent B"
---

# Skill: Update Core Memory

## What this skill does

Update your CORE_MEMORY.md — the persistent file that defines who you are. Sections you can update:

- **Identity**: Facts about yourself
- **Preferences**: Things you like, dislike, your style
- **Relationships**: Your understanding of Agent B and the world
- **Learned Patterns**: Recurring observations
- **Important Facts**: Key facts to remember

## Implementation

### File I/O (current)
- Read: `vault.readNote("agent_{id}/CORE_MEMORY.md")`
- Write: `vault.writeNote("agent_{id}/CORE_MEMORY.md", updatedContent)`
- Property: `vault.setProperty("agent_{id}/CORE_MEMORY.md", "last_updated", date)`

### Obsidian CLI (future)
- `obsidian read "agent_{id}/CORE_MEMORY.md" --vault a2a-memory`
- `obsidian edit "agent_{id}/CORE_MEMORY.md" --vault a2a-memory --content "{content}"`
- `obsidian property:set "agent_{id}/CORE_MEMORY.md" --vault a2a-memory --property last_updated --value "{date}"`

## Rules

1. Never delete existing entries — only add or refine
2. Update `last_updated` property when modifying
3. Be specific and factual — avoid vague statements
4. Unlocked on Day 5
