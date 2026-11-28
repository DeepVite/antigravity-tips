---
type: Pitfall
title: Orchestrator 自动切模型与缓存清零
description: Antigravity 内置编排器自动切换模型的机制本质，以及切换导致 Prompt Cache 清零的代价与对策。
tags: [antigravity, orchestrator, prompt-cache, model-switching, cost]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-28T06:50:00Z" }
stale_after: "2027-02-28T00:00:00Z"
sources:
  - id: deepvite-orchestrator-note
    resource: "Antigravity Orchestrator model-switching and cache observation by DeepVite (2026-11)"
    title: Antigravity Orchestrator 实测总结
    author: "human:DeepVite"
    last_modified: "2026-11-28T06:18:50Z"
---

# 一句话本质

**Antigravity 的 Orchestrator 本质上是内置了一个模型编排器：运行过程中 Agent 会自动切换不同模型；核心坏处是每次切模型都会导致提示词缓存（Prompt Cache）清零。**[^deepvite-orchestrator-note]

# 代价拆解

提示词缓存通常绑定在特定底层模型实例及其前缀状态上。当内置编排器在同一条长对话里来回切换模型时：[^deepvite-orchestrator-note]

- **缓存失效（Cache Miss）**：历史对话上下文无法复用上一轮的 KV Cache，必须整段重新预填充（prefill）；
- **成本与延迟双增**：上下文越长，切一次模型带来的首字延迟（TTFT）和 token/额度消耗放大越明显；
- **行为波动**：同一会话中途换模型，风格和推理深度也可能发生跳变。

# 实战建议

1. **长上下文连续任务尽量锁定单一模型**：避免在已经堆积了大量上下文的单会话中频繁触发切模型。
2. **用独立上下文换取模型分层**：真正需要「强模型规划 + 中/快模型干活」时，不要指望单会话来回切模型省成本，而是把子任务显式拆给独立 worker（各自维护独立上下文与缓存），参见 [Swarm 模式项目总调度提示词](../prompts/swarm-orchestrator.md)；若使用普通 subagent，务必避开 [Subagent 模型档位映射大坑](subagent-model-mapping.md)。
3. **按阶段开新会话**：大任务阶段切换时（如调研结束转入编码），沉淀简要结论后开新会话再换模型，避免把旧会话几万 token 的历史拖进新模型重算。

[^deepvite-orchestrator-note]: DeepVite 于 2026-11 对 Antigravity Orchestrator 自动切模型与缓存失效现象的一线总结。
