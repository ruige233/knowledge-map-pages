---
title: "拆解DeepSeek Harness：给Agent发一条消息后，到底发生了什么？"
url: "https://mp.weixin.qq.com/s/uccMNc6_I3JRCNsUdRzECA"
source: "微信公众平台 · 腾讯云开发者"
published: "2026-12-09"
archived: "2026-12-17"
category: "教程"
tags: [Agent 研发, Agent 编排, 上下文工程]
lang: zh
status: ok
阅读页: "阅读页/教程/拆解deepseek-harness：给agent发一条消息后，到底发生了什么？.html"
---

# 拆解DeepSeek Harness：给Agent发一条消息后，到底发生了什么？

> 一句话定位：顺着一条用户消息的生命周期，拆解 dsh Agent 的八阶段确定性设计

## 摘要

本文是腾讯云开发者发布的一篇源码级走查长文（约 2.9 万字），以 `deepseek-harness`（dsh）为样本，回答"给 Agent 发一条消息，中间到底发生了什么"。作者把一条消息的生命周期切成八个阶段：准入（`prompt()` 的幂等去重、模态校验、附件事务绑定）、收件箱（`next-turn` / `next-step` 双队列）、回合开始（`preStep()` 领消息、动态解析工具集、组装系统提示词）、压缩（越过水位线后摘要化早期历史）、拼请求（从 surface 视图投影出 `messages` 并深度冻结）、调模型（七类 `StreamChunk` 双路分发）、调工具（并发/独占调度、审批、结果保序落盘）、收尾（写 `turn/end` 记录终止原因）。全文的核心论点是：这些复杂度不是为了炫技，而是把"存储"与"视图"解耦——底层是严格只追加的事件日志，上层是按需折叠的 surface 视图与每步重新解析的 `toolSet` 快照，从而在异步状态机里换来确定性与可恢复性；而所有排布最终都围绕一个工程目标：让模型请求的前缀保持稳定，不击穿缓存。文中还厘清了 dsh 里内置工具、MCP 工具与 skill 三者的关系：内核眼里只有 `ctx.tools.register()` 注册的标准工具，MCP 靠 `dsh-mcp-client` 桥接，skill 则只是注册表里的一个加载工具加一条自动维护的目录消息。

## 要点

- 准入层只做三件事：`requestId` 幂等短路、`inputModalities` 模态前置校验、`using` 作用域包裹的附件事务绑定（`commit()` 成功才生效，抛错自动回滚），校验通过后按 `followup()` / `steer()` 分流进收件箱。
- 收件箱分 `next-turn` 与 `next-step` 两个槽位：普通发送排下一回合（每回合只取一条），运行中插话插当前回合的下一步（每次全部取空）；`wakingAfterAbort` 处理取消竞态，把取消后到达的消息强制降级为 `next-turn`，避免跟着正在销毁的回合一起作废。
- 回合是 `turn/start` 到 `turn/end` 的外层周期，步（step）是"一次模型推理 + 工具执行"的内层循环；`while (await this.turn()) {}` 是主循环的全部形态，`turn()` 返回 `true` 就继续下一回合。
- `preStep()` 按严格的数据依赖顺序完成三项准备：`inbox.claim()` 领消息 → `tools.resolve()` 动态解析本步工具集（作用域黑白名单 + `when` 谓词）→ `systemPrompt.assemble()` 拼提示词；工具 `when` 求值抛错会直接以 `TOOL_ACTIVATION_FAILED` 终止回合，而不是静默忽略。
- 系统提示词按 `SECTION_ORDERS` 固定序组装：`section` 拼进 system message（内容不变就不重写），`context` 作为独立 user 消息追加，避免动态信息击穿前缀缓存。
- 压缩挂在 `agent/pre-step` 钩子上，阈值不是简单的窗口 80%：`threshold = ⌊min(W × 0.8, W − O − B)⌋`，默认 `DEFAULT_THRESHOLD_RATIO 0.8`、`DEFAULT_RETAIN_RATIO 0.16`、`headroomTokens 65,536`；切分必须落在完整 step 边界，不拆 `tool-call` 与 `tool-result`。
- 压缩不改日志：追加一条 `compaction/summary` 审计事件（记 `shadowedRange` 与 `shadowedSeqs`，自身不进 surface），再追加一条带 `surfaceOp: { op: 'replace', startSeq, endSeq }` 的 `user/message`，由视图层顶替整段历史；被遮蔽事件仍可用 `session-query` 检索。
- 请求不是拼出来的而是投影出来的：`deriveMessages()` 从 surface 顺序映射，`contentGeneration` 做增量缓存（只有尾部追加时 `id` 才递增），随后 `deepFreeze()` 冻结消息树，防止下游拦截器污染会话日志。
- 模型层统一抽象成七类 `StreamChunk`（`block-start` / `text-delta` / `reasoning-delta` / `tool-call-delta` / `block-end` / `usage` / `finish`），一路带连续修订号实时推前端，一路在服务端拼装落盘；失败走 `agent/request-error` 钩子决定是否重试，仍在同一个 step 内。
- 工具层不分内置与 MCP：所有工具都由插件 `ctx.tools.register()` 注册，MCP 只是 `execute` 里把参数打包成 JSON-RPC 转发；MCP 工具名改写为 `mcp__<server>__<tool>`，非法字符或超长则规整截断并在末尾拼 12 位 SHA-256 哈希。
- MCP 接入用"先建后换"的两阶段热更新：先完整拉取 `tools/list` 并校验构建新一代定义，全部成功才一次性注销旧一代；失败则保留上一代，避免外部抖动导致工具集突然变空。
- skill 既不是独立工具也不逐个注册成函数：整个体系只有 `dsh-tool-skill` 挂的一个 `skill` 加载工具，模型靠自动维护的目录消息知道有哪些 skill，按"目录摘要 → SKILL.md 正文 → 参考资料按需 `read`"三级渐进加载。
- 工具执行分并发与独占：可并发只读工具进滚动池（默认最大并发 10），独占工具构成屏障；每个 `tool/call` 必有对应 `tool/result`，靠 `sourceEventSeqs` 关联，结果按模型原始调用顺序落盘。审批是 Fail-Closed：通道未挂载、超时或回调异常一律拒绝执行。
- 收尾写 `turn/end` 并携带 `reason`：运行态五种（`completed` / `max-tokens` / `aborted` / `error` / `blocked`），另有仅事后补写的 `interrupted` 与 `forked`；`interruptedTurnClosers()` 按层级由内向外补尾（补 `tool/result` → `step/end` → `turn/end`），保证任何时候读日志每个回合都有头有尾。

## 关联

- 同作者同主题的姊妹篇《一文拆解DeepSeek Harness》，讲的是 Super-agent 的系统架构（Router / Worker、上下文边界、链式召回），本篇讲的是单条消息在 Agent 循环里的落地实现，两篇合起来是"架构图 + 执行图"：`收藏库/教程/一文拆解deepseek-harness.md`
- 《一文拆解DSH Super-Agent双层架构：如何做到后台跑任务、前台继续接活》可对照本篇的 turn/step 双层循环与收件箱机制：`收藏库/教程/一文拆解dsh-super-agent双层架构：如何做到后台跑任务、前台继续接活.md`
- 《万字干货！Harness Engineering 如何工程化落地？》给出的是 harness 的九层骨架，本篇是其"运行时"部分最细的一份实现注脚：`收藏库/教程/万字干货！harness-engineering-如何工程化落地？.md`

## 提炼

- one_liner：一条消息穿过八道工序，底层只追加日志、上层按需投影，复杂度全为确定性与缓存稳定买单
- 各节要点：
  - 导读：先给八阶段总览与六个高频词（会话日志、事件、收件箱、回合、步、surface），后文按阶段逐个钻。
  - 一、准入：`prompt()` 只做拦截不入循环；幂等短路、模态校验、`using` 作用域绑定附件，最后按 `followup` / `steer` 入队。
  - 二、收件箱：`send()` 只做写入与唤醒；`target` 决定 `next-turn` 还是 `next-step`；`wakingAfterAbort` 把取消后到达的消息降级为 `next-turn`；入队出队写 `agent/inbox/spliced`，可重放恢复。
  - 三、回合开始：`while (await this.turn()) {}`；turn 内含多个 step；`preStep()` 领消息、定工具、拼提示；`section` 进 system、`context` 走追加。
  - 四、压缩：挂 `agent/pre-step`；阈值含 headroom 与输出预留；切在 step 边界；追加 `compaction/summary` 与带 `surfaceOp replace` 的消息；系统提示词与工具 Schema 压不掉。
  - 五、拼请求：`deriveMessages()` 投影 + `contentGeneration` 增量 + `deepFreeze()` 冻结；`request/header` 记录当次 provider/model/参数，事后可精确还原请求。
  - 六、调模型：七类 chunk 双路分发；失败按钩子重试不新开 step；`assistant/message` 未进 surface 前仍是"进行中"。
  - 七、调工具：四层流转（Bundle/Preset 作用域 → `tools.resolve()` → 执行器 native/PTC → 本地执行或 JSON-RPC）；MCP 三段难点（命名、两阶段热更新、instructions 注入）；skill 三级渐进加载；并发池 + 独占屏障 + Fail-Closed 审批。
  - 八、收尾：`turn/end` 五种运行态原因 + `interrupted` / `forked` 两种补写原因；`interruptedTurnClosers()` 由内向外补尾；有积压则 `turn()` 返回 `true` 无缝续跑。
  - 写在最后：`messages.push()` 只解决存字；一条消息几秒内多次身份转换；解法是存储与视图解耦，让每次模型调用都拿到前缀稳定、边界冻结、前后自洽的输入。
- 带走三句话：
  - 一条消息依次穿过准入、收件箱、回合开始、压缩、拼请求、调模型、调工具、收尾，每一步都在日志里留下可回溯的事件。
  - 底层 append-only 事件日志加上层 surface 投影，是"随时重放、跨进程恢复、精确追查模型当时看到了什么"的来源。
  - 所有排布都围绕前缀缓存稳定：system 固定在首位，对话严格尾部追加，动态信息只追加并声明覆盖。
