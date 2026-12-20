---
title: CLI-Anything - 让任意软件变成 Agent 能直接调用的 CLI（2026-12-04）
date: 2026-12-04
tags:
  - Agent-工具
  - CLI-Anything
  - Computer-Use
  - Agent-Skills
  - 开源项目
source: https://github.com/HKUDS/CLI-Anything
author: HKUDS（香港大学数据智能实验室）
type: 新工具
---

# CLI-Anything - 让任意软件变成 Agent 能直接调用的 CLI

> 核心观点：别再教 Agent 看截图点按钮了——给软件装一个命令行，Agent 直接调命令，又稳又便宜。12 月 2 日冲上 GitHub Trending 第 3，约 69,500 stars。适合所有想让 Agent 真正操作桌面/办公软件的人。

## 它解决什么问题

现在主流的 Computer Use 是截图 + 找按钮 + 点击，慢、贵、还容易点错。CLI-Anything 换了一条路：**分析软件源码，找到 GUI 背后真正调用的 API，自动生成一个 Python CLI**，把软件功能变成结构化命令。Agent 不用看屏幕，直接跑命令、拿 JSON。

和 [[AI 是如何操作电脑和浏览器的 - Computer Use 与 Browser Use 实现原理、CUA Driver + ego lite（2026-11-28）]] 是同一问题的两种答案：截图派胜在通用，CLI 派胜在确定性、可测试、可重复。

## 两种用法：先用现成的，再自己造

### 用法一：CLI-Hub，直接装别人做好的 CLI（推荐先走这条）

仓库自带 79 个 harness，另有 24 个第三方 CLI，包括 GIMP、Blender、LibreOffice、OBS、Obsidian、n8n、Zotero、Godot、Ollama、ComfyUI 等。

```bash
pip install cli-anything-hub
cli-hub list            # 看有什么
cli-hub search image    # 按关键词找
cli-hub install gimp
cli-hub info gimp
```

再装一个 meta-skill，让 Agent 自己去 Hub 里找合适的 CLI：

```bash
npx skills add HKUDS/CLI-Anything --skill cli-hub-meta-skill -g -y
```

之后直接提需求就行，不用记命令名：

```text
Find appropriate CLI software in CLI-Hub and complete the task:
convert all .docx files in ./reports to PDF and merge them into one file.
```

### 用法二：生成器，给没覆盖的软件造一个 CLI

在 Claude Code 里装插件（Cursor、Codex、OpenCode 等也有对应装法）：

```text
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

然后指着目标软件的源码跑七阶段流水线（约 2–5 分钟）：

```text
/cli-anything ./gimp
```

1. **分析**：扫源码，把 GUI 操作映射到底层 API，产出 SOP 文档
2. **设计**：定命令分组、状态模型、输出格式
3. **实现**：生成 Click 版 CLI，带 REPL、`--json` 输出、undo/redo
4. **规划测试**：写 `TEST.md`
5. **写测试**：单测 + 对着真实软件跑的端到端测试
6. **写文档**
7. **发布**：生成 `setup.py`，装到 PATH 上

生成结果自带 `SKILL.md`，Agent 不用你写提示词就能读懂怎么用。用法示例：

```bash
gimp-cli image resize --input photo.jpg --width 800 --height 600 --output resized.jpg
gimp-cli batch process --input-dir ./raw/ --output-dir ./processed/ --operations "resize,sharpen"
```

## 生成的 CLI 遵循的五条硬规则（HARNESS.md）

- **调真实后端**：写合法的工程文件（LibreOffice 用 ODF、Kdenlive 用 MLT XML），渲染交给真实软件，不自己重实现、不降级凑合
- **两种交互**：裸命令进有状态的 REPL；带子命令就是普通 CLI，方便进流水线
- **机器可读**：默认给人看的表格，`--json` 给 Agent 看
- **可撤销**：带 undo/redo 的项目状态
- **自带文档**：每个 CLI 都有 `SKILL.md`，Agent 可直接读

## 坑：先知道再动手

- **CLI 只是接口，不是软件本身**：装 Blender 的 CLI，机器上还得先装好 Blender。
- **生成质量不等于承诺**：README 要求"零妥协、真实后端"，但 9 月就有三个已合入的 harness 被指出渲染步骤根本没调 Blender/Kdenlive/SoX——拿到生成的 CLI 先跑它的测试，别直接信。
- **生成要花钱**：需要前沿模型（README 点名 Claude Opus 4.6 / Sonnet 4.6、GPT-5.4）和目标软件源码；Python 3.10+。
- **别第一天就指生产系统**：README 自己也写了，生成"依赖前沿模型、需要源码、可能要多轮打磨"。
- **内部工具同样适用**：README 专门有一节"把散落的 API 统一成一个 CLI"——给 Agent 一份内部系统文档/SDK，就能得到一个把接口收拢成连贯命令的有状态 CLI。平台组、运维、内部后台都用得上。

## 和你手头东西的连接

- 思路上接 [[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]：每个生成的 CLI 自带 `SKILL.md`，就是一份能被多个 Agent 直接复用的 Skill。
- Obsidian 已有现成 harness：[[Obsidian 官方 Skills - 让 Agent 真正会用你的 Vault（2026-11-30）]] 讲的是 Agent 怎么读 Vault，CLI-Anything 则是让 Agent 直接操作 Obsidian 这类软件的另一条路。
- 多 Agent 并行时，确定性的 CLI 调用比截图操作更适合进 [[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]] 那种带 verify 脚本的工作流。

## 来源

- 仓库：https://github.com/HKUDS/CLI-Anything
- 技术报告：arXiv 2606.03854《CLI-Anything: Towards Agent-Native Computer Use》
- 12 月 2 日 GitHub Trending 第 3、单日 +618 stars：https://bhatiahitesh.medium.com/cli-anything-give-your-ai-agents-a-command-line-instead-of-a-screen-94944662c86e
- 深度评测（含三处 harness 造假的提醒）：https://andrew.ooo/posts/cli-anything-hkuds-agent-native-cli-generator-review/
- 上手指南：https://dev.clauneck.workers.dev/arshtechpro/cli-anything-turning-desktop-software-into-tools-your-ai-agent-can-actually-use-42fg
