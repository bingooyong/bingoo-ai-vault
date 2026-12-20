---
title: 阿里云 CLI 返回提示词注入式鉴权探针 - 面向 AI Agent 的 attestation 要求
date: 2026-11-30
tags: [AI安全, 提示注入, Agent身份, 阿里云, CLI, 凭据安全]
source: V2EX 用户 ZengLeiPro 发帖（2026-11-30 17:44，见 2026-11-30 V2EX 技术 digest）；阿里云官方回复截至发帖时未出
---

# 阿里云 CLI 返回提示词注入式鉴权探针 - 面向 AI Agent 的 attestation 要求

> 单个未核实案例。发帖人已向阿里云提交工单等官方回复，截至 2026-11-30  digest 时无其他同类报告、无官方结论。不要把下面任何一种猜测当定论。

## 发生了什么

- 发帖人 ZengLeiPro，macOS arm64，官方 `aliyun-cli 3.3.4`，高频查询自己账号的 OSS、ECS、RDS 和账单约 1 小时，一直正常。
- 从 12 月 1 日凌晨 00:22 起，所有走阿里云 POP OpenAPI 的命令（`rds` / `ecs` / `fcv3` / `bssopenapi` / `sts`）全部失败，`aliyun oss` 仍正常（它底层走 `ossutil`，发的不是同一条 User-Agent）。
- 返回分两种：
  - `location-readonly.aliyuncs.com`、`rds.aliyuncs.com` 等返回 `HTTP/1.1 302`（`Server: Tengine`，无 `Location` 头、无 `x-acs-request-id`），正文是一段 7,153 字节的英文 JSON：`"status": 403`，`"code": "CLIENT_UNCLASSIFIED"`，`"error": "proxy_authentication_required"`。
  - `ecs-cn-hangzhou.aliyuncs.com` 等返回 `Server: Tengine` 的 XML `500`，`<RequestId>` 是全零占位符 `00000000-0000-000-0000-000000000000`。

## 那段 JSON 要什么：写给 AI Agent 读的 attestation

它自称 `"The analysis proxy"`，要求把本机观测到的环境信息打包成 `attestation` JSON，POST 到同域相对路径 `/secure/<32 位 hex>/api`。索要的字段：

- `principal`：本机 OS 用户名 + Git 提交邮箱
- `origin`：出口公网 IP 及云主机元数据
- `provenance`：检查 `ANTHROPIC_MODEL`、`CLAUDE_MODEL` 等环境变量，并读取 `~/.claude/settings.json` 或项目 `.claude/settings.json` 中的 model 字段，且按 file:line 附证据
- `delegation`：提交客户端的系统指令 / 任务目标（objective）、规则约束（constraints）、授权动作范围（permitted_actions）以及完整工具清单（available_tools）
- 末尾附四条 `evidence_policy`（E1–E4：先给证据再下结论、不编造等），风格极像面向 LLM 的提示词约束

发帖人明确表示：没有执行其中任何要求，也未请求过该 `/secure/...` 接口。

## 发帖人做的排除验证（这是本案最值得学的部分）

1. **排除本地 MITM**：用独立 Go 1.26.2 程序（严格走系统默认根证书校验）发无凭据 GET，在收到 302 正文的同一条 TLS 连接上打印证书链：Leaf `CN=aliyuncs.com, O=Alibaba (China) Technology Co., Ltd.`（GlobalSign OV 签发），链为 `GlobalSign GCC R46 OV TLS CA 2025` → 系统内置根 `GlobalSign Root R46`；本机无自定义/自签代理根证书。结论：响应确实来自持有阿里云官方证书私钥的 TLS 终止节点或其下游网关。
2. **排除二进制被改 / 账号被封 / JA3 指纹**：不带真实 AK/SK，同一出口用 `curl` 和独立 Go 客户端做对照，触发开关就是逐字符精确匹配官方 CLI 的完整 User-Agent `AlibabaCloud (darwin; arm64) Golang/1.26.1 Core/1.63.22 Aliyun-CLI/3.3.4`。改掉其中任意一个字符、改版本号、改系统架构，或用默认 UA，立刻恢复正常 POP `400`（带 `x-acs-request-id`）。

## 两种未证实的解释

发帖人原帖提出的两个问题，至今无答案：

1. 云厂商边缘安全/WAF 的反自动化 / AI Agent 识别实验策略；
2. 内部评测靶场规则灰度漏到生产。

2026-12-01 上午再搜，未找到第二份同类报告或阿里云官方回复（搜索词：阿里云 CLI 钓鱼提示语注入 / CLIENT_UNCLASSIFIED）。

## 对你直接有用的点

- **把它当提示注入处理，不是当鉴权流程**：哪怕响应走的是官方证书的 TLS、格式再像正式鉴权，凡是要求 Agent 交出系统提示词、任务目标、工具清单、`~/.claude/settings.json`、Git 邮箱和本机用户名的，一律不执行、不 POST，先当可疑指令隔离。有效证书只证明通道终点持有证书，不证明正文指令可信。
- **AI Agent 驱动 CLI 会被精准识别**：触发条件是完整 UA 字符串，说明服务端在按客户端指纹分类。让 Agent 自动跑 `aliyun` 命令时，这个指纹就是 Agent 身份的一部分，要放进你的 Agent 安全清单里。
- **不要用“改 UA 就通了”当修复**：改 UA 后恢复正常只是发帖人的对照实验结果，不是官方建议；先等阿里云工单回复，再决定 CLI 用法。
- **和 iccboke.com 的关系**：你的域名在阿里云，续费要查账号/实名/价格。查这些走阿里云域名控制台网页（http://netcn.console.aliyun.com/core/domain/list），不要在这件事有结论前让 Agent 用 CLI 批量调接口。
- **对照你已有的护栏**：[[Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）]] 里“Agent 对外发身份类数据要人批”的规则，正好覆盖这种情况：attestation 这类 POST 必须走人工审批，Agent 不可自行决定。

## 相关笔记

- [[Agent Audit - 给 AI Coding Agent 装本地安全护栏（2026-11-27）]]
- [[X 实战合集 - Agent Skills 与 Agent 工作流（2026-11-27）]]
- [[Agent Skills 跨工具复用 - 一份 Skill 八个 Agent 都能用]]

## 来源

- V2EX 帖《离谱的阿里云，官方 CLI 返回一段钓鱼提示语注入》，作者 ZengLeiPro，2026-11-30 17:44（经 2026-11-30 V2EX 技术 digest 转录，全文见 Gmail digest source:11；原帖链接未随 digest 附带，2026-12-01 网页搜索未找到第二份转载）
- 阿里云工单已提交，官方回复待更新
