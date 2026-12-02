---
name: antigravity-tips
version: 0.3.0
description: Google Antigravity 实战经验笔记本的导航与维护 Skill（OKF v0.3 格式）。当用户询问 Antigravity 使用技巧、斜杠指令选型与区别（如 `/boost` `/swarm` `/teamwork` `/run-workflow` `/schedule` `/automation` 等，配套离线交互式 HTML 速学页）、生态插件推荐（如 `agy-powertools` 界面汉化/用量监控/会话分支）、避坑经验（如 Subagent 模型档位映射、Orchestrator 自动切模型与缓存清零、双工对话成熟度、Swarm 模式总调度提示词），或要求往本笔记本新增、更新、复测或淘汰 Antigravity 经验时使用。
---

# Antigravity Tips · 笔记本导航 Skill

本仓库本质上是一个持续累积的 **Antigravity 实战经验笔记本**（采用完整 **OKF v0.3** 格式存放在 [`notes/`](notes/)），本 `SKILL.md` 仅做两件事：**按需导航查阅**、**按规范追加维护**。

## 1. 查阅笔记（Consume）

采用渐进式披露，不要一次性全量读完所有笔记：

1. 先读总索引 [`notes/index.md`](notes/index.md)，定位相关目录或单篇笔记。
2. 只 Read 命中的笔记正文；必要时顺正文中的标准 Markdown 链接二跳阅读关联条目。
3. **汇报前必须检查每篇笔记的 OKF 生命周期与信任字段**：
   - `status: deprecated`：告知用户已过时，若存在 `superseded_by` 则转读替代条目；
   - `stale_after` 已过期（`now >= stale_after`）：提醒用户「该结论已到复测期，建议实机复核后再依赖」，但**不等于结论必然为假**；
   - `verified` 缺失或早于 `generated.at`：区分「尚未人工复核签字」与「已人工确认（`human:` 前缀）」。

### 主题速查路由

| 场景 / 问题 | 直接读取 |
|---|---|
| Subagent 选模型、`pro`/`flash`/`flash_lite` 真实映射、Neon 降级坑 | [`notes/pitfalls/subagent-model-mapping.md`](notes/pitfalls/subagent-model-mapping.md) |
| Orchestrator 自动切模型原理、提示词缓存清零代价 | [`notes/pitfalls/orchestrator-cache-reset.md`](notes/pitfalls/orchestrator-cache-reset.md) |
| 双工对话（边执行边交互）当前成熟度与使用边界 | [`notes/capabilities/duplex-conversation.md`](notes/capabilities/duplex-conversation.md) |
| `/swarm` 项目总调度提示词（Carbon / Neon / Hydrogen 三档分工） | [`notes/prompts/swarm-orchestrator.md`](notes/prompts/swarm-orchestrator.md) |
| Antigravity `/` 斜杠指令选型、`/boost` `/swarm` `/teamwork` `/run-workflow` 通俗区别与交互式 HTML 教程 | [`notes/guides/slash-commands.md`](notes/guides/slash-commands.md) · [`guides/antigravity-commands-guide.html`](guides/antigravity-commands-guide.html) |
| Antigravity 2.0 生态增强插件参考（界面汉化、上下文/缓存与额度监控、本地用量看板、会话分支） | [`notes/ecosystem/agy-powertools.md`](notes/ecosystem/agy-powertools.md) |

## 2. 追加与维护笔记（Produce / Maintain）

本笔记本严格遵循 **OKF v0.3** 完整格式（含 `sources` 溯源脚注与 `stale_after` 复测闹钟）：

- **规范正本（内置）**：[`references/OKF-SPEC.md`](references/OKF-SPEC.md)
- **OKF 官方源码仓库**：https://github.com/open-knowledge-format/open-knowledge-format
- **配套校验与可视化工具**：https://github.com/ekar-is/okf-skills

### 目录分工（一概念一文件）

- `notes/pitfalls/`：`type: Pitfall` —— 踩坑、反直觉行为、机制逆向结论
- `notes/capabilities/`：`type: Capability Assessment` —— 特性实测、成熟度评估、边界结论
- `notes/prompts/`：`type: Prompt Template` —— 实战提示词、调度/工作流模板
- `notes/guides/`：`type: Playbook` —— 指令速查、场景选型手册与操作指南（配套离线交互式 HTML 放在仓库根 `guides/` 目录）
- `notes/ecosystem/`：`type: Ecosystem Reference` —— 值得引用的社区开源插件、工具与扩展资料简介
- 后续出现新主题域（如配置、CLI、插件等）可在 `notes/` 下新建平级子目录并补齐无 frontmatter 的 `index.md`。

### 完整 OKF v0.3 笔记模板

```markdown
---
type: Pitfall # Pitfall | Capability Assessment | Prompt Template | Playbook | Ecosystem Reference
title: 简明中文标题
description: 一句话摘要（同步写入所属目录的 index.md）
tags: [antigravity, topic-tag]
status: stable # draft | stable | deprecated
generated: { by: "<agent>/<version>", at: "YYYY-MM-DDTHH:MM:SSZ" }
stale_after: "YYYY-MM-DDT00:00:00Z" # 复测日期（未知则省略，勿瞎编）
sources:
  - id: short-source-key
    resource: "URL、包内路径（以 / 开头）或实测范围描述"
    title: 来源标题
    author: "human:<id>" # 或 <agent>/<version> / team:<id> / process:<id>
    last_modified: "YYYY-MM-DDTHH:MM:SSZ"
---

# 结论速览

关键结论正文，具体论断末尾用匹配 `sources[].id` 的脚注溯源。[^short-source-key]

# 实战建议

可执行的规避动作或用法；关联其他笔记时使用相对路径 Markdown 链接（如 `../prompts/swarm-orchestrator.md`）。

[^short-source-key]: 来源标题（简短说明）
```

### 硬规则与诚信红线

1. **时间戳必须加引号且带时区偏移**（如 `"2026-11-28T06:50:00Z"`）；纯日期仅用于日期语境且默认为 UTC 零点。
2. **禁止自写 `verified`**：Agent 生成或修改内容后**不得**替人类写 `verified`；仅当具名人类明确审阅签字后，才追加 `verified: { by: "human:<id>", at: "..." }`。
3. **同步更新索引**：新增/改名/调整摘要后，必须同步更新所属子目录 `index.md`（**无 frontmatter**）及必要的 `notes/index.md`（保留顶部 `okf_version: "0.3"` 等元数据块）。
4. **淘汰不静默删除**：旧结论失效时保留原文件，改 `status: deprecated`、有替代则写 `superseded_by: /path/to/new.md`，并在 `notes/log.md` 头部追加一条 ISO 日期（`## YYYY-MM-DD`）生命周期记录（日常小改不写 `log.md`）。
5. **脱敏红线**：本仓为公开笔记本，绝不写入个人账号、密钥、内网地址或灰色补丁信息；本机个性化事实只记入被 `.gitignore` 忽略的同目录 `skill-memory.md`。
6. **提交前校验**：若本机已安装 `okf-skills`，写完运行：
   ```bash
   uv run <okf-skills>/skills/validate/scripts/okf_validate.py notes --strict --lint
   ```
   确保 0 ERROR、0 warning。
