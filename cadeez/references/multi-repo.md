# 多仓库多模块约定（cadeez 附件）

> 适用：SKILL.md §三 ① 仓库边界识别涉及多仓库时**必读本文件**。单仓库任务忽略。

以下仅多仓库场景（复杂级典型形态）生效。

## session_base

见 SKILL.md §4.5。多仓库场景 session_base 放工作空间根 `.cadeez/sessions/`（单仓库放仓库根），按主题起、文件名稳定不变，多主题并行时多份并存。

## 文档分工

| 文档类型 | 单仓库任务 | 跨仓库任务 |
|---------|----------|-----------|
| PLAN | `<仓库>/.cadeez/plans/<两位序号>-<主题>.md`（不入库） | 主战场仓库 `.cadeez/plans/<两位序号>-<主题>.md` |
| story | `<仓库>/.cadeez/stories/<两位序号>-<主题>.md` | 主战场仓库 `.cadeez/stories/<两位序号>-<主题>.md` |
| progress | `<仓库>/DOCS/progress/<主题>.md`（共享时建，入 git） | 主战场仓库 `DOCS/progress/<主题>.md` |
| lessons | `<仓库>/.cadeez/lessons.md` | 各仓库一份，记本仓库的坑 |
| 设计文档 | `<仓库>/DOCS/design/<主题>.md` | 主战场仓库 `DOCS/design/`（联动仓库各放） |
| 需求文档 | `<仓库>/DOCS/requirements/<主题>.md` | 主战场仓库 `DOCS/requirements/` |
| session_base | `<仓库>/.cadeez/sessions/<主题>_session_base.md` | 工作空间根 `.cadeez/sessions/<主题>_session_base.md` |
| todo（全局待办） | `<仓库>/.cadeez/todo.md` | 工作空间根 `.cadeez/todo.md` |
| 跨主题共性踩坑/决策 | common-notes 或 auto-memory | common-notes 或 auto-memory |

## 跨仓库 commit 与 push 顺序

- **接口契约先行**：A 调 B 新接口，先 push B 再 push A
- **独立改动并行**：A、B 独立按各自节奏
- **联调阶段**：A、B 都 build 通过 + 端到端联调通过后再统一报告完成

## 跨仓库委派边界

- 一次委派只派一个仓库内子任务
- 跨仓库接口契约设计主控亲自对齐
- coding-agent 只看被指派仓库代码
- 联调阶段主控亲自跑
- 同时委派多个 coding-agent 时，每个 agent 限定不同子目录，避免 working tree 冲突
