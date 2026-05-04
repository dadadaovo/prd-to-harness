---
name: prd-to-harness
description: Generate a lean Codex harness from a PRD. Use for /prd to harness, /lean harness, or when the user provides a PRD and asks to create or scaffold a Codex harness. If the user mentions /worktree harness, branch folders, worktrees, main repo plus branches, or parallel branch development, apply worktree mode. If the user explicitly mentions tools, advanced mode, tool approval, or tool registry, add tools docs as supplemental guidance.
---

# PRD to Harness

Use this skill to turn a PRD into a project harness that helps Codex work with clear context, product rules, UI rules, quality expectations, execution plans, and eval templates.

## Direct Modes

- Lean harness: default mode. Generate the standard harness from [lean-output.md](references/lean-output.md).
- Worktree harness: use when the user mentions branches, worktrees, main repo plus branch folders, or `/worktree harness`.
- Tools supplement: use only when the user explicitly asks for tools, advanced mode, tool approval, or a tool registry.

Do not ask an initialization questionnaire. If branch/worktree is not mentioned, assume no branch mode. If tools are not mentioned, do not generate `tools/`.

## Default Output

Default to the lean structure in [lean-output.md](references/lean-output.md). Do not generate `tools/`, project-local `.codex/skills/`, or executable scripts unless the user explicitly asks for advanced mode.

Always use English file and folder names. Write document content in the project user's language.

If the user asks for tools or advanced mode, read [tools-mode.md](references/tools-mode.md). `tools/` documents tool usage and approval rules; it is not a replacement for Codex skills.

## Worktree Mode

Worktree mode is part of this skill, not a separate skill.

If the user mentions main branch folders, worktree folders, branch folders, or parallel branch development, read [worktree-mode.md](references/worktree-mode.md). Generate global worktree rules in the main repo and branch-local plan files named `<worktree-name>_PLAN.md`; do not bury branch plans under deep `docs/exec-plans/active/current.md` paths.

## Workflow

1. Read the PRD and identify:
   - product type
   - target users
   - core modules
   - user roles
   - critical user journeys
   - UI surfaces
   - data, privacy, security, compliance, and destructive-action risks
2. Decide mode from the user request: lean by default, worktree if branches are mentioned, tools only if explicitly requested.
3. Inspect the target folder before writing.
4. If files already exist, preserve user content and patch only what is needed.
5. Generate the selected harness files.
6. Put unresolved high-risk decisions in `docs/HUMAN_DECISIONS.md`; do not silently decide them.
7. Put context garbage-collection rules at the top of `CONTEXT.md`.
8. Put test and evaluator templates under `docs/eval/`.
9. Keep entry documents short. `AGENTS.md`, `CONTEXT.md`, and plan indexes are maps, not archives.
10. If worktree mode applies, generate or update the main repo's worktree guide and each worktree folder's short `CONTEXT.md` / `<worktree-name>_PLAN.md`.
11. Write the active mode into `CONTEXT.md` only when it affects future work, such as worktree mode or tools supplement.
12. Summarize created or updated files and mention any unresolved human decisions.

## Writing Rules

- Write in the project user's language unless the PRD clearly uses another language.
- Prefer concrete product terms from the PRD over generic placeholders.
- Keep each file useful on first read; avoid decorative process text.
- Do not create long historical logs.
- Do not create implementation code unless the user asks.
- Do not create project-local `.codex/skills/` unless the user explicitly asks.
- Do not overwrite existing PRD, source code, or project docs without first reading them.

## When To Ask The User

Ask only when the missing choice is high-risk or cannot be inferred safely, such as:

- public/private visibility model
- account deletion and data retention
- payment, refund, or billing behavior
- moderation policy
- role permissions
- legal, privacy, or compliance constraints
- destructive database or production operations

For low-risk gaps, choose a conservative default and record the assumption in `docs/HUMAN_DECISIONS.md`.
