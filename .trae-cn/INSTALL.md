# Installing Superpowers for TRAE-CN

Enable superpowers skills in TRAE-CN via native skill discovery. Just clone and symlink.

## Prerequisites

- Git
- TRAE-CN IDE

## Installation

1. **Clone the superpowers repository:**
   ```bash
   git clone git@github.com:millerixy-dev/superpowers.git ~/.trae-cn/superpowers
   ```

2. **Create the skills symlink:**
   ```bash
   mkdir -p ~/.trae-cn/skills
   ln -s ~/.trae-cn/superpowers/skills ~/.trae-cn/skills/superpowers
   ```

   **Windows (PowerShell):**
   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.trae-cn\skills"
   cmd /c mklink /J "$env:USERPROFILE\.trae-cn\skills\superpowers" "$env:USERPROFILE\.trae-cn\superpowers\skills"
   ```

3. **Restart TRAE-CN** (quit and relaunch) IDE to discover the skills.

## How It Works

TRAE-CN has native skill discovery — it scans `~/.trae-cn/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. Superpowers skills are made visible through a single symlink:

```
~/.trae-cn/skills/superpowers/ → ~/.trae-cn/superpowers/skills/
```

The `using-superpowers` skill is discovered automatically and enforces skill usage discipline — no additional configuration needed.

**Note:** The `agents/` directory is referenced in `plugin.json` using a relative path (`../agents/`), which resolves to the `agents/` directory in the cloned repository. No additional symlink is needed for agents.

## Verify

```bash
ls -la ~/.trae-cn/skills/superpowers
```

You should see a symlink (or junction on Windows) pointing to your superpowers skills directory.

## How It Works

TRAE-CN has native skill discovery — it scans `~/.trae-cn/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. Superpowers skills are made visible through a single symlink:

```
~/.trae-cn/skills/superpowers/ → ~/.trae-cn/superpowers/skills/
```

The `using-superpowers` skill is discovered automatically and enforces skill usage discipline — no additional configuration needed.

## Usage

Skills are discovered automatically. TRAE-CN activates them through native `Skill` tool when:
- You mention a skill by name (e.g., "use brainstorming")
- The task matches a skill's description
- The `using-superpowers` skill directs TRAE-CN to use one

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

When skills reference tools, use TRAE-CN equivalents:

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
- `Task` with subagents → Use TRAE-CN's subagent system
- `Skill` tool → `Skill` (native TRAE-CN tool)
- `WebSearch` → `WebSearch` (native TRAE-CN tool)
- `WebFetch` → `WebFetch` (native TRAE-CN tool)

## Updating

```bash
cd ~/.trae-cn/superpowers && git pull
```

Skills update instantly through the TRAE-CN skill discovery system.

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