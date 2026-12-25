---
title: AgentPhone 美国号码 - 入站短信立即可用、出站要注册和付费门槛
date: 2026-12-20
tags:
  - AI工具
  - Agent
  - 电话短信
aliases:
  - AgentPhone
source: https://docs.agentphone.ai/quickstart
vault_folder: AI工具与开源项目
---

# AgentPhone 美国号码 - 入站短信立即可用、出站要注册和付费门槛

> [!summary] 一句话
> 2026-12-20 用注册赠送额度开通了美国号码 +1 252-208-9221（Voice + SMS，Active），剩余额度 $2，续费日 2027-01-19。官方文档核对后的关键边界：**入站短信立即可用；出站短信要先做 10DLC 注册；出站电话有付费门槛，赠送额度解锁不了。**

## 当前状态（2026-12-20 实测）

- 账号邮箱 bingooyong@muse.ai，agent 名 Muse，号码已绑定
- 赠送 $5，开通扣 $3 月租，剩 $2；未绑卡、未充值、自动充值关闭
- 续费日 2027-01-19，月租 $3，余额不够付下月，不续费号码被回收
- API Key 已生成（末 4 位 iFtR），待存入 Secure Vault（custom.agentphone）后验证

## 能干什么、不能干什么（官方 quickstart 核对）

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| 收到短信 | 立即可用 | 入站短信不需要 10DLC 注册，收验证码这条路是通的 |
| 发出短信 | 需注册 | 出站 SMS 要 10DLC 注册加号码激活，`outboundSms` 变 `enabled` 才能发 |
| 打出电话 | 赠送额度不行 | 出站通话要过付费检查，赠送额度不解锁，402 时要去 Billing 充值 |
| 用量计费 | 扣余额 | 除月租外，用量也从余额扣，$2 余额要省着用 |

## 接入方式（Key 存好后直接能用）

- API 基址 `https://api.agentphone.ai`，鉴权 `Authorization: Bearer <API Key>`
- 查号码：`GET /v1/numbers`（拿 number_id）
- 查短信：`GET /v1/numbers/{number_id}/messages?limit=10`，看 `data` 里 `direction: "inbound"`
- 发短信：`POST /v1/messages`（出站注册完成前不要指望能发）
- 本地只读 helper 已备好：`~/workspace/custom-connectors/custom.agentphone/bin/agentphone.py`（numbers / messages / usage），Key 只走保险库代理，不落文件

## 注意

- 号码会一直续费直到主动释放；释放不可逆，删 agent 不释放号码、也不停月租
- 发短信成功只是被接受，不等于送达，要看消息历史的 status
- Key 只发给 api.agentphone.ai，不要发给任何其他域名

## 相关笔记

- [[Agent 说做完不算 - 建造者不给自己打分、每条结论标证据等级（2026-12-20）]]
- [[skill-trigger - Skill 装多了先测触发冲突和常驻 Token（2026-12-19）]]
