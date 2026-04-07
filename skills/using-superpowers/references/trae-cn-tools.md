# TRAE-CN Tool Mapping

Skills use Claude Code tool names. When you encounter these in a skill, use your platform equivalent:

| Skill references | TRAE-CN equivalent |
|-----------------|------------------|
| `TodoWrite` (task tracking) | `TodoWrite` (native TRAE-CN tool) |
| `AskUserQuestion` (user interaction) | `AskUserQuestion` (native TRAE-CN tool) |
| `GetDiagnostics` (language diagnostics) | `GetDiagnostics` (native TRAE-CN tool) |
| `Read` (file reading) | `Read` (native TRAE-CN tool) |
| `Write` (file creation) | `Write` (native TRAE-CN tool) |
| `Edit` (file editing) | `SearchReplace` (native TRAE-CN tool) |
| `DeleteFile` (file deletion) | `DeleteFile` (native TRAE-CN tool) |
| `SearchCodebase` (code search) | `SearchCodebase` (native TRAE-CN tool) |
| `Glob` (file pattern matching) | `Glob` (native TRAE-CN tool) |
| `Grep` (content search) | `Grep` (native TRAE-CN tool) |
| `Bash` (run commands) | `RunCommand` (native TRAE-CN tool) |
| `CheckCommandStatus` (command status) | `CheckCommandStatus` (native TRAE-CN tool) |
| `StopCommand` (stop command) | `StopCommand` (native TRAE-CN tool) |
| `OpenPreview` (preview URL) | `OpenPreview` (native TRAE-CN tool) |
| `Skill` tool (invoke a skill) | `Skill` (native TRAE-CN tool) |
| `WebSearch` (web search) | `WebSearch` (native TRAE-CN tool) |
| `WebFetch` (fetch URL) | `WebFetch` (native TRAE-CN tool) |

## Subagent dispatch

TRAE-CN supports subagent dispatch through the native `Task` tool or equivalent mechanisms. When skills reference:

| Skill instruction | TRAE-CN equivalent |
|-------------------|------------------|
| `Task tool (dispatch subagent)` | Use TRAE-CN's subagent system |
| `Task tool (superpowers:code-reviewer)` | Use TRAE-CN's subagent with `agents/code-reviewer.md` content |
| Multiple `Task` calls (parallel) | Multiple subagent calls |
| Task returns result | Wait for subagent completion |
| Task completes automatically | Subagent cleanup handled by TRAE-CN |

### Named agent dispatch

Claude Code skills reference named agent types like `superpowers:code-reviewer`. When a skill says to dispatch a named agent type:

1. Find the agent's prompt file (e.g., `agents/code-reviewer.md` or the skill's local prompt `code-quality-reviewer-prompt.md`)
2. Read the prompt content
3. Fill any template placeholders (`{BASE_SHA}`, `{WHAT_WAS_IMPLEMENTED}`, etc.)
4. Dispatch a subagent with the filled content as the instruction

| Skill instruction | TRAE-CN equivalent |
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

## Additional TRAE-CN tools

| Tool | Purpose |
|------|---------|
| `LS` | List files and directories |
| `TodoWrite` | Create and manage structured task lists |
| `AskUserQuestion` | Ask questions during execution with multiple choice support |

## Skill discovery

TRAE-CN has native skill discovery — it scans `~/.trae-cn/skills/` at startup, parses SKILL.md frontmatter, and (loads skills on demand. The `using-superpowers` skill is discovered automatically and enforces skill usage discipline.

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