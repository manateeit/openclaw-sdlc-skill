# OpenClaw SDLC Skill

Software Development Lifecycle methodology for OpenClaw/Clawdbot agents.

## Version
3.0

## Purpose
Enforce disciplined development practices with Agile hierarchy on every agent.

## Installation

1. Copy this directory to your agent's `skills/sdlc/` directory:
   ```bash
   cp -r openclaw-sdlc-skill /path/to/clawd/skills/sdlc/
   ```

2. Ensure `SKILL.md` is readable by the agent

3. Restart your OpenClaw gateway

## Files Included

- `SKILL.md` - Main SDLC methodology (always active)
- `SELF-AUDIT.md` - Self-audit checklist
- `templates/INITIATIVES.md` - Work registry template
- `templates/PROJECT.md` - Epic project template
- `templates/DESIGN.md` - Design document template
- `templates/AUDIT.md` - Security audit template

## Quick Start

1. Create `INITIATIVES.md` in your workspace root
2. Create `ACTIVITY-LOG.md` for tracking work
3. The skill auto-activates on every request

## Hierarchy

```
Initiative (Program)
├── Epic (Project)
│   ├── Story (Feature)
│   │   └── Task (Action)
```

## Classification Levels

- 🔴 **PROJECT** - Multi-week, update INITIATIVES.md
- 🟡 **TASK** - Hours/days, log in ACTIVITY-LOG.md
- 🟢 **QUICK** - Minutes, just do it

## Created By

Chris McKenna / Manatee IT
