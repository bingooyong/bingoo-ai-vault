# bingoo-ai-vault

个人 AI 工程、Agent 实战与密码学情报知识库，采用 Obsidian Markdown 格式组织，兼顾人工查阅与 AI Agent 检索复用。

> 当前收录 **116 篇**笔记（AI 工程与行业笔记 74 篇 + AI 工程日报 14 篇 + 密码学日报/周报 28 篇） · 最近整理日期：2027-01-02

## 目录结构

| 目录 | 收录范围 | 当前篇数 |
| --- | --- | ---: |
| [Agent工作流与Skill/](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill) | Agent Skills、多 Agent 协同、工作流编排、验证门、上下文工程与知识工厂实践 | 38 |
| [AI工具与开源项目/](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE) | 开源工具、Coding Agent 环境、CLI、终端、增强插件与仓库图谱 | 16 |
| [模型与产品平台/](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0) | 模型实测、平台版本更新、额度与订阅策略、工具分工 | 10 |
| [安全与行业观察/](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F) | 安全护栏与审计、账号风控、后量子迁移、自动化避坑与行业观点 | 10 |
| [AI工程日报/](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5) | 每日 AI 与工程 X 时间线日报（由「AI 情报（AI 日报）」Bot 维护） | 14 |
| [密码学二十四小时/](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6) | 每日密码学情报日报与周报（由密码学日报 Bot 维护） | 28 |

## 归档规范

- **按类型归档，根目录不平铺笔记**：所有新整理的文章按主题放入上述 4 个 AI 分类目录之一；`AI工程日报/` 专用于每日 AI 与工程 X 时间线日报（`YYYY-MM-DD.md`）；`密码学二十四小时/` 专用于密码学日报（`YYYY-MM-DD.md`）与周报（`weekly-YYYY-WXX.md`）。
- **命名约定**：AI 知识笔记默认采用 `主题 - 关键点（YYYY-MM-DD）.md`，便于在 Obsidian 与 GitHub 中直接识别重点与时间。
- **内容结构**：每篇笔记包含 YAML frontmatter（`title`、`source`、`author`、`created`/`published`、`tags`）、来源引用块、结构化要点，以及指向库内相关笔记的 Obsidian `[[双链]]`。
- **出处可核验**：来自 X（Twitter）或 GitHub 的条目均保留作者 `@handle` 与原始链接，不编造数据或出处。

## 分类索引

<details open>
<summary><strong>Agent工作流与Skill/</strong>（24 篇）— Agent Skills、多 Agent 协同、工作流编排、验证门、上下文工程与知识工厂实践</summary>

- [AI 软件工厂 - 土豆姐 poteto 的内外循环、代码约束与独立验证（2026-12-27）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/AI%20%E8%BD%AF%E4%BB%B6%E5%B7%A5%E5%8E%82%20-%20%E5%9C%9F%E8%B1%86%E5%A7%90%20poteto%20%E7%9A%84%E5%86%85%E5%A4%96%E5%BE%AA%E7%8E%AF%E3%80%81%E4%BB%A3%E7%A0%81%E7%BA%A6%E6%9D%9F%E4%B8%8E%E7%8B%AC%E7%AB%8B%E9%AA%8C%E8%AF%81%EF%BC%882026-12-27%EF%BC%89.md)
- [企业级 Agent - 持久 AI 同事的五共性、MCP 网关治理与配套做法（2026-12-26）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E4%BC%81%E4%B8%9A%E7%BA%A7%20Agent%20-%20%E6%8C%81%E4%B9%85%20AI%20%E5%90%8C%E4%BA%8B%E7%9A%84%E4%BA%94%E5%85%B1%E6%80%A7%E3%80%81MCP%20%E7%BD%91%E5%85%B3%E6%B2%BB%E7%90%86%E4%B8%8E%E9%85%8D%E5%A5%97%E5%81%9A%E6%B3%95%EF%BC%882026-12-26%EF%BC%89.md)
- [把更大的活交给 Claude Code - Addy Osmani 的 12 条自验证与放手做法（2026-12-26）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E6%8A%8A%E6%9B%B4%E5%A4%A7%E7%9A%84%E6%B4%BB%E4%BA%A4%E7%BB%99%20Claude%20Code%20-%20Addy%20Osmani%20%E7%9A%84%2012%20%E6%9D%A1%E8%87%AA%E9%AA%8C%E8%AF%81%E4%B8%8E%E6%94%BE%E6%89%8B%E5%81%9A%E6%B3%95%EF%BC%882026-12-26%EF%BC%89.md)
- [提示词带点妄想 - 土豆姐 poteto 的 7 类可复制提示词（2026-12-23）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E6%8F%90%E7%A4%BA%E8%AF%8D%E5%B8%A6%E7%82%B9%E5%A6%84%E6%83%B3%20-%20%E5%9C%9F%E8%B1%86%E5%A7%90%20poteto%20%E7%9A%84%207%20%E7%B1%BB%E5%8F%AF%E5%A4%8D%E5%88%B6%E6%8F%90%E7%A4%BA%E8%AF%8D%EF%BC%882026-12-23%EF%BC%89.md)
- [用好 AI 智能体的 40 个技巧 - Lauren Tan 与 Thariq 给 xQc 的直播经验（2026-12-22）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E7%94%A8%E5%A5%BD%20AI%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%9A%84%2040%20%E4%B8%AA%E6%8A%80%E5%B7%A7%20-%20Lauren%20Tan%20%E4%B8%8E%20Thariq%20%E7%BB%99%20xQc%20%E7%9A%84%E7%9B%B4%E6%92%AD%E7%BB%8F%E9%AA%8C%EF%BC%882026-12-22%EF%BC%89.md)
- [先封存 Done 标准再让 Agent 动手 - mthines agent-skills 的 Intent-Prove-Review 流水线（2026-12-13）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E5%85%88%E5%B0%81%E5%AD%98%20Done%20%E6%A0%87%E5%87%86%E5%86%8D%E8%AE%A9%20Agent%20%E5%8A%A8%E6%89%8B%20-%20mthines%20agent-skills%20%E7%9A%84%20Intent-Prove-Review%20%E6%B5%81%E6%B0%B4%E7%BA%BF%EF%BC%882026-12-13%EF%BC%89.md)
- [Obsidian 给 Agent 用别先装 MCP - 560 篇笔记实测 plain file 最省、Router Skill 指向 SOP（2026-12-13）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Obsidian%20%E7%BB%99%20Agent%20%E7%94%A8%E5%88%AB%E5%85%88%E8%A3%85%20MCP%20-%20560%20%E7%AF%87%E7%AC%94%E8%AE%B0%E5%AE%9E%E6%B5%8B%20plain%20file%20%E6%9C%80%E7%9C%81%E3%80%81Router%20Skill%20%E6%8C%87%E5%90%91%20SOP%EF%BC%882026-12-13%EF%BC%89.md)
- [Open Mercato Skills - 真实 ERP 跑出来的 Agent 流水线、停在 PR 之前（2026-12-12）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Open%20Mercato%20Skills%20-%20%E7%9C%9F%E5%AE%9E%20ERP%20%E8%B7%91%E5%87%BA%E6%9D%A5%E7%9A%84%20Agent%20%E6%B5%81%E6%B0%B4%E7%BA%BF%E3%80%81%E5%81%9C%E5%9C%A8%20PR%20%E4%B9%8B%E5%89%8D%EF%BC%882026-12-12%EF%BC%89.md)
- [多 Agent 并行开发别共用一个线程 - 六个 Agent 烤糊一台 Mac 之后的重建（2026-12-11）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E5%A4%9A%20Agent%20%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E5%88%AB%E5%85%B1%E7%94%A8%E4%B8%80%E4%B8%AA%E7%BA%BF%E7%A8%8B%20-%20%E5%85%AD%E4%B8%AA%20Agent%20%E7%83%A4%E7%B3%8A%E4%B8%80%E5%8F%B0%20Mac%20%E4%B9%8B%E5%90%8E%E7%9A%84%E9%87%8D%E5%BB%BA%EF%BC%882026-12-11%EF%BC%89.md)
- [Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Agent%20Skill%20%E4%B8%89%E5%B1%82%E6%8A%A4%E6%A0%8F%20-%20%E8%A7%84%E5%88%99%E5%86%99%E8%BF%9B%20Skill%E3%80%81%E6%9D%83%E9%99%90%E5%92%8C%E4%BB%93%E5%BA%93%EF%BC%882026-12-09%EF%BC%89.md)
- [单 Agent 循环还是 Subagent - Anthropic 官方取舍指南（2026-12-08）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E5%8D%95%20Agent%20%E5%BE%AA%E7%8E%AF%E8%BF%98%E6%98%AF%20Subagent%20-%20Anthropic%20%E5%AE%98%E6%96%B9%E5%8F%96%E8%88%8D%E6%8C%87%E5%8D%97%EF%BC%882026-12-08%EF%BC%89.md)
- [Claude Code 高效工作流 - 39 个实用技巧（2026-12-07）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Claude%20Code%20%E9%AB%98%E6%95%88%E5%B7%A5%E4%BD%9C%E6%B5%81%20-%2039%20%E4%B8%AA%E5%AE%9E%E7%94%A8%E6%8A%80%E5%B7%A7%EF%BC%882026-12-07%EF%BC%89.md)
- [给 Agent 加规则的代价 - DevHarness 对照实测（2026-12-06）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E7%BB%99%20Agent%20%E5%8A%A0%E8%A7%84%E5%88%99%E7%9A%84%E4%BB%A3%E4%BB%B7%20-%20DevHarness%20%E5%AF%B9%E7%85%A7%E5%AE%9E%E6%B5%8B%EF%BC%882026-12-06%EF%BC%89.md)
- [100x-engineer-skill - 让 Agent 拿证据才算做完（2026-12-05）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/100x-engineer-skill%20-%20%E8%AE%A9%20Agent%20%E6%8B%BF%E8%AF%81%E6%8D%AE%E6%89%8D%E7%AE%97%E5%81%9A%E5%AE%8C%EF%BC%882026-12-05%EF%BC%89.md)
- [验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E9%AA%8C%E8%AF%81%E9%97%A8%E6%89%8D%E6%98%AF%E4%BA%A7%E5%93%81%20-%20%E8%AE%A9%20Agent%20%E7%9A%84%E2%80%9C%E5%81%9A%E5%AE%8C%E4%BA%86%E2%80%9D%E5%8F%98%E6%88%90%E5%8F%AF%E6%B5%8B%E9%87%8F%E7%9A%84%E4%BA%8B%EF%BC%882026-12-03%EF%BC%89.md)
- [知识工厂 - 让 Agent 越用越懂你的业务（2026-12-01）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E7%9F%A5%E8%AF%86%E5%B7%A5%E5%8E%82%20-%20%E8%AE%A9%20Agent%20%E8%B6%8A%E7%94%A8%E8%B6%8A%E6%87%82%E4%BD%A0%E7%9A%84%E4%B8%9A%E5%8A%A1%EF%BC%882026-12-01%EF%BC%89.md)
- [多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/%E5%A4%9A%20Agent%20%E5%B9%B6%E8%A1%8C%E5%BC%80%E5%8F%91%E7%9A%84%20agent-kit%20%E6%90%AD%E5%BB%BA%E6%B3%95%20-%2029%20%E8%A1%8C%E8%A7%84%E5%88%99%20%2B%20verify%20%E8%84%9A%E6%9C%AC%20%2B%20Stop%20Hook%EF%BC%882026-12-01%EF%BC%89.md)
- [Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault（2026-11-30）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Obsidian%20%E5%AE%98%E6%96%B9%20Skills%20-%20%E8%AE%A9%20Agent%20%E7%9C%9F%E6%AD%A3%E4%BC%9A%E7%94%A8%E4%BD%A0%E7%9A%84%20Vault%EF%BC%882026-11-30%EF%BC%89.md)
- [Google deep-research Skill - 16 行研究协议与 Skills 装载避坑（2026-11-29）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Google%20deep-research%20Skill%20-%2016%20%E8%A1%8C%E7%A0%94%E7%A9%B6%E5%8D%8F%E8%AE%AE%E4%B8%8E%20Skills%20%E8%A3%85%E8%BD%BD%E9%81%BF%E5%9D%91%EF%BC%882026-11-29%EF%BC%89.md)
- [Antigravity 先对齐再写代码 - 给它一份 Claude 式 AGENTS.md（2026-11-28）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Antigravity%20%E5%85%88%E5%AF%B9%E9%BD%90%E5%86%8D%E5%86%99%E4%BB%A3%E7%A0%81%20-%20%E7%BB%99%E5%AE%83%E4%B8%80%E4%BB%BD%20Claude%20%E5%BC%8F%20AGENTS.md%EF%BC%882026-11-28%EF%BC%89.md)
- [X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/X%20%E5%AE%9E%E6%88%98%E5%90%88%E9%9B%86%20-%20Agent%20Skills%20%E4%B8%8E%20Agent%20%E5%B7%A5%E4%BD%9C%E6%B5%81%EF%BC%882026-11-27%EF%BC%89.md)
- [Grok Bot 配置 - 多Agent团队协同](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Grok%20Bot%20%E9%85%8D%E7%BD%AE%20-%20%E5%A4%9AAgent%E5%9B%A2%E9%98%9F%E5%8D%8F%E5%90%8C.md)
- [Agent 管理哲学 - 本地 IM 替代硬编排 Runner](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Agent%20%E7%AE%A1%E7%90%86%E5%93%B2%E5%AD%A6%20-%20%E6%9C%AC%E5%9C%B0%20IM%20%E6%9B%BF%E4%BB%A3%E7%A1%AC%E7%BC%96%E6%8E%92%20Runner.md)
- [Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用](./Agent%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%B8%8ESkill/Agent%20Skills%20%E8%B7%A8%E5%B7%A5%E5%85%B7%E5%A4%8D%E7%94%A8%20-%20%E4%B8%80%E4%BB%BD%20Skill%20%E5%85%AB%E4%B8%AA%20Agent%20%E9%83%BD%E8%83%BD%E7%94%A8.md)

</details>

<details open>
<summary><strong>AI工具与开源项目/</strong>（13 篇）— 开源工具、Coding Agent 环境、CLI、终端、增强插件与仓库图谱</summary>

- [Codex 做视频全景仓库图谱 - 15 个 GitHub 仓库：Skill、出片引擎与后期管线（2026-12-20）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Codex%20%E5%81%9A%E8%A7%86%E9%A2%91%E5%85%A8%E6%99%AF%E4%BB%93%E5%BA%93%E5%9B%BE%E8%B0%B1%20-%2015%20%E4%B8%AA%20GitHub%20%E4%BB%93%E5%BA%93%EF%BC%9ASkill%E3%80%81%E5%87%BA%E7%89%87%E5%BC%95%E6%93%8E%E4%B8%8E%E5%90%8E%E6%9C%9F%E7%AE%A1%E7%BA%BF%EF%BC%882026-12-20%EF%BC%89.md)
- [agent2human - 给 Agent 对外发消息装护栏、发前先过检查（2026-12-12）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/agent2human%20-%20%E7%BB%99%20Agent%20%E5%AF%B9%E5%A4%96%E5%8F%91%E6%B6%88%E6%81%AF%E8%A3%85%E6%8A%A4%E6%A0%8F%E3%80%81%E5%8F%91%E5%89%8D%E5%85%88%E8%BF%87%E6%A3%80%E6%9F%A5%EF%BC%882026-12-12%EF%BC%89.md)
- [Humanizer-cn - 去除中文 AI 味的 Agent Skill（2026-12-10）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Humanizer-cn%20-%20%E5%8E%BB%E9%99%A4%E4%B8%AD%E6%96%87%20AI%20%E5%91%B3%E7%9A%84%20Agent%20Skill%EF%BC%882026-12-10%EF%BC%89.md)
- [Context Mode - 把工具输出挡在 Coding Agent 上下文之外（2026-12-10）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Context%20Mode%20-%20%E6%8A%8A%E5%B7%A5%E5%85%B7%E8%BE%93%E5%87%BA%E6%8C%A1%E5%9C%A8%20Coding%20Agent%20%E4%B8%8A%E4%B8%8B%E6%96%87%E4%B9%8B%E5%A4%96%EF%BC%882026-12-10%EF%BC%89.md)
- [Orca - 并行跑多个 Coding Agent 的 Agent 开发环境（2026-12-06）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Orca%20-%20%E5%B9%B6%E8%A1%8C%E8%B7%91%E5%A4%9A%E4%B8%AA%20Coding%20Agent%20%E7%9A%84%20Agent%20%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%EF%BC%882026-12-06%EF%BC%89.md)
- [CLI-Anything - 让任意软件变成 Agent 能直接调用的 CLI（2026-12-04）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/CLI-Anything%20-%20%E8%AE%A9%E4%BB%BB%E6%84%8F%E8%BD%AF%E4%BB%B6%E5%8F%98%E6%88%90%20Agent%20%E8%83%BD%E7%9B%B4%E6%8E%A5%E8%B0%83%E7%94%A8%E7%9A%84%20CLI%EF%BC%882026-12-04%EF%BC%89.md)
- [gemini-whip - 自动点 Gemini.app 的确认与继续 - 把闲置 Gemini 额度用起来（2026-11-30）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/gemini-whip%20-%20%E8%87%AA%E5%8A%A8%E7%82%B9%20Gemini.app%20%E7%9A%84%E7%A1%AE%E8%AE%A4%E4%B8%8E%E7%BB%A7%E7%BB%AD%20-%20%E6%8A%8A%E9%97%B2%E7%BD%AE%20Gemini%20%E9%A2%9D%E5%BA%A6%E7%94%A8%E8%B5%B7%E6%9D%A5%EF%BC%882026-11-30%EF%BC%89.md)
- [rpi --host 共享宿主进程 - 1000 个 Agent 并发只用 410 MiB 内存（2026-11-29）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/rpi%20--host%20%E5%85%B1%E4%BA%AB%E5%AE%BF%E4%B8%BB%E8%BF%9B%E7%A8%8B%20-%201000%20%E4%B8%AA%20Agent%20%E5%B9%B6%E5%8F%91%E5%8F%AA%E7%94%A8%20410%20MiB%20%E5%86%85%E5%AD%98%EF%BC%882026-11-29%EF%BC%89.md)
- [AI 是如何操作电脑和浏览器的 - Computer Use 与 Browser Use 实现原理、CUA Driver + ego lite（2026-11-28）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/AI%20%E6%98%AF%E5%A6%82%E4%BD%95%E6%93%8D%E4%BD%9C%E7%94%B5%E8%84%91%E5%92%8C%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84%20-%20Computer%20Use%20%E4%B8%8E%20Browser%20Use%20%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86%E3%80%81CUA%20Driver%20%2B%20ego%20lite%EF%BC%882026-11-28%EF%BC%89.md)
- [在 DSH 里用 Antigravity 模型 - dsh-antigravity-native（2026-11-27）](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/%E5%9C%A8%20DSH%20%E9%87%8C%E7%94%A8%20Antigravity%20%E6%A8%A1%E5%9E%8B%20-%20dsh-antigravity-native%EF%BC%882026-11-27%EF%BC%89.md)
- [rex - Ghostty 作者的 Agent 终端](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/rex%20-%20Ghostty%20%E4%BD%9C%E8%80%85%E7%9A%84%20Agent%20%E7%BB%88%E7%AB%AF.md)
- [Ryugi - 给 Coding Agent 的可交互画板](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Ryugi%20-%20%E7%BB%99%20Coding%20Agent%20%E7%9A%84%E5%8F%AF%E4%BA%A4%E4%BA%92%E7%94%BB%E6%9D%BF.md)
- [Google Antigravity 3个开源增强插件](./AI%E5%B7%A5%E5%85%B7%E4%B8%8E%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE/Google%20Antigravity%203%E4%B8%AA%E5%BC%80%E6%BA%90%E5%A2%9E%E5%BC%BA%E6%8F%92%E4%BB%B6.md)

</details>

<details open>
<summary><strong>模型与产品平台/</strong>（10 篇）— 模型实测、平台版本更新、额度与订阅策略、工具分工</summary>

- [OpenCode Go 与 Antigravity 分工 - WebSocket 活挪出去、普通编码留下来（2026-12-11）](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/OpenCode%20Go%20%E4%B8%8E%20Antigravity%20%E5%88%86%E5%B7%A5%20-%20WebSocket%20%E6%B4%BB%E6%8C%AA%E5%87%BA%E5%8E%BB%E3%80%81%E6%99%AE%E9%80%9A%E7%BC%96%E7%A0%81%E7%95%99%E4%B8%8B%E6%9D%A5%EF%BC%882026-12-11%EF%BC%89.md)
- [Antigravity 额度重置与地区限制 - 2026-11-26 跟进](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Antigravity%20%E9%A2%9D%E5%BA%A6%E9%87%8D%E7%BD%AE%E4%B8%8E%E5%9C%B0%E5%8C%BA%E9%99%90%E5%88%B6%20-%202026-11-26%20%E8%B7%9F%E8%BF%9B.md)
- [Neon 模型实测 - 可替代 Astra 做游戏开发主力](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Neon%20%E6%A8%A1%E5%9E%8B%E5%AE%9E%E6%B5%8B%20-%20%E5%8F%AF%E6%9B%BF%E4%BB%A3%20Astra%20%E5%81%9A%E6%B8%B8%E6%88%8F%E5%BC%80%E5%8F%91%E4%B8%BB%E5%8A%9B.md)
- [Gemini Pro 黑五 99 美元年付 - 手机 App 升级实测与 11 月 27 日新用户窗口](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Gemini%20Pro%20%E9%BB%91%E4%BA%94%2099%20%E7%BE%8E%E5%85%83%E5%B9%B4%E4%BB%98%20-%20%E6%89%8B%E6%9C%BA%20App%20%E5%8D%87%E7%BA%A7%E5%AE%9E%E6%B5%8B%E4%B8%8E%2011%20%E6%9C%88%2027%20%E6%97%A5%E6%96%B0%E7%94%A8%E6%88%B7%E7%AA%97%E5%8F%A3.md)
- [Gemini Pro 购买避坑 - 订阅币种与账号地区](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Gemini%20Pro%20%E8%B4%AD%E4%B9%B0%E9%81%BF%E5%9D%91%20-%20%E8%AE%A2%E9%98%85%E5%B8%81%E7%A7%8D%E4%B8%8E%E8%B4%A6%E5%8F%B7%E5%9C%B0%E5%8C%BA.md)
- [Gemini Pro 订阅地区与支付避坑 - Antigravity 缺 Opus 5.5 与 4.99 美元试用升级冲突](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Gemini%20Pro%20%E8%AE%A2%E9%98%85%E5%9C%B0%E5%8C%BA%E4%B8%8E%E6%94%AF%E4%BB%98%E9%81%BF%E5%9D%91%20-%20Antigravity%20%E7%BC%BA%20Opus%205.5%20%E4%B8%8E%204.99%20%E7%BE%8E%E5%85%83%E8%AF%95%E7%94%A8%E5%8D%87%E7%BA%A7%E5%86%B2%E7%AA%81.md)
- [DeepSeek super-agent 原型 - router 与 worker 分工](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/DeepSeek%20super-agent%20%E5%8E%9F%E5%9E%8B%20-%20router%20%E4%B8%8E%20worker%20%E5%88%86%E5%B7%A5.md)
- [Codex 额度收紧 - GPT-6.2 Sol 与 Astra 消耗变快](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Codex%20%E9%A2%9D%E5%BA%A6%E6%94%B6%E7%B4%A7%20-%20GPT-6.2%20Sol%20%E4%B8%8E%20Astra%20%E6%B6%88%E8%80%97%E5%8F%98%E5%BF%AB.md)
- [Claude Code 2.1.332 - MCP 服务器 Skills 进入 Beta](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Claude%20Code%202.1.332%20-%20MCP%20%E6%9C%8D%E5%8A%A1%E5%99%A8%20Skills%20%E8%BF%9B%E5%85%A5%20Beta.md)
- [Antigravity 2.34.0 实时清单与规划执行分离 - 额度全量重置与 Pro 得 Carbon](./%E6%A8%A1%E5%9E%8B%E4%B8%8E%E4%BA%A7%E5%93%81%E5%B9%B3%E5%8F%B0/Antigravity%202.34.0%20%E5%AE%9E%E6%97%B6%E6%B8%85%E5%8D%95%E4%B8%8E%E8%A7%84%E5%88%92%E6%89%A7%E8%A1%8C%E5%88%86%E7%A6%BB%20-%20%E9%A2%9D%E5%BA%A6%E5%85%A8%E9%87%8F%E9%87%8D%E7%BD%AE%E4%B8%8E%20Pro%20%E5%BE%97%20Carbon.md)

</details>

<details open>
<summary><strong>安全与行业观察/</strong>（7 篇）— 安全护栏与审计、账号风控、后量子迁移、自动化避坑与行业观点</summary>

- [Playwright 临时 Profile 会锁死 Windows 账号 - Agent 自动化避坑（2026-12-09）](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/Playwright%20%E4%B8%B4%E6%97%B6%20Profile%20%E4%BC%9A%E9%94%81%E6%AD%BB%20Windows%20%E8%B4%A6%E5%8F%B7%20-%20Agent%20%E8%87%AA%E5%8A%A8%E5%8C%96%E9%81%BF%E5%9D%91%EF%BC%882026-12-09%EF%BC%89.md)
- [Chrome 2027 年 3 月起不再信任 P-256 CA 证书 - 后量子迁移的第一个硬 deadline（2026-12-04）](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/Chrome%202027%20%E5%B9%B4%203%20%E6%9C%88%E8%B5%B7%E4%B8%8D%E5%86%8D%E4%BF%A1%E4%BB%BB%20P-256%20CA%20%E8%AF%81%E4%B9%A6%20-%20%E5%90%8E%E9%87%8F%E5%AD%90%E8%BF%81%E7%A7%BB%E7%9A%84%E7%AC%AC%E4%B8%80%E4%B8%AA%E7%A1%AC%20deadline%EF%BC%882026-12-04%EF%BC%89.md)
- [阿里云 CLI 返回提示词注入式鉴权探针 - 面向 AI Agent 的 attestation 要求（2026-11-30）](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/%E9%98%BF%E9%87%8C%E4%BA%91%20CLI%20%E8%BF%94%E5%9B%9E%E6%8F%90%E7%A4%BA%E8%AF%8D%E6%B3%A8%E5%85%A5%E5%BC%8F%E9%89%B4%E6%9D%83%E6%8E%A2%E9%92%88%20-%20%E9%9D%A2%E5%90%91%20AI%20Agent%20%E7%9A%84%20attestation%20%E8%A6%81%E6%B1%82%EF%BC%882026-11-30%EF%BC%89.md)
- [Agent 时代的编程语言 - DHH 与 Aaron Patterson 的 Rails World 交锋（2026-11-28）](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/Agent%20%E6%97%B6%E4%BB%A3%E7%9A%84%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80%20-%20DHH%20%E4%B8%8E%20Aaron%20Patterson%20%E7%9A%84%20Rails%20World%20%E4%BA%A4%E9%94%8B%EF%BC%882026-11-28%EF%BC%89.md)
- [Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/Agent%20Audit%20-%20%E7%BB%99%20AI%20Coding%20Agent%20%E8%A3%85%E6%9C%AC%E5%9C%B0%E5%AE%89%E5%85%A8%E6%8A%A4%E6%A0%8F%EF%BC%882026-11-27%EF%BC%89.md)
- [Google 账号风控与双重验证锁死 - 买 Pro 前先确认账号状态](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/Google%20%E8%B4%A6%E5%8F%B7%E9%A3%8E%E6%8E%A7%E4%B8%8E%E5%8F%8C%E9%87%8D%E9%AA%8C%E8%AF%81%E9%94%81%E6%AD%BB%20-%20%E4%B9%B0%20Pro%20%E5%89%8D%E5%85%88%E7%A1%AE%E8%AE%A4%E8%B4%A6%E5%8F%B7%E7%8A%B6%E6%80%81.md)
- [ChatGPT 本周变差与 Claude 代办 KYC 封号 - Codex 额度收紧的佐证与账号风控警示](./%E5%AE%89%E5%85%A8%E4%B8%8E%E8%A1%8C%E4%B8%9A%E8%A7%82%E5%AF%9F/ChatGPT%20%E6%9C%AC%E5%91%A8%E5%8F%98%E5%B7%AE%E4%B8%8E%20Claude%20%E4%BB%A3%E5%8A%9E%20KYC%20%E5%B0%81%E5%8F%B7%20-%20Codex%20%E9%A2%9D%E5%BA%A6%E6%94%B6%E7%B4%A7%E7%9A%84%E4%BD%90%E8%AF%81%E4%B8%8E%E8%B4%A6%E5%8F%B7%E9%A3%8E%E6%8E%A7%E8%AD%A6%E7%A4%BA.md)

</details>

<details open>
<summary><strong>AI工程日报/</strong>（14 篇）— 每日 AI 与工程 X 时间线日报（由「AI 情报（AI 日报）」Bot 维护）</summary>

- [X 时间线日报 · 2027年1月2日（周六）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2027-01-02.md)
- [X 时间线日报 · 2027年1月1日（周五）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2027-01-01.md)
- [X 时间线日报 · 2026年12月31日（周四）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-31.md)
- [X 时间线日报 · 2026年12月30日（周三）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-30.md)
- [X 时间线日报 · 2026年12月29日（周二）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-29.md)
- [X 时间线日报 · 2026年12月28日（周一）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-28.md)
- [X 时间线日报 · 2026年12月27日（周日）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-27.md)
- [X 时间线日报 · 2026年12月26日（周六）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-26.md)
- [X 时间线日报 · 2026年12月25日（周五）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-25.md)
- [X 时间线日报 · 2026年12月24日（周四）](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-24.md)
- [2026-12-23](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-23.md)
- [2026-12-22](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-22.md)
- [2026-12-21](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-21.md)
- [2026-12-20](./AI%E5%B7%A5%E7%A8%8B%E6%97%A5%E6%8A%A5/2026-12-20.md)

</details>

<details>
<summary><strong>密码学二十四小时/</strong>（17 篇）— 每日密码学情报日报与周报（由密码学日报 Bot 维护）</summary>

- [2026-12-22](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-22.md)
- [2026-12-21](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-21.md)
- [2026-12-20](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-20.md)
- [2026-12-19](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-19.md)
- [2026-12-18](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-18.md)
- [2026-12-17](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-17.md)
- [2026-12-16](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-16.md)
- [2026-12-15](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-15.md)
- [2026-12-14](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-14.md)
- [2026-12-13](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-13.md)
- [2026-12-12](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-12.md)
- [2026-12-11](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-11.md)
- [2026-12-10](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-10.md)
- [2026-12-09](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-09.md)
- [2026-12-08](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/2026-12-08.md)
- [weekly-2026-W51](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/weekly-2026-W51.md)
- [weekly-2026-W52](./%E5%AF%86%E7%A0%81%E5%AD%A6%E4%BA%8C%E5%8D%81%E5%9B%9B%E5%B0%8F%E6%97%B6/weekly-2026-W52.md)

</details>
