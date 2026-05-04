# Advanced Tools Mode

Use only when the user explicitly asks for tools, advanced mode, tool approval, or a tool registry.

## Purpose

`tools/` is a project-local operating guide for tool usage. It is not a skill folder and does not replace `.codex/skills`.

It should explain:

- which built-in tools or CLI commands are normally used
- which commands require user approval
- which verification commands prove work is done
- where logs, traces, or generated outputs should go

Create:

```text
tools/
  README.md
  TOOL_APPROVAL.md
  TOOL_REGISTRY.md
  VERIFY.md
```

## Script Boundary

Do not create executable scripts by default. If the user explicitly asks for scripts, create a separate `scripts/` folder with deterministic checks only.

## Content Rules

- Keep each tools doc short.
- Do not duplicate Codex skill instructions.
- Do not list every possible command. Record only commands that matter for this project.
- High-risk commands should say when to ask the user first, especially destructive file operations, production database changes, billing, deployment, and account deletion.
