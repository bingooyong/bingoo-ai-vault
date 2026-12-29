---
title: agent2human - 给 Agent 对外发消息装护栏、发前先过检查
date: 2026-12-12
tags:
  - AI-Agent
  - Agent工作流
  - Agent安全
  - 业务落地
source: https://github.com/chenhg5/agent2human
related:
  - "[[Agent Skill 三层护栏 - 规则写进 Skill、权限和仓库（2026-12-09）]]"
  - "[[Humanizer-cn - 去除中文 AI 味的 Agent Skill（2026-12-10）]]"
---

# agent2human - 给 Agent 对外发消息装护栏、发前先过检查

来源：V2EX 作者 plane 2026-12-12 的帖子（经 Blogtrottr 摘要邮件收到），仓库 chenhg5/agent2human 已核对：公开、MIT、2026-12-10 创建，核对时 2 星、187 个提交、14 个 release。很新的单作者项目，未安装实测。

核心一句：**Agent 写代码已经够快，翻车常在对外发消息——发错群、乱承诺、语气不像本人。agent2human（a2h）把「对谁怎么说话」从提示词里拿出来，做成可检查的策略。**

## 它怎么做

- a2h 是一个带 SQLite 的 CLI（本地，或加密远程 hub），存沟通规则、关系角色、消息格式、联系人和个人偏好。
- 写之前：`a2h brief get` 告诉 Agent 该怎么对待这个收件人（比如给 CEO 三行、零 emoji，给同级可以多问几个问题），每条规则都标明来源层：全局、角色、联系人。
- 写之后：`a2h draft check` 按策略检查草稿，程序检查覆盖长度、emoji、提问数、密钥与披露，返回规则 ID、草稿里的证据和修改建议。
- 退出码分四档：0 通过、20 需修改、21 规则过但语气/判断未评（可由子 Agent 或配置的 judge 补评）、22 拦截（如未经确认就承诺「一定周四」）。
- **a2h 自己不发消息**：发送仍由 Agent 用自己的渠道（API、CLI、微信/飞书的 computer use，或本人）完成；需要审批的收件人先走 `a2h approval request` 等人批；发完用 `a2h message log add` 留记录，会标记「检查后被改过」「没检查就发」「缺审批」。
- 其他件：`a2h contact reach` 查某人在某平台的账号与勿扰时段；`a2h voice correct` 记录本人改稿，沉淀说话习惯；策略可用 YAML 导入导出；`a2h init` 默认中文策略，`--lang en` 英文。

## 可直接复制的做法

1. **不装工具也能抄的规则**：对外消息先过三问——收件人对不对、有没有未经确认的承诺（日期/价格/范围）、一封消息是不是只提一个核心请求。这三条正是它默认策略里拦截最狠的。
2. **装 Skills 试**：`npx skills add chenhg5/agent2human`（Node.js 22.20+，只装 Skills 不装 CLI，Agent 首次用时按 INSTALL.md 补装）。
3. **五分钟自建验证**（需 Go 1.26+）：克隆仓库 `make build`，用临时 `A2H_HOME` 跑 `a2h init` + 示例 people.yaml，再用 README 里 before/after 两封草稿验证退出码 22 与 21。
4. **适合的场景**：让 Agent 代发老板/客户/同事消息、多个 Agent 共用一套对外口径、飞书/Lark 卡片等结构化消息（`a2h format` 可预览）。

## 坑与限度

- 项目 12 月 10 日才创建、2 星，作者「10 分钟改造 Agent」是自述，无独立实测；先用合成联系人试，别直接把真实联系人全灌进去。
- 联系人、偏好、消息记录都进 SQLite，含真实社交关系数据：本地模式在 `~/.a2h/a2h.db`，远程 hub 模式请求/响应加密但无离线缓存。用之前先想清楚这份数据放哪、谁能读。
- 程序检查只能管形式（长度、emoji、承诺词）；语气和判断靠 judge 或子 Agent，21 档「未评」不要当通过直接发。
- 它不解决「该不该发」：审批门要自己按联系人设，默认策略不等于你的底线。
