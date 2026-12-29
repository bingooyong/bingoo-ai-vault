---
title: Context Mode - 把工具输出挡在 Coding Agent 上下文之外
date: 2026-12-10
tags:
  - Agent工作流
  - Coding-Agent
  - 上下文工程
  - MCP
  - Claude-Code
source: https://github.com/mksglu/context-mode
related:
  - "[[Claude Code 高效工作流 - 39 个实用技巧（2026-12-07）]]"
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[单 Agent 循环还是 Subagent - Anthropic 官方取舍指南（2026-12-08）]]"
---

# Context Mode - 把工具输出挡在 Coding Agent 上下文之外

来源：GitHub 项目 `mksglu/context-mode`，2026-12-09 仍在 GitHub Trending，README 当日读数约 35K stars；ToolTrail 记录最新版 v2.2.11（2026-12-08）。以下机制来自项目 README 与第三方评测，98%–99% 的上下文节省是项目方自己的测算，不是独立基准。

核心一句：**Coding Agent 上下文被撑爆，往往不是对话太长，而是工具输出太大；把大输出关进本地沙箱、只把结论放进上下文，会话能跑得久得多。**

## 机制

- 工具调用先在本地沙箱子进程里跑，完整输出存进本机 SQLite FTS5 索引（`~/.context-mode`，每项目一个 `context.db`），只有 stdout 结论进入上下文。
- 输出超过约 5 KB 且带 intent 时，只返回与意图匹配的片段，并给出可继续检索的词表；之后用 `ctx_search` 按需取细节。
- 范式叫 Think in Code：与其把 50 个文件读进上下文数函数，不如让 Agent 写个脚本数完只打印数字。
- 会话事件（改文件、报错、决策、git 操作）也写入同一索引；上下文压缩后注入一份约 2 KB 的优先快照，而不是冷启动。
- 本地运行、零遥测、无 LLM 调用，检索是 BM25 + 词干 + trigram；支持 Claude Code、Codex、Gemini CLI、Copilot CLI、OpenCode 等多个 Agent。

## 怎么装（Claude Code）

```bash
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

需要 Node 24.15.0 或更高。只想轻量试 MCP 时可用 `claude mcp add context-mode -- npx -y context-mode`，但没有 hooks 路由，效果打折。装完跑 `/context-mode:ctx-doctor` 自检。

## 坑

- 许可证是 Elastic License 2.0（source-available），不是 MIT；个人和工作免费使用，但别当开源随便再分发/做托管服务，商用前看条款。
- 另有付费的 Context Mode Gateway 托管服务，与本地插件是两回事，别混。
- 各宿主的 hooks 与命令完整度不一，装之前按自己用的 Agent 看 README 对应段落。
- 它解决的是「工具输出进上下文」，不解决规则太多、记忆混乱；与 [[给 Agent 加规则的代价 - DevHarness 对照实测（2026-12-06）]] 的结论互补：规则做减法，输出做隔离。

## 可复制的原则（不装也能用）

1. 大输出先落盘/进索引，上下文只留结论和检索入口。
2. 能用脚本算的，别让模型读原文数。
3. 压缩后要有一份结构化快照（改了什么、错在哪、定了什么），而不是只靠摘要。
