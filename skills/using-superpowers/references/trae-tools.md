# TRAE Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your platform equivalent:

| Skill references | TRAE equivalent |
|-----------------|------------------|
| `TodoWrite` (task tracking) | `TodoWrite` (native TRAE tool) |
| `AskUserQuestion` (user interaction) | `AskUserQuestion` (native TRAE tool) |
| `GetDiagnostics` (language diagnostics) | `GetDiagnostics` (native TRAE tool) |
| `Read` (file reading) | `Read` (native TRAE tool) |
| `Write` (file creation) | `Write` (native TRAE tool) |
| `Edit` (file editing) | `SearchReplace` (native TRAE tool) |
| `DeleteFile` (file deletion) | `DeleteFile` (native TRAE tool) |
| `SearchCodebase` (code search) | `SearchCodebase` (native TRAE tool) |
| `Glob` (file pattern matching) | `Glob` (native TRAE tool) |
| `Grep` (content search) | `Grep` (native TRAE tool) |
| `Bash` (run commands) | `RunCommand` (native TRAE tool) |
| `CheckCommandStatus` (command status) | `CheckCommandStatus` (native TRAE tool) |
| `StopCommand` (stop command) | `StopCommand` (native TRAE tool) |
| `OpenPreview` (preview URL) | `OpenPreview` (native TRAE tool) |
| `Skill` tool (invoke a skill) | `Skill` (native TRAE tool) |
| `WebSearch` (web search) | `WebSearch` (native TRAE tool) |
| `WebFetch` (fetch URL) | `WebFetch` (native TRAE tool) |

## Subagent dispatch

TRAE supports subagent dispatch through the native `Task` tool or equivalent mechanisms. When skills reference:

| Skill instruction | TRAE equivalent |
|-------------------|------------------|
| `Task tool (dispatch subagent)` | Use TRAE's subagent system |
| `Task tool (superpowers:code-reviewer)` | Use TRAE's subagent with `agents/code-reviewer.md` content |
| Multiple `Task` calls (parallel) | Multiple subagent calls |
| Task returns result | Wait for subagent completion |
| Task completes automatically | Subagent cleanup handled by TRAE |

### Named agent dispatch

Claude Code skills reference named agent types like `superpowers:code-reviewer`. When a skill says to dispatch a named agent type:

1. Find the agent's prompt file (e.g., `agents/code-reviewer.md` or the skill's local prompt `code-quality-reviewer-prompt.md`)
2. Read the prompt content
3. Fill any template placeholders (`{BASE_SHA}`, `{WHAT_WAS_IMPLEMENTED}`, etc.)
4. Dispatch a subagent with the filled content as the instruction

| Skill instruction | TRAE equivalent |
|-------------------|------------------|
| `Task tool (superpowers:code-reviewer)` | Dispatch subagent with `code-reviewer.md` content |
| `Task tool (general-purpose)` with inline prompt | Dispatch subagent with the same prompt |

### Message framing

Structure subagent instructions for maximum instruction adherence:

```
Your task is to perform the following. Follow the instructions below exactly.

<agent-instructions>
[filled prompt content from the agent's .md file]
</agent-instructions>

Execute this now. Output ONLY the structured response following the format
specified in the instructions above.
```

- Use task-delegation framing ("Your task is...") rather than persona framing ("You are...")
- Wrap instructions in XML tags — the model treats tagged blocks as authoritative
- End with an explicit execution directive to prevent summarization of the instructions

## Environment Detection

Skills that create worktrees or finish branches should detect their environment with read-only git commands before proceeding:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → already in a linked worktree (skip creation)
- `BRANCH` empty → detached HEAD (cannot branch/push/PR from sandbox)

See `using-git-worktrees` Step 0 and `finishing-a-development-branch` Step 1 for how each skill uses these signals.

## Additional TRAE tools

| Tool | Purpose |
|------|---------|
| `LS` | List files and directories |
| `TodoWrite` | Create and manage structured task lists |
| `AskUserQuestion` | Ask questions during execution with multiple choice support |

## Skill discovery

TRAE has native skill discovery — it scans `~/.trae/skills/` at startup, parses SKILL.md frontmatter, and loads skills on demand. The `using-superpowers` skill is discovered automatically and enforces skill usage discipline.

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