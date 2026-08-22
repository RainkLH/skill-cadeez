# coding-agent 委派规范（cadeez 附件）

> 适用：决定把编码任务委派给 coding-agent 时**必读本文件**（SKILL.md §五 摘要触发）。

## 何时用

任务明确、边界清晰的单步编码；大量代码生成或文件操作；审查后可安全委派。

## 何时不用

需与用户讨论决策的步骤；多步协调；改 PLAN 或 lessons；**跨仓库接口契约对齐**（主控亲自做）。

## 任务说明书格式

```markdown
## 任务
[明确的单步任务，不超过 PLAN 一个节点]

## 约束
- 遇阻塞停止，通过 openclaw message send 反馈
- 不要修改 `.cadeez/` 下任何文件（PLAN、lessons 等）
- 不要自行 git commit
- 只动指定仓库/目录（多仓库场景必填）

## 技术上下文
- 项目路径 / 依赖版本 / 关键配置（仅指路径，不抄值；敏感字段用 `<see config>` 占位）/ 编码规范

## 验收标准
[怎么判断做完了、做对了]

## 完成后
- 通过 openclaw message send --channel webchat --target 'main' --message '<简要结果>' 反馈
```

## 任务粒度

一次只派一个 PLAN 节点。跨仓库任务一次只派一个仓库内子任务，跨仓库对齐主控负责。**同一节点委派失败 2 次后改为自修或升级用户讨论**。

## 产出验收

coding-agent 完成 → 我审查（先 git diff 看改动文件清单，再查代码质量、是否越界、验收标准）→ 通过则更新 progress/lessons + commit；不通过则标注问题重新委派或自修。**不通过时先 `git stash` 或 `git checkout` 清理 working tree**，再自修。

## 日志责任

coding-agent 干活 + 反馈问题；我写 progress/lessons + commit。

## 决策权分配

| 决策类型 | 谁决定 |
|---------|--------|
| 技术选型变动 | 用户 |
| PLAN 调整 | 用户（我提议） |
| 代码实现细节 | coding-agent（我审查） |
| bug 修复策略 | 简单自修，复杂反馈 |
| 遇阻塞 | 暂停，我转述给用户 |
| 跨仓库接口契约 | 用户（我提议） |
| 跨仓库 commit 顺序 | 我（按依赖关系排） |
| commit/push 时机 | 按 SKILL.md §三 ③ 挡位：full 我自主，semi/manual 对应动作经用户确认 |
