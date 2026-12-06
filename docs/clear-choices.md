# Clear Choices — 架构与关键选型决策汇总

本文档汇总了在设计阶段通过逐项确认收敛的全部核心决策（Clear Choices），所有核心术语定义见 [GLOSSARY.md](../GLOSSARY.md)，高成本不可逆架构决策见 [docs/adr/](./adr/)。

## 核心决策总览

| 编号 | 决策主题 | 最终选型 | 核心理由与权衡 | 关联 ADR |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | **Target Test Suite 技术栈** | **TypeScript + `@playwright/test` + `playwright-bdd`** | 源工程为 Java Selenium（37 个 Feature / 75 个 Case）。TS 下 Playwright 为一等公民，完整保留原生 Trace Viewer、Fixture 与 Auto-waiting，供 AI 自动修复使用；`playwright-bdd` 保持 100% 标准 Gherkin 语法，Tester 零学习成本。 | [ADR-0001](./adr/0001-target-suite-playwright-bdd.md) |
| **C2** | **Migration Harness 语言与流程引擎** | **Camunda 8 (Zeebe) + TypeScript (Node.js)** | Camunda 8 通过 External Job Worker 实现语言无关解耦，且未来对接的 Group AI Platform 提供标准 HTTP/REST API；TS 让编排引擎、目标测试代码 AST 白盒检查与前端 Dashboard 保持全栈同构。 | [ADR-0002](./adr/0002-harness-camunda8-typescript.md) |
| **C3** | **双循环与 Camunda 职责边界** | **Camunda 8 仅驱动 Outer Loop；Inner Loop 在单 Job Worker 同会话内自治** | 外环是长周期、可断点续跑的粗粒度状态机，契合 BPMN；内环（改代码 → 跑测试 → 看 Trace/DOM → 修复）需连贯工作记忆并发挥 Coding Agent 原生工具链，留在 Worker 内部受最大轮次/Token 预算兜底，不拆进 BPMN。 | [ADR-0003](./adr/0003-camunda-outer-loop-only.md) |
| **C4** | **迁移拆解与 Common Utility 策略** | **极简 Foundation 先行 + 37 个按 Feature 垂直切片；四段式处理 Common Utility** | 现有 `.feature` 文件锁定为不可变业务契约。Common Utility 采用：① Planner 前置分拣（淘汰 Selenium Wait/Driver 封装、抽基座、留按需组件）→ ② 3–5 个 **Pathfinder Slices** 串行探路增量沉淀 → ③ 后续切片波次并发（共享层只读防冲突）→ ④ 末期轻量收敛去重 + 全量回归。 | [ADR-0004](./adr/0004-vertical-slice-and-common-utility-strategy.md) |
| **C5** | **等价性黄金基线前提** | **同环境运行 Legacy Test Suite 采集基线，单用例具备可重复执行数据隔离** | 旧 Java Selenium 可在同一测试环境稳定跑通，因此可自动采集基线快照（状态、关键 URL/业务结果）用于迁移后客观双跑对账，无需退化为纯人工抽检。 | — |
| **C6** | **Verification Gate（三层漏斗验收）** | **外环强制三层门禁：白盒 A → 黑盒连跑基线对账 → 白盒 B** | **白盒 A**（脚本/TS AST 确定性检查）秒级拦截 `waitForTimeout`、绝对 XPath、`test.skip`、篡改 `.feature`；**黑盒**（连续 2–3 次真实浏览器运行 + 基线对账）防偶发假绿；**白盒 B**（独立只读 Verifier 语义审计）防止 Dev 偷工减料或弱化断言。内环仅允许白盒 A 与单跑作为 Dev 左移自检。 | [ADR-0005](./adr/0005-three-tier-verification-gate.md) |
| **C7** | **Agent 角色拆分与硬隔离** | **Planner / Dev / Verifier 三角色 + 四层物理隔离** | 通过 ① Camunda 独立 Worker 节点、② Verifier 全新空会话（只喂旧代码、新 Diff、静态报告、Trace 摘要，绝不传 Dev 对话历史）、③ Runtime 强制只读权限、④ 可选异构模型/低温度配置，彻底杜绝上下文污染与自写自审偏见。 | [ADR-0006](./adr/0006-agent-roles-and-isolation.md) |
| **C8** | **Target Test Suite 分层与 IDE 追踪** | **`features/*.feature` → `steps/*.steps.ts` → `pages/*.page.ts` & `components/` → `fixtures/*.fixture.ts`** | Steps 保持薄胶水层（AST 禁写 raw locator）；Page Objects 封装语义化定位器；Fixtures 注入登录态与测试数据。配合仓库级 `.vscode/settings.json`（`cucumber.glue`）实现 `.feature` → Step → Page Object 全链路点击跳转。 | [ADR-0007](./adr/0007-target-suite-four-layer-architecture.md) |
| **C9** | **本地 → 云端 Agent 适配层** | **抽象统一 `AgentRunner` 接口（Local CLI → Remote HTTP/REST）** | Phase 1 用 `LocalAgentRunner` 调本地 OpenCode/Coding Agent CLI 与 Docker Camunda 8；Phase 2 通过配置切换 `RemoteAgentRunner` 对接 Group AI Platform 或云端 OpenCode 与服务器 Camunda 8 集群，BPMN 与门禁零改动。 | — |
| **C10** | **监控与人工兜底边界** | **Camunda Operate（底层运维）+ 自建轻量 Dashboard（业务总览/错误点）+ User Task（末级兜底）** | Camunda Operate 负责查看底层 Workflow 与 Step 实例状态；自建轻量 Migration Dashboard 集中展示 37 Feature / 75 Case 总体进度、各切片状态与错误点定位。Camunda User Task 人工兜底仅在 Harness 卡死或外环重试耗尽时触发（初期用于调优 Harness，成熟后趋近于零）。 | — |

## 明确不做（Explicit Non-Goals）

- **不做 Java → TypeScript 逐行直译**：禁止将 Selenium 的显式等待、滚动重试、`WebDriver` 管理封装原样翻译到 Playwright。
- **不将内环 ReAct 循环画入 BPMN**：不在 Camunda 中拆出“改代码 → 跑单测 → 看报错”节点，避免状态爆炸与上下文割裂。
- **不允许 Dev Agent 自审放行**：内环自测通过不等于切片完成，权威裁决权严格归属外环 **Verification Gate**。
- **不允许并发切片修改共享层**：并发波次期间共享 Page Object / Component 只读，防止 Git 冲突与破坏已验收用例。
