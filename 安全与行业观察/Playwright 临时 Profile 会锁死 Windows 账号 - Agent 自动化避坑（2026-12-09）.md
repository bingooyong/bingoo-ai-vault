---
title: Playwright 临时 Profile 会锁死 Windows 账号 - Agent 自动化避坑
date: 2026-12-09
tags:
  - Agent工作流
  - Coding-Agent
  - Playwright
  - Windows
  - 自动化测试
  - 安全
source: V2EX 技术版 2026-12-08 grandlq《Agent 跑自动测验，我被锁飞出自己电脑》（经 Blogtrottr 摘要收到，未取得原文链接）
related:
  - "[[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]]"
  - "[[多 Agent 并行开发的 agent-kit 搭建法 - 29 行规则 + verify 脚本 + Stop Hook（2026-12-01）]]"
  - "[[验证门才是产品 - 让 Agent 的“做完了”变成可测量的事（2026-12-03）]]"
---

# Playwright 临时 Profile 会锁死 Windows 账号 - Agent 自动化避坑

来源：V2EX 用户 grandlq 2026-12-08 的单人事故复盘（Windows 11、后台 Agent 高密度跑 Playwright CUJ 测试）。这是单个真实案例加日志对齐，不是官方结论；机制解释来自作者排查，未独立复现。适用范围：Windows 上跑 Chromium 系浏览器自动化的人。

核心一句：**在 Windows 上，Playwright 每次用全新临时 Profile 冷启动 Chromium，都可能等于给你的 Windows 账号输错一次密码；高频跑测试能把自己锁在门外。**

## 事故是怎么发生的

- 后台 Agent 凌晨高密度跑全量端到端测试和浏览器探针，桌面锁屏后测试仍在继续。
- 作者回来解锁时，人脸、PIN、真实密码全部失败，报账号已锁定（`ERROR_ACCOUNT_LOCKED_OUT` / 1909）；连续重启也进不去，最后进 WinRE 恢复，回来后 Windows Hello 的 PIN 与人脸容器丢失，需重设。
- 管理员权限导出 Security 日志后发现：所有失败登录（Event ID 4625，密码错误）都来自本机 `chrome.exe`，不是外部爆破；账号一夜被锁了 4 轮，每轮 10 次失败触发 4740 锁定 10 分钟。
- 时间戳对齐：每条 4625 都紧跟在 `playwright_chromiumdev_profile-*` 临时目录生成后 1–2 秒。触发点有两个：测试脚本在 Playwright 自带 Chromium 缺失时静默回退到系统 Chrome（`channel: 'chrome'`），探针脚本也硬写了 `channel: 'chrome'`。

## 底层机制（作者排查结论）

1. Chromium 在 Windows 非域环境初始化**全新**用户配置目录时，密码管理器会用空密码调用 `LogonUser` 探测当前账号是否无密码（CheckBlankPasswordWithPrefs）。
2. 真人日常使用只探测一次，结果缓存在 Profile 的 `Local State` 里（`os_password_blank: false`）。
3. Playwright `chromium.launch()` 每次在 `%TEMP%` 建全新临时目录、没有 `Local State`，于是每次启动都重新探测一次 = 一次密码错误记录。
4. Windows 11 默认锁定策略：10 分钟内失败 10 次，锁定 10 分钟。Agent 高频跑测试几分钟就能凑满。
5. 作者注：不只是系统 Chrome，Playwright 自带 Chromium 和 chrome-headless-shell 在 Windows 上同样走这套机制，不复用配置目录照样触发。

## 可直接复制的做法

1. **用持久化 Profile**：把 `chromium.launch()` 换成 `chromium.launchPersistentContext`，复用仓库内固定目录（如 `.tmp/pw-profile`，加进 `.gitignore`），让 `Local State` 里的探测结果缓存下来。测试隔离改用首次进页面时清 `localStorage`，不要靠重建 Profile。
2. **禁止静默回退系统 Chrome**：删掉 `existsSync(...) ? 'chromium' : 'chrome'` 这类回退，Playwright 浏览器二进制缺失就直接报错停下；探针脚本也不要硬写 `channel: 'chrome'`。
3. **把规则写进 Agent 长期记忆/项目规则**：Windows 上跑 Playwright/Chromium 自动化，禁止高频临时空 Profile 冷启动，统一复用持久化目录——和 [[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]] 的思路一致，规则要落到 Agent 每次都会读到的地方。
4. **被锁时的正确自救**：遇到 1909 / `0xC0000234` 账号锁定，不要连续重启、不要急着进 WinRE；先停掉后台测试、断网，在锁屏界面等满锁定时长（默认 10 分钟），再用原密码解锁。
5. **系统兜底（按需）**：评估 `net accounts` 锁定阈值是否过严；考虑建一个不跑任何自动化脚本的本地应急管理员账号；确认 BitLocker 恢复密钥在手边。

## 限度

- 单人案例，作者的机器是 Windows 11 26H2 预览构建，默认策略和机制细节未在其他版本独立核实。
- 更严重后果（锁定时长设为 0 需管理员解锁、BitLocker 恢复、DPAPI 数据丢失）是作者的风险推演，不是本次实际发生的损失；本次实际损失是登录中断加 Hello 配置丢失。
- 如果自动化跑在 CI、容器或非 Windows 机器上，这条坑不适用；但 Agent 在本机 Windows 上跑浏览器测试时值得默认避开。
