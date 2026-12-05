# 研究与后续项目设计资料

这里集中索引可从两轮历史实验中复用的研究、参考项目与候选设计。自 2026-12-05 起，Spec Loop 的实验阶段收尾；后续新项目优先从已有经验重新立项，而不是把本仓的历史计划、草稿 PR 或改进清单直接接成下一轮实施。

实验事实及验证边界请分别阅读[实验 01 · Spec Loop](../experiments/01-spec-loop.md)与[实验 02 · AgentServe 分角色 GitHub 交接](../experiments/02-agentserve-github.md)。研究结论、候选架构和已经实现的能力是不同类别。

## 1. 需求规格与交付契约

| 研究 | 可借鉴的方向 | 状态 |
| --- | --- | --- |
| [需求输入与规格标准化](requirements-normalization.md) | 原始 PRD 到可审核规格的转换、变更范围、验收编号、独立测试及质量门禁；参考 Spec Kit、OpenSpec、Kiro、BMAD、Gherkin 和既有研究 | 2026-12-05 研究归档，拟供新项目评估 |

## 2. Agent 协作与 Harness

| 研究 | 可借鉴的方向 | 状态 |
| --- | --- | --- |
| Agent Harness 研究资料与适配评估（本地稿 `docs/development/agent-harness-research.md`） | [Google Antigravity](https://antigravity.google/docs/learn/verification-and-guardrails/)、[DuoDiscover](https://arxiv.org/abs/2610.17184)、职责分离、独立验证及程序化编排；另含 [Campfire](https://github.com/stretchcloud/campfire/) 等参考资料 | 历史研究稿保留在本地，未随本次归档提交；公开来源仍可阅读 |
| 计数器交付看板讨论稿（本地稿 `docs/development/counter-github-mvp.md`） | [Paperclip](https://docs.paperclip.ing/guides/day-to-day/issues/) 启发的任务卡、下一责任方、审批与可追溯交接 | 实验间的本地设计参考，未随本次归档提交，非真实看板交付记录 |

## 3. 知识与记忆

| 研究 | 可借鉴的方向 | 状态 |
| --- | --- | --- |
| [知识库与跨项目记忆评估](../development/knowledge-memory-design.md) | Nowledge Mem 启发的来源保留、权威区分、知识提炼与跨项目复用 | 候选设计；不能推定已有知识库或同步服务 |

## 4. 产品对比与质量保障

| 研究 | 可借鉴的方向 | 状态 |
| --- | --- | --- |
| [ZooWork 对比分析](../development/zoowork-comparison-report.md) | 标准化交付、角色方法复用、执行记录与独立结果评价 | 历史公开资料研究 |
| [ZooWork 改进清单](../development/zoowork-improvement-backlog.md) | 需求覆盖、独立 CI、部署证据及运行可靠性 | 针对当时 Spec Loop 基线的候选清单，非当前待执行排期 |

## 维护规则

- 新的通用研究放在 `docs/research/`，说明研究日期、原始出处、实际验证、适用条件及对新项目的影响。旧资料保留原路径，避免破坏历史引用。
- 实验事实分别归入相应实验入口；不要把共同使用的计数器、相同需求 ID、模拟画面或其他仓库的成功回执混为一套运行状态。
- 研究中的旧项目名称与技术选择保留原文语境。新项目是否采用、使用哪个仓库及何时实施另行确认；研究归档不自动产生研发任务，也不代表第三方能力已经本地验证。
- 本仓为公开资料仓。涉及内部试验、私有 PRD、公司系统和原始交付证据时，仅归纳可复用原则与非敏感验证边界；完整记录保留在所属内部项目，不复制凭据、私有文档或未授权信息。
