---
name: openclaw
description: "Manage OpenClaw personal AI gateway: gateway control, WhatsApp/iMessage messaging, cron jobs, skills, agents, logs, diagnostics, and configuration. Triggers: openclaw, gateway, send message, whatsapp, imessage, cron, schedule, openclaw status, openclaw logs, openclaw doctor."
allowed-tools: "Bash(openclaw *), Bash(launchctl *), Bash(curl *), Bash(imsg *), Read, Grep, Glob"
---

# OpenClaw Management

OpenClaw is a personal AI assistant gateway installed on this Mac. It runs as a launchd daemon and bridges WhatsApp, iMessage, and other channels to AI agents (Ypixx-Core).

## Quick Reference

| Item | Value |
|------|-------|
| Binary | `/opt/homebrew/bin/openclaw` |
| Version | 2026.1.30 |
| Config | `~/.openclaw/openclaw.json` |
| Workspace | `~/.openclaw/workspace/` |
| Skills dir | `~/.openclaw/skills/` |
| Logs | `~/.openclaw/logs/gateway.log` |
| Error logs | `~/.openclaw/logs/gateway.err.log` |
| Service | `ai.openclaw.gateway` (launchd) |
| Gateway port | 18789 (loopback) |
| Auth token | in `~/.openclaw/openclaw.json` → `gateway.auth.token` |
| Owner | Yannis (@ypixxzr) |

## Gateway Control

### Check status
```bash
openclaw health
```

### Check service is running
```bash
launchctl list ai.openclaw.gateway
```

### Restart gateway
```bash
openclaw gateway restart
```

### Stop gateway
```bash
launchctl unload ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### Start gateway
```bash
launchctl load ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### Full diagnostics
```bash
openclaw doctor
```

### View dashboard (opens browser)
```bash
openclaw dashboard
```

## Messaging

### Send WhatsApp message
```bash
openclaw message send --channel whatsapp --target "+33XXXXXXXXX" --message "Hello"
```

### Send iMessage
```bash
imsg send --to "contact@email.com" --text "Hello"
imsg send --to "+33XXXXXXXXX" --text "Hello"
```

### List iMessage chats
```bash
imsg chats
```

### iMessage history
```bash
imsg history --chat "contact@email.com" --limit 20
```

### Channel status
```bash
openclaw status
openclaw channels list
```

### WhatsApp allowlist
Configured contacts in `~/.openclaw/openclaw.json` → `channels.whatsapp.allowFrom`.

### iMessage allowlist
Configured contacts in `~/.openclaw/openclaw.json` → `channels.imessage.allowFrom`.

## Agent Control

### Run an agent turn
```bash
openclaw agent --message "Do something" --deliver
openclaw agent --to "+33XXXXXXXXX" --message "Run summary" --deliver
```

### Manage agents
```bash
openclaw agents list
openclaw agents info <agent-name>
```

### Agent architecture
- **Ypixx-Core**: Central orchestrator (main brain)
- **Ypixx-Clone**: Personal messaging persona (iMessage/WhatsApp)
- **Ypixx-Assistant**: Technical/infra management with SSH
- **Ypixx-Streamer**: Twitch/Discord community

Agent config: `~/.openclaw/workspace/IDENTITY.md`

## Cron / Scheduling

### List cron jobs
```bash
openclaw cron list
```

### Create a job
```bash
openclaw cron add --name "morning-brief" --cron "0 8 * * *" --message "Run morning briefing"
```

### Run a job now
```bash
openclaw cron run <job-id>
```

### Pause/resume
```bash
openclaw cron pause <job-id>
openclaw cron resume <job-id>
```

### Delete a job
```bash
openclaw cron delete <job-id>
```

Job store: `~/.openclaw/cron/jobs.json`

## Skills Management

### List all skills
```bash
openclaw skills list
```

### Check skill readiness
```bash
openclaw skills check
```

### Skill info
```bash
openclaw skills info <skill-name>
```

### Skill format
OpenClaw skills are `SKILL.md` files in `~/.openclaw/skills/<name>/SKILL.md` with YAML frontmatter:
```yaml
---
name: skill-name
description: "What it does. Triggers: keyword1, keyword2."
metadata: {"openclaw":{"emoji":"...", "requires":{"bins":["curl"]}}}
---
# Skill Title
Instructions and bash code blocks the agent can use.
```

Skills dirs: `~/.openclaw/skills/` (custom) + bundled skills in the npm package.

## Logs & Debugging

### View recent logs
```bash
openclaw logs
openclaw logs --tail 50
openclaw logs --follow
```

### Read log files directly
- Gateway stdout: `~/.openclaw/logs/gateway.log`
- Gateway stderr: `~/.openclaw/logs/gateway.err.log`
- Command log: `~/.openclaw/logs/commands.log`

### Sessions
```bash
openclaw sessions
```

### System events
```bash
openclaw system events
```

## Configuration

### View config
```bash
openclaw config get <key>
```

### Set config
```bash
openclaw config set <key> <value>
```

### Interactive configure
```bash
openclaw configure
```

### Key config paths
| Key | Description |
|-----|-------------|
| `agents.defaults.model.primary` | Default LLM model |
| `channels.whatsapp.allowFrom` | WhatsApp allowlist |
| `channels.imessage.allowFrom` | iMessage allowlist |
| `gateway.port` | Gateway port |
| `cron.enabled` | Cron scheduler on/off |
| `skills.load.extraDirs` | Extra skill directories |
| `tools.exec.safeBins` | Allowed executables |

### Auth profiles
```bash
openclaw config get auth.profiles
```
Configured: OpenRouter (default) + Anthropic (default).

### Models configured
- `anthropic/claude-sonnet-4-5-20250929` (primary)
- `anthropic/claude-haiku-4-5-20251001`
- `openrouter/auto`
- `openrouter/deepseek/deepseek-chat`

## Infrastructure

### VPS access
```bash
ssh vps-openclaw
```
- IP: 109.176.197.82
- Sites: portfolio.ydev.fr, openclaw.ydev.fr

### Launchd plist
`~/Library/LaunchAgents/ai.openclaw.gateway.plist`

### Python venv
`~/.openclaw/venv` (Python 3.11) - used by some skills.

### Update check
```bash
openclaw update check
```

## Installed Extensions (Channels)

WhatsApp, Telegram, Discord, Slack, Signal, iMessage, Matrix, Mattermost, Google Chat, Line, Teams, Twitch, Nostr, BlueBubbles, Zalo, Voice Call, and more.

Currently **enabled**: WhatsApp + iMessage.

## Common Workflows

### "Is OpenClaw running?"
```bash
openclaw health && echo "OK" || echo "DOWN"
```

### "Restart everything"
```bash
openclaw gateway restart
```

### "Send Yannis a WhatsApp"
```bash
openclaw message send --channel whatsapp --target "+33607289350" --message "Your message"
```

### "What's in the logs?"
Read `~/.openclaw/logs/gateway.log` (last 100 lines).

### "Add a new cron job"
```bash
openclaw cron add --name "job-name" --cron "CRON_EXPR" --message "What to do"
```

### "Install/create a new skill"
Create `~/.openclaw/skills/<name>/SKILL.md` following the skill format above.

For detailed reference on all CLI subcommands, see [cli-reference.md](cli-reference.md).
For channel-specific details, see [channels.md](channels.md).
