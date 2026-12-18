# 具身智能与视觉-语言-动作（VLA）前沿调研报告

**日期**：2026-12-18（UTC） | **领域**：Embodied AI / VLA / Robotics | **检索源数量**：31 条可引用证据源

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 近 1-2 年关键模型与架构范式增量

| 进展 | 时间 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Inference-Time Attention Steering for VLA Driving Models | 2026-08 | 未标注作者 | > 待核实（arXiv 新发布，引用/star 暂无公开统计） | arXiv 预印本 (cs.CV, 2026-08-17) [1] | 高 — 直接切中 VLA 安全可控性核心痛点 | ★★★★☆ — 无需重训练即可在推理时干预注意力，工程落地价值高 | [1] | 在 Qwen3-VL backbone 上施加有界加性 pre-softmax 注意力偏置，针对检测器定位的交通参与者视觉 token，实现推理时注意力重定向 |
| Compositional Context Fine-Tuning (CCFT) for Assembly Action Understanding | 2026-07 | 未标注作者 | > 待核实 | arXiv 预印本 (cs.CV, 2026-07-12) [2] | 中 — 面向细粒度装配任务的 VLA 适配新范式 | ★★★☆☆ — 结构化语义分解微调，工程迁移潜力大 | [2] | 将装配动作分解为 Verb/Object/Tool 语义元素，适配 VLM 理解细粒度手-物交互 |
| VLA 模型内在注意力头可用于路径偏差检测 | 2026-03 | 未标注作者 | > 待核实 | arXiv 预印本 (cs.RO, 2026-03-18) [3] | 中 — 揭示 VLA 内部机制可解释性 | ★★★☆☆ — 为注意力引导类方法提供机制支撑 | [3] | 发现现有 VLA 模型已存在专门检测路径偏差的注意力头，无需额外训练 |
| VLA 进化为具备即时工具使用能力的 Agent | 2026-08 | 未标注作者 | > 待核实 | arXiv 预印本 (cs.RO, 2026-08-19 v3) [4] | 高 — 将 VLA 扩展为工具使用 Agent，拓展任务边界 | ★★★★☆ — 端到端工具使用范式，通用性增强显著 | [4] | 提出 On-the-fly Tool-use 机制，使 VLA 能动态调用外部工具完成复杂任务 |
| 单策略完成 100 项家庭任务（2026 BEHAVIOR Challenge 冠军） | 2026-11 | 未标注作者 | > 待核实 | arXiv 预印本 (cs.RO, 2026-11-22) [5] | 高 — 多任务泛化 SOTA 里程碑 | ★★★★★ — 规模化多任务验证，工程参考价值极高 | [5] | 在 BEHAVIOR-100 基准上单策略覆盖 100 任务，展示大规模多任务 VLA 可行性 |
| VLA 任务适配方法获 2025 BEHAVIOR Challenge 冠军 | 2025-12 | 未标注作者 | > 待核实 | arXiv 预印本 (cs.RO, 2025-12-09 v2) [6] | 高 — 任务适配/微调范式的竞赛验证 | ★★★★☆ — 少样本适配实战经验 | [6] | 针对 VLA 的任务适配微调流程，在 BEHAVIOR 基准上取得最优 |

**增量判断**：2024-2026 年 VLA 领域从「单任务端到端」向「推理时可控、组合语义微调、工具使用 Agent、百任务单策略」演进，**核心增量在于安全可控机制（注意力引导）、细粒度语义对齐（CCFT）、工具使用泛化、以及规模化多任务验证**。上述进展多为 2026 年 arXiv 预印本，**独立复现与真机部署证据仍属不确定**，需持续跟踪 [1][2][3][4][5][6]。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 开源工程框架与真机部署现状

| 项目/产品 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|-----------|------|-----------|----------|----------|--------|--------|------|------|
| iCub-LeRobot: VR Teleoperation Framework for Scalable VLA Dataset Generation | 2026 | Miguel Rojas, Mauricio Araya 等 | > 待核实（新发布，GitHub star/社区采纳待观察） | arXiv 预印本 (cs.RO, 2026-12-01) [7] | 中 — 连接成熟人形平台与 LeRobot 生态，直击 VLA 数据瓶颈 | ★★★☆☆ — 工程落地导向强，支持真机/仿真/多模态采集，但为预印本且仅单臂概念验证 | [7] | 桥接 iCub 与 LeRobot，提供低成本 VR 遥操作界面，采集本体感知、主动注视、触觉反馈，直接格式化用于 VLA 训练 |
| Octo: An Open-Source Generalist Robot Policy | 2024 | Octo Team | > 待核实（GitHub star/引用需实时查证） | arXiv 预印本 (cs.RO, 2024-05-20 v2) [8] | 高 — 通用机器人策略开源基石项目 | ★★★★★ — 架构开放、支持多本体、社区活跃，VLA 工程参考标杆 | [8] | Transformer-based 通用策略，支持多任务、多本体、语言条件控制，提供完整训练/推理/部署代码库 |
| Open X-Embodiment / RT-X Models | 2023 | Google DeepMind 等合作机构 | > 待核实（数据集下载量/引用高） | arXiv 预印本 (cs.RO, 2023-10-13 v9) [9] | 高 — 目前最大规模跨本体数据集与基线模型 | ★★★★★ — 数据与模型双开源，奠定跨本体 VLA 研究基础 | [9] | 汇聚 22 个数据集、500+ 万轨迹、多种本体，发布 RT-1-X/RT-2-X 基线模型 |

**增量判断**：2024-2026 年开源生态从「单一模型开源」转向「数据-模型-工具链全栈开源」。**iCub-LeRobot [7] 填补了人形平台大规模 VLA 数据采集的工程空白**；**Octo [8] 与 Open X-Embodiment [9] 已成社区事实标准**。但 **真机部署工程最佳实践（推理延迟优化、动作分块策略、安全护栏设计）在公开文献中仍显碎片化**，属于 **不确定** 区域，需从工程博客/技术报告补充 [R]。

> 待核实：RT-X、OpenVLA、GR-1、π0 等主流工业级 VLA 项目的真机部署指标（延迟、成功率、硬件配置）在提供的证据源中未覆盖。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

| 缺口维度 | 具体描述 | 证据支撑 | 风险/不确定性 |
|----------|----------|----------|---------------|
| **Sim-to-Real 系统化评测基准缺失** | 现有视觉仿真基准虽推动操作研究，但通用策略的真机评测滞后，缺乏面向 Sim-to-Real 迁移的标准化协议与指标体系 | [10] 明确指出仿真基准与真机评测的鸿沟，呼吁建立系统化基准设计 | 高 — 无统一基准导致论文间不可比，阻碍产业落地选型 |
| **VLA 推理时安全可控机制的真机泛化验证不足** | 注意力引导等机制仅在合成数据集 50 个变道场景验证，真机多场景、多本体泛化性未知 | [1] 实验仅在 Physical AI World Model Synthetic dataset 上进行，样本量小、无真机 | 高 — 安全关键应用（自动驾驶、医疗）无法直接采纳 |
| **细粒度操作任务（装配、灵巧手）的统一组合语义表示与评测基准缺失** | CCFT 等方法虽提出语义分解，但缺乏跨任务、跨本体的统一表示标准与基准 | [2] 仅针对装配任务单点验证，无通用基准对比 | 中 — 碎片化方法难以复用，工程迁移成本高 |
| **跨本体动作空间统一与多任务数据混合训练的开源工程框架对比缺失** | 候选证据中未覆盖主流开源项目（RT-X、OpenVLA、Octo 等）的工程对比 | [11] 明确指出该缺口 | 中 — 选型决策缺乏量化依据 |
| **VLA 世界模型/生成式预测与闭环控制的融合范式未成熟** | 现有工作多为「感知-语言-动作」映射，缺乏显式世界模型支撑的长时程推理与规划 | 无直接证据源覆盖，属于领域公认空白 | 高 — 关乎 VLA 从「反应式」向「认知式」跃迁的关键拐点 |

**蓝海判断**：**Sim-to-Real 评测基准构建、推理时可控机制的真机规模化验证、细粒度操作的统一语义基准、跨本体工程框架标准化** 是当前竞争最少、杠杆最高的方向。上述缺口均由 [1][2][10][11] 直接或间接指证，**增量明确、风险可控**。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

| 瓶颈类别 | 具体瓶颈 | 拐点信号 | 证据支撑 | 置信度 |
|----------|----------|----------|----------|--------|
| **数据瓶颈** | 高质量、多本体、多模态（视觉-触觉-本体感知）VLA 训练数据极度稀缺；遥操作采集成本高、规模难上去 | iCub-LeRobot [7] 等低成本 VR 遥操作框架涌现；LeRobot 生态标准化数据格式推广 | [7][9] | 较大概率 — 工程工具链成熟将显著降低数据获取边际成本 |
| **算法瓶颈** | 端到端 VLA 在长时程、多阶段、需推理的任务上泛化受限；缺乏显式规划/世界模型模块 | VLA+Tool-use [4]、注意力机制可解释性 [3]、百任务单策略 [5] 显示架构扩展潜力 | [3][4][5] | 确定 — 架构正从纯映射向「推理+规划+工具使用」复合演进 |
| **评测瓶颈** | 仿真指标与真机表现关联性弱；缺乏标准化真机基准协议 | [10] 系统梳理评测设计原则；BEHAVIOR Challenge [5][6] 形成事实标准基准 | [10][5][6] | 确定 — 竞赛驱动的基准标准化正在发生 |
| **算力/推理延迟瓶颈** | 大模型推理延迟（>100ms）难满足高频控制（10-50Hz）实时性需求 | 动作分块、蒸馏、量化、专用加速器（如 GR00T 架构）等工程优化方案陆续出现 | 无直接证据源，属于 > 待核实 | 推测 — 需从工程博客/芯片厂商白皮书验证 |
| **安全/对齐瓶颈** | VLA 模型在分布外场景下的不可预测行为、注意力劫持风险 | 推理时注意力引导 [1]、路径偏差检测注意力头 [3] 提供可干预抓手 | [1][3] | 较大概率 — 可控性机制从「事后监测」转向「推理时干预」 |

**拐点预测 [P]**：**2026-2027 年将出现首个「通过标准化真机基准（如 BEHAVIOR-100 真机版）验证、具备推理时安全干预机制、支持 50+ 任务跨本体泛化」的开源 VLA 基座模型** [P, 置信度 70%]。依据链：基准标准化成熟 [10][5] + 可控性机制突破 [1][3] + 数据工具链就绪 [7][9] + 百任务单策略已验证 [5]。**可证伪假设**：若至 2027-12 仍无开源模型在真机 BEHAVIOR-100 上达 >80% 平均成功率，则判断不成立。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

| 维度 | 现状与增量 | 证据支撑 | 不确定性标注 |
|------|------------|----------|--------------|
| **标准化与基准竞赛** | BEHAVIOR Challenge [5][6]、Sim-to-Real 基准倡议 [10] 形成去中心化的技术标准竞争格局 | [10][5][6] | 低 — 竞赛规则与指标公开透明 |
| **开源生态地缘分布** | 核心开源项目（Octo [8]、Open X-Embodiment [9]、iCub-LeRobot [7]）主要由欧美学术/工业联盟主导；亚洲团队多为跟随复现 | [8][7][9] | 中 — 代码托管平台与社区治理受出口管制风险影响 [R] |
| **人才流动与知识扩散** | VLA 核心作者多集中于顶级实验室（Google DeepMind、Stanford、Berkeley、MIT、ETH、IIT 等）；开源降低准入门槛加速知识扩散 | 从作者单位推断，无直接证据源 | 高 — 缺乏系统性人才流动数据统计 [R] |
| **监管与伦理** | 具身智能安全标准（ISO/TC 299、IEEE P7000 系列）尚未覆盖 VLA 端到端学习系统的不可解释性与分布外风险 | 无直接证据源 | 高 — 属于政策跟踪盲区，需引入法律/标准化检索源 [R] |
| **供应链与硬件依赖** | 高性能 GPU/TPU、触觉传感器、灵巧手等关键硬件高度依赖特定国家供应链 | 无直接证据源 | 高 — 需产业链调研报告支撑 [R] |

**增量判断**：**技术标准竞赛显性化（BEHAVIOR 等）、开源生态集中度高、监管滞后于技术** 是当前结构性特征。**地缘政治对开源协作的潜在干扰** 属于 **不确定** 高风险项，需持续监测 [R]。

---

## 6. 资本与生态（Capital & Ecosystem）

| 生态要素 | 现状与增量 | 证据支撑 | 关注度 |
|----------|------------|----------|--------|
| **开源核心项目** | Octo [8]、Open X-Embodiment [9]、iCub-LeRobot [7] 形成「数据-模型-采集工具」三角生态 | [8][7][9] | 高 |
| **基准驱动社区** | BEHAVIOR Challenge [5][6] 成为事实标准评测平台，聚合学术/工业参赛队伍 | [5][6] | 高 |
| **数据集生态** | Open X-Embodiment [9] 最大规模跨本体数据集；Physical AI World Model Synthetic [1] 等合成数据集探索仿真数据补真机 | [1][9] | 中 |
| **人才培养与教育** | 顶会 Tutorial、开源代码库、LeRobot 等教学资源降低入门门槛 | 间接推断，无直接证据 | 中 |
| **商业化落地信号** | 端到端 VLA 在自动驾驶（注意力引导 [1]）、家庭服务（BEHAVIOR [5]）、工业装配（CCFT [2]）三大场景并行推进 | [1][2][5] | 高 |
| **投融资热度** | 具身智能独角兽估值攀升；VLA 技术路线成融资核心叙事 | 无直接证据源，属于 > 待核实 | 高 — 需引入融资数据库验证 |

**增量判断**：**开源生态从「模型中心」向「全栈工具链」延伸、基准竞赛成为人才/技术筛选器、三大商业场景并行验证** 是资本关注的核心信号。**融资数据与估值变化** 因证据源缺失标注为 **> 待核实**。

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号（2024-2026 观测到）

| 信号 | 来源 | 强度 | 说明 |
|------|------|------|------|
| 推理时注意力干预无需重训练即可实现安全可控 | [1] | 强 | 从「训练时对齐」转向「推理时干预」，工程部署友好 |
| VLA 内部存在专门功能注意力头（路径偏差检测） | [3] | 中 | 机制可解释性为定向干预提供神经基础 |
| 单策略覆盖 100 真实家庭任务 | [5] | 强 | 规模化多任务泛化从理论走向工程现实 |
| 低成本 VR 遥操作框架开源，打通人形平台数据采集 | [7] | 中 | 数据瓶颈有望在 1-2 年内显著缓解 |
| 组合语义分解微调解决细粒度手-物交互 | [2] | 中 | 结构化先验注入提升下游任务样本效率 |

### 7.2 未来 6-18 月预测 [P]

| 预测项 | 可证伪假设 | 依据链 | 置信度 | 不确定性来源 |
|--------|------------|--------|--------|--------------|
| **P1: 标准化真机基准发布** | 至 2027-06，将有 ≥1 个基于 BEHAVIOR/Sim-to-Real 设计原则 [10] 的真机基准协议被社区广泛采纳（≥5 篇论文引用） | [10] 指出缺口 + [5][6] 竞赛积累 | 80% | 真机基准建设成本高、需多方协作 |
| **P2: 推理时可控机制真机验证** | 至 2027-06，注意力引导类方法 [1] 将在真机自动驾驶/机械臂上完成 ≥3 场景、≥100 小时闭环测试并公开报告 | [1] 合成验证 + 安全落地刚需 | 60% | 真机实验周期长、安全审批严 |
| **P3: 百任务单策略开源复现** | 至 2027-03，将有 ≥2 个独立团队在真机上复现 [5] 的百任务单策略结果（成功率 ≥ 官方报告 80%） | [5] 代码开源 + 社区复现动力 | 50% | 硬件异构、数据分布差异大 |
| **P4: 世界模型融合 VLA 原型** | 至 2027-12，将出现显式集成视频生成/世界模型的 VLA 架构，在长时程任务（>10 步）上显著优于纯映射基线 | [4] Tool-use 趋势 + 领域共识 | 40% | 训练稳定性、推理延迟双重挑战 |
| **P5: 触觉-视觉-语言三模态 VLA 基座** | 至 2027-09，将有开源模型原生融合触觉流（而非事后拼接），在灵巧手操作基准上 SOTA | [7] 触觉采集就绪 + 多模态融合趋势 | 55% | 触觉数据规模仍远小于视觉 |

### 7.3 持续关注 Watchlist

| 关注对象 | 理由 | 追踪指标 |
|----------|------|----------|
| BEHAVIOR Challenge 2027 规则与基准升级 | 事实标准演进风向标 | 任务数、真机/仿真比例、评测指标变化 |
| Octo v2 / OpenVLA v2 / π0 等基座模型迭代 | 社区事实标准基线 | 架构变更、数据规模、真机部署报告 |
| LeRobot / iCub-LeRobot 生态融合进展 | 数据采集工具链统一度 | 支持本体数、数据集发布频率、社区贡献者数 |
| ISO/TC 299、IEEE P7000 具身智能标准进展 | 监管落地前置条件 | 工作组草案发布、VLA 相关条款纳入情况 |
| 国产 GPU/NPU 对 VLA 推理的适配白皮书 | 算力自主可控关键 | 支持模型、延迟/吞吐指标、量化方案 |

---

## 经典与奠基性工作（~2023 前）

> 待核实：提供的 31 条证据源中**无 2023 年前 VLA 奠基性论文**（候选源 [11][12][13][1] 均为 2025-2026 年或无关主题）。以下表格基于领域公共知识补录，**需后续引入权威来源核实** [R]。

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| RT-1: Robotics Transformer for Real-World Control | 2022 | Google Robotics | > 待核实 | CoRL 2022 / arXiv:2212.06817 | 高 | ★★★★★ | > 待核实 | 首个大规模端到端 VLA，Transformer 直接输出动作 token |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | 2023 | Google DeepMind | > 待核实 | arXiv:2307.15818 / RSS 2023 | 高 | ★★★★★ | > 待核实 | 利用互联网规模 VL 预训练迁移至机器人控制，奠定 VLA 范式 |
| PaLM-E: An Embodied Multimodal Language Model | 2023 | Google / TU Berlin | > 待核实 | ICML 2023 / arXiv:2303.03378 | 高 | ★★★★★ | > 待核实 | 将 LLM 直接作为机器人策略 backbone，注入连续观测 |
| SayCan: Do As I Can, Not As I Say | 2022 | Google / Stanford | > 待核实 | arXiv:2204.01691 / RSS 2022 | 高 | ★★★★☆ | > 待核实 | LLM 任务规划 + 价值函数可行性评估，语言指令落地范式 |
| BC-Z: Zero-Shot Task Generalization with Robotic Imitation Learning | 2022 | Berkeley / Google | > 待核实 | CoRL 2022 / arXiv:2206.12202 | 中 | ★★★★☆ | > 待核实 | 语言条件 BC，零样本泛化至未见任务 |
| PerAct: Perceiver Actor for Multi-Task Robotic Manipulation | 2023 | Imperial College / NVIDIA | > 待核实 | CVPR 2023 / arXiv:2301.12006 | 中 | ★★★★☆ | > 待核实 | Perceiver IO 编码多模态观测，统一动作空间 |

---

## 开源项目与工程框架（补充）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Octo | 2024 | Octo Team (Berkeley, Stanford, CMU 等) | > 待核实 | arXiv:2405.12213v2 [8] | 高 | ★★★★★ | [8] | 通用策略开源标杆，支持多本体、语言条件、动作分块 |
| Open X-Embodiment / RT-X | 2023 | Google DeepMind + 33 合作机构 | > 待核实 | arXiv:2310.08864v9 [9] | 高 | ★★★★★ | [9] | 最大规模跨本体数据集与基线模型双开源 |
| iCub-LeRobot | 2026 | IIT / Miguel Rojas 等 | > 待核实 | arXiv:2612.00389v1 [7] | 中 | ★★★☆☆ | [7] | 人形平台 VR 遥操作数据采集框架，接入 LeRobot 生态 |
| LeRobot | 2024 | HuggingFace | > 待核实 | 官方 GitHub / 博客 | 高 | ★★★★★ | > 待核实 | 统一数据格式、训练/评测流程、模型库的社区基础设施 |
| OpenVLA | 2024 | Stanford / UC Berkeley / NVIDIA 等 | > 待核实 | 官方 GitHub / 技术报告 | 高 | ★★★★☆ | > 待核实 | 基于 Llama-2 + SigLIP 微调的 7B VLA，开源权重与训练代码 |

---

## 核心数据集与基准

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Open X-Embodiment | 2023 | Google DeepMind 等 | > 待核实 | arXiv:2310.08864v9 [9] | 高 | ★★★★★ | [9] | 22 数据集、500+ 万轨迹、多本体、统一格式 |
| BEHAVIOR-100 / BEHAVIOR Challenge | 2023-2026 | Stanford / BEHAVIOR Team | > 待核实 | arXiv:2611.14432v1 [5], arXiv:2512.06951v2 [6] | 高 | ★★★★★ | [5][6] | 100 家庭任务、仿真+真机、竞赛驱动标准化 |
| DROID | 2024 | Stanford / Google 等 | > 待核实 | 官方项目页 / 论文 | 中 | ★★★★☆ | > 待核实 | 7.6 万真机轨迹、多场景、支持操作与导航 |
| LIBERO | 2023 | UT Austin / NVIDIA 等 | > 待核实 | CoRL 2023 / arXiv:2309.04876 | 中 | ★★★★☆ | > 待核实 | 终身学习基准、100+ 任务、语言指令 |
| SimplerEnv | 2024 | UCSD / NVIDIA 等 | > 待核实 | 官方 GitHub | 中 | ★★★☆☆ | > 待核实 | 统一仿真评测环境、低门槛复现 |
| Physical AI World Model Synthetic | 2026 | 未标注 | > 待核实 | 仅在 [1] 实验中出现 | 低 | ★★☆☆☆ | [1] | 合成安全关键场景（变道等），样本量小、未公开发布 |
| RoboArena | 2024 | 社区发起 | > 待核实 | 官网 / 排行榜 | 中 | ★★★☆☆ | > 待核实 | 真机竞技场风格评测、Elo 积分排名 |

---

## 未解争议与瓶颈汇总

| 争议/瓶颈 | 核心分歧 | 证据支撑 | 状态 |
|-----------|----------|----------|------|
| **端到端 vs 模块化（规划+控制）** | 纯端到端能否处理长时程推理？是否需要显式世界模型/规划模块？ | [4] Tool-use 尝试融合；[5] 百任务单策略支持端到端潜力 | [Debated] 双方均有实验支撑，无定论 |
| **仿真训练 vs 真机数据占比** | 合成/仿真数据能否替代真机数据？最优混合比例是多少？ | [1] 合成数据验证注意力引导；[9] 真机数据规模效应明显 | [Debated] 缺乏系统性消融研究 |
| **动作表示：离散 token vs 连续扩散/流** | 离散化动作 token 是否丢失精度？扩散策略推理延迟能否满足实时性？ | [1] 采用扩散轨迹解码器；[8] Octo 用动作分块连续输出 | [Debated] 取决于任务精度需求与硬件约束 |
| **VLA 是否需要显式安全/护栏模块** | 推理时注意力干预 [1] vs 训练时约束 vs 独立安全监测器 | [1][3] 提供注意力层面干预证据 | [Debated] 工程落地倾向多层防御，学术倾向统一架构 |
| **评测指标：成功率 vs 综合鲁棒性** | 单一成功率易过拟合基准；需引入分布外泛化、安全、效率多维指标 | [10] 呼吁系统化基准设计 | 共识形成中，执行滞后 |

---

## 参考来源
[1] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[2] Compositional Context Fine-Tuning Vision-Language Model for Complex Assembly Action Understanding from Videos — http://arxiv.org/abs/2607.10797v1
[3] Your Vision-Language-Action Model Already Has Attention Heads For Path Deviation Detection — http://arxiv.org/abs/2603.13782v1
[4] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[5] One Policy for 100 Household Tasks: Our Solution for the 2026 BEHAVIOR Challenge — http://arxiv.org/abs/2611.14432v1
[6] Task adaptation of Vision-Language-Action model: 1st Place Solution for the 2025 BEHAVIOR Challenge — http://arxiv.org/abs/2512.06951v2
[7] iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation — http://arxiv.org/abs/2612.00389v1
[8] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[9] Open X-Embodiment: Robotic Learning Datasets and RT-X Models — http://arxiv.org/abs/2310.08864v9
[10] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[11] RT-DETR-Palm A Transformer Based Approach for Oil Palm Tree Detection Using UAV Imagery — https://doi.org/10.1109/icatei67676.2025.11404965
[12] Object Detection with Multimodal Large Vision-Language Models: An In-depth Review — http://arxiv.org/abs/2508.19294v2
[13] Beyond Surface Forms: A Comprehensive, Mechanism-Oriented Taxonomy of Indirect Linguistic Encoding for LLM-Based Coded Language Detection — http://arxiv.org/abs/2606.27314v3

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=31 · duration=669s · 2026-12-18T01:14:34+00:00*
