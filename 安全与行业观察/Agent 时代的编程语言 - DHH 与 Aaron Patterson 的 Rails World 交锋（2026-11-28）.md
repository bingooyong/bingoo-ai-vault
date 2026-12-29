---
title: "Agent 时代的编程语言 - DHH 与 Aaron Patterson 的 Rails World 交锋（2026-11-28）"
source: "hutusi《Agent 时代的编程语言》，2026-11-27，https://hutusi.com/articles/agent-era-programming-languages（约 6000 字，作者称 99% 手工写作，只让 Claude 改错字）；转述 DHH 在 Rails World 2026 开幕 Keynote 与 Aaron Patterson 闭幕 Keynote 的观点，演讲视频链接见文末"
created: 2026-11-29
published: 2026-11-29
tags:
  - Agent
  - 编程语言
  - TypeScript
  - Rust
  - Vibe-Coding
  - 工作流
aliases:
  - DHH Agent Luther
  - Agent 时代选什么语言
---

# Agent 时代的编程语言 - DHH 与 Aaron Patterson 的 Rails World 交锋（2026-11-28）

> 来源说明：这是一篇个人长文，不是官方发布。DHH 和 Aaron 的发言是作者对两场 Keynote 的转述，我没有逐句核对演讲视频，数字和引言只当原话的方向看。文章本身的价值不在“谁对谁错”，而在它把选语言的标准从“人喜欢什么”换成了“Agent 擅长什么”，这条标准可以直接拿去排新项目的技术栈。
> 相关已有笔记：[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]、[[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]]、[[DeepSeek super-agent 原型 - router 与 worker 分工]]、[[Antigravity 先对齐再写代码 - 给它一份 Claude 式 AGENTS.md（2026-11-28）]]

## 摘要

Rails World 2026 上演了 Agent 时代关于编程语言最直接的一场交锋。DHH（Rails 创始人）说他今年写的 Ruby 代码只占 3%，3 月以来基本没手写过代码，全是 Agent 写，还要求 37signals 全员“放下笔”；在他看来 Agent 时代最好的编程语言是英语，Rust 是“不看一行代码前提下的神级语言”。闭幕 Keynote 的 Aaron Patterson 当场反驳：编译器有“as-if”原则保证重排代码后外部行为不变，AI 没有这种保证，所以他绝不会把命运交给 AI，代码还是要一行行读。

作者 hutusi 站 DHH 那边，但补了一个 DHH 没强调的关键点：**抽象对 Agent 同样重要**——高信息密度、低语法噪音的 DSL 既适配 Agent 有限的上下文窗口，又像大模型的缓存一样省 Token。落到实操就三条：新项目按 Agent 擅长的语言选（TypeScript / Rust 优先），把静态类型检查当成零成本验证器放进循环，关键路径别放弃读代码。

## 1. DHH 这边：激进派，Agent 接管实现

- **数字**：DHH 说过去 21 年他写的代码约一半是 Ruby，今年 Ruby 只占 3%，主力变成 Rust；从今年 3 月起就没怎么写代码，代码基本都是 Agent 写的。37signals 内部要求员工“Pencils down”，别再手写代码。
- **Omarchy**：DHH 为 Agent 时代打造的操作系统，名字是 Omakase（Rails 的“主厨精选”、全套工具链开箱即用）+ Arch Linux。Keynote 上炫耀 9 秒装完系统。
- **核心论点**：编程的主体从人变成了人驾驭的 Agent，抽象不再重要（作者不同意，见第 3 节）；“Agent Luther”正在摧毁程序员这个“教士阶层”——中世纪平民看不懂拉丁文《圣经》要靠教士翻译，程序员就是那个把业务翻译成代码的阶层。两颗药丸：黑药丸是执着于手写代码，悲观；白药丸是转型成“事物的专业创造者”（professional maker of things），乐观。DHH 原话收尾：“黑药丸是为 losers 准备的，don't be a loser。”
- **选语言的标准变了**：DHH 说他最喜欢的编程语言是英语；他讨厌 Rust，但如果一行都不用看、全交给 Agent 写，Rust 就是神级语言。言下之意：人喜不喜欢某种语言不重要，重要的是 Agent 喜欢（适合）什么语言。

## 2. Aaron Patterson 这边：谨慎的务实派

- **当场驳斥**：Aaron 的闭幕 Keynote 几乎全程在回应 DHH，开场就调侃自己 vibe code 了一个叫 Aaron XP 的 Linux 发行版，号称 100 毫秒装完（讽刺 DHH 的 9 秒）。
- **核心反驳有两条**：
  1. **AI 会生成“垃圾炸弹”（slop grenades）**：没人喜欢接别人丢过来的、没人读过的 AI 代码，却有人一边吐槽金融危机一边鼓励大家生成大量没人读的 Rust 代码。
  2. **英语没有“as-if”原则**：很多人把大模型比作新时代的编译器、把自然语言比作新时代的编程语言。但编译器可以重排、修改甚至删除代码，因为它遵守 as-if 原则——观测到的外部效果必须和严格按书写顺序执行一致。AI 给不了这种保证。Aaron 说不会将自己的命运交给 AI，他会一直阅读代码。
- **实证**：演讲里重点分析了 RubyGems.org 遭受 OpenAI Agent 入侵攻击的案例，说明 Agent 在真实项目里的工程与安全问题还没解决。
- **收尾**：“我是一个 AI 乐观主义者——不，我是一个乐观主义者。但我不需要吃什么药丸来维持乐观。对 AI 乐观不意味着要做投降派。”最后一页把 loser 抛回去：“Get in loser, we're going programming.”（上车吧，loser，我们要编码了。）

## 3. 作者自己的立场：站 DHH，但抽象仍然重要

作者拿自己的 GitHub 贡献图作证：过去一年超过一万次提交，基本都是 Claude 和 Codex 开发的，他贡献的不过是一些提示词；产出代码里 TypeScript 第一，Rust 和 Go 分列第二第三，几乎没有 Ruby；连用了十几年的博客框架都从 Jekyll（Ruby）换成了 Agent 写的 Amytis（Next.js）。“连 Rails 创始人都这样了，我抛弃 Ruby 又有什么好纠结的呢。”

但他对 DHH“抽象不再重要”有不同意见，理由是：

- **上下文窗口就是 Agent 的“有限认知”**：刚开始 Vibe Coding 的人都有体会，不给 Plan、一句话提需求，Agent 很容易一顿疯狂输出，看似写了不少代码，大多是一次性的 AI Slop，很难理解和维护。高信息密度、低语法噪音的 DSL 同样适合 Agent。
- **抽象能省 Token**：抽象的 DSL 就像是大模型的缓存，可以节省 Token。
- 这与松本行弘《代码的未来》（2012）的判断一致：语言演进就是不断抽象、降低人的认知负担，DSL 会普及，未来是动静结合的渐进类型（TypeScript 正是典型）。松本行弘当年还预测过“和计算机对话完成编程”，只是没料到 AI 编程时代来得这么快。

## 4. 为什么是 TypeScript 和 Rust：静态类型是零成本验证器

这是全篇对实操最直接的一点：

- **编译器是个几乎零成本的验证器**：静态类型系统、形式化契约机制的静态编译型语言，能让大模型生成的代码在编译检查阶段就得到反馈，以低成本把错误拦截在运行前；动态语言则要消耗大量运行时测试验证的 Token 才发现同样的问题。TypeScript 虽然不是编译型语言，但经过 `tsc` 类型检查，同样把错误拦截在运行前。
- **马太效应**：TypeScript 等语言在 Agent 时代的优势会持续扩大，因为用得越多、Agent 越熟练。
- **SICP 那句话可能要改写**：“程序写出来首先是给人读的，附带才是由机器来执行的。”假如再版，可能会改成“程序写出来首先是给 Agent 读的，附带才是由机器来执行的。”

## 5. 对你手头工作的直接对照

- **新项目选栈**：按“Agent 擅长什么”而不是“我喜欢什么”选。TypeScript + Next.js 是一把梭的默认项，但不是所有场合都适用——作者现在每个新项目启动时都会跟 Agent 详细讨论业务场景再定语言和技术栈。这个做法可以直接抄：下次开新项目，先让 Agent 按场景给选型建议，而不是默认沿用旧栈。
- **静态检查进循环**：把 `tsc` / `cargo check` 这类静态检查放在 Agent 循环的最前面当验证器，编译不过就不进入测试环节，省 Token 也省时间。你的 [[DeepSeek super-agent 原型 - router 与 worker 分工]]里 Router-Worker 分工、[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]里 Opus 规划 + Haiku 子 Agent 的 fan-out，都是同一思路：便宜的验证先行，贵的执行后置。
- **DSL 与约定省 Token**：高密度 DSL 和明确约定（AGENTS.md、Skill 描述）就是给 Agent 的缓存。见 [[Antigravity 先对齐再写代码 - 给它一份 Claude 式 AGENTS.md（2026-11-28）]]。
- **别放弃关键路径的读代码**：Aaron 的提醒对应你 X 合集里的 Claude Ship / Steward 模式——Agent 可以自动修 CI、自动开 PR，但审批和测试门要留给人。激进地让 Agent 写，和谨慎地逐行审关键代码，不矛盾。
- **oh-my-tools 的 Rust 那一侧正好踩在趋势上**：Rust 是 DHH 口中 Agent 最喜欢的语言之一，你那个仓库的 CI / rust 任务值得优先修通；ai-agent-cli 的 Python + Docker 侧则更依赖测试兜底。

## 6. 核实状态与出处

- 文章：hutusi《Agent 时代的编程语言》，2026-11-27，https://hutusi.com/articles/agent-era-programming-languages
- Rails World 2026 开幕 Keynote（DHH）：https://www.youtube.com/watch?v=vDjW_dRyKXY
- Rails World 2026 闭幕 Keynote（Aaron Patterson）：https://www.youtube.com/watch?v=t0knYnEYBRo
- V2EX 摘要：2026-11-28 13:08，hutusi 发帖，文章约 6000 字。
- 未核实：我没有看完两场 Keynote 视频逐句核对，DHH 的“3%”“3 月以来没写代码”、作者的“一万多次提交”都是他们各自的说法；Aaron 演讲里的 RubyGems.org 遭 OpenAI Agent 入侵案例，细节也没在文中展开核实。结论只当方向，别当引用的定论。
