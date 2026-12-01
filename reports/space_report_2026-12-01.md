# 航天日报 · 2026-12-01

> 数据说明：本期原始数据以 Hacker News 科技社区条目为主，实体标签（ESA/NASA/SpaceX 等）为采集侧标注，多数条目并非严格意义的航天工程动态。以下严格按数据内容归类，对与航天无实质关联的条目做取舍或降权处理，不编造细节。

## TL;DR

1. **FCC 批准 SpaceX 在轨百万级数据中心**，天文学界强烈反对，环境与轨道影响评估缺位。
2. **SpaceX 否认"伊朗利用 Starlink 攻击美军"报道并要求撤稿**，同期另有报道称 Starlink 限速拖累乌军作战。
3. **加拿大 Kepler 完成 4.3 亿美元 D 轮**，定位为 SpaceX 之外唯一商业空间中继服务商。
4. **NASA JPL 控制权之争**见诸报端，机构治理与项目管理走向受关注。
5. **NASA Harmony CI/CD 工具发布 v1.0.0**，航天软件工程流水线持续工具化。

---

## 卫星与星座

### FCC 批准 SpaceX 百万级在轨数据中心，天文学家不满 ⭐— · 评分 8.1 · 2026-11-28
FCC 批准 SpaceX 在轨部署百万级数据中心的计划，天文学家对此表示失望。
- **简评**：监管放行与科学界担忧正面碰撞，是本周期最具争议的星座政策事件。
- **深入**：该批准把"在轨算力"从概念推向频谱/许可层面的实操，但报道仅覆盖审批结论与反对声音，未给出功率预算、热控方案、轨道壳层分配与再入处置细节。百万量级平台若成立，将同时冲击暗夜天文观测、轨道碎片管理与大气再入铝氧化物沉积评估三条红线；而现有环境评估框架对"在轨数据中心"这一新品类几乎空白。后续关键观察点：ITU 频轨协调、分阶段部署节奏、以及天文界是否提起行政复审。
- 链接：https://www.washingtonpost.com/technology/2026/11/26/fcc-approves-1-million-spacex-data-centers-space-astronomers-are-dismayed/

### SpaceX 拟发射百万卫星，环境影响"几乎未评估" · 评分 3.5 · 2026-11-28
评论文章指出 SpaceX 百万卫星计划的环境影响尚未得到充分评估。
- **简评**：与上条互为印证，聚焦评估缺位而非审批结果本身。
- 链接：https://theconversation.com/spacex-plans-to-launch-a-million-new-satellites-but-their-environmental-impact-has-barely-been-assessed-297767

### 对"在轨数据中心"的质疑声（两篇） · 评分 6.0 / 5.1 · 2026-11-29 / 11-30
两篇评论文章分别质疑 FCC 放行逻辑与"太空数据中心"的经济技术可行性。
- **简评**：观点类内容，技术论据有限，但反映了社区对该路线的普遍怀疑。
- 链接：https://emeraldbook.org/news/nov-2726/ ；https://karlbode.com/elon-musk-space-data-centers-are-a-bunch-of-bullshit/

### 加拿大 Kepler 完成 4.3 亿美元 D 轮 ⭐— · 评分 4.0 · 2026-11-30
Kepler 融资 4.3 亿美元，被称为 SpaceX 之外唯一的商业空间中继服务商。
- **简评**：空间中继（数据回传）赛道出现明确第二极，商业价值高于其社区热度。
- 链接：https://betakit.com/keplers-430-million-usd-series-d-launches-canadian-space-tech-into-a-new-orbit/

---

## 空间攻防

### SpaceX 否认"伊朗用 Starlink 攻击美军"，要求撤稿 · 评分 8.1 · 2026-11-29
SpaceX 否认有关伊朗利用 Starlink 针对美军的报道，并要求相关媒体撤回。
- **简评**：商业星座被卷入军事叙事后的典型公关与事实之争，政策意味强于技术意味。
- 链接：https://www.cnbc.com/2026/11/29/elon-musk-spacex-starlink-iran-us-military.html

### 报道称伊朗利用 Starlink 对美实施攻击 · 评分 7.5 · 2026-11-28
《华盛顿邮报》报道称伊朗借助 Starlink 系统对美方目标实施攻击。
- **简评**：与上条为同一事件的对立叙事，注意交叉核对，勿单方面采信。
- 链接：https://www.washingtonpost.com/national-security/2026/11/28/iran-used-elon-musks-starlink-internet-satellite-system-attack-us/

### Starlink 限速迫使乌克兰"踩着刹车作战" · 评分 4.0 · 2026-11-29
报道称 Starlink 的服务限制影响乌军作战效能。
- **简评**：商业星座服务条款即战力变量，体现"接入权"作为作战要素的现实约束。
- 链接：https://www.wsj.com/world/how-starlink-limits-force-ukraine-to-fight-with-the-brakes-on-3fd1d605

### 无人机群袭扰英国 RAF Lakenheath 美军基地 · 评分 2.9 · 2026-11-30
报道称 11 月有无人机群在萨福克郡 RAF Lakenheath 美军基地上空活动。
- **简评**：反无人机/基地防护议题，属低空防御范畴，与轨道段攻防关联有限。
- 链接：https://www.theguardian.com/uk-news/2026/nov/28/drones-us-army-base-raf-lakenheath-suffolk-november

### 加拿大检测到 AI 赋能的网络入侵 · 评分 2.5 · 2026-12-01
加拿大方面称检测到与 AI 赋能行为体相关的未授权网络活动，或临时下线部分公开网站。
- **简评**：AI 驱动的网络攻防态势，与航天系统供应链安全间接相关。
- 链接：https://www.reuters.com/world/canada-detects-unauthorized-network-activity-linked-ai-enabled-actors-2026-12-01/

### Satmux：基于 BBR TCP 复用的机上 Wi-Fi 加速方案 ⭐— · 评分 7.5 · 2026-11-29
开源项目通过 BBR 与 TCP 复用实现约 3.6 倍的机上 Wi-Fi 提速。
- **简评**：航电/机载通信优化，非航天段，但对卫星链路带宽调度有方法借鉴意义。
- 链接：https://github.com/Th0rgal/satmux

---

## 控制与分系统

本期数据中**无**符合"卫星姿轨控 / GNC / 星敏 / 反作用轮"范畴的条目，故省略该分类。

---

## 航天前沿与新方法

### Claude 与作者共同发现一颗矮行星候选体 ⭐— · 评分 9.3 · 2026-11-29
作者撰文讲述借助 Claude 发现一颗矮行星候选体的过程（原文为个人写作，细节以原文为准）。
- **简评**：AI 辅助天文发现的方法学样本，价值在于"人机协作筛查"流程而非单次结果。
- **深入**：此类工作的技术要点通常在于候选体筛选（多夜观测关联、轨道拟合、假阳性排除）中把重复性模式识别交给模型、把判据设定与复核留给人。风险同样明确：模型可能放大确认偏差，候选体需经独立观测与 MPC 编号流程验证方可成立。与同类相比，其意义更接近"AI 作为观测流水线的一环"，而非端到端自动发现。
- 链接：https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate

### NASA Harmony CI/CD 工具 v1.0.0 发布 ⭐— · 评分 7.3 · 2026-11-30
NASA 的 Harmony CI/CD 工具发布 1.0.0，新增发布说明提取 Action、本地测试工作流与自定义 Action 发版工作流。
- **简评**：航天软件研制的工程化基础设施，属"敏捷研制/工具链"范畴的务实进展。
- 链接：https://github.com/nasa/harmony-cicd-tools/releases/tag/v1.0.0

### 蓝细菌可适应模拟火星条件 · 评分 7.8 · 2026-11-29
研究显示蓝细菌在模拟火星环境下生长与脂质代谢发生重塑。
- **简评**：地外生命保障与原位资源利用的基础生物学证据，离工程化仍远。
- 链接：https://bioengineer.org/simulated-martian-conditions-reshape-cyanobacterial-growth-and-lipid-metabolism-for-space-missions/

### 火星 Tharsis 地区地形图 · 评分 4.0 · 2026-11-30
ESA 发布火星 Tharsis 区域地形数据产品。
- **简评**：行星科学数据发布，工程关联度低。
- 链接：https://www.esa.int/da/media/topography-of-tharsis-region-on-mars

### 海王星外疑似类地行星证据 · 评分 3.5 · 2026-11-30
天文学家称在海王星之外的行星搜寻中获得新证据。
- **简评**：观测线索阶段，结论待独立验证。
- 链接：https://www.space.com/astronomy/solar-system/astronomers-uncover-new-evidence-in-the-hunt-for-a-missing-planet-beyond-neptune

### 其他方法学/工具类条目（低相关，简列）
- 多智能体跨机调度框架 Fleetlayer（评分 7.2）：https://fleetlayer.ai/
- 自托管 LLM 硬件选型讨论（评分 7.2）：https://news.ycombinator.com/item?id=50695664
- 代码驱动 AI 插图优于专用图像模型（评分 5.7）：https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
- 卷帘快门多光谱成像方法（评分 5.3）：https://eladorbach.com/writing/rolling-shutter-multispectral/

---

## 商业与融资

### NASA JPL 控制权之争 · 评分 5.3 · 2026-11-28
《洛杉矶时报》报道 NASA 喷气推进实验室的管理控制权之争。
- **简评**：机构治理与项目管理体制议题，对深空任务节奏有潜在影响。
- 链接：https://www.latimes.com/science/story/2026-11-28/race-for-control-of-nasas-jpl-is-on

### Kepler 4.3 亿美元 D 轮
见"卫星与星座"分类，此处不重复计分。

---

## 今日精讲：FCC 放行百万级在轨数据中心

**是什么**：FCC 批准 SpaceX 在轨部署百万量级数据中心的计划，天文学界公开表达不满。这是本周期唯一同时具备"监管落地 + 星座规模跃变 + 跨行业外部性"三重属性的事件。

**技术亮点（基于报道可确证部分）**：把算力设施从地面迁至轨道，理论上可利用连续太阳能与真空散热路径；但报道未披露功率、热控、激光链路与轨道架构细节，技术可行性仍属开放问题。

**解决什么问题**：若成立，可绕开地面数据中心的选址、供电与土地约束，并为在轨数据处理（星上预处理、低时延分发）提供基础设施。

**未来潜力**：一旦形成"在轨算力 + 星间激光骨干"的组合，将改变遥感数据下传范式与星座商业模式；Kepler 同期融资也印证空间中继需求正在被资本定价。

**潜在风险**：轨道壳层拥挤与碎片风险、再入大气金属沉积、暗夜天文观测受损、环境评估框架缺位，以及百万量级部署的资本与工程节奏风险。

**与同类对比**：相较传统通信星座（单星功能单一、寿命短），该计划试图把"数据中心"作为载荷品类引入轨道，监管复杂度与外部性均高一个量级；相较地面超大规模数据中心，其在散热与维护上处于明显劣势，经济性尚未被独立验证。

**编辑判断**：本条评分 8.1、社区热度中等，但政策与产业外溢最强，列为今日精讲。

---

*本期数据中大量条目（如邮箱监管、开发者账号封禁、游戏奖项取消、个人讣告等）与航天工程无实质关联，已按写作要求剔除或仅作低权重列示，未纳入核心分类。*