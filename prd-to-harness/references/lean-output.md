# Lean Harness Output

Generate this structure by default.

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
    README.md
  exec-plans/
    active/
      README.md
    completed/
      README.md
    tech-debt-tracker.md
  generated/
    README.md
  product-specs/
    README.md
    prd-summary.md
  references/
    README.md
  eval/
    README.md
    global-test-cases.md
    critical-user-journeys.md
    evaluator-template.md
```

## File Purposes

### `AGENTS.md`

Short entry map for Codex. Include:

- startup order
- important docs
- workflow
- non-negotiable rules
- when to ask the user

Keep it under 120 lines.

### `CONTEXT.md`

Current project dashboard. Put this rule at the top:

```md
> 更新规则：本文件不是历史日志，只保留当前最小状态。每次更新必须重写压缩，不要追加流水账。
> 已完成内容移到 `docs/exec-plans/completed/`。
> 长任务细节移到 `docs/exec-plans/active/`。
> 长期决定移到对应产品、架构、安全或 `docs/HUMAN_DECISIONS.md`。
> 本文件建议控制在 80-120 行以内。
```

Then include:

- current focus
- last stopping point
- current key decisions
- current risks
- next step

### `README.md`

Human-facing project overview. Include:

- product summary
- current scope
- project structure
- local run placeholder if no code exists
- testing placeholder if no tests exist
- completed and pending work

### `ARCHITECTURE.md`

One-page map of files and modules. Include:

- what each root file does
- what each docs area does
- expected future code boundaries

### `docs/DESIGN.md`

Design north star. Include:

- visual style principles
- interaction principles
- states that must exist: loading, empty, error, disabled, success
- common UI quality bar

### `docs/FRONTEND.md`

Frontend engineering rules. Include:

- expected page/screen organization
- component boundaries
- state management expectations
- accessibility rules
- UI must not directly bypass business rules

### `docs/PLANS.md`

Plan index. Include:

- current stage and active scope
- current active plans
- where completed plans go
- when to create a plan
- how to update plan status

### `docs/PRODUCT_SENSE.md`

Product judgment guide. Include:

- target users
- core value
- MVP / P0 / P1 / P2 stage scope when useful
- product principles
- what the product should not become
- important tradeoffs inferred from the PRD

### `docs/QUALITY_SCORE.md`

Quality scorecard. Include:

- product completeness
- UX completeness
- technical confidence
- test/eval coverage
- known weak areas

### `docs/RELIABILITY.md`

Reliability expectations. Include:

- critical flows that must not break
- expected fallback behavior
- observability placeholders
- incident or regression recording expectations

### `docs/SECURITY.md`

Security and privacy boundaries. Include:

- sensitive data
- role and permission assumptions
- destructive operations requiring confirmation
- privacy defaults
- compliance questions for `HUMAN_DECISIONS.md`

### `docs/HUMAN_DECISIONS.md`

List unresolved high-risk decisions. Group by:

- product policy
- privacy and data retention
- role and permission
- billing or payments
- moderation and safety
- launch and operations

### `docs/eval/`

Eval is documentation-only in lean mode. Do not create executable eval tools.

- `README.md`: when to use eval docs
- `global-test-cases.md`: broad product test cases
- `critical-user-journeys.md`: most important end-to-end journeys
- `evaluator-template.md`: skeptical reviewer prompt
