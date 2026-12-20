---
title: "X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）"
source: "X 帖子经 AgentFlows Pulse #claude-code 聚合（2026-11-27 抓取）；Anthropic 2026-11-24 Skills over MCP 公告；Karpathy 2026-04-03 X 帖及后续指南"
created: 2026-11-27
published: 2026-11-27
tags:
  - Agent-Skills
  - Claude-Code
  - 多Agent
  - 知识库
  - Obsidian
  - X实战
aliases:
  - 2026-11-27 X 实战 Agent Skills 与工作流合集
---

# X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）

> 来源说明：你要的是 X 上别人发的实战经验，不是网上文章总结。X 搜索目前仍需登录（2026-11-27 17:37 已问你要账号，暂无回复），这次改用公开聚合绕过登录拿到原文：AgentFlows Pulse 的 #claude-code 频道直接转录 X 帖子原文，2026-11-27 11:23 UTC 抓取；Anthropic 公告与 Karpathy 帖子有原文链接可核对。每条都标了作者和出处，单人实测的数字只当方向看，别当评测结论。
> 相关已有笔记：[[Claude Code 2.1.332 - MCP 服务器 Skills 进入 Beta]]、[[DeepSeek super-agent 原型 - router 与 worker 分工]]、[[Grok Bot 配置 - 多Agent团队协同]]、[[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]]

## 摘要

这批 X 帖子有一个共同方向：别再往主提示词里堆规则，把重复做法写成 Skill / 工作流，让 Agent 按需加载；主模型只做规划和裁决，脏活交给便宜模型或并行 Agent 去跑。对你最直接的三条：Skills over MCP 让 MCP 服务器自带玩法说明（接得上你那篇 Claude Code 2.1.332 笔记）；Claude Ship 的 PR Steward 会自动修 CI（接得上你 ai-agent-cli 那三次 2–3 秒挂掉的 workflow）；Karpathy 的 LLM Wiki + 一个现成的 Obsidian vault-organizer Skill，能把你这 13 篇笔记的 Vault 变成 Agent 自己维护的知识库。

## 1. Skills over MCP：服务器自带玩法说明（2026-11-24，Anthropic）

- X 上的说法：@ClaudeDevs（8,500+ 点赞）发了公告帖；Boris Cherny @bcherny 转述“ MCP 服务器现在可以自带 Skill，Claude Code 一连上就知道怎么用它的工具，不用再装一遍”。
- 做法：Skill 还是一个文件夹 + `SKILL.md`（名字 + 一句话描述 + 步骤），但这次由 MCP 服务器随工具一起发布，Agent 需要时才加载，服务器更新 Skill 也跟着更新，还能按账号 / 组织定制。首批例子：Shopify（改网店）、HubSpot（客户 onboarding）、Atlassian（组织内分析）。
- 条件：Claude Code v2.1.331+，Beta，Pro / Max / Ultra 默认开；Team 要管理员开；Enterprise 待定。不支持 `claude -p`、Agent SDK、GitHub Actions、云端会话。
- 对你的意义：你之前记的 Skills 是“自己装、自己维护”，这个是“工具方维护、你直接用”。等你用的 MCP 服务器开始发 Skill，等于少维护一份用法说明。
- 来源：[Anthropic 公告解读](https://www.unite.ai/anthropic-brings-server-supplied-skills-and-background-tasks-to-claude/)、[Promptea 解读](https://www.promptea.me/en/blog/claude-mcp-skills-tasks-elicitation)

## 2. Claude Ship：PR 全流程交给 3 个 Agent，Steward 自动修 CI

- X 上的说法：Boris Cherny @bcherny 宣布 Claude Ship Beta（Team / Enterprise）；Addy Osmani 的指南、marfin @marfinxx 的拆解帖都在讲同一套：`/code-review` 先审、`/ship` 从隔离 worktree 开 PR、`/steward` 跟进已开 PR 的 CI 失败和评论。
- 流程（6 段，来自 marfin 的拆解帖，属个人解读、非官方文档逐字）：`/ship` 开 PR → 专职 Reviewer 按严重程度排问题 → PR Steward（Sonnet 5.5）自动修 CI 失败、合并冲突和评论，但**不批准** → 审批策略写在 `.claude/approvals.yml`，先 observe 模式跑一阵、再变成必需的分支保护检查。
- 对你的意义：这正是你 ai-agent-cli 卡住的地方——run 45763987149 的 pytest / docker-build / dockerfile-layout 三个任务 2–3 秒全挂，日志还没拿到。Steward 这类“CI 挂了自动修、修完不擅自合并”的角色，就是你那个 agent-runtime 可以抄的形态：先修、留审批给人。注意：Boris 说 `/ship` 任意套餐都能用，但 Ship 的 Team / Enterprise 管控要管理员按仓库开；先拿一个仓库、observe 模式试。
- 提醒：Asad @asad0801 补了一条：Review / Ship 还是要一道测试门——Claude 审过了也只降到一位人类审批，改测试和 CI 工作流的仍要非作者的 QA 负责人批。
- 来源：[AgentFlows #claude-code 聚合](https://agentflows.sh/pulse?tag=claude-code)

## 3. Fan-out：Opus 做规划，Haiku 跑几十个子 Agent，最后加一轮反驳

- X 上的说法：shiraha @shirahareads 的帖子：“主模型永远别一个个 babysit 40 个子 Agent，把 fan-out 放进 workflow 里。”
- 具体做法（可直接抄的树）：
  - Opus 5.5（xhigh）留在主会话，只写计划和 workflow；
  - `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL=haiku`，让 workflow 里的每个子 Agent 都跑 Haiku 5.5；
  - 第二阶段再派一拨 Agent 专门**反驳**上一阶段的每个发现，活下来的才到你面前；
  - Opus 只在三个点醒来：跑之前（这计划值不值 40 个 Agent？）、Agent 意见不一致时（哪个发现能活？）、收尾前（报告答没答你问的？）；
  - 在 `/workflows` 里按 `s`，一次跑法就能存成你自己的 `/command`。
  - 帖子还给了重建配置的提示词：先读官方 workflows 文档、检查有没有覆盖 workflow Agent 模型的环境变量、CLAUDE.md 里加一条“超 20 个文件的任务走带反驳阶段的 workflow”、把最常重复的活写成一个 workflow 存到 `.claude/workflows/`，改动先以 diff 给你看、你说 go 才动。
- 对你的意义：跟 [[DeepSeek super-agent 原型 - router 与 worker 分工]] 是同一问题、另一解法——DeepSeek 是 Router 分流 + Worker 各自推进、状态落 SQLite；这是 Opus 裁决 + Haiku 群跑 + 反驳校验。做 agent-runtime 时，router-worker 管“分流”，fan-out + refute 管“便宜模型群跑完了谁来验”。
- 来源：[AgentFlows #claude-code 聚合](https://agentflows.sh/pulse?tag=claude-code)

## 4. 20 个 Agent 并行测 App：69 分钟找 46 个 bug，花了 4.62 美元

- X 上的说法：Charly Wargnier @DataChaz 的帖子，`mobile-agent-testers`：一个 GitHub Actions workflow，同时跑 20 个 Claude Code Agent，每个 Agent 各自开一个 iOS Simulator 或 Android 模拟器，像新用户一样用 App，写带截图的 bug 报告。
- 数字（单次实测，别当通用结论）：在 LocalSend（近 10 万 star）上跑，69 分钟找到 46 个 bug，花 4.62 美元；其中 34 个跟字号 / 无障碍无关，是流程断了、静默失败、缺翻译、平板布局这类真问题。每个 Agent 扮演一个 persona，比如“瑞典语、最大字号的 iPhone SE”。
- 成本口径：公开仓库用 GitHub 免费 runner，只付模型钱，每部手机约 0.15–0.55 美元；私有 App 要么用私有仓库（macOS 每分钟按 10 倍计），要么用自己的 Mac。支持 Flutter、React Native、Expo、Swift、Kotlin。
- 同类小一点的版本：Shams @OxShamss 的帖子，4 个测试员、不到 1 美元，找出 11 个预埋 bug 里的 9 个。
- 对你的意义：这是“Agent 工作流实际跑通 + 有数”的最干净例子。你的 agent-runtime 如果要证明自己，先别拼写代码，拼这种“并行 Agent 跑出可数结果”的 workflow 更容易讲清楚。
- 来源：[AgentFlows #claude-code 聚合](https://agentflows.sh/pulse?tag=claude-code)

## 5. 知识库：Karpathy 的 LLM Wiki + 现成的 Obsidian vault-organizer Skill

- X 上的说法：Andrej Karpathy 2026-04-03 在 X 发帖：别再让 Agent 只回答一次性问题，把它指向一堆原始资料，让它建一个会自己生长的个人 wiki。帖子 1,600 万+ / 1,900 万+ 浏览（不同统计口径），后续 GitHub Gist 几天内 5,000+ star；当时他那个主题的 wiki 已有约 100 篇文章、40 万词，他自己几乎没动手写。
- 结构（三层，抄来就能用）：`raw/`（原始资料，永不改）→ `wiki/`（Agent 生成的页面）→ `CLAUDE.md`（Schema：命名、模板、操作流程）。三个操作：ingest（丢进新资料，Agent 读完、写摘要页、联动更新 10–15 个相关页、更新索引）、query（先查 wiki，不够再查 raw，好答案顺手变成新词条）、lint（定期查矛盾、断链、孤儿页、过期说法）。
- 落到你的 Vault：你现在的 Vault 是 13 篇笔记、GitHub 公开仓库、多端同步，缺的正是这层“Agent 自己维护”的规则。现成可装的：ricardodecal 的 obsidian-knowledge 插件，里面有个 `vault-organizer` Skill（单遍扫 Vault：按内容归类文件夹、按内容重命名含糊文件、修断链、生成索引文件，走 Obsidian CLI 改名以自动更新内链），外加 `remember-conversations`（定时提醒 Agent 把值得留的对话写成日记 / 笔记 / 流程指南）。安装：
  ```
  claude plugin marketplace add crypdick/obsidian-knowledge
  claude plugin install obsidian-knowledge@obsidian-knowledge
  ```
  两条硬规则值得直接抄进你的 Skill：`sources/`（或 raw/）永不手改，`wiki/` 只由 Agent 改——改错了就改指令或补资料，别直接改输出。
- Garry Tan 的一句话版本（godsystem @godsystemsmd 转述）：“thin harness, fat skills”——Agent 循环保持小，把重复 know-how 都放进 Skill 里，别写成长提示词。
- 来源：[Karpathy LLM Wiki 完整指南](https://wiki.raymondsapida.com/bookmarks/2298)、[Obsidian + Claude Code 落地版](https://dev.to/dimsbuild/karpathys-second-brain-pattern-applied-to-obsidian-and-claude-code-138j)、[自维护知识库 Skill 实测](https://www.ricardodecal.com/projects/self-authoring-llm-knowledge-base/)

## 6. 先装哪几个 Skill：X 上 @suraj_sharma14 的 10 个免费清单 + 一条取舍规则

- X 上的说法：Suraj Sharma @suraj_sharma14 分享的 10 个免费 Claude Code Skill 清单（经 tau-home 转述）：Playwright（真浏览器跑 E2E）、iOS Simulator（模拟器里点 App）、n8n（一次成型的自动化）、Jezweb（Cloudflare / React / Tailwind v4 新写法防过时）、Trail of Bits（安全审计）、Jeffallan（67 个分栈 Skill）、wshobson Agents（按需装子 Agent 的插件市场）、UI/UX Pro Max（界面不再是默认组件风）、Superpowers（先计划再实现、治“一上来就改文件”）、Anthropic 官方 Skill Creator（把重复流程变成自己的 Skill）。
- 取舍规则（跟帖讨论的共识）：别按“装了多少个”算，按“它帮你消灭了哪个真实失败”算；平时同时开 4 个就够，用到再开，做完就关，装太多会吃上下文、选工具时也更含糊。
- 提醒：Anthropic 2026-11-19 还发了一份 33 页免费指南（经 X 用户 aftahi_ai 转发），讲怎么把日常提示词变成可复用 Skill：`SKILL.md` 只要名字和描述两个必填字段、描述控制在 1,024 字符内、主文件不超 5,000 词、细节放 `references/`、先从 2–3 个真实用例起步、用 10–20 个不同提示词测。
- 来源：[10 个免费 Skill 清单及取舍](https://tau-home.com/en/post/10-free-claude-code-skills-builder-selection-criteria/)、[Anthropic 33 页指南转述](https://agihunt.info/en/p/1a1f44614bbcb029dd34e64c53e)

## 7. 顺手可用的两条小做法

- **先审计、再加规则**：Vox @Voxyz_ai 的只读提示词，贴进 Claude Code / Codex，让它审你现有的设置和记忆文件里互相打架的规则，不改任何文件；发帖人自己跑出了 19 个问题。你的 agent-runtime 仓库里如果 CLAUDE.md / AGENTS.md 攒久了，先跑这个再加新规则。
- **别让 Opus 给自己打分**：Claude Code 团队自己的做法（shiraha @shirahareads 转述）——Opus 5.5 继续写，便宜检查先跑，评分交给另一个独立的 reviewer；团队约 90% 代码已由 Claude 写和审。
- **安全扫描**：divyansh tiwari @DivyanshT911622d 的 `safe-anything`，开源扫描器，专查 Agent 配置里的危险行，比如 Claude Code 的 `"defaultMode": "bypassPermissions"`（Agent 不问你就直接跑命令）。
- 来源：[AgentFlows #claude-code 聚合](https://agentflows.sh/pulse?tag=claude-code)

## 附：你的 Obsidian 整理 Skill 草稿（可直接用，待你确认再放进 Vault）

> 这是你 2026-11-27 17:34 让我做的那件事的草稿：把“整理成 Obsidian 笔记”这套你每次都要重复讲的规则写成一个 Skill，以后 Agent 整理时自动按这套来。

```markdown
---
name: obsidian-vault-note
description: 把用户给的材料整理成 Obsidian 笔记并推到 bingooyong/bingoo-ai-vault。用户说“整理成笔记 / 生成 md / 推上去”时用。
---

# Obsidian Vault 笔记整理

## 输出格式
- Obsidian 兼容 Markdown：frontmatter（title / source / created / published / tags / aliases）+ 正文 + [[双链]]。
- 每条事实标来源和时间，单人个案、转述、未核实的一律标注，别写成结论。
- 相关已有笔记用 [[双链]] 连上；新笔记标题用“主题 - 关键点”格式。

## 推到 Vault 前
- 笔记先放本地，等用户说“推上去”再推；推完核对仓库里确实有了、说清现在是几篇，别说“已在 Vault”而实际还在本地。
- 晚上推不发邮件；邮件只在每天晨报后发一封到 lvyong1985@gmail.com。
```

未解决：你 17:34 说的“Kai Fire Agent Skills”我没对上号——搜了一圈没找到这个名字对应的仓库 / 帖子 / 工具。你把链接发我，我帮你看值不值得装，再补进这篇笔记。
