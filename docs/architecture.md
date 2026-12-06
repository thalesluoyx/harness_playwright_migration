# Migration Harness 系统架构文档

本文档描述 **Migration Harness** 的整体架构、双循环编排边界、三层 **Verification Gate**、**Dev Agent** 与 **Verifier Agent** 的硬隔离机制，以及 **Target Test Suite** 的四层工程结构。核心术语定义见 [GLOSSARY.md](../GLOSSARY.md)。

---

## 1. 宏观三层系统架构 (System Context)

![宏观三层系统架构](./diagrams/01-system-context.svg)

---

## 2. 外环编排状态机 (Camunda 8 Outer Loop)

Camunda 8 严格只编排 **Outer Loop**（宏观里程碑、切片调度、权威验收、失败打回与人工兜底）；Camunda Operate 用于查看底层 Workflow 与 Step 状态，自建轻量 Dashboard 集中呈现总进度与错误点。

![外环编排状态机](./diagrams/02-outer-loop.svg)

---

## 3. 内环微观 ReAct 闭环 (Dev Agent 单会话)

每个 **Migration Slice** 的 **Inner Loop** 在单个 `Dev Inner-Loop Worker` 托管的同会话中自治完成，受最大轮次（6–8 轮）与上下文防腐（Context Rot）护栏约束。

![内环微观 ReAct 闭环](./diagrams/03-inner-loop.svg)

---

## 4. 三层漏斗验收门禁 & Dev / Verifier 硬隔离

权威 **Verification Gate** 位于外环，按 **白盒 A → 黑盒 → 白盒 B** 漏斗依次执行；**Dev Agent** 与 **Verifier Agent** 通过四层物理隔离杜绝自写自审与上下文污染。

![三层漏斗验收门禁与物理隔离](./diagrams/04-verification-isolation.svg)

| 隔离维度 | Dev Agent | Verifier Agent |
| :--- | :--- | :--- |
| **Camunda 节点** | `agent.dev.migrate`（独立 Worker） | `agent.verifier.audit`（独立 Worker） |
| **会话记忆** | 单次内环内连续；跨外环重试重置 | **每次强制全新空会话**，零 Dev 对话历史 |
| **工具权限** | 读写代码、运行 `bddgen` / `tsc` / `playwright` | **只读文件工具**，禁止写文件或修改测试 |
| **模型与 Prompt** | 工程实现与修复 Prompt | 对抗式审计 Prompt（支持配置异构模型 / 低 temperature） |

---

## 5. Target Test Suite 四层结构与 IDE 跳转链路

![Target Test Suite 四层结构与 IDE 跳转链路](./diagrams/05-target-suite-layers.svg)

```text
target-playwright-suite/
├── .vscode/
│   └── settings.json            # 配置 cucumber.features 与 cucumber.glue 路径
├── features/                    # [Layer 1] 不可变 Gherkin 业务契约 (37 个 .feature)
│   └── order/
│       └── checkout.feature
├── steps/                       # [Layer 2] 薄胶水绑定层 (playwright-bdd Given/When/Then)
│   └── order/
│       └── checkout.steps.ts    # AST 强约束: 严禁直接写 page.locator / page.getBy*
├── pages/                       # [Layer 3a] 页面对象层 (替代旧 biz model)
│   └── checkout.page.ts         # 语义定位器 (getByRole / getByLabel / getByTestId) + 业务动作
├── components/                  # [Layer 3b] 跨页面共享 UI 组件 (Pathfinder 沉淀)
│   └── navbar.component.ts
├── fixtures/                    # [Layer 4a] Playwright test.extend 依赖注入
│   └── test.fixture.ts          # 注入登录态 storageState、Page Objects、环境配置
├── support/                     # [Layer 4b] API 造数/清理、基线数据助手 (精简后 Common)
│   └── test-data.helper.ts
└── playwright.config.ts         # 开启 trace: 'retain-on-failure', defineBddConfig
```

---

## 6. 本地 → 云端演进路径（`AgentRunner`）

通过 `AgentRunner` 接口隔离底层 Agent 运行时与 Camunda 部署位置，实现平滑演进：

| 演进阶段 | Camunda 8 部署 | `AgentRunner` 实现 | 触发方式 | 代码改动范围 |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1（本地运行）** | 本地 Docker Compose (Zeebe + Operate) | `LocalAgentRunner` | 子进程调用本地 OpenCode / Coding Agent CLI | 业务规则与 BPMN 零改动 |
| **Phase 2（服务器上云）** | 服务器端 / 云端 Camunda 8 集群 | `RemoteAgentRunner` | 标准 HTTP/REST 对接 Group AI Platform 或云端 OpenCode | 仅切换配置与启用 `RemoteAgentRunner` |
