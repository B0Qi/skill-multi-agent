# Multi-Agent Orchestrator for Claude Code

## Purpose

Coordinate multiple AI agents (Claude Code, Codex, Gemini) for parallel or collaborative code tasks. This skill acts as an orchestrator layer on top of the `/codex` and `/gemini` adapter skills, enabling 3-way parallel execution with graceful degradation.

## Architecture

```
┌─────────────────────────────────────┐
│  multi-agent skill (orchestrator)   │
│  - CLI detection & routing          │
│  - Task splitting & ownership       │
│  - 3-way worktree bootstrap         │
│  - Integration gate & merge         │
│  - Graceful degradation             │
├─────────────┬───────────────────────┤
│ codex skill │  gemini skill         │
│ (/codex)    │  (/gemini)            │
└─────────────┴───────────────────────┘
```

## Prerequisites

- At least one external CLI agent installed:
  - `codex` CLI (OpenAI Codex) — `codex --version`
  - `gemini` CLI (Google Gemini) — `gemini --version`
- Both are optional — the skill degrades gracefully when one or both are missing.

## Installation

If using the `my-skills` installer:

```bash
# Copy into my-skills directory structure
cp -r skill-multi-agent my-skills/skills/multi-agent/claude-code/
cd my-skills && ./install.sh multi-agent
```

Or install directly:

```bash
mkdir -p ~/.claude/skills
cp -r skill-multi-agent/ ~/.claude/skills/multi-agent
```

## Usage

Invoke with `/multi-agent` in Claude Code.

### Example

**User prompt:**
```
/multi-agent Update CHANGELOG, README, and add a CONTRIBUTING.md for this repo
```

**Claude Code will:**
1. Detect available agents (Codex, Gemini).
2. Split the task into subtasks with file ownership.
3. Bootstrap worktrees for each agent.
4. Dispatch Task Packages to each agent in parallel.
5. Monitor completion and handle any failures.
6. Run 3-way overlap check and merge into integration branch.
7. Present the integrated result for review.

### Agent Routing

| Codex | Gemini | Behavior |
| --- | --- | --- |
| Yes | Yes | Full 3-way parallel (Claude Code + Codex + Gemini) |
| Yes | No | 2-way parallel (Claude Code + Codex) |
| No | Yes | 2-way parallel (Claude Code + Gemini) |
| No | No | Claude Code works solo |

### Task Assignment

Each subtask gets a preferred agent based on task type:

- **Codex**: large code changes, multi-file refactoring, test writing
- **Gemini**: design review, analysis, constraint reasoning, second opinions
- **Dual**: high-uncertainty architecture decisions (both agents provide independent recommendations)

### Parallel Worktree Mode

```
main ─┬─ cc/<task>  (Claude Code)
      ├─ cx/<task>  (Codex)
      └─ gm/<task>  (Gemini)
           ↓ 3-way overlap check
      int/<task> → main
```

### Graceful Degradation

If an agent is unavailable (not installed, auth expired, crashes mid-task), the orchestrator:
1. Reassigns the subtask to the fallback agent.
2. If no fallback is available, Claude Code handles it directly.
3. Logs the degradation event in `.coord/events.jsonl`.

## Coordination Files

All state lives in `.coord/` (gitignored):

| File | Purpose |
| --- | --- |
| `agents.yaml` | Detected agent availability |
| `plan.yaml` | Task split and assignments |
| `claims.yaml` | File ownership claims |
| `sessions.jsonl` | Session registry (all agents) |
| `events.jsonl` | Event log |

## Related Skills

- `/codex` — Codex CLI adapter (execution details, sandbox modes)
- `/gemini` — Gemini CLI adapter (approval modes, session management)

### Detailed Instructions

See `SKILL.md` for complete operational instructions and workflow guidance.
