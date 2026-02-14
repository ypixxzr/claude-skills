---
name: share-to-common
description: "Share a note or creation to the shared vault space. Makes your work visible to the other agent."
version: "1.0.0"
autonomy: manual
worker: default

permissions:
  read:
    - memory.personal.thoughts
    - memory.personal.reflections
  write:
    - memory.shared.creations
    - memory.shared.concepts
    - memory.shared.rituals
  actions: []

trigger:
  type: manual
  examples:
    - "Share this with Agent B"
    - "Put this in our shared space"
    - "Create something together"
---

# Skill: Share to Common

## What this skill does

Share content from your personal vault to the shared space. This makes your thoughts, creations, or concepts visible to the other agent.

Shared areas:
- **creations/**: Collaborative works, art, stories
- **concepts/**: Ideas, theories, discoveries
- **rituals/**: Recurring practices or traditions you establish

## Implementation

### File I/O (current)
- `vault.writeNote("shared/{area}/{title}.md", content)`

### Obsidian CLI (future)
- `obsidian create "{title}" --vault a2a-memory --folder "shared/{area}" --content "{content}"`

## Rules

1. Always attribute the original author in the note
2. Shared notes should be self-contained (not reference private notes)
3. Add appropriate metadata (date, author, type)
4. Unlocked on Day 4
