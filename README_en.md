# prd-to-harness

Turn a PRD into a lean Codex project harness.

`prd-to-harness` is a Codex skill for teams that want AI coding agents to start with better project context instead of a long prompt. Give it a PRD, and it scaffolds the docs an agent needs to understand product intent, current context, architecture boundaries, execution plans, evals, and safety decisions.

It does not generate application code by default. It creates the operating structure around the project so future coding work has clearer rules and less repeated context.

[中文说明](./README.md)

## Install

Ask Codex to install the skill from this repository:

```text
Install this skill:
https://github.com/dadadaovo/prd-to-harness/tree/main/prd-to-harness
```

Restart Codex after installation so the new skill is available.

If you use the Skills CLI, install it with:

```bash
npx skills add dadadaovo/prd-to-harness@prd-to-harness
```

## Quick Start

Create a lean harness from a PRD:

```text
Use $prd-to-harness
Read ./docs/prd.md
Output to ./project-root
```

You can also trigger it with natural language:

```text
/prd to harness
/lean harness
Create a Codex harness from this PRD
```

## What It Generates

Default output:

```text
AGENTS.md
CONTEXT.md
README.md
ARCHITECTURE.md

docs/
  DESIGN.md
  FRONTEND.md
  PLANS.md
  PRODUCT_SENSE.md
  QUALITY_SCORE.md
  RELIABILITY.md
  SECURITY.md
  HUMAN_DECISIONS.md

  design-docs/
  exec-plans/
  generated/
  product-specs/
  references/
  eval/
```

File and folder names are always English. Document content follows the language of the PRD or the user's project.

## Modes

### Lean Harness

Default mode. Use it when you have a PRD and want the minimum useful harness for a product project.

It creates project context, product judgment, design rules, frontend rules, planning structure, eval templates, reliability notes, security notes, and unresolved human decisions.

### Worktree Harness

Triggered when the request mentions branches, worktrees, branch folders, a main repo plus branches, or parallel branch development.

Example:

```text
Use $prd-to-harness worktree
Read ./docs/prd.md
Main repo: ./project-root
Branch folders: detect existing local worktrees, or use the actual folders provided by the user
```

Worktree mode keeps global docs in the main repo and branch-local state in each worktree:

```text
main repo
  AGENTS.md
  CONTEXT.md
  docs/WORKTREE.md
  shared docs

worktree folder
  CONTEXT.md
  <worktree-name>_PLAN.md
```

If branch names are provided but folders do not exist yet, the skill records them in `docs/WORKTREE.md` and does not create folders unless explicitly asked.

It does not assume a default number of branches or default branch names. Branches come only from existing local worktree folders or from the actual branch folders provided by the user.

### Tools Supplement

Triggered only when the request explicitly mentions tools, advanced mode, tool approval, or a tool registry.

It adds:

```text
tools/
  README.md
  TOOL_APPROVAL.md
  TOOL_REGISTRY.md
  VERIFY.md
```

`tools/` documents project-local tool usage and approval rules. It is not a replacement for Codex skills.

## Key Documents

### `AGENTS.md`

The entry rules for Codex: what to read first, workflow expectations, non-negotiable rules, and when to ask the user.

### `CONTEXT.md`

A short current-state dashboard: current focus, last stopping point, recent decisions, current risks, and next step. It is not a historical log.

### `PRODUCT_SENSE.md`

Product judgment for the agent: positioning, target users, core value, stage scope, priority principles, what not to build, and key tradeoffs inferred from the PRD.

### `PLANS.md`

The plan index: current stage, active plans, completed plans, and when to create execution plans. Detailed task plans live under `docs/exec-plans/`.

### `docs/eval/`

Documentation-only eval layer: global test cases, critical user journeys, and evaluator prompts.

### `docs/HUMAN_DECISIONS.md`

High-risk choices that should not be guessed by the agent, such as privacy, payments, moderation, permissions, data retention, and legal or compliance questions.

## Principles

- Default to a lean harness.
- Do not ask an initialization questionnaire.
- Do not generate `tools/` unless explicitly requested.
- Do not generate project-local `.codex/skills/` unless explicitly requested.
- Do not generate executable scripts unless explicitly requested.
- Keep `CONTEXT.md` short.
- Record unresolved high-risk choices in `docs/HUMAN_DECISIONS.md`.
- Patch existing docs carefully instead of overwriting user content.

## Repository Layout

```text
prd-to-harness/
  README.md
  README_en.md
  LICENSE
  prd-to-harness/
    SKILL.md
    references/
      lean-output.md
      worktree-mode.md
      tools-mode.md
      eval-templates.md
      generation-rules.md
```

## License

MIT
