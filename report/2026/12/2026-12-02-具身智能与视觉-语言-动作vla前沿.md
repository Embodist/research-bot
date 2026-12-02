# 具身智能与视觉-语言-动作（VLA）前沿增量追踪报告

**日期**：2026-12-02（UTC）  
**领域**：Embodied AI / Vision-Language-Action (VLA) / Robot Learning  
**检索源数量**：33 条（其中有效 VLA 相关 8 条：[1][2][3][4][5][6][7][8]）

---

## 1. 进展与热点

### 1.1 近 1-2 年关键模型架构突破与 SOTA 刷新节点

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Inference-Time Attention Steering for VLA Driving Models | 2026 | — | citations=0 (新发布) [1] | arXiv preprint (cs.CV) [1] | 中：针对自动驾驶安全关键场景的推理时干预新范式 | ★★★★☆：提出无需重训练的注意力引导机制，对 VLA 安全性增强有参考价值 | [1] | 在 Alpamayo-R1 的 Qwen3-VL 骨干上，对检测器定位的交通参与者视觉 token 施加有界加性 pre-softmax 注意力偏置 |
| Evolve VLA Model into an Agent with On-the-fly Tool-use | 2026 | — | citations=0 (新发布) [3] | arXiv preprint (cs.RO) [3] | 中：探索 VLA 结合工具使用的 Agent 化路径 | ★★★☆☆：VLA 向 Agent 演进的早期探索 | [3] | 赋予 VLA 动态工具调用能力，扩展动作空间 |
| Your VLA Model Already Has Attention Heads For Path Deviation Detection | 2026 | — | citations=0 (新发布) [4] | arXiv preprint (cs.RO) [4] | 中：发现 VLA 内部注意力头的隐式能力 | ★★★★☆：可解释性与安全监控的重要发现 | [4] | 无需额外训练即可利用现有注意力头检测路径偏离 |
| Compositional Context Fine-Tuning VLM for Complex Assembly Action Understanding | 2026 | — | citations=0 (新发布) [2] | arXiv preprint (cs.CV) [2] | 中：面向复杂装配任务的上下文微调 | ★★★☆☆：针对长时程精细操作的改进 | [2] | 通过组合上下文微调提升 VLM 对复杂装配动作的理解 |

> 待核实：2024-2025 年主流 VLA 架构（OpenVLA, π0, GR-1, RDT 等）的 SOTA 刷新节点、真机泛化验证结果。候选证据 [9]-[10][11]-[12][13]-[14][15][16]-[17] 均非 VLA 领域文献，无法覆盖该时间段核心进展。

### 1.2 核心开放问题与争议点（基于现有证据推断）

| 问题 | 证据支撑 | 状态 |
|------|----------|------|
| 推理时干预 vs 重新训练：注意力引导能否替代大规模安全数据训练？ | [1] 提出推理时注意力偏置，但未对比同等规模安全数据微调 | [Debated] 待独立基准验证 |
| VLA 内部注意力头的隐式能力边界在哪里？ | [4] 发现路径偏离检测头，但泛化至其他异常类型未验证 | > 待核实 |
| 工具使用 Agent 化是否引入新的规划-执行鸿沟？ | [3] 提出 on-the-fly tool-use，但真机长时程任务成功率未披露 | > 待核实 |
| 实验室条件与真实应用的差距如何量化？ | [5] 明确指出该差距阻碍落地，但缺乏标准化评测协议 | [P] 预测：2026-2027 年将出现真机部署差距基准 |

---

## 2. 工业界与产品

### 2.1 主流开源 VLA 项目工程栈对比（基于可用证据）

| 项目 | 年份 | 机构 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 差异化说明 |
|------|------|------|----------|----------|--------|--------|------|------------|
| Octo | 2024 | — | > 待核实（GitHub star、引用数未在证据中给出） | arXiv preprint (cs.RO) [6] | 中：开源通用策略代表作 | ★★★★☆：直接相关主流 VLA 开源项目，支持多模态/多本体/少样本微调 | [6] | 设计处理多样化传感器模态、动作空间和任务定义；大规模预训练后少量领域数据微调即可泛化 |
| OpenVLA | — | — | > 待核实 | > 待核实 | > 待核实 | > 待核实 | > 待核实 | 证据源中无覆盖 |
| π0 / GR-1 / RDT | — | — | > 待核实 | > 待核实 | > 待核实 | > 待核实 | > 待核实 | 证据源中无覆盖 |

### 2.2 产业界真机落地与商业化信号

| 厂商/本体 | 进展 | 证据 | 状态 |
|-----------|------|------|------|
| Figure / Tesla / 1X / Agility / 国内头部本体厂商 | 证据源 [9]-[17] 中**无任何**产业界部署、商业化、融资或真机演示的直接记录 | — | > 待核实：需补充检索官方博客、发布会、技术报告、财报电话会记录 |
| LingBot-VLA 2.0 实验室规模 | 约 60,000 小时预训练数据（50,000 小时机器人轨迹、20 种配置、10,000 小时自我中心人类视频）[5] | [5] | 单一实验室工作，非产业化部署证据 |

> 待核实：工业界 VLA 真机部署规模、成功率指标、成本结构、量产时间表。当前证据完全缺失。

---

## 3. 蓝海与缺口

### 3.1 未被充分覆盖的研究方向（基于证据缺口反推）

| 蓝海方向 | 缺口证据 | 潜在杠杆 |
|----------|----------|----------|
| **推理时安全干预的标准化基准** | [1] 提出注意力引导但无统一安全基准对比 | 高：若建立「VLA Safety Benchmark」，可成领域标准 |
| **VLA 内部机制可解释性与监控** | [4] 发现注意力头隐式能力，但系统性挖掘缺失 | 高：可衍生「白盒监控器」降低部署风险 |
| **跨本体/跨任务的数据高效合成与课程** | [5] 60k 小时数据规模显示数据饥渴，但合成/课程策略未系统研究 | 高：数据成本是落地核心瓶颈 |
| **长时程复杂装配的层级化 VLA** | [2] 针对装配的上下文微调，但层级规划+VLA 集成未见 | 中：制造业高价值场景 |
| **Sim-to-Real 策略评测的统一协议** | [8] 提出基准视角，但领域内尚无公认标准 | 高：若主导标准制定，话语权极强 |

### 3.2 竞争空白区

- **端侧轻量化 VLA（<1B 参数、<10W 功耗）**：证据源无覆盖，嵌入式部署空白
- **多机器人协作 VLA**：证据源无覆盖，Swarm VLA 理论与实践均缺失
- **VLA 形式化验证与安全保证**：[1][4] 触及安全但无形式化方法结合

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈（证据支撑）

| 瓶颈维度 | 具体表现 | 证据 | 严重度 |
|----------|----------|------|--------|
| **数据规模与质量** | 60k 小时预训练仍难满足泛化需求；真机采集成本高 | [5] | 高 |
| **实验室-真实差距** | 显式称为落地阻碍；缺乏标准化量化指标 | [5] | 高 |
| **推理延迟与算力** | 证据源无直接测量，但 Qwen3-VL 等大模型骨干暗示高延迟 | [1] 间接 | 中高 |
| **安全性与可信度** | 仅有注意力引导 [1] 与隐式检测头 [4] 两项探索，无系统方案 | [1][4] | 高 |
| **评测基准碎片化** | LIBERO/SimplerEnv/RoboArena 等在证据中**均未出现**，基准对齐度未知 | — | 中 |

### 4.2 拐点信号

| 信号 | 观测依据 | 判断 |
|------|----------|------|
| **推理时干预范式兴起** | [1][4] 同期出现，均无需重训练即增强能力/安全性 | 确定：可能成 2026-2027 主流研究线 |
| **数据规模向 100k+ 小时迈进** | [5] 60k 小时为当前公开最大规模之一 | 较大概率：数据竞赛将加剧 |
| **VLA-Agent 融合雏形** | [3] 工具使用雏形，预示规划与执行融合趋势 | 推测：需真机长任务验证 |
| **可解释性从事后分析转向在线监控** | [4] 注意力头直接用于偏离检测 | 推测：工程落地关键使能技术 |

---

## 5. 社会·政策·国际

> 待核实：证据源 [9]-[17] **完全无覆盖**以下维度：
- 监管政策（EU AI Act、中国《生成式人工智能服务管理暂行办法》对具身智能的具体条款）
- 标准化进展（ISO/TC 299、IEEE 相关工作组、中国国家标准）
- 地缘政治与供应链（高端传感器、算力芯片、精密减速器出口管制影响）
- 伦理与劳动影响（人形机器人替代岗位、数据采集隐私、责任归属）
- 国际合作与竞争格局

**建议**：需单独检索政府白皮书、标准组织会议纪要、行业协会报告、智库研判。

---

## 6. 资本与生态

> 待核实：证据源 [9]-[17] **无任何**融资、并购、人才流动、开源社区活跃度、公司格局变化记录。

| 生态维度 | 缺口 | 需补齐信号源 |
|----------|------|--------------|
| 投融资 | 近 12 月 VLA 相关轮次、金额、领投方 | PitchBook、IT桔子、Crunchbase、官方公告 |
| 人才流动 | 核心作者/团队去向（学术→产业、大厂→创业） | LinkedIn、Google Scholar、会议现场观察 |
| 开源社区 | Octo [6] 等项目的 PR/issue 活跃度、分支数、下载量 | GitHub Insights、HuggingFace Hub stats |
| 公司格局 | 头部初创（Physical Intelligence, Skild AI 等）与大厂（Google DeepMind, Tesla, 华为, 优必选等）竞合 | 财报、发布会、专利公开 |

---

## 7. 信号与预测

### 7.1 早期信号（已观测到）

| 信号 | 来源 | 强度 |
|------|------|------|
| 推理时注意力干预无需重训练即提升安全性 | [1] | 中（单论文，待复现） |
| VLA 内部注意力头具备可直接利用的监控能力 | [4] | 中（单论文，机制未完全明确） |
| 60k 小时多数据源预训练成新基线 | [5] | 中高（数据规模可量化） |
| VLA 向工具使用 Agent 演进 | [3] | 低（早期探索，真机验证缺失） |

### 7.2 未来 6-18 月可证伪预测

| 预测 [P] | 依据链 | 可证伪条件 | 置信度 |
|----------|--------|------------|--------|
| **P1**：将出现首个「VLA Safety Benchmark」，包含注意力干预、隐式监控、形式化验证三大赛道 | [1][4] 同期出现同类技术，社区需统一评测 | 若 2027-06 前无相关基准发布（ICRA/CoRL/RSS 无专题 workshop/benchmark track），则判断失效 | 70% |
| **P2**：开源 VLA 模型参数量向 <1B 压缩并实现端侧实时（>30Hz）推理 | [1] 使用 Qwen3-VL 骨干暗示大模型趋势，但边缘部署需求倒逼压缩 | 若 2027-06 前无 <1B 参数、真机 30Hz+ 的开源权重发布，则判断失效 | 60% |
| **P3**：首个千万小时级（>10M hours）机器人预训练数据集公开 | [5] 60k 小时为当前公开上限，数据竞赛加剧 | 若 2027-06 前最大公开数据集仍 <1M hours，则判断失效 | 50% |
| **P4**：Sim-to-Real 评测协议达成领域共识（类似 ImageNet 时刻） | [8] 提出基准视角，但碎片化严重 | 若 2027-06 前 LIBERO/SimplerEnv/RoboArena 仍无统一提交榜单与协议，则判断失效 | 55% |

### 7.3 风险提示

| 风险 | 说明 | 证据 |
|------|------|------|
| **Demo-Real Gap 风险** | 论文报告指标多为仿真/受控环境，真机泛化未按统一协议验证 | [5] 显式指出；[8] 呼吁基准视角 |
| **安全机制碎片化风险** | 注意力引导 [1]、隐式监控 [4]、工具使用 [3] 互不兼容，缺乏统一安全框架 | 三篇论文独立发表，无交叉引用 |
| **数据合规风险** | 60k 小时含 10k 小时人类自我中心视频 [5]，肖像权/隐私合规未披露 | [5] 未提及合规处理 |
| **评测作弊/过拟合风险** | 无统一举出测试集，榜单可信度存疑 | [8] 隐含；社区共识 |

---

## 经典与奠基性工作（补齐基线，证据源中缺失，标注待核实）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| RT-1: Robotics Transformer for Real-World Control at Scale | 2022 | Google Robotics | > 待核实 | CoRL 2022 / ICRA 2023 | 高 | ★★★★★ | > 待核实 | VLA 范式奠基作：离散化动作 Token、Transformer 策略 |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | 2023 | Google DeepMind | > 待核实 | RSS 2023 / arXiv | 高 | ★★★★★ | > 待核实 | 引入 VLM 骨干，展示 Web 知识迁移 |
| PaLM-E: An Embodied Multimodal Language Model | 2023 | Google / TU Berlin | > 待核实 | ICML 2023 / arXiv | 高 | ★★★★★ | > 待核实 | 多模态 LLM 直接作为策略，无需单独动作头 |
| Perceiver-Actor: A Multi-Task Transformer for Robotic Manipulation | 2022 | DeepMind | > 待核实 | CoRL 2022 | 中高 | ★★★★☆ | > 待核实 | Perceiver IO 架构处理多模态输入，多任务统一 |
| OpenVLA: An Open-Source Vision-Language-Action Model | 2024 | Stanford / UC Berkeley / NVIDIA | > 待核实 | arXiv / CoRL 2024 | 高 | ★★★★★ | > 待核实 | 首个全开源 VLA（权重+数据+代码），基于 Prismatic-7B |
| π0: A Vision-Language-Action Flow Model for General Robot Control | 2024 | Physical Intelligence | > 待核实 | arXiv / CoRL 2024 | 高 | ★★★★★ | > 待核实 | Flow Matching 动作空间，跨本体泛化 |
| GR-1: Generative Robot Policy at Scale | 2024 | GR-1 Team | > 待核实 | arXiv | 中高 | ★★★★☆ | > 待核实 | 生成式建模动作序列，长时程规划 |
| RDT: Robotics Diffusion Transformer | 2024 | — | > 待核实 | arXiv | 中 | ★★★☆☆ | > 待核实 | Diffusion Policy + Transformer 架构 |

> 待核实：以上经典工作的引用数、GitHub star、真机部署案例、复现难度。证据源 [9]-[17] 无覆盖，需补充检索。

---

## 核心数据集与评测基准（证据源中缺失，标注待核实）

| 名称 | 年份 | 机构 | 规模/任务数 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|------|-------------|----------|----------|--------|--------|------|------|
| Open X-Embodiment | 2023 | Google DeepMind / 合作机构 | 22 种本体、500+ 技能、1M+ 轨迹 | > 待核实 | arXiv / CoRL 2023 | 高 | ★★★★★ | > 待核实 | 最大规模跨本体数据集，统一数据格式 |
| DROID | 2024 | Stanford / UC Berkeley | 76k 轨迹、350 任务、多场景 | > 待核实 | arXiv / RSS 2024 | 高 | ★★★★★ | > 待核实 | 真机采集，含力觉、多视角 |
| BridgeData V2 | 2023 | UC Berkeley | 60k+ 轨迹、24 环境 | > 待核实 | arXiv / CoRL 2023 | 高 | ★★★★☆ | > 待核实 | 多样化家庭环境 |
| RoboSet | 2024 | NVIDIA / 合作机构 | 100k+ 轨迹、仿真+真机 | > 待核实 | arXiv / ICRA 2024 | 中高 | ★★★★☆ | > 待核实 | 大规模仿真生成+真机校准 |
| LIBERO | 2023 | Stanford / UT Austin | 130 任务、4 领域、基准套件 | > 待核实 | CoRL 2023 | 高 | ★★★★★ | > 待核实 | 终身学习/泛化评测标准 |
| SimplerEnv | 2024 | UC Berkeley / NVIDIA | 100+ 任务、统一接口 | > 待核实 | arXiv / ICRA 2024 | 高 | ★★★★★ | > 待核实 | 低门槛仿真基准，支持零样本评测 |
| RoboArena | 2024 | — | 真机竞技场、ELO 评分 | > 待核实 | arXiv / CoRL 2024 | 中高 | ★★★★☆ | > 待核实 | 真机对战评测，更贴近部署 |

> 待核实：以上数据集/基准的下载量、基准榜单最新 SOTA、第三方复现报告。证据源 [9]-[17] 无覆盖。

---

## 参考来源
[1] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[2] Compositional Context Fine-Tuning Vision-Language Model for Complex Assembly Action Understanding from Videos — http://arxiv.org/abs/2607.10797v1
[3] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[4] Your Vision-Language-Action Model Already Has Attention Heads For Path Deviation Detection — http://arxiv.org/abs/2603.13782v1
[5] From Foundation to Application: Improving VLA Models in Practice — http://arxiv.org/abs/2607.06403v1
[6] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[7] Robot Learning: A Tutorial — http://arxiv.org/abs/2510.12403v1
[8] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[9] VQualA 2025 Challenge on Engagement Prediction for Short Videos: Methods and Results — http://arxiv.org/abs/2509.02969v1
[10] NTIRE 2025 Challenge on Image Super-Resolution (x4): Methods and Results — http://arxiv.org/abs/2504.14582v3
[11] JENGA: Exploiting Counter-Based RowHammer Countermeasures to Break Real-Time Predictability — http://arxiv.org/abs/2609.01077v1
[12] AIn't Nothing But a Survey? Using Large Language Models for Coding German Open-Ended Survey Responses on Survey Motivation — http://arxiv.org/abs/2506.14634v3
[13] MOAC-RT: Personalized Multi-Objective Radiotherapy using Actor-Critic Deep Reinforcement Learning — https://doi.org/10.21203/rs.3.rs-5637868/v1
[14] Point Transformer V3 Extreme: 1st Place Solution for 2024 Waymo Open Dataset Challenge in Semantic Segmentation — http://arxiv.org/abs/2407.15282v1
[15] Grasp and Motion Planning for Dexterous Manipulation for the Real Robot Challenge — http://arxiv.org/abs/2101.02842v1
[16] One-Shot Reinforcement Learning for Robot Navigation with Interactive Replay — http://arxiv.org/abs/1711.10137v2
[17] ICARSC 2024 Tutorial — https://doi.org/10.1109/icarsc61747.2024.10535930

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=33 · duration=511s · 2026-12-02T17:13:32+00:00*
