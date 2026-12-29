---
title: Obsidian 笔记先分所有权再让 Agent 动 - kriscard Skills 的 Inbox、Atomic 与 MOC 分工
date: 2026-12-17
tags:
  - ai/agent-skills
  - obsidian
  - 知识库
  - 工作流
source: https://github.com/kriscard/Skills
---

# Obsidian 笔记先分所有权再让 Agent 动

> 一句话：别让 Agent 对整个 Vault 一视同仁地改。先分清哪类笔记它能直接写、哪类只能提草稿、哪类必须经人批准，再谈自动化。

## 来源与可信度

- kriscard/Skills，2026-12-16 更新，MIT，16 stars。作者自用的 Agent Skills 合集，按开发、Obsidian、写作、效率、学习分域；未安装实测，以下是读 README 后的提炼。
- 安装：`npx skills@latest add kriscard/Skills -g`；显式工作流可按名调用，如 `/close-day`、`/standup`。
- 坑：仓库说明 `code-review` 已替代旧的 `review` / `pr-review`，且若已有别的合集提供同名 Skill，要先定唯一 owner，不要静默覆盖。整包全局安装前先查同名冲突。

## 值得抄的 Obsidian 分工

| Skill | 做什么 | 所有权信号 |
|---|---|---|
| `vault` | 先加载 Vault 的实时 schema、所有权和安全操作上下文 | 动手前先读规矩，不凭记忆猜结构 |
| `create-note` | 分别建 Inbox 捕获、human-owned Atomic Note 草稿、经批准的可复用 Knowledge | 三类笔记三种权限：捕获可直写，原子笔记是人的，知识沉淀要批准 |
| `process-inbox` | 把 Inbox 笔记分流到 PARA 去向，带 approval | 分流是提议，不是自动搬家 |
| `atomic-note-to-moc` | 把原子笔记归入 Base 支撑的 MOC，并建议有意义的双链 | 归类和链接先建议，人确认后落地 |
| `ingest` | 把来源综合进 LLM Wiki，并另给一份个人 Atomic Note 草稿 | 外部来源的综合与个人观点分开存 |
| `close-day` / `weekly-review` | 复盘当天/当周日志，提议原子笔记和下一步行动 | 复盘产出的是候选，不是既定结论 |
| `vault-audit` | 审计 PARA/Atomic 混合组织、链接、元数据和统计 | 定期体检，而不是边写边乱改 |

## 套到自己的 Vault

1. **先写一张所有权表**：Inbox/剪藏（Agent 可直写）、日报与简报笔记（Agent 写、人验收）、个人观点与决策（人写，Agent 只提草稿）、MOC/索引（Agent 提议归类，人确认）。
2. **分流带批准**：Agent 批量整理 Inbox 时先输出「拟去向 + 理由」清单，批准后再移动；不要直接重命名或搬文件，双链会断。
3. **来源与观点分开**：`ingest` 的做法可直接借——外部材料综合成一篇带来源的笔记，自己的判断另起草稿，避免把网友个案写成自己的结论。
4. **复盘只产候选**：日终/周终让 Agent 提原子笔记候选和下一步，人挑完再入库，和 [[先封存 Done 标准再让 Agent 动手 - mthines agent-skills 的 Intent-Prove-Review 流水线（2026-12-13）]] 的先封存标准是同一思路。
5. **公开 Vault 额外一条**：本库是公开仓库，`ingest` / `close-day` 若接入会议、日志等私人来源，必须先脱敏再进库，私人原始材料不进公开 Vault。

## 相关

- [[Obsidian 给 Agent 用别先装 MCP - 560 篇笔记实测 plain file 最省、Router Skill 指向 SOP（2026-12-13）]]
- [[纯文本 Harness 四件套 - 任务单、记忆、技能、验证，模型可插拔（2026-12-14）]]
- [[小技能流水线别上自动管线 - FOZERY agent-workflow 的可选步骤与 verify（2026-12-15）]]
