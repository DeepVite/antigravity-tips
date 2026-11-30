---
type: Ecosystem Reference
title: Agy Powertools — Antigravity 2.0 原生界面增强插件
description: 开源的 Antigravity 2.0 无侵入原生增强插件（MIT），提供 12 语言界面汉化、上下文/缓存与双环额度监控、本地用量看板、会话分支与原位编辑、多账号与免 TUN 代理等能力。
tags: [antigravity, plugin, ecosystem, telemetry, ui-enhancement, reference]
status: stable
generated: { by: "antigravity/gemini-4-neon", at: "2026-11-30T16:04:00Z" }
stale_after: "2027-03-01T00:00:00Z"
sources:
  - id: agy-powertools-repo
    resource: "https://github.com/WhiteBr1ck/agy-powertools"
    title: WhiteBr1ck/agy-powertools GitHub Repository & README
    author: "human:WhiteBr1ck"
    last_modified: "2026-11-30T13:03:43Z"
---

# 项目简介

[**Agy Powertools**](https://github.com/WhiteBr1ck/agy-powertools)（MIT 开源，支持 Windows / macOS / Linux / WSL2）是一款面向 **Antigravity 2.0** 的原生界面增强插件。它通过本机调试接口挂载在客户端内部，只读解析本地 SQLite 与 JSONL 会话记录，**不修改客户端安装文件，也不打开外部网页**。[^agy-powertools-repo]

# 核心能力速览

- **上下文、缓存与双环额度监控**：在输入框旁实时展示上下文分类拆解、本步缓存复用、压缩次数、Orchestrator 分模型进度、吞吐速度折线图以及 `5 小时 + 周限额` 同心双环指示器。[^agy-powertools-repo]
- **本地用量看板与缓存异常标红**：左侧栏新增 `Powertools` 面板，合并桌面端与 `agy` CLI 用量，支持 53 周热力图、参考费用估算、短间隔异常掉缓存标红及多设备统计汇总（仅同步统计，不同步聊天正文）。结合本笔记本的 [Orchestrator 自动切模型与缓存清零](../pitfalls/orchestrator-cache-reset.md) 一起看，可直观排查缓存命中率波动。[^agy-powertools-repo]
- **12 种界面语言与排版效率**：支持简/繁中文等 12 种语言（不改动聊天正文与代码块，支持自定义词典热重载）、类 Codex 紧凑排版、工具调用阶段汇报，以及覆盖历史对话正文、代码块与终端命令的全文检索。[^agy-powertools-repo]
- **会话分支与原位编辑**：支持从任意历史回答无损分支出新会话（兼容含子智能体会话）、原位修改已发消息重发、拖拽大文件转引用与文件右键行号跳转。[^agy-powertools-repo]
- **进阶可选增强（默认关闭）**：基于系统凭据管理器本地隔离的多账号切换、免 TUN 独立代理（HTTP/SOCKS5 自动检测与连通性测试）、SSH 远端 / WSL2 免服务端读取，以及实验性 AI 功能（通过 MCP 将本地任务委派给本机 Codex 或自定义供应商子智能体、思维过程双语翻译、Tab 意图预测等）。[^agy-powertools-repo]

# 安装方式与参考

依赖 Antigravity 客户端（已启动过一次）与本机 Node.js `>= 22.13`（未安装时自动使用客户端自带的 `agy-node`，无需 `npm install` 或管理员权限）：[^agy-powertools-repo]

- **Agent 自动安装（推荐）**：直接让 Antigravity 阅读仓库 `README.md` 与 `docs/INSTALL_AGENT.md`，使用项目提供的统一安装器安装。[^agy-powertools-repo]
- **命令行安装**：从 Releases 下载解压或克隆仓库后，Windows 运行 `install.ps1`，macOS / Linux / WSL2 运行 `sh ./install.sh`。[^agy-powertools-repo]
- **配套速学**：若刚上手 Antigravity 原生命令体系，可先配合 [Antigravity 斜杠指令速查与选型指南](../guides/slash-commands.md) 使用。

[^agy-powertools-repo]: [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)（MIT License，截至 2026-11-30 主分支与 README 资料）
