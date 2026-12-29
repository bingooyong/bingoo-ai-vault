---
title: 治 Agent 假绿测试 - TDLE 的 Reject 契约、@covers 认领与规则做减法
date: 2026-12-22
tags:
  - ai/agent
  - agent-skills
  - 验证
  - 测试
source: https://github.com/HugoSkylight/truth-driven-lifecycle-engineering
vault_path: Agent工作流与Skill/治 Agent 假绿测试 - TDLE 的 Reject 契约、@covers 认领与规则做减法（2026-12-22）.md
---

# 治 Agent 假绿测试 - TDLE

> 一句话：TDLE（Truth-Driven Lifecycle Engineering）治的不是「Agent 不会写代码」，而是四个复合失效——跨会话失忆、Spec 漂移、测试假绿（空函数、永真断言、无条件跳过、没装属性测试库却声称写了 PBT）、AGENTS.md 规则补丁膨胀。它的答案不是再加提示词，而是把验收写成机械可查的契约：契约里显式写 `Reject:`（什么算失败），测试用 `@covers(...)` 反向认领契约条目，独立检查器 `ssot-lint` 用 AST 抓漏认领、空壳测试和伪 PBT。

## 来源与可信度

- V2EX 2026-12-21 作者 hugo594 自述帖 + GitHub 仓库 HugoSkylight/truth-driven-lifecycle-engineering，README 已核对（2026-12-22）。
- 证据边界：仓库 2026-12-17 才建、12 Star、16 个提交、1 个 release，MIT 协议。作者称做法沉淀自生产级 Monorepo，这是作者个案、未经独立核实。项目极新，16 个 Skill + hooks + scripts + 预编译二进制的安装面不小——按 [[Skill 装前先审计 - 看脚本数、联网主机和项目外写入、钉 commit 再装（2026-12-22）]] 的标准，装之前先数脚本、看联网主机和项目外写入、钉 commit（核对时 main 为 7ab8f19），不要直接 `curl | sh`。更稳的用法是先借契约格式，不整套装。

## 核心做法

1. **零反向依赖**：TDLE 适配仓库，仓库不依赖 TDLE；CI 里不用装它的插件、不用写私有配置，删掉 TDLE 后原有代码、测试、原生 CI 仍独立通过。这是它和多数 SDD 框架最大的区别，也是敢试的前提。
2. **四档渐进接入**：档 A 零新增文档当天起步（只用 playbooks 和评审）；档 B 只给一个高危模块写一份约 25 行黑盒契约；档 C/D 才上完整的 L1–L4 SSOT。存量老仓不用先补历史文档债。
3. **机械反假绿（ssot-lint）**：契约的验证账本里每条 FT/PBT 都写 `Reject:` 防线（例：金额非正时必须抛错且状态不变，Reject: 静默接受或改了状态）；测试用 `@covers(契约slug/FT-01)` 认领。检查器用 Go `go/ast` + `ast-grep` 抓：条目无人认领、`@covers` 指向不存在的 ID、无断言的空壳测试、无条件 skip、声称 PBT 却没有真生成器（`rapid` / `hypothesis` / `fast-check` / `proptest!`）。中英文契约标题都支持。
4. **跨模型异族评审（ssotctl peer）**：实时探测本机 Claude Code / Codex / OpenCode / Gemini / Antigravity 等宿主，按实际生效的模型家族自动排除同族自审，并用只读或隔离的 git worktree 边界跑评审。
5. **负熵规则减法（retro）**：扫跨宿主会话日志找摩擦，优先做减法——`PRUNE` 删陈旧规则、`MERGE` 合重复、`PROMOTE` 把散文规则升格为静态 lint 后删原文——并用留出样本防规则过拟合。AGENTS.md 只许变短，不许只增不减。

## 怎么借用（不整套安装的版本）

- 挑一个最容易被 Agent 糊弄的模块，写一份 `docs/contracts/<slug>-contract.md`：边界与非目标、不变量、验证账本（每条 FT 写清正常行为 + `Reject:` 失败候选）。
- 给现有测试加 `@covers(<slug>/FT-xx)` 注释认领；账本里没人认领的条目，就是测试覆盖的真实缺口——先看这个清单，再决定补不补测试。
- 在 CI 或提交前加一个最简检查：契约条目 ID 集合与测试 `@covers` 集合做差集，非空就报错。这一条不用装 TDLE，几十行脚本就能跑，先验证价值再考虑 ssot-lint。
- AGENTS.md 治理照抄 retro 的减法：每加一条散文规则，先问能不能变成 lint/检查脚本；能变的升格后删散文，不能变的才留，并定期删过期条目。
- 评审分工照抄异族原则：写代码的模型家族不审自己的代码，换另一个家族的 Agent 做只读评审。

## 与已有笔记的关系

- [[老代码先建事实卡再让 Agent 改 - dw-system 的 ctx 代码事实层与四问分流（2026-12-21）]]管动手前的事实供给，TDLE 管验收侧的契约与假绿拦截；一个防「不知道」，一个防「装知道」。
- [[Agent 说做完不算 - 建造者不给自己打分、每条结论标证据等级（2026-12-20）]]是原则（建造者不给自己打分），TDLE 的异族评审 + ssot-lint 是这条原则的机械实现。
- [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]讲验证门要可测量，`Reject:` + `@covers` 差集就是一个现成的可测量门。
- [[Skill 装前先审计 - 看脚本数、联网主机和项目外写入、钉 commit 再装（2026-12-22）]]是装 TDLE 本身之前要过的那一关：16 个 Skill 和安装脚本先审计、钉 commit，再谈试用。
