---
title: "book-to-skill"
url: "https://github.com/virgiliojr94/book-to-skill"
source: "GitHub / virgiliojr94"
published: "2026-05-01"
archived: "2026-12-02"
category: "SKILL"
tags: [知识管理与检索, Agent Skills, 上下文工程]
lang: en
status: ok
---

# book-to-skill

> 一句话定位：把一本技术书或一整个文档目录一次性蒸馏成结构化 Agent Skill，让智能体按需加载章节来回答，而不是每次把整本文档塞进上下文。

## 摘要

book-to-skill 是一个 MIT 许可的开源 Agent Skill，目标是把"读过一次、三个月后忘光"的技术书变成可随取随用的技能包。它由两半组成：确定性的 Python 提取器（把 PDF、EPUB、DOCX、MD、HTML、RTF、MOBI 等转换为带元数据的干净文本，技术书默认走 docling 以保留代码块与表格，纯文字书走 pdftotext 更快）和规格驱动的生成器（宿主智能体按 `SKILL.md` 里的十步规程产出技能目录）。产物落在跨智能体目录 `~/.agents/skills/<slug>/`，包含核心心智模型与章节索引 `SKILL.md`（约 4k tokens）、按章拆分的 `chapters/*.md`（各约 1k tokens，按需加载）、`glossary.md`、`patterns.md` 与决策速查 `cheatsheet.md`。输出的是框架、决策规则、反模式而非原文摘要，作者称单次提问的 token 消耗比直接塞书少 24–51 倍，因为"发现循环"（反复重取目录、回看、重处理）的成本只在转换时付一次。支持 GitHub Copilot CLI、Amp、Claude Code、Codex、Hermes Agent、OpenCode、OpenClaw 七个宿主，v2.0 起可经 MCP（如 libgen-mcp）按书名/作者/ISBN 检索并逐章转换，核心包保持零出网。项目已有 1,100+ 项 pytest 测试，含提示注入净化、DOCX/EPUB 防护与离线 mock MCP 端到端用例。

## 要点

- **结构化而非摘要**：产物是心智模型、决策规则、反模式加章节索引，回答问题时由智能体按需读取对应章节文件，避免"读一遍 PDF 得到一串页码"的无效检索。
- **按需加载的 token 经济学**：`SKILL.md` 约 4,000 tokens 常驻，章节文件各约 1,000 tokens，不提问的章节不计入技能预算；作者用 `tools/discovery_tax.py` 度量"发现循环税"，声称单问比整本塞入上下文省 24×–51× tokens。
- **输入不只书**：内部文档（ADR、runbook、onboarding 指南）、品牌与设计规范、论文集群、RFC/API 契约等"你会反复打开的存量文本"都适用，可整目录 fold-in 增量更新。
- **格式与提取器回退链**：PDF 按书型分工具（docling / pdftotext / pypdf / pdfminer.six），EPUB 用 ebooklib+bs4 回退 stdlib zipfile，还有 DOCX、HTML、RTF、Calibre、纯文本分支；`python3 scripts/extract.py --check` 一条命令报告缺哪些依赖及安装命令；扫描版 PDF 会立即停止并提示先 OCR（ocrmypdf），不硬跑出空技能。
- **两种入口**：`/book-to-skill <路径|目录|glob> [技能名]` 处理本地文件，`/book-to-skill search "<书名/作者/ISBN/DOI>"` 走 MCP 增量读取（确认后逐章合成、丢弃原始片段、默认 `--private` 发布），另有仅分析、从分析生成、更新合入等工作流。
- **安全与合规边界**：仓库不含任何书籍内容，本地提取不出网；`sanitize.py` 处理零宽字符与双向文本等提示注入载体，`tools/scan_generated_skill.py` 扫描生成的技能，`tools/validate_skill.py` 按 6 个宿主视角校验 SKILL.md；生成的技能显式禁止复制原文段落，版权作品默认私有不分发。

## 关联

- `SKILL/Anthropic-Skills.md` — Agent Skills 规范与官方示例；本书条目是"文档 → Skill"的上游生产工具，遵循同一 `SKILL.md` 格式。
- `SKILL/达尔文.skill 2.0.md` — 同属技能优化生态：book-to-skill 产出技能，达尔文.skill 用可测量改进的棘轮机制打磨技能质量。
- `生成工具/MarkItDown.md` — 文档转换的另一种取向：MarkItDown 只做转 Markdown，book-to-skill 在转换之后还要做结构化蒸馏与按需加载。
- `AI编程/graphify.md` — 同为"把存量知识变成可查询结构"的工具，graphify 走代码知识图谱与图遍历，book-to-skill 走章节索引与按需阅读。

## 注意

- Stars / forks 为滚动值：GitHub API 快照（2026-12-02）为 39,519 stars、4,221 forks、160 watchers、25 open issues，随项目增长会变。
- `published` 取仓库 `created_at`（2026-05-01），非首个提交日期；最新 release 为 v2.0.1（2026-11-19），最近一次提交为 2026-12-01。
- README 未给作者真名，只知 GitHub 账号 virgiliojr94（个人项目，README 中有赞助页）。
- 24×–51× token 节省与 1,100+ 测试数均为作者自述数据，方法论在 `docs/performance.md`，未独立复核。
