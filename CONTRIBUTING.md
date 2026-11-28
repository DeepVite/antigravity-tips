# 参与共建（Contributing）

欢迎分享你在一线使用 **Google Antigravity** 时踩过的坑、机制逆向结论、特性成熟度实测和高效提示词！

本仓库定位为 **「纯笔记本 + Skill 导航」**，底层遵循完整 **OKF v0.3（Open Knowledge Format）** 规范（完整规范已内置在 [`references/OKF-SPEC.md`](references/OKF-SPEC.md)）。

---

## 两种参与方式

### 方式一：提交 PR（推荐，支持 AI 助手一键生成）

1. Fork 本仓库并克隆到本地。
2. **偷懒高效玩法**：如果你正在使用 Antigravity / Claude Code / Codex 等支持 Agent Skills 的工具，直接把本仓库目录作为工作区（或装好本 Skill），把你的实测经验丢给 AI，说一句：
   > 「按本仓库 `SKILL.md` 的 OKF v0.3 规范，把这条经验整理成新笔记，同步更新 `index.md`。」
3. 手动编写或 AI 生成后，在 `notes/` 对应分类目录下落盘（一概念一文件）：
   - `notes/pitfalls/`：`type: Pitfall`（踩坑、反直觉行为、机制逆向）
   - `notes/capabilities/`：`type: Capability Assessment`（特性实测、成熟度边界）
   - `notes/prompts/`：`type: Prompt Template`（实战提示词、调度模板）
   - 若现有分类装不下，可在 `notes/` 下新建主题目录并配一个**无 frontmatter** 的 `index.md`。
4. 同步更新所属目录的 `index.md` 和根 [`notes/index.md`](notes/index.md)（保留根 `index.md` 顶部元数据块）。
5. 提 Pull Request 到 `main`——GitHub Actions 会自动运行 **OKF v0.3 严格校验（`--strict --lint`）**，全绿即可等待审阅合并。

### 方式二：零门槛提 Issue 投稿

不想折腾 Git 或 YAML？直接点 **Issues → New issue**：

- **投稿新经验 / Prompt**：选 [「投稿一条 Antigravity 经验 / Prompt」](.github/ISSUE_TEMPLATE/submit-tip.yml)
- **反馈旧坑已修复 / 已过时**：选 [「反馈旧笔记已过时 / 官方已更新」](.github/ISSUE_TEMPLATE/report-stale.yml)

只要事实清楚，维护者（或社区协作者）会帮你整理进 `notes/` 并在 `sources[].author` 中署名你的 GitHub ID。

---

## 社区信任与复测闭环（OKF v0.3）

本库利用 OKF v0.3 的溯源与信任字段区分「社区投稿」和「同行复测」：

- **新投稿署名**：在 `sources[].author` 填你自己的 `"human:<你的GitHubID>"`；如果是 AI 帮整理的文案，`generated.by` 填 `<agent>/<version>`。
- **禁止自签 `verified`**：**新增或大幅改写正文时，不要替自己或他人填 `verified`**（OKF 规定 `verified` 代表独立核验）。
- **欢迎「1 行 PR」做复测背书**：当你实机复测了库里某条笔记（尤其已过 `stale_after` 的条目），可直接提 PR 在该文件 `verified` 列表追加一条 `{ by: "human:<你的GitHubID>", at: "YYYY-MM-DDTHH:MM:SSZ" }` 并顺延 `stale_after`；确认结论已失效则改为 `status: deprecated`（有新版则补 `superseded_by: /path/to/new.md`）并在 `notes/log.md` 追加一条生命周期记录。

---

## 内容红线（不予收录）

1. **只收一手实测或清晰可复现经验**：谢绝纯臆测、营销软文、搬运未经核实的二手传闻。
2. **严禁敏感与灰色内容**：禁止提交个人 API Key / Token / 账号隐私、内网地址、以及任何绕过限制/破解补丁类内容。
3. **正文尽量克制精炼**：写清「触发条件 → 现象/结论 → 实战建议」，不把官方基础文档整段抄进笔记。

---

## 本地预检（可选）

提交 PR 后 CI 会自动校验；如果想在本地提前跑一遍（需先安装 [`ekar-is/okf-skills`](https://github.com/ekar-is/okf-skills)）：

```bash
uv run <okf-skills>/skills/validate/scripts/okf_validate.py notes --strict --lint
```
