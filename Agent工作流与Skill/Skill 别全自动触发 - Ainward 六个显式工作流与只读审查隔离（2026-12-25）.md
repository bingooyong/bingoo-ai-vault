---
title: Skill 别全自动触发 - Ainward 六个显式工作流与只读审查隔离
date: 2026-12-25
tags: [Agent-Skills, Agent工作流, 代码审查, 上下文工程]
source: https://github.com/lastxuanain/ainward-skills
status: 本地待推
vault_target: Agent工作流与Skill/Skill 别全自动触发 - Ainward 六个显式工作流与只读审查隔离（2026-12-25）.md
---

# Skill 别全自动触发 - Ainward 六个显式工作流与只读审查隔离

## 一句话
重型工作流 Skill 不要靠语义自动触发抢上下文：改成显式命令按需启动；审查者只拿用户确认过的验收契约、不拿作者的辩护理由，并用宿主层只读权限兜底，而不是只靠提示词说“别改文件”。

## 来源与可信度
- GitHub 仓库 lastxuanain/ainward-skills（MIT，2026-12-24 仍在更新；核对时 6 Star、30 次提交）。以下为仓库 README 自述的设计与示例，未独立安装复现，效果当作者个案看。
- 兼容 Antigravity、Claude Code、Codex、OpenCode、Cursor；核心是 6 个显式按需 Skill，外加 1 个自动触发的 UI 规范 Skill。

## 具体做法（可复制）
1. **按生命周期拆 6 个显式入口**：`project-evolution`（看项目还缺什么）→ `plan-review`（动手前对齐）→ 写代码 → `work-report`（一屏交接）/ `agent-review`（独立审查）→ `code-sync`（跨分支移植）→ `repo-clean`（清 worktree/分支）。只有窄而明确的 UI 规范才自动触发。
2. **plan-review 先读真实代码再复述问题**：用 2–3 句大白话说清根问题，暴露“问的是 X、真正要的是 Y”的错位；只问真正卡住的岔路；交付文件/契约清单、有序步骤和可运行的验证命令，确认后再改代码。
3. **agent-review 做信息隔离**：派一个只读子 Agent，输入只有用户确认过的 Goal、岔路决定、Non-Goals、验证命令原文，不给作者的理由，避免审查者被说服；同时在宿主层禁写（Claude 禁 Write/Edit、Codex 用 read-only sandbox、OpenCode/Cursor 设 edit deny），通过只回 3 行，有 P0/P1 再进修复循环。
4. **work-report 一屏说清**：改了什么（带文件行号链接）、⚠️ 假设/捷径、真实验证状态（跑了什么、什么没验），不写流水账。
5. **repo-clean 分确定性与需判断两区**：能用脚本算清的（已合并分支、过期 worktree、`.env` 哈希一致）标安全区；要判断的打包成一张决策卡一次选完；删除前留恢复回执（分支名+commit SHA），走回收站/仓外备份。

## 适合谁 / 坑
- 适合：Skill 已装不少、开始误触发或常驻上下文膨胀，又想保留重型流程的人；接 [[Skill 先分谁能启动 - mattpocock 的 user-invoked 与 model-invoked 分工和钉 commit 安装（2026-12-18）]]、[[Skill 库大了先选再装 - S1Skills 把选型拆出 Agent 上下文（2026-12-24）]]。
- 坑：仓库很新、Star 少，`link.sh` 会往各宿主目录建符号链接并装审查子 Agent，装前按 [[Skill 装前先审计 - 看脚本数、联网主机和项目外写入、钉 commit 再装（2026-12-22）]] 先审脚本和写入面、钉 commit；插件装与 link.sh 二选一，避免双重加载。只读审查仍保留 shell 时，要靠审查前后 `git status` 核对兜底。
- 与 [[Agent 说做完不算 - 建造者不给自己打分、每条结论标证据等级（2026-12-20）]] 串联：建造者与审查者分离，且审查者连作者理由都不看。
