---
title: 小技能流水线别上自动管线 - FOZERY agent-workflow 的可选步骤与 verify
date: 2026-12-15
tags:
  - AI/Agent
  - Agent-Skills
  - 开发实战
  - 工作流
source: https://github.com/FOZERY/agent-workflow
---

# 小技能流水线别上自动管线 - FOZERY agent-workflow 的可选步骤与 verify

> 来源：FOZERY/agent-workflow（GitHub，2026-12-14 发布）。作者自述技能在隔离项目和日常使用中测过，但「从 setup 到合并 PR 的完整一轮尚未端到端测过」——当可复制的做法看，别当已验证的成品框架。

## 核心做法

把编码 Agent 的活拆成小技能，每步一个：研究任务 → 讨论 → 计划 → 实现 → 审查 → 复盘。项目规则压在步骤之上：`/setup-workflow` 写一份短的根 `AGENTS.md`，工作流规则和每技能设置存 `.docs/workflow/`。

关键取舍：**不跑自动管线，每步可选**。小而清楚的任务直接 `/implement`，不熟的任务先 `/investigate`。不知道走哪步时用 `/ask-workflow` 推荐下一步。

## 值得抄的三个点

1. **setup 先问后写**：`/setup-workflow` 先问你的规则、检查命令、权限、事实来源和用哪些 Agent，再生成 `AGENTS.md` 和 `.docs/workflow/`。规则是访谈出来的，不是模板硬塞的。
2. **`/implement` 内部串了验证链**：实现编排里依次跑 `/tdd` → `/simplify-codebase` → `/code-review` → `/verify`。其中 `/verify` 查的是「改动在运行中的产品里是否按事先约定的方式工作」，不是只跑单测——这一步最容易被省，也最值钱。UI 项目它会推荐 agent-browser 做打开、点击、截图验证，且未经批准不装任何东西。
3. **事实先落文件**：`/investigate` 研究任务历史和代码，把事实存成文件再用人话讲清，避免讨论和计划阶段靠上下文记忆硬撑。

## 怎么装、怎么试

```bash
# 需要 Node.js 22.20+，在项目目录里只装 setup 入口
npx skills@latest add FOZERY/agent-workflow --skill setup-workflow
```

- Claude Code 里用 `/` 触发，Codex 里改用 `$`（如 `$setup-workflow`）。
- 先在一个小仓库试：跑 setup → 拿一个小任务直接 `/implement` → 看 `/verify` 有没有真的在运行环境里验。别一上来全仓铺开。

## 坑

- 完整一轮（setup 到合并 PR）作者自己没端到端测过，中间步骤衔接可能要自己补。
- 技能越多，常驻上下文的描述越多；只装用得上的，别全装。
- 它改编自 Matt Pocock 的 skills 和 pstack，已有那套的话先比对，别叠两套同名流程打架。

## 相关笔记

- [[纯文本 Harness 四件套 - 任务单、记忆、技能、验证，模型可插拔（2026-12-14）]]
- [[先封存 Done 标准再让 Agent 动手 - mthines agent-skills 的 Intent-Prove-Review 流水线（2026-12-13）]]
- [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]
