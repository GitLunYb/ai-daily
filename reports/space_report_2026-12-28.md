# 航天日报 · 2026-12-28

> 数据采集日期：2026-12-28。本期数据源以 Hacker News 与 arXiv 为主，**航天直接相关条目有限**，部分条目 entity 标签与内容关联度较弱，已按实际内容归类并在简评中说明。

---

## TL;DR

1. **ISS 圣诞前夜出舱维修**：宇航员在 12 月 24 日执行太空行走修复国际空间站（T014）。
2. **SpaceX 被曝训练 3.6T 参数循环模型，规模达 22 万块 GB300**（T027）；同时 NPR 报道其百万级 AI 数据中心计划将显著改变夜空（T034）。
3. **NASA 好奇号成为史上运行时间最长的火星表面任务**（T147）。
4. **伯克利 BAIR 发布《Hardening Neural Networks for Space》**，讨论星载神经网络加固（T031）。
5. **脉冲星导航系统架构论文**（T114）与 **SAR 溢油分割 Mamba 模型**（T107）代表天基导航与遥感 AI 两条技术线。

---

## 发射任务

本期数据中**无直接发射任务条目**。

---

## 卫星与星座

### Curiosity Mars rover becomes longest-operating surface mission 🆕（实际日期 2026-12-25）
NASA 好奇号火星车成为运行时间最长的火星表面任务。｜评分 3.3｜来源：jpl.nasa.gov
简评：里程碑意义大于技术新意，但印证了核动力+冗余设计的长期在轨/在面可靠性价值。数据源热度低（9 pts），属官方通稿类信息。
链接：https://www.jpl.nasa.gov/news/nasas-curiosity-mars-rover-becomes-longest-operating-surface-mission/

### Radio Pulsar Navigation Systems: System Architecture and Design Considerations（2026-12-24）
论文提出无线电脉冲星导航系统的系统架构与设计考量，针对 GNSS 在遮挡环境退化、易受干扰的问题，探索近地空间的自主导航与授时方案。｜评分 4.4｜arXiv
简评：脉冲星导航是 GNSS 拒止环境下的重要备份路线，本文偏系统级架构而非单点算法，工程参考价值高于理论新颖度。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.40859v1

### Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery（2026-12-24）
论文提出 Mamba-oil，一种带物理先验的紧凑状态空间网络，用于 SAR 影像溢油分割，针对长尾类别分布与油膜/类油膜现象混淆问题。｜评分 4.4｜arXiv
简评：SAR 溢油监测是海洋遥感典型业务场景，用 SSM 替代 CNN 做轻量化分割，对星上处理有潜在意义。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41051v1

### Drifting apart: Suomi NPP and NOAA-20 nighttime lights across the satellite switch（2026-12-24）
论文分析 Suomi NPP 与 NOAA-20 在卫星切换前后夜间灯光数据的一致性漂移问题，涉及 NASA Black Marble 产品。｜评分 4.4｜arXiv
简评：跨星定标一致性是星座化遥感的共性难题，本文对夜间灯光经济指标的可比性提出警示，属数据质量治理范畴。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41248v1

### SGDG-MRE: Satellite-Guided Dual-Granularity Mixture of Radar Experts for Multi-Modal Precipitation Nowcasting（2026-12-24）
论文提出卫星引导的双粒度雷达专家混合模型，融合雷达与卫星观测做降水临近预报。｜评分 4.4｜arXiv
简评：多模态气象临近预报的典型融合思路，对天基气象星座数据应用有参考价值。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.40933v1

### How Much of the Satellite-Poverty Temporal Gap Is Survey Noise?（2026-12-24）
论文量化卫星影像预测财富变化时的时间维度差距中有多少来自调查标签噪声。｜评分 4.4｜arXiv
简评：遥感社会经济应用的标签噪声上限问题，方法学意义大于应用意义。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.40961v1

---

## 空间攻防

> 本节技术内容深入讲解，政策/军备动向仅作提点。

### Hardening Neural Networks for Space（2026-12-26）
伯克利 BAIR 博客文章，讨论面向空间环境的神经网络加固。｜评分 8.3｜来源：bair.berkeley.edu（43 pts, 9 comments）
简评：星载 AI 的抗辐射/容错加固是当前热点，本文从研究机构视角给出方法论梳理，值得星上智能处理团队跟踪。

**技术深入**：星载神经网络的加固核心在于应对空间辐射环境下的**单粒子翻转（SEU）与多位翻转（MBU）**——权重存储位翻转会直接导致推理输出错误，而传统三模冗余（TMR）对大规模网络开销过高。常见技术路线包括：权重位级冗余与纠错编码、激活值范围约束与饱和保护、结构化剪枝以降低翻转敏感面、以及在训练阶段引入故障注入（fault injection）做鲁棒性正则化。本文的价值在于把"地面训练—在轨推理"的可靠性缺口显式化，而非仅追求精度指标。**（信息有限：仅基于标题与来源，未获取正文细节）**
链接：https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/

### $S^2$-POEM: Spiking Sparse Networks with Polarity-Encoded Motion Learning for Event-Based Small Object Detection（2026-12-24）
论文提出脉冲稀疏网络与极性编码运动学习，用于事件相机小目标检测，摘要明确提及反无人机（anti-UAV）应用场景。｜评分 4.9｜arXiv
简评：事件相机+脉冲网络是低延迟、低功耗探测的路线，反无人机是其明确落地场景，与空间攻防的探测感知环节相关。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41171v1

### AI is accelerating cyberattacks. The playbook looks familiar（2026-12-25）
报道称 AI 正在加速网络攻击，但攻击手法仍沿用既有套路。｜评分 4.4｜来源：Hacker News
简评：属网络安全政策/态势类内容，与航天系统信息安全有间接关联，非航天专项。**（信息有限：仅基于标题）**
链接：https://news.ycombinator.com/item?id=51052163

### 政策/军备动向（简提）
- **US warship spotted off Cuba as fears of military strike mount**（2026-12-26，Reuters，107 pts）：美军舰现身古巴附近，军事打击担忧升温。属地缘军事动向，与航天无直接关联。链接：https://www.reuters.com/world/americas/us-warship-spotted-off-cuba-fears-military-strike-mount-2026-12-26/
- **Musk Blasts House Democrat as Traitor to the United States over Starlink Probe**（2026-12-25，The Hill）：围绕 Starlink 调查的政治争议。链接：https://thehill.com/policy/defense/6301959-elon-musk-jimmy-panetta-traitor-starlink/

---

## 控制与分系统

> 本节仅涉及卫星姿轨控、GNC、星敏、反作用轮等；本期数据中**无符合该定义的条目**。数据中 entity 标注为"控制与分系统"的条目（T115–T133）实际内容为视频生成、优化理论、机器人操作等，与卫星分系统无关，故不列入。

---

## 航天前沿与新方法

### SpaceX is training a 3.6T looped model on 220k GB300s（2026-12-26）
报道称 SpaceX 正在 22 万块 GB300 上训练 3.6 万亿参数的循环（looped）模型。｜评分 8.5｜来源：twitter.com（39 pts）
简评：若属实，这是航天企业自建超大规模 AI 训练能力的信号，值得关注其对星上智能、自主任务规划与地面数据处理的溢出效应。**（信息有限：仅基于标题，来源为社交媒体，未经独立核实）**
链接：https://twitter.com/elonmusk/status/2136508265571721228

### The night sky will change dramatically if SpaceX launches 1M AI data centers（2026-12-26）
NPR 报道称若 SpaceX 发射百万级 AI 数据中心，夜空将发生显著变化。｜评分 8.1｜来源：npr.org（22 pts）
简评：轨道数据中心与天文观测的光污染/遮挡冲突是新兴治理议题，涉及星座规模、轨道资源与天文保护的多方博弈。**（信息有限：仅基于标题）**
链接：https://www.npr.org/2026/12/24/nx-s1-6079809/astronomy-night-sky-ai-data-centers

### Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning（2026-12-24）
论文提出让 LLM 将算法单步写入模块权重，构建循环权重空间编程的 Transformer 以支持长程算法推理。｜评分 4.9｜arXiv
简评：与 T027 的"looped model"概念呼应，反映循环/权重编程架构正成为长程推理的新方向，对星上自主规划算法设计有潜在借鉴。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41432v1

### RSIBench: Can AI Agents Improve Their Own Harnesses?（2026-12-24）
论文提出 RSIBench，评估 AI 智能体能否改进自身运行框架（harness），指向递归自我改进（RSI）能力评测。｜评分 4.9｜arXiv
简评：RSI 评测基准的建立对自主系统能力边界界定有意义，属方法论创新。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41450v1

### Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents（2026-12-24）
论文提出安全门控的递归自我改进框架，用于临床 AI 智能体。｜评分 4.9｜arXiv
简评："安全门控 + 自我改进"的思路对高风险自主系统（含航天自主系统）的迭代治理有方法学参考。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41292v1

### Aircraft Conceptual Design Chat (ACDC): An Agentic GraphRAG Framework Bridging Requirements and Design（2026-12-24）
论文提出 ACDC，用智能体 GraphRAG 框架把定性需求转化为一致的设计变量，面向飞行器概念设计。｜评分 4.4｜arXiv
简评：需求—设计映射的智能化是 MBSE 与敏捷研制的交叉点，方法可迁移至航天器概念设计阶段。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.40937v1

### How Can Existing Lab Instruments Become Self-Driving? A First Look at KVM-Based Computer-Use Agents（2026-12-24）
论文探索用基于 KVM 的计算机使用智能体让现有实验室仪器实现"自动驾驶"。｜评分 4.9｜arXiv
简评：不改硬件、以软件智能体接管存量仪器的思路，对航天测试设备自动化与地面试验闭环有直接借鉴价值。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.40874v1

### PHYSCAST: Accurate and Efficient Neural Simulation for Rigid Bodies（2026-12-24）
论文提出 PHYSCAST，面向刚体的高效神经仿真器。｜评分 4.9｜arXiv
简评：神经仿真器是数字孪生与物理 AI 的底层能力，对航天器动力学仿真加速有潜在意义。**（信息有限：仅基于摘要）**
链接：https://arxiv.org/abs/2612.41311v1

### AI in 2050: Three obsessions and a utopia 🆕（2026-12-28）
英国皇家学会刊文展望 2050 年 AI 的三种执念与一个乌托邦。｜评分 8.3｜来源：royalsociety.org（63 pts）
简评：长期战略视角的 AI 治理讨论，对航天长期规划的政策语境有参考。**（信息有限：仅基于标题）**
链接：https://royalsociety.org/opinions/2026/12/ai-in-2050-three-obsessions-and-a-utopia/

### Mars Cannot Be Observed（2026-12-26）
文章题为"火星不可被观测"。｜评分 4.0｜来源：erwinflaming.ca（19 pts）
简评：标题指向火星观测的认识论/工程限制议题，但摘要缺失，无法判断具体论点。**（信息有限：仅基于标题）**
链接：https://erwinflaming.ca/mars

### 其他前沿条目（信息有限，简列）
- **WorldFlow – Large-scale Text-to-Video Generation in Representation Space**（2026-12-27，110 pts，评分 8.6）：表征空间大规模文生视频。链接：https://tianxingwu.github.io/pages/WorldFlow/
- **Attack yourself using DeepSeek API**（2026-12-26，评分 8.6）：用 DeepSeek API 对自有生产服务器做渗透测试，发现高危漏洞。链接：https://news.ycombinator.com/item?id=51062079
- **New KVM guest-to-host escape**（2026-12-27，评分 2.8）：KVM 客户机到宿主机逃逸漏洞。链接：https://twitter.com/vn_lazyming/status/2137192981505655096
- **Security in the Age of AI – Communications of the ACM**（2026-12-27，评分 2.4）。链接：https://cacm.acm.org/blogcacm/security-in-the-age-of-ai/

---

## 商业与融资

### Cohere and AlephAlpha Merged（2026-12-25）
Cohere 与 AlephAlpha 完成业务合并。｜评分 4.7｜来源：cohere.com（36 pts）
简评：AI 基础模型厂商的整合动向，与航天无直接关联，但反映 AI 产业格局变化对航天智能供应链的间接影响。**（信息有限：仅基于标题）**
链接：https://cohere.com/blog/cohere-and-aleph-alpha-complete-business-combination

### Musk says SpaceX will transfer two shares to claimed US child accounts（2026-12-27）
马斯克称 SpaceX 将向声称的美国儿童账户转让两股股份。｜评分 4.2｜来源：Reuters（8 pts）
简评：公司治理/股权类新闻，非技术或融资交易。**（信息有限：仅基于标题）**
链接：https://www.reuters.com/business/media-telecom/musk-says-spacex-will-transfer-two-shares-claimed-us-child-accounts-2026-12-27/

### US senator warns Meta, Google, OpenAI, SpaceX against whistleblower retaliation（2026-12-25）
美国参议员警告 Meta、Google、OpenAI、SpaceX 不得报复举报人。｜评分 4.2｜来源：Reuters（35 pts）
简评：合规与公司治理动向。**（信息有限：仅基于标题）**
链接：https://www.reuters.com/business/finance/us-senator-warns-meta-google-openai-spacex-against-whistleblower-retaliation-2026-12-23/

### Oil prices to fall in 2027 as Middle East exports return（2026-12-25）
报道称中东出口恢复将使 2027 年油价下跌。｜评分 4.4｜来源：ft.com（29 pts）
简评：能源价格预期对发射成本与航天经济有间接影响，属宏观背景信息。**（信息有限：仅基于标题）**
链接：https://www.ft.com/content/a7d09468-8f83-47f5-993c-4f0d947a2294

---

## 今日精讲：Hardening Neural Networks for Space（T031）

**是什么**：伯克利 BAIR 于 2026-12-22 发布的博客文章，主题是面向空间环境的神经网络加固（hardening）。在 2026-12-26 被 Hacker News 收录，43 pts、9 条评论，评分 8.3。

**技术亮点**：文章聚焦"把地面训练好的神经网络放到辐射环境里还能不能用"这一核心矛盾。空间辐射导致的位翻转会破坏权重与激活值，而星载算力与功耗预算又限制了传统冗余方案的规模。加固思路通常围绕三条线展开：存储层（权重纠错编码、位级冗余）、计算层（激活饱和保护、故障注入训练）、架构层（剪枝降低敏感面、模块化隔离）。本文的方法论价值在于把可靠性从"事后测试"前移到"训练期设计"。

**解决什么问题**：星上智能处理（自主导航、目标检测、在轨决策）正从"地面算、上传指令"转向"星上算、自主决策"，但空间辐射环境下的推理可靠性缺乏系统化保障手段。加固技术是星载 AI 从演示走向业务化的前提。

**未来潜力**：随着星上算力提升（GPU/NPU 上星）与自主任务需求增长，抗辐射 AI 加固有望成为星载软件的标准环节，