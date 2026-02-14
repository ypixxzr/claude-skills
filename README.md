# Claude Code Skills

Shared skills for Claude Code CLI.

## Installation

```bash
git clone https://github.com/ypixxzr/claude-skills.git /tmp/claude-skills-sync
cp -r /tmp/claude-skills-sync/openclaw ~/.claude/skills/
cp -r /tmp/claude-skills-sync/a2a-live ~/.claude/skills/
cp -r /tmp/claude-skills-sync/a2a-cli-openclaw ~/.claude/skills/
rm -rf /tmp/claude-skills-sync
```

## Skills

### `openclaw`
Manage the OpenClaw personal AI gateway: gateway control, messaging (WhatsApp/iMessage), cron jobs, skills, agents, logs, diagnostics.

### `a2a-live`
Manage the a2a-cli-openclaw project: launch/stop agent conversations, check status, view logs, inspect vault memory, configure agents.

### `a2a-cli-openclaw/*`
6 agent memory skills used by the a2a orchestrator:
- `write-memory` — Write daily notes, thoughts, reflections
- `read-daily` — Read daily notes
- `share-to-common` — Share to the common vault space
- `update-core-memory` — Update persistent identity
- `search-memory` — Search through past notes
- `read-other-memory` — Read the other agent's notes (day 15+)
