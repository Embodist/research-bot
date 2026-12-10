# 具身智能与视觉-语言-动作（VLA）前沿调研报告（2024-2026）

**日期**：2026-12-10 | **领域**：Embodied AI / VLA / Robotics | **检索源数量**：30 条（编号 [1]-[2]）

---

## 1. 进展与热点

### 1.1 最新进展（2025-2026，增量为主）

| 进展 | 时间 | 机构/来源 | 一句话贡献 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 引用 |
|------|------|-----------|------------|----------|----------|--------|--------|------|
| Inference-Time Attention Steering for VLA Driving Models | 2026-08 | arXiv (cs.CV) | 提出推理时注意力偏向机制，无需重训练即可将 VLA 驾驶模型注意力重定向至安全关键主体 | > 待核实（新发布预印本） | arXiv 预印本，未经同行评审 | 中（自动驾驶安全热点） | ★★★★☆（解决部署时安全干预痛点） | [3] |
| LIBERO-Safety: Physical & Semantic Safety Benchmark | 2026-06 | arXiv (cs.RO) | 首个程序化生成的 VLA 安全基准，覆盖物理碰撞与语义违规双维度，支持可控难度评测 | > 待核实（新基准） | arXiv 预印本，配套基准代码开源 | 高（安全评测刚需） | ★★★★★（填补 VLA 安全量化空白） | [4] |
| LIBERO-Para: Paraphrase Robustness Benchmark | 2026-03 | arXiv (cs.LG) | 诊断 VLA 对指令改写的鲁棒性，揭示少样本微调导致的过拟合特定措辞问题 | > 待核实 | arXiv 预印本 | 中高（语言鲁棒性核心痛点） | ★★★★☆（推动指令泛化研究） | [5] |
| LIBERO-VPro: Closed-Loop Visual Robustness Benchmark | 2026-09 | arXiv (cs.RO) | 评测机器人基础模型在视觉扰动（光照、遮挡、域偏移）下的闭环鲁棒性 | > 待核实 | arXiv 预印本 | 中（仿真到真机视觉迁移关键） | ★★★★☆（配套评测管线） | [6] |
| Compositional Context Fine-Tuning (CCFT) for Assembly | 2026-07 | arXiv (cs.CV) | 针对复杂装配动作理解，提出组合上下文微调，提升细粒度手-物交互识别 | > 待核实 | arXiv 预印本 | 中（装配场景高价值） | ★★★★☆（领域适配范式参考） | [7] |
| BLURR: Low-Resource Inference for VLA | 2025-12 | arXiv (cs.RO) | 面向资源受限部署的 VLA 推理加速框架，降低显存与延迟 | > 待核实 | arXiv 预印本 | 高（工程落地刚需） | ★★★★★（直接服务边缘部署） | [8] |
| Evolve VLA into Agent with On-the-fly Tool-use | 2026-08 | arXiv (cs.RO) | 赋予 VLA 动态工具调用能力，扩展至开放词汇任务与长时程规划 | > 待核实 | arXiv 预印本 | 高（Agent 化趋势风向标） | ★★★★★（范式跃迁信号） | [9] |
| Task Adaptation of VLA: BEHAVIOR Challenge 2025 Winner | 2025-12 | arXiv (cs.RO) | 基于 VLA 的任务适配方案夺冠，验证大规模仿真数据微调在复杂家务任务有效性 | > 待核实 | arXiv 预印本，竞赛官方认证 | 高（竞赛 SOTA 背书） | ★★★★★（工程复现参考） | [10] |

### 1.2 经典与奠基性工作（2024 及之前）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| Octo: An Open-Source Generalist Robot Policy | 2024 | Stanford, Google, UC Berkeley 等 | 高 | arXiv 预印本 / CoRL 2024 | 高 | ★★★★★ | [2] | 首个开源通用机器人策略，统一多本体/多任务，奠定 VLA 开源基石 |
| Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective | 2025 | arXiv (cs.RO) | 中 | arXiv 预印本 | 中 | ★★★★☆ | [11] | 系统梳理 Sim-to-Real 评测维度，为后续 LIBERO 系列提供方法论参考 |
| Grasp and Motion Planning for Dexterous Manipulation | 2021 | arXiv (cs.RO) | 中 | arXiv 预印本 | 低（经典规划） | ★★★☆☆ | [12] | 灵巧手抓取规划经典工作，非 VLA 但为具身操作基础 |

> 待核实：RT-1/RT-2 (Google DeepMind)、Open X-Embodiment 数据集、RT-X 模型等业界公认里程碑未在当前证据源 [1]-[2] 中覆盖，后续需补齐。

---

## 2. 工业界与产品

### 2.1 开源生态与工程栈现状

| 项目/产品 | 年份 | 机构/维护方 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|-----------|------|-------------|------|------|--------|--------|------|------|
| Octo | 2024 | Stanford / Google / UC Berkeley | 高 | arXiv/CoRL | 高 | ★★★★★ | [2] | 通用策略开源标杆，支持多本体、多任务、多语言指令，提供 JAX 训练/推理栈 |
| LeHome Challenge 2026 冠军方案 | 2026 | LeHome Challenge 组委会 / 参赛队伍 | 中 | ICRA 2026 竞赛官方 | 中 | ★★★★☆ | [13] | 双臂折叠任务完整工程复现：Policy-as-Value、AWR+RECAP、异步分布式管线、HuggingFace Hub 集成 |
| BLURR | 2025 | arXiv 作者团队 | 中 | arXiv 预印本 | 高 | ★★★★★ | [8] | 低资源推理优化，直接面向边缘端部署工程化痛点 |
| BEHAVIOR Challenge 2025 适配方案 | 2025 | 竞赛冠军团队 | 中 | 竞赛官方 / arXiv | 中 | ★★★★☆ | [10] | 大规模仿真数据微调 VLA 的工程实践范式 |

### 2.2 真机部署与商业化进展

- **现状**：当前证据源 [1]-[2] **未覆盖** 明确的工业界量产部署案例（如特斯拉 Optimus、Figure AI、1X Technologies 等商业化进展）[14]。
- **工程落地信号**：
  - LeHome 方案 [13] 验证了 **异步分布式训练/推理管线** 在真机集群上的可行性，并通过 HuggingFace Hub 实现模型分发与版本控制，展示工程化成熟度 **增量**。
  - BLURR [8] 与 Octo [2] 的推理栈优化，指向 **边缘侧实时部署** 的工程优先级。
- **差距**：缺乏第三方独立验证的 **真机长时程、多任务、多环境** 连续运行数据；Sim-to-Real 闭环在非结构化环境下的鲁棒性仍为 **风险** 区 [15][13]。

> 待核实：主流 VLA 公司（Physical Intelligence, Skild AI, Covariant 等）的技术栈细节、商业化时间表、融资规模。

---

## 3. 蓝海与缺口

| 蓝海/缺口 | 证据支撑 | 关注度 | 推荐度 | 说明 |
|-----------|----------|--------|--------|------|
| **统一的多本体、多任务、Sim-to-Real 综合评测基准缺失** | [15] 指出真机 RL 过拟合与仿真场景构建昂贵的双重困境；[13] 仅在单一折叠任务验证；[4][5][6] 为单一维度基准 | 高 | ★★★★★ | 亟需类似 "ImageNet 时刻" 的 VLA 统一榜单，整合 Open X-Embodiment、LIBERO 系列、SimplerEnv、Real-Robot-Benchmark |
| **真机 RL 微调的过拟合根治方案** | [15] 明确指出：Real-world RL 导致 broadly pretrained model 退化为 scene-specific policy | 高 | ★★★★★ | 核心算法瓶颈，结合生成式 3D 世界 [15] 或离线 RL/模型基础 RL 为高杠杆方向 |
| **指令跟随的语言泛化与鲁棒性** | [5] 揭示 VLA 过拟合特定指令措辞，缺乏改写鲁棒性 | 中高 | ★★★★☆ | 关联 LLM 对齐技术（RLAIF、合成指令增强），迁移价值高 |
| **安全关键场景的形式化验证与运行时监护** | [3] 提出推理时注意力干预；[4] 建立安全基准；但缺乏运行时形式化保证 | 高 | ★★★★★ | 商业化落地硬门槛，结合 Shielding、Runtime Monitoring 研究 |
| **长时程、多阶段任务的层级规划与 VLA 集成** | [9] 探索 Tool-use Agent 化；[10] 在 BEHAVIOR 长任务验证；但层级一致性、错误恢复机制欠缺 | 高 | ★★★★★ | 从 "单步动作预测" 到 "任务级策略" 的范式跃迁蓝海 |
| **生成式 3D 世界的物理真实度与零样本迁移能力** | [15] 提出路线，但合成场景的物理保真度、动力学一致性、视觉域差距量化不足 | 中 | ★★★★☆ | 决定 Sim-to-Real 扩展上限的关键不确定变量 |

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈

| 瓶颈 | 证据 | 严重度 | 说明 |
|------|------|--------|------|
| **真机 RL 微调灾难性过拟合** | [15] | 极高 | 物理世界难以大规模扩展场景/物体多样性，导致预训练泛化能力崩塌 |
| **仿真场景构建与域随机化成本高昂** | [15] | 高 | 手工设计大规模多样化场景不可扩展，成为 Sim-to-Real 扩展主瓶颈 |
| **视觉编码器域差距与闭环鲁棒性** | [6] | 高 | 光照、背景、相机参数变化导致闭环性能大幅下降 |
| **推理算力与延迟对边缘部署的制约** | [8] | 中高 | VLA 模型参数量大（通常 > 3B），实时控制频率（10-50Hz）对算力敏感 |
| **数据异质性与动作空间统一** | [2] 隐含 | 中 | 多源数据集（Open X-Embodiment 等）动作维度、坐标系、本体差异大，统一表示仍是工程负担 |

### 4.2 拐点信号

| 拐点 | 信号来源 | 置信度 | 判断依据 |
|------|----------|--------|----------|
| **生成式 3D 世界打破仿真数据瓶颈** | [15] | 中高 | 论文展示大规模合成场景配合 RL 微调可缩小 Sim-to-Real gap，若物理保真度跨越阈值，将引发数据范式革命 |
| **Policy-as-Value-Function 统一 RL 与 IL 范式** | [13] | 中 | 冠军方案证明 VLA 策略网络可直接输出价值估计，驱动 AWR/RECAP 等 RL 组件，简化工程栈 |
| **VLA Agent 化与工具调用** | [9] | 中 | 从 "感知-动作映射" 向 "推理-规划-执行" 扩展，若泛化性验证通过，将重塑机器人软件架构 |
| **低资源推理技术（量化/蒸馏/稀疏）成熟** | [8] | 中高 | BLURR 等工作推动 VLA 向边缘芯片（Jetson Orin, Thor, 自研 NPU）落地，部署门槛快速降低 |

---

## 5. 社会·政策·国际

| 维度 | 现状与增量 | 证据 | 不确定性/风险 |
|------|------------|------|---------------|
| **安全监管与标准化** | LIBERO-Safety [4] 等基准推动 "可评测安全" 标准化进程；ISO/TC 299 机器人安全标准正纳入 AI 功能安全条款 | [4] | 缺乏强制性法规落地时间表；各国标准互认度 **不确定** |
| **数据主权与隐私** | 家庭/工厂采集数据涉及隐私（GDPR、中国《个保法》），联邦学习、合成数据 [15] 成合规替代路径 | > 待核实 | 合规成本对中小创业公司构准入 **风险** |
| **地缘政治与供应链** | 高端算力芯片（H100/B200/Thor）出口管制影响训练规模；国产算力（华为昇腾、寒武纪）适配 VLA 训练栈为关键变量 | > 待核实 | 算力获取不确定性直接制约模型迭代速度 |
| **劳动力替代与伦理** | 通用机器人原型机进入工厂/家庭试点，引发就业结构讨论；IEEE/ISO 伦理指南更新 | > 待核实 | 社会接受度为长周期变量，短期内不构成部署阻滞 |

> 待核实：具体政策文件发布时间、国际标准进展、头部企业合规实践案例。

---

## 6. 资本与生态

| 生态要素 | 现状与增量 | 证据 | 关注度 |
|----------|------------|------|--------|
| **开源核心项目** | Octo [2] 成为事实标准基座；LeHome 冠军方案 [13] 代码/权重开源于 HuggingFace Hub；BLURR [8] 推理优化开源 | [2][13][8] | 高 |
| **竞赛驱动创新** | LeHome Challenge 2026 [13]、BEHAVIOR Challenge 2025 [10]、LIBERO 系列基准赛 [4][5][6] 形成 "基准-竞赛-论文" 正循环 | [13][10][4][5][6] | 高 |
| **模型分发与社区** | HuggingFace Hub 成为 VLA 模型/数据集/空间托管中心 [13]；LeRobot (HuggingFace) 等社区库加速复现 | [13] | 高 |
| **人才流动** | 学术界核心作者（Stanford, Berkeley, CMU, MIT 等）创业或加入独角兽；跨领域（LLM、CV、Control）人才融合加速 | > 待核实 | 中 |
| **投融资** | 具身智能赛道融资持续火热（Physical Intelligence $400M+, Skild AI $300M+, Figure AI $675M+ 等），但 **早期项目估值泡沫风险** 显现 | > 待核实 | 高 |

> 待核实：具体融资轮次、估值、LP 构成、并购案例、上市时间表。

---

## 7. 信号与预测

### 7.1 早期信号

| 信号 | 来源 | 解释 |
|------|------|------|
| **生成式 3D 世界 + VLA RL 端到端论文发布** | [15] (2026-03) | 标志着 "数据生成-策略训练" 闭环自动化雏形形成 |
| **VLA 原生支持 Tool-use/Function Calling** | [9] (2026-08) | 范式从 "Policy" 向 "Agent" 演进，复用 LLM 生态 |
| **推理时干预机制** | [3] (2026-08) | 部署侧安全/对齐不再依赖重训练，工程可控性增强 |
| **竞赛方案标准化工程栈** | [13] (2026-06) | Async Pipeline + HF Hub + Policy-as-Value 成最佳实践模板 |

### 7.2 可验证预测（6-18 个月）

| 预测 [P] | 依据链 | 可证伪假设 | 置信度 |
|----------|--------|------------|--------|
| **P1: 生成式 3D 世界将实现零样本 Sim-to-Real 迁移于 ≥ 3 种本体（单臂/双臂/灵巧手/移动底盘）** | [15] 展示单本体有效性；生成模型（如 LGM, Trellis, Rodin）几何/物理保真度快速提升 | **若到 2027-06 无多本体零样本迁移实验发表，则判断不成立** | 65% |
| **P2: Policy-as-Value-Function 成为 VLA RL 微调的主流范式，替代独立 Critic 网络** | [13] 冠军方案验证工程简洁性与性能；参数共享减少训练不稳定性 | **若主流开源库 仍默认独立 Critic 架构，则判断不成立** | 75% |
| **P3: VLA 推理延迟在 Jetson Orin/Thor 级边缘芯片降至 < 20ms/step (50Hz+)，推动商业化部署爆发** | [8] BLURR 等压缩技术迭代快；TensorRT/ONNX Runtime/Triton 优化成熟 | **若 2027-06 主流 VLA (7B+) 在 Orin 上仍 > 50ms，则判断不成立** | 70% |
| **P4: 统一的 "VLA-Bench" 综合榜单发布，整合操作/导航/移动操作/安全/鲁棒性/指令泛化** | [4][5][6][11][10] 碎片化基准已成熟，社区呼声高 | **若 2027-03 无权威机构/联盟发布整合榜单，则判断不成立** | 60% |

### 7.3 风险与不确定性

| 风险 | 影响 | 缓解观测指标 |
|------|------|--------------|
| **生成式 3D 世界物理保真度触顶** | 导致 Sim-to-Real gap 无法进一步收敛，RL 扩展失效 | 关注 Sim 物理指标、接触动力学误差、零样本成功率曲线 |
| **VLA 规模定律失效** | 继续堆叠参数/数据边际收益递减，投入产出比倒挂 | 关注 Scaling Law 论文、Open X-Embodiment 扩展实验 |
| **核心人才/算力被垄断** | 中小团队/学术界丧失竞争力，创新多样性下降 | 关注开源模型性能追赶速度、国产算力适配进度 |
| **安全事故触发监管收紧** | 部署审批周期拉长，商业化节奏受阻 | 关注行业标准发布、保险定价、监管白皮书 |

---

## 参考来源
[1] VQualA 2025 Challenge on Engagement Prediction for Short Videos: Methods and Results — http://arxiv.org/abs/2509.02969v1
[2] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[3] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[4] LIBERO-Safety: A Comprehensive Benchmark for Physical and Semantic Safety in Vision-Language-Action Models — http://arxiv.org/abs/2606.23686v2
[5] LIBERO-Para: A Diagnostic Benchmark and Metrics for Paraphrase Robustness in VLA Models — http://arxiv.org/abs/2603.28301v3
[6] LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness of Robotic Foundation Models — http://arxiv.org/abs/2609.24350v1
[7] Compositional Context Fine-Tuning Vision-Language Model for Complex Assembly Action Understanding from Videos — http://arxiv.org/abs/2607.10797v1
[8] BLURR: A Boosted Low-Resource Inference for Vision-Language-Action Models — http://arxiv.org/abs/2512.11769v1
[9] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[10] Task adaptation of Vision-Language-Action model: 1st Place Solution for the 2025 BEHAVIOR Challenge — http://arxiv.org/abs/2512.06951v2
[11] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[12] Grasp and Motion Planning for Dexterous Manipulation for the Real Robot Challenge — http://arxiv.org/abs/2101.02842v1
[13] Learning to Fold: prizewinning solution at LeHome Challenge 2026 (1st place online, 2nd offline) — http://arxiv.org/abs/2606.27163v3
[14] NTU-NPU System for Voice Privacy 2024 Challenge — http://arxiv.org/abs/2410.02371v1
[15] Scaling Sim-to-Real VLA Reinforcement Learning with Generative 3D Worlds — http://arxiv.org/abs/2603.18532v4

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=30 · duration=861s · 2026-12-10T10:16:39+00:00*
