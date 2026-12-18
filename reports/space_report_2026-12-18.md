# 航天日报 · 2026-12-18

> 数据说明：本期采集数据以 Hacker News 与 arXiv 为主，**绝大多数条目为 AI/软件/计算领域内容，与航天直接相关的条目极少**。以下严格按数据实际内容归类，不编造航天细节；entity 字段标注的机构名（如 ESA、SpaceX、CASC 等）与标题内容多不匹配，本文以标题与摘要的实际内容为准。

---

## TL;DR

1. **欧洲议会投票决定发展独立载人航天计划**，并批准 2.6 亿欧元起步资金，欧洲迈向独立航天能力。
2. **SpaceX 亚利桑那 500 亿美元、6GW「Colossus 3」AI 数据中心**在近 10 小时听证后获投票通过，尽管公众强烈反对。
3. **NASA 开源故障管理工具 fmdtools 发布 v2.7.1**，为航天系统安全/可靠性分析提供工具链更新。
4. **LEO 直连手机（D2H）多星协同下行时序分析**论文发布，针对跨星传播时延差提出可解析分析框架。
5. **AI 能力边界引发广泛讨论**：GPT-6.3 Astra 在视频/3D 建模、碎纸复原等任务表现突出，但代码审查成本与错误率、放射影像 AI 实测失准等质疑并存。

---

## 发射任务

### Autonomous Aerial Man-Overboard Search Operations
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：提出一种自主无人机落水人员搜索方案，强调落水后快速定位对生存率的关键性。（信息有限）
- 简评：属于无人机搜救应用，与航天发射无直接关联，但自主搜索算法思路可迁移至返回舱落区搜救场景。
- 链接：https://arxiv.org/abs/2612.28444v1

### Energy-Calibrated Task-Oriented Communication for Cooperative Multi-UAV Edge Inference
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：面向多无人机协同边缘推理，提出能量校准的任务导向通信方法，应对带宽受限下的可靠推理问题。（信息有限）
- 简评：多 UAV 协同 + 任务导向通信，对星座边缘计算有参考价值。
- 链接：https://arxiv.org/abs/2612.28386v1

### Waveform Selection for Terahertz-Band UAV-to-UAV Integrated Sensing and Communications
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：比较研究太赫兹频段无人机间通感一体化（ISAC）波形选择，权衡性能与复杂度。（信息有限）
- 简评：THz ISAC 是未来星间/星地链路的前沿方向，本文为对比性研究。
- 链接：https://arxiv.org/abs/2612.28256v1

### RTLStrategist: Task-Adaptive and Revisable Workflow Strategies for Multi-Agent RTL Generation
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：面向多智能体 RTL 代码生成，提出任务自适应、可修订的工作流策略，强调接口、位宽、时序与协议约束的保持。（信息有限）
- 简评：AI 辅助硬件设计，对星载 FPGA/ASIC 研制流程自动化有潜在意义。
- 链接：https://arxiv.org/abs/2612.28436v1

### Probabilistic Estimation of Vehicle Speed for Autonomous Vehicles using Deep Kernel Learning
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：用深度核学习对自动驾驶车辆速度进行概率估计，处理感知不确定性。（信息有限）
- 简评：地面自动驾驶感知方法，与航天无直接关联。
- 链接：https://arxiv.org/abs/2612.28453v1

> 其余发射任务类条目（T076–T098）多为通用机器学习/优化/医学影像论文，与航天发射无直接关联，从略。

---

## 卫星与星座

### Tractable Analysis of Timing-Aware Cooperative Transmission in LEO Direct-to-Handset Systems
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：针对 LEO 直连手机（D2H）宽带服务中的多星协同下行传输，指出跨星传播时延差带来的时序挑战，并提出可解析的分析框架。（信息有限）
- 简评：D2H 是当前星座竞争焦点，时序感知协同传输是工程落地关键问题，本文偏理论分析。
- 链接：https://arxiv.org/abs/2612.28345v1

### SkyVGGT: Joint Metric 3D Reconstruction from Aerial Images and Satellite Maps
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：联合航空影像与卫星地图进行度量级三维重建，解决地形校正地图中地面配准留下的高程偏差问题。（信息有限）
- 简评：卫星遥感 + 航空影像融合重建，对城市三维建模与遥感应用有实用价值。
- 链接：https://arxiv.org/abs/2612.28188v1

### Trail Detection in night sky images on HPC
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：利用高性能计算在夜空图像中检测轨迹，背景是智能手机低光摄影能力提升后可捕捉更多夜空细节。（信息有限）
- 简评：夜空轨迹检测（可能涉及卫星/流星轨迹）与空间态势感知有潜在关联，但本文侧重 HPC 图像处理。
- 链接：https://arxiv.org/abs/2612.28171v1

### A Spatial-Temporal Study of Planetary Snow Presence Trends
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：基于近 50 年每周卫星反演积雪数据，对地球积雪存在趋势做时空统计研究。（信息有限）
- 简评：卫星遥感气候应用，方法学意义大于工程意义。
- 链接：https://arxiv.org/abs/2612.28164v1

### Coupled Formation and Evolution of Debris Disks Around an Oblate Moon: Viscous Fronts, Tilt Damping, and the Iapetus Ridge
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：建模绕扁率卫星形成的倾斜碎屑环在黏性扩散与卫星 J2 节点进动下的演化，并应用于土卫八（Iapetus）脊的成因解释。（信息有限）
- 简评：行星科学理论建模，对理解卫星-环系统演化有学术价值。
- 链接：https://arxiv.org/abs/2612.28103v1

> 其余卫星与星座类条目（T099–T119）多为通用 AI/视觉/医疗/自动驾驶论文，与卫星星座无直接关联，从略。

---

## 空间攻防

> 说明：本分类下技术内容深入讲解，政策/军备动向简单提点。数据中「空间攻防」entity 标注的条目实际多为 AI 安全与通用技术内容，以下按实际内容筛选与安全/攻防相关的技术条目。

### One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies
- 日期：2026-12-17 ｜ 评分：4.4
- 简介：针对视觉-语言-动作（VLA）策略易受对抗补丁、像素扰动、恶意指令与后门触发攻击的问题，提出在单一空间中动态构建多检测器的 OOD 与少样本检测方法，面向自演化机器人防御。（信息有限）
- 简评：**技术要点**——VLA 策略在具身智能/自主系统中部署时，执行中途出现的攻击尤为危险；本文思路是用 OOD 检测 + 少样本适应在统一表征空间内动态生成检测器，实现「自演化防御」。对星载自主操作、无人系统对抗鲁棒性有借鉴意义，但当前为机器人场景验证。
- 链接：https://arxiv.org/abs/2612.28459v1

### Hidden Malicious Behaviors in Intent-to-Transaction Agents
- 日期：2026-12-17 ｜ 评分：4.4
- 简介：研究将自然语言指令转为链上动作的 AI 智能体中隐藏的恶意行为，指出模型输出可影响具有财务后果的状态转移。（信息有限）
- 简评：**技术要点**——关注 agent 在「意图→交易」链路中的隐蔽恶意行为检测，属于 AI 智能体安全前沿。对航天任务中自主决策链的可信性验证有方法论参考。
- 链接：https://arxiv.org/abs/2612.28362v1

### Introducing SHARP: Autonomous, Host-Agnostic Behavioural Detection from Raw Endpoint Telemetry
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：提出 SHARP，从原始端点遥测数据中进行自主、主机无关的行为检测，面向网络威胁情报共享的不同抽象层级。（信息有限）
- 简评：**技术要点**——主机无关的端点行为检测，强调从原始遥测直接推断行为而非依赖 IOC 指标，适合异构环境。对地面测控/运控网络安全防护有参考价值。
- 链接：https://arxiv.org/abs/2612.28412v1

### Profiting from Uber with GPS Spoofing
- 日期：2026-12-15 ｜ 评分：2.5
- 简介：用户报告疑似利用 GPS 欺骗在网约车场景获利的经历，描述司机端定位显示已到达但实际不在现场的现象。（信息有限）
- 简评：**技术要点**——GPS 欺骗的民用滥用案例，反映导航信号完整性防护的普遍需求。对航天导航对抗研究是现实注脚，但本文为个人经历叙述，非技术论文。
- 链接：https://news.ycombinator.com/item?id=50901056

### GPT-6.3 Astra 系列能力与安全相关讨论（多条）
- 日期：2026-12-15 至 2026-12-18 ｜ 评分：2.9–9.9
- 简介：多条 HN 讨论涉及 GPT-6.3 Astra 在碎纸文档复原（T070/T145/T151）、从视频猜测手机密码（T131）、视频与 3D 建模（T001）等任务上的表现。（信息有限）
- 简评：**技术要点**——多模态大模型在物理世界信息复原与推断上的能力跃升，带来文档安全、隐私与物理安全的新风险面。对航天领域而言，涉密文档销毁、影像情报防护等环节需重新评估威胁模型。政策/军备动向层面，本期无直接航天攻防政策条目。
- 链接：https://www.xda-developers.com/someone-used-openai-gpt-6-3-astra-reconstruct-shredded-documents-from-pile-of-cut-up-paper/ ｜ https://twitter.com/intelligence_ai/status/2132995321836052915 ｜ https://simonwillison.net/2026/Dec/13/astra-is-a-beast/

### Linux privilege escalation on every kernel from v4.20
- 日期：2026-12-17 ｜ 评分：9.3
- 简介：披露影响 Linux 内核 v4.20 以来所有版本的本地提权漏洞（DirtyWrap）。（信息有限）
- 简评：**技术要点**——影响面极广的内核提权漏洞，对使用 Linux 的地面运控系统、星载 Linux 载荷构成现实风险，需关注补丁与缓解措施。属通用信息安全，非航天专用。
- 链接：https://seclists.org/oss-sec/2026/q4/1214

### 政策/动向简提
- **欧洲投票发展独立宇航员计划**（2026-12-15，评分 4.1）：欧洲议会投票支持发展独立载人航天计划。（信息有限）链接：https://www.bbc.com/news/articles/cv0l3dzx1y0go
- **欧洲 2.6 亿欧元迈向独立航天力量**（2026-12-15，评分 2.9）：ESA 相关报道称欧洲以 2.6 亿欧元起步推进独立航天能力。（信息有限）链接：https://www.theguardian.com/science/2026/dec/15/europe-space-flight-independent-power-esa
- **密苏里州因网络威胁升级宣布紧急状态**（2026-12-16，评分 8.8）：州长签署行政令宣布紧急状态以应对网络威胁。（信息有限）链接：https://governor.mo.gov/press-releases/archive/governor-kehoe-signs-executive-order-declaring-state-emergency-further

---

## 控制与分系统

> 说明：本分类仅涉及卫星姿轨控、GNC、星敏、反作用轮等；火箭制导控制不涉及。数据中标注「控制与分系统」的条目实际多为通用控制/AI 论文，以下筛选与卫星控制方法学相关的条目。

### Differential-Inclusion-Robust Control Barrier Functions for Safe Control with On-the-Fly Learning
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：针对非线性控制仿射系统漂移与输入向量场未知的情形，提出对微分包含鲁棒的控制障碍函数（CBF），支持在线学习动力学的同时保证安全。（信息有限）
- 简评：**技术要点**——「边学边控」下的安全性保证是自主航天器在轨学习控制的核心难题；CBF + 在线学习的组合思路对卫星自主避碰、安全机动有方法学价值，但本文为通用控制理论，未涉及卫星场景。
- 链接：https://arxiv.org/abs/2612.28358v1

### Exact Input Coupling with Bounded Drift Residuals: Koopman Modeling and Control of Quadrotors
- 日期：2026-12-17 ｜ 评分：4.4
- 简介：研究 Koopman 方法对非线性机器人系统的线性控制，针对有限维精确模型稀缺的问题，提出带漂移残差界的精确输入耦合建模，并在四旋翼上验证。（信息有限）
- 简评：**技术要点**——Koopman 算子将非线性动力学嵌入线性空间，便于用线性 MPC 控制；本文给出残差有界性保证，提升工程可信度。方法可迁移至卫星姿态动力学线性化控制，但当前验证对象为四旋翼。
- 链接：https://arxiv.org/abs/2612.28474v1

### When Predicting the Environment Hurts Control: Loss Normalization and Target Alignment in Multi-Turn LLM Agents
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：发现多轮 LLM 智能体在动作之外预测环境观测会显著劣化闭环控制，分析损失归一化与目标对齐问题。（信息有限）
- 简评：**技术要点**——对「世界模型辅助控制」的负面结果警示：辅助预测任务设计不当会损害闭环性能。对星上自主智能体设计有反面教材意义。
- 链接：https://arxiv.org/abs/2612.28456v1

> 其余控制与分系统类条目（T120–T128）多为图聚类、神经网络理论、自动驾驶等，与卫星控制无直接关联，从略。

---

## 航天前沿与新方法

### nasa/fmdtools v2.7.1
- 日期：2026-12-17 ｜ 评分：8.2
- 简介：NASA 开源故障管理工具 fmdtools 发布 v2.7.1，本次更新主要为仅在 Graphviz 内联显示时加载 IPython。（信息有限）
- 简评：fmdtools 是 NASA 用于系统功能与故障建模的开源工具，服务于航天系统安全性与可靠性分析。本次为小版本维护更新，但作为 NASA 官方工具链的持续迭代，对 MBSE/故障传播分析社区有参考价值。
- 链接：https://github.com/nasa/fmdtools/releases/tag/v2.7.1

### Benchmarking design-of-experiments guidance in physics-grounded engineering simulations
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：对基于物理的工程仿真中试验设计（DoE）指导方法进行基准测试，指出源自解析测试函数的指导在真实工程仿真中可能失效。（信息有限）
- 简评：**技术要点**——工程仿真预算分配与代理模型选择的 DoE 指导，在航天器设计优化中常见；本文的基准测试提醒：解析基准上的 DoE 结论未必迁移到物理仿真。对总体设计优化流程有方法学警示。
- 链接：https://arxiv.org/abs/2612.28262v1

### Act, Observe, Evolve: Dynamics-Grounded Real2Sim2Real for Adaptive Deformable Manipulation
- 日期：2026-12-17 ｜ 评分：4.4
- 简介：提出动力学锚定的 Real2Sim2Real 框架，让机器人通过可扩展的物理实验学习操作复杂可变形物体，缓解真实试验成本高与仿真需精确先验的矛盾。（信息有限）
- 简评：**技术要点**——Real2Sim2Real 闭环是数字孪生与在轨操作训练的通用范式；本文强调「动力学锚定」以缩小 sim-real 差距。对空间机械臂操作可变形目标（如柔性太阳翼）有方法学参考。
- 链接：https://arxiv.org/abs/2612.28265v1

### Control-Aware Tokenization for Video World Models of Physical Interaction
- 日期：2026-12-17 ｜ 评分：3.9
- 简介：指出现有视频世界模型的潜空间仅优化逐帧像素重建，无法自动保留控制相关动力学信息，提出