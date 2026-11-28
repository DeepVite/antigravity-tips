---
type: Pitfall
title: Subagent 模型档位映射大坑
description: 显式指定 pro/flash/flash_lite 档位时的真实底层模型映射，以及 Neon 会话明升暗降的避坑指南。
tags: [antigravity, subagent, model-routing, pitfall, reverse-engineering]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-28T06:50:00Z" }
stale_after: "2027-02-28T00:00:00Z"
sources:
  - id: deepvite-subagent-re
    resource: "Antigravity subagent model-tier reverse-engineering observation by DeepVite (2026-11)"
    title: Antigravity Subagent 机制逆向实测记录
    author: "human:DeepVite"
    last_modified: "2026-11-28T06:18:50Z"
---

# 结论速览

在 Antigravity 中调用 `subagent` 时，模型选择遵循两条规则：[^deepvite-subagent-re]

1. **默认继承**：除非用户明确要求切档位，否则 subagent 一律使用**当前主会话所用的模型**（`inherit`）。[^deepvite-subagent-re]
2. **显式档位固定映射**：一旦用户要求按需选模型，subagent 只暴露 `pro`、`flash`、`flash_lite` 三个抽象档位，而它们在底层并非动态对应「当前最高阶模型」，而是**固定写死映射**为以下模型：[^deepvite-subagent-re]

| Subagent 档位 | 底层固定映射模型 | 备注 |
|---|---|---|
| `pro` | `gemini-4-hydrogen-xhigh` | 并非 Neon 或 Carbon |
| `flash` | `gemini-4-hydrogen-high` | 同为 Hydrogen 档位 |
| `flash_lite` | `gemini-3.5-flash-lite` | 甚至不是 3.8 系列 |

# 为什么这是大坑（明升暗降）

当你当前主会话选的是 **Gemini Neon**（或更高阶模型），并对 Agent 说「派一个更高级/更专业的 subagent 来做技术审查、架构设计或核心评审」时：[^deepvite-subagent-re]

- Agent 会把你的要求理解成「显式选高档位」，于是传入 `Model: "pro"`；
- 实际派出去执行的却是 `gemini-4-hydrogen-xhigh`——**比主会话的 Neon 反而低了一档**。[^deepvite-subagent-re]

结果就是你以为请来了更强的专家，实际是在用低配模型审高配模型写的代码。

# 实战避坑建议

1. **在 Neon / Carbon 主会话里，不要让 Agent「用更高级的 subagent 模型」**：如果希望 subagent 保持同级智商，明确要求保持默认继承（`inherit`），不要触发 `pro` 档位映射。
2. **需要跨模型分层协作时，改用 Swarm 模式**：Swarm 允许按具体模型名显式指定每个 worker（如 Carbon high / Neon xhigh / Hydrogen xhigh），不会踩 `pro/flash/flash_lite` 固定映射坑，直接套用 [Swarm 模式项目总调度提示词](../prompts/swarm-orchestrator.md)。
3. **只在大批量/低成本杂活时才显式指定 `flash` 或 `flash_lite`**，并知悉 `flash_lite` 实际是 3.5 代轻量模型。
4. 另需注意单会话内的自动切模型行为会清零缓存，参见 [Orchestrator 自动切模型与缓存清零](orchestrator-cache-reset.md)。

[^deepvite-subagent-re]: DeepVite 于 2026-11 对 Antigravity Subagent 底层模型档位映射的逆向实测记录。
