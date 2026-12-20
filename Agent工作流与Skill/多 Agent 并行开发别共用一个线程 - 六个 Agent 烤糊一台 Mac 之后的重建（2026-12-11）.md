---
title: 多 Agent 并行开发别共用一个线程 - 六个 Agent 烤糊一台 Mac 之后的重建
date: 2026-12-11
tags:
  - Agent-工作流
  - 多-Agent
  - Claude-Code
  - Agent-Skills
  - 验证门
source: https://xevrion.dev/blogs/my-agents-cooked-my-mac
author: Xevrion
type: 实战经验
---

# 多 Agent 并行开发别共用一个线程 - 六个 Agent 烤糊一台 Mac 之后的重建

> 核心观点：多 Agent 并行的翻车点不在模型能力，而在组织方式。Xevrion 在 2026-12-09 早上发现自己的 Mac 负载 157、96°C——六个 Agent 加一条工作流挤在同一个线程里同时改同一个项目。重建后的规则很简单：**一任务一线程、一任务一 worktree、一任务一 PR，Agent 必须用真机验证证明自己的活，而不是说“测试通过了”。**

## 事故：发生了什么

- 六个 Agent + 一条工作流同时在一个线程里改 HatchZip（作者自己的归档工具），还要 triage issue、建功能、审 PR、合 PR、轮询 CI。
- 每轮对话都要把整个聊天记录重发一遍，token 越烧越多，Agent 到后面直接丢了上下文、开始重复犯错。
- 预推送钩子每次 push 都从全新 worktree 跑 clippy + 全量测试，进一步放大负载。

## 重建后的工作流：一个任务跑一圈

1. **Pick（选）**：一个任务，小到一小时内能合入； bigger 就先拆。
2. **Build（做）**：在自己的线程、自己的 git worktree 里做，互不碰撞。
3. **Verify（验）**：Agent 用仓库里的 verify skill 真正跑起应用、像用户一样点一遍功能、截图或贴输出作证。**测试通过不等于功能能用。**
4. **Review（审）**：换一个全新的 Agent，只读 diff，不读 builder 的推理过程；高风险改动上两个 reviewer。
5. **Merge（合）**：只有作者说 `merge #N` 才合。
6. **Settle（结）**：归档线程，sidebar 只留进行中的活，下一个。

## 最关键的一块：verify skill

思路来自 poteto 的 pstack（"the same skills i use every day to ship high quality code at Cursor"）及 X 上的长文指南，作者用的是 Claude Code 移植版 `pstack-claude`。

- 在每个仓库里放一个 verify skill：`.claude/skills/verify/`，告诉任何 Agent 怎么启动应用、检查健康、像用户一样驱动功能、留证据、清理现场。
- 两部分组成：一个**小 CLI**负责实际驱动应用；一份**功能地图**（每个用户可见功能一个文件：是什么、怎么操作、预期结果）。
- 收益：Agent 能自证，作者就不用亲自测了——读证据而不是替它测试，人才不再是瓶颈。

## 另外三条习惯（来自 Theo 的 T3 Code）

- 每个任务单独开线程，任务结束就结清（settle），sidebar 只显示进行中的工作。
- 每个 PR 链接回它对应的线程，出了问题能追溯。
- **Agent 跑在另一台机器上**，不要跑在你正在打字的那台机器上。

## 坑

- **别把所有 Agent 塞进一个长对话**：上下文越长，Agent 越容易忘规则、重复犯已修好的错；长对话还要反复重发全部历史，token 和钱都烧得快。
- **测试通过 ≠ 功能能用**：没有 verify skill，Agent 会用“测试绿了”交差，而真实功能可能根本跑不起来。
- **Reviewer 不能读 builder 的思路**：只读 diff 才能审出真问题；读了推理过程的 reviewer 会被带偏。
- **并行开发要先有 worktree 隔离**：没有隔离，六个 Agent 会在同一个工作区互相覆盖改动。

## 和已有笔记的关系

- 和 [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事]] 同一思想：done 必须是可测量的；这里的 verify skill 就是把验证门落到“真机跑一遍 + 留证据”。
- 和 [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]] 互补：那篇讲规则和脚本，这篇讲线程/worktree/PR 的组织方式和事故教训。

## 来源

- 全文：https://xevrion.dev/blogs/my-agents-cooked-my-mac
- poteto 的 pstack（Cursor 版）及 X 长文指南；Claude Code 移植版 pstack-claude
- Theo 的 T3 Code 及视频《You're using AI agents wrong》
