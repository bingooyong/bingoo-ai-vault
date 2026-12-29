---
title: Chimey - 群聊记忆别只靠向量 - 规则分块加 SQL 聚合加原文深链
date: 2026-12-18
tags: [AI应用, Agent实战, 长期记忆, RAG, 知识库, Telegram]
source: https://github.com/Code2qing/Chimey
aliases: [Chimey, 轻铃]
---

# Chimey - 群聊记忆别只靠向量 - 规则分块加 SQL 聚合加原文深链

> 一句话：一个自用两个多月、12 月 17 日刚开源的 Telegram AI 群友（作者 Code2qing，AGPL-3.0）。值得抄的不是人设和语音，而是它把群聊长期记忆做成了确定性工程：规则分块、SQL 先聚合、回答带原文深链。

## 能用来干什么

- 给自己的群（TG，或经 efb 桥接的微信群）装一个记得住群史的助手：问“昨天谁说了什么方案”“上周某人提了几次”，它检索后作答并附可点击的原消息链接。
- 作者自述：自用库里已积攒五百多万条聊天记录（作者自述，未独立验证）；配合 `efb-telegram-master`，用它的代理会话功能总结、查询微信各群和私聊消息（只读总结，没做微信内互动）。
- 对做 Agent 记忆 / 知识库的人，这是一套可直接借鉴的检索分工，见下。

## 具体怎么做（记忆部分，最值得抄）

传统 RAG 在群聊上的四个坑，它的解法：

1. **时间范围模糊**：问“昨天张三说了什么”，纯向量截不断自然日。解法是动态注入当前基准时间与群时区，LLM 换算成 ISO-8601 时间戳再调 `search_chat_history` 工具，时间过滤走结构化查询。
2. **动作统计失真**：问“今天大家吃了几次饭”，向量碎片必幻觉。解法是 SQL 先聚合频次并抽样，LLM 只做语义二次校验（区分“口头提及”和“真实行为”）。
3. **碎片消息浪费 Token**：逐条 Embedding 和后台摘要都贵。解法是纯规则分块：静默 5 分钟且 ≥8 条、或满 25 条，双触发打包成块，整块只做一次 Embedding，零后台 LLM 摘要开销。
4. **溯源与归因**：全程追踪不可变 `message_id`，回答里的 `(msg:ID)` 自动转成可点击深链；成员改名靠不可变 `user_id` 加历史别名池消歧；回复盖楼靠 PostgreSQL 递归 CTE 向上回溯最多 5 层引用树。

存储侧：PostgreSQL 18 + pgvector（HNSW 语义召回）+ pg_textsearch（BM25 全文，配应用侧 jieba 分词）+ pg_bigm（中文短子串加速），Redis 做流与多 Bot 竞选。Embedding 默认可关，只靠 BM25 全文也能开箱用；要开语义检索，Cloudflare Workers AI / 硅基流动的免费模型作者称可覆盖每天几万到几十万条（作者自述）。

## 主动插话怎么做（懂气氛）

- 双轨评估且与入库热路径异步解耦：实用求助合并正则 + 可选的 Jev 兼容语义模型兜底（作者自微调了一个小模型，纯 CPU 做意图判断，仓库 `sidecars/vega`）+ 热度突增雷达。
- 插话前有延迟防抢答复检，再经强打分模型裁决；带免打扰时段、负反馈自适应静默惩罚。默认关闭，怕刷屏就先只开求助触发那一轨。

## 上手路径

```bash
git clone https://github.com/Code2qing/Chimey.git
cd Chimey
./deploy.sh   # 引导式向导：Docker Compose（内置 PG18+Redis）或本地 uv 源码
```

- 必填只有三项：`TELEGRAM_BOT_TOKEN`（@BotFather 建）、`SUPER_ADMIN_IDS`、加密主密钥（自动生成）。模型、向量、TTS、人设都在超管私聊的图形控制台里热更新，不用改文件重启。
- Bot 拉进群后建议设管理员（否则要关 Privacy Mode 才能收到全群消息沉淀记忆）；新群默认未激活，超管 `/activate` 后才入库问答，这是成本保护。
- 已有群史可导入：Telegram Desktop 导出 `result.json`，用仓库脚本 `import_history_json.py` 灌入，开箱就记得住几年群史。
- 凭据安全：模型/TTS/搜索 API Key 用 Fernet 对称加密落库，私聊发 Key 后自动焚毁原消息。

## 边界与提醒

- 刚开源、10 个 Star 量级的新项目（2026-12-18 核对仓库：公开、main 分支、246 次提交），先在自己的小群试，别直接上大群。
- 云托管 PG 多半装不了 pg_textsearch / pg_bigm，要么用它内置的 Docker PG 镜像，要么自有服务器。
- 微信侧只建议只读总结查询；作者本人也没做微信内互动，理由是怕被封。
- AGPL-3.0：自用没问题，改了对外提供服务要注意开源义务。

## 和已有笔记的关系

- [[纯文本 Harness 四件套 - 任务单、记忆、技能、验证，模型可插拔（2026-12-14）]]：那篇讲记忆留在自己手里、harness 可换；Chimey 是“记忆”这一件在群聊场景的完整实现。
- [[知识工厂 - 让 Agent 越用越懂你的业务（2026-12-01）]]：同属让 Agent 沉淀上下文，Chimey 沉淀的是群聊流水而非业务文档。
- [[Obsidian 笔记先分所有权再让 Agent 动 - kriscard Skills 的 Inbox、Atomic 与 MOC 分工（2026-12-17）]]：一个管笔记谁能动，一个管消息谁能查，都是先定边界再让 Agent 动。

## 来源

- GitHub 仓库（2026-12-18 核对 README）：https://github.com/Code2qing/Chimey
- V2EX 原帖（作者 Code2qing，2026-12-17 13:49，经 Blogtrottr 订阅邮件收到）：「开源了一个有记忆、懂气氛的 TG AI 机器人」
