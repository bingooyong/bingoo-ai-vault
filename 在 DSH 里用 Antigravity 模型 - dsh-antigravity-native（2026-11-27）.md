---
title: "在 DSH 里用 Antigravity 模型 - dsh-antigravity-native（2026-11-27）"
source: "V2EX 技术 digest 2026-11-27；Vaspike 发帖；vaspike/dsh-antigravity-native 仓库"
created: 2026-11-27
published: 2026-11-27
tags:
  - DeepSeek
  - Antigravity
  - DSH
  - Agent工作流
  - Gemini-Pro
aliases:
  - 2026-11-27 dsh-antigravity-native 在 DSH 里用 Antigravity 模型
---

# 在 DSH 里用 Antigravity 模型 - dsh-antigravity-native（2026-11-27）

> 来源：V2EX 用户 Vaspike 2026-11-27 11:02 发帖《[开源自荐]买谷歌黑五半价 pro 的看过来-在 dsh 中不违反 tos 的情况下使用 agy-gemini》，见当日 V2EX 技术 digest（2026-11-27 11:54 UTC 发到邮箱）。仓库已在 2026-11-27 21:20 CST 核实存在：[vaspike/dsh-antigravity-native](https://github.com/vaspike/dsh-antigravity-native)，公开仓库，创建于 2026-11-27 09:08 UTC，当天只有 5 个提交、1 个 star、1 个 fork，MIT 协议，commit `c849500`。**仓库才建了几个小时，还没经过什么人验证，先当早期项目看，别直接拿主力工作区试。**
> 相关已有笔记：[[DeepSeek super-agent 原型 - router 与 worker 分工]]、[[Gemini Pro 黑五 99 美元年付 - 手机 App 升级实测与 11 月 27 日新用户窗口]]、[[Antigravity 2.34.0 实时清单与规划执行分离 - 额度全量重置与 Pro 得 Carbon]]、[[Google Antigravity 3个开源增强插件]]、[[Antigravity 额度重置与地区限制 - 2026-11-26 跟进]]
> 提醒：“不违反 ToS”是作者自己的说法，不是官方结论，见第 4 节。README 原话是“This integration has no Google or DeepSeek endorsement. Personal-subscription use remains subject to Google's terms”。

## 摘要

DSH 是 DeepSeek Harness（DeepSeek 的 Agent  harness），`agy` 是 Antigravity 的官方 CLI。这个插件的做法是：**不走反代、不抓 OAuth token、不注入自己的 system prompt 或 Skill，就在 DSH 里套一层官方 `agy` CLI 的壳**——模型选择、会话列表、聊天渲染都用 DSH 原生界面，推理、工具、上下文全交给 `agy` 自己管。所以它解决的是你手头三条线的交叉点：如果你买了 99 美元 Pro（见黑五笔记），Gemini 模型就能在 DSH 里直接用；如果你在跟 DeepSeek 的 super-agent 原型（见 router-worker 笔记），DSH 就是那套东西跑起来的地方。但它**修不了地区锁**：今天 V2EX 上那例“付完 99 美元 Pro，Antigravity 仍提示地区受限”的坑依然适用——`agy` 登不上，这个插件也没用。

## 1. 它是怎么做的（作者说法 + README 核对）

- **入口是官方 CLI，不是反代。** 通过 Agent Client Protocol（ACP）调本地已登录的 `agy`，DSH 只做可视化渲染。作者原话：“使用的是一直是 agy 的 cli，连 session 也是 agy 的 session，只是给 agy 的 cli 套了个壳子”。
- **不注入任何上下文和 Skill，tool_use 也是 agy 自己的**，不会用 DSH 里的任何配置。这是作者 claim “最大可能的不违反 Google ToS”的理由。
- **上下文不会丢。** 因为上下文始终交给 agy 自己管理，DSH 只转发新的人类消息，不重放历史、不改 system prompt；你在 agy CLI 或桌面端能看到同一个会话，历史内容完全一致。作者说这正是他之前用类似插件总丢上下文、所以自己写了这个的原因。
- **只转发新消息。** DSH 保存聊天显示用的消息，Antigravity 独立拥有模型上下文和工具历史；历史编辑、fork、重新生成、DSH 的 compaction 在绑定会话里会被拒绝，而不是悄悄重放一次不确定的任务。

## 2. 怎么装、怎么用

- **条件（README）：** DSH `0.2.2-rc.5`、Node.js `>=22.19`、已安装并已登录的 Antigravity CLI（`agy`）。先在 DSH 外面把 `agy` 登好。
- **安装：**
  ```bash
  # DSH Web
  dsh plugin --profile web add dsh-antigravity-native
  # DSH Desktop
  dsh plugin --profile desktop add dsh-antigravity-native
  ```
  也能走 DSH 的插件管理器装。npm 上已发布同名包。
- **使用：** 启用插件后，新建一个 DSH Session，选一个 **Antigravity ACP** 模型和思考级别，在普通 DSH 输入框里发消息就行。第一条消息会在该 DSH Session 的当前工作目录下创建一个 agy Session，之后的都续同一个；重启 DSH 或 agy 进程后靠保存的绑定恢复。
- **模型选择：** 来自 `agy` 的 `configOptions`，插件不硬编码模型目录；Antigravity 会话可以在 agy 提供的模型之间切，但切不到 DSH 原生模型，反过来也不行。

## 3. 已知的局限（作者帖子 + README，两边都列了）

- 用 Gemini 模型新建的会话**不能 fork**；也不能切回 DSH 原生模型继续聊，DSH 原生会话也不能切成 Gemini 模型继续。
- **看不到 agy 下的模型用量和剩余额度**——这点跟你之前记的 Antigravity 额度线是断的，用多少得回 agy 自己看。
- 已有的 agy 会话导不进来；绑定会话里编辑、fork、重新生成、compaction 都被拒。
- 只支持纯文本，附件还没做；ACP 的工具卡片、diff、计划、artifact 不渲染，只保留运行状态和正文内容。
- 绑定后工作目录不能换，换目录要开新 DSH Session；已有消息的 DSH 会话不能改绑 Antigravity。
- 一个小毛病：会在 agy 的会话历史里多出请求生成 session name 的会话，作者说目前只能这样，之后再改优雅点；这些 session 可以在 agy 里自己删，不跟 DSH 绑定。

## 4. “不违反 ToS”到底可信到什么程度

- **作者的 claim，未核实：** “不是反代……最大可能的不违反 google 的 tos，现在 google 不开放 agy 第三方 oauth 时的最佳权宜之计”。注意措辞是“最大可能”，不是保证。
- **README 的保留条款：** 明确写了没有 Google 或 DeepSeek 背书，个人订阅使用仍受 Google 条款约束。
- **同一天能找到的对照做法，风险等级不一样：**
  - `weijiafu14/dsh-agy-native`：同样走官方 `agy acp --stdio`，功能更全（MCP 桥接、compaction 同步、多模态），但它的 README 明确警告：冒充 Antigravity 客户端直接调 Google 内部 `v1internal` 接口的第三方 OAuth 代理，会触发 prompt 指纹检测（`429 RESOURCE_EXHAUSTED` → `403 TOS_VIOLATION` 两连封）。
  - `O0range0O/dsh-antigravity`：直接读本机 Antigravity 登录、调内部未公开端点，README 自己写了“可能违反 Google 服务条款，账号可能被限制”。
- **结论先这么记：** Vaspike 这条路线避开了上面两种做法的风险点（反代/抓 token、调内部接口），所以它是三者里 ToS 风险看起来最小的一个，但“不违反”四个字仍然是作者主张、没有官方背书，**别把它当成合规结论**。真要试，先拿不重要的目录和一次性 profile 试，别一上来就挂主力工作区。

## 5. 和你手头工作的关联

- **黑五 Pro 那笔钱值不值，多了一个具体用法：** 如果你买 99 美元 Pro 是为了在自己的 Agent 流程里用 Gemini 模型，这个插件就是一条现成的路——不用等 Google 开放第三方 OAuth，也不用走反代。但前提是 `agy` 本身能登录、地区不锁；今天那例“付完 Pro 仍地区受限”要是落在你头上，这个插件救不了。
- **DeepSeek 那条线：** [[DeepSeek super-agent 原型 - router 与 worker 分工]] 讲的是 DSH 生态里的 router-worker 结构；这个插件是 DSH 生态里“把外部模型接进来”的具体做法，两篇合起来看，DSH 这条线的拼图就多了一块。
- **Antigravity 那条线：** [[Antigravity 2.34.0 实时清单与规划执行分离 - 额度全量重置与 Pro 得 Carbon]]、[[Antigravity 额度重置与地区限制 - 2026-11-26 跟进]] 记的都是 Antigravity 本体；这个插件是“在 DSH 里用 Antigravity”的另一端，别跟那三篇“Antigravity 增强插件”笔记混了——那几篇是增强 Antigravity 本体，这个是把 Antigravity 接进 DSH。
- 作者顺便自荐的另一个插件：[dsh-usage-stat](https://github.com/vaspike/dsh-usage-stat)，DSH 用量统计，没细看，先记个链接。

## 6. 同批 V2EX 其他值得记的

- **从传统编码到 AI Coding 的码农现在怎么写代码**：wulalaO，2026-11-27 10:47，讨论帖，问大家现在的工作流是什么样的，没有具体可复制的做法，先记个题目，不单独成篇。

## 待确认

- 仓库创建才几小时、1 个 star，没有独立实测报告：装完能不能跑通、Neon / Carbon 这些模型在 DSH 里是不是都能选、额度消耗和在 Antigravity 里是不是一致，都还没人验证。
- “不违反 ToS”无官方说法，Google 随时可能改口径；用之前先看一眼 README 的 Known limitations 和 ToS 段落有没有更新。
