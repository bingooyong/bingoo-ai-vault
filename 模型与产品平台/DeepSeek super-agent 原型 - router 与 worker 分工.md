---
title: "DeepSeek super-agent 原型 - router 与 worker 分工"
source: "V2EX 技术 digest, 2026-11-26；DeepSeek dsh-superagent 原型仓库"
created: 2026-11-26
published: 2026-11-26
tags:
  - DeepSeek
  - 多Agent
  - Agent架构
  - Grok-Bot
  - Claude-Duet
aliases:
  - 2026-11-26 DeepSeek super-agent 原型 router-worker 分工
---

# DeepSeek super-agent 原型 - router 与 worker 分工

> 来源：V2EX 用户 lordmanderly 2026-11-26 08:25 UTC（16:25 CST）发帖，读了 DeepSeek 10 月 31 日开源的 super-agent 原型代码后写的对比笔记；原文链接了 AgentConnect 的完整对比文章和原型仓库。原型仓库已在 2026-11-26 11:21 UTC 核实存在：[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)，创建于 2026-10-31，MIT 协议，24,640 stars，README 明确写着“仅供参考的研究原型，不是 DeepSeek 官方产品”，部分文章里讨论的设计在原型中尚未实现。
> 相关已有笔记：[[Grok Bot 配置 - 多Agent团队协同]]、[[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]]、[[Codex 额度收紧 - GPT-6.2 Sol 与 Astra 消耗变快]]
> 提醒：发帖人同时在做 AgentConnect（一个开源多 agent 编排工具），文中第三部分“踩过的坑”是他做自己产品时的经验，带有自家产品的视角；成本数据只做了方向性对照，见下文。

## 摘要

Agent 接进 IM 之后，同一件事的讨论散在私信、频道、线程里，还有好几件事并行。三种结构：每个对话一个 session（彼此不知情）、所有消息塞进一个大 session（跨对话能对上，但所有工作挤在一起）、把“收消息、判断归属”和“干活”拆开。DeepSeek 的原型选了第三种：Router（代码里叫 orchestrator）判断新事件属于哪件工作，Worker 在独立上下文里推进。Grok Bot 和 Claude Duet 是另外两种切法：前者按对话隔离上下文、由 primary Bot 主动 check-in 协调；后者把协调层做成界面（Everything 主对话汇总各 channel 的 task）。对正在做 agent-runtime 的人来说，这篇的价值在实现细节和成本消融，不在结论——作者自己也说，只能看方向，不能拿来给几家产品排高低。

## 1. 原型里的三个核心对象

- **Ticket**：一件工作；**Trigger**：进来的事件；**Thread**：同一个 PR 或 IM 话题里的连续事件。
- Router 叫 orchestrator，Worker 叫 worker。Router 判断新事件属于哪件工作，Worker 在独立上下文里推进，中间步骤留在它自己那里。
- 发帖人的比喻：像一名值班工程师同时跟进几件事——判断新消息归属的注意力就是 router，“正在做什么”的清单就是任务索引，每件具体工作交给一个 worker。

## 2. 值得抄的实现细节

- **状态全部落在 SQLite，不靠 Router 的上下文硬记。** Router 用分页读工具按资源路径取回需要的上下文；超长的 Worker 汇报会截断并附上读取指针——相当于把上下文窗口当 cache 管。
- **前台命令、任务等待都在 5 秒后自动转入后台**，结束后以新消息唤醒；代码里直接拦截 Router 执行 sleep。
- **对外发消息的回复工具只挂在 Router 上**，并且受引擎状态门禁约束；Worker 只能发一条简短的接单确认，其余全是内部汇报。飞书这类 IM 出口在发件箱代码里硬限 100 词，超了直接拒发。
- **准入先走确定性代码**：监听范围、按平台独立维护的白名单（明确不跨平台映射同一人身份），只有过了这些门槛、仍需要语义判断的候选事件才交给模型。
- 原型本身：TypeScript，`pnpm check` 跑类型检查、测试和构建；监听 GitHub 和（可选）飞书，有人请求工作就开 work item、在自己的 agent session 和目录里干活，最后以 PR 等形式在原对话里回复。README 的工作方式是“尽量少占人的注意力，只在必须有人行动或能用上结果时才说话”。

## 3. 成本：直通路由省了多少（只看方向）

- 口径先说清楚：**合成负载**，约 300 条消息、约 20 个工作请求，任务执行用耗时 stub 模拟，每种方案重复 5 次，数据集未公开。只能看方向性影响，**不能拿来给几家产品的真实成本排高低**。
- 最能说明协调开销从哪来的是直通路由的消融：把“已订阅线程的事件直通 Worker”去掉之后，任务完成时间不变，但 Router 的决定次数增加了约 30%，缓存读取量从 2323 万 token 涨到 3177 万，增幅约 37%。
- 吞吐测试：需要决定的 Trigger 到达速率从每分钟约 1 条升到约 40 条时，平均批次大小从 1.0 升到 2.8，单个决定分摊的推理时间从 6.4 秒降到 1.6 秒。

## 4. 另外两家的切法（作者对照产品界面总结，非开源代码）

- **Grok Bot**：按对话隔离上下文（app 聊天、Slack 线程、群聊）；Bot 的 memory 和云端计算机在同一个用户的 Bot 之间共享，再由一个 primary Bot 主动 check-in 并协调其余的。见 [[Grok Bot 配置 - 多Agent团队协同]]。
- **Claude Duet**：协调层做成了界面——最上面的 Everything 是主对话，汇总所有 channel 的 task 并标出所属 channel，每个 channel 有自己的对话和任务列表，memory 跨 channel 共享。默认很安静，只在 task 做完或需要决定时才在主对话里说话；有评测者提到，正因为它不出声，他把没办完的事忘了。

## 5. 作者自己踩过的三个坑（单会话结构里不会遇到）

1. **同频道兄弟任务撞车。** 两个间隔几分钟的告警分别指向共享同一节点的两个服务，派活时谁也不知道它们同源，结果开了两个 task，各自排查、各自改同一份配置、各自发起审批。后来把同频道里正在跑的兄弟 task 放进每个 task 的视野，但实测发现，即便提供了详情读取工具，task 仍会轻信派活时给的旧背景而跳过读取，只能把最新的一句状态摘要直接贴进列表里；即便如此，两个任务几乎同时启动、谁都还没写出发现时，照样挡不住。
2. **直接回复掉出追踪链。** 让协调层直接回答简单消息，能省掉为每句寒暄开 task 的成本；但协调层自己顺口问了一个需要人确认的问题却没开 task，后续对安静任务的定期回看就追踪不到它了。
3. **汇报合批换延迟。** 协调层忙的时候把任务回报攒进下一批，能省掉单独拉起一轮的开销，代价是人看到进展更新会略晚。

## 6. 和你手头工作的关联

- [[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]] 讲的是本地 IM 替代硬编排；这篇的 router-worker 是同一问题的另一解：**不要一个大 session，也不要每个对话各管各的，而是 router 只管分流、worker 各自推进、状态落库**。做 agent-runtime 时，SQLite 落状态、直通路由、5 秒转后台这三点可以直接参考。
- Grok Bot 那篇是多 Agent 团队的配置，这篇补上了它背后的协调结构：primary Bot check-in 协调 vs router 分流，是两种不同的协调拓扑。

## 7. 同批 V2EX 其他值得记的（均为单人报告，未核实）

- **GPT 额度又重置了**：lixintcwdsg，2026-11-26 07:53 UTC（15:53 CST）：“Banked reset is online，27 分钟前，发放飞快，估计 gemini 4 带来的压力很大”。接得上 [[Codex 额度收紧 - GPT-6.2 Sol 与 Astra 消耗变快]] 的额度线。
- **GPT-6.2 上线时出现计费错误**：yxy19980304，2026-11-26 09:00 UTC（17:00 CST），转述 Tibo（@thsottiaux）的帖子，称这种计费错误也会出现，用模型时消耗量应该会上升。转述的转述，未核实，先当信号。
- **Harness 对比提问**：NewConn，2026-11-26 09:10 UTC（17:10 CST），问 `oh-my-openagent` 和 `DeepSeek Harness` 的体验：同样任务，DSH 耗时是裸 OpenCode 的两倍还多，OpenCode + OmO 也比裸 OpenCode 更长，但产出质量没有明显区别。单人体验、无结论，待观察。
- **被封过 Claude 号的电脑怎么处理**：chirsxp，2026-11-26 09:36 UTC（17:36 CST），提问帖：清除 Cookie、LocalStorage、IndexedDB、缓存，删浏览器保存的密码和自动填充，卸载/重置相关扩展，新建浏览器 Profile 或换浏览器。用户建议，未经核实。
