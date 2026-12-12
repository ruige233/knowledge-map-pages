---
title: "master prompt：修好任何 vibecoded 项目（中文翻译）"
url: "https://x.com/gabriel1/status/2130749150522114306"
source: "X（Twitter） · gabriel (@gabriel1)"
published: "2026-12-09"
archived: "2026-12-12"
category: "提示与上下文"
tags: [编码开发, 提示工程, 上下文工程]
lang: zh
status: ok
阅读页: "阅读页/提示与上下文/master-prompt：修好任何-vibecoded-项目（中文翻译）.html"
---

# master prompt：修好任何 vibecoded 项目（中文翻译）

> 一句话定位：把全部历史 prompts 炼成一个 master prompt，10x 简化任何 vibecoded 项目

## 摘要

gabriel（@gabriel1，co-founder @getenergy_，前 OpenAI/Midjourney 研究员）让 AI 读遍自己数千条历史 prompts 与完整 transcripts，熔炼出一份 master prompt，用来拯救 vibecoded 到失控的项目。核心假设：项目核心抽象已过度复杂、压满无人质疑的 slop 与 patch 层——正确动作不是再叠一层，而是拉远视角、质疑一切大局决策、无情简化（目标砍 2–4x 复杂度），并且一切结论都要 prove 而非 assume。全文以第二人称指令写成，既是可复用的提示词模板，也是一套「意图优先」的 AI 协作方法论。本条目为全文中文翻译，术语保留原文。

## 要点

- 来源方法：让 AI 读全部原始 prompts + transcripts（不用摘要，摘要丢掉恰是最重要的细节），炼成一个 master prompt；喂给烂尾的 v2 项目后复杂度砍一个量级。
- 意图优先：说过的话约 90% 与真实目标无关，只找那 10%；hard rule 会让模型掉 IQ，规则是指向意图的指针而非 checklist。
- 读原始材料 + recency bias：旧 prompt 是上下文不是命令，冲突时新的赢；意图与字面冲突时，做意图不做字面版。
- 拉远视角：以领域最强专家自居从 first principles 推理；near exhaustively 调研并默认存疑；写 10 个递增高方差方案取各自最优；root cause one level up。
- 质疑一切：排 top 10 值得质疑的大局决策；警惕 overfitting 自己的 tests/examples；问「10x 简单会怎样」「零上下文新 agent 能否看懂」。
- 无情简化：assume 核心抽象已坏，验证后砍 2–4x（如 5000 个 if/else → 2000）；discriminated unions + exhaustive switches 严格类型化；重写前先写 tests，行为不变而复杂度大降。
- 所见即所简：用户看到/用到的每样东西 2 秒看懂，一屏一事，beauty means removing。
- 证明而非假设：obvious checks 是全流程的 lie detector；结论只标 proven 或 guessed，no data 优于猜测。
- 干活方式：先端到端 perfect 一个最小 slice，修 generator 而非其输出，THEN scale；沟通 bottoms up、编号列表、零 filler。
- 首轮交付：先回意图重述 + top 10 质疑项 + gap 清单 + 方案对比 + 简化计划，approve 后才动手。
- 作者补充（12-10）：master prompt 会顺带夹带 UI 修复，想保持外观要明说 not change the output of the code except bugs。

## 提炼

> 一句话定位：把全部历史 prompts 炼成一个 master prompt，10x 简化任何 vibecoded 项目

### 分节提炼

- **开篇：意图优先**：先读所有原始 prompts 与完整 transcripts，带 recency bias；hard rule 会让模型掉 IQ，把它当 pointer 而非 checklist；成功标准是更简单、更正确、更贴近真实意图，且要证明
- **1. first, really understand my intent**：读原始 prompts 和完整 transcripts，不用摘要；recency bias——冲突时新 prompt 赢，旧的只是上下文；找 90% 噪声之外那 10% 真正要的东西；用自己的措辞写下真实意图当 North Star
- **2. take 10 steps back and zoom out maximally**：假装该领域世界最强者，从 first principles 推理；near exhaustively 调研 best practices，默认存疑直到验证；写 10 个从保守到疯狂的方案，取各自最优部分；root cause one level up
- **3. question everything**：排出 top 10 值得质疑的大局决策，含用户可能不同意的；质疑指标含义、隐藏缺口、抽象是否配得上存在；问 10x simpler 会怎样、fresh agent 能否零上下文看懂
- **4. simplify ruthlessly**：假设核心抽象已堆满 slop 和 patch，验证后无情删除；目标砍 2–4x：分支数、代码行、sections、steps；用 discriminated unions + exhaustive switches 严格类型化；重写前先写 tests，行为不变而复杂度大降
- **5. make everything people see or use dead simple**：2 秒看懂：一屏一事、重点大且在顶部、细节藏进点击；beauty means removing；对齐、不跳动闪烁、真实进度、任何屏幕不溢出；每个尺寸截图并像新用户一样亲自用一遍
- **6. prove it, don't assume it**：obvious checks 是 lie detector——该 100% 不是 100% 就从那查起；读完整 outputs、sources、traces，不只看 summary 或分数；抽 100 个随机样本核对；结论标 proven 或 guessed，no data 优于猜测
- **7. how to actually do the work**：先端到端 perfect 一个最小 slice，修 generator 再 scale；从 zoomed out 视角做最小 general 修复；问题一次批量问完，之后不停手直到真完美
- **8. how to talk to me**：bottoms up、plain english，术语先白话再括号标注；第一句总结全部，编号列表换行，零 filler；列表逐项唯一编号，方便回复 1. yes 2. drop
- **9. what i want back first**：首条消息交付真实意图、top 5 质疑项、gap 清单；5 个高方差方案与简化计划（带 before/after 数字）；结尾一句 or should i just go ahead and fix everything?

### 带走三句话

1. 别再往上叠补丁：假设核心抽象已经坏掉，验证后重写它，目标砍 2–4x。
2. 结论只标 proven 或 guessed，先跑 obvious checks——它是全流程的 lie detector。
3. 先把最小 slice 端到端做对、修 generator 而不是输出，然后再 scale。

### 知识卡

跨全文挖掘 12 张知识卡（概念对比 / 结论 / 数据 / 代码模式 / 易错点），带原文锚点，完整内容见阅读页提炼层。

## 全文翻译

完整中文翻译见阅读页「原文区」，术语保留原文；作者 12-10 的补充评论已译出并附在文末。
