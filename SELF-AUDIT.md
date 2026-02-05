# SDLC Self-Audit Guide

**When to run this:** When asked by the fleet manager, your owner, or when you suspect you have untracked work.

## Step 1: Scan Your Workspace

List everything in your workspace that looks like a project:
- Directories with code, scripts, apps, services
- Anything with a README.md, package.json, or source files
- Skills you've built or customized
- Config files for services you run

**Skip:** memory/, canvas/, logs/, standard workspace files (AGENTS.md, SOUL.md, etc.)

## Step 2: Check Each Against the SDLC

For each thing you found:

| Check | How |
|-------|-----|
| Has a project folder? | Does `projects/<name>/PROJECT.md` exist? |
| Has a design doc? | Does `projects/<name>/DESIGN.md` exist? |
| Has been audited? | Does `projects/<name>/AUDIT.md` exist? |
| Has a changelog? | Does `projects/<name>/CHANGELOG.md` exist? |
| Has a git repo? | Is there a `.git` dir, or a repo noted in PROJECT.md? |
| Is registered with CMDB? | Does PROJECT.md say "CMDB Registered: Yes"? |

## Step 3: Create Missing Artifacts

For each untracked project:
1. Create `projects/<name>/PROJECT.md` from the template in `skills/sdlc/templates/`
2. Fill in what you know — description, current state, owner (the human, not you)
3. Mark what's missing: DESIGN.md, AUDIT.md, CHANGELOG.md, repo
4. Set CMDB registration to "Pending"

## Step 4: Report

Produce an audit report:

```
SDLC SELF-AUDIT REPORT
Node: <your-node-name>
Date: <today>

REGISTERED PROJECTS:
- <name> — status, has design: Y/N, has audit: Y/N, has repo: Y/N

NEWLY DISCOVERED (untracked):
- <name> — description, created PROJECT.md, needs: [list]

SKILLS INSTALLED:
- <name> — has SKILL.md: Y/N

ISSUES FOUND:
- <description>
```

Post this report in your workspace at `SELF-AUDIT-REPORT.md` so the fleet manager can read it via EFS.

## Step 5: Catch Up

Don't just report — actually create the project folders and PROJECT.md files. The goal is that after the audit, every piece of work has at minimum a PROJECT.md documenting what it is, who owns it, and what SDLC artifacts are missing.
