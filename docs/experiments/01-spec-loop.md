# 实验 01 · Spec Loop 单机文档驱动闭环

**归档日期：2026-12-05。状态：实验阶段已收尾，保留历史实现、验证记录和未完成的候选方案，不作为后续新产品的开发主线。**

## 实验目标与结论

在 `sunpcm/spec-loop` 中使用计数器验证文档驱动的自动编码和受控交付：飞书表达需求、GitHub 上的规格定义产品行为、Pi 执行编码、本机控制器负责协调和检查，由人确认文档与代码合并。

这套实验采用**单机集中式控制器**：单仓库、单操作者、单绑定飞书会话、全局一个 Pi 作业。它验证了需求、实现、验收和发布能够通过固定版本与证据串起来，不能据此推定具备通用跨组、多仓、并行研发交付能力。

## 历史成果与证据边界

| 范围 | 归档结论与依据 |
| --- | --- |
| 基础闭环 A/C | [第一轮验收记录](../development/demo-runbook.md#9-验收记录)记载阶段 1～4 已真实通过；PR #1、#3、#4 人工合并，历史验收基线为 `406d27b`。 |
| 飞书结构化需求 | [PR #6](https://github.com/sunpcm/spec-loop/pull/6) 已合并；真实飞书需求产生的[文档 PR #7](https://github.com/sunpcm/spec-loop/pull/7)及对应[代码 PR #8](https://github.com/sunpcm/spec-loop/pull/8)已合并，后者记录类型检查、测试和构建通过。 |
| 受控飞书合并 | [PR #9](https://github.com/sunpcm/spec-loop/pull/9) 已合并；其历史验证不包含真实飞书确认后的合并调用。须区分源码已合入、控制器加载及真实启用验收。 |
| 只读流程面板 | [PR #10](https://github.com/sunpcm/spec-loop/pull/10) 已合并，PR 记录固定检查及独立浏览器验收。面板的真实状态与合成演示有明确区别；本地业务测试流程演示的 SIT、UAT、prod 节点均不是实际的企业环境交付证据。 |
| 按版本排期及通用派工候选 | [PR #16](https://github.com/sunpcm/spec-loop/pull/16) 与 [PR #20](https://github.com/sunpcm/spec-loop/pull/20) 在归档时仍是未合并的草稿 PR；[PR #17](https://github.com/sunpcm/spec-loop/pull/17) 确认了面板需求，但规格位于 `docs/specs/pending/panel.md`，不在原控制器的直接扫描范围内。不能把文档确认或草稿实现当作生产能力。 |
| 后置范围 | 闭环 B、Triage、错误自愈、普通闲聊、多轮澄清和通用多仓派工没有成为本次实验的已验收能力。 |

归档依据为历史文档、本地源码与 2026-12-05 对相关 GitHub PR 的只读回读。没有为归档重新运行控制器、模型或部署，也没有关闭草稿 PR、清除本地工作或修改 GitHub 仓库的归档属性。各历史文档注明的基线与当时状态仍保留。

## 文档是第一公民

需求、边界和验收标准先写进文档，经过审查进入 `main` 后，再驱动任务与实现。已生效的 `docs/specs/*.md` 是本实验前端产品行为的唯一权威来源。聊天表达意图，Issue 和 PR 记录执行过程；它们不能自行改变已经生效的产品契约。

| 问题 | 权威来源 |
| --- | --- |
| 产品应该怎样工作？ | GitHub `origin/main` 上已生效的 `docs/specs/*.md` |
| 为什么这样设计？ | 已确认的设计决策及理由；草案明确标注 |
| 代码实际实现了什么？ | 对应提交的源码、测试与验收证据 |
| 当前发布了什么？ | 实际部署版本、健康检查与部署回执；本地和 Vercel 分别核对 |

文档也可能存在错误、歧义或遗漏，需要通过审查和版本变更修正。需求生效、代码实现、实际验收、部署成功是不同事实。实现偏离需求时应记录缺陷，不能为了让检查通过而擅自弱化契约。

## 一次需求如何交付

```mermaid
flowchart TD
    A[飞书提交结构化需求] --> B[生成需求文档 PR]
    B --> C[用户审查并确认合并文档 PR]
    C --> D[main 上的需求生效]
    D --> E[同步 GitHub Issue]
    E --> F[Pi 编码与控制器检查]
    F --> G[生成代码 PR]
    G --> H[用户审查并确认合并代码 PR]
    H --> I[本地构建与健康检查]
    I --> J[切换稳定预览并发送部署回执]
```

历史飞书入口示例，在明确要求复现且完成配置后，由绑定会话发送：

```text
需求：在计数器页面增加“翻倍”按钮，点击后把当前值乘以 2。
```

也支持 `/require 描述`，长度 1～2000 字符，只更新 `docs/specs/counter.md` 内现有的 `REQ-CNT-01`。文档 PR 与代码 PR 分别由用户审查并显式确认合并；可在 GitHub 网页人工执行，或在受控飞书入口完成启用与真实验收后，由绑定会话中的白名单用户预检、二次确认。模型和控制器不得自主合并。

`状态` 查看请求阶段与 PR 链接；`重试需求 <请求ID>` 恢复需求的未完成阶段；`重试 #<Issue编号>` 恢复代码交付。两类重试不能混用。详见[飞书配置](../development/feishu-setup.md)。

## 快速启动

**仅供后续明确要求复现实验时使用。** 下面是历史运行方式，不是本仓当前待执行任务。启动控制器可能恢复已有作业并产生真实 GitHub 记录，必须先核对授权范围、现有 WIP、远端状态及待办。不要为了复现清除现存工作或使用过期状态盲目重跑。

历史运行环境为 **Node 24、macOS**，Agent 隔离依赖 `sandbox-exec`；隔离不可用时拒绝运行 Agent。需要 Git、已认证的 GitHub CLI、可调用的 Pi 模型及对应飞书应用配置。[历史启动与验收指南](../development/demo-runbook.md)包含具体操作。

在确认 checkout 可以安全更新且复现操作获准的前提下，历史启动命令为：

```bash
git status --short --branch
git fetch origin
git switch main
git pull --ff-only origin main
npm ci
cp -n .env.example .env.local
chmod 600 .env.local
# 编辑 .env.local 后再执行：
export SPEC_LOOP_ENV_FILE="$PWD/.env.local"
npm run demo:init
npm run demo
```

不要提交 `.env.local`、原始秘密、运行缓存或 `.review/`。`demo:init` 失败后先排障，不继续启动或把旧预览当作本轮成功。

| 历史地址 | 用途 |
| --- | --- |
| `http://127.0.0.1:4000` | 控制 API，由 `npm run demo` 启动 |
| `http://127.0.0.1:5173` | 稳定预览，依赖初始化及健康发布指针 |
| `http://127.0.0.1:5174` | Vite 开发页，`npm run dev` |
| `http://127.0.0.1:4001` | 独立只读面板，`npm run panel` |
| [计数器云端演示](https://spec-loop.biubiuniu.com/) | 历史 Vercel 静态站入口，需有权限的账号；本次未核验在线情况 |

控制器、Pi Worker 和飞书长连接运行在本机。Vercel 独立发布静态 `dist/`，Ready 不能证明本地控制器运行或同一 SHA 的本地部署完成。电脑关机后，本地编码、预览和飞书响应停止；静态站有自己的部署生命周期。

## 可复用的交付保障

- 规格只有进入已确认主线后才生效；未合并文档不改变现行契约。
- `spec-author` 只输出 `{summary, content}`，控制器只允许更新 `docs/specs/counter.md` 的现有需求块；Planner 只计划，Worker 只请求修改 `src/**`。控制器负责固定检查与 Git/GitHub 操作。
- 每次业务需求的文档与代码合并均由白名单用户确认；不授权 Agent 自主 Merge。
- 子进程使用环境白名单；Pi 不获得 GitHub 凭据，测试与构建不获得 GitHub 或模型凭据。
- 飞书 `messageId` 持久去重，同一目标只允许一个未结束请求或 PR；主线漂移、远端状态不明时停止，恢复须符合原阶段契约。
- 旧需求版本的交付不能证明新版完成。独立验收资产与候选源码分开，发布前核对需求版本与实际产物。
- Issue 因 `Closes #N` 关闭不代表部署完成；只有本轮对应主线版本健康部署后才记录 `status:done` 和部署回执。Vercel 需独立核对。
- 部署失败保留旧预览并只恢复 `deploy-only`；需求入口按已落盘阶段恢复，不重复生成已有文档、commit 或 PR。飞书通知失败不打断 GitHub 主链路。

## 历史资料索引

### 产品规格、运行与验收

| 文档 | 用途 |
| --- | --- |
| [计数器需求](../specs/counter.md) | 本实验的产品行为契约；以远端已生效版本为准 |
| [Demo 计划](../development/demo-plan.md) | 第一轮阶段、范围与验收条件 |
| [启动与验收](../development/demo-runbook.md) | 环境、操作、恢复及历史记录 |
| [飞书配置](../development/feishu-setup.md) | 应用权限、绑定、命令与重试 |
| [飞书需求入口](../development/feishu-intake-plan.md) | 入口契约、阶段恢复与证据要求 |
| [飞书确认合并](../development/feishu-merge-plan.md) | 历史增量的预检、确认与失败恢复 |
| [Vercel 静态前端](../development/vercel-setup.md) | 云端发布与本机链路的边界 |
| [本机只读流程面板](../development/local-panel.md) | 真实状态、测试证据和合成演示 |
| [测试设计](../development/testing.md) | 固定检查及可信验收契约 |

### 历史设计与未完成候选

| 文档 | 用途 |
| --- | --- |
| [需求与验收](../development/requirements.md) | 原编排器目标设计，包括后置闭环 |
| [架构与运行契约](../development/architecture.md) | 角色、版本、恢复及目标架构 |
| [实施计划](../development/implementation-plan.md) | 历史开发计划，不作为新项目排期 |
| [GitHub Issue 排期与派工设计（历史草稿分支）](https://github.com/sunpcm/spec-loop/blob/19992d349eee9e8256692f292203ec45fe6aa8a6/docs/development/github-issue-dispatch-design.md) | 按版开工、冻结计划与回收许可的候选方案；未合入主线 |
| 计数器交付看板讨论稿（本地保留于 `docs/development/counter-github-mvp.md`，未随本次归档提交） | [Paperclip](https://docs.paperclip.ing/guides/day-to-day/issues/) 启发的看板草图与离线规格交接，不是实验 02 的远端交付记录 |
| [面板待排期设计](https://github.com/sunpcm/spec-loop/blob/4b9c03c1c91fd5019442513441b6c42abcd8c698/docs/development/panel-wait-plan.md) | PR #17 对应的设计；框架接入与真实派工另行验证 |

`docs/development/` 保留原历史路径及原文日期，不参与产品需求扫描。研究性资料统一从[研究索引](../research/README.md)阅读。归档后，历史未完成事项不自动成为开发任务。
