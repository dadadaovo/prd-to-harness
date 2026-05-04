# Worktree Mode

Use this reference when the user has a main branch folder plus one or more worktree or branch folders.

Trigger examples:

- `$prd-to-harness worktree`
- `按主仓 + 本地已有分支文件夹生成 harness`
- `主仓是 <main-repo>，分支文件夹按本地实际目录识别`
- `主仓是 <main-repo>，分支文件夹是 <branch-folder-a>、<branch-folder-b>`
- `这个项目用 git worktree 并行开发`

## Core Rule

Global rules live in the main repo. Branch state lives in each worktree.

```text
main repo
  AGENTS.md
  CONTEXT.md
  docs/WORKTREE.md
  shared docs

worktree folder
  AGENTS.md
  CONTEXT.md
  <worktree-name>_PLAN.md
```

## Branch Folder States

When branch mode is selected, handle folder state conservatively:

- Branch mode yes + existing branch folders: update the main repo global harness and each branch folder's short `CONTEXT.md` / `<worktree-name>_PLAN.md`.
- Branch mode yes + no branch folders: generate only the main repo global harness and record planned branches in `docs/WORKTREE.md`.
- Branch mode yes + branch names provided but folders missing: record them as planned branches; do not create folders unless the user explicitly asks.
- Branch mode yes + user explicitly asks to create branch folders: create each branch folder with only `CONTEXT.md` and `<worktree-name>_PLAN.md`.
- Branch mode yes + unclear whether folders are git worktrees or plain folders: ask before creating folders.

## Main Repo Output

Create or update:

```text
docs/WORKTREE.md
```

It should explain:

- which folder is the main repo
- which folders are worktrees
- planned branch folders if they do not exist yet
- whether branch folders already exist or still need creation
- global harness source of truth
- which files should stay synchronized
- which files may be branch-specific
- merge and conflict rules
- context cleanup rules

Main repo owns shared rules:

- `AGENTS.md`
- `ARCHITECTURE.md`
- `docs/DESIGN.md`
- `docs/FRONTEND.md`
- `docs/PRODUCT_SENSE.md`
- `docs/SECURITY.md`
- `docs/RELIABILITY.md`
- `docs/eval/`

## Worktree Folder Output

Each worktree should keep:

```text
CONTEXT.md
<worktree-name>_PLAN.md
```

Generic example:

```text
<branch-folder-a>/
  CONTEXT.md
  <branch-folder-a>_PLAN.md

<branch-folder-b>/
  CONTEXT.md
  <branch-folder-b>_PLAN.md
```

Do not assume a default number of branches or default branch names. Use existing local worktree folders, or use the branch folders explicitly provided by the user.

Do not use deep branch-plan paths such as:

```text
docs/exec-plans/active/current.md
```

for worktree-local current plans unless the user explicitly prefers that structure.

## Worktree `CONTEXT.md`

Keep it short. It should include:

- worktree folder
- branch name
- current task
- last stopping point
- branch-specific decisions
- verification state
- next step

Add this rule at the top:

```md
> 本文件只记录当前 worktree 状态，不保存项目全局历史。
> 全局规则看主仓同步过来的 `AGENTS.md` 和 `docs/`。
> 详细任务写入同目录的 `<worktree-name>_PLAN.md`。
> 更新时重写压缩，不追加流水账。
```

## `<worktree-name>_PLAN.md`

Use this shape:

```md
# <worktree-name> PLAN

## 分支

- worktree：
- branch：

## 当前任务

...

## 范围

- 包含：
- 不包含：

## 相关文档

- ...

## 实施步骤

1. ...

## 验收标准

- [ ] ...

## 验证记录

- 通过：
- 失败：
- 未验证：

## 风险和待确认

- ...
```

## Sync Rules

- Shared harness changes should originate from the main repo, then be merged or rebased into worktrees.
- Worktrees may update their own `CONTEXT.md` and `<worktree-name>_PLAN.md`.
- Worktrees should not silently fork global product, security, frontend, eval, or architecture rules.
- If a worktree discovers a global rule gap, record it in the worktree plan and promote it to the main repo docs.
