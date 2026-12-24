# 航天日报 · 2026-12-24

> 数据来源：Hacker News / arXiv / GitHub / 官方发布，采集于 2026-12-24。今日数据以 SpaceX Starship Flight 16「双捕获」为绝对主线，其余多为 AI 生态与基础数学/物理预印本；严格按航天相关性筛选后成稿，非航天条目已剔除。

---

## TL;DR

1. **Starship Flight 16 完成首次「双捕获」**：超重助推器与星舰飞船先后被发射塔机械臂接住，直播画面无云、跟踪镜头清晰（T004/T011/T166/T183/T205）。
2. **NASA 因空间站热控故障排定紧急出舱**：ISS 冷却系统失效，或需太空行走修复（T156/T198）。
3. **Voyager 1 恢复向地球回传科学数据**（T157）。
4. **SpaceX 承认在乌克兰对 Starlink 限速**，原因是未经授权的无人机使用（T087/T151/T159）。
5. **开源 RL 环境 Chopstick-RL 复现星舰助推器回收**，把「筷子夹火箭」变成可训练的控制问题（T150）。

---

## 发射任务

### Starship Flight 16 完成首次「双捕获」 ⭐（无星数） · 评分 9.5 · 2026-12-22
SpaceX 第 16 次星舰试飞中，超重助推器与星舰飞船先后被发射塔机械臂捕获，实现首次「double catch」；直播画面显示跟踪镜头清晰、无云遮挡，飞船悬停于机械臂之间。
🔗 https://www.spacex.com/launches/starship-flight-16

> **深入**：这是星舰复用路线图上的关键节点——此前助推器已多次被捕获，而飞船本体的塔捕是首次。双捕获意味着两级都可回到发射塔而非海上溅落，理论上把周转时间从「周级」压向「天级」。HN 讨论（135 条）集中在两点：一是再入段姿态控制与机械臂对位的容差窗口极窄，二是直播中飞船「悬停」画面的真实性争议（有评论称像 Adama 机动 + CGI，但确为实拍）。对航天工业的意义在于：完全可复用两级运载器的工程闭环首次在真实飞行中跑通，后续瓶颈将从「能不能回收」转向「回收后多快能再飞」。

**相关条目**
- Starship Flight 16 官方页 · 评分 9.2 · 2026-12-21 · 🔗 https://www.spacex.com/launches/starship-flight-16
- SpaceX catches Starship spacecraft safely at launch tower（CNN）· 评分 4.1 · 2026-12-22 · 🔗 https://www.cnn.com/2026/12/21/science/live-news/spacex-starship-flight-16-double-catch-attempt
- Starship Flight 16 catch [video]（YouTube）· 评分 3.5 · 2026-12-22 · 🔗 https://www.youtube.com/watch?v=Atc9VPrTp7Q
- SpaceX completes first 'double catch' of booster rocket and starship（BBC）· 评分 2.6 · 2026-12-22 · 🔗 https://www.bbc.co.uk/news/live/c6y9948vyq7xt

### NASA 因空间站热控问题排定紧急出舱 · 评分 4.5 · 2026-12-23
Ars Technica 报道 NASA 因空间站热控故障安排紧急太空行走。
🔗 https://arstechnica.com/space/2026/12/nasa-schedules-emergency-spacewalks-for-space-station-due-to-thermal-issue/

**相关条目**
- An ISS Cooling System Has Failed–and NASA May Need a Spacewalk to Fix It（Gizmodo）· 评分 3.0 · 2026-12-22 · 🔗 https://gizmodo.com/an-iss-cooling-system-has-failed-and-nasa-may-need-a-spacewalk-to-fix-it-2000855165

### NASA Voyager 1 恢复向地球回传科学数据 · 评分 4.5 · 2026-12-23
NASA 官方博客确认 Voyager 1 再次向地球返回科学数据。
🔗 https://science.nasa.gov/blogs/voyager/2026/12/22/nasas-voyager-1-returns-science-data-to-earth-again/

---

## 空间攻防

> 本节技术内容深入，政策/军备动向仅作提点。

### Chopstick-RL：星舰助推器回收的开源 RL 环境 · 评分 4.7 · 2026-12-23
GitHub 开源项目，为星舰助推器「筷子」回收提供强化学习训练环境。
🔗 https://github.com/darshi1337/chopstick-rl

> **技术解读**：把 Flight 16 的塔捕动作抽象为 RL 环境，本质是把「助推器再入末段制导 + 机械臂对位」建模为带约束的连续控制问题。这类环境的价值不在复现 SpaceX 的控制器，而在于为社区提供可复现的基准：状态空间需包含位置/速度/姿态/推力矢量，奖励函数需同时惩罚对位误差与结构载荷。风险在于仿真保真度——气动、推力响应延迟、机械臂柔性若简化过度，训练出的策略难以迁移。与同类（如火箭垂直回收 RL 环境）相比，其独特之处是「捕获」而非「着陆」，对位容差与接触动力学更苛刻。

### SpaceX 承认在乌克兰对 Starlink 限速 · 评分 4.9 · 2026-12-23
WSJ 报道 SpaceX 承认对乌克兰无人机部队的 Starlink 使用进行了限速。
🔗 https://www.wsj.com/world/spacex-acknowledges-throttling-ukraine-drone-forces-1816b5be

**相关条目**
- SpaceX says it slowed Starlink in Ukraine over unauthorized drone use（Guardian）· 评分 4.7 · 2026-12-23 · 🔗 https://www.theguardian.com/science/2026/dec/23/spacex-starlink-ukraine-drone-use
- Musk's SpaceX: Ukraine Starlink use Restricted over attack drones against Russia（CNN）· 评分 4.3 · 2026-12-23 · 🔗 https://www.cnn.com/2026/12/23/politics/spacex-says-restricted-ukraine-starlink-drones-russia
- Starshield and Starlink in Ukraine（SpaceX 官方更新）· 评分 8.4 · 2026-12-23 · 🔗 https://www.spacex.com/updates

> **提点**：商业星座在冲突中的「服务条款即交战规则」问题再次凸显——运营商可远程限速/断服，等于握有战术级开关。政策层面值得关注的是：这为「商业航天基础设施的军事使用边界」提供了首个公开案例。

### 其他安全动向（简讯）
- **NSA 拟监管揭示加密弱点的数学研究**（ACLU）· 评分 4.5 · 2026-12-23 · 🔗 https://www.aclu.org/news/privacy-technology/nsa-regulation-of-ai
- **中国网络间谍行动针对美国记者**（hewa.is）· 评分 8.1 / 3.0 · 2026-12-21/22 · 🔗 https://www.hewa.is/articles/2026/12/21/chinese-cyber-espionage-operation-targeted-us-journalists.html
- **NDAA 流产，连带加密有害的 Stop CSAM Act 一并搁置**（Techdirt）· 评分 4.7 · 2026-12-22 · 🔗 https://www.techdirt.com/2026/12/22/the-ndaa-collapsed-and-took-the-encryption-damaging-stop-csam-act-with-it/
- **ASIC 与澳政府机构假期前离线以防网络攻击**（ABC）· 评分 4.3 · 2026-12-23 · 🔗 https://www.abc.net.au/news/2026-12-23/asic-government-agencies-offline-cyber-attack-holiday/107531722

---

## 卫星与星座

### SatToken：面向 LEO 星地协同推理的可靠性感知 Token 通信 · 评分 4.9 · 2026-12-23
针对 LEO 卫星过境窗口下行容量受限的问题，提出以任务导向的 token 通信降低传输开销，并引入可靠性感知机制。
🔗 https://arxiv.org/abs/2612.39223v1

> **简评**：把「星上推理 + 地面协同」的通信瓶颈从比特级转到语义/token 级，是当前星地边缘智能的主流思路。创新点在于显式建模过境窗口的可靠性，而非只压带宽。实用性取决于星上算力与模型压缩程度，短期更可能落在遥感快筛、灾害告警等低时延场景。

### 空间数据融合中的校准数据选择 · 评分 4.9 · 2026-12-23
讨论在源偏差相关条件下，如何检查、选择目标并组合校准数据，用于融合地面站稀疏测量与卫星反演/再分析产品。
🔗 https://arxiv.org/abs/2612.39035v1

> **简评**：偏统计方法学，但对多源遥感产品融合有直接参考价值——源间偏差相关时，朴素加权会低估不确定性。

---

## 控制与分系统（仅卫星）

> 今日该分类下无严格意义上的卫星姿轨控/GNC/星敏/反作用轮条目。以下为与「学习型控制/导航」方法相关、可迁移至卫星分系统的条目，标注为方法参考。

### SAIL-JEPA：面向自主帆船非线性预测控制的有界潜空间代价增广 · 评分 4.9 · 2026-12-23
用 JEPA 预测 20 秒船舶运动，研究学习型预测何时能改变航行决策并改善导航，针对对象模型失配场景。
🔗 https://arxiv.org/abs/2612.39384v1

> **简评**：方法可迁移至卫星姿态/轨道预测控制中的模型失配问题，但对象是帆船，非航天器。

### 利用连续与形态对称性学习四旋翼动力学 · 评分 4.9 · 2026-12-23
针对真实机器人动力学学习训练数据不足的问题，利用连续与形态对称性提升样本效率。
🔗 https://arxiv.org/abs/2612.39153v1

> **简评**：对称性先验在数据稀缺的航天器动力学辨识中同样适用，属可借鉴方法。

### ReDO：基于多普勒证据学习与精化的雷达自速度估计 · 评分 4.9 · 2026-12-23
单芯片毫米波雷达通过静态世界多普勒估计自速度，提出学习+精化方法。
🔗 https://arxiv.org/abs/2612.39250v1

> **简评**：与星载/箭载雷达导航的自速度估计思路相通，但应用场景为手持设备与微型移动平台。

---

## 航天前沿与新方法

### 芯片级量子锚定激光器（MEMS 微气室供能） · 评分 5.4 · 2026-12-23
提出由 MEMS 微气室供能的芯片级量子锚定激光器，解决集成激光器缺乏本征寻峰能力、环境鲁棒性不足的问题。
🔗 https://arxiv.org/abs/2612.39437v1

> **简评**：紧凑量子传感器（原子钟、原子磁力计、量子惯性器件）的核心瓶颈之一就是参考激光的体积与鲁棒性。芯片级 + MEMS 微气室的组合若成立，对星载时频与惯性导航小型化有直接意义。当前为方法/器件层面工作，工程化与寿命数据待观察。

### 基于 Rydberg 处理器的测量高效混合量子-经典储备池计算 · 评分 5.4 · 2026-12-23
针对量子储备池计算需大量重复测量估计期望值的问题，提出测量高效的混合方案。
🔗 https://arxiv.org/abs/2612.39327v1

> **简评**：测量开销是量子计算落地的现实瓶颈，该工作从算法侧压缩采样需求，思路务实。

### 多尺度大气信息提升区域高影响天气的高分辨率 AI 预报 · 评分 5.4 · 2026-12-23
指出高影响天气预报需同时捕捉大尺度环流与能量级串过程，提出融合多尺度大气信息的 AI 预报方法。
🔗 https://arxiv.org/abs/2612.38912v1

> **简评**：AI 气象预报从「大模型刷指标」转向「物理尺度一致性」，对航天气象保障（发射窗口、再入气象）有潜在价值。

### 自主智能体的「调查性遗漏」检测 · 评分 5.4 · 2026-12-23
研究持有长期凭证的自主 AI 智能体作为「新型内部人」的风险：现有检测器只对已执行动作打分，本文关注「该看而没看」的遗漏型失效。
🔗 https://arxiv.org/abs/2612.39179v1

> **简评**：对航天任务中自主智能体的可信性评估有方法学参考——遗漏型失效比错误动作更难发现。

### 其他前沿条目（简讯）
- **Re3D：基于视频的递归 3D 引导演化实现智能体空间推理** · 评分 5.4 · 2026-12-23 · 🔗 https://arxiv.org/abs/2612.39166v1
- **LLaVA-OneVision-2.5：面向编解码器原生的全帧率流式智能** · 评分 5.4 · 2026-12-23 · 🔗 https://arxiv.org/abs/2612.38897v1
- **CAMSPER：面向数据密集型科学的有治理智能体 AI 平台** · 评分 4.9 · 2026-12-23 · 🔗 https://arxiv.org/abs/2612.39236v1
- **Multivac-RSI：统一循环与门控的通用递归自我改进平台** · 评分 4.9 · 2026-12-23 · 🔗 https://arxiv.org/abs/2612.39353v1
- **nasa/cumulus v23.0.0 发布**：部署 `cumulus-tf` 现创建 EventBridge Scheduler 调度替代旧版规则；升级前需暂停 ingest · 评分 8.6 · 2026-12-22 · 🔗 https://github.com/nasa/cumulus/releases/tag/v23.0.0
- **用扁平空间游戏引擎做弯曲空间 VR 渲染**（JCGT）· 评分 8.1 · 2026-12-21 · 🔗 https://jcgt.org/published/0015/02/05/
- **CIA 70 年代微型机器人 Insectothopter**（cia.gov）· 评分 8.8 · 2026-12-22 · 🔗 https://www.cia.gov/legacy/museum/artifact/insectothopter/
- **Apollo 11 任务控制中心真实语音 + 浏览器实时生成音乐的专注音景**（Show HN）· 评分 8.7 · 2026-12-22 · 🔗 https://apollo.rokas.dev/
- **Random Earth：转动地球仪随机降落并放大**（Show HN）· 评分 8.7 · 2026-12-22 · 🔗 https://random.earth/

---

## 商业与融资

### SpaceXSI 承认 Colossus 2 数据中心存在「持续性」空气污染违规 · 评分 3.2 · 2026-12-23
Gizmodo 报道 SpaceXSI 承认其 Colossus 2 数据中心存在持续性空气污染违规。
🔗 https://gizmodo.com/spacexsi-admits-to-ongoing-air-pollution-violations-at-its-colossus-2-data-center-2000853275

**相关条目**
- **马斯克想把下一个 SpaceX 数据中心放在哪**（404 Media，Willcox Playa / Colossus 3）· 评分 3.2 · 2026-12-23 · 🔗 https://www.404media.co/willcox-playa-arizona-sandhill-cranes-spacex-data-center-colossus-3/
- **xAI 全部 11 位联合创始人据报已离职**（TNW）· 评分 3.2 · 2026-12-21 · 🔗 https://thenextweb.com/news/xai-all-cofounders-departed-musk-spacex-rebuild
- **SpaceX 员工因每周 80 小时工作后自杀，诉讼提起**（NY Post）· 评分 3.5 · 2026-12-24 🆕 · 🔗 https://nypost.com/2026/12/23/us-news/spacex-employee-dies-by-suicide-after-80-hour-work-weeks-forced-him-to-miss-doctors-appointments-lawsuit/
- **Nvidia 与 SpaceXSI 加入 Frontier Model Forum** · 评分 9.1 · 2026-12-21 · 🔗 https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/
- **取消的 Nvidia 订单引发二手 AI 芯片市场过剩**（Guardian）· 评分 3.2 · 2026-12-23 · 🔗 https://www.theguardian.com/technology/2026/dec/23/c