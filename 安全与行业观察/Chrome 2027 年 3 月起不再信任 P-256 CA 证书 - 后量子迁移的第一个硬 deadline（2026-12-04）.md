---
title: Chrome 2027 年 3 月起不再信任 P-256 CA 证书 - 后量子迁移的第一个硬 deadline
date: 2026-12-05
source: https://blog.google/security/keeping-https-connections-safe-in-chrome/
tags:
  - PKI
  - CA
  - 后量子密码
  - PQC
  - TLS
  - Chrome
related:
  - "[[阿里云 CLI 返回提示词注入式鉴权探针 - 面向 AI Agent 的 attestation 要求（2026-11-30）]]"
  - "[[Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）]]"
---

# Chrome 2027 年 3 月起不再信任 P-256 CA 证书 - 后量子迁移的第一个硬 deadline

> 一句话：2027 年 3 月 15 日起，证书链里只要有 P-256 的 CA 密钥，Chrome 就弹全页警告。不是你的叶子证书用什么算法的问题，是签发链上 CA 的密钥问题。现在就去查自己站点的证书链，换证要趁早。

## 关键事实（已核实，Google 官方博客 2026-12-03 发布）

- 来源：[Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)（Google Chrome 安全团队）
- 规则：自 **2027 年 3 月 15 日**起，Chrome 不再信任使用 ECDSA P-256（secp256r1）的 CA 密钥。证书链里任何一个 CA 证书用了 P-256 密钥，该站点在 Chrome 里默认不再受信，访问时显示全页插页警告。
- Google 已联系所有受影响的 CA，但**没有公开受影响 CA 的名单**，站长只能自己查链。
- 替代方向：新证书应由不使用 P-256 密钥的 CA 签发，理想是 CNSA 1.0 合规（P-384、RSA-3072 或更强）。
- 另外两条建议：把自己服务器的密钥也迁离 P-256；启用混合 ML-KEM 密钥协商 X25519MLKEM768。
- 长期方案是 Merkle Tree Certificates（MTC，后量子认证）：Chrome 将支持 MTC，正在与 CA 做互操作测试，目标 2027 年初可用。
- Mozilla 也在同步加速 PQC 部署时间表（The Register 2026-12-04 报道）。
- V2EX 上 xiaoeyv 2026-12-04 14:41 发帖讨论了这条新闻，帖子附了同一篇 Google 博客链接。

## 最容易搞错的两个区分

1. **查的是 CA 的密钥，不是你的叶子证书**：叶子用 P-256、但签发链是 P-384 / RSA 的 CA，不受影响；反过来叶子用 RSA、但中间 CA 用了 P-256，一样中招。要检查链上每一个 CA 证书的 SubjectPublicKeyInfo。
2. **认证和保密是两件事**：这次不信任解决的是“你在跟谁说话”（认证）；另建议的 X25519MLKEM768 混合密钥协商解决的是“传输内容保密”。只换一个不够，两个都要做。

## 没有的事，先说清楚

- Google **没有说 P-256 已经被攻破**，公告只提“新兴攻击”（emerging attacks）和“紧迫性增加”，没有公开的破解证据。别把它写成“椭圆曲线被破解了”。
- 哪些 Chrome 版本和平台会执行、警告能不能绕过、企业有没有例外，公告没说。
- 2027 年 3 月 15 日同一天还有别的变化：CA/B 论坛 SC-081 把 TLS 证书最长有效期压到 100 天，Chrome Root Program 1.8 政策也同日生效。

## 站长现在该做的事

1. 查链：把自己每个站点的证书链（含中间证书）逐个过一遍，看有没有 CA 证书的密钥是 P-256。
2. 换证：有的话，找 CA 或托管商换一张链里不含 P-256 CA 密钥的证书，理想 CNSA 1.0 合规，**在 2027 年 3 月 15 日之前部署好**。
3. 顺手做两件：服务器自己的密钥迁离 P-256；开启 X25519MLKEM768 混合密钥协商。
4. 注意自动续期：自动续期客户端如果固定了旧的 CA 配置，下次轮换可能悄悄把受影响的链换回来，换完要复查。

## 和你手头的事的关系

- **iccboke.com**：它的 HTTPS 现在本来就是坏的（2026-12-03 实测证书日期无效，HTTP 还能开），修证书的时候直接按这条新规则选：找一条不含 P-256 CA 密钥的链，否则修好了也只能用到 2027 年 3 月 15 日。域名 12 月 13 日到期，证书和域名两件事都要处理。
- **Feed 方向**：这是 11 月 28 日加进 Feed 的“量子密码应用 / PKI-CA / PQC 迁移实战”第一条带硬 deadline 的落地进展——不是厂商路线图，是浏览器要执行的 distrust，有明确的检查方法和截止日期。
