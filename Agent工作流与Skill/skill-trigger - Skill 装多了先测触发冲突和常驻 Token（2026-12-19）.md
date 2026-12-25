---
title: skill-trigger - Skill 装多了先测触发冲突和常驻 Token
date: 2026-12-19
tags:
  - ai/agent-skills
  - ai/agent
  - tools/cli
  - testing
aliases:
  - skill-trigger
source: https://github.com/fonecc/skill-trigger
---

# skill-trigger：Skill 装多了，先测触发冲突和常驻 Token

> 一句话：零依赖 Node.js CLI，离线约 1 秒查 `SKILL.md` 规范、常驻 Token 账单、多 Skill 触发冲突，不用起完整 Agent 会话试错。MIT、无遥测，仓库 2026-12-14 创建、还很新（核对时 2 stars），先当回归工具用，别当真实路由的裁判。

## 解决什么问题

Skill 越装越多时两个隐形坑：

1. description 写太长，常驻上下文（Always-On）Token 不知不觉被吃掉；
2. 新 Skill 或改两句 description，把旧 Skill 的触发抢了，平时发现不了，进真实对话才歪。

静态 linter 测不出多 Skill 打架，起完整 Agent 会话测又太慢。

## 怎么用

需要 Node.js 20+。

```sh
# 先看目录体检：哪些真能参与路由、Token 预算
npx @fonecc/skill-trigger ./skills

# 生成触发用例模板（每 Skill 2 正 2 负，改成真实请求）
npx @fonecc/skill-trigger init ./skills

# 失败用例归因
npx @fonecc/skill-trigger ./skills --explain

# 可选：测真实模型路由（需对应 API key）
npx @fonecc/skill-trigger ./skills --mode llm --provider openai
```

## 四件事

- **规范与发现检查**：重名、frontmatter 损坏、相对路径断链等，先输出 `Routing eligible: X/Y`——哪些真能参与路由。重名全部排除，不同分发目录分开扫。
- **Token 预算分开算**：Always-On（name+description，常驻）与 Body（触发后加载）分开估。分级参考：Always-On ≤120 为 A、>300 为 D；Body ≤2500 为 A、>7000 为 D。`references/` 按需加载不计入。
- **触发冲突诊断 `--explain`**：失败分类 `WRONG_SKILL` / `FALSE_TRIGGER` / `NO_MATCH` / `BELOW_THRESHOLD` / `EXCLUDED`，列前二候选和扣分原因（匹配词、name/phrase bonus、覆盖折扣、排除惩罚、cutoff）。改 description 前先看它，别盲改。
- **Claude Code 本地 Hook**：仓库带 `hooks/hooks.json`，`claude --plugin-dir` 挂载后改 `SKILL.md` 自动本地 lint，没问题静默、不调模型、不阻塞编辑；shell/外部编辑器改动不监听。

## 关键细节

- 本地模式是确定性离线路由模拟（BM25 排 name+description，中英混合），不是 Claude Code / Cursor 内部真实路由；`Not for ...` / `Do not trigger for ...` 会扣分、全匹配否决，但 `Do not trigger when ...` 这类条件不评估。
- description 重叠度 Jaccard >0.45 即使没用例也警告——装新 Skill 前先扫一遍就能发现撞车。
- 用例每条只测一个 primary skill 或 `NONE`，不测动作序列；跨格式请求先想清期望谁是主 Skill。
- CI：`--format json`，退出码 0 通过 / 1 lint 错误 / 2 用法或运行错误；`--strict` 时警告、无 Skill、准确率低于 `--min-accuracy`（默认 85%）也失败。GitHub Actions 一步 `npx @fonecc/skill-trigger ./skills` 即可。
- 仓库 `benchmarks/ecosystem/` 有 10 个公开 Skill 仓库的回归脚本，可本地复现（作者自述，未独立验证）。

## 坑与边界

- 本地模拟通过 ≠ 真实客户端会触发；最后仍要在 Claude Code / Cursor 里回放同一批 prompt 核对实际加载了哪个。
- 仓库很新、样本小，规则（尤其 YAML 子集解析：含 `: ` 的值要加引号或用 block）可能和你的写法冲突，先在副本目录试。
- Token 是估算分级，不是质量分；description 砍太短省 Token 但触发清晰度会掉，工具对 <60 字符和触发不清晰都会警告。

## 相关笔记

- [[Skill 先分谁能启动 - mattpocock 的 user-invoked 与 model-invoked 分工和钉 commit 安装（2026-12-18）]]：先分清谁能启动，再用本工具测会不会抢触发。
- [[纯文本 Harness 四件套 - 任务单、记忆、技能、验证，模型可插拔（2026-12-14）]]
- [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]

## 来源

- V2EX 帖（0xf1，2026-12-18）：经 Blogtrottr 摘要邮件收到，标题《写了个零依赖 CLI，用来查 SKILL.md 语法、算常驻 Token 账单和测多 Skill 触发冲突》
- GitHub：https://github.com/fonecc/skill-trigger （README 已核对，2026-12-19）
- npm：https://www.npmjs.com/package/@fonecc/skill-trigger
