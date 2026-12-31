---
title: "Cinetic"
url: "https://github.com/Leonxlnx/cinetic"
source: "GitHub / Leonxlnx"
published: "2026-09-28"
archived: "2026-12-31"
category: "SKILL"
tags: [编码开发, 内容生产, Agent Skills, 编码智能体]
lang: en
status: ok
---

# Cinetic

> 一句话定位：面向编码智能体的动效设计技能包（Cinetic Studio）——给 Agent 一句需求，它就能写脚本、做动画、卡音乐、查导出，交付成片与可继续修改的代码。

## 摘要

Cinetic（Cinetic Studio）是 Leonxlnx 开源的 Agent Skill，把"做产品发布片、功能演示、更新说明与科普短片"的整套动效设计流程交给编码智能体：Agent 根据一句话 brief 撰写脚本、绘制并动画化画面、按音乐节奏剪辑，并检查导出结果，最终产出成片和可编辑的源码。3.1 版新增把运动镜头嵌入文字内部、让文字沿路径弯曲、按配音逐词对时（`phrasing.html` 时间编辑器）等能力，并配有系统的动效设计指南。默认画幅 1920×1080、60fps，可用 `npx skills add Leonxlnx/cinetic --skill cinetic-studio` 或 Codex / Claude Code 插件安装；本地渲染依赖 Python 3.10+ 与带 libx264 的 FFmpeg。仓库以 MIT 许可发布，提供多段示例与本地调试脚本。

## 要点

- **技能定位**：不是普通剪辑器，而是给编码智能体的动效设计方法论 + 工具集；输入是发布/演示/讲解类 brief，输出是影片与可改的工程代码。
- **v3.1 新特性**：单词内部嵌入运动镜头、沿路径弯曲字体、按人声逐词对齐时间；配套 `phrasing.html` 可拖动词与波形对齐试听。
- **安装方式**：`npx skills add Leonxlnx/cinetic --skill cinetic-studio` 安装技能；Codex CLI 用 `codex plugin marketplace add Leonxlnx/cinetic` + `codex plugin add cinetic@cinetic`；Claude Code 用 `/plugin marketplace add` + `/plugin install`。
- **渲染依赖**：Python 3.10+ 与 FFmpeg（libx264、ffprobe）；绘图/音频/审查工具需 `numpy scipy skia-python uharfbuzz opencv-python-headless`，逐帧 Canvas 导出另需 Python Playwright 与本地 Chromium。
- **示例与工具**：`examples/jump`、`examples/launch`、`examples/loop` 三个可直接改参的案例；`graphic_study.py`、`fx_preview.py`、`tempo.py` 等脚本覆盖图形试验、转场预览与节奏分析。
- **许可边界**：代码为 MIT；Studio 音效目录中的录音遵循各自条款，成片需自行核对并附必要署名，发布片与技能包是两套资产。

## 关联

- 与 `生成工具/Remotion.md` 相关：Cinetic 的 "Cinetic 2 Remotion kit" 建立在 Remotion 的程序化视频思路上，前者是技能/工作流层，后者是渲染框架层。

## 注意

- 仓库元数据为 2026-12-31 抓取快照：约 16.5k stars、1,063 forks，最新版本 Cinetic Studio 3.1.0（2026-12-26 发布）；star 数为滚动值，会随时间变化。
- 仓库主页内容较多，正文取自 GitHub README API；README 中的演示视频/GIF 未下载核验，具体画面效果以仓库为准。
