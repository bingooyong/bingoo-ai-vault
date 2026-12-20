---
title: "Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）"
source: "V2EX 技术 digest 2026-11-27；chochox 发帖；smileboywtu/agent-audit 仓库"
created: 2026-11-27
published: 2026-11-27
tags:
  - Agent工作流
  - Agent安全
  - Claude-Code
  - Obsidian
  - 开源工具
aliases:
  - 2026-11-27 Agent Audit 本地安全护栏
---

# Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）

> 来源：V2EX 用户 chochox 2026-11-27 12:32 发帖《开源 Agent Audit：给 AI Coding Agent 装一层本地安全护栏（Shell AST 拦截 + 低误报敏感内容检测）》，见当日 V2EX 技术 digest（2026-11-27 13:54 UTC 发到邮箱）。仓库已在 2026-11-28 07:20 CST 核实存在：[smileboywtu/agent-audit](https://github.com/smileboywtu/agent-audit)，公开仓库，创建于 2026-11-27 09:04 UTC，当天只有 8 个提交、1 个 star、0 个 fork，当前 commit `27d44c0`。**仓库才建了一天，还没经过什么人验证，先当早期项目看，别直接挂主力工作区。许可证先存疑：帖子写的是 Apache-2.0，但 GitHub 仓库页显示的许可证是 Other（NOASSERTION），用进团队流程前先读一眼仓库里的 LICENSE 文件。**
> 相关已有笔记：[[Claude Code 2.1.332 - MCP 服务器 Skills 进入 Beta]]、[[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]]、[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]、[[DeepSeek super-agent 原型 - router 与 worker 分工]]

## 摘要

这是一个 Go 写的单二进制本地风控引擎，给 Claude Code、OpenCode、Pi、Cursor / Windsurf 等 AI Coding Agent 在本机操作之前先过一道关：**Shell 命令先解析语法树（AST）再决定拦不拦，<1ms，不靠大模型猜**；敏感内容（密钥、身份证号、银行卡、体检信息）用一个 307M 语义模型识别，号称能分清真实密钥和 `.env.example` 占位符、Git SHA、测试假 token。作者的出发点很具体，也是你现在的工作流里真实存在的风险：**Obsidian 笔记里常记着服务器地址、API Key、SSH / 数据库配置，让 Agent 搜笔记、整理资料时，一个 `grep` / `read` 就可能把整篇含真实凭据的笔记喂进模型上下文**；还有 Agent 排障时一句破坏性 `rm -rf`、`curl ... | sh`、改 `~/.ssh/authorized_keys`、把 `.env` / 私钥往外发。

## 1. 它能拦什么

- **高危 Shell 实时拦截：** 直接解析命令语法树，内置 5 大类 23 条确定性规则：`rm -rf /`、远程执行（`curl ... | sh`）、反弹 shell、提权、访问凭据文件。规则见仓库 `RULES.md` / `RULES.zh-CN.md`。
- **敏感内容检测（4 类）：** 凭据 / 密钥（API Key、AccessKey、私钥、数据库连接串、Token）、身份与证件信息（身份证号、护照号）、金融与支付敏感（银行卡号、账单明细）、个人健康与医疗隐私（体检报告、病历诊断）。
- **低误报是卖点也是待验证点：** 作者说传统正则看到占位符、哈希、测试夹具就报警，用两天就想关掉；他的 307M 双头语义模型带角色复核，README 贴的指标是 holdout F1 96.58%、误报率 1.55%、在哈希 / UUID / 占位符这类 hard 对比样本上误报率为 0、有效脱敏率 94.77%。**这些数字是作者自己跑的 benchmark（`BENCHMARKS.md`），没有第三方验证，先当作者说法记。**
- **策略三档：** `off / shadow / enforce`，覆盖工具、文件操作、内容、模型的黑白名单，还支持沙盒化的 CEL 表达式规则——比如专门禁止读取 Obsidian 某个私密目录或 `.env`。
- **放行必须人来点：** 误拦时在本机 CLI 或 WebUI 点一下临时放行；**刻意不暴露给 MCP**，防止 Agent 自己批准自己。放行授权一次有效（默认 5 分钟内重试 1 次，可调）。

## 2. 怎么接进你的工具链

- **本地单二进制，不用数据库、不用 Docker：** Go 编译，内置 SQLite（`~/.agent-audit/audit.db`，权限 0600）和双语 WebUI（`http://127.0.0.1:8767`）。
  ```bash
  go build -trimpath -ldflags='-s -w' -o agent-audit ./cmd/agent-audit
  ./agent-audit check --command "rm -rf /"   # 不用起 daemon 就能先测一条命令
  ./agent-audit init --write-config           # 生成 ~/.agent-audit/config.yaml（0600）
  ./agent-audit serve                          # 起 daemon + WebUI
  ```
- **Claude Code：** 原生 `PreToolUse` 实时拦截 + `PostToolUse` 审计，`~/.claude/settings.json` 里挂 `agent-audit hook claude-code --enforce`。
- **Cursor / Windsurf / Claude Desktop / OpenCode：** 通用 stdio MCP Proxy（`agent-audit mcp-proxy --enforce -- <原命令>`）套在 MCP 服务器外面；Pi 和 OpenCode 有轻量扩展钩子，在 `integrations/pi`、`integrations/opencode`。
- **策略还能让 Agent 自己管：** `serve` 同时起一个 MCP 管理服务（`127.0.0.1:8769/mcp`，loopback + token），Agent 可以用自然语言查审计日志、改 allowlist / denylist / CEL 规则；写操作有乐观锁、只允许归档不允许硬删，**一次性放行授权故意不开放给 MCP**。

## 3. 云端敏感内容检测：能用，但先想清楚再开

- **默认是关的：** 不配 endpoint 就不启用；本地 Shell AST 拦截和黑白名单不依赖它。
- **免费入口：** [zhisoft.top/agent-audit](https://www.zhisoft.top/agent-audit) 在线 Playground 免登录可试；注册领 API Key，每账号默认 500 次/天，作者称 Zero Data Retention（纯内存推理，不落盘、不写日志）。
- **模式：** 敏感内容默认 `mask`——在工具输出里把秘密替换成 `[REDACTED]` 再放行，不中断任务；也可设 `block / shadow / off`。
- **提醒：** 这条链路是把可能含真实密钥的文本发到作者自己的服务器上做推理。Zero Retention 是作者说法，没有独立审计；**先拿假密钥 / 脱敏样本在 Playground 上试效果，别一上来就把真凭据的流量接过去**。只想用本地拦截的话，完全可以不开这一项。

## 4. 和你手头工作的关联

- **Obsidian Vault 那条线：** 你让 Muse / Agent 整理笔记、搜资料时，Vault 里确实可能有带凭据的内容。作者点名的场景就是你的场景。`vault-organizer` 那类 Skill 是“怎么整理”，这个是“整理时别把不该给模型看的东西给出去”——一个 CEL 规则就能先把 Vault 里某个私密目录禁读。
- **ai-agent-cli 那条线：** [[Agent 管理哲学 - 本地 IM 替代硬编排 Runner]]、[[DeepSeek super-agent 原型 - router 与 worker 分工]] 讲的都是 Agent 怎么跑起来；这个讲的是 Agent 跑起来之后怎么不闯祸。特别是你那个 agent-runtime 要在沙箱里执行任务、回来提 MR，`shadow` 模式先跑一阵、看拦截记录再决定开 `enforce`，是比较稳的上线顺序。
- **Claude Ship 那条线：** [[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]] 里 Steward 自动修 CI 的前提是“修可以，批不行”；Agent Audit 的放行权只给人、不给 Agent，是同一条安全边界的另一面。
- **先用 `shadow` 再 `enforce`：** 作者自己也给了 shadow 模式（只记录不拦截）。新工具第一天，先 shadow 跑你的日常流程，看误报多不多、规则全不全，再切 enforce，别一上来就拦住正在跑的任务。

## 5. 同批 V2EX 其他值得记的（只记题目，不单独成篇）

- **Claude / ChatGPT Plus 批量货源：可过 Persona，带 API 自动化**（jinglaef，2026-11-27 13:52）：卖号广告，批发 Claude 和 ChatGPT Plus 账号，带 API 分发。**账号买卖类，按你 11 月 27 日定的新方向不进简报、不做笔记**，只在这里记一笔，说明它在同一批 digest 里出现过。
- **已获准访问 Claude CVP**（jinglaef，2026-11-27 12:07）：同样是卖验证渠道的帖子，留 Telegram 联系方式。同上，不做笔记。

## 待确认

- 仓库创建才一天、1 个 star，没有独立实测报告：Shell AST 拦截在你的真实命令上误报率如何、Claude Code Hook 接上去稳不稳，都还没人验证。
- 许可证：帖子说 Apache-2.0，GitHub 仓库页显示 NOASSERTION——以仓库 LICENSE 文件为准，进生产或团队流程前先确认。
- 云端敏感检测的 Zero Retention 和 benchmark 数字都是作者自述，未经独立验证；只用本地功能可以完全绕开这一项。
- 免费云端 API 跑在作者自己的机器上，帖子自己也说了推理速度还比较慢；500 次/天不够用可以找作者免费申请更高额度。
