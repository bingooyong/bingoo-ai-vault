---
title: 100x-engineer-skill - 让 Agent 拿证据才算做完
date: 2026-12-05
source: https://github.com/DeadInternetStudios/100x-engineer-skill
tags:
  - Agent-Skills
  - Claude-Code
  - Codex
  - Cursor
  - 验证
  - 工作流
related:
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
  - "[[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]]"
  - "[[CLI-Anything - 让任意软件变成 Agent 能直接调用的 CLI（2026-12-04）]]"
---

# 100x-engineer-skill - 让 Agent 拿证据才算做完

> 一句话：专治 Agent 说“做完了”但其实没做对。把需求拆成小块，每块都要形式化验证 + 第二个模型复审 + 证据报告，Agent 自己不能给自己打分。

## 它解决什么问题

- Agent 常犯的毛病：声称完成、实则关键行为没实现；只测 happy path；改 A 坏 B；把“跑通一次”当成“做完了”。
- 100x 的立场：**验证不能由干活的 Agent 自己做**。每块工作都要有可检查的证据，否则不算完成。

## 关键事实（已核实）

- 仓库：[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)，MIT 开源
- 作者自称前 Cursor 工程师；2026-11-23 建库，截至 2026-12-04 约 4,200+ stars、400+ forks，版本 0.1.3，状态 Beta
- 适用：Claude Code、Cursor、Codex、Pi；要求 Node.js 22+
- 共 12 个 skills，主 skill 为 `100x`，另有 `100x-adhd`、`100x-bakeoff` 等专项

## 八步流程

1. **Plan（计划）**：把一句话需求拆成小块（block），先排风险
2. **先啃最难的**：最有风险的部分先做，避免最后才发现走不通
3. **Build（实现）**：按块实现
4. **打磨界面**：UI/交互单独过一遍
5. **测关键部分**：只测关键行为，不追求全量覆盖
6. **第二模型复审**：换一个模型审代码和界面，凭截图和测试结果说话
7. **Close（收尾）**：未解决项单独登记，不许悄悄丢掉
8. **交付报告**：报告由保存下来的证据生成，不是 Agent 口头总结

## 验证机制：怎么“拿证据”

- **分块形式化验证**：每个 block 按六个属性验证——状态（state）、状态转移（transitions）、前置条件（preconditions）、后置条件（postconditions）、不变量（invariants）、活性（liveness），再检查块与块之间的接缝
- **验证台账**：验证结果记在 `verify/ledger.tsv`，每块的状态可查、可追溯
- **第二模型复审**：代码和界面由另一个模型审，结论必须有截图和测试作证
- **证据报告**：最终报告只写有证据的结论

## 安装与使用

```bash
npx skills add DeadInternetStudios/100x-engineer-skill --skill '*' -g
100x install
```

- 在 Claude Code 里也可以用 `/100x-setup` 完成配置
- 然后直接给 Agent 下任务，skill 会接管“拆块—验证—复审—报告”的流程

## 适合谁

- 用 Claude Code / Cursor / Codex 做真实项目交付的人，尤其是一个人维护多个项目、没空逐行审 diff 的场景
- 自己的 Agent 流程已经有 [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]] 这类检查点的人：100x 是把“验证门”做成现成 skill 的方案

## 坑与注意事项

- **Beta 软件**：2026-11-23 才发布，0.1.x 阶段，流程较重；改个小按钮也走全套八步就是浪费，适合“要交付”的任务，不适合随手小改
- **作者宣传数字未经独立验证**：作者自称每月交付 1,000+ PR、回滚率 <2%、30 天用 136B tokens、省 $250k 缓存费——这些是作者自述，没有第三方基准；把它当作“作者的用法”参考，别当成效果承诺
- **Token 消耗大**：分块验证 + 第二模型复审 = 同一任务要花更多 token；换来的是更低返工率，是否划算看你的任务价值
- **先在小项目试**：建议先拿一个非关键小功能跑通一次，确认 `verify/ledger.tsv` 和复审报告符合你的预期，再用到主项目上

## 和已有做法的关系

- 与 [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]] 同一思路：把“做完了”变成可测量的事；100x 是开箱即用的实现，验证门是自己搭检查点的通用方法
- 与 [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]] 互补：agent-kit 管“多 Agent 并行不打架”，100x 管“单个任务做得对不对”
- 与 [[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]] 呼应：100x 的 skill 本身就是跨 Claude Code / Cursor / Codex / Pi 的
