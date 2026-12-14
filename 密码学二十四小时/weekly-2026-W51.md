# 密码学周报（北京时间2026年12月07日11:20 - 2026年12月14日09:08）

本周报汇总 vault「密码学二十四小时/」中 2026-12-08 至 2026-12-13 共 6 期日报（覆盖北京时间 12月7日11:20 至 12月13日09:14），并对 12月13日09:14 至 12月14日09:08 这一尚无日报的缺口做了补抓。已按主题去重合并。

## 一、比特币：后量子签名方案与评审

- 比特币开发者公布密码学升级高层设计：脚本默克尔树新输出，以哈希签名 SHRINCS 为长期底座，P-521 作可停用的过渡。来源：https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338 ；X @adam3us：https://x.com/adam3us/status/2130082021498318916
- SHRINCS 哈希后量子签名规范以 BIP 草案提交 bitcoin/bips（PR #2407），草案仍可能有破坏性变更。X @n1ckler：https://x.com/n1ckler/status/2131092903720321053 ；https://github.com/bitcoin/bips/pull/2407
- Rob Hamilton 推出 shrincs.review，组织 AI 智能体群公开审查 SHRINCS；随后称审查已推动规范更新（PR #171，澄清安全声明与 BUFF/SUF）。X @Rob1Ham：https://x.com/Rob1Ham/status/2131772901858656634 、https://x.com/Rob1Ham/status/2131879473217953936 ；https://shrincs.review/
- James O'Beirne 提出 Hashcover，以 P2MR 加 SHRINCS 验签、尽量少改动地应对 ECC 失效。X @jamesob：https://x.com/jamesob/status/2131475522525831211
- OKX 创始人 Star 表示比特币宜采用 SHRINCS 等基于哈希的后量子签名，同时认为仍需严格评审。X @star_okx：https://x.com/star_okx/status/2131201729106755720
- Vitalik 提出比特币抗量子的非家长式路径：新 Taproot 版本加 SHRINCS 验签操作码。X @VitalikButerin：https://x.com/VitalikButerin/status/2130954846870376560
- shocknet-justin 向 bitcoin/bips 提交 Finney-512 曲线升级 BIP 草案（SegWit v3，512 位曲线 Schnorr，非激活提案）。https://github.com/bitcoin/bips/pull/2416
- 比特币安全联盟（BlackRock、Coinbase、Fidelity 等）表态支持后量子签名方案。https://www.theblock.co/news/ecosystems/2026-12-07-bitcoin-security-consortium-blackrock-coinbase-strategy-post-quantum-signatures-451113 ；X @BTCconsortium：https://x.com/BTCconsortium/status/2130031370755772914
- 【缺口补抓】Jeremy Rubin 发布「SCHLONGS: When Size Matters in Post-Quantum Cryptography」（Secure Chained Hashes with Longer Outputs and Nonmalleability Guarantees for Signatures）。X @JeremyRubin：https://x.com/JeremyRubin/status/2132217272542310592 （北京时间12月14日04:53）

## 二、以太坊及其他公链的后量子路线

- 以太坊基金会宣布进入「密码学战时模式」，后量子与后 AI 安全升为最高优先级，支持 2027 年一季度 Hegotá 升级。X @ethereumfndn：https://x.com/ethereumfndn/status/2130342309174837580 ；https://blog.ethereum.org/2026/12/08/pqai-2
- Vitalik：核心开发者同意精简 H*，为共识层后量子与后 AI 升级让路。X @VitalikButerin：https://x.com/VitalikButerin/status/2131050822008263015
- Solana 基金会成立后量子工作组，目标 2027 年 3 月 31 日前实现主网资产安全。X @solana：https://x.com/solana/status/2130665286491672655 ；https://solana.com/news/announcing-solanas-post-quantum-working-group
- Blueshift 的 STARKraft 在 Solana 开发网上线，演示后量子零知识钱包所有权证明。X @deanmlittle：https://x.com/deanmlittle/status/2131062091285196976
- Sui 称后量子签名已通过常规协议升级进入主网，可轮换为 ML-DSA-65 并保留原地址。X @SuiNetwork：https://x.com/SuiNetwork/status/2131117515048984777
- Canton Network 宣布 12 月 19 日在主网激活 ML-DSA-65（开发网 12 月 14 日、测试网 12 月 15 日先行）。https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/
- StarkWare 称已在 Starknet 主网演示后量子账户。https://www.chaincatcher.com/en/article/2311254
- Conflux 公布后量子迁移路线图，目标 2029 年完成全网升级。X @Conflux_Network：https://x.com/Conflux_Network/status/2130603422613372983
- Miden 公布后量子与后 AI 安全路线图。X @0xMiden：https://x.com/0xMiden/status/2130674240466698364
- Tezos 称后量子工作已推进一年以上，现正加速。X @tezos：https://x.com/tezos/status/2130709714845446161
- ZKsync 宣布 Airbender Prime：全哈希、后量子的第二证明。X @zksync：https://x.com/zksync/status/2130016957290443019
- X Layer 称在测试网实现 ML-DSA-65 与 SLH-DSA 的链上原生验证。X @XLayerOfficial：https://x.com/XLayerOfficial/status/2131581096143855624
- IoTeX 称 BN254 经典攻击估计降至约 68 比特（该说法来自项目方）。X @iotex_io：https://x.com/iotex_io/status/2130524243242983730

## 三、交易所、托管与基础设施

- Coinbase 公布量子路线图，目标 2027 年 1 月 19 日前托管 BTC 全部具备抗量子能力。X @coinbase：https://x.com/coinbase/status/2131021776398274745
- Blockchain Association 联合 83 家数字资产机构签署后量子安全承诺书。X @BlockchainAssn：https://x.com/BlockchainAssn/status/2130744288065781772
- Bybit 发布后量子安全初步行动计划，平台侧迁移目标 2027 年三季度末。X @Bybit_Official：https://x.com/Bybit_Official/status/2131090566699978947
- Binance 上线后量子安全中心。X @binance：https://x.com/binance/status/2131365549728817482
- Tangem 称完成一笔主网以太坊后量子保护交易。X @Tangem：https://x.com/Tangem/status/2131433980671267143
- Tempo 联合 Coinbase、Stripe、Chainlink 等成立后量子就绪小组；Chainlink 公布后量子安全路线，目标 2027 年平台级上线。https://tempo.com/blog/post-quantum-readiness-group/ ；https://chain.link/blog/post-quantum-security
- Cloudflare 公布域名证书升级安排，称浏览器将自 2027 年 3 月起拒绝 P-256 证书机构密钥。X @Cloudflare：https://x.com/Cloudflare/status/2131443078518972906 ；https://blog.cloudflare.com/pq-your-domain/
- Canonical 发文加速 Ubuntu 后量子迁移，Ubuntu 26.04 起默认启用 X25519+ML-KEM-768 混合密钥交换。https://canonical.com/blog/ubuntu-post-quantum-cryptography
- PQSee 发布 v0.2.0，可实时统计网络流量中的后量子密码使用情况。https://github.com/ncsa/pqsee/releases/tag/v0.2.0

## 四、政府与监管

- ENISA 就 AI 对后量子密码的影响发布声明，建议密码敏捷性、混合密码与密码物料清单。https://www.enisa.europa.eu/news/impact-of-ai-on-post-quantum-cryptography
- 韩国科技部与 KISA 发布民间后量子密码转换指南草案，政府目标 2035 年完成全国转换。https://www.etnews.com/20261209000057
- 台湾数发部将于本月底前发布政府机关后量子密码迁移策略。https://www.ctee.com.tw/news/20261210700121-439901
- 加拿大 OSFI 发函，要求联邦监管金融机构立即加快后量子密码迁移。X @OSFICanada：https://x.com/OSFICanada/status/2131404869990764904
- 台湾 WisRoot Tech 称 PQ-Radix 后量子硬件加速器通过 NIST CAVP 验证。https://www.ctee.com.tw/news/20261211701669-431202
- 【缺口补抓】香港创新科技及工业局局长孙东表示，政府已要求各政策局及部门逐步建立「加密资产清单」，并开始考虑分阶段过渡至后量子密码，未给出迁移时间表。https://www.scmp.com/news/hong-kong/society/article/3377884/hong-kong-weighs-move-post-quantum-cryptography-amid-ai-cyberthreat （12月13日）；https://unwire.pro/2026/12/13/hk-government-pqc-migration/security/

## 五、AI 与密码分析之争

- 报道称 NSA 应要求，谷歌、OpenAI、Anthropic 已暂停 AI 密码分析研究。https://www.coindesk.com/tech/2026/12/07/google-openai-and-anthropic-reportedly-froze-ai-encryption-research-at-the-nsa-s-request
- Anthropic 更新使用政策，禁止用 Claude 研发破解常用密码的新方法；Claude Code 2.1.345 起被标记为密码分析的消息会自动切换到较低版本模型。X @Sam_McCandlish：https://x.com/Sam_McCandlish/status/2130348692603597277 ；https://code.claude.com/docs/en/changelog
- 一百余名密码学研究人员发表公开信，吁 Anthropic 与 OpenAI 向密码学界开放前沿模型。https://cryptography-letter.ai/ ；X @LundukeJournal：https://x.com/LundukeJournal/status/2131404214031052935
- Paul Grubbs 撰文认为限制大模型用于密码研究可能损害公开研究。https://web.eecs.umich.edu/~paulgrub/essay.html
- 报道称 Anthropic 与 OpenAI 发现的密码弱点位于椭圆曲线密码，未公开具体曲线。https://www.thepaper.cn/newsDetail_forward_34650881
- MiniMax 因密码分析能力推迟公开 M4 权重。https://www.scmp.com/tech/tech-trends/article/3377176/restricted-closed-source-ai-may-be-needed-amid-encryption-concerns-minimax-safety-head
- Vitalik 撰文：AI 算法发现多为「银河算法」，密码学或靠加大参数应对。https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html
- 新华财经访谈丁津泰：AI 尚未在密码破解上战胜人类；每日经济新闻：国内后量子规模化部署仍受标准与工程门槛制约。https://www.cnfin.com/yw-lb/detail/20261211/4507727_1.html ；https://www.nbd.com.cn/articles/2026-12-10/4675092.html

## 六、漏洞与实现安全

- 研究者公开 MediaTek mt_wifi 路由器驱动多项漏洞，驱动随机数发生器为 32 位 LFSR，可被动恢复 WPA3 SAE 登录主密钥。https://www.openwall.com/lists/oss-security/2026/12/12/5
- Saarinen 在 NIST pqc-forum 发布第三轮附加签名候选的已验证问题清单（九个候选共 84 项）。https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/9SnVazDUxvI

## 七、论文与研究进展

- ePrint 2026/3187：椭圆曲线离散对数的亚指数时间经典算法。https://eprint.iacr.org/2026/3187
- ePrint 2026/3208：光滑次数分圆域子域上 RLWE 的拟多项式量子攻击；ePrint 2026/3212：Anthropic 拟多项式量子格算法的可复现性与资源分析。https://eprint.iacr.org/2026/3208 ；https://eprint.iacr.org/2026/3212
- ePrint 2026/3259：突破标准化 ML-KEM 的 Hertzbleed 频率侧信道压缩障碍。https://eprint.iacr.org/2026/3259
- ePrint 2026/3182：混合后量子 KEM 实现的安全风险（PQLint）。https://eprint.iacr.org/2026/3182
- ePrint 2026/3229：31 步 MD5 压缩函数的实用原像攻击；arXiv 2612.11613：39 步 SHA-256 条件碰撞代价。https://eprint.iacr.org/2026/3229 ；https://arxiv.org/abs/2612.11613
- ePrint 2026/3278：ZK 友好哈希 Polocolo 的代数密码分析；ePrint 2026/3184：LACUNA 发现 zkVM 健全性漏洞；ePrint 2026/3183：ZKSCOPE 检测零知识电路私有输入泄漏。https://eprint.iacr.org/2026/3278 ；https://eprint.iacr.org/2026/3184 ；https://eprint.iacr.org/2026/3183
- ePrint 2026/3258：ECDSA 单签名中代数巧合的公开可利用性研究，结论为否定性。https://eprint.iacr.org/2026/3258
- arXiv 2612.06526：基于确定性 QUASI 的聚合哈希签名。https://arxiv.org/abs/2612.06526
- 【缺口补抓】ePrint 2026/3328「Flipping CRYSTALS」：针对 Kyber 与 Dilithium 共享采样逻辑的 Rowhammer 故障注入，单个比特翻转即可恢复完整私钥（12月12日发布，未被当日日报收录）。https://eprint.iacr.org/2026/3328
- 【缺口补抓】ePrint 2026/3327：对 Tip5、Tip4、Tip4' 与 Monolith 等 Split-and-Lookup ZK 友好哈希给出 104 项实用密码分析结果（12月12日发布，未被当日日报收录）。https://eprint.iacr.org/2026/3327
- 【缺口补抓】ePrint 2026/3341：全轮 HIGHT 的相关密钥 Boomerang 攻击，在一类 2^103 密钥上恢复全部 128 位密钥，建模代价约 2^65 次加密（12月13日发布）。https://eprint.iacr.org/2026/3341
- 【缺口补抓】ePrint 2026/3308：证明素导子分圆环上固定秩自由模的欧氏 GapSVP 近似 NP 难，作者称这是该标准分圆环族上首个 Module-GapSVP 近似硬度结果（12月11日收到，12月13日公开）。X @PrazRama：https://x.com/PrazRama/status/2132151458543907164 ；https://eprint.iacr.org/2026/3308

## 说明

- 12 月 14 日的日报在本周报生成时尚未入库，缺口部分由本次补抓，条目以【缺口补抓】标注。
- 来源为各日报所记录的原始链接；X 条目保留 @用户名与帖子链接。
