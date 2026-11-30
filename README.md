# antigravity-tips

[![Validate OKF v0.3](https://github.com/DeepVite/antigravity-tips/actions/workflows/validate-okf.yml/badge.svg)](https://github.com/DeepVite/antigravity-tips/actions/workflows/validate-okf.yml)
[![OKF v0.3](https://img.shields.io/badge/OKF-v0.3-6E56CF.svg)](references/OKF-SPEC.md)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

> **Google Antigravity 实战经验笔记本 + Agent Skill 导航层** —— 底层采用完整 **OKF v0.3（Open Knowledge Format）** 知识包格式，人可直接当 Markdown 笔记本读，AI Agent 可按需渐进式查阅、核验时效并持续追加新笔记。

## 定位与设计

- **本质是笔记本，Skill 只做导航**：[`SKILL.md`](SKILL.md) 保持精炼，仅负责入口路由、消费核验与追加笔记协议；所有一线实测经验、避坑结论与 Prompt 模板均沉淀在 [`notes/`](notes/) 目录。
- **完整 OKF v0.3 格式**：每篇笔记一题一文，自带 `type` / `status` / `generated` / `verified` / `stale_after`（复测闹钟）与 `sources` 溯源脚注，适合持续演进的 AI 工具实测记录（避免旧坑过时误导）。
- **离线自包含 OKF 规范**：仓库内置完整官方 OKF v0.3 规范原文（[`references/OKF-SPEC.md`](references/OKF-SPEC.md)），无需额外安装 OKF 插件也能照规范读写笔记。

## 目录结构

```text
antigravity-tips/
├── SKILL.md                             # Agent Skill 导航入口与记笔记协议
├── README.md                            # 仓库说明
├── LICENSE                              # Apache-2.0
├── references/
│   ├── OKF-SPEC.md                      # 官方 OKF v0.3 规范原文（内置）
│   └── OKF-LICENSE.md                   # OKF 规范 Apache-2.0 协议
├── guides/
│   └── antigravity-commands-guide.html  # 零依赖离线交互式 `/` 指令速学网页
└── notes/                               # OKF v0.3 知识包根目录
    ├── index.md                         # 总索引（含 okf_version: "0.3" 与包元数据）
    ├── log.md                           # ISO 日期生命周期日志
    ├── pitfalls/                        # 机制逆向与避坑
    │   ├── index.md
    │   ├── subagent-model-mapping.md    # Subagent 模型档位映射大坑
    │   └── orchestrator-cache-reset.md  # Orchestrator 自动切模型与缓存清零
    ├── capabilities/                    # 特性实测与成熟度评估
    │   ├── index.md
    │   └── duplex-conversation.md       # 双工对话能力与成熟度实测
    ├── prompts/                         # 实战提示词与调度模板
    │   ├── index.md
    │   └── swarm-orchestrator.md        # Swarm 模式总调度提示词（三档模型分工）
    ├── guides/                          # 指令选型与速学手册
    │   ├── index.md
    │   └── slash-commands.md            # `/` 斜杠指令速查与通俗选型指南
    └── ecosystem/                       # 社区开源插件与生态资料引用
        ├── index.md
        └── agy-powertools.md            # Agy Powertools（Antigravity 2.0 原生增强插件）
```

## 当前收录速览

| 分类 | 主题 | 一句话要点 |
|---|---|---|
| 速学指南 | [Antigravity 斜杠指令速查与选型指南](notes/guides/slash-commands.md)（[交互式离线 HTML](guides/antigravity-commands-guide.html)） | 深用 `/boost` · 广用 `/swarm`（随时对接经理）· 批用 `/run-workflow`（Python 流水线）· 巨用 `/teamwork`（甩手甲方），附 49 条指令交互速查与 42 题四学段刷题 |
| 生态参考 | [Agy Powertools — Antigravity 2.0 原生界面增强插件](notes/ecosystem/agy-powertools.md) | 引用 [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)（MIT）：无侵入挂载实现 12 语言汉化、上下文/缓存与双环额度监控、本地用量看板、会话分支与原位编辑等 |
| 避坑 / 机制 | [Subagent 模型档位映射大坑](notes/pitfalls/subagent-model-mapping.md) | 显式请求 `pro` 固定映射 `gemini-4-hydrogen-xhigh`；Neon 会话要求高阶 subagent 反而会降级 |
| 避坑 / 机制 | [Orchestrator 自动切模型与缓存清零](notes/pitfalls/orchestrator-cache-reset.md) | 内置编排器自动切模型会导致提示词缓存（Prompt Cache）清零 |
| 特性实测 | [双工对话成熟度实测](notes/capabilities/duplex-conversation.md) | 支持边执行边对话，但当前成熟度有限，关键任务慎依赖中途插话 |
| 实战模板 | [Swarm 模式总调度提示词](notes/prompts/swarm-orchestrator.md) | Carbon high 总控 + Neon xhigh 啃硬骨头 + Hydrogen xhigh 中低难度，开箱即用 |

## 安装为 Agent Skill

本仓库根目录即为标准 Agent Skill，可安装到支持 Agent Skills 协议的任意工具（Antigravity、Claude Code、Codex、Cursor、ZCode 等）：

```bash
# 方式 1：GitHub CLI (gh >= 2.9x)
gh skill install DeepVite/antigravity-tips antigravity-tips

# 方式 2：skills.sh CLI
npx skills add DeepVite/antigravity-tips

# 方式 3：手动克隆后软链 / junction 到 ~/.agents/skills/antigravity-tips
git clone https://github.com/DeepVite/antigravity-tips.git
```

## OKF v0.3 规范与工具链

- **OKF 官方仓库（v0.3 规范源码）**：[open-knowledge-format/open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format)（Apache-2.0，本仓 [`references/OKF-SPEC.md`](references/OKF-SPEC.md) 同步自 commit `527e81a`）
- **OKF 校验与可视化工具链**：[ekar-is/okf-skills](https://github.com/ekar-is/okf-skills)（MIT，安装：`npx skills add ekar-is/okf-skills`）

安装 `okf-skills` 后，可直接对 `notes/` 做严格校验或生成交互式知识图谱：

```bash
# 严格校验 OKF v0.3 合规性 + 风格检查
uv run <okf-skills>/skills/validate/scripts/okf_validate.py notes --strict --lint

# 生成单文件交互式知识图谱（viz.html）
uv run <okf-skills>/skills/visualize/scripts/okf_visualize.py notes -o notes/viz.html \
  --title "Antigravity Tips" --link "https://github.com/DeepVite/antigravity-tips"
```

## 参与共建（Contributing）

欢迎社区一起沉淀 Antigravity 的一线实测经验、避坑发现与实战提示词！详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)：

- **直接提 PR**：Fork 后按 [`SKILL.md`](SKILL.md) 内的 OKF v0.3 模板新增或更新 `notes/`（也可直接让你的 AI 助手读取本仓 `SKILL.md` 自动写好）；PR 会由 GitHub Actions 自动执行 `--strict --lint` 校验。
- **零门槛提 Issue**：不想折腾 Git，可直接用 [投稿新经验模板](https://github.com/DeepVite/antigravity-tips/issues/new?template=submit-tip.yml) 或 [反馈旧笔记过时模板](https://github.com/DeepVite/antigravity-tips/issues/new?template=report-stale.yml) 提交。
- **同行复测背书**：实机验证已有笔记后，欢迎提 PR 在 `verified` 追加你的 `"human:<GitHubID>"` 签字并顺延 `stale_after`。

## 许可协议

- 本仓库原创内容采用 **Apache-2.0** 协议（见 [`LICENSE`](LICENSE)）。
- 内置的 [`references/OKF-SPEC.md`](references/OKF-SPEC.md) 来自 Open Knowledge Format 官方仓库，保留原始 **Apache-2.0** 协议（见 [`references/OKF-LICENSE.md`](references/OKF-LICENSE.md)）。
