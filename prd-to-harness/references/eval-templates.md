# Eval Templates

Use these patterns when creating `docs/eval/`.

## `docs/eval/README.md`

```md
# Eval

Eval 文档用于判断功能是否真的完成，不是日常历史记录。

使用场景：

- 完成一个用户可见功能后
- 合并分支前
- 做 reviewer / evaluator 检查时
- 修复关键 bug 后

默认先看：

- `global-test-cases.md`
- `critical-user-journeys.md`
- `evaluator-template.md`
```

## `docs/eval/global-test-cases.md`

Structure:

```md
# 全局测试案例

## 账号与权限

- [ ] ...

## 核心功能

- [ ] ...

## UI 状态

- [ ] 加载状态清楚。
- [ ] 空状态有下一步。
- [ ] 错误状态可恢复。
- [ ] 禁用状态说明原因。

## 安全与隐私

- [ ] ...

## 回归风险

- [ ] ...
```

## `docs/eval/critical-user-journeys.md`

Structure:

```md
# 关键用户路径

## Journey 1: <name>

目标：

步骤：

1. ...
2. ...

通过标准：

- [ ] ...

失败时记录：

- 实际表现：
- 预期表现：
- 可能相关文件：
```

## `docs/eval/evaluator-template.md`

```md
# Evaluator Template

你是严格评估者。不要因为功能“看起来差不多”就通过。

检查维度：

1. 功能是否完整。
2. 用户路径是否跑通。
3. UI 状态是否完整。
4. 数据是否正确保存或读取。
5. 权限和隐私边界是否被绕过。
6. 错误和边界情况是否处理。
7. 是否有回归风险。

每个问题必须写：

- 标准：
- 实际表现：
- 预期表现：
- 复现步骤：
- 严重程度：
- 可能相关文件：
```

