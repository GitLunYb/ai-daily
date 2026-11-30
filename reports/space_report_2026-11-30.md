# 航天日报 · 2026-11-30

> 数据采集窗口：2026-11-27 至 2026-11-30。本期数据以 Hacker News 与 arXiv 为主，多数条目与航天主业关联度有限，以下仅按分类收录与航天/空间技术确有内容关联的条目，其余不强行归类。所有评分、星数均照录原始数据，未做补全。

---

## TL;DR

1. **FCC 批准 SpaceX 在轨部署百万级太空数据中心**，ESO 与天文学界公开表达强烈担忧。
2. **SpaceX 与伊朗 Starlink 军事化争议升级**：媒体称伊朗借 Starlink 对美军实施攻击，SpaceX 否认并要求撤稿。
3. **arXiv 出现面向空间非合作目标捕获的基准研究**（Contact Is Not Capture），直指"接触≠捕获"这一在轨服务核心难题。
4. **地月双边遥操作装配框架**提出共享自主 + 技能学习 + 遥在场的统一方案，瞄准月球基地建造。
5. **小卫星高光谱星座在轨交叉定标**方法发表，针对小卫星缺乏长期辐射基准的痛点。

---

## 卫星与星座

### In-orbit Intra-calibration of a Hyperspectral Satellite Constellation
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37313v1)

针对小卫星星座"重访快、分辨率高、研制周期短，但缺乏大型对地观测任务那样的长期连续性"这一问题，提出高光谱卫星星座的在轨星间交叉定标方法。

简评：小卫星星座的辐射一致性是数据可用性的命门，星间交叉定标是低成本破局方向。评分偏低，但选题对商业遥感星座有直接参考价值。

### Towards Deployable Learned Receivers for Non-Terrestrial Networks
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37286v1)

面向未来 6G 非地面网络（NTN），讨论学习型接收机在异构、环境依赖信道条件下的可部署性问题，并考虑卫星平台的计算约束。

简评：星上 AI 接收机的"能不能上天"比"效果好不好"更关键，本文切入点是工程可部署性，方向正确。

---

## 空间攻防

### Contact Is Not Capture: Benchmarking and Learning Stable Acquisition of Free-Floating Objects in Space
**评分 4.1** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37278v1)

指出空间自由漂浮目标与地面有支撑物体不同——目标可能在稳定抓取前被推离可达范围，因此"接触"并不等于"捕获"，并据此构建基准与学习方法。

简评：这是本期技术含量最高的一条。在轨服务、碎片清除、乃至非合作目标操作都卡在"捕获稳定性"上，把"接触"与"捕获"显式区分并做成可评测基准，方法论意义大于单项指标。对空间攻防语境下的抵近操作同样适用。

### Earth to Moon Bilateral Teleoperation for Lunar Assembly: A Unified Framework for Shared Autonomy, Skill Learning, and Telepresence
**评分 4.1** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37248v1)

针对地月往返约 3 秒时延下月球基地装配难题，提出融合共享自主、技能学习与遥在场的双边遥操作统一框架——纯遥操作难以应对时延，纯自主又无法覆盖所有情况。

简评：3 秒时延是地月操作的物理硬约束，共享自主是当前最现实的折中路线。框架层面完整，但缺少在轨验证数据，属概念验证阶段。

> **政策/军备动向（简讯）**
> - **FCC 批准 SpaceX 百万级太空数据中心**，ESO 发声明表达关切，天文学界对轨道环境与观测影响表示不满。[Washington Post](https://www.washingtonpost.com/technology/2026/11/26/fcc-approves-1-million-spacex-data-centers-space-astronomers-are-dismayed/) ｜ [ESO 声明](https://www.eso.org/public/news/eso2614/)
> - **Starlink 军事化争议**：媒体称伊朗利用 Starlink 对美军实施攻击，SpaceX 否认并要求撤稿。[CNBC](https://www.cnbc.com/2026/11/29/elon-musk-spacex-starlink-iran-us-military.html) ｜ [Washington Post](https://www.washingtonpost.com/national-security/2026/11/28/iran-used-elon-musks-starlink-internet-satellite-system-attack-us/)
> - **Starlink 限制影响乌克兰作战节奏**。[WSJ](https://www.wsj.com/world/how-starlink-limits-force-ukraine-to-fight-with-the-brakes-on-3fd1d605)

---

## 控制与分系统（仅卫星）

### Sloshing Aware Tube MPC with Partial Tightening for Spacecraft Proximity Operations
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37303v1)

针对航天器近距操作，提出考虑推进剂晃动的管式模型预测控制（tube MPC），约束收紧量由推进剂晃动反作用确定，并采用部分收紧策略。

简评：把液体晃动显式纳入 MPC 约束收紧，是近距操作控制里容易被简化掉却真实存在的扰动源。工程味浓，适合做 GNC 的同学精读。

---

## 航天前沿与新方法

### A Tailored V&V Framework for Robust, Certified AI in Autonomous Asteroid Landing
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37271v1)

面向自主小行星着陆中的视觉导航（VBN）与安全着陆点选择（SLSS）功能，提出一套定制的验证与确认（V&V）框架，目标是让 AI 组件"可认证"。

简评：AI 上天的真正门槛是认证而非算法。V&V 框架类工作不炫技，但决定了 AI 能否进入型号。

### Antenna Design at a Turning Point — Giving general-purpose AI agents the freedom to choose their tools
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37276v1)

讨论天线设计范式从"已知拓扑上调参/演化优化"转向"让通用 AI 智能体自主选择工具"的转折。

简评：把 AI agent 引入天线设计流程，属 MBSE/敏捷研制思路在射频设计上的延伸。观点性文章，落地细节有限。

### Fast Onboard Mars Ascent Parameter Determination via Parallel Refinement of Learned Initial Guesses
**评分 3.6** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.37151v1)

针对火星上升飞行器着陆后发射条件未知、地火通信时延大的问题，用学习得到的初值 + 并行细化实现星上快速上升参数确定。

简评：星上自主决策的典型场景——通信不可依赖，只能靠算力换时间。学习方法提供初值、传统优化保证收敛，混合路线务实。

### Digital Twin-Enabled Sim-to-Real Reinforcement Learning for Linear and Multi-Level Analog Memristor Programming
**评分 4.1** ｜ 2026-11-27 ｜ [链接](https://arxiv.org/abs/2611.36947v1)

用数字孪生支撑的 sim-to-real 强化学习，解决模拟忆阻器因非线性、随机开关动力学而难以优化编程策略的问题。

简评：数字孪生 + sim-to-real 的方法论对星上抗辐照模拟计算器件有潜在迁移价值，但本文场景在器件层，与航天系统的距离需读者自行判断。

---

## 商业与融资

### Musk makes $18B SpaceX stock pledge for every kid in America
**评分 3.3** ｜ 2026-11-27 ｜ [链接](https://finance.yahoo.com/markets/stocks/articles/musk-makes-18-billion-spacex-053902980.html)

报道称马斯克以 180 亿美元 SpaceX 股票作出面向全美儿童的承诺。

简评：信息有限，原始报道细节未在数据中展开，仅作动向记录，不宜据此推断交易结构。

### Aschenbrenner's Situational Awareness Tells Investors It Lost 65% in 3rd Quarter
**评分 8.7** ｜ 2026-11-29 ｜ [链接](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797)

Situational Awareness 基金向投资者披露第三季度亏损 65%。

简评：与航天无直接关系，但作为 AI 主题基金的大幅回撤，对"AI+航天"叙事下的估值情绪有侧面参考意义。

---

## 今日精讲：Contact Is Not Capture —— 空间非合作捕获的"最后一厘米"

**是什么。** 这是一篇 arXiv 预印本（2611.37278），作者 Zizhe Wang、Jianing Li、Yao Zhu 等 8 人。核心主张一句话：在空间中，机械臂"碰到"目标不等于"抓住"目标。地面抓取有重力与支撑面帮忙，漂浮目标一旦被碰就会获得动量、飘出可达域，抓取窗口在接触瞬间就开始关闭。

**技术亮点。** 论文做了两件事：其一，把"稳定捕获"从"接触成功"中剥离出来，构建了专门的评测基准（benchmark）；其二，提出学习式的稳定捕获方法。这种"先定义什么叫成功、再谈怎么成功"的做法，在空间机器人领域并不常见——以往大量工作用"接触力/接触判定"作为成功标准，掩盖了捕获后目标逃逸的问题。

**解决什么问题。** 在轨服务、碎片清除、燃料加注、非合作目标抵近操作，全都卡在同一个环节：目标不配合、不固定、可能翻滚。抓取失败往往不是"没碰到"，而是"碰到了但推跑了"。这篇工作把这个失效模式显式建模并量化，等于给后续所有方法提供了一个更诚实的考卷。

**未来潜力。** 随着在轨服务从演示走向业务化，捕获可靠性的评测标准会变成刚需——就像自动驾驶需要统一的场景库。若该基准被社区采纳，可能成为空间操作领域的基础设施型工作。对空间攻防语境下的抵近与操控，同样具有方法迁移价值。

**潜在风险。** 其一，基准的仿真保真度决定其价值上限，接触动力学与视觉感知的 sim-to-real 差距是硬伤；其二，评分仅 4.1、无星数，说明当前社区关注度低，能否形成共识存疑；其三，学习式方法在星上算力与认证要求下的可部署性未在摘要中体现。

**与同类对比。** 与本期另一篇地月遥操作装配框架（2611.37248）相比，后者解决的是"人在回路、有时延"的宏观操作架构，前者解决的是"末端接触瞬间"的微观可靠性，二者处于不同层级、可互补。相较常见的"抓取位姿估计"类工作，本文的差异点在于把评价对象从"感知精度"换成了"捕获稳定性"，问题定义更贴近工程失效现实。

---

*本期数据中大量条目（AI 模型、浏览器工具、社会新闻等）与航天无实质关联，已略去。评分与星数均照录原始 JSON，未做调整。*