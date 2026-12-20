---
title: 多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook
date: 2026-12-01
source: https://medium.com/@turman1701/agentic-coding-without-the-chaos-how-i-manage-13-ai-coding-agents-b1cbb89d1dc4
author: Viktor Tr
type: 实战经验
tags:
  - Agent
  - Claude-Code
  - Agent-Skills
  - 多Agent并行
  - 工作流
  - Hooks
related:
  - "[[Grok Bot 配置 - 多Agent团队协同]]"
  - "[[DeepSeek super-agent 原型 - router 与 worker 分工]]"
  - "[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]"
  - "[[Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault（2026-11-30）]]"
---

# 多 Agent 并行开发的 agent-kit 搭建法

> 来源：Viktor Tr 2026-12-01 实战文章《Agentic Coding Without the Chaos: How I Manage 13 AI Coding Agents》。作者同时跑 13 个 coding agent（Claude Code + Codex，约 10 个项目），用 Herdr 管理。个人实战个案，方法可直接复制，数字（如 Boris Cherny 的 2-3 倍质量提升）是作者转述，非独立核实。

## 核心结论

- 同一个 Agent 时好时坏，问题不在提示词，在**结构**：短规则文件 + 一条验证命令 + 强制检查的 Hook + 严格的并行纪律。
- 四位高手的做法殊途同归：Karpathy（自主权滑块 + 别让 Agent 碰没问过的代码）、Boris Cherny（先 plan、给 Agent 自我验证的办法）、Kent Beck（TDD，修代码不修测试）、Mitchell Hashimoto（出问题就修环境/规则，不修单次输出）。

## 搭建顺序（作者建议的落地次序）

1. **一份 ≤40 行的全局规则文件**：从 Karpathy 列的 Agent 常犯错误起手，每行都要过测试——“删掉这行会不会导致犯错？不会就删”。
2. **一条验证命令 `scripts/verify.sh`**：lint + 类型 + 单元测试，目标 1 分钟内跑完；每个项目一个，Agent 完工前必须跑它并展示结果。
3. **Stop Hook（verify-on-stop.sh）**：Agent 想结束时自动跑 `scripts/verify.sh`，失败就把最后 60 行报错发回去让它继续改；用 diff 指纹做有界重试（同一份改动绿过就跳过、连续失败 3 次就放行、只改文档时不触发）。`settings.json` 里注册 Stop hook 即可，Codex 放在 `~/.codex/hooks.json`。
4. **Guard Hook**：拦递归 `rm /`、`~`、`.`、force push、`git reset --hard`、改 `.env` / lockfile / `.git/`；同时保留工具自身的权限提示（Hook 只是模式匹配，不是沙箱）。
5. **Plan first**：超过两个文件的改动先走 plan，读完 plan 再让 Agent 动手。
6. **便宜活给便宜的 subagent**：测试、搜索、日志都交给返回简短摘要的便宜 subagent，保持主会话上下文干净；高风险改动用另一家模型做第二意见（能发现不同的 bug）。
7. **并行是最后一步**：一个 lead + 多个 worker，worker 之间不直接对话。

## 29 行规则文件核心内容（可直接抄）

- 简洁：只解释重要架构决策，显而易见的跳过。
- 说清假设；只有歧义影响正确性时才提问，否则选保守做法并说明。
- 只改被要求的部分，风格跟本地一致；无关问题只提不修。
- 写代码前先问：这段代码需要存在吗？代码库里已有吗？标准库/平台已覆盖吗？确认后再写最小实现。
- 不做推测性抽象、选项、以及不可能发生的错误处理；不改没读过的代码。
- 破坏性/难撤销的操作先问。
- 完工前跑项目检查（`scripts/verify.sh`），并展示结果。
- **修代码，不修测试**：永远不跳过、删除或弱化失败的测试。

## 并行纪律（Herdr + worktree）

- 一个 lead agent 负责派活、收结果、跟人沟通；worker 只接 lead 的任务。
- 每个 worker 一个独立 git worktree（独立分支 + 独立检出），`wt` 脚本负责建 worktree、复制本地 `.env`、装依赖、写一个空闲端口到 `.worktree` 文件，避免 dev server 端口冲突。
- 任务只写五行：`[from:lead] TASK <id>`、plan 章节、worker **拥有**的文件和分支、“完成标准”（通常是 `scripts/verify.sh` 变绿）、写短报告的位置。**任务指向文件，不粘贴文件内容**。
- Worker 回报只读一行：`STATUS: done|blocked|failed` + 报告路径 + 几句话；lead 只在必要时打开报告，**绝不读完整对话**。
- 评审跨模型：Codex 评审 Claude 写的东西。
- 没有 Herdr 也能用同一套消息协议：headless（`claude -p` / `codex exec`）或单会话内的 subagent。

## Pipeline Skill（九阶段，作者的 /pipeline）

- intake 像 `grill-me`：Agent 先读代码，只问**决策**类问题，每个问题附建议答案。
- plan 阶段是注意力重点：每个任务列出**它独占的文件**，两个 Agent 绝不同时改同一文件。
- 小改动跳过整套流程：一两个文件直接走 `tdd` 再 `ship`。
- 最多两轮 review，之后交回给人；无限循环的 Agent 只会烧钱。
- 模型分层：lead/spec/plan/build/review 用顶级模型，模板代码用中档，搜索/测试/日志用便宜 subagent；分层写在 `docs/agents.md`，换模型改一行。

## /learn：每次犯错都沉淀

- 每次 pipeline 跑完，`/learn` 看哪里出错或返工，变成最便宜的、能留住的修复：
  - 必须永远成立 → **Hook**；
  - 项目特有 → 项目 `AGENTS.md` 加一行；
  - 一次性问题 → `docs/solutions/` 记一笔；
  - 所有项目都需要 → 改 agent-kit 本身。
- 这就是 Hashimoto 的 harness engineering + Boris 的“错了就加进 CLAUDE.md”，做成每次必跑的步骤。

## 作者明确不加的东西（坑）

- **不大包大揽的 skill 包**：会和 pipeline 的规则冲突，两套规则会让 Agent  confused。
- **不装“说简短点”skill**：一次测试里它省了 38% 输出 token，却因加载 skill 本身多花了 11% 成本；规则文件里写一行“Be concise”就够了。
- **不多加全局 MCP 服务器**：`gh`、`supabase`、`vercel` 这类 CLI 不调用就不花钱。
- **不多加 planner / explorer / 安全 agent**：Claude Code 自带 plan mode、Explore 和 `/security-review`。
- **Skills 描述有约 1% 上下文预算**：Claude Code 默认只给 skill 名称+描述留约 1% 上下文窗口，超了会被截断——规则能解决的事别用 skill。

## 今天就能动手的第一步

1. 把 Stop Hook 存为 `~/agent-kit/hooks/verify-on-stop.sh`，给项目写 `scripts/verify.sh`，两个都 `chmod +x`。
2. 在 `~/.claude/settings.json`（全部项目）或 `.claude/settings.json`（单个项目）注册 Stop hook。
3. 故意改坏一个测试，再让 Agent 做个小改动：它想结束时应收到 verify 报错并继续改。
4. 注意坑：`verify.sh` 找不到任何检查时只会打印警告、仍返回 0——“绿”等于什么都没测；依赖绿灯的话要把“无检查”改成报错。

## 和已有笔记的关系

- [[Grok Bot 配置 - 多Agent团队协同]]：同样是多 Agent 分工，Grok Bot 是聊天侧的团队配置，这篇是编码侧的 worktree + lead/worker 落地。
- [[DeepSeek super-agent 原型 - router 与 worker 分工]]：router/worker 的分工思想一致，这篇补上了“任务只给文件所有权 + 一行 STATUS 回报”的防冲突纪律。
- [[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]：里面 Boris Cherny 的 plan-first、Opus 规划 + Haiku 执行的分层思路，和这篇的 pipeline / 模型分层互相印证。
