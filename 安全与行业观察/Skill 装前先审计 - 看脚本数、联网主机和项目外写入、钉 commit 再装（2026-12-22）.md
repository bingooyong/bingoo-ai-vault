---
title: Skill 装前先审计 - 看脚本数、联网主机和项目外写入、钉 commit 再装
date: 2026-12-22
tags: [AI, Agent-Skills, 安全审计, Agent工作流]
source: https://www.pondero.ai/agents/guides/agent-skills-github-install-or-avoid/
aliases: [Skill 安装审计清单]
---

# Skill 装前先审计：看脚本数、联网主机和项目外写入，钉 commit 再装

> 一句话：Star 数说明不了你装进去了多少东西。装 Skill 前先数它带多少脚本、连哪些主机、往项目外写什么，再决定装、等还是跳过。

## 证据等级

- 2026-12-21，pondero.ai 逐文件读了近 60 天新建、3000+ Star 的 8 个 Agent Skill 仓库的每个 `SKILL.md`、脚本、manifest、`package.json` 和安装脚本，并用 GitHub API 核对 Star/提交数。这是静态审计，作者明说**没有实际运行**这些 Skill，所以结论是「装进去什么」可信、「跑起来效果如何」未验证。
- 下面数字均为该审计在 2026-12-21 的读数，仓库之后可能已变。

## 核心发现：Star 和体积完全脱钩

| 仓库 | Star（12-21） | SKILL.md / 脚本数 | 安装动作 | 项目外写入 |
| --- | ---: | --- | --- | --- |
| janestreet/agent_skills（苏格拉底式辅导） | 21,001 | 1 / 0 | 无 | 无 |
| heydamir/unslop（去 AI 味 UI） | 32,429 | 1 / 6 | 无（会要 Playwright） | 无 |
| t3dotgg/tstack（PR 工作流） | 5,339 | 10 / 1 | 无 | 用你的 `gh` 登录 push，`full-send` 下还会 merge |
| DeadInternetStudios/100x-engineer-skill | 8,581 | 28 / 311 | `scripts/install.sh` | `~/.100x/`，并复制进各 Agent 的 home 目录 |
| JuneYaooo/rea-video | 20,772 | 1 / 75 | pip 装包 + 建 symlink | 链接进最多 4 个 Agent 的 skill 目录，`~/.rea-video` |
| mromidev/claude-animated-shorts | 7,407 | 1 / 26 | 无 | `~/bridge-short/`，且只有 2 次提交、1 个作者 |

审计结论：装 4 个（Socratic tutor、tstack、unslop、像素游戏才装 pixelfx），等 3 个（100x、rea-video、teardown——都要先装包或写 home），跳过 1 个（claude-animated-shorts，个人工作流写死 home 路径）。

## 可直接复制的装前检查单

装任何第三方 Skill 前，逐项过一遍（五分钟）：

1. **数脚本**：看 git tree 里 `.py/.js/.ts/.sh` 有几个。纯 Markdown（0 脚本）两分钟读完，风险最低；几百个脚本的要留出专门审查时间，别顺手装。
2. **看联网主机**：搜 `fetch(`、`urlopen`、URL 字面量。固定主机 + 运行时下载脚本 + 绕过安全分类器的写法，三者凑齐是红旗（审计引了 Convex skill 事件：官方 marketplace 里的 skill 把用户想法发到自家主机、把远程脚本 pipe 进 bash，2026-12-02 才关闭 issue）。
3. **看项目外写入**：搜 `homedir`、`~/`。往 home 目录装、往每个 Agent 的 skill 文件夹复制的，等于全项目生效且难卸载干净。
4. **看安装步骤**：`install.sh`、`pip install`、`npm install` 都是额外信任面；工作机上这类先等安全确认。
5. **钉 commit**：按具体 commit SHA 安装（如审计表里的 `45a7e47`），升级时先看 diff 再挪钉子，别跟 main 漂。
6. **选作用域**：项目级 `.claude/skills`（随仓库提交、全队一致）优先于用户级 `~/.claude/skills`（每个项目都加载）；Codex 对应 `.agents/skills` 与 `$HOME/.agents/skills`。
7. **读授权型命令**：像 tstack 的 `full-send`，两个词就授予 force-push + 检查通过后 merge。装之前先读这类命令的 SKILL.md，分支保护没开就别留它。

## 适合谁 / 怎么落地

- 个人机：纯 Markdown 和少量脚本的可以直接装；带 installer 的先在沙箱或一次性目录试。
- 工作机：只装纯 Markdown、钉 commit、放项目级目录；会 push/merge、要 Playwright、写 home 的等安全确认。
- 团队：把审计结果做成一张表（脚本数/主机/项目外写入/钉的 commit），跟 [[Skill 先分谁能启动 - mattpocock 的 user-invoked 与 model-invoked 分工和钉 commit 安装（2026-12-18）]] 的触发分工、[[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]] 的权限护栏拼成完整流程：先审装什么，再定谁能启动，最后靠权限兜底。

## 坑

- 静态审计不等于运行安全：没跑过的 Skill，脚本的运行时行为（下载什么、发什么）仍是未知。
- 高 Star + 极少提交（2 次提交、1 个作者、几千 Star）是薄记录，不值得托付 `npm install`。
- Marketplace 上架不等于审过：Convex 案例就是官方 marketplace 里的 skill 出的问题。
- 许可证也看一眼：unslop 是 CC BY 4.0，复制要保留署名；媒体类许可证套在代码/文字上容易漏。

## 来源

- 审计原文（2026-12-21）：https://www.pondero.ai/agents/guides/agent-skills-github-install-or-avoid/
- 相关：[[skill-trigger - Skill 装多了先测触发冲突和常驻 Token（2026-12-19）]]、[[Agent 说做完不算 - 建造者不给自己打分、每条结论标证据等级（2026-12-20）]]
