---
title: gemini-whip - 自动点 Gemini.app 的确认与继续
date: 2026-11-30
tags:
  - Gemini
  - Antigravity
  - Agent
  - macOS
  - 自动化
source: https://github.com/cnachen/gemini-whip
---

# gemini-whip - 自动点 Gemini.app 的确认与继续

Gemini.app（Mac 版）的 Task 模式能执行命令、访问本地文件，已经是个简易 Agent，但有两个刹车：没有 Auto 模式，每条命令都要手动点 Deny/Approve；长任务撞到步数上限就停中间。gemini-whip 就是一根“鞭子”：用 Swift + macOS Accessibility API 自动点确认、自动发“继续”，让它自己跑完。

对你最直接的用处：Antigravity 额度与 Gemini 额度分开算，Antigravity 用完时 Gemini 还一点没用（同日 V2EX 上 thlynn 也在问这事）。这工具等于把闲置的 Gemini 额度变成一个能跑长任务的执行器。

## 怎么装（macOS only）

```bash
git clone https://github.com/cnachen/gemini-whip
swift build -c release
cp .build/release/gemini-whip /usr/local/bin/gemini-whip
```

要求 macOS 13+、Swift 6+（Xcode 命令行工具）。然后在系统设置 → 隐私与安全 → 辅助功能里，给运行它的终端授权。

## 怎么用

```bash
gemini-whip run --message "继续" --idle 5 --max 20   # 自动点确认 + 空闲 5 秒自动续，最多 20 次
gemini-whip approve --watch --action allow-chat       # 只自动点“Allow for this chat”
gemini-whip run --dry-run --debug                     # 先看它会点什么，不真点
```

它还会读 Gemini.app 自己的本地化文案，100+ 语言的确认按钮都能认，不用管界面是什么语言。

## 先说清楚的四点

1. 非常新：仓库 2026-11-29 才创建，2 个 commit、2 stars，作者就是发帖人，尚无他人实测，别当成熟工具。
2. 只有 Mac 能用，手机上跑不了；如果你电脑不是 Mac，这篇先存着就行。
3. Accessibility 权限很大，等于把“点确认”这道人工关交给程序；第一次先用 `--dry-run`，自动 Continue 一定要设 `--max` 上限。
4. 跟 [[Gemini Pro 黑五 99 美元年付 - 手机 App 升级实测与 11 月 27 日新用户窗口]]、[[Antigravity 额度重置与地区限制 - 2026-11-26 跟进]] 是同一条线：额度分开算，Gemini 那边闲着也是闲着。

来源：V2EX cnachen 2026-11-29 帖子；仓库 https://github.com/cnachen/gemini-whip
