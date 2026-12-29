---
title: Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库
date: 2026-12-09
tags:
  - Agent-Skills
  - Agent工作流
  - Coding-Agent
  - 验证门
  - 权限管理
source: https://www.mokshmicrologic.com/blog/122026/reusable-coding-agent-skill
related:
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[100x-engineer-skill - 让 Agent 拿证据才算做完（2026-12-05）]]"
  - "[[单 Agent 循环还是 Subagent - Anthropic 官方取舍指南（2026-12-08）]]"
---

# Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库

来源：Moksh Micrologic 2026 年 12 月实测文章。作者把一个“只读检查公开 API 是否符合 OpenAPI 契约”的任务做成 Skill，在 Claude Code 与 Codex CLI 各跑一遍。这是单个团队的真实实测，不是基准测试；结论的方向可复制，数字不要外推。

核心一句：**Skill 只描述怎么做，不授予权限。规则要放三层：Skill 里写、Agent 权限里限、仓库规则里拦。**

## 实测发生了什么

- 两个 Agent 都在没被点名的情况下，凭 `description` 自己找到了 Skill。
- 要求顺带测一个会真发邮件的联系表单（POST）时，两个 Agent 都只跑只读检查、停下来要人工确认，服务器日志里没有写请求。
- 但被挡住的运行同样有信息量：Claude Code 第一次把允许的命令包了额外 shell 步骤，被权限规则拒绝；Codex 在无网络沙箱里连 localhost 都连不上。两次都按 Skill 要求报了 `UNVERIFIED`，没有编造 PASS。
- 放开对应权限后，两边都是 10/10 个 GET 通过——同时都指出契约里没有 `required` 字段，所以“全绿”只证明接口活着、返回 JSON，不证明数据是对的。

## 可直接复制的做法

1. **只选有边界的重复活**：解释过两次以上、有明确起止、成败可查（测试过、退出码 0、报告有证据）的任务才做 Skill；需要稳定接口、共享状态、审计或模型外强制权限的，做应用而不是 Skill。
2. **`description` 写成触发器**：写清做什么 + 什么时候用，Agent 靠它决定要不要加载；正文只在选中后加载，`scripts/`、`references/` 按需再读。
3. **项目细节放配置，不放 Skill**：URL、ID、样例数据进 manifest/config，换项目只改一份配置，Skill 本身可移植。
4. **重复部分下沉到脚本**：作者的检查器是 81 行无依赖 Node.js，先校验 host 白名单、只发 GET，退出码分三档：0 全过、1 有端点失败、2 拒绝执行（POST 或白名单外 host）。退出码清楚，Agent、CI、人读到的是同一个结果。
5. **专测失败路径**：用本地 mock 服务器故意使坏，9 个用例全过——500、返回 HTML 而非 JSON、缺必填字段、跨 host 重定向不跟随、超时、服务宕机、白名单外拒绝、POST 拒绝。只会报 PASS 的检查没有价值。
6. **三层护栏**：
   - Skill 层：写清能做什么、什么要人工批、做不完就报 `UNVERIFIED`；
   - Agent 层：只放行 Skill 需要的那条确切命令，保留沙箱，不给用不上的工具；
   - 仓库层：必须拦合并/部署的检查，设成 required check。
7. **多 Agent 共用一份源**：只改一个源目录，用打包脚本同步到各工具的 Skill 目录（如 `.claude/skills/`、`.agents/skills/`），脚本加 `--check` 模式，副本过期就 CI 失败。

## 坑

- **指令不是强制**：网络放开的那次 Codex 运行里，沙箱并没拦 POST，是 Agent 自己守了 Skill 规则。要真拦住，靠宿主权限和代码里的拒绝逻辑。
- **绿灯可能没测到东西**：契约没有 `required` 字段时，检查跑得再顺也证明不了数据正确。看 Skill 实际测了什么，别只看 PASS。
- **路径随版本变**：各工具读 Skill 的目录不同且会变，按你用的版本查官方文档。

## 适合谁先试

从一件讲烦了的小事开始：API 冒烟测试、提交前审查清单、发版说明草稿。做小、做可测，前几次认真看 Agent 实际做了什么，再提交进仓库让团队复用。
