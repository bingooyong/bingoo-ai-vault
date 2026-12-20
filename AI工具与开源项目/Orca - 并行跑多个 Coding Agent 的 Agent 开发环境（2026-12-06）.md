---
title: Orca - 并行跑多个 Coding Agent 的 Agent 开发环境
date: 2026-12-06
source: https://www.onorca.dev/
author: Stably AI
type: 工具实测线索
tags:
  - Agent
  - 多Agent并行
  - Claude-Code
  - Codex
  - Grok
  - 工作流
  - 开源工具
related:
  - "[[Grok Bot 配置 - 多Agent团队协同]]"
  - "[[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]]"
  - "[[DeepSeek super-agent 原型 - router 与 worker 分工]]"
  - "[[给 Agent 加规则的代价 - DevHarness 对照实测（2026-12-06）]]"
---

# Orca - 并行跑多个 Coding Agent 的 Agent 开发环境

> 来源：Orca 官网 https://www.onorca.dev/ ，2026-12-06 核对。触发点：2026-12-06 18:42（北京时间），lvyong1985@gmail.com 用 Google 账号登录了 onorca.dev，Google 邮件只写了共享姓名、头像和邮箱，未写其他权限。本篇是我按官网写的整理，还没在本地实测过 Orca，也没确认那次登录是不是你本人点的——如果不是，去 Google 账号的第三方访问里撤销 onorca.dev 即可。

## 一句话

Orca 不是又一个模型，而是一个 Agent 开发环境（ADE）：桌面端一次跑多个 CLI coding agent，每个 agent 一个独立 git worktree，互不干扰；自带终端、diff 评审、内置浏览器、SSH 远程开发，还有 iOS / Android 手机伴侣 App，可以在手机上看 agent 进度。

## 能用来干什么

- **并行对比**：同一个任务同时派给 Claude Code 和 Codex，各自在自己的 worktree 里做，完工后看 diff 选最好的合并——跟 [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]] 里 lead + worker + worktree 的纪律是同一套做法，Orca 把建 worktree、切分屏、看 diff 这部分做成了现成工具。
- **手机上盯进度**：在 Pixel Fold 上装 Android 伴侣 App，不用开电脑也能看到哪个 agent 卡住了、哪个要你拍板。
- **Orca Bots（官网新推的功能）**：Bot 住在 Orca 里，跑的是你自己已付费的 Claude Code / Codex，在你自己的机器上；可以从 Slack、Linear、GitHub、Gmail 或 webhook 接活，通过 MCP 对外行动，Bot 需要你时在手机上问一句，点一下就能打开它那个 worktree。这跟 [[Grok Bot 配置 - 多Agent团队协同]] 的思路很像，只是执行侧从聊天里的 Grok Bot 换成了你本地的 Claude / Codex。
- **定时活**：官网列了 Automations——按计划对指定仓库跑提示词，比如 nightly 依赖升级、每周 triage、flaky-test 排查。

## 支持的 agent

官网列出的包括 Claude Code、Codex、Grok、Gemini、Cursor、GitHub Copilot、OpenCode、Antigravity、Pi、oh-my-pi 等 30 多个 CLI agent，“任何其他 CLI agent”也行。关键点：**自带订阅**（Bring your own agent / subscription），Orca 本身免费、MIT 开源，不卖模型额度。

## 费用与许可

- Orca 桌面端（macOS / Windows / Linux）免费，MIT 开源。
- 但 agent 的订阅/额度是你自己的：并行跑 3 个 agent，3 份用量一起烧，成本是单 agent 的数倍。先在小任务上试，别一上来就全量并行。

## 今天就能动手的第一步

1. 桌面端从官网下载安装，手机上装 Android 伴侣 App，连同一台机器。
2. 先拿一个非主力仓库试：同一个小任务派给两个 agent（例如 Claude Code + Codex），各一个 worktree，跑完只看 diff 再决定合哪个。
3. 一定要配验证门再放手并行：参考 [[给 Agent 加规则的代价 - DevHarness 对照实测（2026-12-06）]]——没有验证的并行只会把 token 和时间乘上去，质量不一定涨。每个 worktree 完工前跑一遍项目自己的测试/ lint，绿了再合并。
4. 想试 Orca Bots 的话，先只接一个来源（例如 GitHub），并且 Bot 的改动先走 PR review，别直接推 main。

## 坑 / 未核实

- 本篇只读了官网，没下载、没跑过，安装体验、Windows / Linux 上的稳定性、手机伴侣的实际延迟都没验证。
- 网上几篇评测给的 GitHub 星数互相不一致（8 万到 12 万多都有），没采用任何一个数字，别当成结论。
- Orca Bots 的 Slack / Gmail 接入意味着 Bot 能读到你的消息来源，用之前先看它实际要了哪些权限，只给最小范围。

## 和已有笔记的关系

- [[Grok Bot 配置 - 多Agent团队协同]]：同样是多 agent 分工，Grok Bot 是聊天侧的团队，Orca 是编码侧的 worktree + 桌面/手机环境。
- [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]]：那篇是“不用新工具也能并行”的手工纪律，Orca 是把同一套纪律产品化的工具；两篇可以对照着用。
- [[DeepSeek super-agent 原型 - router 与 worker 分工]]：router/worker 的分工思想一致，Orca 补上了“一个任务一个 worktree、手机上能盯”的执行层。
