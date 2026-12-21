# 密码学周报（北京时间2026年12月14日09:08 - 2026年12月21日09:07）

本周报汇总 vault「密码学二十四小时/」中 2026-12-15 至 2026-12-20 共 6 期日报（覆盖北京时间 12月14日09:24 至 12月20日09:16），并补入 12月14日日报（当日周报生成后才入库）中上周周报未收录的条目。12月14日09:08 至 09:24 之间没有新条目。12月21日日报在本周报生成时尚未入库，12月20日09:16 至 12月21日09:07 的缺口由本次补抓，条目以【缺口补抓】标注。已按主题去重合并。

## 一、比特币：密码学升级提案与 SHRINCS 评审

- Maxim Orlovsky 在 Delving Bitcoin 提交 Golditree 软分叉提案，以 P2ST 隐藏公钥并引入 Decaf448 Schnorr 签名，拟把经典椭圆曲线安全从约128位提高到约224位，不冻结旧币；约六个月后再加入紧凑哈希签名操作码。https://delvingbitcoin.org/t/3663 ；https://golditree.org/ ；X @BitcoinMagazine：https://x.com/BitcoinMagazine/status/2132506665278689722
- Sjors Provoost 提出 SHRINCS 子账户草案，让从种子恢复的钱包继续使用同一种子，避免因丢失状态计数器而只能走约5,777字节的无状态路径。https://delvingbitcoin.org/t/3666 ；https://git.sprovoost.nl/bips/prs/e0baba4a
- SHRINCS 规范仓库新增 PR #178，规定状态计数器递增并持久化失败时，签名者须中止或改走无状态路径。https://github.com/SHRINCS/shrincs-bip/pull/178
- David Chaum 发布 Q-Proof，用 SLH-DSA 后量子「影子密钥」为比特币提供无需分叉的标记机制；无影子密钥签名的花费仍可确认，由检查钱包标记。X @chaumdotcom：https://x.com/chaumdotcom/status/2132255487320334845 ；https://bitcoinmagazine.com/news/david-chaum-releases-quantum-proof ；https://github.com/timechainimmortality/q-proof
- 比特币后量子签名方案 SHRINCS 草案获分配编号 BIP 363（PR #2407 未合并），同日纳入含破坏性变更的修订。https://github.com/bitcoin/bips/pull/2407 ；X @BitcoinMagazine：https://x.com/BitcoinMagazine/status/2132888618339328080 ；https://cryptobriefing.com/bitcoin-shrincs-post-quantum-bip-363/
- shrincs.review 智能体审查称 SHRINCS 规范及共识代码尚无高危或严重发现；Bitcoin Magazine 称625名贡献者审查后未发现严重缺陷，站点显示28项中等问题。X @BitcoinMagazine：https://x.com/BitcoinMagazine/status/2132986996058685849 ；https://shrincs.review/
- Rob Hamilton 称 shrincs.review 约3.5万条「无发现」归档任务中，约3.4%（1097条）实有被模型安全护栏隐瞒的发现。X @Rob1Ham：https://x.com/Rob1Ham/status/2133337716859216224 ；https://shrincs.review/findings
- roasbeef 在 Delving Bitcoin 发帖探讨将 BIP 32、Schnorr 与 MuSig2 适配到 P-521，并发布实验库 libp521；指出 P-521 标量为66字节，超出 BIP 32 单个 HMAC 输出。https://delvingbitcoin.org/t/3723
- 比特币开发者发布修订版密码学升级提案 Waystone，删除 Tripwire 与预期停用机制，SHRINCS 备用分支改为推荐而非必需；新增 P2MR（bc1z）输出，支持 P-521、SHRINCS 及混合，不含单独 secp256k1。https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789 ；X @fanquake：https://x.com/fanquake/status/2133689015748682199 ；X @TheBlueMatt：https://x.com/TheBlueMatt/status/2133687846263492832
- 比特币开发者 James O'Beirne 等人提出新提案 Hashstone（Hashcover + P-521），取消禁止独立 secp256k1 的共识限制，保留 P2MR 中独立 secp256k1 选项，并纳入 P-521 与 SHRINCS。https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835 ；X @jamesob：https://x.com/jamesob/status/2134370899490926831 ；X @dario_nakamoto：https://x.com/dario_nakamoto/status/2134387771645280681
- 比特币社区围绕 Waystone 与 Hashcover/Hashstone 展开讨论，核心分歧在于是否在 P2MR 中强制禁用独立 secp256k1；社区指出换用 P-521 扩大的是经典安全边际，而非抗量子。X @Excellion：https://x.com/Excellion/status/2134117641417605181 ；X @ckba_build：https://x.com/ckba_build/status/2134327306390839745
- Bitcoin Magazine 称过去30天有82.4万枚比特币从量子暴露地址转出；该数字来自链上数据口径，日报未能打开原始数据页面核对。X @BitcoinMagazine：https://x.com/BitcoinMagazine/status/2132604944771359121
- 上周周报生成后入库的 12月14日日报另收录：Rob Hamilton 公布 shrincs.review 审查进展（250多项发现、300多名贡献者）X @Rob1Ham：https://x.com/Rob1Ham/status/2132121717329772717 ；Adam Back 长帖解释 SHRINCS+P-521 升级 X @adam3us：https://x.com/adam3us/status/2132068153035206730 ；elsirion 公布首笔 Fedimint SHRINCS 交易 X @EricSirion：https://x.com/EricSirion/status/2132165674252247460 ；XRPL 基金会成员称 AlphaNet 测试网验证者已全部迁移到 SHRINCS X @angell_denis：https://x.com/angell_denis/status/2132196118880796867
- 【缺口补抓】shafemtol 提出 Stonehedge 草案：在 Waystone 的 P2MR 中保留独立 secp256k1，并加入花费时可选的 Tripwire，让用户在 secp256k1 尚无实际攻击证明前继续使用它。https://delvingbitcoin.org/t/3838 （北京时间12月20日10:01）
- 【缺口补抓】sorinb 发布 Bitcoin Core v32.1 的密码物料清单（CBOM）草案，对应迁移计划中「先盘点现有密码使用」的第一步，作者称仍可能有错误。https://delvingbitcoin.org/t/3862 ；https://github.com/Transilvania-Quantum/bitcoin-core-cbom （北京时间12月21日04:48）
- 【缺口补抓】Michael18 提议进一步限制 P2MR 叶子中允许的公钥类型：禁止独立 secp256k1 与独立 P-521，只允许含 SHRINCS 或混合的组合。https://delvingbitcoin.org/t/3867 （北京时间12月21日07:26）
- 【缺口补抓】ePrint 2026/3380「QRMVL」：Eunji (Karin) Lee 提出面向比特币的有界状态哈希签名，普通花费用小规模 LMS 树，并以 SLH-DSA 作为无状态后备；论文指出用所花 outpoint 推导一次性密钥索引并不安全，因为手续费替换（RBF）会对同一 outpoint 重新签名。该文12月15日收到，12月20日修订。https://eprint.iacr.org/2026/3380

## 二、椭圆曲线离散对数与 AI 辅助密码分析

- Bernstein 与 Lange 发表声明，回应关于 AI 找到椭圆曲线离散对数「立方根攻击」的传闻：传闻中 P-256 每密钥约2^86次运算的攻击机器出自其2012年论文，构造代价过高，对攻击者无用。X @hashbreaker：https://x.com/hashbreaker/status/2132500976028258330 ；https://projectbullrun.org/statements/20261214-cuberoot.html
- 清华 Kaiyi Zhang 发布主要由 Codex 生成的预印本，声称给出一般椭圆曲线离散对数的 L[1/2] 经典算法（最坏 L_q[1/2,√12]）；Lean 仅验证另一算法达到 L[1/2,c]，当时尚无人工核查。https://hexagonmath.org/2612.02490v1 ；https://github.com/kzoacn/math/releases/tag/ec-dlog-sqrt12-v1 ；X @jakob_btc：https://x.com/jakob_btc/status/2132990096655986844
- roasbeef 称该新方法不优于 Pollard rho，lopp 称之为新一轮「椭圆曲线已破」恐慌；论文未给出实用交叉点。X @roasbeef：https://x.com/roasbeef/status/2132959113546268945 ；X @lopp：https://x.com/lopp/status/2133003217114173462
- Kaiyi Zhang 的二进制域离散对数多项式时间预印本在 Hexagon 以「安全原因」撤回后改题重新提交，重投稿称数学内容未变；该结果针对二进制域，不适用于比特币等素域曲线。https://hexagonmath.org/2612.02048v1 ；https://hexagonmath.org/2612.02475v1 ；X @zkchesterton：https://x.com/zkchesterton/status/2132985792595399026
- Eike Kiltz 发布预印本，称一般椭圆曲线离散对数可在 L[1/2, 2] 时间内求解，借助 GPT-6.3 Astra 将常数由 √12 降至2；并称大常数下对 P-256 等仍不实用。https://hexagonmath.org/2612.03048v1 ；X @crypto_theory：https://x.com/crypto_theory/status/2133297832375541942 ；X @TheBlueMatt：https://x.com/TheBlueMatt/status/2133315295720951876
- 张凯羿发布长文《Some Progress on the Discrete Logarithm Problem》，披露用 GPT-6.3 Astra 协作的经过，并公开三段经删节的对话记录；预印本仍待独立审查。https://www.kaiyizhang.com/articles/discrete-logarithms.html ；https://github.com/kzoacn/math/tree/main/transcripts
- Tim Ruffing 指出张凯羿预印本的 2^151 只是主项，按证明自身的界在256位曲线上代价远高于此，最佳攻击仍是 Pollard rho。X @real_or_random：https://x.com/real_or_random/status/2133116620079788205 ；https://www.theblock.co/news/ecosystems/2026-12-16-ai-generated-research-claims-new-theoretical-advance-in-breaking-cryptography-used-by-bitcoin-but-method-remains-impractical-455792
- Scott Aaronson 撰文评述该进展，认为比特币社区应更认真对待签名迁移：渐近复杂度优于此前传闻的立方根量级，256位上仍不敌 Pollard rho，但改进空间值得警惕。https://scottaaronson.blog/?p=10496
- Shuchang Liu、Bingsheng Zhang、Kui Ren 发布固定奇特征有限域离散对数的确定性多项式时间算法预印本，给出 Õ(p^12 n^14) 时间算法。https://hexagonmath.org/2612.02709v1
- 匿名作者发布奇特征有限域离散对数的一致无条件 L[1/3] Las Vegas 算法预印本，不依赖 GRH 与光滑性启发式；作者称隐含常数很大，仅为理论结果。https://hexagonmath.org/2612.03004v1
- Raullen Chai 与 Xinxin Fan 发布短文，称借曲线对称性将 secp256k1 上的亚指数常数从 √12 降至 √6，但隐藏开销使实际代价仍远高于 Pollard rho。X @Raullen：https://x.com/Raullen/status/2133079403152454037
- Gautam Botrel 称发现针对 BLS12-381 配对求逆的无条件立方根攻击，随后发布完整论文，称其在纸面上将 BLS12-381 降至90比特以下，并称 BLS12-381、BN254 实际仍安全，secp256k1 等不受影响。X @zkgbo：https://x.com/zkgbo/status/2133317479090835862 、https://x.com/zkgbo/status/2133629447353872412 ；https://github.com/gbotrel/orbit-batch
- 以太坊基金会研究员 Antonio Sanso 称其团队独立得到一般椭圆曲线离散对数的 L[1/2, 2] 算法，估256位曲线约需2^391次运算、2^53内存，交叉点约2104位。X @asanso：https://x.com/asanso/status/2133564920021020885
- Eike Kiltz 转发 Jacob Sussman 为其 L[1/2, 2] 预印本所做的 Lean 4 形式化仓库，仓库称含67个已验证模块，形式化本身尚未经独立人工审查。X @crypto_theory：https://x.com/crypto_theory/status/2133612764912578988 ；https://github.com/jacobalansussman/ec-dlog-lhalf2-lean
- Zhinan Wang、Wenkang Zhang、Jincheng Zhuang 发布奇特征有限域离散对数的零错误 Las Vegas 算法预印本，以 Liu 等的奇特征结果为前提，给出期望时间 (pn)^(9+o(1))，标注主要由 AI 生成。https://hexagonmath.org/2612.03533v1
- Justin Drake 称以太坊基金会七名研究人员发现一种尚未公开的、对椭圆曲线密码「更具破坏性」的攻击，并再次敦促 Tornado Cash 用户尽快撤资；12月19日 Bitcoin.com News 再次报道，引发托管机构关注。https://www.theblock.co/news/ecosystems/2026-12-17-ethereum-foundation-researchers-found-a-much-more-devastating-attack-on-elliptic-curve-cryptography-justin-drake-says-455926 ；X @BitcoinNews：https://x.com/BitcoinNews/status/2134288896129441845
- Md. Al-Amin Khandaker 审查两个 L[1/2] 椭圆曲线离散对数算法的形式化与代价估计，称张凯羿的 Lean 存档未认证 √12 或常数2，所审查证据未显示对 P-256 等的实际攻破。https://hexagonmath.org/2612.03686v1
- Jacob Sussman 在其 Lean 形式化仓库提交自包含的「Paper 2」，讨论参数无关的安全下界与结构性障碍；作者称即使格预言机零代价，256位仍需超过128位安全强度。https://github.com/jacobalansussman/ec-dlog-lhalf2-lean/blob/main/papers/paper2_ecdlp_barriers_hexagon.pdf
- Raullen Chai 发布「银河算法」论文并开源 Galactic Discriminant 工具，称12月的 secp256k1 亚指数结果在实际规模下均不实用；结论为作者自评，未经独立审查。X @Raullen：https://x.com/Raullen/status/2133943545790923251 ；https://github.com/raullenchai/open-research

## 三、以太坊及其他公链的后量子进展

- Vitalik 提议将160比特定为以太坊长期安全目标，主张最终把以太坊各组件提升到160比特安全。https://ethereum-magicians.org/t/why-160-bits-should-be-ethereums-long-term-security-level/30775 ；X @VitalikButerin：https://x.com/VitalikButerin/status/2132623515660779926
- Solana 基金会发布12月14日后量子进展更新：Anza 全后量子原型集群维持1.8万 TPS，Squads 主网实现 Falcon-512 签名。X @solana：https://x.com/solana/status/2132517855291646292 ；https://solana.com/news/post-quantum-update-december-14
- Solana 随后称后量子升级提前至2027年2月，比此前指引早一个月，并将后量子共识安全纳入该次升级；称 Anza 已在后量子集群测试 Falcon-512、ML-DSA-44 等。X @solana：https://x.com/solana/status/2133605046889636017
- Zcash 基金会发布 Zebra 8.0.0，NU8 于12月17日在主网区块3,685,000激活，透明地址可用 Bonsai 后量子签名，Sapling 停止新存入。https://zfnd.org/zebra-8-0-0-is-out-nu8-activates-on-mainnet-at-block-3-685-000/ ；X @Zcash：https://x.com/Zcash/status/2133409720325042643 ；X @ZcashFoundation：https://x.com/ZcashFoundation/status/2133504797332382124
- Optimism 联合创始人 Karl Floersch 宣布加快 OP Stack 链的后量子路线图，协议层升级目标提前至2027年，排序器区块签名与批次提交拟改用哈希签名，钱包迁移目标为2029年。https://optimism.io/blog/accelerating-the-post-quantum-roadmap-for-op-stack-chains
- Base 成立后量子工作组，33家创始成员（含 Coinbase、Ledger、Uniswap 等）协同推进，后量子账户目标最早2027年一季度上线。https://blog.base.org/post-quantum-working-group ；X @base：https://x.com/base/status/2133623775396860330
- BNB Chain 宣布 Hooke 硬分叉将引入后量子签名验证，支持 ML-DSA-65 与 SLH-DSA-SHA2-128s，为可选功能；测试网定于12月21日06:30 UTC（北京时间14:30）激活。X @BNBChainDevs：https://x.com/BNBChainDevs/status/2133539013713641882 ；X @cz_binance：https://x.com/cz_binance/status/2133544109201903781
- Linea 发布后量子与后 AI（PQAI）路线图，计划先将最终证明所用曲线由 BN254 换成 BLS12-381，后续转向 RISC-V 证明器与哈希证明。X @LineaBuild：https://x.com/LineaBuild/status/2133602196679803102
- Ava Labs 发布 Quill，让 Avalanche 上现有多签钱包通过预编译验证 ML-DSA 后量子签名，已在 L1 测试网上线。https://www.theblock.co/news/ecosystems/2026-12-17-avalanche-unveils-quill-bring-post-quantum-security-multisig-wallets-455835
- MoneyGram 与 Crossmint 称在 Stellar 主网完成首笔后量子签名交易，现有钱包可不转移资金启用后量子密钥。X @MoneyGram：https://x.com/MoneyGram/status/2133579111788351941 ；X @crossmint：https://x.com/crossmint/status/2133578112935850239 ；X @StellarOrg：https://x.com/StellarOrg/status/2133580007666602158
- Circle 在以太坊核心开发者执行层会议上主张后量子升级采用 ML-DSA-65，而开发者此前倾向基于哈希的 leanSPHINCS；会议未作出协议层面的决定。X @WuBlockchain：https://x.com/WuBlockchain/status/2133888086522425636 ；https://cryptobriefing.com/circle-ml-dsa-65-ethereum-post-quantum/
- Bittensor 称已将验证者出块、终局与治理密钥切换为 ML-DSA 后量子签名，个人钱包迁移仍为自愿。https://www.theblock.co/news/ecosystems/2026-12-18-bittensor-moves-validators-to-post-quantum-signatures-can-activate-emergency-switch-in-under-five-minutes-456121 ；X @bittensor：https://x.com/bittensor/status/2133983857385017808
- MultiversX 联合创始人 Beniamin Mincu 发布后量子与 AI 安全（PQAI）路线图，内部测试安排在圣诞周，选择性测试网部署定于2027年1月。X @beniaminmincu：https://x.com/beniaminmincu/status/2133932683071762539

## 四、交易所、托管、基础设施与政府

- 西班牙国家密码中心 CCN 更新 CCN-STIC 221 与 807 两份密码指南，并推出 Quantum Resistant 标识。X @CCNCERT：https://x.com/CCNCERT/status/2132495415777825130
- BT 与 Ciena 宣布英国首条城际量子安全链路，在曼彻斯特至克罗伊登510公里光纤线路上试用 ML-KEM。https://newsroom.bt.com/bt-strengthens-cyber-resilience-by-delivering-the-uks-first-intercity-quantum-safe-connectivity-with-ciena/
- Swissquote 与 Taurus 称在 Circle 的 Arc 主网完成银行首批后量子交易，使用 SLH-DSA 签名与 ERC-4337 智能账户。https://www.taurushq.com/blog/taurus-announces-that-it-has-executed-together-with-swissquote-on-taurus-protect-digital-asset-custody-solution-the-first-ever-post-quantum-transactions/
- RedStone 与 Securitize 在以太坊 Sepolia 测试网推出 ML-DSA 签名的代币化基金净值数据源，覆盖 BUIDL 等基金。https://www.theblock.co/news/defi/2026-12-15-redstone-securitize-test-post-quantum-signatures-for-data-from-blackrocks-buidl-and-other-tokenized-funds-on-ethereum-455426
- Coinbase 密码学负责人 Lindell 称正加速后量子金库升级，并认为比特币最早可在明年3月完成量子安全升级。https://www.theblock.co/news/ecosystems/2026-12-15-coinbase-fast-tracks-post-quantum-vault-upgrade-cryptography-chief-says-all-hands-on-deck-455628
- Binance 发布后量子路线图：1月底前完成部分系统升级，3月底前冷钱包改用一次性地址，并出资至少1000万美元支持公链升级；币安称一次性地址不能替代链上抗量子签名。X @binance：https://x.com/binance/status/2133602765708697839
- Circle 推出 PQ Registry，在链上记录现有钱包地址与后量子密钥的关联；Circle 称登记本身不能保护资金。X @circle：https://x.com/circle/status/2133636171234521216
- 德国联邦信息安全办公室（BSI）更新关于先进 AI 模型对密码学影响的说明，建议尽快以至少384位椭圆曲线替代256位曲线；称目前无急性威胁。https://www.bsi.bund.de/DE/Service-Navi/Presse/Alle-Meldungen-News/Meldungen/2026/KI-Modelle_Kryptografie_261215.html
- 法国国家网络安全局（ANSSI）发布关于椭圆曲线与后量子过渡的意见，建议椭圆曲线参数至少384位、RSA 至少3072位，并坚持混合方案。https://cyber.gouv.fr/actualites/courbes-elliptiques-et-transition-post-quantique/ ；X @ANSSI_FR：https://x.com/ANSSI_FR/status/2133882579652669905
- 微软宣布将关键产品与服务过渡到后量子密码的目标由2029年提前至2027年底，采用混合密码，并计划2027年1月下旬公布路线图更新。https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/ ；X @satyanadella：https://x.com/satyanadella/status/2133971370824650921
- Cloudflare 密码学者 Bas Westerbaan 在 X 点赞 GitLab 全面支持 ML-DSA 混合后量子 SSH 密钥（GitLab 19.7 支持 ssh-mldsa44-ed25519），并公开喊话 GitHub 跟进。X @bwesterb：https://x.com/bwesterb/status/2134410894218351101 ；https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/
- 印度政府联合主办国家量子就绪专题研讨会，聚焦后量子密码迁移路线与关键基础设施防护。https://menafn.com/1112141677/Govt-Co-Organises-Workshop-To-Advance-Indias-Quantum-Readiness
- 吁 Anthropic 与 OpenAI 向密码学界开放前沿模型的公开信，签署人数由298名增至324名；《Science》对此作了报道。https://cryptography-letter.ai/ ；https://www.science.org/content/article/cryptographers-sound-alarm-ai-firms-limit-access-frontier-models
- Matthew Green 称 OpenAI 已在 Codex 中加入反密码分析护栏，API 也加上了限制，并称这些护栏不稳定且具概率性；此为其个人观察，OpenAI 未就此发布说明。X @matthew_d_green：https://x.com/matthew_d_green/status/2133943117619363947

## 五、论文与研究进展

- 12月14日日报补录：ePrint 2026/3284，AI 智能体生成的数字签名方案密码分析，报告20项结果，作者称未经人工独立核验 https://eprint.iacr.org/2026/3284 ；ePrint 2026/3312，45步 RIPEMD-160 的实用碰撞攻击 https://eprint.iacr.org/2026/3312 ；ePrint 2026/3287，Olive，仅用哈希签名保护比特币持有人的后继链设计 https://eprint.iacr.org/2026/3287
- arXiv 2612.18307：对逾百亿个 ECDSA、Schnorr 与 EdDSA 签名开展弱随机数研究，共恢复410,566个私钥，涉及约660万美元。https://arxiv.org/abs/2612.18307
- ePrint 2026/3319：用概率截断差分改进 ARX 密码的差分线性分析，给出首个7轮 SipHash 区分器。https://eprint.iacr.org/2026/3319
- arXiv 2612.20473：Saarinen 总结中国 NGCC 首周 AI 密码分析，119个候选中89个共有191项发现，其中78项评为严重。https://arxiv.org/abs/2612.20473
- arXiv 2612.20452：用特权桥接突破神经密码分析的训练瓶颈，把 PRESENT-64 神经区分从8轮推进到10轮。https://arxiv.org/abs/2612.20452
- Hexagon 预印本：Yiming Gao、Honggang Hu 给出精确欧氏最近向量问题（CVP）时间与空间均为 2^((1-ε)n+o(n)) 的经典随机算法。https://hexagonmath.org/2612.03232v1
- Hexagon 预印本：Thijs Laarhoven 给出精确欧氏 CVP 的量子算法，无条件运行时间 2^(0.57286n+o(n))。https://hexagonmath.org/2612.03638v1
- Seyoon Ragavan 称 GPT 找到仅依赖模 N² 乘法群上短指数判定性 Diffie–Hellman 假设的全同态加密构造，参数为银河级。X @seyoonragavan：https://x.com/seyoonragavan/status/2133830771895157140 ；https://hexagonmath.org/2612.02770v3
- arXiv CryptoBench-SC：面向智能体对称密码分析能力的可验证评测基准，含170个任务，最佳组合可验证完成率仅37.1%。https://arxiv.org/abs/2612.29063
- 12月19日至20日的 ePrint 修订：2026/3208 将拟多项式时间量子 RLWE 攻击推广至光滑次数分圆域的所有子域 https://eprint.iacr.org/2026/3208 ；2026/3290 偶数模数下已知协方差 Ring/Module-LWE 的判定攻击 https://eprint.iacr.org/2026/3290 ；2026/3332 改进 HCF-AES-256 与 Romulus-H 碰撞分析 https://eprint.iacr.org/2026/3332 ；2026/3323 SOLMAE 全整数签名实现 https://eprint.iacr.org/2026/3323 ；2026/2836 双高效 PIR https://eprint.iacr.org/2026/2836 ；2026/1903 选定分块 BAA 码 https://eprint.iacr.org/2026/1903 ；2026/2140 QROM 中带量子建议的自适应重编程 https://eprint.iacr.org/2026/2140

## 说明

- 12月21日的日报在本周报生成时尚未入库，缺口部分由本次补抓。补抓来源为 Delving Bitcoin 新帖与 IACR ePrint 更新；期间 X 上的后量子讨论多为对前几日已收录消息的转述，未另列。
- 来源为各日报所记录的原始链接；X 条目保留 @用户名与帖子链接。AI 辅助的离散对数结果均仍待独立审查，日报与相关研究者均未认定其对实用曲线构成实际攻破。
