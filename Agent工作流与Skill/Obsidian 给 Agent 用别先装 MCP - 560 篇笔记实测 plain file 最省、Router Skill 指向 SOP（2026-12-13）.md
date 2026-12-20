---
title: Obsidian 给 Agent 用别先装 MCP - 560 篇笔记实测 plain file 最省、Router Skill 指向 SOP
date: 2026-12-13
tags:
  - Obsidian
  - 知识库
  - AI-Agent
  - Agent-Skills
source: https://github.com/zhuyansen/awesome-obsidian-ai-skills
related:
  - "[[Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault（2026-11-30）]]"
  - "[[知识工厂 - 让 Agent 越用越懂你的业务（2026-12-01）]]"
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
---

# Obsidian 给 Agent 用别先装 MCP - 560 篇笔记实测 plain file 最省、Router Skill 指向 SOP

来源两条，均为 2026-12-12 更新：① zhuyansen/awesome-obsidian-ai-skills（160 个 Obsidian × Agent 项目清单，含端到端实测表）；② Mr.Milan 在 Medium 的个人 Obsidian + Agent 搭建全记录。实测为清单作者单次运行、个人经验为个案，均未独立复测。

## 实测结论：能直接读文件的 Agent，不需要 MCP

清单作者用 560 篇笔记的测试 Vault 问同样 15 个问题（找事实、跨笔记推理、日期、被后续笔记改掉的事实、Vault 里没有时要说没有），跑了 10 个工具、5 个跑通：

- **跑通的 5 个和「什么都不装、Claude Code 直接读文件」的对照组全部 15/15 答对**，差别只在成本：对照组 32,109 tokens，工具组 1.7–6.1 倍。
- 要 MCP 就选 mcpvault：直接读 Vault 文件夹、不依赖 Obsidian 开着，约 2.1 倍 tokens——这是给没有文件访问能力的客户端付的价。
- claude-obsidian 最便宜（1.7 倍），但它没改变答题方式（仍是 Agent 自己读文件）；装它是为了记笔记工作流，不是为了检索。
- 坑：mcp-obsidian 等 3 个高星工具依赖 Obsidian 桌面端开着 + Local REST API 插件，无头环境直接跑不了；obsidian-mcp 全对但 6.1 倍 tokens。

对本 Vault 的含义：笔记是公开 GitHub 仓库里的 Markdown，Agent 能直接读文件时，检索层不用再加；要补的是**入口地图和路由**，不是又一个 MCP。

## Router Skill：SOP 放 Vault，Skill 只留两行指针

Medium 作者的做法，解决「Skill 装太多、description 互相挤掉」：

1. Vault 根目录放 `00_Home.md` 入口地图（链到各文件夹的 MOC）和一份短 `AGENTS.md`（symlink 成 `CLAUDE.md`，各 harness 读同一份）：先读 Home 不许全库盲扫、可写/需审批/禁区文件夹分明、命名与 frontmatter 规范、改名删除走官方 Obsidian CLI 保双链。
2. 完整 SOP 和范例放 Vault 的 `03_SOPs/`，Skill 目录里只留一个两行 Router Skill，命中任务时把 Agent 指到对应子文件夹——常驻上下文只付指针的钱。
3. 私人内容单独 `99_Private/`：同时进 `.gitignore` 和 Agent 禁区名单；提醒一句——本地存储不等于本地 AI，云端 Agent 读到的笔记会发给模型厂商。
4. 夜间「园丁」任务：每天固定时间翻当天对话里用户纠正 Agent 的地方，规则清楚就更新 SOP 并提交 git，含糊的留一条待批问题到第二天早上；对外发布和 SOP 改动先过人审。

## 坑与限度

- 实测只有 560 篇、每工具跑一次，Vault 大到几千篇或问题更模糊时，语义检索的价值可能反转；结论适用「中小 Vault + Agent 有文件访问」。
- 清单的安全分级是模型读 README 打的分，不是人工审计；装任何 Skill/MCP 前自己读一遍，尤其带脚本和 hook 的。
- Router Skill 依赖 Agent 真去读指针指向的文件；SOP 写得太长同样会被跳读，关键规则放文件开头。
