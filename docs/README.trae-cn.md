# Superpowers for TRAE-CN

Complete guide for using Superpowers with TRAE-CN IDE.

## Installation

### Quick Install

Tell TRAE-CN:

```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.trae-cn/INSTALL.md
```

### Manual Installation

#### Prerequisites

- TRAE-CN IDE
- Git

#### Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.trae-cn/superpowers
   ```

2. Create the skills symlink:
   ```bash
   mkdir -p ~/.trae-cn/skills
   ln -s ~/.trae-cn/superpowers/skills ~/.trae-cn/skills/superpowers
   ```

3. Restart TRAE-CN.

#### Windows

Use a junction instead of a symlink (works without Developer Mode):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.trae-cn\skills"
cmd /c mklink /J "$env:USERPROFILE\.trae-cn\skills\superpowers" "$env:USERPROFILE\.trae-cn\superpowers\skills"
```

## How It Works

TRAE-CN has native skill discovery — it scans `~/.trae-cn/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. Superpowers skills are made visible through a single symlink:

```
~/.trae-cn/skills/superpowers/ → ~/.trae-cn/superpowers/skills/
```

The `using-superpowers` skill is discovered automatically and enforces skill usage discipline — no additional configuration needed.

## Usage

### Finding Skills

Use TRAE-CN's native `Skill` tool to list all available skills.

### Loading a Skill

Use the `Skill` tool to load a specific skill when needed.

### Personal Skills

Create your own skills in `~/.trae-cn/skills/`:

```bash
mkdir -p ~/.trae-cn/skills/my-skill
```

Create `~/.trae-cn/skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

The `description` field is how TRAE-CN decides when to activate a skill automatically — write it as a clear trigger condition.

## Tool Mapping

Skills written for Claude Code are automatically adapted for TRAE-CN:

- `TodoWrite` → `TodoWrite` (native TRAE-CN tool)
- `AskUserQuestion` → `AskUserQuestion` (native TRAE-CN tool)
- `GetDiagnostics` → `GetDiagnostics` (native TRAE-CN tool)
- `Read` → `Read` (native TRAE-CN tool)
- `Write` → `Write` (native TRAE-CN tool)
- `Edit` → `SearchReplace` (native TRAE-CN tool)
- `DeleteFile` → `DeleteFile` (native TRAE-CN tool)
- `SearchCodebase` → `SearchCodebase` (native TRAE-CN tool)
- `Glob` → `Glob` (native TRAE-CN tool)
- `Grep` → `Grep` (native TRAE-CN tool)
- `Bash` → `RunCommand` (native TRAE-CN tool)
- `CheckCommandStatus` → `CheckCommandStatus` (native TRAE-CN tool)
- `StopCommand` → `StopCommand` (native TRAE-CN tool)
- `OpenPreview` → `OpenPreview` (native TRAE-CN tool)
- `Skill` tool → `Skill` (native TRAE-CN tool)
- `WebSearch` → `WebSearch` (native TRAE-CN tool)
- `WebFetch` → `WebFetch` (native TRAE-CN tool)
- `Task` with subagents → TRAE-CN's subagent system

See [skills/using-superpowers/references/trae-cn-tools.md](../skills/using-superpowers/references/trae-cn-tools.md) for detailed tool mapping information.

## Updating

```bash
cd ~/.trae-cn/superpowers && git pull
```

Skills update instantly through the symlink.

## Uninstalling

```bash
rm ~/.trae-cn/skills/superpowers
```

**Windows (PowerShell):**
```powershell
Remove-Item "$env:USERPROFILE\.trae-cn\skills\superpowers"
```

Optionally delete the clone: `rm -rf ~/.trae-cn/superpowers` (Windows: `Remove-Item -Recurse -Force "$env:USERPROFILE\.trae-cn\superpowers"`).

## Troubleshooting

### Skills not showing up

1. Verify the symlink: `ls -la ~/.trae-cn/skills/superpowers`
2. Check skills exist: `ls ~/.trae-cn/superpowers/skills`
3. Restart TRAE-CN — skills are discovered at startup

### Windows junction issues

Junctions normally work without special permissions. If creation fails, try running PowerShell as administrator.

### Skills not triggering

1. Check that skill descriptions are clear and match your task
2. Use the `Skill` tool to manually load a skill
3. Verify the `using-superpowers` skill is loaded

## Getting Help

- Report issues: https://github.com/obra/superpowers/issues
- Main documentation: https://github.com/obra/superpowers
- TRAE-CN documentation: Check your TRAE-CN IDE help system