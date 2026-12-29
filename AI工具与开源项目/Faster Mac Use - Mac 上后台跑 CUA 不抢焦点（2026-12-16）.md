---
title: Faster Mac Use - Mac 上后台跑 CUA 不抢焦点
date: 2026-12-16
tags:
  - AI/Agent
  - AI/工具
  - 开发实战
  - macOS
source: https://github.com/lifan-builds/faster-mac-use
---

# Faster Mac Use - Mac 上后台跑 CUA 不抢焦点

> 来源：V2EX 作者 FantasyChen 2026-12-16 07:12 的开源帖（v1.0.1）。以下性能数字均为作者自述、未经独立验证；项目主页：https://clifan.com/faster-mac-use/ ，仓库：https://github.com/lifan-builds/faster-mac-use

## 解决什么问题

在 Mac 上用 Computer Use Agent（CUA）时两个痛点：人正打字被抢焦点；反复截图烧 Token。Faster Mac Use（fmu）只跑 Mac，提供 CLI 和 MCP 接不同 Agent，默认尽量在后台运行。

## 路由思路（可复用的部分）

按成本从低到高选通道，而不是一上来就截图：

1. **已登录 Chrome**：走 MV3 扩展操作已登录会话；
2. **能直连的只读接口**：走 `fmu site`，不开标签页直接读；
3. **原生 Mac App**：走 Accessibility（AX）；
4. **截图操作**：万不得已才用。

这个分层本身值得借鉴：[[纯文本 Harness 四件套 - 任务单、记忆、技能、验证，模型可插拔（2026-12-14）]] 讲的是任务侧的 Harness，这里补的是执行侧——给 Agent 的"手"也做路由和预算，而不是默认最贵的那条路。

## 作者自述的效果

- 五组测试都没抢过焦点；
- 多个 Agent 各自用虚拟光标并行，Live View 画中画实时预览，菜单栏点 Stop 可随时停下后续操作；
- 本机 10 步网页订单测试：预热后引擎耗时约 281 ms，估算累计输入 5,161 Token。

## 试用前的安全边界

这类工具同时握有已登录浏览器会话和原生 App 的辅助功能权限，权限面很大。真要试：

- 先在单独的 Chrome Profile / 测试账号上跑，别直接接主力已登录会话；
- 先跑只读任务（`fmu site` 类）验证焦点和 Token，再放开写操作；
- 确认 Stop 能真正截断后续动作，再让它并行多 Agent。

## 一句话

值不值得装看实测，但"后台运行 + 按通道成本路由 + 可随时停"这三条，是 Mac 上 CUA 从演示走向日常可用的关键条件。
