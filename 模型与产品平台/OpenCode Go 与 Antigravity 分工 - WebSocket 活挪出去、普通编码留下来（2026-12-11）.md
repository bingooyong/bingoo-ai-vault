---
title: OpenCode Go 与 Antigravity 分工 - WebSocket 活挪出去、普通编码留下来
date: 2026-12-11
tags:
  - Agent工作流
  - Coding-Agent
  - OpenCode
  - Antigravity
  - 额度
source: https://opencode.ai/docs/console/harnesses
related:
  - "[[Antigravity 额度重置与地区限制 - 2026-11-26 跟进]]"
  - "[[Orca - 并行跑多个 Coding Agent 的 Agent 开发环境（2026-12-06）]]"
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
---

# OpenCode Go 与 Antigravity 分工 - WebSocket 活挪出去、普通编码留下来

来源：2026-12-10 刚开通的 OpenCode Go 已 active；下面两条提醒都是 2026-12-10 当天 V2EX 单人个案，没独立核实，别当成普遍规律。

## 怎么连

- OpenCode 里跑 `/connect`，选 OpenCode 登录。
- Claude Code、Codex 等用各自的 setup 命令，例如 `npx @opencode/console setup claude-code`（文档：https://opencode.ai/docs/console/harnesses）。
- 其他应用用 Personal 里的 API key。

## 分工建议

- **沾 WebSocket 的活挪出去**：V2EX 用户 solitude23456 在 2026-12-10 说，Antigravity 最近更新在 AI 终端里塞了个 127.0.0.1 本地审查代理，关沙箱、开 Turbo 也还是把 WebSocket 连接拦成 HTTP 403。遇到这类活，改走 OpenCode、Claude Code 或 Codex。
- **Antigravity 留给普通编码和分析**：不沾 WebSocket、不沾服务器部署/SSH 的活继续留在 Antigravity。
- **OpenCode Go 首跑别压长任务**：V2EX 用户 yangxj96 在 2026-12-10 说，OpenCode Go 的 DeepSeek 4.1 Flash 白天还行、晚上较慢。先拿一个小任务今晚试速，再决定长任务放不放这里。

## 和之前那条额度经验合起来看

- 2026-12-08 的提醒：Antigravity 后台三层自审关不掉，SSH/部署场景疑似多烧额度（V2EX 用户 HangoX 单作者本地日志，小改动约占会话 26%、重新部署约 31%）。同一条结论：服务器、Docker、SSH 的活别放 Antigravity，改用 Claude Code 或 Codex；非用不可时开短的新会话、命令批量写成一个脚本一次性跑、git remote 从 SSH 改 HTTPS。

## 先说清楚

- 上面两条 2026-12-10 的说法都只有一个人发帖，没复现、没拿到原文链接；Antigravity 那次更新到底改了什么、影响面多大，都还没核实。
- OpenCode Go 晚上慢也可能只是当天负载，换个时间再测一次再下结论。
