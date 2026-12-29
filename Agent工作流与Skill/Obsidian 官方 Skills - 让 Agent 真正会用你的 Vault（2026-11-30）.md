---
title: Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault
date: 2026-11-30
tags:
  - Agent-Skills
  - Obsidian
  - 知识库
  - Claude-Code
  - Antigravity
source: https://github.com/obsidianmd/obsidian-skills
---

# Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault

Obsidian 官方出的 Agent Skills（`obsidianmd/obsidian-skills`，MIT 开源，5.5 万 stars），教 Agent 按 Obsidian 的规矩用 Vault：Obsidian 风格 Markdown、[[双链]]、Bases、JSON Canvas。2026-11-29 那周 GitHub Trending 上榜，本周主题就是“Skills 成了新的插件”。

对你最直接的用处：你现在 Vault 里的笔记都是 Muse 按 Obsidian 格式生成的，装上这套 Skill 之后，Agent 自己整理、汇总、生成 Bases 视图、改 Canvas 时不再乱写格式。

## 包含的 7 个 Skill

| Skill | 干什么用 |
| --- | --- |
| obsidian-markdown | 写 Obsidian 风格 Markdown：wikilinks、embeds、callouts、properties |
| obsidian-bases | 建/改 `.base` 文件：视图、筛选、公式、汇总 |
| json-canvas | 建/改 `.canvas` 文件：节点、连线、分组 |
| obsidian-cli | 用 Obsidian CLI 操作 Vault（含插件和主题开发） |
| obsidian-headless | 不开桌面端，用命令行同步和发布 Vault |
| defuddle | 从网页提取干净 Markdown，去杂质省 token |
| knap | 用 JSON/CSV 数据批量渲染 Markdown 模板 |

## 怎么装（按你用的工具选一种）

Claude Code CLI：

```bash
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

以后更新：`claude plugin update obsidian@obsidian-skills`

Antigravity CLI：

```bash
agy plugin install https://github.com/obsidianmd/obsidian-skills
```

其他 Agent（Copilot、OpenCode 等）：

```bash
npx skills add https://github.com/obsidianmd/obsidian-skills
```

手动装：把 `plugins/obsidian/skills/` 下的文件夹拷进 Agent 的 skills 目录。

ChatGPT / Cursor / Grok Bot / Kiro 也有官方插件目录入口，直接搜 Obsidian 安装即可。

## 具体怎么做

1. 装好后把 Agent 指到你的 Vault 目录（就是 GitHub 上的 `bingooyong/bingoo-ai-vault` 对应的本地 Vault）。
2. 直接提需求，不用教格式，例如：“把本周的 AI 简报笔记汇总成一个 Bases 视图，按主题筛选”或“把这篇笔记的关键概念画成一张 Canvas”。
3. Agent 会自己调用对应的 Skill：写笔记走 obsidian-markdown，Bases 走 obsidian-bases，Canvas 走 json-canvas。
4. 批量生成笔记时可以用 knap：先准备一份 JSON/CSV 数据，一次渲染多篇。

## 坑

- **别贪多，别全装**：一次装太多 Skills 会挤占上下文。参考 [[Google deep-research Skill - 16 行研究协议与 Skills 装载避坑（2026-11-29）]] 的做法——按项目软链、只留当下要用的 30–40 个。Obsidian 这 7 个里，日常只留 obsidian-markdown 和 obsidian-bases 就够，Canvas 和 CLI 需要时再开。
- **Muse 云端用不了 obsidian-cli**：README 明确写了，Muse 跑在 Meta 云端，`obsidian-cli` 这个 Skill 不工作；用 Obsidian Headless 的话要在 Meta 云端登录并同步 Vault。
- **官方出品不等于零成本**：Skills 本身是 Markdown 规则文件，加载进上下文也要占 token；只在整理 Vault 的会话里装，写代码的会话别装。

## 相关

- [[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]
- [[Google deep-research Skill - 16 行研究协议与 Skills 装载避坑（2026-11-29）]]
- [[Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）]]
