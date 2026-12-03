# Gemini Task-Only Agent Skill

<p>
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-Pro%20%7C%20Plus-4285F4">
  <img alt="Fast" src="https://img.shields.io/badge/Execution-Fast-16A34A">
  <img alt="Task Scoped" src="https://img.shields.io/badge/Scope-Task%20Only-2563EB">
</p>

A low-overhead Gemini skill for completing exactly the requested task quickly, without extra planning, unrelated changes, or verbose explanation.

Designed for Gemini Pro and Gemini Plus workflows.

## Installation

### Workspace installation

Copy the skill to:

```text
.agents/skills/gemini-task-agent/SKILL.md
```

### Gemini CLI or custom agent

Place the `SKILL.md` content into your Gemini agent's skill, instruction, or system-context directory according to its integration format.

## Behavior

- Identifies the exact requested target
- Uses the smallest relevant context
- Performs direct implementation
- Runs focused validation
- Stops after task completion
- Avoids unrelated edits and speculative work

## Response Format

```text
Changed:  concise summary
Verified: focused command or check
Remaining: None
```

## Scope

This skill does not grant extra permissions. It only changes how the agent prioritizes task execution.
