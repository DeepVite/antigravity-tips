---
type: Playbook
title: Antigravity 斜杠指令速查与选型指南
description: 覆盖 App / CLI / IDE 全部 `/` 指令的场景选型口诀、易混指令通俗对比（含 `/boost` `/swarm` `/teamwork` `/run-workflow`），配套交互式离线 HTML 速学页。
tags: [antigravity, slash-commands, swarm, teamwork, boost, run-workflow, playbook]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-29T13:33:00Z" }
stale_after: "2027-02-28T00:00:00Z"
sources:
  - id: official-slash-commands
    resource: "https://antigravity.google/docs/slash-commands"
    title: Google Antigravity Slash Commands & CLI Reference
    author: "team:google-antigravity"
    last_modified: "2026-11-29T13:12:00Z"
  - id: deepvite-commands-metaphor
    resource: "Antigravity slash commands selection metaphors synthesized with DeepVite (2026-11)"
    title: Antigravity 易混指令通俗选型口径
    author: "human:DeepVite"
    last_modified: "2026-11-29T13:23:00Z"
---

# 配套交互式速学网页

不想啃纯文字表格，直接双击打开仓库内零依赖离线交互网页（支持按场景秒选、6 组易混对比、49 条全量检索、7 题 30 秒实战测验与浅/深色切换）：

- [`guides/antigravity-commands-guide.html`](../../guides/antigravity-commands-guide.html)

# 3 秒总口诀（5 大重型执行指令）

**问题「深」用 `/boost` · 任务「广」用 `/swarm` · 批量写死流程用 `/run-workflow` · 跨天大工程用 `/teamwork` · 单兵防提前收工用 `/goal`**。[^official-slash-commands][^deepvite-commands-metaphor]

| 指令 | 通俗比喻 | 专治场景 | 协作与验收机制 | 套餐 / 平台 |
|---|---|---|---|---|
| `/goal` | 死磕到底的独行侠 | 目标明确但步骤多，怕 AI 干一半就汇报停工 | 单主线自动拦截提前结束，靠真实日志/测试自检达标 | 全套餐（App / CLI / IDE） |
| `/boost` | 红蓝攻关室（**深**） | 并发死锁、诡异 Bug、复杂算法、紧耦合重构 | 初版实现 → 挑战者找茬击穿 → 修复重验 → 主控抽检 | 付费版（App / CLI / IDE） |
| `/swarm` | 拉工作群 + 随时对接经理（**广**） | 能拆成多块独立文件/模块并行的日常中大型活 | 主对话当专职经理随时改需求 + 实时留言板 + `@verifier`（可跨模型） | 全套餐（App / CLI） |
| `/run-workflow` | 代码写死的 Python 流水线（**批**） | 批处理 N 个文件或固定分阶段流程，且希望复用 | 生成 Python 脚本（`parallel` / `pipeline`），你审批后严格执行，脚本可存盘 | 全套餐（App / CLI） |
| `/teamwork` | 签合同的甩手甲方工程部（**巨**） | 小时～天级全仓迁移、系统仿真、科研/数学证明 | Phase 1 访谈定标 → 独立目录 `~/teamwork_projects/` → 里程碑换经理 + 四道审计 | 付费版（App / CLI / IDE） |

# 高频易混对决

## 1. `/swarm` vs `/teamwork`（随时对接经理 vs 甩手甲方）

- **`/swarm` = 现场拉工作群 + 配一位专职项目经理**：发完**立刻开干**，主对话经理不写代码时刻有空回你、接你的需求变更；全员透明看实时留言板，还能直接 `@某工人` 单独叮嘱或指定 `@verifier` 换不同模型交叉审查；直接改当前项目，全套餐可用。搭配多模型分工模板见 [Swarm 模式项目总调度提示词](../prompts/swarm-orchestrator.md)。[^official-slash-commands][^deepvite-commands-metaphor]
- **`/teamwork` = 正式立项外包给工程部（甩手甲方）**：先访谈把需求与验收合同签死，批准后尽量零打扰自动推进几小时到几天，**每过一个里程碑自动换新经理接班**防上下文变笨，配 `Critic / Challenger / Auditor / Success Auditor` 四道铁闸（支持 `benchmark` 零作弊模式）。并非绝对锁死不能改——真要喊停/插话仍可发消息，只是设计初衷是签完合同就放手。[^official-slash-commands][^deepvite-commands-metaphor]

## 2. `/run-workflow` vs `/teamwork`（确定性流水线 vs 自治项目团队）

- **步骤能提前写成代码、且想存下来以后反复跑** → `/run-workflow`（子代理彼此不可见，严格按 Python `parallel()` / `pipeline()` 与 JSON Schema 汇总）。[^official-slash-commands][^deepvite-commands-metaphor]
- **探索性强、无法提前写死步骤的跨天大工程** → `/teamwork`（只定「要什么与怎么验收」，由团队自主拆里程碑动态推进）。[^official-slash-commands]

## 3. 动手前：`/grill-me` vs `/plan` vs `/plan /grill-me`

- `/grill-me`：AI 一题一题给你出带 **(Recommended)** 推荐项的选择题，代码能查的绝不问你；对齐后直接开干。[^official-slash-commands]
- `/plan`：先只读探索代码库并输出可审查实施计划，等你点 **Proceed** 才改代码。[^official-slash-commands]
- `/plan /grill-me <任务>`：**王炸组合**——先拷问对齐所有边界决策，再把答案落成可审批计划，重要改动首选起手式。[^official-slash-commands]

## 4. 定时：`/schedule` vs `/automation`

- `/schedule`（App / CLI / IDE）：**当前对话里的临时闹钟/轮询**，带着当前聊天记忆，支持单次定时、Cron 轮询及子代理完成提前唤醒。[^official-slash-commands]
- `/automation`（App 专属）：**后台常驻定时机器人**，关掉对话或重启仍独立按时触发；每次全新会话，向导引导试跑一次录制最小权限。[^official-slash-commands]

## 5. 上下文操控：`/btw` / `/compact` / `/fork` / `/rewind`

- `/btw`（全平台）：主线照跑，侧边开只读分叉实查代码秒答小问题，**不打断主线也不污染主对话历史**（在单会话双工仍不成熟时尤其好用，参见 [双工对话成熟度实测](../capabilities/duplex-conversation.md)）。[^official-slash-commands]
- `/compact [下步指令]`（App / CLI）：一键把冗长旧步骤压成检查点继续干；带指令时压缩完直接执行下一步。[^official-slash-commands]
- `/fork` / `/rewind`（CLI）：分别用于克隆平行新分支试错、以及把对话时光倒流回滚到前面某条消息（别名 `/undo`）。[^official-slash-commands]

# 其余高频核心指令速览

| 指令 | 平台 | 一句话用途 |
|---|---|---|
| `/browser` | App / CLI / IDE | 派浏览器子代理点网页、抓 Console/网络报错、截屏验 UI（App 个人版自带内置浏览器） |
| `/learn` | App / CLI / IDE | 把本轮踩坑纠错提炼成提案，审批后永久写入 Rule 或 Skill |
| `/generative_ui` | App | 把复杂逻辑画成内嵌或侧边栏可交互 HTML 图表/教学，替代大段文字 |
| `/plugin` | App / CLI / IDE | 浏览市场并安装/启停插件包（含 Skills / Rules / MCP / Hooks） |
| `/diff` · `/context` · `/resume` | CLI | 终端交互式逐行批注 Diff、可视化查 Token 占用、检索恢复历史会话 |
| `/model` · `/effort` · `/permissions` | CLI | 切默认或单次模型、调思考深度（low～max）、交互管工具权限规则 |

> **隐藏提示**：已安装的自定义 Skill 会自动注册为 `/<skill-name>` 指令；输入框敲 `@` 可直接引用文件、规则或历史会话。[^official-slash-commands]

[^official-slash-commands]: Google Antigravity 官方 Slash Commands Overview 与 CLI Reference（2026-11 同步自 `antigravity.google/docs/slash-commands.md` 与 `cli/reference.md`）。
[^deepvite-commands-metaphor]: DeepVite 与 Antigravity 在 2026-11 提炼的「深/广/批/巨」四字选型口诀与「随时对接经理 vs 甩手甲方」通俗对照口径。
