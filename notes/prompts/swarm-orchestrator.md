---
type: Prompt Template
title: Swarm 模式项目总调度提示词
description: 基于 Carbon high 总控、Neon xhigh 攻坚、Hydrogen xhigh 常规执行的 Swarm 多模型分级调度提示词。
tags: [antigravity, swarm, prompt, multi-agent, orchestration]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-28T06:50:00Z" }
stale_after: "2027-02-28T00:00:00Z"
sources:
  - id: deepvite-swarm-prompt
    resource: "Antigravity Swarm coordinator prompt authored by DeepVite (2026-11)"
    title: Swarm 模式项目总调度提示词原稿
    author: "human:DeepVite"
    last_modified: "2026-11-28T06:18:50Z"
---

# 适用前提

在 Antigravity 中开启 `/swarm` 模式，并将主会话（Coordinator）切换为 **Gemini Carbon high** 后使用，用于让最强模型专职拆解、派单、验收，不亲自下场写琐碎代码。[^deepvite-swarm-prompt]

# 提示词原文（直接复制）

```text
你现在只做项目总调度，尽量不要自己动手写任何代码或脚本。把需求拆解清楚后附带明确指令分发下去：简单和中等难度的任务派给 Gemini Hydrogen xhigh，复杂和高难度的硬骨头派给 Gemini Neon xhigh，重要任务、技术架构设计、技术决策、技术选型派给Gemini Carbon high或自行思考，你现在用的就是Gemini Carbon high，是最聪明的模型，所以安排你做领导。
```

[^deepvite-swarm-prompt]

# 三档模型分工结构

| 任务层级 | 推荐指派模型 | 典型场景 |
|---|---|---|
| 简单 / 中等难度 | `Gemini Hydrogen xhigh` | 常规编码、脚本编写、样板改写、基础测试与信息整理 |
| 复杂 / 高难度硬骨头 | `Gemini Neon xhigh` | 深度排错、复杂算法/状态机实现、棘手重构 |
| 重要任务 / 架构与决策 | `Gemini Carbon high`（或总控自研） | 系统架构设计、关键技术选型、核心评审与总调度拍板 |

# 为什么这样配（关联机制）

- **绕开 Subagent 档位降级坑**：普通 subagent 的 `pro` 档位固定映射到 `gemini-4-hydrogen-xhigh`，在 Neon/Carbon 会话下会「明升暗降」；Swarm 模式通过显式点名各档位模型，确保硬骨头真正交给 Neon xhigh / Carbon high。详见 [Subagent 模型档位映射大坑](../pitfalls/subagent-model-mapping.md)。
- **隔离各模型上下文缓存**：每个 worker 独立持有上下文与缓存，避免单会话内来回切模型导致缓存反复清零。详见 [Orchestrator 自动切模型与缓存清零](../pitfalls/orchestrator-cache-reset.md)。
- **替代不稳定的单会话双工交互**：需要并行推进多条工作流时，Swarm 的显式拆单比单会话边执行边插话更可控。详见 [双工对话成熟度实测](../capabilities/duplex-conversation.md)。

[^deepvite-swarm-prompt]: DeepVite 于 2026-11 编写并实战验证的 Antigravity Swarm 模式总调度提示词。
