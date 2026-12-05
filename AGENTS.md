# 项目协作与运行约束

始终使用中文沟通。

## 项目阶段与资料归属

- 2026-12-05 用户确认：Spec Loop 作为试验项目阶段已收尾。默认在本仓维护历史资料、研究与必要的归档说明，不从历史 TODO、草稿 PR 或候选方案自动恢复实施、派工、合并、发布或启动服务。
- [实验 01](docs/experiments/01-spec-loop.md) 是本仓飞书、GitHub、Pi 和本机集中控制器试验；[实验 02](docs/experiments/02-agentserve-github.md) 是 AgentServe Delivery 的独立分角色 GitHub 试验，企业系统目标方案另有内部权威。不得混用仓库、需求版本及交付证据。
- [研究索引](docs/research/README.md) 用于后续新项目复用。新项目的名称、仓库、范围、架构和实施授权另行确认，不把旧实验规则、任务或实现自动搬到新项目。
- 以下为实验 01 的既有运行约束，在用户明确要求复现或维护时仍适用。历史范围是飞书结构化需求入口及受控确认合并 PR；闭环 B、普通闲聊和多轮澄清编辑未纳入已验收范围，Triage/错误自愈不在本次实验实施范围内。

## 权威与角色

- 前端产品行为唯一来源为已推送 main 的 `docs/specs/*.md`；Issue/PR 是派生执行记录。
- 飞书需求入口只接受 `需求：描述` 或 `/require 描述`，描述长度为 1～2000 字符；首版只更新 `docs/specs/counter.md` 中现有 `REQ-CNT-01`，不新增、删除或改写其他需求块。
- `spec-author` 接收固定 `origin/main` 的 `docs/specs/counter.md` 与用户文本，只输出 `{summary, content}` JSON。它不能调用工具、shell 或 GitHub，不能直接写仓库；控制器校验路径、大小、既有需求块保留和实际变化后，才允许写唯一白名单文件。
- 主 Agent 负责架构、独立评审、Git 集成与真实链路验收；实施子 Agent 负责其任务说明指定的代码、测试和交付报告。
- 实施节点仅修改指定 worktree 和文件范围；不 commit/push/merge、不操作远端、不读取凭据，不自行扩大范围。
- 运行时 Planner 只输出任务计划，Worker 只输出 `src` 文件变更，`spec-author` 只输出需求文档 JSON；控制器验证路径、需求版本和检查结果后执行 git/gh。任何 Agent 不得自主 Merge。
- 每次飞书业务需求先由用户确认合并 docs-only 文档 PR；只有文档进入 `main` 后才自动触发既有编码流程，代码 PR 再由用户确认合并发布。受控飞书入口只允许绑定会话中的白名单用户通过显式预检/确认触发，首版仅支持受管同仓 `pi/spec-*` 或 `pi/req-*`、base 为 `main` 的 PR。模型或实施 Agent 不得自主选择、发起或代做 Merge。
- 模型路由按用户本次授权：workbuddy/deepseek-v4-pro、workbuddy/deepseek-v4.1-flash、zcode/GLM-5.3、zcode/GLM-5.3-Flash；四者均失败才回退内置 GPT。调用失败不丢弃 WIP，后续有界复检、可用后切回。

## 第一轮最小保障

- 单仓库、单操作者、单一绑定飞书会话、单 Pi 作业；同需求最多一个活动交付；状态更新串行落盘。
- 以飞书 `messageId` 做持久去重；同一 `counter.md` 目标只能存在一个未结束请求或 PR，重复投递不能再次调用 Pi，冲突请求返回现有链接。
- 先落盘阶段再产生外部效果；文档 commit、push、PR、标签和通知失败后，`重试需求 <请求ID>` 只恢复未完成阶段，不能丢失或重复既有产物。
- 创建前检查当前 `main` 仍等于请求 `baseSHA`；漂移、远端读取失败、既有 PR 状态不明时 fail closed，不把未知状态当作不存在。
- 子进程使用环境白名单；测试/构建不获得 GitHub/模型凭据；Pi 不获得 GitHub 凭据。
- 不以 Prompt 或 worktree 单独宣称物理隔离；真实启动验证隔离能力，不可用时明确停止 Agent 执行。
- 需求更新使旧交付过期；固定主线与需求版本，不发布过期代码。
- 模型输出不等于执行成功；固定类型检查、测试、构建及部署健康检查通过后才记录完成。
- `Closes #N` 合并自动关闭 Issue 不代表部署成功；部署失败保留旧预览，重试只恢复失败阶段。
- 原始秘密、`.env`、运行缓存和评审目录不得入 Git。飞书通知失败不得打断 GitHub 主链路。

## 检查与证据

实施交付需明确源码范围、实际执行的命令/退出码、失败及未验证外部依赖。主 Agent 独立执行 `npm run typecheck`、`npm test`、`npm run build` 并核对关键权限/版本/恢复路径。

浏览器验收门禁：Worker 在固定 `typecheck`/`node:test`/`build` 通过后、commit/push/PR 前强制跑 `runBrowserGate`；合并构建在固定检查和构建后对同一产物验收，成功才继续 `healthCheck/switchPreview/markDeployed`。门禁在独立 `sandbox-exec` profile 中运行，只放行该次候选的本机固定端口，禁止公网/其他端口/敏感读/源写。真实 HTTP/listen 集成测试用 `SPEC_LOOP_VERIFY=1` 主验收门控，默认 `npm test` 不尝试 listen。`npm run test:e2e*` 必须经 `orchestrator/browser-gate-cli.ts` 的同一受控沙箱，不接受裸跑 `playwright test` 或任意外站 URL。

测试所有权：`tests/e2e/**` 与 `playwright.config.ts` 由独立测试作者维护，契约 `tests/e2e/contracts/counter.json`（`reqId/specPath/specHash/caseIds`）与 `panel.json`（仅 `caseIds`）是其输出；实施节点不改、不读其私有目录，也不代写或刷新预期哈希。可信验收套件来自已部署控制器受管资产（`WorkerDeps.browserE2eRoot`），与候选 `sourceMainSha` 快照分离，避免把测试基线锁死在旧请求 SHA。

没有数据库或外部业务测试库；测试使用临时 Git 仓库及模拟 gh/Pi/飞书。真实 GitHub/Pi/飞书验收由主 Agent 在本任务授权范围执行，人工 Merge 由用户完成。

能力只有在实现合入已部署的主线并完成对应真实验收后才可记录为可用。Vercel Ready 只代表静态前端云端部署，不代表控制器、Pi 或飞书入口运行在云上。评审提示与报告保存在 `.review/`，不被 Git 跟踪；实施时遵循任务说明的文件所有权，不读取其他节点私有评审探针。
