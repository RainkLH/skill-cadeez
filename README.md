# skill-cadeez

> AI 驱动的代码开发规范技能 —— 一份面向「需求已明确、需把任务管起来」的开发者的流程 + 文档治理方法论。

`cadeez` 把代码开发任务（新功能、Bug 修复、重构、Sprint、跨仓库联调、委派 coding-agent）沉淀成一套标准化流程：从**锁定 PLAN**到**治理工程文档**与**守牢分支安全**。不是工具集，而是一份可直接落地、按复杂度分级的开发规范。

---

## 现状

**个人开发自用，小范围项目使用。** 不是面向大众的通用产品，而是为自己的工作流量身定制的规范——需求来自上游（产品/issue），开发面对的是相对明确的任务，需要的是把多仓库、多模块的中长期任务有序推进，而不是从零探索「要做什么」。

---

## 特点

- **复杂度分级，按需启用流程**：简易 / 标准 / 完整 / 复杂四级。小 bug 走简化路径，不被流程拖累；单仓库中大型项目走完整级；跨仓库联动一律按复杂级。
- **PLAN 即 Single Source of Truth**：progress 是共享状态镜像、session_base 是索引，多份文档冲突时一律以 PLAN 为准。
- **公用/个人分区的工程文档治理体系**：需求/设计放 `DOCS/` 入 git 共享（设计文档固化讨论结论与关键决策，不追代码细节——避免文档与代码双向失真）；开发状态（progress）协作共享时才建（核心价值是"下一步计划"——预告即将改动的公共区与对其他主题的影响，供协作者避冲突、排依赖），个人开发由 PLAN 承载状态；个人计划、story（开发侧重事项需求）、session_base、教训库（lessons）、全局待办（todo）放 `.cadeez/`（gitignore，不入库；单仓库在仓库根，多仓库 session_base 在工作空间根 `sessions/`）。每类文档都有明确读取时机，按被读频率定写作投入。
- **多仓库多模块原生协调**：主战场仓库概念、跨仓库 commit/push 顺序（接口契约先行）、工作空间根 `.cadeez/sessions/` 串联、端到端联调验收。
- **coding-agent 委派规范**：明确任务粒度、产出验收（先看 git diff 改动清单）、决策权分配表、重试上限。
- **硬性分支安全**：禁止 push 到 `main`/`master`/`develop`/`release/*` 等主干，**即使用户口头确认也不行**，必须走 PR/MR。
- **提交挡位快速切换**：full（全自动）/ semi（默认，push 前确认）/ manual（commit 与 push 都确认）三挡控制提交自主权。挡位写进 PLAN 随任务持久、随新会话自动恢复，会话中一句口令即时切换，不依赖口头记忆。
- **明确的停止条件与上下文预算**：8 类必须立即停编码的场景（含"相同操作连败 3 次即停"，防原地打转）；长周期任务按优先级压缩 Context（PLAN 与设计文档始终保留）。

---

## 为什么自己写，而不用 superpowers

类似技能可参考[superpowers](https://github.com/obra/superpowers) （多个个可组合 skill + session-start hook 自动触发），核心理念是 TDD、系统化调试、worktree 隔离、提交前验证。差异点与自己写skill的主要原因：

- **省 token**：superpowers 的 bootstrap 每次会话启动都触发，brainstorming 还有 HARD-GATE 在任何创造性工作前强制设计对话。个人开发高频小任务，这笔固定开销不划算。cadeez 主文档只载每次开发都需要的核心流程与红线，多仓库/委派/模板放 `references/` 附件按需加载（SKILL.md 内硬引用指示何时必读哪个附件），按任务类型触发，只在需要时加载附件。
- **多仓库原生支持**：superpowers 以 git worktree 做单仓库隔离；我的任务常是 `backend-svc` + `frontend-app` + `algo-engine` 跨仓库联动，需要的是 commit 顺序协调、session_base 串联、端到端联调验收，而非单仓隔离。
- **不做无休止的头脑风暴**：superpowers 的 brainstorming 对「这太简单不需要设计」明确视为反模式，连 todo list 都要先过设计审批。但**需求澄清是产品的活，开发面对的是明确需求**——我只需要在不确定时做最小澄清（颠覆性风险优先对齐），不需要每次都走苏格拉底式探询。简易级直接跳过设计文档。
- **开发过程按自己习惯来**：superpowers 强制 TDD、特定提交节奏；cadeez 强调验收标准但不规定怎么写代码，把实现方式留给开发者，只守住 PLAN/分支/停止条件这几条红线。

**一句话**：superpowers 假设「agent 不知道要做什么，得先帮它想清楚」；cadeez 假设「开发者知道要做什么，只需要把多仓库任务有序推进、把文档和分支管住」。场景不同，我只是想按自己的来，赞同的欢迎取用，取用请注意局限性和技能的不足。

---

## 评价

**优势**
- 贴近个人/小团队实战：多仓库、Sprint、Day 级任务、coding-agent 委派都是真痛点，规范可操作性强。
- 文档治理细致：PLAN/progress/session_base/lessons 职责清晰，公用与个人分区明确，按被读频率定投入，长期任务不易失忆。
- 安全意识到位：禁止 push 主干、停止条件明确化、Context 预算原则，都是踩过坑才会写的约束。
- 轻量、零依赖、harness 无关：复制一个 `cadeez/` 目录即可用。

**局限**
- 主文档仍需全量载入核心流程，附件虽按需加载但触发后整段读入，单次任务成本可能仍高于细分多 skill 组合。
- 触发靠 description 触发词，不如 hook + HARD-GATE 强制；落地依赖 agent 自觉遵循。
- 无 TDD 强约束、无 eval 验证机制，正确性靠「流程 + 审查」而非「测试驱动」——把灵活性给了开发者，也相应去掉了 superpowers 那层安全网。
- 偏中文个人语境，未做多 harness 适配与国际化。

**适合谁**：需求已明确、需管理跨仓库/多模块中长周期任务、重视工程文档与分支治理、且希望开发过程保留自己习惯的开发者。

---

## 安装使用

将 `cadeez/` **整个目录**（含 `references/` 下的多仓库、委派、模板附件）放入 skills 加载路径后，或者直接复制内容给agent让其自己安装/生成，技能可在代码开发类任务中自动触发，或通过触发词（`开发` / `开工` / `改 bug` / `Sprint` / `跨仓库` / `存档` / `收工` / `保存进度` / `先到这` / `委派 coding-agent` 等）显式调用。其中**存档协议**（存档/收工/下班/保存进度/先到这/压缩上下文 等词触发——真下班或压缩上下文前落盘都算）与**恢复协议**（开工/继续/接着做/恢复现场）配对使用，保证跨会话续接。

主文档只保留每次开发都需要的核心流程与红线；多仓库约定、委派规范、文档模板放 `references/` 附件，SKILL.md 内有硬引用指示何时必读哪个附件——按需加载，省 token 且不漏规则。

可选增强：若所用 harness 支持会话结束类 hook（如 Stop / SessionEnd），可配置一个 hook 在会话结束时提醒执行存档协议，将触发命中率提升到 100%；技能本体零依赖、不依赖任何 hook。

完整规范详见 [`cadeez/SKILL.md`](cadeez/SKILL.md)。

---

## 从旧结构迁移

已有项目从旧目录结构（PLAN/dev-log 全在 `DOCS/`、session 文档在 `memories/`）迁移到新结构（公用入 `DOCS/`、个人入 `.cadeez/`）：

1. 各仓库 `.gitignore` 添加一行 `.cadeez/`
2. 需求目录改名：`git mv DOCS/requir DOCS/requirements`
3. 个人文档移出 git 跟踪：

   ```bash
   git rm -r --cached DOCS/plans DOCS/dev-log
   git commit -m "chore: 个人计划与日志移出 git 跟踪"
   ```

4. 文件搬迁与改名：
   - `DOCS/plans/<开发者>/<任务>.md` → `.cadeez/plans/<两位序号>-<主题>.md`（去掉开发者层级；文件名带两位序号前缀，按立项顺序编排）
   - `DOCS/dev-log/<开发者>/log-YYYYMMDD.md` 中仍有价值的踩坑 → 合并进 `.cadeez/lessons.md`（按问题域整理成条目；按天的流水日志不再保留，决策类内容转 PLAN 变更记录）
   - `summary-<主题>.md` 取消：状态行 + 步骤清单提取为 `DOCS/progress/<主题>.md`（入 git，团队共享；纯个人项目可不建，状态由 PLAN 承载）；变更记录中的重大决策/踩坑并入 PLAN 变更记录与 lessons
5. 多仓库工作空间根：`memories/` 整体改为 `.cadeez/`（session_base 移入 `sessions/`，common-notes 移到 `.cadeez/` 根，已完成主题的 session_base 移入 `archive/`）
