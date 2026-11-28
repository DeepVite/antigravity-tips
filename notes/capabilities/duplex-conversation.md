---
type: Capability Assessment
title: 双工对话成熟度实测
description: Antigravity 支持边执行边交互的双工对话机制，但当前成熟度有限及实操边界。
tags: [antigravity, duplex, interaction, maturity, capability]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-28T06:50:00Z" }
stale_after: "2027-02-28T00:00:00Z"
sources:
  - id: deepvite-duplex-obs
    resource: "Antigravity duplex conversation hands-on assessment by DeepVite (2026-11)"
    title: Antigravity 双工对话实测评价
    author: "human:DeepVite"
    last_modified: "2026-11-28T06:18:50Z"
---

# 结论速览

Antigravity 具备**双工对话**能力——支持在 Agent 执行任务的同时继续与其对话（一边执行、一边插话交互），但**目前整体成熟度有限**。[^deepvite-duplex-obs]

# 实操边界与建议

1. **不要把关键约束押注在「执行中途插话纠偏」上**：在涉及文件改写、批量命令或长链路重构前，尽量在首轮提示词把边界条件、目录范围与验收标准一次说清。
2. **重要纠偏优先等当前阶段停稳再发**：若执行方向已明显跑偏，宁可明确中断后重发清晰指令，避免双工并发插话引发上下文竞争或漏读。
3. **需要真正多线并行协作时，用多 Agent 而非单会话双工**：把并行子任务交给独立 worker 分头执行、主调度统筹收口，体验更可控，参见 [Swarm 模式项目总调度提示词](../prompts/swarm-orchestrator.md)。

[^deepvite-duplex-obs]: DeepVite 于 2026-11 对 Antigravity 双工对话（边执行边交互）实际体验的成熟度评估。
