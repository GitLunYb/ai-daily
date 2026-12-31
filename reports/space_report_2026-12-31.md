# 航天日报 · 2026-12-31

> 数据说明：本期原始数据以 Hacker News 与 arXiv 条目为主，实体标签（SpaceX、NASA、ESA、CASC 等）为数据源自动标注，与内容主题并不总是一致。以下严格按条目标题与摘要内容归类，不依据实体标签推断。多数条目无 stars 字段，故不标注星数。

---

## TL;DR

1. **NASA 开源「Text-to-Spaceship」数据集 T2S 连发 v0.54–v0.56**，把支架结构设计问题标准化为 JSON schema，并引入 RBE3 载荷连接约定，指向「文本→可分析结构」的生成式设计范式。
2. **SpaceX 被曝用 Anthropic 模型蒸馏训练 Grok**，随后失去 Anthropic 访问权限，引发对航天企业 AI 供应链合规的讨论。
3. **两名学生通过普通以太网口攻破 Starlink 用户终端**，终端侧攻击面成为星座安全的新焦点。
4. **SpaceX 申请部署月球通信卫星网络**，地月空间通信基础设施进入监管申报阶段。
5. **NSA 发布后量子密码联合声明并点名脆弱算法**，航天测控与星地链路密码迁移窗口正在收窄。

---

## 卫星与星座

### Bilevel Decision-Focused Spectrum Cartography for Robust Power Control in LEO Satellite Networks
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48873v1)

面向波束跳变 LEO 星座，用双层决策聚焦的频谱制图从稀疏测量重建空间射频图，支撑抗干扰功率分配。简评：把「重建精度」直接对齐「资源分配收益」，是星座频谱管理里少见的端到端思路；但摘要未给出星座规模与实测验证，工程可用性待观察。

### Confidence Gated LLM Scheduling With Estimated Digital Twins for RIS Assisted LEO Downlinks
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48397v1)

用估计数字孪生 + 置信门控 LLM，在 RIS 辅助 LEO 下行过境前完成码字调度。简评：数字孪生与 LLM 决策结合的方向正确，但「估计孪生」的误差如何传导到调度置信度，是这类工作最容易被质疑的一环。

### LLM Guided Adaptive Joint Cell Satellite Association and Beam Hopping in Dense LEO Networks
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48387v1)

用 LLM 把变化的服务优先级与业务预测翻译为密集 LEO 网络的小区关联与波束跳变决策。简评：与上条同组作者，属同一技术路线的姊妹工作；LLM 在此扮演「策略翻译器」而非求解器，定位清晰。

### Solar Energetic Particle Return Levels, Geomagnetic Access, and Proton Exposure Across Satellite Orbits
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48817v1)

量化太阳高能粒子回归水平、地磁可达性与不同轨道质子暴露，重点关注地磁扰动期屏蔽失效情形。简评：直接服务于轨道选择与器件抗辐射设计，是本期少有的「硬」空间环境工程论文。

### VGGSaT: Learning Pose and Geometry in Orbit
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48477v1)

前馈模型从多视角图像重建在轨航天器位姿与三维形状，针对稀疏前景、镜面反射与极端光照。简评：在轨服务与非合作目标观测的刚需能力；难点在于真实在轨数据稀缺，训练分布与在轨分布差距是主要风险。

### PAMPA: Photos And Multilingual Polygon Annotations
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48898v1)

面向遥感视觉语言模型的多语言、带多边形标注的地理编码图文数据集。简评：遥感 VLM 的数据短板在标注语言与几何精度，该工作补的是基础设施而非模型。

---

## 空间攻防

### A SpaceX Odyssey: Hacking the Starlink User Terminal
**评分 9.2** ｜ 2026-12-28 ｜ [链接](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/)

CCC 会议报告，系统讲解对 Starlink 用户终端的逆向与攻破路径。简评：终端是星座攻击面中「物理可达、固件封闭」的一环，此类公开研究对终端加固具有直接参考价值。

> **技术深入**：用户终端位于用户侧，攻击者具备物理接触与本地网络接入条件，因此威胁模型与星上载荷完全不同——重点在固件签名与安全启动链、调试接口与产测模式残留、以及本地以太网/管理接口的输入校验。一旦终端被控，攻击者可能获得对天线指向、链路配置乃至终端所接入本地网络的横向移动能力。对星座运营方而言，这意味着终端安全必须按「消费级设备 + 关键基础设施」双重标准设计：可远程验证的启动链、最小化本地攻击面、以及异常行为的星地联合检测。本期另有媒体报道称两名学生通过普通以太网线攻破 Starlink 天线（见下条），与该报告形成呼应。

### Starlink Dish Hacked by Two Students Through an Ordinary Ethernet Cable
**评分 3.1** ｜ 2026-12-30 ｜ [链接](https://www.gadgetreview.com/starlink-dish-hacked-by-two-students-through-an-ordinary-ethernet-cable)

媒体报道称两名学生仅通过普通以太网线攻破 Starlink 天线。简评：与上条 CCC 报告相互印证，说明终端本地接口是现实可利用路径；报道细节有限，具体影响范围需以厂商公告为准。

### USG Follow-Up Joint Statement on Post Quantum Cryptography
**评分 9.2** ｜ 2026-12-30 ｜ [链接](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)

美国政府后量子密码联合后续声明。简评：政策动向，但对航天测控链路、星地指令认证与地面段密钥体系的迁移时间表有直接约束力，值得跟踪。

### After weeks of speculation, NSA identifies vulnerable cryptographic algorithms
**评分 4.0** ｜ 2026-12-30 ｜ [链接](https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/)

NSA 点名存在风险的密码算法。简评：与上条构成同一政策链条，算法清单是航天系统密码清点的直接输入。

### NSA Warns of A.I.'S Threat to Encryption for Messaging, Banking and More
**评分 3.4** ｜ 🆕 2026-12-31 ｜ [链接](https://www.nytimes.com/2026/12/30/us/politics/ai-encryption-nsa-warning.html)

NSA 警告 AI 对加密体系的威胁。简评：政策层面提示，与后量子迁移议题叠加，构成航天通信安全的双重压力。

### Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX
**评分 9.4** ｜ 2026-12-29 ｜ [链接](https://github.com/colombo-77/trapman)

针对 ARTEX 一类 AI 攻击代理构建的蜜罐+焦油坑+迷宫基础设施，动态生成环境以拖慢攻击者并消耗其 token。简评：把「对抗 AI 攻击者」转化为「消耗其推理预算」的防御经济学思路，对地面段与测控网的自动化防御有借鉴意义；但属通用网络安全工具，非航天专用。

### Secret Documents Reveal NSA Campaign Against Encryption (2013)
**评分 3.8** ｜ 2026-12-30 ｜ [链接](https://archive.nytimes.com/www.nytimes.com/interactive/2013/09/05/us/documents-reveal-nsa-campaign-against-encryption.html)

2013 年 NSA 针对加密体系行动的旧文重提。简评：历史背景材料，与本期后量子议题形成对照。

### The CIA's covert playbook in Cuba: An "AMTRUNK" precedent
**评分 9.1** ｜ 2026-12-28 ｜ [链接](https://nsarchive.gwu.edu/briefing-book/cuba/2026-11-17/cias-covert-playbook-cuba-amtrunk-precedent)

解密档案，梳理 CIA 在古巴的隐蔽行动先例。简评：情报史材料，与航天技术无直接关联，仅作政策背景参考。

---

## 航天前沿与新方法

### nasa/T2S v0.56
**评分 8.5** ｜ 2026-12-30 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.56)

NASA「Text-to-Spaceship」开放标准与数据集更新：A15/A20/A39/A44/A68 等案例开始建模支架安装面，A29/A46 首次引入障碍物约束。简评：把结构设计问题形式化为可计算约束集，是生成式设计落地的关键一步。

### nasa/T2S v0.55: RBE3 load connections and STEP-only submissions
**评分 8.5** ｜ 2026-12-30 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.55)

引入 RBE3 载荷分配连接约定（不增加刚度），并支持仅提交 STEP 模型。简评：连接建模约定直接决定有限元结果可信度，这是从「能生成」走向「能评审」的必要规范。

### nasa/T2S v0.54: structures schema and Text-to-Structure Design Challenge
**评分 8.5** ｜ 2026-12-29 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.54)

发布 structures schema v0.54，用 JSON 定义支架结构设计问题（含紧固件等），并发起 Text-to-Structure 设计挑战赛。简评：以公开挑战赛牵引数据集建设，是敏捷研制与开放创新的典型组织方法。

> **深入**：T2S 三连发的价值不在单点算法，而在**把航天结构设计问题变成机器可读、可批量评测的基准**。schema 定义问题（紧固件、安装面、障碍物），RBE3 约定定义「如何把载荷传到紧固孔而不引入虚假刚度」，STEP-only 提交则统一了几何输入格式。三者合起来构成一条从自然语言需求 → 参数化结构 → 可复现有限元评审的流水线。对航天研制的意义在于：支架这类「低价值、高数量、强约束」的零件最适合被自动化，而它们恰恰占用了大量设计人力。风险在于基准与真实飞行件之间仍有巨大鸿沟——载荷谱、材料批次、工艺公差、鉴定试验都不在 schema 内，模型可能「过基准而不过评审」。

### nasa/scrub Release v3.0.4
**评分 8.5** ｜ 2026-12-30 ｜ [链接](https://github.com/nasa/scrub/releases/tag/v3.0.4)

NASA 开源工具 scrub 更新：清理 CodeQL 问题、在执行前尝试解析命令、用捕获的命令工具包装 Popen。简评：面向命令执行安全的工程化加固，属软件供应链与地面系统运维范畴。

### nasa/spacewasm v0.8.0-rc.8
**评分 3.2** ｜ 2026-12-30 ｜ [链接](https://github.com/nasa/spacewasm/releases/tag/v0.8.0-rc.8)

spacewasm 候选版本更新，主要为 CI 基准测试与工作流 YAML 修复。简评：信息有限，从标题与变更看属构建与 CI 维护性更新。

### nasa/opera-sds-pge OPERA R6 DISP-NI PGE Release Candidate 2.0
**评分 3.2** ｜ 2026-12-30 ｜ [链接](https://github.com/nasa/opera-sds-pge/releases/tag/6.0.0-rc.2.0-disp-ni)

OPERA 项目 R6 DISP-NI 产品生成引擎候选版，集成 DISP-NI SAS v0.4.0「CalVal」版本。简评：对地观测数据产品流水线的常规迭代，CalVal 集成意味着进入定标验证阶段。

### PICSP3D: a parallel three-dimensional electrostatic particle-in-cell code for plasma-object interaction
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48299v1)

开源 3D3V 静电粒子模拟代码，面向低压等离子体与导体相互作用。简评：航天器充电与等离子体鞘层仿真的基础工具，开源可降低相关研究门槛。

### How to make atomically precise materials
**评分 8.2** ｜ 2026-12-28 ｜ [链接](https://playground.thrice.me/mbe/)

介绍分子束外延等原子级精确材料制备方法的交互式科普。简评：与量子器件、精密光学镀膜等航天前沿材料方向相关，属方法科普而非研究成果。

### AIGENT: AI Governance Enforcement via Non-Invasive Classification of Machine Learning Workloads
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48724v1)

通过非侵入式分类判定机器学习工作负载的治理相关属性，以落实 AI 监管义务。简评：对航天机构内部 AI 合规审计有方法参考价值。

### FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48820v1)

构建科学进展图谱以辅助识别开放知识缺口与选题。简评：科研组织方法创新，可用于航天预研方向的文献态势分析。

### Beyond Shared Context: Infrastructuring Human-Agent Work
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48754v1)

讨论人与智能体围绕目标与规格等共享抽象开展协作的基础设施设计。简评：与 MBSE 中「规格即共享抽象」的思路同源，对研制流程人机协同有启发。

### An AI Emulator of State-of-the-Art Climate Models with Increased Agilities
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48496v1)

用 AI 模拟器替代高成本地球系统模式，提升情景探索效率。简评：对地观测与气候应用侧的算力替代路径，与数字孪生思路一致。

### Self-evolving AI agents acquire and transfer experimental know-how
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48797v1)

自演化智能体获取并迁移实验「诀窍」类隐性知识。简评：直指试验/测试环节的经验传承难题，对航天试验队伍知识管理有潜在价值。

### AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI
**评分 4.3** ｜ 2026-12-30 ｜ [链接](https://arxiv.org/abs/2612.48312v1)

用智能体规模化生成可验证、任务感知的 3D 仿真环境。简评：仿真环境生成自动化，对在轨操作训练与地面验证环境构建有方法借鉴。

### AI Dominates Hacker News: All Top Stories Are AI-Related, 6 About Anthropic
**评分 8.4** ｜ 2026-12-29 ｜ [链接](https://news.ycombinator.com/item?id=51109643)

统计称 HN 24 小时热榜全部与 AI 相关，其中 6 条涉及 Anthropic，讨论焦点为隐私、监控与审查。简评：行业情绪指标，反映 AI 治理议题已压过技术议题。

### AI in 2050: Three obsessions and a utopia
**评分 9.3** ｜ 2026-12-28 ｜ [链接](https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/)

英国皇家学会关于 2050 年 AI 的三种执念与一种乌托邦的长文。简评：长期技术治理视角，对航天长期规划中的 AI 假设有校准作用。

### Microsoft CEO admits he's not convinced AI is improving people's lives
**评分 8.4** ｜ 2026-12-28 ｜ [链接](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off)

微软 CEO 公开表示不确定 AI 是否改善了人们的生活。简评：产业界高层对 AI 效益的公开保留态度，