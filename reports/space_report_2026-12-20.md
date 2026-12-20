# 航天日报 · 2026-12-20

> 数据说明：本期采集自 Hacker News 与 arXiv 的 170 条动态，经 `entity` 字段归类后，**绝大多数条目与航天无直接关联**（大量为通用 AI/软件/社会话题，且部分 entity 标签与内容明显不匹配）。以下仅按写作要求如实组织，**不编造任何航天细节**；对信息有限或与航天无关的条目，均按原样标注。

---

## TL;DR

1. **NASA 开源工具链双更新**：`nasa/lfc` 1.6.0 与 `nasa/harmony-opendap-subsetter` 1.5.0 同日发布，修复 Windows 依赖与经度周期变量处理。
2. **地球观测视觉语言模型 HierGeo**：面向 EO 的"地点感知"图文检索，直指现有 EO 训练数据标签过短、描述泛化的痛点。
3. **单幅卫星图生成三维云结构 CloudWeaver**：用生成模型从被动光学俯视图重建云的三维辐射结构。
4. **卫星视频动目标检测 SGNet**：提出"先扫描后凝视"的 scan-then-gaze 架构，应对小目标、大场景、复杂背景。
5. **NextG 波束成形 HyperBeam**：面向星上/边缘平台的低时延码本波束管理，明确提及非地面网络（NTN）。

---

## 航天前沿与新方法 Frontier & Methods

### Muse Glimmer 1.5 ⭐（无星数）｜评分 9.9｜2026-12-18
Meta 发布 Muse Glimmer 1.5（30B）模型，社区讨论集中在"小模型刚好超出 16GB 显存"的尴尬尺寸，以及 Meta 未在官网列出模型、需直接给出 HuggingFace 链接的问题。([链接](https://dev.meta.ai/models/muse-glimmer))

> **深入**：本条为通用大模型发布，**与航天无直接技术关联**，仅因 entity 标签归入本栏目。其讨论价值在于"30B 级模型与消费级显存边界"的工程取舍——这一约束对星上/边缘 AI 部署同样成立，但原文未涉及任何航天应用场景，故不作延伸推断。

### Muse Video 2 ⭐（无星数）｜评分 9.4｜2026-12-19 🆕
Meta 发布 Muse Video 2 视频生成模型，HN 讨论 115 分、89 条评论。([链接](https://dev.meta.ai/models/muse-video))

### AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?｜评分 4.2｜2026-12-17
论文提出 AutoCV-Bench，研究前沿模型能否**自主**解决计算机视觉问题，而非直接作为预测器使用；指出前沿模型语义理解强，但在精度要求高的任务上直接视觉推理不可靠且规模化成本高。([链接](https://arxiv.org/abs/2612.29408v1))

### Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt｜评分 4.2｜2026-12-17
论文研究人机团队的"共同适应"，指出 106 项实验的元分析显示人机团队平均优于人类成员，但存在"向 AI 投降"的风险。([链接](https://arxiv.org/abs/2612.29398v1))

### Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility｜评分 4.2｜2026-12-17
论文讨论自主 AI 代理的委托-代理问题，主张仅靠"测量"不足，需对代理责任做因果验证。([链接](https://arxiv.org/abs/2612.29395v1))

### Across Six Countries, Many People Feel Understood by AI, Even Though It Misjudges Their Moral Values｜评分 4.2｜2026-12-17
论文对埃及、印度、哈萨克斯坦、墨西哥、尼日利亚等六国 586 名聊天机器人用户调查，发现用户常感到"被理解"，但 AI 对其道德价值观判断有偏差。([链接](https://arxiv.org/abs/2612.29329v1))

### Comparing approaches to screening for cognitive impairment during sleep studies (PhysioNet Challenge 2026)｜评分 4.2｜2026-12-17
论文比较睡眠研究中认知障碍筛查方法，属 George B. Moody PhysioNet Challenge 2026 参赛工作。([链接](https://arxiv.org/abs/2612.29308v1))

### DexLoop: A Scalable, Generalizable, Asynchronous Learning System for Real-World Robot Post-Training｜评分 4.2｜2026-12-17
论文提出 DexLoop，面向真实世界机器人后训练的异步边云基础设施，降低时间、算力与人力成本。([链接](https://arxiv.org/abs/2612.29272v1))

### Imitative Autonomous Play for Robotic World Model Data Collection｜评分 4.2｜2026-12-17
论文研究用"模仿式自主玩耍"为机器人世界模型采集数据，以提升世界模型精度。([链接](https://arxiv.org/abs/2612.29261v1))

### Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving｜评分 4.2｜2026-12-17
论文针对端到端驾驶策略的行为克隆缺陷（小错误导致进入示范未覆盖状态），提出闭环后训练。([链接](https://arxiv.org/abs/2612.29249v1))

### MIRA-MINT: A German Benchmark for Generating and Checking STEM Teaching Material with Language Models｜评分 4.2｜2026-12-17
论文提出德语 STEM 教材生成与校验基准 MIRA-MINT。([链接](https://arxiv.org/abs/2612.29149v1))

### Juno: a Volumetric Foundation Model for Breast MRI｜评分 4.2｜2026-12-17
论文提出乳腺 MRI 体数据基础模型 Juno，缓解专家标注稀缺问题。([链接](https://arxiv.org/abs/2612.29117v1))

### CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis｜评分 4.2｜2026-12-17
论文提出对称密码分析代理的可验证评测基准 CryptoBench-SC。([链接](https://arxiv.org/abs/2612.29063v1))

### Detecting microplate batch effects during closed-loop experiments in AI self-driving laboratories｜评分 4.2｜2026-12-17
论文研究 AI 自主实验室闭环实验中的微孔板批次效应检测。([链接](https://arxiv.org/abs/2612.29045v1))

### Improve HN: Hide all AI-related posts｜评分 4.0｜2026-12-19 🆕
HN 社区元讨论，提议隐藏所有 AI 相关帖子。**与航天无关**。([链接](https://news.ycombinator.com/item?id=50970720))

### Pwning the Wii: Contentbomb｜评分 8.5｜2026-12-19 🆕
Wii 主机漏洞利用技术文章。**与航天无关**。([链接](https://layle.me/posts/contentbomb/))

### Christianity as an alignment technology｜评分 9.4｜2026-12-17
Asterisk Magazine 文章，讨论"作为对齐技术的基督教"。**与航天无关**，entity 标签为"空间攻防"但内容不涉及。([链接](https://asteriskmag.com/issues/16/christianity-as-an-alignment-technology))

### Russian attack on Ukrainian museum destroys 3 priceless 18th-century warships｜评分 3.1｜2026-12-17
卫报报道俄军袭击乌克兰博物馆损毁三艘 18 世纪战舰模型。**与航天无关**。([链接](https://www.theguardian.com/world/2026/dec/17/russian-attack-on-ukrainian-museum-destroys-three-priceless-18th-century-warships))

### Observing BGP During the November RPKI Incident｜评分 3.1｜2026-12-17
RIPE Labs 对 11 月 RPKI 事件期间 BGP 的观测。**与航天无关**。([链接](https://labs.ripe.net/author/next-hopself/observing-bgp-during-the-november-rpki-incident/))

### Show HN: OpenSpans – Open-source router for AI agent traces, in Rust｜评分 3.1｜2026-12-17
开源 Rust 实现的 AI agent trace 路由器，支持 PII 脱敏、按目的地采样。**与航天无关**。([链接](https://github.com/openspans/openspans))

---

## 卫星与星座 Satellite & Constellation

### HierGeo: Place-Aware Image-Text Retrieval for Earth Observation｜评分 3.7｜2026-12-17
论文提出 HierGeo，面向地球观测的"地点感知"图文检索；指出当前 EO 视觉语言模型的两大局限之一是训练数据依赖短类别标签或泛化描述。([链接](https://arxiv.org/abs/2612.29418v1))

### CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image｜评分 3.7｜2026-12-17
论文提出 CloudWeaver，从单幅卫星图像生成式重建三维云结构；指出理解云及其辐射效应需知道三维结构，而被动卫星成像器仅提供大量俯视图。([链接](https://arxiv.org/abs/2612.29328v1))

### SGNet: A Scan-then-Gaze Network for Efficient Moving Object Detection in Satellite Videos｜评分 3.7｜2026-12-17
论文提出 SGNet，用于卫星视频中的动目标检测（MOD），针对小目标、大场景、复杂背景杂波，采用"先扫描后凝视"策略并利用运动线索。([链接](https://arxiv.org/abs/2612.28988v1))

### HyperBeam: Codebook-based beamforming for NextG networks｜评分 3.7｜2026-12-17
论文提出 HyperBeam，基于码本的波束成形方法，面向 NextG 地面与非地面网络（NTN）；指出既有神经波束管理方法在边缘与**星上平台**上因时延与算力开销过大而代价高昂。([链接](https://arxiv.org/abs/2612.29033v1))

### Simulation-based inference of the galaxy-halo connection with kNN statistics in deep photometric surveys｜评分 3.7｜2026-12-17
论文用 kNN 统计与基于模拟的推断，从深度测光巡天推断星系-暗晕连接。([链接](https://arxiv.org/abs/2612.29401v1))

### Narrowing the Fourth-Order Gap for the Gaussian Channel under a Maximal-Power Constraint｜评分 3.7｜2026-12-17
论文收紧最大功率约束下实 AWGN 信道四阶项的界。([链接](https://arxiv.org/abs/2612.29212v1))

### Modelling Templates: an open, object-oriented modelling language for engineers and agents｜评分 3.7｜2026-12-17
论文提出面向工程师与代理的开放、面向对象建模语言 Modelling Templates，针对产品开发中模型描述被专有文件与厂商接口锁定的问题。([链接](https://arxiv.org/abs/2612.29043v1))

### Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling｜评分 3.7｜2026-12-17
论文提出多部件三平面高斯泼溅方法，用于可动对象的数字孪生建模（VR/AR、机器人、仿真）。([链接](https://arxiv.org/abs/2612.29009v1))

### Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction｜评分 3.7｜2026-12-17
论文提出 Pelican-Sim 2.0 统一世界模型仿真器，面向开放世界具身交互。([链接](https://arxiv.org/abs/2612.28983v1))

### FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation｜评分 3.7｜2026-12-17
论文提出 FedHVLN，解决联邦视觉语言导航中异构模型参数形状不匹配问题。([链接](https://arxiv.org/abs/2612.28974v1))

### WAMology: What Matters in World Action Modeling｜评分 3.7｜2026-12-17
论文系统研究世界动作模型（WAM）的关键要素。([链接](https://arxiv.org/abs/2612.29375v1))

### Posterior Sampling in Gaussian Mixture Models Beyond the Clusterability Threshold｜评分 3.7｜2026-12-17
论文研究超越可聚类阈值的高斯混合模型后验采样。([链接](https://arxiv.org/abs/2612.29319v1))

### Tail2Drive: A Collaborative Benchmark for Long-Tail Driving｜评分 3.7｜2026-12-17
论文提出长尾驾驶协同基准 Tail2Drive。([链接](https://arxiv.org/abs/2612.29206v1))

### Building Agentic Inference Platforms: The Case for Storage｜评分 3.7｜2026-12-17
论文讨论 agentic 推理平台的存储层设计。([链接](https://arxiv.org/abs/2612.29155v1))

### ClinTRACE: Benchmarking Clinical Reasoning as Evidence Accumulates｜评分 3.7｜2026-12-17
论文提出临床推理随证据累积的评测基准 ClinTRACE。([链接](https://arxiv.org/abs/2612.29148v1))

### Artificial intelligence assistant versus manual search of clinical guidelines (Clinical Arena)｜评分 3.7｜2026-12-17
随机交叉研究，比较 AI 助手与医生手动检索临床指南的速度与准确性。([链接](https://arxiv.org/abs/2612.29127v1))

### CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels｜评分 3.7｜2026-12-17
论文提出 CuVerFlo，用 LLM 编码代理生成经形式化验证的 Rust CUDA 内核。([链接](https://arxiv.org/abs/2612.29125v1))

### When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging｜评分 3.7｜2026-12-17
论文研究医学影像掩码预训练中叠加多种损坏对学习目标的影响。([链接](https://arxiv.org/abs/2612.29120v1))

### Fit for Purpose? Multi-Stakeholder Perspectives on Evaluations of Language-Based AI in Policing｜评分 3.7｜2026-12-17
论文调查英格兰与威尔士警务中语言类 AI 评估的多方视角。([链接](https://arxiv.org/abs/2612.29100v1))

### Stability of deep test-time-training memories: divergence and silent collapse｜评分 3.7｜2026-12-17
论文研究 Titans/ATLAS 类测试时训练记忆的稳定性，揭示发散与"静默坍缩"。([链接](https://arxiv.org/abs/2612.29065v1))

### Usersonas: How Language Models Hold and Use Information About the User｜评分 3.7｜2026-12-17
论文研究语言模型如何持有并使用关于用户的信息。([链接](https://arxiv.org/abs/2612.29034v1))

### MemDirector: Instance-Conditioned Policy Routing for Adaptive Long-Term Memory Management｜评分 3.7｜2026-12-17
论文提出 MemDirector，面向 LLM 代理长期记忆的自适应管理。([链接](https://arxiv.org/abs/2612.29028v1))

### When Tone Matters: On the Fairness of LLM-Based Evaluation under Semantic Invariance｜评分 3.7｜2026-12-17
论文研究语义不变条件下 LLM 评估的公平性（语气影响）。([链接](https://arxiv.org/abs/2612.29021v1))

---

## 控制与分系统 Control & GNC（只卫星）

> 本期该分类下**无卫星姿轨控/GNC/星敏/反作用轮相关条目**。以下条目虽被标注为"控制与分系统"，但内容均为通用 AI/机器人/视频，与卫星控制无关，仅如实列出。

### Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring｜评分 3.7｜2026-12-17
论文提出缺陷自适应重锚定方法，加速边缘端视频世界模型。**与卫星控制无关**。([链接](https://arxiv.org/abs/2612.29444v1))

### DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language｜评分 3.7｜2026-12-17
论文提出从视频与语言构建可执行驾驶场景的基准 DriveMirror。**与卫星控制无关**。([链接](https://arxiv.org/abs/2612.29442v1))

### FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation｜评分 3.7｜2026-12-17
论文提出专业视频编辑与创作的 AI 代理基准。**与卫星控制无关**。([链接](https://arxiv.org/abs/2612.29424v1))

### CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness｜评分 3.7｜2026-12-17
论文提出基于干预的思维链忠实性有效性判据。**与卫星控制无关**。([链接](https://arxiv.org/abs/2612.29399v1))

### When does noise sensitivity reveal head-accessible shortcuts?｜评分 3.7｜2026-12-17
论文研究输入噪声敏感性是否揭示视觉模型的捷径特征。**与卫星控制无关**。([链接](https://arxiv.org/abs/261