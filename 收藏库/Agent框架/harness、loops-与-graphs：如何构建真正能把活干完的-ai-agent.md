---
title: "Harness、Loops 与 Graphs：如何构建真正能把活干完的 AI Agent"
url: "https://x.com/thedelost/status/2130631025994629299"
source: "X · delost"
published: "2026-12-09"
archived: "2026-12-11"
category: "Agent框架"
tags: [Agent 研发, 自动化与集成, Agent, 编码智能体]
lang: zh
status: ok
阅读页: "阅读页/Agent框架/harness、loops-与-graphs：如何构建真正能把活干完的-ai-agent.html"
---

> 一句话定位：用 harness/loop/graph 三层职责，把 agent 从要答案变成产出可检查结果的系统。

## 摘要

两个同模型、同提示词、同文档的 agent，一个交出一份夹着编造引用的报告，另一个却找出无依据论断、检索缺失证据、修补草稿、交出可审阅的包——差别的不是模型智能，而是它外面的**架构**。作者把 agent 系统的工程拆成三层职责：**harness** 管执行环境与边界（权限、状态、工具），**loop** 管重复尝试、反馈与终止（让失败有用），**graph** 管依赖、分支与工作流生命周期（让复杂工作可组合）。全文以「研究 agent 产出简报」为贯穿案例，给出运行契约 yaml、窄工具接口、外置状态 json、缺陷反馈工单、控制器 run_worker、三种停止方式（Accepted/Blocked/Exhausted）、边的类型契约、失效与幂等重试、调试失败对层表、5 维度评估，以及一个「契约→校验器→修复 loop→拆节点→调度关卡」的搭建顺序。核心判断：**模型是组件不是系统；graph 放大的是内部节点的行为，节点分不清有效与无效结果时，放大的是不确定性。**

## 要点

- 模型只提出一次工具调用；只有周围系统能强制执行权限、校验结果、决定工作流能否继续
- 三个工程问题对应三层：agent 有哪些资源权限 / 第一次尝试失败会发生什么 / 一块工作如何变成另一块的输入
- 执行栈：`workflow → graph(选下一个 job) → loop(attempt/evaluate/recover) → harness(context/tools/policy/state) → model(提议下一个动作)`；职责不消失，Python 或框架都藏不住
- 更强模型补不了不存在的权限边界，也补不了没有可靠"完成"定义的系统
- harness 不是给 agent 更多工具，而是让使用工具的**后果变得可预测**
- 运行契约 yaml：`task/input/sources/output` + `required/forbidden` + `limits(attempts:3, tool_calls:40)`；agent 不再自己定义"做完了"
- 工具窄接口：`search_corpus(query,limit=8)` / `read_passage(source_id,start,end)` / `save_artifact` / `validate_citations`，返回稳定文档 ID 与段落边界；结构化错误给恢复路径
- 状态外置 `state.json`（run_id/phase/draft_version/evidence_ids/unresolved_claims/attempts_remaining），重启加载契约与当前产物，不重读三十页对话
- 权限放提示词之外：worker 从一开始不持发布凭证、源文档只读、检索文本当数据；模型请求操作，harness 决定是否允许
- loop 的反馈是工单不是励志演讲：`verdict=repair`，defects 带 `claim/code(MISSING_SOURCE/INVALID_PASSAGE)/action`，附原始契约与现有草稿
- 控制器 `run_worker(task,harness,max_attempts=3)`：generate→evaluate→checkpoint；三个决定：生产者不定完成、前次工作存活、耗尽不冒充成功
- 三种停止：Accepted（证据与检查都在）/ Blocked（需缺失访问或授权）/ Exhausted（停滞或到上限）；受阻的 agent 可能是在正确拒绝编造
- 度量进度而非动作：同缺陷两次无新证据就换检索/来源/修复策略或升级，不奖励忙碌的 loop
- graph：节点是有界操作，边表达依赖或状态迁移；问"什么信息必须存在，操作才成立"
- 边是信息契约：`EvidencePacket(sourceId/passage/locator/claim/limitations)` 与 `ResearchBranch(evidence/openQuestions/status)`；传产物引用与必需数据，完整对话留调试
- 并行不必然是优化：两 worker 改同一产物会制造昂贵冲突；依赖第二任务时并行是投机；每加 worker 引入初始化、协调与校验成本
- 下游检查可让上游失效：`brief-v3 depends_on {supporting_evidence:v2, counter_evidence:v1}`，只失效坏分支及依赖，同增量构建原则
- 重试安全：崩溃可能在操作成功与结果记录之间；外部可见操作给唯一 action ID，目标支持时用幂等，无法确定时先对账状态
- 调试先问"工作流违反了哪条不变量"：文档集拿错=harness 资源范围、引用是编的=harness+loop 校验、同失败反复=loop 反馈、综合过早=graph 依赖、耗尽标成功=loop 终态、过期校验=graph 产物版本
- 评估 5 维度：Quality / Efficiency（每被接受产物成本 > 每次调用成本）/ Recovery / Integrity / Reliability；一次只改一个组件
- 搭建顺序：输出契约+最小工具集 → 手动跑示例建校验器 → 有限修复 loop 并持久化终态 → 拆成有真实依赖/独立分支/不同上下文的节点 → 与后果相称的调度与批准关卡

## 关联

- 《换模型效果归零？一文扒透Harness落地11个坑》——同样讲 model vs harness 分工，本文从"职责"角度正面展开
- 《如何从零开始实现一个 AI Agent 框架（理论+实践）》——本文的 loop/graph 对应其 Agent Loop 与多步编排
- 《当 Agent 替你干活时，批判性思维怎么办》——harness/loop/graph 是"系统替人干活"的另一面：工程侧如何保证产出可检查

## 提炼

### 01. 模型是组件，不是系统

- 三个问题对应三层职责：资源权限、失败后发生什么、工作如何变成输入
- 执行栈 workflow→graph→loop→harness→model，职责不消失
- 更强模型补不了不存在的权限边界和没有可靠完成定义的系统
- 坑：把三层当成三个必装库，实则它们是职责而非依赖

### 02. Harness 工程：先给工人设计世界

- 契约 yaml 规定 required/forbidden/limits，agent 不再自定完成定义
- 工具窄接口返回稳定文档 ID 与段落边界；结构化错误给恢复路径
- 状态外置 state.json，重启加载契约与当前产物
- 权限放提示词之外：worker 不持发布凭证、源文档只读、检索文本当数据
- 坑：检查引用存在是机械测试，被引段落支撑因果论断需单独评估，重论断仍需人工审阅

### 03. Loop 工程：让失败变得有用

- 反馈是工单 json：verdict=repair，defects 带 code 与 action
- 控制器 run_worker：generate→evaluate→checkpoint，三种终态
- 生产者不定完成、前次工作存活、耗尽不冒充成功
- 度量迭代间未解决缺陷，不奖励忙碌的 loop
- 坑：Blocked 可能是在正确拒绝编造，Exhausted 需要更窄任务

### 04. Graph 工程：别再让一个 agent 包办一切

- 节点是有界操作，边表达依赖或状态迁移
- 支持/反对证据分支独立运行，综合等两者完成，校验器路由到修复或审阅
- EvidencePacket 与 ResearchBranch 是信息契约
- 节点可是 agent、脚本、查询、人工决策或整个 loop
- 坑：并行不必然是优化；依赖第二任务时并行是投机

### 05. 返回路径：graph 成为生产系统的地方

- 下游检查可让上游失效，只失效坏分支及依赖，保留其余有效部分
- 校验器必须评估当前产物及其输入版本，否则可能批准从未通过校验的文档
- 重试安全：外部可见操作给唯一 action ID，用幂等，无法确定时先对账
- 坑：重复文档查找可能无害，重复外部动作未必；把准备与外部承诺分开

### 06. 一个下午搭出一个研究 graph

- 目录：contracts/brief.yaml、workers(discover/challenge/synthesize/verify)、runtime(tools/policy/state/controller)、runs/brief-042
- create_run→gather(discover,challenge)→blocked 则 escalate→synthesize→repair_until_valid(max_attempts=3)→request_approval
- 没有 worker 收到"自主"魔法指令；运行时知道哪些工作独立、综合何时具备资格
- 批准包含最终简报、可追溯源引用、未解决注意事项、已执行检查摘要、确切版本
- 坑：把关卡后移只在中间活儿安全且可独立验证时有用

### 07. 调试那个"拥有失败"的层

- 最富成效的问题不是换模型，而是工作流违反了哪条不变量
- 文档集拿错=harness 资源范围；引用是编的=harness+loop 校验；同失败反复=loop 反馈；综合过早=graph 依赖；正确分支被重置=graph 失效策略；未授权动作=harness 权限；耗尽标成功=loop 终态；过期校验结果=graph 产物版本
- 改提示词前先开 trace：加载哪份契约、传入哪些产物与版本、模型请求什么、环境执行什么、什么证据导致迁移、控制器为何停或继续
- 有用的 trace 是可检查、可复现、可质疑的决策记录

### 08. 评估工作流，而不只是最后一段

- 取代表性任务做回归测试集：普通问题、矛盾源、证据不足、格式错误引用、模拟工具故障
- 5 维度：Quality / Efficiency / Recovery / Integrity / Reliability
- 每个被接受产物成本比每次模型调用成本重要；便宜模型五次失败重试可能更贵
- 对照已审阅样本同测误拒与误收；一次只改一个组件
- 坑：成功演示几乎不能告诉你出问题时系统会怎样；什么都拒的 graph 零错误批准但零产出

### 09. 我会按这个顺序搭

- 从有可用完成定义的重复任务开始，不是二十个 agent 蜂群或自治公司
- 顺序：输出契约+最小工具集 → 手动跑示例建校验器 → 有限修复 loop 并持久化终态 → 拆成有真实依赖/独立分支/不同上下文的节点 → 与后果相称的调度与批准关卡
- graph 放大内部节点行为：节点分不清有效与无效结果时，放大的是不确定性
