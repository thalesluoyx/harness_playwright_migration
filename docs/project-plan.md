# Migration Harness 项目实施计划（双人 AI 辅助并行版）

本计划面向 **Legacy Test Suite**（Java Selenium，**37 个 Feature / 75 个 Scenario**），针对 **2 名 AI 辅助开发人员** 拆分为两个心智独立、可全程并行推进的职责面，通过先签契约（Contract-First）在 Phase 0 即跑通真实业务基线，并在第 1 个 Playwright Feature 迁完后立刻实弹对比，全流程划分为 **Phase 0 – Phase 3** 四个阶段推进。

---

## 1. 双人分工与职责边界（零心智割裂）

把“Camunda 外环框架 + 执行验证平台 + 监控壳子”与“AI 核心闭环 + Target Test Suite 工程标准 + 静态规则”彻底解耦，确保 AI 提示词、Playwright 分层规范与白盒 AST 检查由同一人把控，避免做成四不像。

| 角色 | 核心定位 | 负责模块 | 关键价值 |
| :--- | :--- | :--- | :--- |
| **Dev A** | **外环流程底座 & 执行对比平台** | 1. Camunda 8 本地底座（Docker Zeebe + Operate）与外环 BPMN 状态机骨架（不写 AI 实现）<br>2. **Camunda 驱动的本地 Selenium 测试平台 & 黄金基线采集**（输出 `baseline.json`）<br>3. **黑盒（Gate 2）连跑防抖与基线对账执行器**<br>4. 轻量 Migration Dashboard（总进度、切片状态、错误点）与服务器端 Camunda 集群适配 | Phase 0 即用真实基线采集把 Camunda 跑活；第 1 个 Playwright Feature 出来即可立刻实弹对比 |
| **Dev B** | **AI Harness 大脑 & Target Suite 标准** | 1. **Target Test Suite** 四层脚手架（`playwright-bdd`、VS Code IDE 跳转、Foundation Fixture）<br>2. 统一 `AgentRunner` 适配接口（本期实现 `LocalAgentRunner`，预留远端接口）<br>3. **Planner / Dev Inner-Loop / Verifier** 三角色、DOM/Trace 摘要裁剪与四层硬隔离<br>4. **白盒 A（Gate 1）TS AST / ESLint 确定性门禁**、Pathfinder 调优与末期收敛 | Prompt、Playwright 四层规范与 AST 规则同源同构，保证迁移代码质量与一致心智 |

---

## 2. 启动前接口契约（Contract-First）

开工前两人先锁定以下 **3 份轻量契约**，之后全程独立开发与 Mock 测试，互不阻塞：

1. **Camunda 8 Job Type 与流程变量契约**：
   - `baseline.selenium.capture`（Dev A）
   - `agent.planner.plan`（Dev B）
   - `agent.dev.migrate`（Dev B）
   - `gate.whitebox.static`（Dev B）
   - `gate.blackbox.compare`（Dev A）
   - `agent.verifier.audit`（Dev B）
   - 约定统一 JSON 入参（`sliceId`, `featurePath`, `baselinePath`, `attempt`, `defectList`）与回写出参（`passed`, `summary`, `defects[]`, `artifactPaths`）。
2. **`baseline.json` 黄金基线格式**：
   - 按 `featureId / scenarioId` 记录旧 Selenium 执行状态、关键终态 URL、业务数据校验快照与截图/日志路径。
3. **Dashboard 状态与错误点事件格式**：
   - 统一事件结构（`sliceId`, `stage`, `round`, `status`, `errorCategory`, `message`, `traceUrl`, `timestamp`），供所有 Workers 推送或落库。

---

## 3. 分阶段双轨并行路线图

```mermaid
flowchart LR
    P0["Phase 0\n契约对齐 + 双轨地基并行\nCamunda 驱动基线采集"] --> P1["Phase 1\n首切片实弹对比\n3-5 Pathfinder 串行调优"]
    P1 --> P2["Phase 2\n波次并发迁移\n剩余 32-34 切片"]
    P2 --> P3["Phase 3\n末期收敛 + 全量 75 Case 回归\n文档沉淀与可复用资产移交"]
```

### Phase 0：契约对齐 + 双轨地基并行

- **Dev A（流程与基线侧）**：
  - 搭建本地 Docker Compose Camunda 8（Zeebe + Operate）；
  - 完成外环 BPMN 建模与各 Job Type 的 Mock Worker 骨架；
  - 搭稳本地 Selenium 运行环境，实现并触发 **Camunda 驱动的基线采集流程**，跑出全部 **37 Features / 75 Cases** 的 `baseline.json`（验证单用例可重复执行无数据污染）。
- **Dev B（AI 与目标工程侧）**：
  - 初始化 **Target Test Suite** 四层脚手架（`playwright-bdd` + `.vscode/settings.json` 点击跳转 + 登录态 `storageState` / 造数 Foundation），手工跑通 1 条 Smoke 用例；
  - 实现 `LocalAgentRunner`（调用本地 OpenCode / Coding Agent CLI）；
  - 实现 **Planner** 扫描旧 Java 工程：分拣 `common utility`（淘汰 / 基座 / 按需），排定 3–5 个 **Pathfinder Slices** 与后续并发波次；
  - 实现 **白盒 A（TS AST / ESLint 门禁）** 脚本（`.feature` diff 锁、禁 `waitForTimeout`、禁绝对 XPath、禁 `test.skip`、Step 禁写 locator、`bddgen` + `tsc`）。
- **Phase 0 退出标准**：
  - 75 个旧 Selenium 基线采集完毕且可复跑；
  - 外环 BPMN 用 Mock Worker 全链路跑通；
  - Target Test Suite IDE 跳转正常，Planner 输出完整 37 切片清单。

### Phase 1：首切片实弹联调 + 3–5 个 Pathfinder 探路

- **Dev A（对比验证与监控侧）**：
  - 实现 **Gate 2 黑盒执行与对比 Worker**（Playwright 2–3 次连跑防抖 + 与 `baseline.json` 自动对账 + Trace 保留）；
  - 交付轻量 **Migration Dashboard**（展示 37 切片总进度、状态、失败点与 Trace 链接）及 Camunda User Task 人工兜底流转；
  - 在第 1 个 Playwright Feature 迁完时立刻执行**首次真实对比验证**。
- **Dev B（AI 闭环接入与探路侧）**：
  - 将 **Dev Inner-Loop Worker**（上限 6–8 轮、DOM/Trace 摘要裁剪）与独立只读 **Verifier Worker（Gate 3）** 按契约接入真实 Camunda 节点；
  - 串行跑通 **3–5 个 Pathfinder Slices**，沉淀 80% 共享 Page Object / UI Component 与 `Shared Component Registry`；
  - 利用早期 Camunda User Task 人工兜底反馈，打磨 Dev/Verifier Prompt 与白盒 A 静态规则，降低假阳性和打回率。
- **Phase 1 退出标准**：
  - 真实 Workers 替换全部 Mock，Dashboard 实时显示进度与错误点；
  - 3–5 个 **Pathfinder Slices** 100% 通过外环三层门禁与基线对账；
  - 共享组件索引与调优后的 Prompt 稳定收敛。

### Phase 2：波次并发迁移剩余 32–34 个切片

- **Dev A（并发保障与观测侧）**：
  - 保障测试环境与 Camunda 并发调度稳定（建议单波次 3–5 并发）；
  - 结合 Operate 与 Dashboard 跟踪 **一次通过率（First-Pass Yield）**、打回原因分布与人工兜底率下降趋势，协助排查环境或基线比对侧的假失败。
- **Dev B（波次吞吐与共性收敛侧）**：
  - 推动剩余 **32–34 个 Feature** 按波次并发迁移（并发期间静态门禁锁定 `pages/`、`components/`、`fixtures/` 为只读，防冲突）；
  - 针对共性问题只调整 Prompt / 静态规则 / 共享组件索引，不手工逐条补写用例，验证人工介入随着波次推进趋近于零。
- **Phase 2 退出标准**：
  - 37/37 Features（75/75 Cases）全部通过外环三层 **Verification Gate**；
  - 所有 Camunda User Task 人工兜底项清零。

### Phase 3：末期收敛、全量回归与资产沉淀

- **Dev A（全量回归与部署规范侧）**：
  - 对 **Target Test Suite** 全量 37 Features / 75 Cases 执行连续回归验证并对比基线签核；
  - 整理本地 Docker Camunda 8 部署配置与运维 Runbook，预留后续服务器上云接入口。
- **Dev B（代码收敛与接口沉淀侧）**：
  - 执行末期轻量去重收敛（Consolidation Pass），将并发波次中切片内的局部重复逻辑收进共享层，并复跑白盒 A 与 IDE 跳转校验；
  - 确认 `AgentRunner` 接口契约稳定、与具体本地 CLI 实现解耦（暂不实现 `RemoteAgentRunner`），沉淀可复用的 Prompt 模板与静态规则资产。
- **Phase 3 退出标准**：
  - 全量 75 个用例回归 100% 稳定通过，正式替代 **Legacy Test Suite** 纳入 CI；
  - `AgentRunner` 接口边界清晰、完整资产文档移交完毕，后续可按需扩展云端实现。

---

## 4. 关键风险与缓解措施

| 风险项 | 潜在影响 | 缓解策略 |
| :--- | :--- | :--- |
| **双人接口契约漂移** | Phase 1 联调时 Camunda 变量或基线格式对不上 | Phase 0 启动前将 Job Type 与 JSON Schema 写进公共 TypeScript 类型包，双方共同引用。 |
| **测试数据隐性耦合** | 并发切片互相污染数据导致黑盒对比假失败 | Phase 0 由 Dev A 验证单用例数据重置；Phase 2 并发波次按业务域/账号池隔离。 |
| **Verifier 审计过严或误报** | 合法等效写法被打回，拉高外环重试率 | Phase 1 探路阶段由 Dev B 校准 Verifier Prompt，明确“校验等价即可、不强求写法一致”。 |
| **并发切片改动共享层冲突** | Git 合并冲突或改坏已通过切片 | Phase 2 并发波次期间通过白盒 A 锁定共享目录只读，新增局部辅助留待 Phase 3 统一收敛。 |
| **本地 CLI 与未来远端接口耦合** | 后续扩展云端 Agent 时需要大改 Harness 或 BPMN | `AgentRunner` 接口严格定义输入契约与 JSON Schema 校验，不泄漏本地 CLI 细节。 |
