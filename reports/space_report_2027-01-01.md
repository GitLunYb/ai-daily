# 航天日报 · 2027-01-01

> 数据采集日期：2027-01-01 ｜ 来源：Hacker News、GitHub、arXiv 等公开渠道
> ⚠️ 说明：本期原始数据中大量条目与航天无直接关联（如 AI 社区讨论、编程工具等），以下仅收录与航天/空间领域相关或具有航天方法借鉴价值的内容。部分条目 entity 标签与内容不符，已按实际内容归类。

---

## TL;DR

1. **NASA T2S（Text-to-Spaceship）连续发布 v0.54–v0.56**，推进"文本到航天器结构"开放标准与数据集，新增结构 schema、RBE3 载荷连接与安装面建模。
2. **NASA spacewasm v0.8.0-rc.8** 发布，推进航天器软件 WebAssembly 化运行环境。
3. **SpaceX 被曝蒸馏 Anthropic 模型训练 Grok**，引发 AI 知识产权与出口合规争议，SpaceX/Tesla 被切断 Anthropic 访问权限。
4. **SpaceX 申请部署月球通信卫星网络**，月球轨道通信基础设施竞争升温。
5. **美国 NSA 发布后量子密码联合声明并点名脆弱算法**，航天通信加密体系面临迁移压力。

---

## 卫星与星座

### SpaceX 申请部署月球通信卫星网络
📅 2026-12-29 ｜ 评分 2.7 ｜ [链接](https://www.bloomberg.com/news/articles/2026-12-29/spacex-asks-to-launch-satellite-network-for-moon-communications)

SpaceX 向监管机构申请发射用于月球通信的卫星网络。（信息有限，基于标题）

**简评**：月球通信星座从概念走向频谱/轨道申报阶段，是 Artemis 时代月球基础设施竞争的前哨。评分偏低反映讨论热度有限，但战略意义值得持续跟踪。

---

## 空间攻防

### USG 后量子密码联合声明（跟进版）
📅 2026-12-30 ｜ 评分 9.4 ｜ [链接](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)

美国政府发布关于后量子密码（PQC）的跟进联合声明。

**技术深入**：后量子密码迁移对航天领域影响深远——卫星测控链路、星间链路、载荷数据加密均依赖公钥体系，而现有 RSA/ECC 在量子计算威胁下面临退役压力。PQC 算法（如 ML-KEM、ML-DSA）对星上计算资源、密钥存储、协议栈改造提出新约束，尤其对资源受限的小卫星平台构成挑战。航天器加密体系需在任务周期内完成算法敏捷化设计，以应对"先窃取、后解密"（harvest-now-decrypt-later）威胁。

**简评**：政策信号明确，航天测控与星间通信加密迁移应纳入型号研制基线。

### NSA 点名脆弱密码算法
📅 2026-12-30 ｜ 评分 4.5 ｜ [链接](https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/)

NSA 在数周猜测后确认了一批存在漏洞的密码算法。

**简评**：与上条 PQC 声明形成配套，为航天通信加密迁移提供具体清单依据。

### NSA 警告 AI 对加密的威胁
📅 2026-12-31 ｜ 评分 3.4 ｜ [链接](https://www.nytimes.com/2026/12/30/us/politics/ai-encryption-nsa-warning.html)

NSA 警告 AI 对消息、银行等加密体系的威胁。

**简评**：AI 辅助密码分析对航天链路安全的潜在冲击值得关注，政策层面提点即可。

### Starlink 终端被两名学生通过普通以太网线攻破
📅 2026-12-30 ｜ 评分 3.3 ｜ [链接](https://www.gadgetreview.com/starlink-dish-hacked-by-two-students-through-an-ordinary-ethernet-cable)

两名学生通过普通以太网线入侵 Starlink 天线终端。（信息有限，基于标题）

**简评**：用户终端侧攻击面是星座安全的薄弱环节，物理接口防护与固件签名验证需加强。

### 其他空间攻防相关（政策/军备动向，简提）
- **美国首部禁止与战争/恐怖主义挂钩的预测市场合约法律生效**（2026-12-31，评分 9.3）[链接](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html)
- **希腊总理禁止部长在间谍软件案中作证**（2026-12-30，评分 3.8）[链接](https://www.politico.eu/article/greek-pm-kyriakos-mitsotakis-bans-his-ministers-from-testifying-in-spyware-trial/)
- **WhatsApp 元数据收集削弱端到端加密**（2026-12-31，评分 3.6）[链接](https://asturksever.github.io/Geoscope/)

---

## 控制与分系统（仅卫星相关）

### EdgeVPS：卫星图像辅助的边缘视觉定位系统（GNSS 拒止飞行）
📅 2026-12-31 ｜ 评分 4.0 ｜ [链接](https://arxiv.org/abs/2612.50437v1)

面向 GNSS 拒止场景的飞行器视觉定位系统，利用倾斜鱼眼相机与卫星图像匹配，解决起降阶段低空下视相机覆盖不足的问题。

**简评**：GNSS 拒止环境下的自主导航是卫星/飞行器 GNC 的重要方向，卫星影像辅助定位为星上/机载自主导航提供了新思路，对低轨卫星自主定轨亦有方法借鉴价值。

---

## 航天前沿与新方法

### NASA T2S v0.56
📅 2026-12-30 ｜ 评分 8.8 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.56)

NASA "Text-to-Spaceship" 开放标准与数据集 v0.56：新增多个支架安装面建模（A15/A20/A39/A44/A68），A29/A46 首次引入障碍物，M4 禁止支架正后方材料占用。

**深入**：T2S 是 NASA 推动"文本/规范驱动航天器结构设计"的开放基准，核心是让 AI 模型能够根据结构化规范生成可验证的航天器结构方案。v0.56 的安装面与障碍物建模意味着基准从"理想化几何"走向"真实装配约束"，这对 AI 生成设计的工程可用性至关重要——航天器支架设计必须考虑紧固件可达性、装配顺序与空间干涉，这些约束的显式化是 AI 辅助结构设计落地的关键一步。

**简评**：NASA 在 AI 辅助航天器设计标准化上持续投入，值得国内型号研制单位跟踪其 schema 设计思路。

### NASA T2S v0.55：RBE3 载荷连接与纯 STEP 提交
📅 2026-12-30 ｜ 评分 8.8 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.55)

新增 RBE3 载荷分配连接约定（非刚性连接），支持仅提交 STEP 文件。

**简评**：RBE3 连接约定使 AI 生成结构的有限元分析更贴近工程实际，避免刚性连接导致的应力失真。

### NASA T2S v0.54：结构 schema 与 Text-to-Structure 设计挑战赛
📅 2026-12-29 ｜ 评分 8.8 ｜ [链接](https://github.com/nasa/T2S/releases/tag/v0.54)

发布结构设计问题 JSON schema（覆盖紧固件等），并启动 Text-to-Structure 设计挑战赛。

**简评**：schema 化是 AI 辅助设计可评测化的前提，挑战赛机制有助于形成社区基准。

### NASA spacewasm v0.8.0-rc.8
📅 2026-12-30 ｜ 评分 3.4 ｜ [链接](https://github.com/nasa/spacewasm/releases/tag/v0.8.0-rc.8)

NASA spacewasm 发布候选版，新增 CI 基准测试与工作流修复。

**简评**：WebAssembly 在航天器软件中的应用探索，指向星上软件的可移植性与安全隔离，尚处早期。

### Trapman：面向 AI 攻击代理的蜜罐迷宫
📅 2026-12-29 ｜ 评分 9.5 ｜ [链接](https://github.com/colombo-77/trapman)

针对 ARTEX 等 AI 攻击代理构建的动态蜜罐+焦油坑+迷宫基础设施，旨在拖慢攻击者并消耗其 token。

**简评**：AI 攻防对抗的新形态，对航天信息系统主动防御有方法借鉴价值（如测控网诱骗防御）。

### 其他前沿方法（评分 4.5，摘要级）
- **Verifying the Verifiers：15 个代理基准的校准审计**（arXiv）[链接](https://arxiv.org/abs/2612.50941v1)——代理评测验证器可靠性审计，对航天 AI 评测体系有借鉴。
- **AI 代理在光学研究中的能力与局限**（arXiv）[链接](https://arxiv.org/abs/2612.50918v1)——光学设计/实验控制中的 AI 代理评估。
- **SWE-Steer：从错误状态软件工程会话评估代理纠错**（arXiv）[链接](https://arxiv.org/abs/2612.50907v1)
- **可验证的虚实结合自主实验平台 ADL**（arXiv）[链接](https://arxiv.org/abs/2612.50691v1)——科学代理在仿真与物理仪器间的闭环验证。
- **FlemingBench：AI 代理错过了多少科学发现？**（arXiv）[链接](https://arxiv.org/abs/2612.50532v1)——"任务外发现"能力评测。
- **ESA Gaia DR4 VOParquet/TAP 产品的时间原点与元数据缺陷**（arXiv）[链接](https://arxiv.org/abs/2612.50386v1)——Gaia DR4 轨道星表时间原点偏移 7.5 年，天文数据产品元数据质量问题，对空间科学数据管理有警示意义。
- **卫星与全天相机高分辨率云图用于区域太阳能建模**（arXiv）[链接](https://arxiv.org/abs/2612.50450v1)——GEO 卫星云图与全天相机融合的太阳能预报。
- **单极化 SAR 影像长尾地表覆盖分割**（arXiv）[链接](https://arxiv.org/abs/2612.50882v1)——SAR 遥感应用。
- **Mamba4RIO：4D 雷达-惯导里程计**（arXiv）[链接](https://arxiv.org/abs/2612.50892v1)——对星载/机载自主导航有方法参考。
- **NASA 卫星影像展示厄尔尼诺全球影响**（2026-12-31，评分 9.1）[链接](https://e360.yale.edu/digest/nasa-satellite-images-2026)——NASA 对地观测应用传播。
- **《火星救援》中的 Lisp S-表达式**（2026-12-31，评分 8.5）[链接](https://shemesh.larc.nasa.gov/fm/pvs/TheMartian/)——NASA 形式化方法趣谈。

---

## 商业与融资

### SpaceX 被曝蒸馏 Anthropic 模型训练 Grok
📅 2026-12-30 ｜ 评分 9.3 ｜ [链接](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)

NYT 报道 SpaceX 使用 Anthropic AI 训练 Grok；随后 Bloomberg 报道 SpaceX 与 Tesla 因"秘密提取模型"被切断 Anthropic 访问权限。

**简评**：AI 模型知识产权与合规风险进入航天企业视野，对航天企业 AI 供应链管理有警示意义。相关讨论：[Bloomberg 报道](https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt)（评分 4.0）、[Daring Fireball 评论](https://daringfireball.net/linked/2026/12/30/nyt-grok-distilling-claude)（评分 3.3）。

### 月球城市是工程问题
📅 2026-12-30 ｜ 评分 2.5 ｜ [链接](https://lunco.space/)

LunCo 项目主张月球城市建设本质是工程问题。（信息有限，基于标题）

**简评**：月球基础设施工程化讨论，热度有限。

### 其他商业动态（简提）
- **Oracle 借款至多 160 亿美元购买 OpenAI Jalapeño 芯片**（2026-12-30，评分 3.7）[链接](https://www.reuters.com/technology/oracle-borrowing-up-16-billion-buy-openais-jalapeo-chips-information-reports-2026-12-30/)——AI 算力资本开支动向，间接影响航天 AI 生态。
- **SK Hynix 提前量产 HBM4E（8 层）**（2026-12-29，评分 2.2）[链接](https://thenextweb.com/news/sk-hynix-hbm4e-mass-production-8-layer)——星载高性能计算存储供应链动向。

---

## 今日精讲：NASA T2S —— 文本到航天器的开放标准

**是什么**：NASA T2S（Text-to-Spaceship）是一套开放标准与数据集，目标是让 AI 模型能够根据结构化文本规范生成可工程验证的航天器结构设计。v0.54–v0.56 三连发覆盖了从问题定义（结构 schema）、分析约定（RBE3 载荷连接）到装配约束（安装面、障碍物）的完整链条。

**技术亮点**：
- **schema 化问题定义**：用 JSON schema 描述支架结构设计问题（紧固件、载荷、边界条件），使 AI 生成结果可被自动化评测。
- **工程真实性递进**：v0.55 引入 RBE3 非刚性载荷分配连接，避免刚性连接造成的应力失真；v0.56 引入安装面与障碍物，逼近真实装配约束。
- **纯 STEP 提交**：降低参与门槛，聚焦几何与结构本身。
- **挑战赛机制**：Text-to-Structure Design Challenge 形成社区基准。

**解决什么问题**：航天器结构设计高度依赖专家经验与迭代仿真，AI 辅助设计缺乏统一的可评测基准。T2S 通过标准化"问题—约束—验证"闭环，为 AI 生成设计的工程可信度建立基线。

**未来潜力**：若 schema 扩展至热控、机构、总装等领域，可能演化为"AI 可读的航天器设计语言"，显著压缩方案设计周期，支撑敏捷研制与数字孪生闭环。

**潜在风险**：AI 生成结构的安全认证路径尚不清晰；schema 覆盖面有限（当前聚焦支架类零件）；过度依赖自动化可能弱化工程判断。

**与同类对比**：相比通用 CAD 生成式设计工具（聚焦几何优化），T2S 的差异在于**开放标准+可验证评测+NASA 工程约束背书**，更接近"航天器设计的 ImageNet"，而非单一设计软件功能。

---

*本期数据中大量条目（AI 社区讨论、编程工具、社会新闻等）与航天无直接关联，未予收录。部分条目 entity 标签与内容不符，已按实际内容归类。*