---
title: "从0到1手搓一个 Agent Harness"
url: "https://mp.weixin.qq.com/s/54tW3NQqVDbXWH-Xu6SxGg"
source: "微信公众平台 · 腾讯技术工程"
published: "2026-12-24"
archived: "2026-12-26"
category: "教程"
tags: [Agent 研发, Agent, 上下文工程]
lang: zh
status: ok
阅读页: "阅读页/教程/从0到1手搓一个-agent-harness.html"
---

# 从0到1手搓一个 Agent Harness

> 一句话定位：从一次 fetch 开始，一步步手搓最小 Agent Harness

## 摘要

腾讯技术工程发布的一篇实战长文（约 2.5 万字，作者 xiangxxia），把 agent 里那些"听过但没和代码对上"的词——agent loop、tool call、MCP、subagent、上下文压缩——逐个落到一个能跑的最小实现上。作者参考 dsh（DeepSeek Harness）从 0 写，只保留每个功能最核心的部分，边界处理能省就省，全文按十二节递进：最小对话（一次 `POST /chat/completions`、AbortController 中断、SSE 流式与 `parseSse` 拼分片）→ 多轮上下文（追加消息全量重发，Ctrl-C 只取消当前一轮）→ 工具调用（`tools` 声明、模型返回 `tool_calls`、带 `tool_call_id` 回填 `role: tool`）→ agent loop（循环到某轮没有 `tool_calls`，`Promise.all` 并行执行）→ Session 持久化（事件追加进 jsonl、`turn_cancelled` 回退、恢复时补齐未完成轮）→ 工具系统（插件容器管依赖、注册表三道校验、审批闸门、pipeline 拆步骤）→ 对外协议（`id / method / params` 的 JSON 协议 + 显式传参的输入输出通道）→ 上下文压缩（两个阈值、区间从 index 1 开始、工具配对保护）→ MCP（子进程走 stdio，客户端三步接入）→ subagent（一个在 `run` 里跑完整 agent loop 的工具）。作者最后总结：agent 的骨架就是一个 messages 数组、一个 while 循环、一份工具清单；模型只负责说"调哪个工具、参数是什么"，执行、回填、何时停止都是你自己的代码——而 `tool_calls` 与 `tool` 必须成对，是恢复会话、上下文压缩等处都要处理的硬约束。

## 要点

- 一次 LLM 交互就是一次 HTTP 请求：`POST /chat/completions`，`content-type` 不显式给可能被按表单解析直接 400，`Bearer` 后面少一个空格就是 401。
- 中断用 `AbortController` 加 `process.once('SIGINT')`：第一次 Ctrl-C 取消请求，第二次走 Node 默认行为退出。
- 流式要带 `stream: true` 与 `stream_options.include_usage: true`（否则流末尾没有 usage），再用 `parseSse` 把被切开的 `data:` 分片拼回去。
- 多轮就是把 user / assistant 消息不断追加进 `messages` 全量重发；`history` 必须定义在循环外，思考过程不需要回填。
- 工具调用的闭环：请求里加 `tools` 声明 → 模型返回 `toolCalls`（带 `id`）→ 程序按名字执行 → 追加 `role: tool` 且带 `tool_call_id` → 再发起请求；`tool_call_id` 是让模型把结果和调用对上的关键。
- agent loop 就是循环请求到某轮没有 `tool_calls`；设 `maxRounds`（demo 给 5），设太大模型方向错了会一直调工具、成本上涨；`toolCalls` 是数组，可 `Promise.all` 并行。
- Session 持久化把 `messages` 操作改成 `appendEvent`，往 jsonl 追加一行 JSON，不再另维护内存数组；发请求前把事件转回 messages，`turn_cancelled` 截回本轮起点；恢复时用 pending 集合找出未跑完的轮次并补一条 `turn_cancelled`。
- 工具系统三层：插件容器（启动时按依赖关系排序、查循环依赖、重名工具直接报错）→ 注册表（工具名存在、参数是合法 JSON 且符合 schema、执行超时三道检查）→ 审批闸门（`requiresApproval` 为真就 `askSerially` 停下来等确认）；所有错误都不往上抛，变成 `error: ...` 字符串还给模型。
- 对外协议：定义 `id / method / params` 的 JSON 协议（`prompt` 提问、`shutdown` 关闭、`sessionId` 恢复会话），`serveStdio` 显式传 input / output 就能换通道；审批返回 `approvalId`，客户端带 outcome 回复后继续。
- 上下文压缩两个阈值：触发压缩的 token 数与保留预算；估算规则中文 1 字 = 1 token、英文 4 字符 = 1 token；区间从 index 1 开始（0 位是 system），从后往前累加到保留预算，最后做配对保护（切点拆开工具调用与结果时往前挪）；`COMPACTION_INSTRUCTION` 必须写明不许调用任何工具，否则模型会顺手调工具、摘要成空串。
- MCP 就是工具在另一个进程里：起子进程走 stdin / stdout，服务端处理 `initialize` / `tools/list` / `tools/call` 等请求；客户端三步 Client → StdioClientTransport → connect，`listTools` 拿到的工具注入注册表（带 `mcp__demo__` 前缀），执行只是 `client.callTool` 转发。
- subagent 就是一个工具：`run` 里跑完整 agent loop，有自己的 session、系统提示词和工具注册表，主 agent 只看到一次普通工具调用和最终结果；它看不到当前对话历史，prompt 必须把信息写全。
- 骨架三件套：一个 messages 数组，一个 while 循环，一份工具清单。`tool_calls` 与 `tool` 必须成对——恢复会话、上下文压缩都要处理，少一处就 400。

## 关联

- 同主题的源码级走查：《拆解DeepSeek Harness：给Agent发一条消息后，到底发生了什么？》，讲的是 dsh 本体的八阶段实现：`收藏库/教程/拆解deepseek-harness：给agent发一条消息后，到底发生了什么？.md`
- 《万字干货！Harness Engineering 如何工程化落地？》给的是 harness 的九层工程骨架：`收藏库/教程/万字干货！harness-engineering-如何工程化落地？.md`
- 《如何从零开始实现一个 AI Agent 框架（理论+实践）》可对照本文从 fetch 起步的搭法：`收藏库/Agent框架/如何从零开始实现一个-ai-agent-框架（理论+实践）.md`

## 提炼

- one_liner：从一次 fetch 开始，一步步手搓最小 Agent Harness
- 各节要点：
  - 1. 介绍：参考 dsh 从 0 写最小实现，每节只讲核心原理和核心代码；路线是最小对话 → 多轮 → 工具 → loop → 持久化 → 工具系统 → 协议 → 压缩 → MCP → subagent。
  - 2. 最小对话层：一次 fetch 请求、中断与流式输出；header 细节决定 400 / 401，`include_usage` 决定流末尾有没有 usage。
  - 3. 多轮上下文：追加消息全量重发，模型没有记忆；history 要定义在循环外；Ctrl-C 只取消当前一轮。
  - 4. 工具调用：声明 tools，模型要工具，执行后带回结果再请求；`tool_call_id` 串起调用与结果；轮数要设上限。
  - 5. agent loop：循环到无工具调用为止，`Promise.all` 并行执行多个工具，结果按 `tool_call_id` 塞回 messages。
  - 6. Session 持久化存储：事件追加进 jsonl，读回 messages；恢复时补齐未完成轮，记账按工具调用 id 用 Set 精确销账。
  - 7. 工具系统：插件容器管依赖、注册表校验执行、审批阀门管授权、pipeline 拆步骤；错误转字符串还给模型。
  - 8. 对外协议：JSON 协议（id / method / params）加显式传参的输入输出通道；审批走 approvalId / outcome。
  - 9. 上下文压缩：两个阈值触发总结前段消息；区间从 1 开始、从后往前累加；配对保护与「不许调工具」的压缩指令。
  - 10. MCP：子进程 stdio 通信，工具注入注册表，调用即转发；每个 MCP 的 instructions 都要塞进系统提示词。
  - 11. subagent：工具里再跑一个 agent loop，独立上下文；prompt 必须写全所需信息。
  - 12. 小结：一个 messages 数组、一个循环、一份工具清单；tool_calls 与 tool 必须成对。
- 带走三句话：
  - 模型只负责说「调哪个工具、参数是什么」，执行、回填、何时停都是你的代码。
  - tool_calls 与 tool 必须成对，恢复会话、上下文压缩都要处理，少一处就 400。
  - 工具出错别往上抛，变成字符串还给模型；让它做总结时明确说不许调工具。
