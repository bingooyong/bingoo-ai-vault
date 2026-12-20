---
title: 先封存 Done 标准再让 Agent 动手 - mthines agent-skills 的 Intent-Prove-Review 流水线
date: 2026-12-13
tags:
  - AI-Agent
  - Agent-Skills
  - Agent工作流
  - 验证门
source: https://github.com/mthines/agent-skills
related:
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[100x-engineer-skill - 让 Agent 拿证据才算做完（2026-12-05）]]"
  - "[[Open Mercato Skills - 真实 ERP 跑出来的 Agent 流水线、停在 PR 之前（2026-12-12）]]"
---

# 先封存 Done 标准再让 Agent 动手 - mthines agent-skills 的 Intent-Prove-Review 流水线

来源：GitHub 仓库 mthines/agent-skills，2026-12-12 更新，已核对 README：公开、MIT、49 个 Skill，支持 Claude Code、Cursor、Codex、Gemini CLI 等 Agent Skills 兼容工具。作者自述的 eval 数字未独立复测。

核心一句：**每次改动先在 PR 里写一份短契约并「封存」——一行 `Done:`、几条验收标准（每条写明怎么证明）、一行 `Door:`（revert 能不能撤销）；封存在第一次编辑之前，后面构建、证明、评审、合并都只对这份标准负责，标准不能漂移去迁就代码。**

## 五个阶段

1. **Intent**：写标准并封存。任务类型 profile 自动补该类改动必查项，如 UI 组件查窄屏布局并复用现有 design token，接口查是否遵循现有模式、CRUD 是否齐全。
2. **Build**：小步循环，直到封存的测试命令全过；同一条标准卡三轮就停下报 `BLOCKED:`，不猜。
3. **Prove**：只证明需要运行中应用才能验的标准——本地或预览环境开浏览器、从 Web 事件追到数据库；截图和录屏贴回 PR。
4. **Review**：没写这份代码的评审者对着标准看 diff，每条发现只裁决一次；会破坏封存标准的「修复」直接拒绝，受影响的标准在 push 前重新证明。
5. **Ship**：PR 写清改了什么、为什么、证据在哪；每条标准都有证据才合并。实验性的 `/atelier` 还会盯 main 流水线，红了修一次，再红就 revert 合并；它不翻 feature flag、不部署。

## 可直接复制的做法（不装全套也能用）

在任何 Agent 任务开始前，先让它输出并冻结这三行，之后不许改口：

```text
Done: <一句话说清做完是什么样>
- [ ] <验收标准 1> — 证明方式: <命令/截图/日志>
- [ ] <验收标准 2> — 证明方式: <命令/截图/日志>
Door: <revert 可撤销 / 不可逆，原因>
```

- 评审换一个没参与构建的 Agent 或新会话，只给它 diff + 封存标准，不给构建过程。
- 经验沉淀分两层：单次失败的教训先记快车道（作者用 LoreKit，可选），反复被证明的教训再以 PR 形式进 `AGENTS.md`、评审 lens 或 profile，仓库文件始终是真源。
- Skill 本身也要过 eval：作者称每个 Skill 都做有/无对照跑真实用例，没带来变化的删掉或并入调用它的 Skill；其重构 PR 一次删 74.6k 行、Skill 从 55 降到 49。评审器在标注 bug 上四轮 recall 71–75%、误报 16–22%（作者自测）。

## 坑与限度

- 24 星的个人仓库，数字都是作者自报；`/atelier` 明确标 experimental，先只用 Intent 契约 + 独立评审这两件，别一上来让它自动合并。
- 全量安装是 symlink 进工具目录（`git pull` 即升级），等于持续信任上游改动；更稳妥是挑 `intent`、`review-loop` 等单个 Skill 审查后装。
- 标准封存的前提是标准写得对：写错的标准会被严格执行。不可逆改动（`Door:` 为单向门）仍要人先批。
