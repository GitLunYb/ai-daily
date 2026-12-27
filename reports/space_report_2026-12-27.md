# 航天日报 · 2026-12-27

> 数据采集日期：2026-12-27。本期数据以 Hacker News 与 arXiv 为主，航天直接相关条目有限，部分条目为泛科技/学术内容，已按分类归入并标注「(信息有限)」。所有评分与星数均来自原始数据，未做推断。

---

## TL;DR

1. **SpaceX 被曝训练 3.6T 参数循环模型、动用 22 万块 GB300**，算力规模引发关注（T027）。
2. **NPR 报道 SpaceX 拟部署百万颗 AI 数据中心卫星**，天文学界警告夜空将被显著改变（T031、T161）。
3. **伯克利 BAIR 发布《为空间环境加固神经网络》**，面向在轨 AI 的鲁棒性方法（T030）。
4. **IEEE Spectrum 介绍太阳风暴预警系统**如何向地球发出警报（T032）。
5. **SpaceX 员工过劳致死诉讼**与参议员警告举报人报复，商业航天劳工议题持续发酵（T023、T145、T146）。

---

## 发射任务

### Astronauts conduct Christmas Eve spacewalk to repair ISS
🆕 2026-12-25 ｜ 评分 9.1 ｜ 来源：Washington Post（HN 转载）
宇航员在平安夜执行太空行走，对国际空间站进行维修。
**简评**：节日期间的出舱维修，体现 ISS 持续在轨运维的常态化压力；具体维修对象数据未给出（信息有限）。
🔗 https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/

### We Built the Saturn V
2026-12-24 ｜ 评分 9.1 ｜ 来源：Smithsonian Magazine（HN 140 pts）
史密森尼杂志回顾土星五号运载火箭的研制历程。
**简评**：历史工程叙事，对理解大型运载系统组织管理仍有参考价值（信息有限）。
🔗 https://www.smithsonianmag.com/air-space-magazine/we-built-saturn-v-180964759/

### Curiosity Mars rover becomes longest-operating surface mission
2026-12-25 ｜ 评分 3.3 ｜ 来源：JPL/NASA
好奇号火星车成为运行时间最长的火星表面任务。
**简评**：火星表面长期运维的里程碑，验证了核电源+冗余设计的寿命优势（信息有限）。
🔗 https://www.jpl.nasa.gov/news/nasas-curiosity-mars-rover-becomes-longest-operating-surface-mission/

---

## 卫星与星座

### The night sky will change dramatically if SpaceX launches 1M AI data centers
🆕 2026-12-26 ｜ 评分 8.3 ｜ 来源：NPR（HN 21 pts）
NPR 报道，若 SpaceX 部署百万颗 AI 数据中心卫星，夜空将发生显著变化。
**简评**：把「算力上天」与天文观测冲突摆上台面，是本期最具政策张力的星座议题。
🔗 https://www.npr.org/2026/12/24/nx-s1-6079809/astronomy-night-sky-ai-data-centers

### An astronomer explains how 1M satellites would impact the sky
2026-12-24 ｜ 评分 3.5 ｜ 来源：The Conversation
天文学家解释百万颗卫星对夜空观测的具体影响。
**简评**：与上条互为补充，从观测科学角度量化影响（信息有限）。
🔗 https://theconversation.com/elon-musk-has-approval-to-launch-1-million-satellites-an-astronomer-explains-how-this-would-impact-the-sky-297646

### Radio Pulsar Navigation Systems: System Architecture and Design Considerations
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Rajan 等 4 人）
提出射电脉冲星导航系统的体系架构与设计考量，针对 GNSS 在遮挡环境退化、易受干扰的问题。
**简评**：深空/近地自主导航的替代路径，架构层面讨论较完整；属预印本，工程验证待观察。
🔗 https://arxiv.org/abs/2612.40859v1

### Drifting apart: Suomi NPP and NOAA-20 nighttime lights across the satellite switch
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Iskakov）
分析 Suomi NPP 与 NOAA-20 夜间灯光产品在卫星切换前后的系统性偏差。
**简评**：遥感数据连续性问题，对夜间灯光经济指标的可比性有直接影响。
🔗 https://arxiv.org/abs/2612.41248v1

### Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Vrenev 等 3 人）
面向 SAR 影像溢油分割的紧凑状态空间网络，引入物理先验应对长尾分布与类油膜混淆。
**简评**：SAR 海洋监测的轻量化方案，适合星上处理场景。
🔗 https://arxiv.org/abs/2612.41051v1

### SGDG-MRE: Satellite-Guided Dual-Granularity Mixture of Radar Experts for Multi-Modal Precipitation Nowcasting
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Zhou 等 6 人）
融合雷达与卫星观测的多模态降水临近预报，采用双粒度雷达专家混合。
**简评**：卫星-雷达协同的气象短临预报方法，长时效与极端事件仍是难点。
🔗 https://arxiv.org/abs/2612.40933v1

### How Much of the Satellite-Poverty Temporal Gap Is Survey Noise?
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Biswas 等 4 人）
量化卫星影像预测贫困变化时调查噪声所占比重，提出标签噪声上限。
**简评**：方法学反思，提醒遥感社会经济应用的评估陷阱。
🔗 https://arxiv.org/abs/2612.40961v1

---

## 空间攻防

### Hardening Neural Networks for Space
🆕 2026-12-26 ｜ 评分 8.4 ｜ 来源：BAIR Berkeley（HN 43 pts）
伯克利 BAIR 博客介绍面向空间环境的神经网络加固方法。
**简评**：在轨 AI 的抗辐射/抗扰动鲁棒性问题，是「AI 上星」落地的关键工程门槛；具体方法细节数据未展开（信息有限）。
🔗 https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/

### $S^2$-POEM: Spiking Sparse Networks with Polarity-Encoded Motion Learning for Event-Based Small Object Detection
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Xie 等 6 人）
面向事件相机小目标检测的脉冲稀疏网络，采用极性编码运动学习，明确指向反无人机等高速运动场景。
**简评**：事件视觉+脉冲网络的技术路线，对高速小目标（含 UAV）探测有直接技术价值；属预印本。
🔗 https://arxiv.org/abs/2612.41171v1

### China's space weapon test is a Sputnik moment for missile defense
2026-12-24 ｜ 评分 2.7 ｜ 来源：The Space Review（HN 9 pts）
评论文章称中国一次空间武器试验对导弹防御构成「斯普特尼克时刻」。
**简评**：政策/军备动向评论，技术细节与事实核验有限，仅作动向提点。
🔗 https://www.thespacereview.com/article/5388/1

### SpaceX says it restricted satellite speeds in Ukraine over drone warfare
2026-12-24 ｜ 评分 3.9 ｜ 来源：BBC（HN 16 pts）
SpaceX 表示因无人机作战用途而限制了在乌克兰的卫星速率。
**简评**：商业星座在冲突中的使用边界与管控权问题，属政策动向。
🔗 https://www.bbc.com/news/articles/cxyvv777r1rdo

### Musk Blasts House Democrat as Traitor to the United States over Starlink Probe
2026-12-25 ｜ 评分 8.2 ｜ 来源：The Hill（HN 18 pts）
马斯克就 Starlink 调查抨击众议院民主党议员。
**简评**：政策/政治动向，技术内容有限。
🔗 https://thehill.com/policy/defense/6301959-elon-musk-jimmy-panetta-traitor-starlink/

### A New A.I. Find in a 1968 Photo from Space: The Flash of a Nuclear Test
2026-12-24 ｜ 评分 3.3 ｜ 来源：NYT（HN 16 pts）
AI 在 1968 年太空照片中识别出核试验闪光。
**简评**：历史遥感影像的 AI 再利用案例，对核试验监测史研究有方法启示（信息有限）。
🔗 https://www.nytimes.com/2026/12/24/science/a-new-ai-find-in-a-1968-photo-from-space-the-flash-of-a-nuclear-test.html

### Perhaps Apollo 8 took the only photograph of nuclear explosion taken from space
2026-12-25 ｜ 评分 2.4 ｜ 来源：Twitter（HN 8 pts）
讨论阿波罗 8 号可能拍下唯一一张太空视角核爆照片。
**简评**：与上条同主题的历史考证，信息有限。
🔗 https://twitter.com/nitarshan/status/2135440252584055211

---

## 控制与分系统（仅卫星）

### Radio Pulsar Navigation Systems（见「卫星与星座」）
脉冲星导航架构同时涉及卫星自主导航分系统，此处不重复列出。

> 说明：本期数据中「控制与分系统」分类下无独立的姿轨控/GNC/星敏/反作用轮条目；T129 脉冲星导航已在卫星与星座节列出。

---

## 航天前沿与新方法

### How A Solar Storm Early Warning System Will Alert Earth
2026-12-24 ｜ 评分 8.3 ｜ 来源：IEEE Spectrum（HN 40 pts）
介绍太阳风暴早期预警系统如何向地球发出警报。
**简评**：空间天气预警链路（观测—建模—告警）的工程化介绍，对在轨资产防护有实用价值（信息有限）。
🔗 https://spectrum.ieee.org/guarding-from-solar-storms

### SpaceX is training a 3.6T looped model on 220k GB300s
🆕 2026-12-26 ｜ 评分 8.5 ｜ 来源：Twitter/Elon Musk（HN 39 pts）
称 SpaceX 正在 22 万块 GB300 上训练 3.6T 参数循环模型。
**简评**：算力规模与「循环模型」架构均值得关注，但来源为社交媒体单条发言，未经独立核实。
🔗 https://twitter.com/elonmusk/status/2136508265571721228

### RSIBench: Can AI Agents Improve Their Own Harnesses?
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Zhang 等 62 人）
提出 RSIBench，评估 AI 智能体能否递归改进自身 harness。
**简评**：递归自我改进（RSI）的可测化尝试，对敏捷研制/自动化工程流程有方法借鉴。
🔗 https://arxiv.org/abs/2612.41450v1

### PHYS CAST: Accurate and Efficient Neural Simulation for Rigid Bodies
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Saha、Zheng）
提出面向刚体的高效神经仿真器，替代逐点自回归预测。
**简评**：数字孪生/物理仿真的神经化路线，对在轨动力学仿真有潜在迁移价值。
🔗 https://arxiv.org/abs/2612.41311v1

### FPGA-Accelerated Channel Emulation for End-to-End Wireless Digital Twins
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Iye 等 9 人）
构建硬件在环无线数字孪生，将射线追踪信道回放到实时 5G 链路。
**简评**：数字孪生从仿真走向硬件在环的范例，方法可迁移至星地链路验证。
🔗 https://arxiv.org/abs/2612.41162v1

### Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Ra 等 3 人）
用智能体 GraphRAG 框架把定性需求转化为一致的设计变量。
**简评**：MBSE/需求—设计桥接的 AI 化尝试，对航天概念设计流程有参考意义。
🔗 https://arxiv.org/abs/2612.40937v1

### How Can Existing Lab Instruments Become Self-Driving?
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Hanai 等 7 人）
探索基于 KVM 的计算机使用智能体，让现有实验室仪器实现「自动驾驶」。
**简评**：自驱动实验室的低改造成本路径，对地面测试/试验自动化有实用价值。
🔗 https://arxiv.org/abs/2612.40874v1

### Applications of world models in autonomous driving
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Chen 等 12 人）
综述世界模型在自动驾驶中的数据生成、表征学习、仿真与规划应用。
**简评**：世界模型应用图谱，对航天自主系统的仿真-规划架构有类比价值。
🔗 https://arxiv.org/abs/2612.40879v1

### ORIGIN-0: Embracing Action-Centric Physical AI Pretraining
2026-12-24 ｜ 评分 4.9 ｜ 来源：arXiv（Zhou 等 24 人）
提出以动作为中心的物理 AI 预训练范式。
**简评**：物理智能预训练的规模化路径，与在轨操作/机器人化航天器方向相关。
🔗 https://arxiv.org/abs/2612.40796v1

### RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Xu 等 31 人）
跨异构仿真器扩展机器人使用智能体的强化学习。
**简评**：仿真到现实的规模化 RL 方法，对空间机器人训练有借鉴。
🔗 https://arxiv.org/abs/2612.41437v1

### Strategic UAV Traffic Management For Inter-Operator Systems
2026-12-24 ｜ 评分 4.4 ｜ 来源：arXiv（Chen 等 3 人）
面向多运营商 UAV 空域共享的战略性交通管理。
**简评**：低空经济空域治理，与卫星导航/监视服务需求相关。
🔗 https://arxiv.org/abs/2612.41175v1

### Mars Cannot Be Observed
🆕 2026-12-26 ｜ 评分 3.8 ｜ 来源：erwinflaming.ca（HN 15 pts）
一篇关于火星观测的随笔/评论。
**简评**：内容为观点性文字，技术信息有限（信息有限）。
🔗 https://erwinflaming.ca/mars

### Scientists Discover 'Giant Ring' in Space That Defies the Laws of the Universe
🆕 2026-12-26 ｜ 评分 2.7 ｜ 来源：404 Media（HN 8 pts）
报道科学家发现一个「巨型环」结构。
**简评**：标题党色彩较重，科学结论待同行评议（信息有限）。
🔗 https://www.404media.co/scientists-discover-giant-ring-in-space-that-defies-the-laws-of-the-universe/

### Closest ever to Earth black hole discovered
2026-12-25 ｜ 评分 2.3 ｜ 来源：Live Science（HN 6 pts）
在银河系恒星地图中发现迄今距地球最近的黑洞。
**简评**：天文发现类，信息有限。
🔗 https://www.livescience.com/space/black-holes/closest-black-hole-to-earth-uncovered-in-record-breaking-map-of-milky-way-stars-space-photo-of-the-week

### NASA shares image of 'Christmas Tree' star cluster on holiday eve
2026-12-24 ｜ 评分 3.1 ｜ 来源：BBC（HN 7 pts）
NASA 发布「圣诞树」星团图像。
**简评**：科普发布，信息有限。
🔗 https://www.bbc.com/news/articles/cr200g58l81yo

---

## 商业与融资

### SpaceX employee died after pressured to work 80 hrs/wk, denied medical leave
2026-12-24 ｜ 评分 8.8 ｜ 来源：NBC News（HN 81 pts）
报道 SpaceX 一名员工在被迫每周工作 80 小时、病假被拒后死亡。
**简评**：商业航天高强度文化的法律与伦理风险，对行业人才可持续性是警示。
🔗 https://www.nbcnews.com/news/us-news/spacex-employee-died-pressured-work-80-hours-week-denied-medical-leave-rcna616169

### SpaceX employee dies by suicide after 80-hour work weeks: lawsuit
2026-12-24 ｜ 评分 4.1 ｜ 来源：NY Post（HN 19 pts）
同一事件的诉讼报道，称员工在 80 小时工作周后自杀。
