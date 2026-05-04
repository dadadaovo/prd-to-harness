# prd-to-harness

把 PRD 转成一套轻量的 Codex 项目 harness。

`prd-to-harness` 是一个 Codex skill，适合希望 AI coding agent 不再只靠长 prompt 开工的产品项目。你给它一份 PRD，它会生成一套项目协作文档，让后续 Codex 更清楚产品意图、当前上下文、架构边界、执行计划、验收方式和安全决策。

它默认不生成业务代码，而是先生成项目周围的工作结构，让后续开发少重复读背景、少跑偏。

[English README](./README_en.md)

## 安装

在 Codex 里让它从这个仓库安装：

```text
安装这个 skill：
https://github.com/dadadaovo/prd-to-harness/tree/main/prd-to-harness
```

安装后重启 Codex，新的 skill 才会生效。

如果你使用 Skills CLI，也可以运行：

```bash
npx skills add dadadaovo/prd-to-harness@prd-to-harness
```

## 快速开始

从 PRD 生成 lean harness：

```text
使用 $prd-to-harness
读取 ./docs/prd.md
输出到 ./project-root
```

也可以用更自然的说法触发：

```text
/prd to harness
/lean harness
根据这个 PRD 生成 Codex harness
```

## 会生成什么

默认输出：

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

文件夹和文件名统一使用英文。文档正文会跟随 PRD 或项目语言。

## 模式

### Lean Harness

默认模式。适合已经有 PRD，并且想给产品项目生成最小可用 harness 的场景。

它会生成项目上下文、产品判断、设计规则、前端规则、计划结构、eval 模板、可靠性说明、安全说明和人工决策清单。

### Worktree Harness

当请求里提到分支、worktree、分支文件夹、主仓加多个分支，或并行分支开发时触发。

示例：

```text
使用 $prd-to-harness worktree
读取 ./docs/prd.md
主仓：./project-root
分支文件夹：按本地已有 worktree 识别，或写明实际分支文件夹
```

Worktree 模式会把全局文档放在主仓，把分支状态放在各自 worktree：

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

如果用户提供了分支名，但分支文件夹还不存在，skill 只会把它们记录到 `docs/WORKTREE.md`，不会自动创建文件夹，除非用户明确要求创建。

它不会假设默认分支数量，也不会默认生成固定分支名。分支来源只能是本地已经存在的 worktree 文件夹，或用户明确说出的实际分支文件夹。

### Tools Supplement

只有请求里明确提到 tools、advanced mode、tool approval 或 tool registry 时才触发。

它会补充：

```text
tools/
  README.md
  TOOL_APPROVAL.md
  TOOL_REGISTRY.md
  VERIFY.md
```

`tools/` 用来记录项目内工具使用方式和审批规则。它不是 Codex skills 的替代品。

## 核心文档

### `AGENTS.md`

Codex 的入口规则：启动时先读什么、项目工作流、不可破坏的规则，以及什么时候需要问用户。

### `CONTEXT.md`

短的当前状态面板：当前重点、上次停在哪里、最近关键决定、当前风险和下一步。它不是历史日志。

### `PRODUCT_SENSE.md`

产品判断文档：产品定位、目标用户、核心价值、阶段范围、优先级原则、不做什么，以及从 PRD 推出的关键取舍。

### `PLANS.md`

计划索引：当前阶段、活跃计划、已完成计划，以及什么时候创建执行计划。具体任务计划放在 `docs/exec-plans/`。

### `docs/eval/`

文档型 eval 层：全局测试案例、关键用户路径和评估器提示词。

### `docs/HUMAN_DECISIONS.md`

记录不能让 agent 自己猜的高风险问题，例如隐私、支付、审核、权限、数据保留、法律或合规问题。

## 使用原则

- 默认生成 lean harness。
- 不询问初始化问卷。
- 不明确要求时，不生成 `tools/`。
- 不明确要求时，不生成项目内 `.codex/skills/`。
- 不明确要求时，不生成可执行脚本。
- `CONTEXT.md` 保持短。
- 高风险未决问题写入 `docs/HUMAN_DECISIONS.md`。
- 优先谨慎 patch 已有文档，不覆盖用户内容。

## 仓库结构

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

## 许可证

MIT
