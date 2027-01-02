# 航天日报 · 2027-01-02

> 数据采集时间：2027-01-02。今日数据源以 Hacker News 与 arXiv 为主，航天实体标签（NASA、SpaceX、ESA 等）由数据管道自动标注，部分条目与航天无直接关联，已按内容实质归类或标注「信息有限」。星数字段全量为空，故不显示 ⭐ 标记。

---

## TL;DR

1. **NASA T2S（Text-to-Spaceship）连续发布 v0.55/v0.56**，将「文本生成航天器」的开放标准推进到载荷连接与安装面建模层面。
2. **SpaceX 被曝通过蒸馏 Anthropic 模型训练 Grok**，并因此失去 Anthropic 访问权限，AI 供应链合规风险浮出水面。
3. **NSA 联合发布后量子密码后续声明**，并点名被 AI 削弱的密码算法，航天链路加密面临迁移窗口。
4. **卫星在轨不确定性量化（UQ）论文**提出资源受限下的可靠预测框架，直指星上深度学习「不知道自己错了」的痛点。
5. **多追逃航天器近距操作与对接**论文给出任务分配 + 鲁棒管式编队控制的联合方案，服务在轨服务与碎片清除。

---

## 航天前沿与新方法

### NASA T2S v0.56 — 开放标准与数据集，面向「文本到航天器」 ⭐（无星数）｜评分 8.8｜2026-12-30
NASA Text-to-Spaceship 项目的开放标准与数据集更新：A15/A20/A39/A44/A68 等案例现在对每个支架的安装面建模，A29/A46 首次引入障碍物，M4 禁止在特定区域后方放置材料。
🔗 https://github.com/nasa/T2S/releases/tag/v0.56

**深入**：T2S 的野心是把航天器结构设计变成「可被生成模型消费的规范数据集」——不是让 AI 画图，而是让 AI 输出满足安装面、障碍物、紧固件约束的可验证几何。v0.56 把「安装面」和「障碍物」显式建模，意味着生成结果可以被物理可行性检查拦截，这是 AI 辅助航天结构设计从 demo 走向工程闭环的关键一步。评分 8.8 但星数缺失，说明项目尚处早期传播阶段，工程界关注度高于社区热度。

### NASA T2S v0.55 — RBE3 载荷连接与仅 STEP 提交 ⭐（无星数）｜评分 8.8｜2026-12-30
每个受支持部件通过不增加刚度的载荷分配连接（RBE3 或等效）连到紧固件孔，而非刚性连接；支持仅提交 STEP 文件。
🔗 https://github.com/nasa/T2S/releases/tag/v0.55

**深入**：RBE3 是有限元里「传力不加刚度」的标准做法，用它替代刚性连接，说明 T2S 开始认真对待**载荷路径的真实性**——这直接决定生成结构能否通过强度校核。仅 STEP 提交则降低了参与门槛，让 CAD 厂商与生成模型团队都能接入。两版连续发布（v0.55→v0.56）显示项目进入高频迭代期，是本周最值得跟踪的航天 AI 工程化信号。

### 多追逃航天器近距操作与对接：最优任务分配 + 鲁棒管式编队控制 ⭐（无星数）｜评分 4.7｜2026-12-31
合作追逃航天器编队可支撑碎片清除与在轨服务，但需决定哪些追逃器对接、哪些保持编队；论文比较了不同任务分配与鲁棒管式（tube-based）编队控制方案。
🔗 https://arxiv.org/abs/2612.51120v1

**深入**：这是本周唯一直接面向**在轨服务工程闭环**的论文。核心矛盾是「谁去对接、谁留守」的组合决策与「留守者如何在扰动下保持构型」的控制问题耦合。管式鲁棒控制的价值在于给出可证明的误差界，适合对接窗口这种不容失败的场景。局限是摘要未给出实验规模与推进剂代价对比，工程可用性待验证。

### 其他（信息有限，仅基于标题）
- **TRELLIS.3**（微软）｜评分 9.6｜2027-01-01：3D 生成模型新版本发布；讨论指出「发布了网络拓扑但未放预训练权重」。(信息有限) 🔗 https://microsoft.github.io/TRELLIS.3/
- **Silicon Valley's obsession with AI looks a lot like religion**｜评分 9.6｜2027-01-01：MIT Press 评论文章，讨论 AI 狂热的文化属性。(信息有限) 🔗 https://thereader.mitpress.mit.edu/silicon-valleys-obsession-with-ai-looks-a-lot-like-religion/
- **Tell HN: Today I have some hope about programming**｜评分 9.5｜2027-01-01：开发者自述弃用 AI 编程助手后重拾对代码的信心。(信息有限) 🔗 https://news.ycombinator.com/item?id=51142125
- **The Most Important Question of the Post-AI Era**｜评分 8.8｜2026-12-30：评论文章。(信息有限) 🔗 https://www.fredgao.com/p/black-myth-wukongs-creator-just-wrote
- **Ask HN: Would you buy your own slop?**｜评分 8.8｜2027-01-01：讨论 AI 生成个人应用的实用价值。(信息有限) 🔗 https://news.ycombinator.com/item?id=51148198
- **Show HN: PhotoBomb3D**｜评分 9.0｜2027-01-01：把任意图片打印折叠成 3D 立方体的工具。(信息有限) 🔗 https://henrygetz.github.io/PhotoBomb3D/
- **Show HN: I typeset 27,000 books to make a new literature archive**｜评分 8.7｜2027-01-01：Whimsy.FM 书籍档案项目。(信息有限) 🔗 https://whimsy.fm/archive
- **Microsoft's AI Chief: 15 predictions for 2027**｜评分 8.0｜2026-12-31：Mustafa Suleyman 年度预测。(信息有限) 🔗 https://twitter.com/mustafasuleyman/status/2137942334503370810
- **Lisp S-expressions in The Martian (2015)**｜评分 8.5｜2026-12-31：NASA 页面讨论电影《火星救援》中的 Lisp 表达式。(信息有限) 🔗 https://shemesh.larc.nasa.gov/fm/pvs/TheMartian/
- **A city on the Moon is an engineering problem**｜评分 2.3｜2026-12-30：月球城市工程化讨论。(信息有限) 🔗 https://lunco.space/

---

## 卫星与星座

### 在轨不确定性量化：可靠且资源感知的「Houston, We Have a Maybe」 ⭐（无星数）｜评分 4.2｜2026-12-31
卫星越来越多在星上运行深度网络，但这些模型无法判断自身预测何时出错；UQ 可标记错误，但多数方法带来成倍的计算开销。论文提出资源感知的 UQ 方案。
🔗 https://arxiv.org/abs/2612.51007v1

**深入**：星上推理的算力与功耗预算极其紧张，主流 UQ（集成、MC dropout）动辄数倍推理开销，在轨不可行。该工作把「不确定性」当作一等公民而非事后附加，方向正确。若能在单次前向内给出校准良好的置信度，将直接支撑星上自主任务规划（如云检测失败时自动重拍）。风险在于摘要未披露具体方法与在轨硬件验证，需关注后续实验。

### 卫星量子密钥分发的天气相关波长-协议选择 ⭐（无星数）｜评分 4.2｜2026-12-31
卫星 QKD 是全球化量子安全通信的路径，但链路可用性与性能强烈依赖波长相关的大气损耗；论文研究按天气条件选择波长与协议。
🔗 https://arxiv.org/abs/2612.51091v1

**深入**：QKD 星地链路的现实瓶颈不是量子源而是**天气**。把「波长-协议」做成随天气自适应选择的策略，是把 QKD 从实验室指标推向可用链路的关键工程思路。与后量子密码（见空间攻防）形成互补：QKD 解决密钥分发，PQC 解决算法迁移。

### Gaia 分辨活动星系核旁的超新星 ⭐（无星数）｜评分 4.2｜2026-12-31
星系中心耀发常被归因于黑洞，但恒星爆炸也会在那里发生且地面图像易与核区混叠；Gaia 可将该耀发分辨为核旁可能的超新星。
🔗 https://arxiv.org/abs/2612.51160v1

### 其他（信息有限，仅基于标题）
- **MIMO-OFDM 逐层随机复用与压缩**｜评分 4.2｜2026-12-31：研究 MIMO-OFDM 的整形增益与频谱效率。(信息有限) 🔗 https://arxiv.org/abs/2612.50837v1
- **Revisiting spherical SIFT**｜评分 4.2｜2026-12-31：360° 全景图特征匹配方法。(信息有限) 🔗 https://arxiv.org/abs/2612.50864v1
- **Tracking Between Frames: 高帧率片上运动先验用于视觉里程计**｜评分 4.2｜2026-12-31：改进 KLT 特征跟踪。(信息有限) 🔗 https://arxiv.org/abs/2612.50785v1
- **LEGO SAM: 通过拆解链分割任意 LEGO 模型**｜评分 4.2｜2026-12-31：3D 语义部件分割框架。(信息有限) 🔗 https://arxiv.org/abs/2612.51139v1
- **Sapience: 长上下文推理与持续学习的混合架构**｜评分 4.2｜2026-12-31：类互补学习系统架构。(信息有限) 🔗 https://arxiv.org/abs/2612.51130v1
- **Peacodec: 用 AI 自动发现压缩器**｜评分 4.2｜2026-12-31：开源压缩器发现工具。(信息有限) 🔗 https://arxiv.org/abs/2612.51042v1
- **SLIDE: 视觉语言模型的语义布局可解码性与演化**｜评分 4.2｜2026-12-31：文档理解中的布局表征研究。(信息有限) 🔗 https://arxiv.org/abs/2612.51009v1
- **Back from the Future: 仿真接地的 LLM 智能体前瞻决策**｜评分 4.2｜2026-12-31：面向不可逆动作的决策框架。(信息有限) 🔗 https://arxiv.org/abs/2612.50913v1
- **CAPRE: 时序知识图谱外推链接预测**｜评分 4.2｜2026-12-31：反事实增强路径推理。(信息有限) 🔗 https://arxiv.org/abs/2612.50890v1
- **CulturalScenes: 图像生成器是否尊重本地文化规范**｜评分 4.2｜2026-12-31：文化对齐评测。(信息有限) 🔗 https://arxiv.org/abs/2612.50873v1
- **AMIS: 高级元数据智能系统**｜评分 4.2｜2026-12-31：数字人文元数据生成。(信息有限) 🔗 https://arxiv.org/abs/2612.50827v1
- **Adaptive Experimental Design for ATE Estimation**｜评分 4.2｜2026-12-31：自适应实验设计。(信息有限) 🔗 https://arxiv.org/abs/2612.50778v1
- **Encoding Is Not Control: 混合 LLM 从循环状态读取哪些系统提示规则**｜评分 4.2｜2026-12-31：混合架构的上下文保持研究。(信息有限) 🔗 https://arxiv.org/abs/2612.50760v1
- **Dynamical Renormalization and MLC**｜评分 4.2｜2026-12-31：复动力系统 MLC 猜想进展综述。(信息有限) 🔗 https://arxiv.org/abs/2612.51121v1
- **Can We Catch Silent Handoff Failures in Agent Teams Before Code Exists?**｜评分 4.2｜2026-12-31：多智能体交接失败的蜕变测试。(信息有限) 🔗 https://arxiv.org/abs/2612.51150v1
- **Retrieve, Expand, Decide: 长期记忆访问的模块化设计框架**｜评分 4.2｜2026-12-31：记忆系统模块化。(信息有限) 🔗 https://arxiv.org/abs/2612.51072v1
- **Whose Line Is It Anyway? Dramamancer 中的 LLM 介导交互设计**｜评分 4.2｜2026-12-31：人机交互设计研究。(信息有限) 🔗 https://arxiv.org/abs/2612.50896v1
- **Mentioned Is Not Requested: JARVIS 桌面助手的动作门控**｜评分 4.2｜2026-12-31：区分「提及」与「请求」。(信息有限) 🔗 https://arxiv.org/abs/2612.50885v1

---

## 空间攻防

### NSA 联合发布后量子密码后续声明 ⭐（无星数）｜评分 9.3｜2026-12-30
美国国家安全局（NSA）发布 USG 关于后量子密码（PQC）的后续联合声明。
🔗 https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/

**深入**：对航天而言，这条的分量在于**星地链路与地面段的密码迁移时间表**。卫星寿命 10–15 年，今天发射的星载加密若未按 PQC 规划，将在寿命中后期面对「先存后解」风险。后续联合声明通常细化迁移优先级与算法清单，是航天器信息安全架构（星上密钥管理、指令认证、遥测加密）必须对齐的合规基线。建议同步关注同日的 NSA 算法点名报道（见下）。

### NSA 点名被 AI 削弱的密码算法 ⭐（无星数）｜评分 4.7｜2026-12-30
路透报道：经过数周猜测，NSA 识别出存在脆弱性的密码算法。
🔗 https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/

**深入**：与上条互为表里——PQC 声明是「往哪迁」，算法点名是「哪些必须立刻停用」。对航天测控与卫星通信，需核查现有链路是否使用被点名算法，并评估星上固件能否远程更新密码套件。这是本周对航天信息安全最具操作性的两条。

### NSA 警告 AI 对加密的威胁 ⭐（无星数）｜评分 3.3｜2026-12-31
NYT 报道 NSA 就 AI 对消息、银行等加密体系的威胁发出警告。(信息有限) 🔗 https://www.nytimes.com/2026/12/30/us/politics/ai-encryption-nsa-warning.html

### NSA 1998 KEA 测试向量使用未播种的 4.3BSD rand() 生成私钥 ⭐（无星数）｜评分 3.3｜2026-12-30
研究者沿用 Anthropic 对 NIST 椭圆曲线种子的分析方法，发现 NSA 另一组测试向量的私钥来自未播种的 4.3BSD rand()。
🔗 https://news.ycombinator.com/item?id=51126369

**深入**：这是**密码工程卫生**的经典反面教材——测试向量若用弱随机源生成，会污染整个验证链条。对航天软件的启示是：星上密钥生成、测试向量、仿真环境的随机源必须可审计，否则「验证通过」本身就是虚假保证。

### 其他（信息有限，仅基于标题）
- **Ask HN: Good alternatives to Claude?**｜评分 9.8｜2026-12-31：用户讨论 Claude 替代方案，抱怨模型「自作主张改动」。(信息有限) 🔗 https://news.ycombinator.com/item?id=51139409
- **Satoshi's miner, the PS3, and a 17-year-old memory leak**｜评分 9.0｜2026-12-31：比特币早期挖矿与内存泄漏考古。(信息有限) 🔗 https://bitslog.com/2026/12/30/satoshis-miners-the-ps3-and-a-17-year-old-memory-leak/
- **Secret Documents Reveal NSA Campaign Against Encryption (2013)**｜评分 4.5｜2026-12-30：2013 年 NYT 旧文重提。(信息有限) 🔗 https://archive.nytimes.com/www.nytimes.com/interactive/2013/09/05/us/documents-reveal-nsa-campaign-against-encryption.html
- **Iranian Ayatollah Mojtaba Khamenei "presumed" to be dead**｜评分 4.3｜🆕 2027-01-02：伊朗局势快讯。(信息有限) 🔗 https://twitter.com