# AI Product Skills From a Product Postmortem

> 中文见下方「中文说明」。

This repository contains a draft Codex skill pack distilled from a long-form Chinese product postmortem about building AI products. The source PDF and extracted raw text are intentionally **not included**.

The pack turns recurring AI product lessons into reusable Codex skills for product positioning, workflow design review, user research, agile governance, agent readiness, and structural postmortems.

## What This Pack Captures

The core failure chain abstracted from the source material:

> overloaded intent -> unstable positioning -> design-before-user-proof -> underestimated user cost -> visible shipping mistaken for learning -> organization and competitive pressure rewrite priorities -> postmortems become slogans if uncomfortable evidence is removed

## Which Skill To Use First

```text
Broad AI product task:
  Start with ai-product-lifecycle-router

New product / PRD / MVP / strategic roadmap:
  ai-product-intent-positioning
  -> ai-workflow-design-audit
  -> ai-user-co-creation-research
  -> add ai-agent-platform-readiness if agents or tool use are promised
  -> enter ai-agile-learning-governance after product method is clear

Agent / Agent OS / cross-system execution:
  ai-agent-platform-readiness
  -> ai-workflow-design-audit
  -> ai-agile-learning-governance

User interview / co-creation validation:
  ai-user-co-creation-research
  -> return to ai-product-intent-positioning if target users need correction

Fast iteration / daily build / already-approved executive feedback / sprint planning:
  ai-agile-learning-governance
  -> add ai-agent-platform-readiness when foundation debt is being deferred

If the user only says "roadmap":
  Ask whether it is a strategic product roadmap or delivery sequencing for already-approved work.
  Strategic roadmap uses the full product loop; delivery sequencing can use agile governance.

Postmortem / failure / shrinkage / pivot:
  product-postmortem-constants
  -> use evidence from the other skills as postmortem lenses
```

## Skills

| Skill | Use When | Core Method | Path |
| --- | --- | --- | --- |
| `ai-product-lifecycle-router` | Broad AI product work, PRDs, roadmaps, Agent OS plans, postmortems, or unclear entry points | Route work across the full lifecycle and force cross-cutting checks | `ai-product-lifecycle-router/SKILL.md` |
| `ai-product-intent-positioning` | AI product ideation, PRD clarification, MVP tradeoffs | Separate user/product/organization/business intent; answer for whom, where, what problem, and why us | `ai-product-intent-positioning/SKILL.md` |
| `ai-workflow-design-audit` | AI assistants, cards, feeds, notifications, summaries, proactive service | Reconstruct the original workflow and audit responsibility flow, control rights, and hidden user cost | `ai-workflow-design-audit/SKILL.md` |
| `ai-user-co-creation-research` | User research, co-creation, demand validation, Mom Test style interviews | Ask about past behavior, current cost, commitment, rejection, and unexpected stronger segments | `ai-user-co-creation-research/SKILL.md` |
| `ai-agile-learning-governance` | Fast iteration after direction is settled, daily builds, changelog-driven execution | Split visible changes, learning work, and foundation work; check order, competition, and human cost | `ai-agile-learning-governance/SKILL.md` |
| `ai-agent-platform-readiness` | Agent, Agent OS, tool use, cross-system execution, AI work entry points | Prove one narrow agent job before claiming platform readiness; check context, permissions, audit, state, recovery, evaluation | `ai-agent-platform-readiness/SKILL.md` |
| `product-postmortem-constants` | Product postmortems, failed launches, shrinkage reviews, organizational learning | Build timeline, decision ledger, structural tensions, official-language translation, uncomfortable facts, and operating constants | `product-postmortem-constants/SKILL.md` |

## Success Criteria

- Broad tasks start with the router instead of accidentally triggering a narrow skill.
- Each skill includes minimum inputs, clarification gates, output templates, validation checklists, and examples.
- The postmortem skill preserves vantage point, evidence limits, official-language translation, uncomfortable facts, and human cost.
- Agent readiness does not confuse demos, single jobs, trusted workflows, cross-system action, and platforms.
- User research does not treat praise as validation; it asks for behavior, cost, commitment, and rejection.

## Status

This is a draft, local, non-installed skill package. It has passed local structure checks and review-driven routing checks. Official Codex skill validation and live installed-skill routing tests should be run before treating it as an install-ready package.

Raw source PDF, extracted text, rendered pages, and local review transcripts are not included in this public repository.

---

# 中文说明

本仓库是一组 Codex skill 草案，抽象自一篇关于 AI 产品建设与产品复盘的长文。源 PDF、抽取全文和渲染图片不会放进公开仓库。

这套 skill 试图把 AI 产品里反复出现的问题沉淀成可复用工作流：发心与定位、工作流设计审查、用户共创研究、敏捷治理、Agent 平台就绪度，以及结构化复盘。

## 一句话结论

从材料里抽象出的常见失真链路是：

> 发心过载 -> 定位摇摆 -> 设计先行 -> 用户成本被低估 -> 敏捷变成可见变化 -> 组织与竞品压力改写优先级 -> 复盘若不保留不舒服证据，就只剩漂亮口号。

## 先用哪个 Skill

```text
如果是宽泛 AI 产品任务：
  先用 ai-product-lifecycle-router

如果是立项 / PRD / MVP / 战略产品路线图：
  ai-product-intent-positioning
  -> ai-workflow-design-audit
  -> ai-user-co-creation-research
  -> 如果涉及 Agent，再加 ai-agent-platform-readiness
  -> 最后再进入 ai-agile-learning-governance

如果是 Agent / Agent OS / 跨系统执行：
  ai-agent-platform-readiness
  -> ai-workflow-design-audit
  -> ai-agile-learning-governance

如果是用户访谈 / 共创验证：
  ai-user-co-creation-research
  -> 必要时回到 ai-product-intent-positioning 修正目标用户

如果是高速迭代 / 每日构建 / 已定方向后的老板反馈处理 / 已定方向的 sprint 排期：
  ai-agile-learning-governance
  -> 必要时补 ai-agent-platform-readiness 检查地基债

如果用户只说“roadmap”：
  先问它是战略产品路线图，还是已定方向后的交付排期。
  战略路线图走完整产品链路；交付排期才直接走敏捷治理。

如果是复盘 / 失败 / 收缩 / 转向：
  product-postmortem-constants
  -> 回收其他 skill 的证据作为复盘镜头
```

## Skill 清单

| Skill | 适用场景 | 核心方法 | 文件 |
| --- | --- | --- | --- |
| `ai-product-lifecycle-router` | 宽泛 AI 产品任务、PRD、路线图、Agent OS、复盘，不确定先用哪个 skill | 决定 skill 顺序，并强制检查发心、责任、共创偏差、每日构建、组织秩序、竞品压力和人的消耗 | `ai-product-lifecycle-router/SKILL.md` |
| `ai-product-intent-positioning` | AI 产品立项、PRD 前置澄清、MVP 取舍 | 拆发心层级，回答为谁、在哪用、解决什么、为什么是我们，识别“大基数 / 高频 / 付费”不可能三角 | `ai-product-intent-positioning/SKILL.md` |
| `ai-workflow-design-audit` | AI 助手、卡片、通知、摘要、主动服务上线前审查 | 先还原原工作流，再审查 AI 如何改变责任流、控制权和隐性成本 | `ai-workflow-design-audit/SKILL.md` |
| `ai-user-co-creation-research` | 用户共创、访谈、需求验证、The Mom Test 式调研 | 区分共创用户和真实用户，问过去行为和真实成本，识别意外更强的用户群体 | `ai-user-co-creation-research/SKILL.md` |
| `ai-agile-learning-governance` | 已定方向后的高速迭代、每日构建、老板反馈处理、changelog 驱动项目 | 把工作拆成可见变化、学习工作、地基工作，检查组织秩序、竞品压力和人的消耗 | `ai-agile-learning-governance/SKILL.md` |
| `ai-agent-platform-readiness` | Agent、Agent OS、跨系统执行、AI 工作入口建设前评估 | 先证明一个窄任务可靠，再谈平台；检查 context、权限、审计、状态、恢复、评测和反馈闭环 | `ai-agent-platform-readiness/SKILL.md` |
| `product-postmortem-constants` | 产品复盘、失败复盘、阶段性收缩复盘、组织学习 | 建时间线、决策账本、结构张力；翻译官方话术，保留不舒服证据和人的成本 | `product-postmortem-constants/SKILL.md` |

## 成功标志

- 面对宽泛任务时，未来 agent 知道先用 router，而不是随便挑一个 skill。
- 每个 skill 都有最小输入、澄清门、输出模板、验证清单和例子。
- 复盘 skill 不会只输出漂亮总结，而会保留视角、证据边界、官方话术翻译、不舒服事实和人的成本。
- Agent 相关 skill 不会把 Demo、单任务、可信工作流、跨系统执行和平台混为一谈。
- 用户研究 skill 不会把“挺好”“有意思”当验证，会追问成本、承诺和真实行为。

## 当前状态

这是草案包，尚未安装进全局 Codex skills。当前已通过本地结构检查和路由规则检查；正式安装前，建议继续跑官方 skill validator 和真实安装后的路由测试。
