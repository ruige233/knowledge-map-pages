---
title: "nb3-pixel-craft"
url: "https://github.com/cayden970207/nb3-pixel-craft"
source: "GitHub · cayden970207"
published: "2026-12-13"
archived: "2026-12-27"
category: "SKILL"
tags: [内容生产, 设计与人机交互, Agent Skills]
lang: en
status: ok
---

# nb3-pixel-craft

> 一句话定位：一套面向 AI 编码助手的像素风游戏美术技能包（人物 / 宠物 / 场景 / 道具 / 纸娃娃），把"Nano Banana 3 出图 + 代码做栅格与拼表"串成流程，让不会画画的人也能产出干净、能动、能走进游戏的 2D 像素素材。

## 摘要

nb3-pixel-craft 是 cayden970207 开源的一套 Agent Skill，由四个可独立安装的技能组成：`nb3-pixel-character-craft`（人物与宠物，走路/跑步 + 14 个日常动作）、`nb3-pixel-scene-craft`（场景，三种时辰光、水、风、可走地面与遮挡）、`nb3-pixel-prop-craft`（道具、植物、小动物与坏图修复）、`nb3-pixel-paperdoll-craft`（纸娃娃换装与人物-家具贴合）。做法是把智能体当美术工人：先只出一张测试图让用户确认，再批量生成其余方向与动作，生成的图由 Python 工具链提取到严格像素栅格、镜像补全左右、拼成精灵表，并做人偶（2-bone IK）与站位、坐姿的机械校验。仓库自带 CC0 的人偶库、12 个 `studio_64` 起步角色、14 个日常动作骨架、一只由代码生成的示例场景 Heron Mill，以及免费的纸娃娃样本衣橱与鸭子/锦鲤动画。费用只发生在支付图像模型时，单张约 US$0.025–0.03。

## 要点

- **一条命令装四支技能**：`npx skills add cayden970207/nb3-pixel-craft`（Claude Code / Cursor / Codex / Antigravity 通用）；也可只装一支（`--skill`），或用 Claude Code 插件把四个一起装上。仓库正是原名 `nb3-pixel-character-craft` 的项目。
- **五档体型 + 统一相机**：`chibi_32` / `cozy_48` / `studio_64`（官方推荐起点，动作、场景、衣服、家具都按这档做）/ `heroic_128` / `side_chibi_64`；全库共用 32 px = 1 米、人高 57 px 的比例、同一像素栅格与左上主光，所以人物、家具、场景、纸娃娃能直接放进同一个游戏。
- **8 方向走路只付 5 方向的钱**：左是右的镜像，脚本自动镜像补全并拼表；`heroic_128` 每个方向的图量翻倍。输出是一张透明底 PNG 精灵表 + 一份说明尺寸、行号与脚底位置的小文本文件（附 Godot / Unity / Phaser / RPG Maker 导入设置）。
- **三条省钱路线**：纯代码生成免费（家具七件套、纸娃娃样本衣橱、Heron Mill 场景、鸭子与锦鲤动画）；只有需要"质感表面"的东西才交给 Nano Banana 3 上色；道具还可先做大形灰模或平面图再让模型逐块上色。
- **自动校验兜住机械错误**：`extract_nb3_strip.py` 无损提取栅格、`assemble_sheet.py` 自动镜像拼表并做步态 QC（脚底贴地、上下起伏幅度、颈部剪切），`figures-and-objects` 检查谁浮空、谁侧坐、谁朝向错、谁站进桌子——但检查只管位置不管好看，最终仍需人放大三倍看。
- **价目表（图张数 × 约 US$0.025）**：角色首测两图 ≈ US$0.05、8 方向走路 6 图 ≈ 0.15、加跑与待机 16 图 ≈ 0.40、俯视 4 方向 4 图 ≈ 0.10、宠物 8 方向 6 图 ≈ 0.15、一个日常动作 1–2 图 ≈ 0.03–0.05、一件新衣服 2 图 ≈ 0.05、上色道具 1 图 ≈ 0.03；场景手工路线免费，上色一张小图 640×360 约 0.23、大图 1280×720 约 1.05。技能强制"下单前先报价并等确认"。
- **明确的能力边界**：只做图与动作，不写游戏逻辑；上色衣服仅支持 4 个斜向；纸娃娃没有躺姿；14 个动作里只有喝茶做过真实上色验证，其余要先测一个方向；夜晚室内灯光仍在试验。
- **许可分层**：图片 CC0（游戏里免费用、无需署名），代码与文字 MIT，作者自己游戏的截图（`docs/home/game/`、`in_a_game.gif`）保留所有权利、不得挪用。

## 关联

- [Taste Skill](taste-skill.md)：同属"给智能体注入视觉产出能力"的 Agent Skill，但那条针对网页与 App 界面，这条针对 2D 像素游戏素材，二者覆盖的场景不重叠。
- [book-to-skill](book-to-skill.md)：同为规格驱动、带确定性 Python 工具链的 Agent Skill 仓库，都可对照看"Skill + 脚本"的分工方式。

## 注意

- published 取仓库创建日（2026-12-13，GitHub API `created_at`）；最后一次推送为 2026-12-27，仓库当时处于 v3.1.0。
- 仓库元数据取自 GitHub API（2026-12-27 快照）：1875 stars、218 forks、6 open issues，主语言 Python，license 字段为 `Other`（实为图 CC0 + 代码文本 MIT 双授权，见上）；star 数是滚动值。
- 示例场景 Heron Mill 需要免费软件 Blender 5.2，跑一次约十分钟；README 中街道、公园、咖啡馆、图书馆、家与换装等图片是作者自己游戏的截图，其素材不在仓库内。
- 摘要与要点已剥离 README 中的宣传性段落（图片墙、行动号召），只保留能力、流程、成本与许可事实。
