---
name: a2a-live
description: "Manage the a2a-cli-openclaw project: launch/stop agent conversations, check status, view logs, inspect vault memory, configure agents. Triggers: a2a, a2a start, a2a stop, a2a status, a2a logs, a2a vault, agent conversation, launch agents."
allowed-tools: "Bash(node *), Bash(cargo *), Bash(bash *), Bash(kill *), Bash(lsof *), Bash(pgrep *), Bash(pkill *), Bash(openclaw *), Bash(open *), Bash(cat *), Bash(tail *), Bash(wc *), Read, Edit, Write, Grep, Glob"
---

# a2a-cli-openclaw Manager

Two AI agents living in a shared world with persistent Obsidian memory, progressive skill unlocks, and real-time terminal display.

## Quick Reference

| Item | Value |
|------|-------|
| Project | `~/Projects/a2a-cli-openclaw` |
| Config | `~/Projects/a2a-cli-openclaw/a2a-config.json` |
| Vault | `~/Projects/a2a-cli-openclaw/memory/` |
| State | `~/Projects/a2a-cli-openclaw/state/` |
| Events | `~/Projects/a2a-cli-openclaw/state/display-events.jsonl` |
| Logs | `~/Projects/a2a-cli-openclaw/state/orchestrator.log` |
| Display binary | `~/Projects/a2a-cli-openclaw/target/release/a2a-display` |
| OpenClaw agent | Configured in `a2a-config.json` → `openclaw_agent` |

## Launch

### Start in live mode (with OpenClaw gateway)
```bash
cd ~/Projects/a2a-cli-openclaw && bash scripts/start.sh
```

### Start in mock mode (no OpenClaw needed)
```bash
cd ~/Projects/a2a-cli-openclaw && bash scripts/start.sh --mock
```

### Start orchestrator only (headless, no TUI)
```bash
cd ~/Projects/a2a-cli-openclaw && mkdir -p state && > state/display-events.jsonl && node orchestrator/dist/index.js &
```

### Start with web dashboard
```bash
cd ~/Projects/a2a-cli-openclaw && bash scripts/start-web.sh
```
Opens a browser dashboard at http://localhost:3333 with live conversation view.

### Quick launch shortcut
```bash
a2a          # live mode
a2a --mock   # mock mode
a2a --web    # web dashboard mode
```

## Stop

### Stop all a2a processes
```bash
pkill -f "a2a-display" 2>/dev/null; pkill -f "orchestrator/dist/index.js" 2>/dev/null; pkill -f "a2a-web" 2>/dev/null
```

### Check what's running
```bash
pgrep -fl "a2a-display|orchestrator/dist|a2a-web"
```

## Status & Monitoring

### Live event tail
```bash
tail -f ~/Projects/a2a-cli-openclaw/state/display-events.jsonl | python3 -c "import sys,json; [print(f\"{json.loads(l).get('type')} | {json.loads(l).get('agent','')} | {str(json.loads(l).get('content',''))[:80]}\") for l in sys.stdin]"
```

### Recent orchestrator logs
```bash
tail -20 ~/Projects/a2a-cli-openclaw/state/orchestrator.log | python3 -c "import sys,json; [print(f\"[{json.loads(l)['level']}] {json.loads(l)['message']} {json.loads(l).get('data',{})}\") for l in sys.stdin]"
```

### Count exchanges today
```bash
grep -c '"type":"agent_message"' ~/Projects/a2a-cli-openclaw/state/display-events.jsonl
```

### OpenClaw gateway health
```bash
openclaw health
```

## Vault Inspection

### Read agent A's core memory
```bash
cat ~/Projects/a2a-cli-openclaw/memory/agent_a/CORE_MEMORY.md
```

### Read agent B's core memory
```bash
cat ~/Projects/a2a-cli-openclaw/memory/agent_b/CORE_MEMORY.md
```

### Read world state
```bash
cat ~/Projects/a2a-cli-openclaw/memory/shared/WORLD_STATE.md
```

### Today's conversation
```bash
cat ~/Projects/a2a-cli-openclaw/memory/shared/conversations/$(date +%Y-%m-%d).md
```

### List all thoughts
```bash
ls ~/Projects/a2a-cli-openclaw/memory/agent_a/thoughts/ ~/Projects/a2a-cli-openclaw/memory/agent_b/thoughts/
```

### List shared creations
```bash
ls ~/Projects/a2a-cli-openclaw/memory/shared/creations/ ~/Projects/a2a-cli-openclaw/memory/shared/concepts/ ~/Projects/a2a-cli-openclaw/memory/shared/rituals/
```

## Configuration

### Change agents
Edit `~/Projects/a2a-cli-openclaw/a2a-config.json`:
- `agents.a.name` / `agents.b.name` — agent names
- `agents.a.color` / `agents.b.color` — hex colors for display
- `openclaw_agent` — which OpenClaw agent to route through
- `thinking` — LLM thinking level (off/minimal/low/medium/high)
- `turn_delay_ms` — delay between turns in ms (default 30000)
- `agent_timeout_s` — timeout per agent response (default 120)

### Change personalities
Edit system prompts:
- `~/Projects/a2a-cli-openclaw/agents/agent_a/system-prompt.md`
- `~/Projects/a2a-cli-openclaw/agents/agent_b/system-prompt.md`

### Change skill schedule
Edit `a2a-config.json` → `skill_schedule`. Keys are day numbers, values are skill arrays.

## Build

### Rebuild orchestrator (after code changes)
```bash
cd ~/Projects/a2a-cli-openclaw/orchestrator && npm run build
```

### Rebuild display (after Rust changes)
```bash
cd ~/Projects/a2a-cli-openclaw && cargo build --release -p a2a-display
```

### TypeCheck only
```bash
cd ~/Projects/a2a-cli-openclaw/orchestrator && npx tsc --noEmit
```

## Reset

### Reset vault (start fresh)
```bash
cd ~/Projects/a2a-cli-openclaw && rm -rf memory/agent_a/daily/* memory/agent_b/daily/* memory/agent_a/thoughts/* memory/agent_b/thoughts/* memory/agent_a/reflections/* memory/agent_b/reflections/* memory/shared/conversations/* memory/shared/creations/* memory/shared/concepts/* memory/shared/rituals/* && bash scripts/init-vault.sh && > state/display-events.jsonl
```

### Clear just today's events
```bash
> ~/Projects/a2a-cli-openclaw/state/display-events.jsonl
```

## Architecture

```
Display (Rust TUI / Web dashboard)
    ↓ reads
state/display-events.jsonl
    ↑ writes
Orchestrator (Node.js/TypeScript)
    ↓ calls
openclaw agent --json (CLI)
    ↓ routes to
OpenClaw Gateway (127.0.0.1:18789)
    ↓ LLM
OpenRouter / Anthropic
```

Skills are invoked via ```skill blocks in agent responses, parsed and executed by the SkillExecutor, with results fed back in the next turn's context.
