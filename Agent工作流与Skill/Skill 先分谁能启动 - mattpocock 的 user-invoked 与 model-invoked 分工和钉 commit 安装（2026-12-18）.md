---
title: Skill 先分谁能启动 - mattpocock 的 user-invoked 与 model-invoked 分工和钉 commit 安装
date: 2026-12-18
tags:
  - ai/agent-skills
  - ai/agent
  - 工作流
  - 安全
source: https://fervorai.dev/articles/mattpocock-skills-keeps-coding-agent-from-starting-its-own-plans/
---

# Skill 先分谁能启动

> 一句话：Skill 分两类——改变计划走向的只能人手动触发，模型能自己拿的只放纪律类（TDD、review、查 bug）。再加一条：装 Skill 包别开自动更新，钉 commit 复制进仓库，更新当 diff 审。

## 来源与可信度

- Fervor AI 2026-12-17 读 mattpocock/skills（27 个小 Skill，MIT）后的拆解，作者核对了 README、`grill-me` 与 setup 的 SKILL.md；未逐个实测每个 Agent 是否尊重该标记。
- 仓库定位：小、可改、可组合，反对 GSD/BMAD/Spec-Kit 那种接管全流程的框架。

## 核心分工

| 类型 | 谁启动 | 放什么 | 例 |
|---|---|---|---|
| user-invoked | 只有人敲命令 | 编排：决定下一步做什么、改变工作形状 | `/grill-me` 访谈定方案、`/to-spec` 转规格、`/to-tickets` 拆票 |
| model-invoked | 人或模型按任务匹配 | 纪律：可复用的做事方法 | TDD、code review、diagnosing-bugs、grilling 方法本身 |

规则：user-invoked 可以调用 model-invoked，反过来不行，user-invoked 之间也不互调。

实现细节：`grill-me` 的元数据写 `disable-model-invocation: true`，正文只有一行转交共享的 `grilling`。即触发器薄、归人所有，方法可复用。

建议回路（README 未强制顺序）：grill → spec → tickets → implement（TDD，结尾自动 code-review）。

## 安装的坑：自动更新 = 别人改你的 Agent 指令

- Claude Code / Codex 插件版默认自更新，Copilot 建议配置 `autoUpdate: true`；Skill 不是被测试覆盖的代码，是 Agent 当作你的指令执行的东西，无审查更新等于无审查改行为。
- README 自带钉版装法，复制单个 Skill 的确切快照进项目：

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`<full-sha>` 换成你审过的 40 位 commit；`--copy` 落真实文件，可提交、可逐行比对下一版。

- setup 会改每轮都读的 `CLAUDE.md`/`AGENTS.md`（加 `## Agent skills` 块）、建 `docs/agents/`、可能建 issue 标签。它先给草稿——在新分支上跑，读完 diff 再合并，别一路点 yes。

## 套到自己的 Skill

1. **盘点现有 Skill/命令**，逐个标：模型可自启，还是只能人敲。凡改变计划、动很多文件、对外发消息/推送的，一律后者。
2. **触发与方法拆开**：编排命令只做薄触发，方法沉到 model-invoked 的共享 Skill，避免复制。
3. **第三方 Skill 钉 commit + --copy**，更新走 diff 审查；关掉插件自动更新或不用插件版。
4. **先装一个试**：如 `grilling`，在一个小功能上跑 grill → spec → tickets，慢的那几分钟正是省掉做错方向的成本。
5. 局限：`disable-model-invocation` 只是元数据，各 Agent 是否尊重不一；Skill 不证明执行质量，diff 仍要人看。

## 相关

- [[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]]
- [[小技能流水线别上自动管线 - FOZERY agent-workflow 的可选步骤与 verify（2026-12-15）]]
- [[Obsidian 笔记先分所有权再让 Agent 动 - kriscard Skills 的 Inbox、Atomic 与 MOC 分工（2026-12-17）]]
