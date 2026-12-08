---
title: Google deep-research Skill 与 Agent Skills 装载实战
date: 2026-11-29
tags:
  - Agent-Skills
  - Claude-Code
  - Antigravity
  - 研究工作流
  - 知识库
source: https://automater.ai/news/google-demolab-deep-research-skill-coding-agents/
repo: https://github.com/google-gemini/demolab
---

# Google deep-research Skill 与 Agent Skills 装载实战

2026-11-27 Google Gemini 团队在公开仓库 `google-gemini/demolab` 发布了一个只有 16 行的 `deep-research` Skill（实验性质，Apache-2.0，明确标注“不是官方支持产品”）。同一天前后的两篇实战复盘正好一正一反：一个讲 Skill 该怎么写，一个讲 Skill 装多了会出什么问题。两件事合起来，就是目前最值得照抄的 Skills 用法。

相关笔记：[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]、[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]、[[Claude Code 2.1.332 - MCP 服务器 Skills 进入 Beta]]

## 一、deep-research Skill：16 行管住一次开放式研究

### 它是什么

Skill 不是模型也不是插件，就是一个纯文本指令文件，Agent 只在任务匹配描述时才加载。它解决的是“开放式研究问题容易失控”：问题太宽就无限发散，子 Agent 太多就烧光预算，搜到的摘要被当成引用。

### 五条规则（Scope / Delegate / Verify / Recover / Report）

- **定范围**：简单问题一次答完；宽问题拆成 3–5 个角度。
- **派活**：并行起搜索或浏览器子 Agent，每个限 8–12 步，防止单个子 Agent 跑飞烧掉整轮预算。
- **验来源**：只认一手材料（财报、论文、报告、PDF 原文），搜索结果摘要不能当引用。
- **能收尾**：卡住的子 Agent 直接取消，最多只允许一轮跟进，封顶总耗时。
- **可核查**：输出两句话摘要 + 行内链接，来源冲突的地方明确标出来。

### 怎么装（六条安装路径，四种 Agent 通用）

```bash
# Vercel skills CLI
npx skills add google-gemini/demolab --skill deep-research
# Context7 skills CLI
npx ctx7 skills install /google-gemini/demolab deep-research
# Antigravity
agy plugin install https://github.com/google-gemini/demolab
# Claude Code
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab
# Cursor
/add-plugin google-gemini/demolab
# OpenAI Codex
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
```

同仓库还有一个 `gemini-frontend-design` Skill，可按同样方式装。

### 效果声明要打折

Google 称该 Skill 在“数百次盲评”中“90% 以上时候优于不用 Skill”，用的是 Gemini 4 模型。这是厂商自己的内部盲评，没有公开评测集、评委模型和方法论，不可当作独立验证过的分数。正确用法：拿一个自己已知答案的研究问题跑一遍，对比装与不装的输出，再决定是否进生产流程。

### 用之前先验三点

1. 8–12 步上限是真的停住子 Agent，还是悄悄截断输出；
2. “只认一手来源”在付费墙、重 JS 页面上是否还成立；
3. 只允许一轮跟进时，第一轮漏掉的角度会不会被静默丢掉。

## 二、别批量装 Skills：路由索引正在吃你的上下文

2026-11-28 一篇复盘指出，很多人误解了“渐进式披露”（Progressive Disclosure）：以为 Skill 文件平时躺在磁盘上就不占上下文。实际上分三层：

1. **路由层**：每轮对话开始时，Harness 必须把所有已激活 Skill 的 `name` + 路径 + 完整 `description` 注入系统提示，才能知道何时加载哪个 Skill；
2. **正文层**：匹配到的 `SKILL.md` 全文按需加载；
3. **执行层**：Skill 文件夹里的脚本和参考文档执行时才读。

瓶颈在第 1 层。Claude Code 2.1+ 默认 Skill 列表预算只有上下文窗口的 **1%**（`skillListingBudgetFraction`，可用 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 覆盖），单个 Skill 描述上限 1,536 字符；超了就先丢最少用的 Skill 的描述，只留名字。Antigravity 里大约 **130–140 个** Skill 就会把路由塞满。也就是说：装得越多，Harness 越可能在你真正需要时“看不见”那个 Skill。

### 做法：磁盘存档与激活工作区分开

- 所有下载的 Skill（200+ 个也没关系）放一个**不挂载的中央存档文件夹**，不进任何项目的 Skill 目录，零上下文成本；
- 每个项目只在 `.agents/skills` 或 `.claude/skills` 里用软链挂 **30–40 个**真正匹配该项目技术栈的 Skill；
- 定期删掉过时的 `CLAUDE.md` 和 Skill：给旧模型写的规则会拖累新模型（Boris Cherny 同样提过这条）。

## 三、写 Skill 前先跑一次盲测：8 个 Skill 的生产实测教训

2026-11-28，自由职业开发者 Matias Arratibel 把自己写的 8 个 Claude Code Skill（客户 intake、提案、交付前 QA、上线检查、性能与无障碍审计、交接文档、变更需求分流）放到真实生产代码库上盲测，找出 6 类失败：

- 假设了“小静态站”，在 React + 组件库项目上无障碍检查直接返回空——修复：先学项目怎么渲染 DOM，再把检查翻译过去；
- 输入缺失时编造内容——修复：Skill 必须写明缺输入时怎么办（占位符或提问），永远不猜；
- 270 个文件、无阅读顺序和预算时，模型把“只看了一部分”报成“已审完”——修复：规定阅读顺序、预算，输出强制加“未审阅”章节；
- QA 扫描器报 SHIP、零 blocker，但同一份代码把密码打到了浏览器 console——修复：扫描器加敏感值落 console 的规则，Skill 明确写“扫描干净 ≠ 通过”，并列出脚本看不见的东西（坏表单、死链、手机端错乱布局、缺隐私页）；
- 变更需求 Skill 不知道客户接受了提案里的哪个选项——修复：一个 Skill 写小项目记录，其他 Skill 都读它；
- **盲测方法本身**：修完再用一个全新会话（没看过你修东西的会话）重跑，旧会话会告诉你“修好了”。

重写后盲测重跑：68 个问题里 54 个修好、14 个部分修好、没有一个 untouched；三轮约 140 万 token。配套扫描器是单文件 MIT 开源工具，可直接跑：

```bash
npx github:Kioys/launchdesk-scan path/to/project
```

仓库：https://github.com/Kioys/launchdesk-scan

## 怎么做（照抄清单）

1. 先装 `deep-research` Skill，用已知答案的问题做一次 A/B 对比；
2. 把 Skill 分成“存档”和“激活”两层，单个项目激活不超过 30–40 个；
3. 自己的 Skill 上线前，用全新会话在真实代码上盲测一遍，输出必须带“未审阅”章节；
4. 任何扫描类 Skill 都要写明“扫描干净 ≠ 通过”，并列出它看不见的检查项。
