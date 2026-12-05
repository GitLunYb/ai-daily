# 航天日报 · 2026-12-05

> 数据采集于 2026-12-05。今日数据以密码学安全、空间攻防与 AI 基础设施为主线，纯航天工程类条目偏少，部分分类内容有限，已如实标注。

---

## TL;DR

1. **NSA 发布后量子密码迁移紧急建议**，引发密码学界、加密市场与浏览器厂商连锁反应，ECC P-256 疑似已被攻破。
2. **Nvidia 与 SpaceX 合作将数据中心送入太空**，并发布面向 SpaceX AI 卫星的 "Starmind" 计算平台。
3. **中国被指 10 月进行"卫星武器攻击导弹"试验**，被称为"前所未有的太空试验"。
4. **德国 Isar Aerospace 在历史性首飞后公布超重型火箭计划**，瞄准欧洲首款超重火箭。
5. **Gaia DR4 发布**，覆盖 28 亿天体源的高精度天体测量与时间序列数据。

---

## 空间攻防 Space Defense & Security

### NSA 建议立即向后量子密码迁移 ⭐— · 评分 9.5 · 2026-12-02
美国国家安全局发布新闻稿，建议立即向后量子密码（PQC）迁移以保护国家安全。讨论焦点集中在混合加密方案（多重算法叠加签名/加密）与"前沿 SI 公司"的参与情况。（信息有限，具体技术清单以原文为准）
🔗 https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/

> **深入**：这是本周整个密码学生态震荡的源头。其影响已外溢到加密市场（BTC 跌破 5 万美元）、浏览器厂商（Mozilla 加速 PQC 迁移）与开源工具链（Git/SSH 启用 PQC 后的兼容性问题）。对航天而言，星地链路、测控指令认证、载荷数据加密均依赖公钥体系，迁移窗口直接关系到在轨系统长期安全性。

### 如何解读 NSA 建议 ⭐— · 评分 9.4 · 2026-12-02
Filippo 的分析文章指出，从 NSA 清单中"遗漏"256 位 ECC 可反推其已被经典方法攻破；并点名 P-256 椭圆曲线（通过排除法）与 Ed25519（NIST 规范中唯一的 EdDSA）。
🔗 https://words.filippo.io/nsa-advisory/

> **深入**：该文的价值在于"从沉默中读信息"——NSA 未将 P-256 列入可接受清单，被解读为对其安全性的实质否定。若成立，意味着大量现役卫星测控链路与地面段证书体系需重新评估。这是典型的"政策文本即技术情报"案例。

### AI 是否重新发现了 NSA 自 2015 年已知的密码攻击？ ⭐— · 评分 9.2 · 2026-12-04
文章探讨 AI 是否独立复现了 NSA 早在 2015 年就掌握的某类密码分析方法。（信息有限，具体攻击类型以原文为准）
🔗 https://an.dywa.ng/ecc.html

### AI 赋能攻击的虚构简化叙事 ⭐— · 评分 9.2 · 2026-12-03
Airwars 出品的 AI 杀伤链（AI killchain）交互式叙事，以虚构但简化的方式呈现一次 AI 赋能攻击的全过程。（信息有限）
🔗 https://ai-killchain.airwars.org

### 中国被指以卫星武器攻击地球发射的导弹 ⭐— · 评分 4.3 · 2026-12-04 🆕
路透社报道，据消息源称中国在 10 月的试验中从卫星向一枚地球发射的导弹开火，被称为"前所未有的太空试验"。（政策/军备动向，技术细节未公开，不予展开）
🔗 https://www.reuters.com/world/china/china-fired-satellite-weapon-missile-unprecedented-space-test-sources-say-2026-12-04/

### Nvidia 芯片训练了中国卫星 AI，伊朗用以攻击美国 ⭐— · 评分 3.9 · 2026-12-03
CNBC 报道称 Nvidia 芯片曾用于训练一颗中国卫星的 AI 模型，该能力后被伊朗用于对美攻击。（信息有限，技术链路未披露）
🔗 https://www.cnbc.com/2026/12/03/nvidia-china-iran-satellite-attack.html

### 其他密码学动向（简讯）
- **Schneier：据可靠消息源 ECC P-256 已被攻破**（8.9）🔗 https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html
- **Mozilla 在 NSA 建议后加速 PQC 迁移**（8.6）🔗 https://blog.mozilla.org/en/mozilla/post-quantum-transition/
- **休眠 17 年的四个钱包在 NSA 量子警报后各转移 50 BTC**（8.8）🔗 https://www.coindesk.com/markets/2026/12/03/four-satoshi-era-wallets-move-50-btc-each-after-nearly-17-years
- **CISA/ONCD/NSA 联合声明**（4.4）🔗 https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- **Grover 算法对密码破解的实际影响**（arXiv，5.1）🔗 https://arxiv.org/abs/2612.06234v1

---

## 发射任务 Launch & Mission

### 德国 Isar Aerospace 首飞后瞄准超重型火箭 ⭐— · 评分 8.5 · 2026-12-02
Ars Technica 报道，德国 Isar Aerospace 在完成历史性首飞后，公布欧洲首款超重型火箭计划。（信息有限，运载能力与时间表以原文为准）
🔗 https://arstechnica.com/space/2026/12/germanys-isar-aerospace-unveils-plan-for-europes-first-super-heavy-rocket/

### Gaia DR4：内容与属性 ⭐— · 评分 4.6 · 2026-12-03
Gaia 合作组发布 DR4，包含 28 亿颗亮于 G~23 天体的天体测量、测光、视向速度及天体测量/测光/光谱时间序列数据。
🔗 https://arxiv.org/abs/2612.06191v1

### Gaia 公布 20 亿恒星银河系地图 ⭐— · 评分 4.0 · 2026-12-02
ESA 官方发布 Gaia 覆盖银河系及更远区域的 20 亿恒星地图。（信息有限）
🔗 https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond

### 其他发射任务相关（简讯）
- **Agentic Geometric Perception**（4.6）🔗 https://arxiv.org/abs/2612.06322v1
- **LEO 辅助 UAV-RIS 网络用于灾后 FR3 通信**（4.6）🔗 https://arxiv.org/abs/2612.06062v1
- **长伽马射线暴喷流是否由 MAD 驱动？**（4.6）🔗 https://arxiv.org/abs/2612.06119v1
- **GRB 110213A 双喷流模型**（4.6）🔗 https://arxiv.org/abs/2612.06027v1

---

## 卫星与星座 Satellite & Constellation

### Planet Labs planet-auth-python 2.3.3 发布 ⭐— · 评分 8.6 · 2026-12-03
Planet Labs 发布其 Python 认证库 2.3.3 版本。（信息有限，仅版本发布）
🔗 https://github.com/planetlabs/planet-auth-python/releases/tag/release-2.3.3

### 基于缓存四面体体积几何的快速 GDOP 感知 GNSS/LEO 测量选择 ⭐— · 评分 4.6 · 2026-12-03
针对 GNSS 与新兴 LEO PNT 架构测量冗余问题，提出基于缓存四面体体积几何的快速测量选择方法，降低 GDOP 计算开销。
🔗 https://arxiv.org/abs/2612.06152v1

### 其他卫星与星座相关（简讯）
- **LoopDrive：选择性循环 Transformer 的紧凑端到端自动驾驶**（4.6）🔗 https://arxiv.org/abs/2612.06316v1
- **多电路学习可微噪声模型及其 Fisher 信息可辨识性**（4.6）🔗 https://arxiv.org/abs/2612.06305v1
- **FireAnt：高效端侧智能体手机控制**（4.6）🔗 https://arxiv.org/abs/2612.06285v1
- **人马座矮星系附近最贫金属星团流**（4.6）🔗 https://arxiv.org/abs/2612.06268v1
- **忽视中尺度排放羽流会低估气溶胶-云-气候冷却**（4.6）🔗 https://arxiv.org/abs/2612.06265v1

---

## 控制与分系统 Control & GNC（只卫星）

> 今日该分类下无直接涉及卫星姿轨控/GNC/星敏/反作用轮的条目。以下为数据中归入该分类但主题为通用机器人/视觉/语言的内容，仅作记录，与卫星控制无直接关联。

- **ControlEarth：面向对地观测的可控超高分辨率图像生成**（4.6）——与 EO 数据合成相关，可间接服务于星上/地面图像处理链路验证。🔗 https://arxiv.org/abs/2612.06315v1
- **SuGA：多任务机器人学习的精细梯度对齐**（4.6）🔗 https://arxiv.org/abs/2612.06289v1
- **GlimpseBC：从全局视图示范学习扫视视觉策略**（4.6）🔗 https://arxiv.org/abs/2612.06251v1
- **StyleWarp：相位对齐的步态模型用于风格化速度可控机器人运动**（4.6）🔗 https://arxiv.org/abs/2612.06111v1
- **线性？表示？假设？**（4.6）🔗 https://arxiv.org/abs/2612.06321v1

---

## 航天前沿与新方法 Frontier & Methods

### Tacit：无需校准的静默语音耳机 ⭐— · 评分 9.0 · 2026-12-04 🆕
Stanford 背景团队 Tacit 走出隐身模式，发布无需校准的静默语音（silent speech）耳机，可让用户不发声与设备交互。团队自 2019 年起研究静默语音。
🔗 https://news.ycombinator.com/item?id=50762807

> **深入**：静默语音感知（通过面部肌电/振动等信号解码无声发音）对航天场景有潜在价值——舱内高噪声环境、舱外服通信、以及需要免手操作的载荷操作场景，均对"不说话也能下指令"有刚需。其"无需校准"若成立，可显著降低航天员训练负担。但目前仅为消费级产品发布，航天适用性（抗辐射、EMC、与舱载系统集成）尚待验证。

### 等待哥德尔：自我改进智能体是否"越改越会改"？ ⭐— · 评分 5.1 · 2026-12-03
研究递归自我改进（RSI）反馈回路——系统改进后是否更擅长产生进一步改进，评估 AI 模型参与研发后的自我提升能力。
🔗 https://arxiv.org/abs/2612.06167v1

### 智能体数据策展：编码智能体可训练策略达到特权代码成功率 ⭐— · 评分 5.1 · 2026-12-03
提出用编码智能体训练模仿学习机器人策略，使其在仿真中达到接近"特权代码"（读取真值状态与接触）教师的表现。
🔗 https://arxiv.org/abs/2612.06252v1

### 风格还是签名？AI 编码智能体在 PR 中的 emoji 指纹 ⭐— · 评分 5.1 · 2026-12-03
研究发现 AI 编码智能体在 GitHub PR 描述中的 emoji 使用具有各自特征，可作为识别"哪个智能体所为"的指纹。
🔗 https://arxiv.org/abs/2612.06172v1

### 其他前沿与新方法（简讯）
- **RoboMo：运动跟踪引导的可微世界模型连接人形运动生成与全身动力学**（5.1）🔗 https://arxiv.org/abs/2612.06159v1
- **基于前沿与空间划分的四旋翼高效自主探索**（5.1）🔗 https://arxiv.org/abs/2612.06079v1
- **多台 Sub-L1 监测器研究 CME 与流相互作用区的挑战（2023-11-24 至 12-21 案例）**（5.1）🔗 https://arxiv.org/abs/2612.06018v1
- **最小燃料航天器轨迹设计：考虑控制分配与约束指向剖面**（5.1）——涉及敏感器视轴指向与执行机构分配，属轨迹/指向耦合设计。🔗 https://arxiv.org/abs/2612.05903v1
- **Agentic AI 恋爱诈骗成本测算**（5.1）🔗 https://arxiv.org/abs/2612.06014v1
- **Modelplane 上 Ergo (Day 0)：开箱即用，达 InferenceX 速度**（4.5）🔗 https://modelplane.ai/blog/muse-and-ergo-on-spot-b300
- **物理学家首次观测到光在时间上反向反射**（3.9）🔗 https://www.sciencealert.com/for-the-first-time-physicists-have-observed-light-reflecting-backward-in-time

---

## 商业与融资

### Nvidia 与 SpaceX 合作将数据中心送入太空 ⭐— · 评分 9.4 · 2026-12-02
Next Platform 报道 Nvidia 与 SpaceX 合作，将数据中心部署到太空。（信息有限，架构与部署规模以原文为准）
🔗 https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880

> **深入**：这是"轨道算力"从概念走向工程合作的关键信号。若成立，意味着星上/轨道数据处理从"下传原始数据"转向"在轨推理与预处理"，可大幅降低下行带宽压力，对遥感、SAR、电子侦察等数据密集型载荷影响深远。风险在于散热、辐射加固与供电——轨道数据中心的功率密度与热管理是硬约束。

### Starmind 核心：Nvidia 为 SpaceX AI 卫星发布新计算平台 ⭐— · 评分 4.6 · 2026-12-02
Space.com 报道 Nvidia 发布面向 SpaceX AI 卫星的新计算平台，被称为 Starmind 的"心脏"。（信息有限）
🔗 https://www.space.com/space-exploration/satellites/the-heart-of-starmind-nvidia-announces-new-computing-platform-for-spacex-ai-satellites

### 国有化 SpaceX？ ⭐— · 评分 4.4 · 2026-12-04 🆕
评论文章主张将 SpaceX 国有化。（观点类，信息有限）
🔗 https://www.profgmedia.com/p/nationalize-spacex

### 他创办了俄罗斯首家私营航天公司，如今他的导弹正打向俄罗斯 ⭐— · 评分 3.2 · 2026-12-02
Fast Company 报道俄罗斯流亡企业家 Mikhail Kokorich 与 Destinus 的故事。（信息有限）
🔗 https://www.fastcompany.com/91647790/russian-exile-mikhail-kokorich-destinus-ukraine

---

## 今日精讲：Nvidia × SpaceX 轨道数据中心

**是什么**：Nvidia 与 SpaceX 合作将数据中心送入太空，并配套发布面向 SpaceX AI 卫星的 "Starmind" 计算平台。这是本周唯一同时具备高评分（9.4）、明确商业主体与航天工程落点的条目。

**技术亮点**：把地面 GPU 集群的算力范式迁移到轨道，核心挑战不在算力本身，而在**功率、散热与辐射**三大约束。轨道数据中心必须解决高功率密度下的热排散（真空环境只能靠辐射散热）、单粒子翻转与总剂量效应下的可靠性，以及太阳能供电与峰值负载的匹配。Nvidia 若为此专门设计平台，说明其在芯片级做了功耗与加固取舍。

**解决什么问题**：当前遥感/侦察卫星受限于下行带宽，大量原始数据在轨"看一眼就丢"。在轨推理可实现**数据即处理**——只下传有价值的结果，带宽需求可降一个量级，时延从"过境+下传+地面处理"压缩到"在轨秒级"。

**未来潜力**：若轨道算力成本可控，将催生"算力星座"新业态，与地面云形成互补；对军事航天的意义尤为直接——在轨 AI 可支撑自主目标识别与快速响应。

**潜在风险**：散热与供电的物理天花板、辐射导致的算力降级与寿命缩短、以及发射+维护成本能否摊薄到低于地面数据中心。此外，轨道数据中心天然具备"双用途"属性，可能引发军控与