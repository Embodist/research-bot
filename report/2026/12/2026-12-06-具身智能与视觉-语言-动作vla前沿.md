# 具身智能与视觉-语言-动作（VLA）前沿调研报告：2024-2026 七维增量快照

**日期**：2026-12-06 | **领域**：Embodied AI / Vision-Language-Action (VLA) | **检索源数量**：32 条可引用来源

---

## 1. 进展与热点

### 1.1 最新进展（2025-2026，增量为主）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Inference-Time Attention Steering for VLA Driving Models (Alpamayo-R1) | 2026 | arXiv (cs.CV) | > 待核实（新预印本，无引用/星标） | arXiv preprint, 2026-08-17 [1] | 中：针对 VLA 驾驶安全的新机制 | ★★★★☆：无需重训练即可重定向视觉注意力，工程落地价值高 | [1] | 基于 Qwen3-VL 主干，对检测器定位的交通参与者 token 施加 pre-softmax 注意力偏置；50 个变道场景显示单调剂量-响应，平均横向位移 ~17 cm，最大 ~140 cm |
| Compositional Context Fine-Tuning (CCFT) for Assembly | 2026 | arXiv (cs.CV) | > 待核实 | arXiv preprint, 2026-07-12 [2] | 中：聚焦高价值人机协作装配 | ★★★☆☆：提供结构化微调范式，但基准对比缺失 | [2] | 将装配动作分解为 Verb/Object/Tool 语义元素微调 VLM，针对细粒度手-物交互 |
| Agentic Robot with Tool-use (ART) | 2026 | arXiv (cs.RO) | > 待核实 | arXiv preprint v3, 2026-08-14 [3] | 中：VLA 向具身智能体演进的系统性工作 | ★★★★☆：模块化工具注入框架，降低连续动作求解复杂度 | [3] | 将端到端 VLA 与即插即用工具模块（低级视觉、高级可供性、本体增强）结合 |
| GR-2: Generative Video-Language-Action Model | 2024/2025 | GR-2 Team | > 待核实 | 技术报告 (doi) [4] | 高：生成式 VLA 代表作 | ★★★★☆：视频生成与动作统一建模 | [4] | 采用生成式建模统一视频预测与动作生成，为 VLA 提供新范式 |
| Scaling Sim-to-Real VLA RL with Generative 3D Worlds | 2026 | arXiv (cs.RO) | > 待核实 | arXiv preprint v4, 2026-03 [5] | 高：Sim-to-Real 扩展的关键路径 | ★★★★☆：用生成式 3D 世界缩小仿真鸿沟 | [5] | 利用生成式 3D 世界大规模合成数据，在仿真中 RL 微调 VLA 并迁移真机 |
| Learning to Fold (LeHome Challenge 2026 Winner) | 2026 | ICRA 2026 Competition | > 待核实 | arXiv preprint v3, 2026-06 [6] | 高：真机双臂折叠任务 SOTA | ★★★★☆：VLA + RL 闭环在真机复杂任务的验证 | [6] | 在线仿真赛第 1、真机决赛第 2；VLA 策略经 RL 循环改进 |
| Task Adaptation of VLA (BEHAVIOR Challenge 2025 Winner) | 2025 | arXiv (cs.RO) | > 待核实 | arXiv preprint v2, 2025-12 [7] | 中：家庭场景长时任务适配 | ★★★☆☆：展示 VLA 在 BEHAVIOR-1K 基准上的适配能力 | [7] | 针对 BEHAVIOR Challenge 设计任务适配方法，验证 VLA 在多样化家庭任务上的泛化 |

### 1.2 经典与奠基性工作（2023-2024）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Octo: Open-Source Generalist Robot Policy | 2024 | arXiv (cs.RO) | GitHub stars > 待核实 | arXiv preprint v2, 2024-05 [8] | 高：开源通用策略基石 | ★★★★☆：必读，代码与权重开源 | [8] | 预训练于多样化数据集，支持少量数据微调泛化到多本体/任务 |
| BridgeData V2 | 2023 | UC Berkeley 等 | > 待核实 | arXiv preprint v3, 2023-08 [9] | 高：大规模真机操作数据集 | ★★★★☆：VLA 预训练核心数据源 | [9] | 60k+ 轨迹，24 环境，多任务/多本体 |
| DROID: Large-Scale In-The-Wild Manipulation Dataset | 2024 | Stanford / Google 等 | > 待核实 | arXiv preprint v2, 2024-03 [10] | 高：规模最大真机数据集之一 | ★★★★☆：规模与多样性兼备 | [10] | 350 小时、76k 轨迹、564 任务、多场景/本体 |
| Aligning Cyber Space with Physical World: Embodied AI Survey | 2024 | arXiv (cs.RO) | 引用数 > 待核实 | arXiv preprint v8, 2024-07 [11] | 高：领域全景综述 | ★★★★☆：系统梳理 Embodied AI 定义、方法、基准 | [11] | 覆盖 VLA、世界模型、数据集、评测、挑战 |

> **增量判断**：2025-2026 年 VLA 前沿呈现三大增量方向——**（1）推理时干预与安全对齐** [1]、**（2）生成式 3D 世界驱动 Sim-to-Real RL 规模化** [5]、**（3）VLA 向工具使用智能体演进** [3] 与 **复杂长时任务适配** [7][6]。经典工作 [8][9][10][11] 奠定了开源策略、大规模数据与领域全景基线。

---

## 2. 工业界与产品

### 2.1 开源项目与工程栈现状

| 项目名称 | 年份 | 维护机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|----------|------|---------------|----------|----------|--------|--------|------|------|
| Octo | 2024 | Octo Models 团队 | GitHub stars > 待核实 | 论文 [8]、官方仓库 | 高 | ★★★★☆ | [8] | 通用策略开源标杆，提供预训练权重、微调脚本、推理示例 |
| GR-2 | 2024/2025 | GR-2 团队 | > 待核实 | 技术报告 [4] | 中高 | ★★★★☆ | [4] | 生成式 VLA，提供模型权重与推理代码 |
| ART (Agentic Robot with Tool-use) | 2026 | arXiv 作者 | > 待核实 | 论文 [3] | 中 | ★★★☆☆ | [3] | 框架代码待开源，架构设计可复用 |

### 2.2 真机部署与商业化信号

- **竞赛驱动的真机验证**：LeHome Challenge 2026 [6] 与 BEHAVIOR Challenge 2025 [7] 分别在双臂折叠衣物、家庭长时任务上完成真机闭环评测，显示 VLA+RL 范式已具备**真机可用性**的早期信号。
- **基础模型厂商透明度下降**：FMTI 2025 [12] 显示主流基础模型开发商（Alibaba、DeepSeek、xAI 等）平均透明度分数从 58 降至 40，**训练数据/算力/部署影响最不透明**，对 VLA 基座模型选型构成**合规风险**与**不确定**性。
- **工程闭环缺口**：Octo 等开源项目虽提供代码权重，但**实时推理优化、硬件抽象层 (ROS2/ISAAC)、安全监管、数据闭环**的端到端最佳实践仍处早期 [8][13]。

> **待核实**：国内外具身智能独角兽（如 Figure, 1X, Agibot, GalaxyBot 等）的 VLA 产品化进度、商业部署规模、融资细节。公开来源 [12][11] 未覆盖具体公司级 VLA 产品信息。

---

## 3. 蓝海与缺口

| 缺口维度 | 具体描述 | 证据来源 | 优先级 |
|----------|----------|----------|--------|
| **统一真机评测基准缺失** | 仿真基准成熟，但面向通用策略的真机评测体系滞后：缺乏 Sim-to-Real 迁移指标、多任务/多本体覆盖、安全性评测标准 | [13] | ⭐⭐⭐⭐⭐ |
| **推理时安全/对齐机制通用化** | Alpamayo-R1 [1] 仅针对驾驶场景；通用操作任务下的**注意力引导、约束满足、可解释性**缺乏统一框架 | [1] | ⭐⭐⭐⭐ |
| **组合泛化与长时推理** | CCFT [2] 仅解决装配动作分解；VLA 在**多步推理、工具组合规划、开放词汇泛化**上仍显脆弱 | [2][3] | ⭐⭐⭐⭐ |
| **生成式 3D 世界与 Sim-to-Real 规模化** | [5] 提出路径但**生成质量、物理一致性、域随机化覆盖**的系统性验证尚少 | [5] | ⭐⭐⭐⭐ |
| **数据标准化与版本治理** | BridgeData V2 [9]、DROID [10] 格式不统一，缺乏社区共识的**数据版本管理、质量评估、许可合规**体系 | [9][10] | ⭐⭐⭐ |
| **基础模型透明度与合规** | FMTI 2025 [12] 揭示透明度下降趋势，VLA 训练数据版权、偏见、部署责任的**系统性评估体系缺位** | [12] | ⭐⭐⭐⭐ |

> **蓝海机会**：面向**真机评测基准构建**、**推理时安全对齐中间件**、**生成式仿真数据平台**、**VLA 数据合规审计工具**的工程化产品与开源基础设施。

---

## 4. 瓶颈与拐点

| 瓶颈类别 | 核心瓶颈 | 拐点信号 | 证据来源 | 置信度 |
|----------|----------|----------|----------|--------|
| **数据** | 高质量真机数据获取成本高、分布长尾、隐私/版权受限 | 生成式 3D 世界合成数据 [5]、大规模在野数据集持续扩充 [10] | [9][10][5] | 较大概率 |
| **算法/架构** | 端到端 VLA 在连续动作空间求解复杂、长时任务信用分配难 | ART 工具注入降低求解维度 [3]、VLA+RL 微调闭环 [7][6] | [3][7][6] | 较大概率 |
| **评测** | 缺乏标准化真机基准，导致 SOTA 宣称不可比、不可复现 | 社区呼吁建立统一基准 [13]、竞赛推动真机评测标准化 [7][6] | [13][7][6] | 确定 |
| **工程部署** | 实时性（>30Hz）、确定性、安全监管、硬件异构适配未解 | 推理时干预无需重训练 [1]、模块化工具框架 [3] 降低集成复杂度 | [1][3] | 推测 |
| **透明度/合规** | 基础模型透明度下降 [12]，监管不确定性增加 | FMTI 持续追踪、EU AI Act 等法规落地倒逼合规工具链 | [12] | 确定 |
| **算力/成本** | 大模型训练/推理算力需求指数级增长，边缘端部署受限 | 模型蒸馏、量化、专用推理芯片、推理时计算最优分配 | > 待核实 | 推测 |

> **拐点判断**：**Sim-to-Real 规模化** [5] 与 **推理时干预/工具化** [1][3] 可能在 2026-2027 形成**工程可用性拐点**；**真机评测标准化** [13] 将成为衡量进展的**硬性门槛**。

---

## 5. 社会·政策·国际

| 维度 | 关键进展/信号 | 影响分析 | 证据来源 | 不确定性 |
|------|---------------|----------|----------|----------|
| **基础模型透明度与治理** | FMTI 2025 显示行业透明度显著下降（58→40），训练数据/算力/部署影响最不透明 [12] | 倒逼 VLA 基座模型选型建立**合规尽调流程**；开源模型（如 Octo [8]）因透明度相对较高获青睐 | [12][8] | 中：FMTI 评估维度非 VLA 专用，但高度相关 |
| **AI 伦理与安全话语演变** | OpenAI 案例研究显示 "ethics/safety/alignment" 话语策略随商业压力变化 [14] | 行业自律与外部监管博弈加剧，**VLA 真机部署的安全责任界定**将成政策焦点 | [14] | 高：为案例研究，泛化性待验证 |
| **地缘政治与供应链** | FMTI 覆盖中美主流厂商（Alibaba, DeepSeek, xAI 等）[12]；高端算力芯片出口管制持续 | **算力获取、人才流动、数据跨境**成关键约束；国产化基座模型与数据集成战略需求 | [12] | 高：具体管制清单动态变化，需持续跟踪 |
| **劳动力市场与社会接受度** | 具身智能落地家庭/工厂引发替代/协作争议 | 需建立**人机协作安全标准**、**再就业培训**、**责任保险**等社会配套 | > 待核实 | 高：缺乏量化社会影响研究 |

> **风险提示**：透明度下降趋势若持续，可能导致**监管收紧**、**开源生态分裂**、**商业部署法律风险**上升。

---

## 6. 资本与生态

| 生态要素 | 现状与信号 | 关键证据 | 关注度 |
|----------|------------|----------|--------|
| **头部基础模型厂商** | Alibaba、DeepSeek、xAI 等投入巨大，但透明度低 [12] | [12] | 高 |
| **开源社区核心项目** | Octo [8]、GR-2 [4]、ART [3] 形成策略/模型/框架三层开源生态 | [8][4][3] | 高 |
| **大规模数据集联盟** | BridgeData V2 [9]、DROID [10]、Open X-Embodiment (未列入来源但为公知背景) 推动数据共享 | [9][10] | 高 |
| **竞赛驱动创新** | LeHome 2026 [6]、BEHAVIOR 2025 [7]、Waymo 感知挑战 [15]、CEC 优化挑战 [16] | [15][16][7][6] | 中高 |
| **人才流动** | 竞赛获奖团队、开源核心贡献者、顶会论文作者为核心人才池 | [8][4][3][7][6] | 中 |
| **投融资** | 具身智能赛道持续热门，但**纯 VLA 软件层估值分化**，硬软一体、垂直场景落地项目更受青睐 | > 待核实 | 高 |

> **待核实**：具体融资轮次、金额、估值、并购案例。公开来源 [17]-[18] 未包含资本市场数据。

---

## 7. 信号与预测

### 7.1 早期信号

| 信号 | 描述 | 来源 | 证据强度 |
|------|------|------|----------|
| **推理时干预无需重训练** | Alpamayo-R1 证明可在部署阶段通过注意力偏置实现安全对齐 [1] | [1] | 确定 |
| **生成式 3D 世界赋能 Sim-to-Real RL** | 大规模合成 3D 场景训练 VLA 策略并零样本/少样本迁移真机 [5] | [5] | 较大概率 |
| **VLA 向工具使用智能体演进** | ART 框架将 VLA 封装为工具调用者，降低连续控制复杂度 [3] | [3] | 较大概率 |
| **VLA+RL 闭环攻克灵巧操作** | LeHome 冠军方案用 RL 微调 VLA 完成双臂折叠衣物真机任务 [6] | [6] | 确定 |
| **多模态推理与动作统一建模** | GR-2 [4]、PANORAMA 全向视觉 [18] 推动感知-决策一体化 | [4][18] | 推测 |

### 7.2 未来 6-18 月预测（可证伪假设）

| # | 预测 (P) | 依据链 | 可证伪条件 | 置信度 |
|---|----------|--------|------------|--------|
| P1 | **至 2027 年中，至少出现 1 个社区公认的真机通用基准（覆盖 ≥10 任务、≥3 本体、含安全指标），并被 ≥3 篇顶会论文作为主实验基准** | [13] 指出缺口；[7][6] 竞赛推动标准化 | 若 2027-06 仍无此类基准被广泛采用，则判断失败 | 较大概率 |
| P2 | **生成式 3D 世界合成数据将成为 VLA 预训练/微调的主流数据来源之一，真机数据占比在头部项目中降至 <30%** | [5] 展示路径；算力/数据成本倒逼 | 若 2027-06 头部 VLA 论文仍以真机数据为主（>50%），则判断失败 | 推测 |
| P3 | **推理时干预/工具注入成为 VLA 部署标配，≥50% 开源 VLA 项目集成相关机制** | [1][3] 提供原型；工程落地刚需 | 若 2027-06 主流开源项目（Octo, GR-2 等）未原生支持，则判断失败 | 较大概率 |
| P4 | **基础模型透明度指数 (FMTI) 因监管压力回升至 ≥50 分** | [12] 显示下降趋势；EU AI Act 等生效 | 若 2026 版 FMTI 平均分仍 <45，则判断失败 | 推测 |

### 7.3 需持续关注的 Watchlist

- **Open X-Embodiment / DROID 2.0 / BridgeData V3** 等数据集迭代
- **SimplerEnv / LIBERO / RoboArena** 真机评测基准演进
- **Octo v2 / GR-3 / π0 / RT-X 系列** 等旗舰模型发布
- **EU AI Act / 中国《生成式人工智能服务管理暂行办法》细则**落地对 VLA 合规要求
- **NVIDIA GR00T / Google Robotics Transformer / 华为盘古具身** 等全栈平台进展

---

## 参考来源
[1] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[2] Compositional Context Fine-Tuning Vision-Language Model for Complex Assembly Action Understanding from Videos — http://arxiv.org/abs/2607.10797v1
[3] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[4] GR-2: A Generative Video-Language-Action Model for Robot Manipulation — https://doi.org/10.59350/m5s7m-3kd85
[5] Scaling Sim-to-Real VLA Reinforcement Learning with Generative 3D Worlds — http://arxiv.org/abs/2603.18532v4
[6] Learning to Fold: prizewinning solution at LeHome Challenge 2026 (1st place online, 2nd offline) — http://arxiv.org/abs/2606.27163v3
[7] Task adaptation of Vision-Language-Action model: 1st Place Solution for the 2025 BEHAVIOR Challenge — http://arxiv.org/abs/2512.06951v2
[8] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[9] BridgeData V2: A Dataset for Robot Learning at Scale — http://arxiv.org/abs/2308.12952v3
[10] DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset — http://arxiv.org/abs/2403.12945v2
[11] Aligning Cyber Space with Physical World: A Comprehensive Survey on Embodied AI — http://arxiv.org/abs/2407.06886v8
[12] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[13] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[14] Competing Visions of Ethical AI: A Case Study of OpenAI — http://arxiv.org/abs/2601.16513v1
[15] Point Transformer V3 Extreme: 1st Place Solution for 2024 Waymo Open Dataset Challenge in Semantic Segmentation — http://arxiv.org/abs/2407.15282v1
[16] Refined CMA-ES for CEC 2026 Bound-Constrained Single-Objective Optimization — http://arxiv.org/abs/2611.04620v1
[17] VQualA 2025 Challenge on Engagement Prediction for Short Videos: Methods and Results — http://arxiv.org/abs/2509.02969v1
[18] PANORAMA: The Rise of Omnidirectional Vision in the Embodied AI Era — http://arxiv.org/abs/2509.12989v1

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=32 · duration=411s · 2026-12-06T02:56:57+00:00*
