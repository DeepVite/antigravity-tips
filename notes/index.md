---
okf_version: "0.3"
title: Antigravity Tips Notebook
description: Practical field notes, reverse-engineered pitfalls, capability assessments, and prompt templates for Google Antigravity. Use when troubleshooting Antigravity behavior, choosing subagent/swarm models, or capturing new hands-on tips.
license: Apache-2.0
---

# Pitfalls & Mechanics

* [Pitfalls & Mechanics](pitfalls/) - 反直觉机制逆向、模型映射大坑与缓存代价记录。
* [Subagent 模型档位映射大坑](pitfalls/subagent-model-mapping.md) - 显式指定 pro/flash/flash_lite 档位时的真实底层模型映射，以及 Neon 会话明升暗降的避坑指南。
* [Orchestrator 自动切模型与缓存清零](pitfalls/orchestrator-cache-reset.md) - Antigravity 内置编排器自动切换模型的机制本质，以及切换导致 Prompt Cache 清零的代价与对策。

# Capabilities & Maturity

* [Capabilities & Maturity](capabilities/) - Antigravity 核心特性的实机体验与成熟度评估。
* [双工对话成熟度实测](capabilities/duplex-conversation.md) - Antigravity 支持边执行边交互的双工对话机制，但当前成熟度有限及实操边界。

# Prompts & Templates

* [Prompts & Templates](prompts/) - 经实战沉淀的 Antigravity 调度提示词与工作流模板。
* [Swarm 模式项目总调度提示词](prompts/swarm-orchestrator.md) - 基于 Carbon high 总控、Neon xhigh 攻坚、Hydrogen xhigh 常规执行的 Swarm 多模型分级调度提示词。
