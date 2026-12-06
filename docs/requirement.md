 
 
 
 我们聊聊这个：要用 Harness 方法做 Selenium → Playwright 迁移，核心肯定不是让 LLM 逐行直译代码（那样迁出来大概率是一堆塞满 waitForTimeout 和脆性 XPath 的“换皮 Selenium”），而是搭一套“任务编排 → AI 转换 → 真实运行验证 → 读报错/DOM 自动修复 → 质量门禁”的自动化闭环。


# 项目背景：
- 已有Selenium 自动测试工程，里面至少分成三层cucumber的BDD描述层，基于biz model的中间层，被调用的common untility层。
- 要求playwright migration也需要有BDD层（tester能更容易的维护），同时BDD层到下面底层代码应该在IDE里面能够自动链接，方便代码追踪。后面的层级根据最佳项目实践设计。
- harness 的实践参考后面提到的双循环模式. 
- harness 过程里面最关键的问题是内循环的拆解，怎么把已有Selenium 的三层代码的migration 拆解成一个个可以单独验证的内循环任务。
- harness 中怎么验收已完成的内循环任务。证明migrate后的UI测试用例和结果是和原来的用例和结果一致的？黑盒测试是一定需要的，白盒测试需要吗？如果需要白盒测试，怎么设计白盒测试？
- harness中需要拆分不同的Agent负责不同部分，拆开dev和验收的agent以免上下文污染。
- 希望引入camunda 作为harness的流程驱动，刚开始的设计先在本地运行，调用本地的Agent。然后再考虑发布到服务器上运行，调用group AI platform 或云端opencode的agent
- 应该建立dashboard来monitor外循环的总体进度和子循环的进度
- 这个harness的migration项目应该用什么语言来实现？



     ## Harness ReAct Loop
     在大型、工业级的 Agent Harness 项目中（例如解决复杂软件工程、长周期数据分析的任务），单纯靠一层 Thought -> Action -> Observation 的低阶 ReAct 循环确实远远不够。如果只用单层循环，Agent 极易在面对几十个步骤的复杂任务时迷失方向、陷入局部死循环，或者发生 Context Rot（上下文腐烂/信息过载）。
     
     为了应对这一挑战，现代大型 Harness 系统（如微软件最近发布的 Microsoft Agent Framework 1.0 的 AgentMode 系统、各类顶尖的软件工程智能体）普遍采用了“双层循环” (Double-Loop ReAct / Dual-Loop Workflow) 架构。它将宏观控制与微观执行解耦，分为 外环 (Outer Loop) 和 内环 (Inner Loop)：
     
     🚀 现代 Agent Harness 的双层 ReAct 循环架构
     ┌────────────────────────────────────────────────────────────────┐
     │  外环 (Outer Loop): 宏观规划与里程碑校验                         │
     │                                                                │
     │  [Plan / Decompose] ──> [Select Milestone] ──> [Evaluate] ──┐  │
     │          ▲                                         │        │  │
     │          └─────────────────────────────────────────┼────────┘  │
     └────────────────────────────────────────────────────┼───────────┘
                                                          ▼
                                  ┌───────────────────────────────┐
                                  │  内环 (Inner Loop): 微观 ReAct │
                                  │                               │
                                  │   [Thought]  ───>  [Action]   │
                                  │       ▲               │       │
                                  │       │               ▼       │
                                  │   [Reflection] <─ [Observation]
                                  └───────────────────────────────┘

# 下一步的目标产物
- 完成clear choice 
- 完成 harness的架构图
- 订立项目计划
