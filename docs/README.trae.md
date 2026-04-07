# Superpowers for TRAE

Complete guide for using Superpowers with TRAE IDE.

## Installation

### Quick Install

Tell TRAE:

```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.trae/INSTALL.md
```

### Manual Installation

#### Prerequisites

- TRAE IDE
- Git

#### Steps

1. Clone the repo:
   ```bash
   git clone https://github.com/obra/superpowers.git ~/.trae/superpowers
   ```

2. Create the skills symlink:
   ```bash
   mkdir -p ~/.trae/skills
   ln -s ~/.trae/superpowers/skills ~/.trae/skills/superpowers
   ```

3. Restart TRAE.

#### Windows

Use a junction junction instead of a symlink (works without Developer Mode):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.trae\skills"
cmd /c mklink /J "$env:USERPROFILE\.trae\skills\superpowers" "$env:USERPROFILE\.trae\superpowers\skills"
```

## How It Works

TRAE has native skill discovery — it scans `~/.trae/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. Superpowers skills are made visible through a single symlink:

```
~/.trae/skills/superpowers/ → ~/.trae/superpowers/skills/
```

The `using-superpowers` skill is discovered automatically and enforces skill usage discipline — no additional configuration needed.

## Usage

### Finding Skills

Use TRAE's native `Skill` tool to list all available skills.

### Loading a Skill

Use the `Skill` tool to load a specific skill when needed.

### Personal Skills

Create your own skills in `~/.trae/skills/`:

```bash
mkdir -p ~/.trae/skills/my-skill
```

Create `~/.trae/skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

The `description` field is how TRAE decides when to activate a skill automatically — write it as a clear trigger condition.

## Tool Mapping

Skills written for Claude Code are automatically adapted for TRAE:

- `TodoWrite` → `TodoWrite` (native TRAE tool)
- `AskUserQuestion` → `AskUserQuestion` (native TRAE tool)
- `GetDiagnostics` → `GetDiagnostics` (native TRAE tool)
- `Read` → `Read` (native TRAE tool)
- `Write` → `Write` (native TRAE tool)
- `Edit` → `SearchReplace` (native TRAE tool)
- `DeleteFile` → `DeleteFile` (native TRAE tool)
- `SearchCodebase` → `SearchCodebase` (native TRAE tool)
- `Glob` → `Glob` (native TRAE tool)
- `Grep` → `Grep` (native TRAE tool)
- `Bash` → `RunCommand` (native TRAE tool)
- `CheckCommandStatus` → `CheckCommandStatus` (native TRAE tool)
- `StopCommand` → `StopCommand` (native TRAE tool)
- `OpenPreview` → `OpenPreview` (native TRAE tool)
- `Skill` tool → `Skill` (native TRAE tool)
- `WebSearch` → `WebSearch` (native TRAE tool)
- `WebFetch` → `WebFetch` (native TRAE tool)
- `Task` with subagents → TRAE's subagent system

See [skills/using-superpowers/references/trae-tools.md](../skills/using-superpowers/references/trae-tools.md) for detailed tool mapping information.

## Updating

```bash
cd ~/.trae/superpowers && git pull
```

Skills update instantly through the symlink.

## Uninstalling

```bash
rm ~/.trae/skills/superpowers
```

**Windows (PowerShell):**
```powershell
Remove-Item "$env:USERPROFILE\.trae\skills\superpowers"
```

Optionally delete the clone: `rm -rf ~/.trae/superpowers` (Windows: `Remove-Item -Recurse -Force "$env:USERPROFILE\.trae\superpowers"`).

## Troubleshooting

### Skills not showing up

1. Verify the symlink: `ls -la ~/.trae/skills/superpowers`
2. Check skills exist: `ls ~/.trae/superpowers/skills`
3. Restart TRAE — skills are discovered at startup

### Windows junction issues

Junctions normally work without special permissions. If creation fails, try running PowerShell as administrator.

### Skills not triggering

1. Check that skill descriptions are clear and match your task
2. Use the `Skill` tool to manually load a skill
3. Verify the `using-superpowers` skill is loaded

## Getting Help

- Report issues: https://github.com/obra/superpowers/issues
- Main documentation: https://github.com/obra/superpowers
- TRAE documentation: Check your TRAE IDE help system