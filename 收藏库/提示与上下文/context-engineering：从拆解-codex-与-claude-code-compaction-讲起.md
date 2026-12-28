---
title: "Context Engineering：从拆解 Codex 与 Claude Code Compaction 讲起"
url: "https://x.com/FishWoWaterA/status/2137102686830899375"
source: "X Article · 我喜欢秋天  (@FishWoWaterA)"
published: "2026-12-27"
archived: "2026-12-28"
category: "提示与上下文"
tags: [Agent 研发, 上下文工程, 编码智能体]
lang: zh
status: ok
阅读页: "阅读页/提示与上下文/context-engineering：从拆解-codex-与-claude-code-compaction-讲起.html"
---

# Context Engineering：从拆解 Codex 与 Claude Code Compaction 讲起

> 一句话定位：拆解 Codex 与 Claude Code 的压缩策略：允许遗忘，但必须能找回

## 摘要

作者（@FishWoWaterA）把 Codex 与 Claude Code 两家的上下文压缩（compaction）策略拆开对比，并归纳出六种通用手法。Codex 按能力选路径：供应商支持远端压缩就走服务端，否则在本地用九行交接摘要 prompt 生成摘要、并保留约 2 万 tokens 用户原话；开启 token budget 实验特性后干脆换窗 new_context——剩 6,144 tokens 时提醒模型存笔记，然后打开一个全新窗口，完全不生成摘要。Claude Code 按成本分层：先清理旧工具结果（microcompact，不调模型），再用后台维护的会话笔记替换较早历史（session memory compact），最后才调用模型生成九部分的 full compact 摘要。两条核心判断：摘要必然有损，可恢复性决定压缩质量的上限；prompt cache 的前缀约束塑造了许多初看并不自然的实现。作者最后把问题从「压到多小」改写成「丢失之后如何恢复」，并给出五项可度量的指标。

## 要点

- 六种手段：分层压缩、清理旧的工具结果（observation masking）、遮蔽动作空间（action space masking）、结构化摘要、可恢复压缩、状态外置；各自在「信息损失 × 执行成本」二维里的位置见图 1。
- 第 2 与第 3 项常被统称 tool call masking，但实现位置不同：一个改历史里的 observation，一个在解码时限制模型可选的工具名（工具定义全程不动，以免打断其后全部缓存）。
- Codex 默认压缩阈值写在模型元数据里，为上下文窗口的 90%，用户只能调低不能调高；turn.rs 先看是否启用 token budget 特性，再看供应商是否支持远端压缩。
- 本地摘要：九行交接摘要 prompt，从后向前保留约 2 万 tokens 用户消息原文；远端压缩：收到一个加密的 compaction 项，另保留 6.4 万 tokens 原始消息。加密只决定谁能读，不代表服务端做了更高级的隐空间压缩。
- 换窗 new_context：剩约 6,144 tokens 时提醒先存笔记再调 new_context（预算耗尽时仅允许写一次笔记）；仍属 RFC 阶段，源码标 UnderDevelopment，默认关闭。
- Claude Code 成本递增的三层：microcompact（不调模型）→ session memory compact（后台 fork 的 agent 只被允许编辑 summary.md，主会话到 1 万 tokens 后开始）→ full compact（九部分摘要、先分析后摘要、明确禁止调工具、连续失败三次熔断）。
- 1M 窗口的新模型，Claude Code 默认也只按 400K 管理（约 367K 触发）：窗口减去 20K 摘要输出预留与 13K 缓冲，成本是重要原因。
- 摘要请求的两种构造成本差约一个量级：Claude Code 原样保留前缀、只在末尾追加指令以命中缓存（20 万 tokens 历史按 0.1 倍计 ≈ 2 万全价）；pi 把历史重新序列化成纯文本发新请求，还关掉缓存写入，要 20 万 tokens 全价。
- 可恢复性靠四件东西：只追加的 session log、后台持续更新的 summary.md、notes（5 个读写工具）、history（4 个只读工具 list_windows / list_items / read_item / search_contents）；Claude Code 还留了手动 /compact。
- 语言模型没有缺页中断式机制：摘要遗漏一条约束时不产生任何信号。所以要把信息完备性写进 agent loop：识别缺口 → 逐项检索（先 notes，再 history，最后真实环境）→ 冲突以环境为准 → 依据充分才行动。
- 缓存成本估算：20 万 tokens 历史时，原地追加指令约等于 2 万 tokens 全价，重新序列化则要 20 万全价；「仅为生成摘要也带全套工具定义」这类反常设计都是为了不打破前缀。
- 评估压缩看压缩后任务能否正确完成：约束保留率、决策召回率、重复失败率、恢复成本、缓存命中率。
- 可照做的对照实验：会话开头埋一条不显眼的约束，跑一个至少触发三次压缩的任务，看 agent 最后有没有违反；再开历史检索工具重跑对比。

## 关联

- 同主题的系统化框架（时间 / 存储 / 空间三维）：《Agent Context Engineering》（ssldy）：`收藏库/Agent框架/agent-context-engineering.md`
- 更宏观的 Context Engineering 综述：《AI工程范式的跃迁，一文讲透Context Engineering！》：`收藏库/Agent框架/AI工程范式的跃迁，一文讲透Context Engineering！.md`
- 手搓 harness 那篇的「上下文压缩」一节可对照（两个阈值、配对保护、压缩指令不许调工具）：`收藏库/教程/从0到1手搓一个-agent-harness.md`
- 面试视角的同一问题（压缩丢工具调用历史导致重复调用）：`收藏库/Agent框架/蚂蚁二面被问：上下文压缩会丢失部分工具调用历史，会造成重复工具调用，怎么解决？我说清缓存，他摇了摇头.md`

## 提炼

- one_liner：拆解 Codex 与 Claude Code 的压缩策略：允许遗忘，但必须能找回
- 各节要点：
  - TL;DR：两家都多级压缩但分级依据不同（Claude 按成本、Codex 按能力）；可恢复性决定上限；缓存塑造实现；归纳出六种手法。
  - 1. Codex 的三条压缩路径：默认阈值窗口 90%；本地九行交接摘要 + 保留 2 万 tokens 原话；远端加密 compaction 项 + 保留 6.4 万 tokens 原始消息；换窗 new_context 靠 6,144 tokens 提醒存笔记。
  - 2. Claude Code 的分层压缩：microcompact → session memory compact → full compact，成本递增；1M 窗口按 400K 管理、367K 触发；摘要请求带全套工具、禁调工具、三次熔断。
  - 3. 上下文、会话与记忆的联动：window / session log / memory 三件事；history 与 notes 工具按地址取回；没有缺页中断，忘记不报错；把信息完备性做成 agent loop。
  - 4. Harness 的工程取舍：专用（原地追加、cache-safe forking）对通用（pi 重新序列化、可换供应商），输入成本差约一个量级；指标与对照实验。
  - 5. 结语：问题的重心从「压到几千 tokens」转向「丢失之后如何恢复」，后者可度量、可工程化。
- 带走三句话：
  - 难点不在写出更好的摘要，而在遗忘之后仍能按地址把原文取回。
  - 摘要要标明省略了什么；索引、触发与有预算的检索是配套工程。
  - 评估压缩要看压缩后任务能否正确完成：约束保留率、决策召回率、重复失败率、恢复成本、缓存命中率。
