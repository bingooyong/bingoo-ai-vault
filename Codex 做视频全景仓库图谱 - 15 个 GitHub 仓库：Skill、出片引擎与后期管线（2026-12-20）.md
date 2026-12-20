---
title: "Codex 做视频全景仓库图谱 - 15 个 GitHub 仓库：Skill、出片引擎与后期管线（2026-12-20）"
source: "https://x.com/MarkBaii/status/2134524599576690720"
author: "MarkBai｜鲸鱼娘的人类运营 (@MarkBaii)"
created: 2026-12-20
published: 2026-12-20 13:41
tags:
  - Codex
  - Agent-Skills
  - AI视频
  - 视频生成
  - GitHub
  - Remotion
  - 自媒体
aliases:
  - Codex 做视频 全景仓库图谱
  - Codex 视频 15 个仓库
related:
  - "[[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]"
  - "[[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]"
  - "[[Codex 额度收紧 - GPT-6.2 Sol 与 Astra 消耗变快]]"
---

# Codex 做视频全景仓库图谱 - 15 个 GitHub 仓库：Skill、出片引擎与后期管线（2026-12-20）

> 来源：MarkBai｜鲸鱼娘的人类运营 (@MarkBaii) 于 2026-12-20 13:41（UTC+8）发表于 X
> 原帖：https://x.com/MarkBaii/status/2134524599576690720
> 原帖附一张《Codex 做视频 全景仓库图谱》图（以 20 秒视频形式发出），图谱标注「15 GITHUB REPOS · 551.7K STARS · 2026.12」。

## 摘要

原帖面向「想用 GPT-6.3 Astra 帮你做视频、做自媒体账号」的人，整理了 15 个与 Codex / Claude Code 做视频相关的 GitHub 仓库，分三块：

1. **Codex 专属视频 Skill（01–08，8 个）**：放进 Codex 的 `skills/` 目录；
2. **出片引擎（09–12，4 个）**：写进 `AGENTS.md`，让 Astra 调用；
3. **后期管线（13–15，3 个）**：剪静音、语音转字幕、代码合成。

作者原话：「15 个仓库我逐个核实过：Skill 放进 Codex 的 skills 目录，引擎写进 AGENTS.md，再让 GPT-6.3 Astra 开持续执行自己验收。」（此为作者自述，本笔记未逐个复测各仓库效果。）

核心思路一句话：**一半视频 Skill，一半出片引擎，Astra 持续执行自查。**

## 工作流总览

图谱给出的三层分工：

| 步骤 | 放什么 | 作用 |
| --- | --- | --- |
| ① | Skill 放进 `skills/` | 告诉 Codex「怎么做视频」的方法与镜头规范 |
| ② | 引擎写进 `AGENTS.md` | 告诉 Codex 用哪个渲染引擎出片、怎么调用 |
| ③ | Astra 持续执行自查 | 批量出片时自己渲染、自己检查 |

### 正确打开方式：3 步跑通

1. 先装 **01 video-shotcraft**、**03 ffmpeg-skill** 两个 Skill，再把 **09 HyperFrames**、**10 Remotion** 写进 `AGENTS.md`；
2. 让 GPT-6.3 Astra 出 **10 秒样片**，人工验收画面与字幕；
3. 样片过了，再开**持续执行**批量出片，让它自己渲染、自己查。

- **推荐起步组合**：`01 + 03 + 09 + 10`
- 图谱提醒：别 15 个一起装（「先跑通一条再扩展」）。

```mermaid
flowchart LR
  A["01 video-shotcraft + 03 ffmpeg-skill<br/>放进 skills/"] --> B["09 HyperFrames + 10 Remotion<br/>写进 AGENTS.md"]
  B --> C["Astra 出 10 秒样片"]
  C --> D{"人工验收<br/>画面与字幕"}
  D -- 不通过 --> C
  D -- 通过 --> E["开持续执行<br/>批量出片、自己渲染自己查"]
```

## 15 个仓库清单

> Stars 为原帖 / 图谱 2026-12 的引用值；「GitHub 核对」为 2026-12-20 通过 GitHub API 读取的当前 Stars 与许可证，仅供参考。

### 一、Codex 专属视频 Skill（01–08）

放进 Codex skills 目录。图谱统计：8 个仓库合计约 148.2k Stars。

| # | 仓库 | 定位（原帖说明） | 原帖 Stars | GitHub 核对（Stars / 许可证） |
| --- | --- | --- | --- | --- |
| 01 | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 给 Claude Code 和 Codex 的视频 Skill，124 种镜头卡，Remotion 出电影感产品宣传片 | ⭐28k | 28,010 / Apache-2.0 |
| 02 | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | 把任何视频逐镜头逆向拆解：怎么拍的、怎么用代码复刻，拆完直接让 Codex 重做 | ⭐20k | 20,462 / Apache-2.0 |
| 03 | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 给 coding agent 的本地剪辑器，41 个 FFmpeg 工具 + MCP 服务，Codex 直接调用 | ⭐18k | 17,964 / MIT |
| 04 | [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | 丢一个主题，出来一条带旁白的讲解视频，Codex Skill | ⭐4.2k | 4,185 / 自定义（NOASSERTION） |
| 05 | [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 180+ 视频 Skill 和工具包清单，Claude Code、Codex 都能装，找新工具先翻它 | ⭐4k | 4,059 / 自定义（NOASSERTION） |
| 06 | [latent-spaces/brag](https://github.com/latent-spaces/brag) | 项目刚做完？一句话生成发布宣传视频，专为 coding agent 设计 | ⭐24k | 24,549 / MIT |
| 07 | [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 开源版 Motion / CapCut 替代，参考视频转可编辑动效 | ⭐20k | 20,397 / Apache-2.0 |
| 08 | [openai/skills](https://github.com/openai/skills) | OpenAI 官方 Codex Skill 目录，装 Skill 的正规入口 | ⭐30k | 30,521 / 未标注 |

### 二、出片引擎（09–12）

写进 `AGENTS.md` 让 Astra 调用。图谱统计：4 个仓库合计约 355.0k Stars。

| # | 仓库 | 定位（原帖说明） | 原帖 Stars | GitHub 核对（Stars / 许可证） |
| --- | --- | --- | --- | --- |
| 09 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HTML/CSS/JS 写画面渲染 MP4，自带 agent skills（图谱中高亮） | ⭐110k | 110,694 / Apache-2.0 |
| 10 | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | React 逐帧做视频，1 号 shotcraft 就跑在它上面（**商用有自己的许可证**） | ⭐80k | 80,442 / 自定义（NOASSERTION） |
| 11 | [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | Python 科普动画，3Blue1Brown 同款 | ⭐44k | 44,547 / MIT |
| 12 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 3D 场景直接渲染成高质量视频素材 | ⭐121k | 121,739 / MIT |

### 三、后期管线（13–15）

剪静音 · 语音字幕 · 代码合成。图谱统计：3 个仓库合计约 48.5k Stars。

| # | 仓库 | 定位（原帖说明） | 原帖 Stars | GitHub 核对（Stars / 许可证） |
| --- | --- | --- | --- | --- |
| 13 | [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | 自动剪静音废话 + 生成字幕，口播救星 | ⭐6.5k | 6,513 / Unlicense |
| 14 | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | 超快本地语音转文字，自动字幕核心引擎 | ⭐27k | 27,633 / MIT |
| 15 | [Zulko/moviepy](https://github.com/Zulko/moviepy) | Python 代码剪视频：切割、合成、字幕一条龙 | ⭐15k | 15,360 / MIT |

## 按用途速查

- **产品 / 项目宣传片**：01 video-shotcraft、06 brag
- **拆解并复刻别人的视频**：02 rea-video、07 openmotion
- **讲解 / 科普类视频**：04 anything2explainer、11 Manim
- **本地剪辑与格式处理**：03 ffmpeg-skill、15 MoviePy
- **口播去废话、配字幕**：13 auto-editor、14 faster-whisper
- **3D 画面素材**：12 Three.js
- **找更多视频 Skill**：05 awesome-claude-video-skills、08 openai/skills

## 原帖补充要点与延伸

- **许可证注意**：原帖特别标注 Remotion「商用有自己的许可证」，做商业 / 自媒体变现前先看 Remotion 的许可条款。
- **评论区的实操建议**（其他用户回复，非作者观点，仅供参考）：
  - 10 秒样片最好挑最难的一段——字幕最长、镜头切得最快、旁白压着配乐的地方；只拿片头试，正片一跑才发现字幕放不下。（[@Ivenshao123](https://x.com/Ivenshao123/status/2134545535113826464)）
  - 先按作者说的只装 1 和 3 跑 10 秒样片，字幕对不上就别开批量，否则会渲染出一堆废片。（[@CoRAZON25477](https://x.com/CoRAZON25477/status/2134538144707973523)）
  - 先挑一个跑通一支视频，再决定要不要加第二个。（[@huan_qiu9853](https://x.com/huan_qiu9853/status/2134526954980495779)）
- **与软件工厂思路的联系**：这套做法和本库里「把规则写进 Skill / AGENTS.md、用验收门判断做完」的思路一致——先用短样片人工验收，再放开批量执行。相关笔记见 [[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]。

## 来源

- 原帖：MarkBai｜鲸鱼娘的人类运营 (@MarkBaii)，2026-12-20 13:41（UTC+8）：https://x.com/MarkBaii/status/2134524599576690720
- 原帖正文为长帖全文，包含全部 15 个仓库链接；附图《Codex 做视频 全景仓库图谱》用于核对分类、Stars 分布与 3 步跑通法。
- 仓库存在性、当前 Stars 与许可证：2026-12-20 通过 GitHub API 核对，15 个仓库均可访问。
