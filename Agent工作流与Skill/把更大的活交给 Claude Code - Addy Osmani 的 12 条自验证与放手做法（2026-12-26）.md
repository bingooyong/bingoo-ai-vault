---
title: "把更大的活交给 Claude Code - Addy Osmani 的 12 条自验证与放手做法（2026-12-26）"
source: "https://x.com/addyosmani/status/2136723307953262903"
author: "Addy Osmani（@addyosmani）"
created: 2026-12-27
published: 2026-12-26
tags:
  - Claude-Code
  - Agent工作流
  - 自我验证
  - Skill
  - X实战
related:
  - "[[Claude Code 高效工作流 - 39 个实用技巧（2026-12-07）]]"
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[100x-engineer-skill - 让 Agent 拿证据才算做完（2026-12-05）]]"
  - "[[用好 AI 智能体的 40 个技巧 - Lauren Tan 与 Thariq 给 xQc 的直播经验（2026-12-22）]]"
  - "[[提示词带点妄想 - 土豆姐 poteto 的 7 类可复制提示词（2026-12-23）]]"
  - "[[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]]"
  - "[[AI工程日报/2026-12-27]]"
---

# 把更大的活交给 Claude Code - Addy Osmani 的 12 条自验证与放手做法（2026-12-26）

> 来源：X 用户 [Addy Osmani（@addyosmani）](https://x.com/addyosmani/status/2136723307953262903) 于 2026-12-26 15:18（UTC+8）发布的长文 *How to hand Claude Code bigger work*。整理时该帖约 529,747 次浏览、3,298 个赞、366 次转发、8,081 次收藏。
> 作者此前写过自己怎么用 Claude Code（验证、Projects、尽量在云端工作），以及面向智能体的测试。这篇再往前一步：让 Claude 自己验证自己的工作，再把更大的任务交出去，同时人仍掌握关键决定。
> 下文按原文顺序整理。写法以桌面端和云端为主，终端命令不同的地方会注明。配图未逐张核对，内容以文章正文为准。

## 核心观点

测试通过，不等于应用真的能启动。给 Claude 启动应用、跑测试、检查自己断言的能力，它就从「修下一个 bug 的工具」变成更能自己解决问题的帮手。第一条讲自验证，其余各条讲怎样把更大的任务交出去，同时保持可控。作者建议当天至少试一条，并建议从第一条开始。

## 1. 教会 Claude 怎么运行和测试你的应用

先让它学会应用怎么启动。项目复杂时可能要试几轮，例如需要 token、要先起数据库，或启动命令不标准。新会话还可能再摸索一遍。所以做一次学习会话，让它把启动方式写成 skill。

原文给出的入口是：

```shell
/run-skill-generator
```

作者在一个很小的演示服务上看到，Claude 大约半分钟写出一份 skill，记下启动命令、token 和一项基本检查。试的过程中，它还发现：请求一个未知端口会让整个服务失败，而此前没有人问过它这件事。

提交进仓库前要自己读这份 skill。团队会用它，云端的 Claude 也会跑它。启动方式写下来之后，可以用 `/verify` 检查改动不只是测试通过，在运行中的应用里也成立。桌面端还可以在 Browser 面板里打开应用并点一遍，你可以看着它做。

验证本身值得团队多投入。作者点到端到端测试、功能地图、性质测试、TLA+、Lean，以及多智能体对抗审查。给智能体一种验证自己工作的办法，能明显提高产出质量。

文档：Running and verifying your app；Previewing your app。

## 2. 把问题的完整版本交给 Claude

你说「修这个崩溃」，得到的是修好的那一个崩溃。你真正想要的是应用不再崩溃。这件事可以直接提出来。前提是 Claude 能看到你看到的东西：崩溃报告、哪个版本来自哪次提交、怎样复现。

作者的演示项目有 12 份崩溃报告。它把其中 11 份追到两个根因，复现并修好了这两处，并为两种情况写了测试。最后一份它说看不懂，并列出如果要每周自己做这件事，还需要哪些访问权限。

```
Look at the crash reports in crash-reports/ and find the causes behind most of them. Reproduce each one, fix it, and show me it no longer happens. Then tell me what access you were missing, so that you could do this every week without me.
```

不知道从哪开始时，把上一次让它做的小事提高一级。从「修这个测试」变成「修好我们所有不稳定的测试，并让它们保持稳定」；从「修这个 bug」变成「过一遍反馈队列，修好并验证每一个 bug」。

先选一个领域，仔细读它交出的前几处修复。特别看它对提示词最后一句的回答，那基本就是下一步该接上的东西。桌面端可以点提示框旁边的 +，找 Connectors。

## 3. 描述结果，步骤留给 Claude

人容易把过程写死：做这个、存到那个文件、再启动另一个智能体。Claude 通常会照你写的过程走，即使有更省事的路。更大的任务里，写清想要的结果、约束，以及怎样算完成，其余放开。

示例项目里，下面这次 CSV 导出原先大约 3.2 秒。Claude 分析后找出三个瓶颈，优化到大约 40 毫秒，并核对输出与原来相同。提示词没有指出瓶颈在哪。

```
The CSV export in src/export.js is too slow. Get an export of 20,000 readings under 100 ms, with the same output as today and every test still passing. How you get there is up to you. Show me the times before and after.
```

数字承担了很多工作，因为 Claude 能测量，并反复改到达标。可以选一个你觉得已经偏乐观的数字。更长的运行可以用 `/goal`，让另一个模型判断是否到达。没有数字时，换一种对照：一个失败的测试、一张截图，或上一版。约束要写明，例如「不要动这些文件」。只有步骤本身重要时才写步骤，例如发版。

文档：Give Claude a check to run。同类提示词见 Getting the most out of Opus 5.6。

## 4. 大任务开始前，让 Claude 先采访你

大任务里有许多你忘了说的决定，往往要等它已经替你做完才发现。小任务无所谓。连续跑几个小时的任务，如果最后才发现第一个猜测就是错的，代价很大。所以先让它问。

```
I want to let customers download their tide history as CSV from this project. Before you plan or write anything, look at the code, then interview me about what's still unclear. Ask one question at a time, start with the ones where my answer would change the design, and give me your best guess with each. Stop when the rest no longer matters, and sum up what we decided.
```

在上一条的项目里，Claude 先看了代码。第一个问题是：项目只负责生成文件，还是也要处理客户是谁、下载怎么进行。它同时给出了自己的最佳猜测，所以回答很快。

采访时人还在桌前，再把汇总交给云端会话。如果代码对你也是新的，可以先要一次 Thariq Shihipar 所说的「blind spot pass」：让 Claude 告诉你，那些你不知道自己不知道的事。

有些问题要等开工后才出现。可以在提示词里加上：

```
Keep an implementation-notes.md as you go. If you have to depart from what we agreed, take the safer option, write down what you did and why, and carry on. Read that file first when you come back.
```

## 5. 用第二个 Claude 挑战结论

让 Claude 验证自己的分析，等于让它验证自己的假设。更好的做法是把结论交给一个新的、隔离的子智能体，让它设法推翻。

在第 1 条的示例服务上，第二个子智能体启动了应用，并发送了若干错误请求。结果是一份结论清单，多数附上实际运行的命令，并改正了第一个子智能体的几条断言。结论里包括两种能让服务崩溃的方式。

```
Have one subagent list everything wrong with server.js. Then have a second, fresh subagent try to prove each finding wrong by running the code. Show me only the ones that survive, with what you ran.
```

两个子智能体比一个更贵，留给关键代码。写作也可以这样用：让第二个子智能体找没有依据的说法。桌面端的 Background tasks 面板能看到各自在做什么。

如果 bug 与竞态有关，例如两个 worker 争同一个任务，可以再进一步：让 Claude 用 TLA+ 模拟，找出导致问题的事件顺序，先在真实代码里复现，再尝试修复。作者指向自己的文章 Testing for coding agents。

文档：Best practices。

## 6. 用 Stop hook 在收尾时触发测试

加一个 Stop hook，在 Claude 准备结束时跑测试。有失败就回去修，避免回来时看到「完成」，构建却是坏的。

Stop hook 不要和提示词打架，并且一开始测试就应该是通过的。示例里，Claude 被要求只改一个文件，但修复需要改第二个文件。于是它一边遵守提示词，一边被 Stop hook 反复拦住，最后由 Claude Code 介入。

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "npm test >&2 || { echo 'Tests failed'; exit 2; }" }
        ]
      }
    ]
  }
}
```

写进 `.claude/settings.json` 并提交，桌面端和带这个仓库的云端会话都会执行。Project 里的线程不会，那里要靠 CI。连续拦截 8 次之后，Claude Code 会放行下一次并结束这一轮，所以图上显示的是 9。Claude 每用一次工具，这个计数会重置。测试套件慢，就只让 Stop hook 跑其中一部分。测试只覆盖你已经想到的情况，这一点要和第 1 条一起看。

文档：Stop hooks。

## 7. 同一处纠正了两次，就写成规则

在对话里纠正，当下没问题。下周换一个新会话，未必还记得，你可能又要重打一遍。所以同一问题纠正到第二次，就把它变成规则。

示例项目里有一个旧的日期辅助函数。Claude 用一行给出新辅助函数的名字和路径，并找到仍在使用旧函数的文件，把它标为可能的来源。

```
You used the old date helper again. Add a short rule to CLAUDE.md so this doesn't happen next time, say where the new helper is, and show me the line before you save it.
```

有时缺的不是规则，而是你有、它没有的东西。可以问：

```
What would you have needed to see to get this right the first time?
```

缺的可能是一份日志、一张工单或一份设计文档。接入一次，这个项目后续的任务都能用上。

`CLAUDE.md` 尽量控制在大约 200 行以内，更长会降低效果。完整流程改写成 skill。两者都在仓库里，云端会话也能拿到。定期清理 `CLAUDE.md`，至少在换新模型时清一次。可以用 `/doctor prompt-audit CLAUDE.md` 看哪些行会被删掉或改写，以及原因。你批准之前，它不会改任何内容。

## 8. 用平常语言告诉 auto mode 能做什么、不能做什么

auto mode 会自己决定动作，在提示框下方的模式选择里切换。要像对新同事一样，用平常语言告诉它能做什么、不能做什么。例如它不知道项目里某个文件夹不能被替换。

`soft_deny` 写不该做的事，`allow` 写它经常卡住的常见动作。软规则可以针对某一次动作，在你要求后被覆盖。硬规则 `hard_deny` 不能覆盖。

```json
{
  "autoMode": {
    "soft_deny": [
      "$defaults",
      "Deleting or rewriting anything under data/tide-archive/"
    ],
    "allow": [
      "$defaults",
      "Restarting the harbor-log dev server on port 4000"
    ]
  }
}
```

列表里始终保留 `"$defaults"`，否则会覆盖默认行为。配置写在 `~/.claude/settings.json`，不是项目里的 `settings.json`，后者会被忽略。桌面端和终端都从这里读取。云端会话跑在另一台机器上，读不到这份配置，要把规则写成仓库根目录 `CLAUDE.md` 里的普通句子，auto mode 也会考虑这些句子。

如果有一个文件夹永远不该被改，不要只靠 `soft_deny`。auto mode 通常会直接批准项目内的文件编辑，不检查这些规则。再加一条权限拒绝，例如 `Edit(data/tide-archive/**)`，并提交到仓库的 `.claude/settings.json`，这样带这个仓库的云端会话也会拿到。`soft_deny` 仍要保留，因为它覆盖 `rm` 这类 shell 命令。

终端里也可以在 `/permissions` 的 Auto mode 页配置，或用 `/auto-mode-setup` 生成初稿。

文档：configuring auto mode。

## 9. 长任务放到云端，合上电脑

长时间运行的任务不必留在笔记本上。在桌面端开始会话时，于 Cloud 下选一个环境。合上电脑后任务继续跑，可以在 claude.ai 或手机上查看。如果已经在本地执行到一半，打开会话标题旁的 ⋯ 菜单，选 Continue in cloud。

每个会话使用自己的仓库副本，所以可以同时跑很多个。如果想只跟一个 Claude 对话，而不是管理八个会话，可以用 Project 写明结果，让它启动、管理和汇报这些会话。Projects 仍是测试版，正在逐步开放。作者说团队里许多人现在 90% 以上的工作是这样做的。

GitHub 只需连接一次。先推送，云端才能从 GitHub 拉取当前分支。从桌面端迁到云端时，Claude 会收到对话摘要。对话框会标明文件是否会一起转移。

如果事情必须在本机跑，但你不必守着，可以用 Remote Control 在手机上看。在会话里输入 `/rc`，桌面端和终端都可以。笔记本要开着，会话要保持活动，因为它仍在笔记本上运行。要用 Claude 账号登录，不能用 API key。Team 或 Enterprise 需要 Owner 打开 Remote Control。

终端里用下面的命令启动云端任务：

```shell
claude --cloud "Fix the flaky test in auth.spec.ts"
```

`/desktop` 把会话移到桌面端。`claude --teleport` 把云端会话迁回终端。迁回前要提交或暂存本地改动，处在同一个仓库，并且 Claude 已经推送了它的分支。

作者还提到最近更愿意用语音跟 Claude 说话。Claude Duet 和 Claude Code 的语音支持，让他可以出去散步，把几个想法排好，回来时 PR 和视频预览已经就绪。Duet 适合主动推进的工作，做完会告诉他。

文档：Cloud sessions；Desktop；Remote Control。

## 10. 把重复杂事自动化

有些杂事不会结束：测试坏了，文档过时了，总还有死代码可删。同一件杂事已经让 Claude 做过两次，就把它设成云端的每周任务，笔记本合上时它也会跑。

桌面端在侧边栏的 Scheduled 里。点 New task，选 Cloud，选仓库，设成周一早上 9 点。提示词可以是：

```
Go through our recent CI runs and pick the flakiest test that doesn't have an open pull request yet. Fix its root cause. Then open a draft pull request showing that it failed before, and passes 20 times in a row now. If you can't find one, or can't reproduce it, skip the pull request and tell me what you checked.
```

适合作为第一件杂事的，是无聊、容易审查、而且不会真正结束的事。先在一个仓库里自动化一件事。如果它开出不好的 PR，可以手工改那一个，同时让 Claude 更新它的说明，否则下周还会再做一遍。

不必全部合并。作者写道，Boris Cherny 的每日杂事在几周里跨多个应用开了 388 个 PR，其中 180 个被合并，并且有人在审。需要 Claude 订阅和 GitHub 仓库，并计入用量。Claude 在 GitHub 上做的事记在你的名下。连接器默认全部带上，与任务无关的应去掉。这仍是研究预览。终端里对应的是 `/schedule`。

文档：Scheduled tasks。

## 11. 让 Claude 把 PR 准备到可以合并

改动做完之后，慢的往往是最后一段：开 PR、等测试、改一个错字、再等测试、回复评审意见。`/ship` 负责把事情推进到这一步，合并由你来做。

```shell
git status
/ship
```

先跑 `git status`，因为 `/ship` 可能提交所有未提交的改动，包括你忘了的临时文件。`/ship` 只按文件名查密钥，不查文件内容。桌面端里，`git status` 放在 Terminal 面板，`/ship` 放在对话里。

桌面端可以先出一张卡片，你点 Allow 之前不会提交或推送。会话要开着，机器要醒着，并且检出了该分支。`/ship low` 做更轻的审查，`/ship stop` 停止。如果在意自动合并，先关掉 auto-merge，避免检查通过后 PR 被自动合并。Claude Code 在独自工作时会拦住 Claude 自己的合并命令，但这不是保证。重要的话，保护该分支。

云端目前还没有 `/ship`。在会话里直接创建 PR，然后在 Changes 卡片标题旁的 ⋯ 菜单打开 Auto-fix。之后即使笔记本合上，Claude 也会处理失败的检查和评审意见。仓库需要安装 Claude GitHub App。

GitHub 需要 Claude Code 2.1.333 或更高版本（Windows 为 2.1.339），以及已登录的 GitHub CLI。`/ship` 不会在公开仓库里提交，那里要自己在分支上提交。公开仓库也要用终端跑 `/ship`，因为桌面端不会推送到公开仓库。GitLab、Bitbucket 和 Azure DevOps 需要 2.1.348 或更高版本。如果使用 API key 或云厂商，那里只能得到审查和有限的跟进。

文档：/ship；Auto-fix。

## 12. 完成之前，先定好你要审什么

长时间运行可能产出多到你审不过来的改动。读代码之前，先找出 Claude 的产出、遗漏和决定。

```
Before I read the code: which of these changes would be hardest to undo if it's wrong? For each change, show me what you ran to check it. Then list what you didn't check, and any decision you made that I should know about.
```

对第 3 条的导出改动，Claude 说明它只在一组数据上对比了新旧版本。它还指出原代码里一件奇怪的事：如果两个站点同名，同一分钟的数据会被合成一行。因为提示词要求输出保持不变，这一点被留了下来。合并前这两件事都值得知道。但这仍是 Claude 自己的说法，最好自己重做其中一项检查。

点 Changes 卡片上的行数（例如 +12 -1），可以在对话旁边打开 diff。悬停某一行并点 +，可以留下评论。评论发出后，Claude 会处理。不必逐行读它写的每一行代码，重点看错了很难或很贵才能撤回的改动，例如认证、计费、删除数据和迁移。其他改动用第 1、5、6 条的检查。

如果想在实现过程中询问进展，用 Cmd+;（Windows 为 Ctrl+;）打开旁路对话，或输入 `/btw`。它可以读到目前为止的会话，回答不会进入主对话。

云端会话的 diff 可能漏掉尚未推送的改动，可以让 Claude 提交并推送。终端里 `/diff` 在侧边栏打开改动。需要是 git 仓库，处于全屏模式（`/tui fullscreen`），终端宽度至少 110 列。

文档：Review changes in the desktop app；/diff。

## 结尾

大任务做完后，回想你还在哪里不得不替 Claude 插手。也许你替它贴了一份日志，或者替它做了一个本可以事先写下来的决定。只补上这一处，再把目标往大里推。

把没做成的事记下来，新模型出来时再拿出来试。不要因为觉得 Claude 会失败，就默认把任务缩小。把整件事交给它，一起找到边界。

## 和库内笔记的对照

- 第 1、5、6 条都在把「做完了」变成可检查的证据，对应 [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]] 和 [[100x-engineer-skill - 让 Agent 拿证据才算做完（2026-12-05）]]。
- 第 6 条的 Stop hook 可以和 [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]] 对照。
- 第 7 条「纠正两次就写成规则」与 [[提示词带点妄想 - 土豆姐 poteto 的 7 类可复制提示词（2026-12-23）]] 里的 shift left，以及 [[用好 AI 智能体的 40 个技巧 - Lauren Tan 与 Thariq 给 xQc 的直播经验（2026-12-22）]] 里把纠正记成规则，是同一类做法。
- 第 2、3 条把目标说成完整结果，并给出可衡量的数字，可以和 [[提示词带点妄想 - 土豆姐 poteto 的 7 类可复制提示词（2026-12-23）]] 第 1 条对照。
- 更早的 Claude Code 技巧汇总见 [[Claude Code 高效工作流 - 39 个实用技巧（2026-12-07）]]。
- 这篇长文在 [[AI工程日报/2026-12-27]] 有一条摘要，日报记录它由 @bcherny 转发。

## 坑与提醒

- 文中的半分钟、3.2 秒到 40 毫秒、12 份报告里的 11 份、388 个 PR 中合并 180 个，都是作者自己的示例或转述，本笔记没有独立核对。
- 「团队里许多人现在 90% 以上的工作这样做」是作者的说法。
- 配图没有逐张核对。正文已经写出各条的做法和可复制片段。
- `/ship`、Auto-fix、Projects、定时任务的版本要求和开放范围，以原文所链的 Claude Code 文档为准，产品行为可能随后变化。
- `/ship` 只按文件名查密钥，不查文件内容；它也可能提交你没打算提交的未提交文件。
