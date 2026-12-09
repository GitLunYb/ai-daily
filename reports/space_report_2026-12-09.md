# 航天日报 · 2026-12-09

> 数据采集窗口：2026-12-06 至 2026-12-09。今日数据以 HN/arXiv 聚合为主，**多数条目与航天无直接技术关联**，本报告仅对可归入航天范畴的条目做结构化整理，其余按分类简述。请读者注意信源质量差异。

---

## TL;DR

1. **NASA 罗曼空间望远镜发布首批图像**，展示卡里娜星云复合体与银河系中心区域，标志该任务进入科学验证阶段。
2. **ESA Gaia 发布 20 亿恒星三维星图**，覆盖银河系及邻近天区，为天体测量学树立新基准。
3. **特斯拉与 SpaceX 合并谈判终止**，多家媒体确认双方未能就条款达成一致，史上最大规模企业合并告吹。
4. **SpaceX 百万卫星数据中心计划遭专家质疑**，安全与环境风险成为争议焦点；Starlink V4 被马斯克称为"将超越海底光缆"。
5. **AI 与航天交叉研究密集**：LEO 卫星星座 VLM 推理调度、在轨服务随机需求优化、GNSS 信号捕获等 arXiv 论文集中出现。

---

## 发射任务 Launch & Mission

> 本分类下 arXiv 条目多为 AI/ML 通用方法（视频生成、TSP 求解、语言模型训练等），与发射任务无实质关联，仅列与航天/在轨服务相关的条目。

### Event-Based Optimal Planning and Scheduling for Satellite Maintenance Under Stochastic Service Demand
**评分 4.9** ｜ 2026-12-08

针对在轨服务（OOS）中随机维护需求，提出基于事件建模与优化的多卫星维护调度框架。(信息有限，基于标题与摘要首句)

🔗 https://arxiv.org/abs/2612.13294v1

---

## 卫星与星座 Satellite & Constellation

### ORBIT: Online Robust Battery-Aware Scheduling for Collaborative VLM Inference over Solar-Powered LEO Satellite Networks
**评分 4.9** ｜ 2026-12-08

面向太阳能供电 LEO 卫星网络，提出在线鲁棒、电池感知的协作式视觉语言模型（VLM）推理调度方法，目标是在轨处理影像、避免下传原始数据。摘要指出未来 LEO 卫星将在轨处理图像以实现近实时分析，VLM 提供广泛视觉识别能力，但能耗与电池约束是关键瓶颈。

🔗 https://arxiv.org/abs/2612.13674v1

### Extended Coherent Integration for GNSS Signal Acquisition Under Unknown Sign Transitions via Recursive Gray-Code Multi-Hypothesis
**评分 4.9** ｜ 2026-12-08

针对 GNSS 信号捕获中长相干积分受次级码/数据符号跳变干扰的问题，提出递归格雷码多假设方法。属卫星导航信号处理范畴。

🔗 https://arxiv.org/abs/2612.13553v1

### Finding Changes on Earth: Open-Vocabulary Change Localization in Earth Observation
**评分 4.9** ｜ 2026-12-08

提出"开放词汇变化定位"任务：给定变化查询，在地球观测影像档案中定位变化发生的位置与时间。属遥感/对地观测应用。

🔗 https://arxiv.org/abs/2612.13564v1

### High-resolution terrain mapping from global elevation products using geospatial foundation model embeddings
**评分 4.9** ｜ 2026-12-08

利用地理空间基础模型嵌入，从 Copernicus DEM GLO-30 等全球高程产品中恢复高分辨率地形，缓解 DSM 类偏差。属遥感数据处理。

🔗 https://arxiv.org/abs/2612.13604v1

### Gaia unveils two-billion-star map of our galaxy and beyond
**评分 9.1** ｜ 2026-12-06 ｜ 来源：ESA

ESA Gaia 任务发布覆盖银河系及邻近天区的 20 亿恒星三维星图。HN 热度 359 分、130 评论，为本周航天领域最高热度科学条目。

🔗 https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond

---

## 空间攻防 Space Defense & Security

> 说明：本分类下多数 arXiv 条目为天体物理/数学/量子信息论文（如黑洞解、K-稳定性、双幺正电路等），与空间攻防无直接技术关联，仅列与安全/加密政策相关的条目。政策动向从简。

### NSA weighing restrictions on AI-powered cryptography work
**评分 9.2** ｜ 2026-12-06 ｜ 来源：Reuters

路透社报道美国国家安全局正评估对 AI 驱动的密码学研究施加限制。HN 热度 479 分、500 评论，为当日最高讨论量条目之一。属政策/军备动向，技术细节未公开。

🔗 https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/

### A.I. may threaten vital tool for digital security, NSA fears
**评分 8.7** ｜ 2026-12-08 ｜ 来源：NYT

纽约时报跟进报道 NSA 对 AI 威胁数字安全基础工具（加密）的担忧。与上条为同一议题的不同信源。

🔗 https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html

### Experts warn SpaceX's million-satellite plan threatens safety and environment
**评分 4.5** ｜ 2026-12-06 ｜ 来源：CBC

专家警告 SpaceX 百万卫星（数据中心）计划对轨道安全与环境构成威胁。属太空环境安全/政策议题。

🔗 https://www.cbc.ca/news/science/spacex-million-satellites-data-centres-9.7446629

---

## 控制与分系统 Control & GNC（只卫星）

> 本分类下 arXiv 条目均为通用控制理论/AI 论文（Koopman 控制教程、Transformer 动力学、CBF 分布式控制等），**无一条明确涉及卫星姿轨控、GNC、星敏或反作用轮**。按写作要求不将火箭制导控制纳入，故本分类今日无符合条件的卫星分系统条目。

（今日无符合条件的卫星控制与分系统条目）

---

## 航天前沿与新方法 Frontier & Methods

### Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds
**评分 5.4** ｜ 2026-12-08

提出以无线数字孪生为训练场，训练 AI 智能体将过往无线实验经验迁移至新实验，实现自我进化。属数字孪生 + AI 方法创新，可类比至航天数字孪生研制场景。(信息有限，基于标题与摘要首句)

🔗 https://arxiv.org/abs/2612.13520v1

### AI4Sci-Bench: End-To-End Science Tasks for AI Agents
**评分 5.4** ｜ 2026-12-08

联合 10 余所高校/国家实验室科学家构建 100 项端到端科学分析任务基准，用于评估 AI 智能体的科研能力。属 AI for Science 评测方法学。

🔗 https://arxiv.org/abs/2612.13502v1

### Shadows Bypassing the Perimeter: An Empirical Study of an Unauthorized LLM Agent Deployment and Privilege Abuse in AI4Science HPC
**评分 5.4** ｜ 2026-12-08

实证研究 AI4Science HPC 环境中未经授权的 LLM 智能体部署与权限滥用问题。对航天科研高性能计算环境的安全治理有参考价值。(信息有限)

🔗 https://arxiv.org/abs/2612.13458v1

### A machine-checked research foundation for cumulative fracture mechanics
**评分 5.4** ｜ 2026-12-08

用机器验证方式系统化整理断裂力学分析理论，解决百年来理论散落文献、难以复现的问题。对航天结构完整性分析的方法学基础设施有潜在价值。(信息有限)

🔗 https://arxiv.org/abs/2612.13267v1

### Pixel Clarity: Exploring, Coloring and Sharing Large Astronomical Images in the Cloud, Shown with Nancy Grace Roman Space Telescope Data
**评分 5.4** ｜ 2026-12-08

面向罗曼空间望远镜数据，提出云端大天文图像探索、着色与共享方法。属科学数据可视化方法。

🔗 https://arxiv.org/abs/2612.13605v1

### NASA publishes first images from Roman Space Telescope
**评分 8.4** ｜ 2026-12-07 ｜ 来源：NASA

NASA 发布罗曼空间望远镜首批图像。多信源交叉（Guardian、NASA 官网、science.nasa.gov）确认，图像涵盖卡里娜星云复合体与银河系中心区域。

🔗 https://science.nasa.gov/mission/roman-space-telescope/first-images/

### nasa/fprime-gds v4.4.2a2
**评分 3.7** ｜ 2026-12-08 ｜ 来源：GitHub

NASA F'（F Prime）飞行软件框架地面数据系统发布 v4.4.2a2，新增 CCSDS ASM 解帧器与 space-packet-space-data-link-asm 链路，并补充 GDS 安全范围文档。属开源航天软件工具链更新。

🔗 https://github.com/nasa/fprime-gds/releases/tag/v4.4.2a2

---

## 商业与融资

### Tesla and SpaceX end talks over merger
**评分 9.3** ｜ 2026-12-07 ｜ 来源：FT / AP / WSJ / Bloomberg / CNN / CNBC（多信源）

多家媒体确认特斯拉与 SpaceX 终止合并谈判，未能就条款达成一致。该交易若成将成史上最大规模企业合并。HN 单条最高 170 分。属商业动向，技术细节不涉及。

🔗 https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2

### Elon Musk says unannounced Starlink V4 satellites will 'beat' undersea cables
**评分 4.2** ｜ 2026-12-08 ｜ 来源：Tom's Hardware

马斯克称未公布的 Starlink V4 卫星性能将超越海底光缆，JPMorgan CEO 表示有意测试 SpaceX 网络。属商业/产品动向。(信息有限)

🔗 https://www.tomshardware.com/tech-industry/elon-musk-says-unannounced-starlink-v4-satellites-will-beat-undersea-cables

### Pollution Surged at SpaceX Data Center Used by Anthropic
**评分 2.7** ｜ 2026-12-08 ｜ 来源：NYT

纽约时报报道 SpaceX 一处被 Anthropic 使用的数据中心污染激增。属环境合规议题，与航天主业关联较弱。

🔗 https://www.nytimes.com/interactive/2026/12/08/climate/spacex-ai-data-center-memphis-pollution.html

### A plan to light up the night with space mirrors is facing fierce pushback
**评分 2.5** ｜ 2026-12-06 ｜ 来源：CNN

太空反射镜照明计划（Earendil-1）遭强烈反对。属商业航天新应用争议。(信息有限)

🔗 https://www.cnn.com/2026/12/04/science/space-mirror-reflect-orbital-earendil-1

---

## 今日精讲：ORBIT — 太阳能 LEO 星座上的电池感知 VLM 协作推理调度

**为什么选它**：在今日全部条目中，ORBIT 是唯一同时具备"航天系统 + AI 前沿 + 工程约束建模"三重属性的论文，评分虽为 4.9（arXiv 批量条目统一分），但其问题定义具体、约束真实（太阳能供电、电池状态、LEO 星座协作），最接近可落地的在轨智能处理方向。

**是什么**：论文提出 ORBIT 框架，面向未来 LEO 卫星星座在轨处理影像的需求，调度多个卫星协作运行视觉语言模型（VLM）推理任务。核心约束是卫星由太阳能供电、电池容量有限，需在线决策"哪颗星、何时、跑哪个推理任务"。

**技术亮点**：
- **电池感知**：将电池状态纳入调度决策，而非假设恒定供电；
- **在线鲁棒**：应对太阳能输入与任务到达的不确定性；
- **协作推理**：多星分担 VLM 推理负载，而非单星独立处理。

**解决什么问题**：未来 LEO 星座若要在轨处理影像（避免下传原始数据、实现近实时分析），VLM 是自然选择，但 VLM 算力/能耗需求与卫星电源约束尖锐矛盾。ORBIT 把这一矛盾形式化为调度问题。

**未来潜力**：若在轨 AI 推理成为星座标配能力，此类"能量-算力-任务"联合调度将成为星上软件栈的核心组件，并可延伸至星间协作学习、在轨模型更新等场景。

**潜在风险**：摘要未披露实验规模与真实星上硬件验证；VLM 在辐射环境下的可靠性、模型量化后的精度损失均未涉及；"在线鲁棒"的具体鲁棒性边界不明。

**与同类对比**：今日另有 Event-Based Optimal Planning（在轨服务维护调度）同属"航天 + 调度优化"，但后者面向维护任务而非 AI 推理负载；ORBIT 的独特性在于把 AI 模型推理本身作为被调度的负载，这在今日数据中无直接同类。

🔗 https://arxiv.org/abs/2612.13674v1

---

## 编者按

今日数据存在明显的**信源-实体错配**：大量 HN 条目的 entity 字段被标注为 CNSA/CASC/ESA/JAXA 等航天机构，但内容实为通用软件/AI/社会话题（如 "Ask HN: I'm burned out" 标为空间攻防、"Pelican Ride" 标为 CASC）。本报告已按**实际内容**而非 entity 字段归类，并对无航天实质的条目不予展开。建议数据管道核查 entity 标注逻辑。

另：今日无任何**发射任务**实质条目（无发射日程、无入轨结果），"发射任务"分类下仅列一条在轨服务调度论文，属分类边界内的最小收录。