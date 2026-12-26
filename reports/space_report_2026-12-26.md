# 航天日报 · 2026-12-26

> 数据说明：本批数据来自 Hacker News 与 arXiv 的公开聚合，`entity` 字段为自动标注，与内容实际主题存在大量错配（如将娱乐、医疗、AI 行业新闻标注为"空间攻防""ESA""SpaceX"）。本日报**仅收录与航天/空间技术确有实质关联的条目**，其余条目不予编造归类。所有条目均无 `stars` 字段，故不显示星数。

---

## TL;DR

1. **国际空间站热控故障**：NASA 因热控问题安排紧急出舱，宇航员于平安夜实施舱外维修。
2. **星链在乌限速争议升级**：SpaceX 承认限制乌克兰境内星链速度以遏制无人机作战用途，引发美国国会调查与政治交锋。
3. **百万颗卫星的夜空代价**：多方讨论 SpaceX 拟部署百万颗 AI 数据中心卫星对天文观测与夜空的系统性影响。
4. **空间 AI 鲁棒性**：Berkeley BAIR 发布《Hardening Neural Networks for Space》，聚焦星载神经网络的抗辐照与可靠性加固。
5. **脉冲星导航系统架构**：arXiv 论文系统论述射电脉冲星导航的系统架构与设计考量，作为 GNSS 拒止环境下的备份导航方案。

---

## 发射任务

### NASA schedules emergency spacewalks for space station due to thermal issue 🆕
- **日期**：2026-12-23（非今日）
- **评分**：4.6
- **简介**：NASA 因空间站热控系统异常，紧急安排舱外活动进行维修。
- **简评**：热控是空间站长期运行的关键分系统，紧急出舱说明故障已影响在轨安全裕度。信息有限，具体故障部位与修复方案待官方通报。
- **链接**：https://arstechnica.com/space/2026/12/nasa-schedules-emergency-spacewalks-for-space-station-due-to-thermal-issue/

### Astronauts conduct Christmas Eve spacewalk to repair ISS
- **日期**：2026-12-25
- **评分**：9.0
- **简介**：宇航员在平安夜实施舱外活动，对国际空间站进行维修。
- **简评**：与上条为同一事件的不同报道，评分差异反映来源权重不同。节日期间执行应急出舱，体现空间站运维的高强度与不可延期性。
- **链接**：https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/

### NASA's Voyager 1 Returns Science Data to Earth Again
- **日期**：2026-12-23
- **评分**：4.6
- **简介**：旅行者 1 号恢复向地球回传科学数据。
- **简评**：深空探测器在极端老化条件下恢复科学数据链路，是深空测控与故障恢复能力的典型案例。信息有限，恢复机制细节未披露。
- **链接**：https://science.nasa.gov/blogs/voyager/2026/12/22/nasas-voyager-1-returns-science-data-to-earth-again/

### Curiosity Mars rover becomes longest-operating surface mission
- **日期**：2026-12-25
- **评分**：3.3
- **简介**：好奇号火星车成为运行时间最长的火星表面任务。
- **简评**：里程碑意义大于技术新意，反映火星表面长期生存与能源管理（RTG）的工程耐久性。
- **链接**：https://www.jpl.nasa.gov/news/nasas-curiosity-mars-rover-becomes-longest-operating-surface-mission/

---

## 卫星与星座

### Starshield and Starlink in Ukraine
- **日期**：2026-12-23
- **评分**：8.6
- **简介**：SpaceX 官方更新，说明 Starshield 与 Starlink 在乌克兰的使用情况。
- **简评**：官方口径的一手材料，涉及低轨星座在冲突环境下的服务边界与用途管控。信息有限，具体条款需查阅原文。
- **链接**：https://www.spacex.com/updates

### SpaceX Acknowledges Throttling Ukraine Drone Forces
- **日期**：2026-12-23
- **评分**：5.1
- **简介**：SpaceX 承认对乌克兰无人机部队的星链使用进行了限速。
- **简评**：商业星座运营商对终端用途实施技术性限制，涉及服务条款、出口管制与战场伦理的多重张力。
- **链接**：https://www.wsj.com/world/spacex-acknowledges-throttling-ukraine-drone-forces-1816b5be

### SpaceX says it slowed Starlink in Ukraine over unauthorized drone use
- **日期**：2026-12-23
- **评分**：4.9
- **简介**：SpaceX 表示限速原因是未经授权的无人机使用。
- **简评**：与上条同源，属同一事件的媒体转述。
- **链接**：https://www.theguardian.com/science/2026/dec/23/spacex-starlink-ukraine-drone-use

### Musk's SpaceX says it restricted Starlink in Ukraine over drone use
- **日期**：2026-12-24
- **评分**：3.6
- **简介**：BBC 报道 SpaceX 就乌克兰星链限速作出说明。
- **简评**：同一事件的多源报道，可交叉印证时间线与官方表述。
- **链接**：https://www.bbc.co.uk/news/articles/cxyvv777r1rdo

### The night sky will change dramatically if SpaceX launches 1M AI data centers
- **日期**：2026-12-24
- **评分**：3.9
- **简介**：NPR 报道，若 SpaceX 部署百万颗 AI 数据中心卫星，夜空将发生显著改变。
- **简评**：超大星座对天文观测、轨道碎片环境与频谱资源的系统性影响，是低轨巨型星座治理的核心议题。
- **链接**：https://www.npr.org/2026/12/24/nx-s1-6079809/astronomy-night-sky-ai-data-centers

### An astronomer explains how 1M satellites would impact the sky
- **日期**：2026-12-24
- **评分**：3.6
- **简介**：天文学家解释百万颗卫星对夜空的影响。
- **简评**：与上条互补，提供专业视角的量化讨论框架。
- **链接**：https://theconversation.com/elon-musk-has-approval-to-launch-1-million-satellites-an-astronomer-explains-how-this-would-impact-the-sky-297646

### Drifting apart: Suomi NPP and NOAA-20 nighttime lights across the satellite switch
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，研究 Suomi NPP 与 NOAA-20 在卫星切换前后夜间灯光数据的一致性漂移问题。
- **简评**：遥感数据连续性是长期气候与经济监测的基础，跨星标定偏差会系统性污染时间序列。属数据质量方法学，非星座总体设计。
- **链接**：https://arxiv.org/abs/2612.41248v1

### How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，量化卫星遥感贫困预测中时间变化差距有多少来自调查标签噪声。
- **简评**：揭示遥感社会经济应用的标签噪声上限，对评估方法设计有约束意义。
- **链接**：https://arxiv.org/abs/2612.40961v1

### Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，提出融合物理先验的紧凑状态空间网络，用于 SAR 影像溢油分割。
- **简评**：SAR 海洋监测的轻量化模型路线，适合星上或近实时处理场景。
- **链接**：https://arxiv.org/abs/2612.41051v1

### SGDG-MRE: Satellite-Guided Dual-Granularity Mixture of Radar Experts for Multi-Modal Precipitation Nowcasting
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，提出卫星引导的双粒度雷达专家混合模型用于多模态降水临近预报。
- **简评**：卫星与雷达多源融合的降水预报方法，面向极端事件与长时效预报。
- **链接**：https://arxiv.org/abs/2612.40933v1

---

## 空间攻防

> 本节仅收录技术内容；政策/军备动向以简要点提方式呈现。

### China's space weapon test is a Sputnik moment for missile defense
- **日期**：2026-12-24
- **评分**：2.4
- **简介**：The Space Review 评论文章，称中国一次空间武器试验对导弹防御构成"斯普特尼克时刻"式冲击。
- **简评**：属政策与战略评论，非技术披露；观点性强，需谨慎对待其事实基础。
- **链接**：https://www.thespacereview.com/article/5388/1

### S²-POEM: Spiking Sparse Networks with Polarity-Encoded Motion Learning for Event-Based Small Object Detection
- **日期**：2026-12-24
- **评分**：5.6
- **简介**：arXiv 论文，提出极性编码运动学习的脉冲稀疏网络，用于事件相机小目标检测，明确面向反无人机等高速运动、复杂背景场景。
- **简评**：事件相机 + 脉冲神经网络的组合在低延迟、低功耗小目标探测上具备潜力，对反无人机与空间态势感知有直接技术价值。属前沿方法，非现役装备。
- **链接**：https://arxiv.org/abs/2612.41171v1

### Strategic UAV Traffic Management For Inter-Operator Systems
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，研究多运营商竞争环境下低空无人机交通管理的策略性问题，兼顾商业隐私。
- **简评**：低空经济空域共享的机制设计，属空域治理而非空间攻防技术。
- **链接**：https://arxiv.org/abs/2612.41175v1

---

## 控制与分系统

> 仅收录卫星姿轨控、GNC、导航与星上自主相关条目。

### Radio Pulsar Navigation Systems: System Architecture and Design Considerations
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，论述射电脉冲星导航系统的系统架构与设计考量，针对 GNSS 在遮挡环境退化、易受干扰与欺骗的问题。
- **简评**：脉冲星导航作为 GNSS 拒止环境下的自主导航备份，长期受关注但工程化受限于探测器面积与信号积累时间。本文侧重系统级架构权衡，对深空与近地备份导航均有参考价值。
- **链接**：https://arxiv.org/abs/2612.40859v1

### Hardening Neural Networks for Space 🆕
- **日期**：2026-12-26
- **评分**：3.9
- **简介**：Berkeley BAIR 博客文章，讨论面向空间环境的神经网络加固。
- **简评**：星载 AI 面临单粒子翻转、辐射与资源受限约束，模型级加固是边缘智能上星的前置条件。信息有限，具体方法需查阅原文。
- **链接**：https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/

---

## 航天前沿与新方法

### Chopstick-RL: open RL environment for Starship booster recovery
- **日期**：2026-12-23
- **评分**：5.1
- **简介**：开源强化学习环境，面向星舰助推器"筷子"回收的仿真训练。
- **简评**：将火箭回收制导控制问题开放为 RL 基准环境，降低研究门槛，属敏捷研制与方法创新。注意：此为火箭制导控制，按分类规则不归入"控制与分系统"。
- **链接**：https://github.com/darshi1337/chopstick-rl

### A New A.I. Find in a 1968 Photo from Space: The Flash of a Nuclear Test
- **日期**：2026-12-24
- **评分**：3.3
- **简介**：纽约时报报道，AI 在 1968 年太空照片中识别出核试验闪光。
- **简评**：AI 用于历史遥感影像的档案挖掘，属新应用领域；同时涉及空间核爆探测这一敏感历史议题。
- **链接**：https://www.nytimes.com/2026/12/24/science/a-new-ai-find-in-a-1968-photo-from-space-the-flash-of-a-nuclear-test.html

### Perhaps Apollo 8 took the only photograph of nuclear explosion taken from space
- **日期**：2026-12-25
- **评分**：2.1
- **简介**：社交媒体讨论，称阿波罗 8 号可能拍下了唯一一张从太空拍摄的核爆照片。
- **简评**：与上条相关，属历史影像考证，证据链薄弱，仅作线索记录。
- **链接**：https://twitter.com/nitarshan/status/2135440252584055211

### CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，通过专业 CAD 工作流评估多模态智能体在生产力任务上的表现。
- **简评**：CAD 是航天结构设计的核心工具链，智能体在专业 CAD 流程中的可靠性评估，对航天设计自动化有间接参考价值。属通用方法，非航天专用。
- **链接**：https://arxiv.org/abs/2612.41332v1

### Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，提出智能体 GraphRAG 框架，将定性需求转化为一致的飞机概念设计变量。
- **简评**：需求—设计映射的智能体化，方法可迁移至航天器概念设计阶段，属 MBSE/敏捷研制的邻近方向。
- **链接**：https://arxiv.org/abs/2612.40937v1

### How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents
- **日期**：2026-12-24
- **评分**：5.6
- **简介**：arXiv 论文，探索用基于 KVM 的计算机使用智能体让现有实验室仪器实现"自动驾驶"。
- **简评**：面向自主实验室的仪器软件化控制，对航天元器件测试、环境试验的自动化闭环有方法借鉴意义。
- **链接**：https://arxiv.org/abs/2612.40874v1

### FPGA-Accelerated Channel Emulation for End-to-End Wireless Digital Twins: From Ray-Traced CIRs to Live 5G KPIs
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，构建硬件在环无线数字孪生，将射线追踪信道在实时 5G 链路上回放。
- **简评**：数字孪生 + 硬件在环的端到端验证范式，对星地链路与载荷验证有方法参考。
- **链接**：https://arxiv.org/abs/2612.41162v1

### PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies
- **日期**：2026-12-24
- **评分**：5.6
- **简介**：arXiv 论文，提出面向刚体的高效神经仿真器，避免对稠密表面点做自回归预测。
- **简评**：神经物理仿真在效率与精度上的改进，对在轨操作仿真、数字孪生有潜在价值。
- **链接**：https://arxiv.org/abs/2612.41311v1

### Applications of world models in autonomous driving
- **日期**：2026-12-24
- **评分**：5.6
- **简介**：arXiv 综述，梳理世界模型在自动驾驶中的数据生成、表征学习、仿真与规划应用。
- **简评**：世界模型综述，方法框架对航天自主系统仿真有跨域参考价值。
- **链接**：https://arxiv.org/abs/2612.40879v1

### ORIGIN-0: Embracing Action-Centric Physical AI Pretraining
- **日期**：2026-12-24
- **评分**：5.6
- **简介**：arXiv 论文，提出以动作为中心的物理 AI 预训练范式，整合 VLA、世界-动作模型等碎片化路线。
- **简评**：物理智能预训练的统合尝试，对空间机器人自主操作有长期参考意义。
- **链接**：https://arxiv.org/abs/2612.40796v1

### RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
- **日期**：2026-12-24
- **评分**：5.1
- **简介**：arXiv 论文，研究跨异构仿真器