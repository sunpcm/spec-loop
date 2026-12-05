# Spec Loop

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand-v1/lockup/horizontal-dark.png">
    <img src="docs/assets/brand-v1/lockup/horizontal-light.png" alt="Spec Loop：文档转成产品，让需求走到交付。" width="680" height="180">
  </picture>
</p>

Spec Loop 是一个以需求文档驱动的 AI 开发工作流实验：连接需求、代码、独立验收与部署，让人掌握每一次关键批准。

> **项目状态 · 2026-12-05：实验阶段已收尾。** 本仓保留历史实现、实验验证、研究资料和可复用经验，不再作为后续新产品的开发主线。后续工作以新项目的目标、架构和授权为准。这里的归档指项目阶段与资料整理，不意味着 GitHub 仓库已设为 Archived、运行服务已关闭或所有历史草稿 PR 已完成。

[历史计数器演示](https://spec-loop.biubiuniu.com/)（需有权限的 Vercel 账号；本次未核验在线状态） · [实验归档](#实验归档) · [研究资料](#研究资料) · [快速启动](#快速启动)

## 文档是第一公民

> 文档是开发的起点，也是持续维护的产品契约。
>
> 以文档定义需求，以验证确认交付，让每一次变更都有据可循。

两轮实验都强调已确认的产品规格、版本绑定和独立证据。需求已批准、代码已实现、验收已通过、实际已发布是不同事实；不同实验的仓库、权限、任务与交付记录不能混用。产品行为在各自批准契约中定义，聊天用于表达意图，工单和 PR 记录执行，摘要和索引不得取代原始证据。

## 实验归档

| 实验版本 | 实验内容与验证终点 | 文档入口 |
| --- | --- | --- |
| **01 · Spec Loop** | 本仓单机集中式控制器，飞书 + GitHub + Pi。基础文档到编码、人工合并和本地预览闭环已有真实验收；后续候选与合成面板不作为已发布能力。 | [实验 01：历史成果、架构、操作与资料](docs/experiments/01-spec-loop.md) |
| **02 · AgentServe 分角色 GitHub 交接** | 另仓试验，隔离 Spec 与 Code 角色，通过固定规格、GitHub 工单、候选与自检记录交接。已形成真实规格和代码合并记录；完整独立 Test、企业系统联调及部署不属于已验证范围。 | [实验 02：交接模式、证据边界及对比](docs/experiments/02-agentserve-github.md) |

第二套的钉钉、Jira、GitLab、CI/SIT 企业目标方案与 GitHub 最小试验分开记录，本仓不代替其内部项目。两轮可以使用相似的计数器需求，但不能共用实际 Issue、PR 或验收结论。

## 研究资料

面向后续新项目的资料从[研究索引](docs/research/README.md)进入，按以下主题分类：

| 主题 | 资料 |
| --- | --- |
| 需求输入与规格标准化 | [需求标准化研究](docs/research/requirements-normalization.md)：允许原始 PRD 不规范，把业务意图整理成有来源、可审查、可执行的规格及验收；参考 Spec Kit、OpenSpec、Kiro、BMAD、Gherkin。 |
| Agent 协作与 Harness | [协作与 Harness 研究索引](docs/research/README.md#2-agent-协作与-harness)，包括 Antigravity、Campfire 及 Paperclip 看板研究 |
| 知识库与跨项目记忆 | [知识与记忆设计](docs/development/knowledge-memory-design.md) |
| 产品对比与质量保障 | [ZooWork 对比](docs/development/zoowork-comparison-report.md)、[历史改进清单](docs/development/zoowork-improvement-backlog.md) |

研究是后续架构与技术选型的依据，不是本实验的已实现功能清单。历史改进项不自动成为新项目排期。尚未发布的历史讨论稿在索引中单独标明，不将其视为远端已归档文件。后续可以重新选择运行时、交付平台、角色划分和权威来源。

## 文档导航

- `docs/experiments/`：按实验区分历史目标、架构、结果与未验证边界。
- `docs/research/`：新的通用研究及旧研究资料的分类索引。
- `docs/development/`：保留原路径的历史工程文档、运行手册、讨论稿和候选方案；各自注明原基线及状态。
- `docs/specs/`：实验 01 的历史产品行为契约，不是后续新项目的需求目录；研究和归档文档不参与需求扫描。

## 快速启动

仅供明确需要复现实验 01 时使用。历史复现操作、飞书命令、环境约束及验收入口已归入[实验 01 · 快速启动](docs/experiments/01-spec-loop.md#快速启动)。启动真实控制器、模型和远端交付需重新核对当前状态及授权，不因阅读归档自动执行。
