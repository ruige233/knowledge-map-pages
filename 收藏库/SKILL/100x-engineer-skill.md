---
title: "100x ENGINEER SKILL"
url: "https://github.com/DeadInternetStudios/100x-engineer-skill"
source: "GitHub · DeadInternetStudios"
published: "2026-11-23"
archived: "2026-12-05"
category: "SKILL"
tags: [编码开发, Agent Skills, 编码智能体]
lang: en
status: ok
---

# 100x ENGINEER SKILL

> 一句话定位：一个面向编码智能体的开源技能包（Claude Code / Cursor / Codex / Pi），把一个需求拆成小块逐块做形式化验证再检查块间接缝，专门用来消灭"跑起来像样但永远差最后 10%"的交付状态。

## 摘要

100x 由前 Cursor 工程师开发、MIT 开源，思路是：没人能对一整个应用做形式化验证，但任何设计良好的软件都由小块组成，而小块有可以精确陈述、完整检查的性质。于是它对每个块提出六问（状态 State、迁移 Transitions、前置条件、后置条件、不变式、活性 Liveness），用自然语言写死后生成一个跑真实函数的小模型，检查器穷举可达状态，出问题时打印最短复现步骤；块与块之间的接缝也单独校验，最后把真实块放进一个系统模型整体跑。验证结论落在仓库内的 `verify/ledger.tsv`：每行带被覆盖代码的哈希，代码一改就标 stale，必须重跑并 sync；每条性质要先在植入的 bug 上失败过一次才算数（`100x verify mutate`），`100x finish` 拒绝 stale、损坏或从未失败过的性质。它同时解决"没人写清什么叫做完""模型自己检查自己""总结凭记忆写"三个问题：先写出约千字的详细 prompt（目标、规则、最高风险点、可验证的验收项），再让第二个模型分轮评审代码与截图，最后由代码从已保存的证据文件生成总结报告，缺证据就拒写。体积不小、耗用量也大：一次完整运行以小时计，作者建议一行小修别用它。

## 要点

- **六问 + 穷举模型检查**：每个功能块用六条性质（状态/迁移/前置/后置/不变式/活性）把"什么叫做对了"写成明文，再交给检查器遍历模型全部可达状态；失败时输出最短步骤路径，而非一句"测试没通过"。
- **验证等级如实标注**：`exhaustive`（模型状态全部访问过）、`bounded`（搜索触限未找到反例，不等于证明，活性永不据此判定）、`sampled`（抽样，只擅长找 bug）——不把"没查出问题"冒充"已证明"。布局与文案无法陈述性质，走带理由的 waiver，`100x finish` 会列出每个 waiver 豁免了哪些代码。
- **账本随代码走**：`verify/ledger.tsv` 提交进仓库跟随分支；代码变更 → 行变 stale → 必须重跑 sync；`100x finish` 拒收 stale/损坏/从未失败过的性质；`100x verify cover` 对没有规则覆盖的代码直接回 `NO RULE`，触发补规则流程。
- **八步流水线**：Plan（写详细 prompt 与验收）→ Core（先做最高风险部分，留出改计划的时间）→ Build → Polish（第二模型看截图逐轮给意见）→ Test（先证明测试能抓住错误，再做那个"坏掉就全毁"的硬测试）→ Review（第二模型审代码与界面，建造者要么改要么写下不同意的理由）→ Finish（核对证据）→ Report。
- **模式即技能名**：`/100x` 标准运行、`/100x-mockup` 约 15 分钟首看（只做关键瞬间、不做评审、报告标 UNREVIEWED）、`/100x-overnight`（限定时间多轮迭代，适合挂夜）、`/100x-wrapup`（赶 deadline，主路径能用其余隐藏）、`/100x-solo`（单会话无子代理无第二模型，报告写明没人复核）、`/100x-judge` / `/100x-grind`（评审 / 评审-修-再评审直至 ready to ship，最多 15 轮）、`/100x-status` / `--continue` / `--report`、`/100x-adhd`（一次一问把松散想法逼成计划）、`/100x-setup`、`/100x-bakeoff`（有 100x 与无 100x 同题盲评自测）。用词不选模式，只有斜杠命令生效，所以"做个燕麦应用"不会误触。
- **数字短语调参**：`3 versions`（做多版留最好）、`for 8 hours` / `until 6am`（跑满时间不提前收工）、`5 rounds of judging`、`max 5 subagents`（默认 1）。每次运行开头会回列它理解的短语，便于发现误读。
- **成本与降配**：完整运行数小时、吃掉计划里相当一部分用量；`100x config preset lite --global` 把打磨 3 轮/评审 5 轮降为 1 轮/2 轮，但证明类检查保留；完全不想要验证可在需求里写 `no verification` 或 `100x config verify.enabled false`，报告会注明"未做任何验证"。
- **交付物**：功能或应用本体 + 多尺寸截图体检（溢出文字、过小按钮、模糊图、浏览器报错，示例报告为 15 种尺寸、148 个元素）+ `.100x/REPORT.html` 报告页与 `~/.100x` 全历史画廊 + verify 账本 + 决策日志（离开期间的每个选择及理由）+ 定格式最终消息（The moment / Must not break / Review / Asks / Next likely asks，仅列带证据的条目）。
- **安装与边界**：需 Node ≥ 22 与四大宿主之一；工具走钉版本的 release 且校验 SHA-256，README 刻意不复制安装命令（避免出现不带校验的副本），命令在 `docs/install.md`；`npx skills add DeadInternetStudios/100x-engineer-skill --skill '*' -g` 只拷技能，`100x install` 把技能软链进宿主，`100x doctor` 体检，截图依赖 Playwright（`100x browsers` 安装）。运行状态存 `.100x/STATE.md`（git 忽略），撞用量上限后在同目录 `/100x-continue`；不自动上线、不改你的模型/强度/登录态。

## 关联

- `SKILL/Anthropic-Skills.md`：Agent Skills 规范与生态，本条目是"用 Skills 承载一套工程流水线"的重型实例。
- `AI编程/caveman.md`：同属编码智能体的外围技能 / CLI 工具，方向相反——caveman 压缩 token，100x 用 token 换可证明的交付质量。

## 注意

- README 未写个人作者姓名，只说明是前 Cursor 工程师（DeadInternetStudios 组织）；`published` 取仓库创建日期 2026-11-23，最近一次推送为 2026-12-04。
- star / fork 数为抓取时快照：4,284 stars、415 forks（2026-12-05），会滚动变化。
- 文中基准（benchmark）章节在 README 里仍是 TODO 占位（"Benchmark headline goes here"），性能对比数据尚缺，勿当成已验证结论。
- 项目自称 beta（release 0.1.5），README 明言"一次完整运行以小时计"，评估前先按用量预算。
