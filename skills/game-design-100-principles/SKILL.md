---
name: game-design-100-principles
description: |
  查阅《游戏设计的100个原理》的章节、案例和术语，或应用书中方法评审游戏玩法、核心循环、试玩、平衡、新手卡点、关卡节奏、游戏经济、谜题与环境叙事。适用于游戏设计问题和来源学习。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.game-design-100-principles
  cangjie.capability-count: 13
  cangjie.entrypoint-count: 1
---
# 游戏设计的100个原理 — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 通用软件开发、网络安全评测或无游戏设计场景的数值优化。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 先写目标玩家及希望观察的行为。
2. 把规则、实际行为和体验分开记录。
3. 用最小原型或对照验证最关键的假设。
4. 计算先确认口径，解释时引用原理编号。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 把目标体验变成可验证的机制与玩家行为 | references/capabilities/mda.md | references/capabilities/core-loop.md、references/capabilities/game-playtest.md |
| 画出玩家反复动作、状态、反馈和下一轮条件 | references/capabilities/core-loop.md | references/capabilities/mda.md、references/capabilities/feedback-loops.md |
| 检查赢者的奖励如何改变后续胜率 | references/capabilities/feedback-loops.md | references/capabilities/core-loop.md、references/capabilities/game-tuning.md |
| 比较有限双人矩阵中的均衡、共同改善和零和 | references/capabilities/payoff-matrix.md | references/capabilities/feedback-loops.md、references/capabilities/game-economy.md |
| 把模糊设计问题改写为可观察的结果 | references/capabilities/define-problem.md | references/capabilities/game-playtest.md、references/capabilities/mda.md |
| 设计最低成本的玩法原型、首见测试和复测方案 | references/capabilities/game-playtest.md | references/capabilities/mda.md、references/capabilities/onboarding-diagnosis.md |
| 为游戏的单个可调参数安排内部试验档位 | references/capabilities/game-tuning.md | references/capabilities/feedback-loops.md、references/capabilities/onboarding-diagnosis.md |
| 根据新手试玩记录诊断误操作或理解困难 | references/capabilities/onboarding-diagnosis.md | references/capabilities/game-playtest.md、references/capabilities/pacing.md |
| 比较关卡兴趣起伏和学习表现 | references/capabilities/pacing.md | references/capabilities/onboarding-diagnosis.md、references/capabilities/game-playtest.md |
| 核对资源存量、定价和关卡风险回报 | references/capabilities/game-economy.md | references/capabilities/feedback-loops.md、references/capabilities/payoff-matrix.md |
| 枚举线索允许的解并审查可推导性 | references/capabilities/puzzle-fairness.md | references/capabilities/environmental-storytelling.md、references/capabilities/game-playtest.md |
| 把背景事实变成玩家可发现的场景证据 | references/capabilities/environmental-storytelling.md | references/capabilities/puzzle-fairness.md、references/capabilities/onboarding-diagnosis.md |
| 给定一边计算黄金矩形另一边 | references/capabilities/golden-rectangle.md | references/capabilities/onboarding-diagnosis.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 关键规则、数据或单位缺失时，交付可确认的部分并列出所需输入。
- 无玩家记录时交付待测方案，将推断标为待验证。
