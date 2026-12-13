---
title: Open Mercato Skills - 真实 ERP 跑出来的 Agent 流水线、停在 PR 之前
date: 2026-12-12
tags:
  - Agent-Skills
  - Agent工作流
  - Coding-Agent
  - 验证门
source: https://github.com/open-mercato/skills
type: 实战经验
related:
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[多 Agent 并行开发别共用一个线程 - 六个 Agent 烤糊一台 Mac 之后的重建（2026-12-11）]]"
---

# Open Mercato Skills - 真实 ERP 跑出来的 Agent 流水线、停在 PR 之前

> 核心观点：这不是又一份 Skills 清单，而是一条在真实产品里跑通的交付流水线被抽出来开源。作者称它在 Open Mercato ERP 里产出了约 80 万行代码、1700+ 合并 PR、4000 个单元测试（仓库自述，未独立核实）。可复制的不是 74 个 Skill 全装，而是它的结构：**先 setup 生成仓库自己的配置，再 plan → implement → review → QA gate → merge，且有一条“停在 PR 之前”的 staged 路径。**

## 怎么装、怎么跑

```bash
npx skills add open-mercato/skills --skill '*'
```

- 不想全装就去掉 `--skill '*'` 交互式挑。支持 Claude Code、Cursor、Codex 等 22+ 编码 Agent（经 skills.sh）。
- 每个仓库只跑一次 `/om-setup-agent-pipeline`：它检查默认分支、验证脚本、GitHub labels，问几个问题，写出 `.ai/agentic.config.json` 并生成 `SDLC.md`。后面所有 Skill 都读这份配置——这是关键，流水线先适配你的仓库，而不是让你适配流水线。
- 然后交付：`/om-auto-create-pr "add rate limiting to the login endpoint"`。Agent 先写执行计划、在隔离 worktree 里分阶段实现、跑你的验证命令、自审 diff，最后开一个带标签、已评审的 PR。

## 三条入口，汇到同一道门

- 给任务简报：`om-auto-create-pr`
- 给 spec：`om-auto-write-spec` 写、`om-auto-implement-spec` 做
- 给 GitHub issue：`om-auto-fix-issue` 先分类，bug 走 autofix 链，功能先解决 spec 再实现，同一个 PR

所有路径最后都汇到同一个 review loop 和 QA gate。每个产出 PR 的 Skill 都以 `PR: #<number> (link: <url>)` 一行收尾，下一个 Skill 消费这一行；也会先检查前一个 Skill 是否已开 PR，续上而不是重复开。

## 最值得抄的一条：停在 PR 之前

不想让 Agent 直接发 PR 的团队，有 staged-only harness：

```bash
/om-setup-agent-harness
/om-fix-issue-multi 1234
/om-implement-feature "harden account export retention" --profile high-assurance
```

它停在：HEAD 不变、一个已验证的 staged diff、一份备好的 PR body、一个绝对 worktree 路径。发布仍是人单独做的明确动作。`multi` 轴还会让多个不同厂商的评审模型并行审同一份 rubric，输出 model-by-finding 矩阵。

这条对个人项目同样有用：让 Agent 把活干到“可审查的 staged 状态”，人看完再决定发不发，而不是在自动 PR 和纯手动之间二选一。

## Spec 流程的七个动词

Explore → Propose → Agree → Apply → Verify → Ship → Archive。比常见的 propose/apply/archive 多了 Agree（go/no-go 裁决）和 Verify（review + QA gate）两道门；改已有行为时，先用 characterization test 冻结旧行为（在未改代码上先通过），再改。

## 坑

- 几个 Skill 会驱动真实浏览器（`om-prepare-test-env`、`om-integration-tests`、`om-auto-qa-pr`），skills.sh 校验可能标 Medium/High risk。装之前先读这几个 Skill 再跑。
- 74 个 Skill 全装对个人小项目偏重；先挑 setup + auto-create-pr + review + QA 这一条链试一个真实任务，再决定要不要扩。
- 80 万行 / 1700 PR 是仓库自述的规模数字，没有第三方核实；把它当“这条流水线确实被长期用过”的信号，别当效果保证。
- 更新后要跑 `/om-apply-upgrade-notes` 做迁移，它保留本地改动；别只 `npx skills update -p` 就完事。

## 来源

- https://github.com/open-mercato/skills （2026-12-11 更新，MIT）
