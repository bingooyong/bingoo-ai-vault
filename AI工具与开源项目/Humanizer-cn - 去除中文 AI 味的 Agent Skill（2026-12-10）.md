---
title: Humanizer-cn - 去除中文 AI 味的 Agent Skill
date: 2026-12-10
tags:
  - Agent-Skills
  - 文档写作
  - 中文写作
  - Claude-Code
source: https://github.com/xxjwxc/humanizer_cn
related:
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
  - "[[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]]"
---

# Humanizer-cn - 去除中文 AI 味的 Agent Skill

来源：V2EX 用户 gmsecnn 2026-12-10 的帖子，仓库 `xxjwxc/humanizer_cn` 同日核对：公开、MIT、7 stars、103 commits，是 blader/humanizer 的中文版。星数很少，成熟度按小项目看；价值在规则清单本身，不在社区规模。

核心一句：**它不是检测器，就是一份 `SKILL.md`，里面 31 条编辑规则，Agent 读完按规则改写中文，事实和确定程度不动。**

## 规则长什么样

- A–E 组 25 条管通用问题：假对比（「这不仅是……更是……」）、凑三段式、意义拔高（「标志着新时代」）、粗体当装饰、客服腔等。
- F 组 6 条专管中文：层叠的「的」、「进行＋动词」、被字句堆叠、四字词排比、「随着……的发展」式开头、套话收尾（「让我们拭目以待」）。
- 两条约束写在前面：事实、否定、条件、归因、确定程度一律保留，「可能」不改成「确定」；规则是检查线索不是词语黑名单，没问题的段落一个字不动。

## 怎么装

Claude Code：

```
/plugin marketplace add xxjwxc/humanizer_cn
/plugin install humanizer-cn@humanizer-cn
```

其他 Agent：`npx skills add xxjwxc/humanizer_cn --global --agent '*'`；CLI 不认的，把 `SKILL.md` 复制进它的技能目录。DeepSeek Harness 在插件页填仓库地址，装完重启 `dsh web`。

## 怎么用

- 输入 `/humanizer-cn`，或直接说「用 humanizer-cn 润色下面这段，保留技术评论的语气」。
- 指向文件也行：文件模式只改正文，代码块、命令、路径、链接、YAML 元数据不动。
- 只要意见就说「给建议，不改文件」；贴两三段自己写的东西当样本，改写会跟着你的句长和用词走。

## 适合用在哪

- 博客和文档的最后一遍润色：AI 起草的中文稿，发布前过一遍，删掉模板句式。
- 它改的是给读者看的文字，不针对 AI 检测器，作者明说检测器多半仍会标出输出，别拿它当过检工具。
- 规则全在仓库里，哪条不合口味自己改——这正是 Skill 形态的好处。
