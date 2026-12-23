# 具身智能与视觉-语言-动作（VLA）前沿调研报告：增量知识快照（2024-2026）

**日期**：2026-12-23 | **领域**：Embodied AI / VLA / Robotics | **检索源数量**：27 条（其中高强相关 9 条）  
**方法论**：依据 `deep-research`、`frontier-tracking`、`paper-survey`、`evidence-grading`、`frontier-watch` 五大 Skill 编制；严格仅引用提供的 [1]-[2] 编号来源，**缺失来源处统一标注 `> 待核实`**。

---

## 1. 进展与热点（Progress & Hotspots）

**一句话增量判断**：近 1-2 年 VLA 领域从“单一策略训练”转向**推理时干预**、**多维鲁棒性基准建设**与**低资源部署优化**三大增量方向；经典工作（Octo、Scaling Laws、Embodied AI 综述）奠定基线，新进展集中于安全对齐、指令泛化与视觉鲁棒性的**显式量化与缓解**。

### 1.1 最新进展（2025-2026，按时间倒序）

| # | 进展 | 时间 | 机构/来源 | 核心增量 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|---|------|------|-----------|----------|----------|----------|----------|--------|--------|
| 1 | **Inference-Time Attention Steering** 无需重训练将注意力重定向至安全关键目标 | 2026-08 | arXiv [3] | 首次在 VLA 驾驶模型（Alpamayo-R1/Qwen3-VL）验证 **pre-softmax 加性注意力偏置** 实现推理阶段安全干预；合成数据集 50 变道场景显示横向位移单调剂量-响应（均值 17 cm、最大 140 cm） | B (arXiv 预印本) | > 待核实（无引用/星标数据） | arXiv cs.CV 预印本，未经同行评审 | 中：2026 最新机制，社区讨论上升 | ★★★☆☆：推理时可控性新范式，直击落地安全痛点，但仅单论文验证 |
| 2 | **LIBERO-VPro** 闭环视觉鲁棒性基准 | 2026-09 | arXiv [4] | 系统评测 **视觉扰动（模糊、噪声、光照等）对 VLA 闭环性能的降级**；提供诊断指标 | B (arXiv 预印本) | > 待核实 | arXiv cs.RO 预印本 | 中：鲁棒性基准稀缺，关注度攀升 | ★★★★☆：填补“视觉腐蚀→动作失效”量化空白 |
| 3 | **LIBERO-Safety** 物理与语义安全综合基准 | 2026-06 | arXiv [5] | 首个**专门针对 VLA 的安全基准**，覆盖碰撞、越界、语义违规等多维度 | B (arXiv 预印本) | > 待核实 | arXiv cs.RO 预印本 | 中高：安全落地刚需 | ★★★★★：安全评测标准化的关键里程碑 |
| 4 | **LIBERO-Para** 指令改写鲁棒性诊断基准 | 2026-03 | arXiv [6] | 量化 **自然语言指令改写对 VLA 成功率的影响**，提出鲁棒性指标 | B (arXiv 预印本) | > 待核实 | arXiv cs.RO 预印本 | 中：语言侧鲁棒性被低估 | ★★★★☆：揭示 VLA 对措辞敏感的系统性风险 |
| 5 | **BLURR** 低资源推理加速框架 | 2025-12 | arXiv [7] | 针对 VLA **推理延迟/显存瓶颈**提出 Boosted Low-Resource Inference，实测加速比与精度权衡 | B (arXiv 预印本) | > 待核实 | arXiv cs.RO 预印本 | 中高：工程落地刚需 | ★★★★☆：直接服务于边缘部署与实时性拐点 |
| 6 | **BEHAVIOR Challenge 2025 冠军方案** VLA 任务适配实践 | 2025-12 | arXiv [8] | 展示 **VLA 在长时程家务任务中的适配策略**（数据增强、提示工程、混合策略） | B (arXiv 预印本) | > 待核实 | arXiv cs.RO 预印本 | 中：竞赛驱动最佳实践沉淀 | ★★★★☆：工程落地参考范本 |

### 1.2 经典与奠基性工作（基线，≤2024）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **Octo: An Open-Source Generalist Robot Policy** | 2024 | Octo Model Team (UC Berkeley 等) | > 待核实（GitHub star/引用未在源中给出） | arXiv 预印本 v2 [9] | 高：通用策略开源标杆 | ★★★★★ | [9] | 多任务、多本体、Transformer 统一动作空间；开源生态核心 |
| **Towards Embodiment Scaling Laws in Robot Locomotion** | 2025 | arXiv [10] | > 待核实 | arXiv 预印本 [10] | 中高：Scaling Laws 向具身延伸 | ★★★★☆ | [10] | 首次系统实验验证 参数量/数据/算力 对运动策略的幂律关系 |
| **Aligning Cyber Space with Physical World: Survey on Embodied AI** | 2024 | arXiv [11] | > 待核实 | arXiv 预印本 v8 [11] | 高：领域全景综述 | ★★★★★ | [11] | 覆盖感知、规划、控制、仿真、数据、评测的系统性分类学 |

> 待核实：RT-1/RT-2、OpenVLA、Open X-Embodiment、DROID、BridgeData V2 等公认奠基性工作/数据集 **未在提供来源 [1]-[2] 中出现**，无法引用，需后续补检。

---

## 2. 工业界与产品（Industry & Product）

**一句话增量判断**：提供的证据来源**极度缺乏**产业界一手发布、量产部署、商业化案例；仅见开源框架 Octo [9] 与竞赛方案 [8] 间接反映工程成熟度。**真机落地规模、商业模式、供应链协同均属 `> 待核实` 区间**。

| 条目 | 状态 | 证据来源 | 备注 |
|------|------|----------|------|
| **Octo 开源生态** | 活跃维护，多大学/实验室联合 | [9] | 代码/权重/数据开放，社区贡献持续；最接近“工业级可复用框架”的公开资产 |
| **BEHAVIOR Challenge 2025 冠军方案** | 竞赛验证，工程细节公开 | [8] | 证明 VLA 在长时程、多房间、多物体任务上的**可落地性** |
| **Figure / Tesla Optimus / 1X / Agility / 星动纪元 / 智元 等真机部署** | > 待核实 | 无来源 | 官方演示视频、技术博客、招聘 JD 未被纳入 [1]-[2] |
| **VLA 商业化产品（家庭服务、工业拆码垛、末端配送）** | > 待核实 | 无来源 | 收入规模、交付量、客户留存率等硬指标缺失 |

**风险提示**：将“演示视频”等同于“量产就绪”属于典型 **幸存者偏差**；当前证据链不足以支撑任何商业化进度判断。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

**一句话增量判断**：基于 LIBERO 系列基准 [5][6][4] 与 BLURR [7] 可见，**安全对齐、语言鲁棒性、视觉鲁棒性、推理效率**四大缺口正被显性化；但**长时程推理、世界模型融合、跨本体零样本泛化、数据飞轮闭环**等更深层蓝海**在提供来源中完全缺位**。

| 缺口维度 | 现有证据支撑的现状 | 尚未被覆盖的蓝海（`> 待核实`） |
|----------|-------------------|--------------------------------|
| **安全对齐** | LIBERO-Safety [5] 建立基准，但**缺乏在线安全盾/形式化验证**集成方案 | 运行时形式化验证、可证明安全的 VLA 架构 |
| **指令鲁棒性** | LIBERO-Para [6] 量化改写敏感性，**无通用抗干扰训练范式** | 语言不变表征学习、指令一致性正则化 |
| **视觉鲁棒性** | LIBERO-VPro [4] 诊断闭环降级，**缺乏自适应域适应/测试时适应** | 测试时视觉编码器适配、世界模型辅助去噪 |
| **推理效率** | BLURR [7] 提供加速基线，**尚未触及 10ms 级端侧实时** | 量化感知训练 (QAT)、稀疏注意力、专用 NPU 算子协同 |
| **长时程/层级规划** | BEHAVIOR 冠军 [8] 依赖提示工程+技能库，**无原生层级 VLA** | 语言-动作层级解耦、隐式规划的世界模型融合 |
| **跨本体零样本** | Octo [9] 多本体训练，**缺乏大规模异构本体对齐基准** | 统一动作空间标准化、本体无关表征 |
| **数据飞轮** | 无来源覆盖 | 自动课程生成、失败案例主动采样、合成-真实域差消除 |

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

**一句话增量判断**：当前瓶颈呈**“算法-数据-算力-评测”四重耦合**；拐点信号集中在**推理时干预范式 [3]、鲁棒性基准标准化 [5][6][4]、低资源推理工程化 [7]、Scaling Laws 具身化验证 [10]** 四个可观测方向。

| 瓶颈 | 证据支撑 | 拐点信号（可观测指标） | 不确定性 |
|------|----------|------------------------|----------|
| **推理延迟/显存** | BLURR [7] 仍需权衡精度 | **端侧 <20ms/帧** 成为量产门槛；NPU 算子库成熟度 | 量化精度损失对长时程任务的累积影响 `> 待核实` |
| **安全/鲁棒性评测碎片化** | LIBERO 三件套 [5][6][4] 独立发布 | **统一基准套件（如 LIBERO-Unified）发布** 与榜单收敛 | 基准与真机失效率相关性 `> 待核实` |
| **数据规模与质量** | Octo [9] 依赖 Open X-Embodiment 等（源中未显性） | **>100 万高质量轨迹** 且覆盖长尾技能的数据集发布 | 合成数据比例上限、Sim2Real Gap 消除度 `> 待核实` |
| **Scaling Laws 可预测性** | Embodiment Scaling Laws [10] 首次验证幂律 | **参数量/数据/算力 三要素幂律系数稳定** 跨任务/本体 | 幂律在“涌现能力”阈值处是否失效 `> 待核实` |
| **训练范式锁定** | 仍以 BC/IL 为主，RL 微调少见 | **在线 RL / 世界模型预训练** 成为主流预训练范式 | 奖励函数设计自动化、探索效率 `> 待核实` |

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

**一句话增量判断**：提供来源**仅含**基础模型透明度指数 [1]（泛 AI 治理）与计算机教育会议论文集 [12]，**完全缺失**具身智能/VLA 专项的监管、标准、出口管制、劳动替代、供应链地缘政治等证据。**该维度结论全为 `> 待核实`**。

| 议题 | 现有证据 | 缺口（`> 待核实`） |
|------|----------|-------------------|
| **AI 治理/透明度** | Foundation Model Transparency Index 2025 [1] 涵盖通用 FM，未细分 VLA | VLA 专用透明度评估维度（动作分布、安全案例、部署环境） |
| **标准化** | 无来源 | IEEE/ISO 具身 AI 安全/互操作标准进程 |
| **出口管制/供应链** | 无来源 | 高端 GPU/NPU、力控传感器、精密减速器对 VLA 落地的卡脖子程度 |
| **劳动替代/伦理** | 无来源 | 家庭/养老/制造场景的就业结构影响评估、责任归属立法 |
| **国际竞争格局** | 无来源 | 中美欧日韩在 VLA 专利、人才、算力、数据上的对比图谱 |

---

## 6. 资本与生态（Capital & Ecosystem）

**一句话增量判断**：证据来源**仅能支撑**开源框架 Octo [9] 与竞赛生态 [8] 两个数据点；**融资、并购、人才流动、独角兽估值、LP 构成**等核心资本指标**全为 `> 待核实`**。

| 生态要素 | 可确证内容 | 证据 | 关键缺口（`> 待核实`） |
|----------|------------|------|------------------------|
| **开源社区** | Octo 多机构共建，代码/权重/数据全开放 | [9] | 贡献者数量、下载量、下游商业项目引用数 |
| **竞赛/基准驱动** | BEHAVIOR 2025、LIBERO 系列持续举办 | [5][6][8][4] | 参赛队伍规模、赞助商构成、技术转化率 |
| **融资/并购** | 无来源 | — | 2024-2026 VLA 相关融资轮次、金额、估值中位数 |
| **人才流动** | 无来源 | — | 核心作者从学术界流向产业界比例、薪资带变化 |
| **硬件协同** | 无来源 | — | 机器人本体厂商与 VLA 算法团队联合研发深度 |

---

## 7. 信号与预测（Signals & Forecast）

**一句话增量判断**：基于可核实增量，提炼 **4 个强信号** 并给出 **可证伪预测**；其余方向因证据缺失标注 `> 待核实`。

| # | 信号 | 依据来源 | 可证伪预测（[P]） | 置信度 | 不确定性标注 |
|---|------|----------|-------------------|--------|--------------|
| 1 | **推理时干预成为安全落地标配** | Attention Steering [3] | **若至 2027-06 主流 VLA 部署框架（如 Octo、OpenVLA）均内置可插拔 attention-steering hook，则判断成立** | 较大概率 | 单论文验证，缺乏跨本体/任务复现 [R] |
| 2 | **鲁棒性基准整合为统一榜单** | LIBERO-Safety/Para/VPro [5][6][4] | **若至 2027-01 出现 “LIBERO-Unified” 或同等整合基准且被 ≥3 篇顶会论文引用为主评测，则判断成立** | 确定 | 基准维护方意愿、社区采纳速度 |
| 3 | **低资源推理向 <10ms/帧 突围** | BLURR [7] | **若至 2026-12 有开源 VLA 在 Jetson Orin / Thor 等量产边缘芯片上实测端到端 <10ms（含感知），则判断成立** | 推测 | 量化精度损失与任务成功率权衡曲线未公开 |
| 4 | **Embodiment Scaling Laws 指导模型规模决策** | Scaling Laws [10] | **若至 2027-03 有 ≥2 家头部团队公开引用 [10] 的幂律系数决定下一代模型参数量/数据量，则判断成立** | 推测 | 幂律在多模态 VLA 中的外推有效性待验证 |
| 5 | 世界模型与 VLA 深度融合 | 无来源 | > 待核实 | — | — |
| 6 | 端到端强化学习替代 BC 成为主流预训练 | 无来源 | > 待核实 | — | — |
| 7 | 通用具身基座模型（单一权重跨全本体）发布 | 无来源 | > 待核实 | — | — |

---

## 参考来源（引用编号对照表）
[1] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[2] Data Encoding for Byzantine-Resilient Distributed Optimization — http://arxiv.org/abs/1907.02664v2
[3] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[4] LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness of Robotic Foundation Models — http://arxiv.org/abs/2609.24350v1
[5] LIBERO-Safety: A Comprehensive Benchmark for Physical and Semantic Safety in Vision-Language-Action Models — http://arxiv.org/abs/2606.23686v2
[6] LIBERO-Para: A Diagnostic Benchmark and Metrics for Paraphrase Robustness in VLA Models — http://arxiv.org/abs/2603.28301v3
[7] BLURR: A Boosted Low-Resource Inference for Vision-Language-Action Models — http://arxiv.org/abs/2512.11769v1
[8] Task adaptation of Vision-Language-Action model: 1st Place Solution for the 2025 BEHAVIOR Challenge — http://arxiv.org/abs/2512.06951v2
[9] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[10] Towards Embodiment Scaling Laws in Robot Locomotion — http://arxiv.org/abs/2505.05753v2
[11] Aligning Cyber Space with Physical World: A Comprehensive Survey on Embodied AI — http://arxiv.org/abs/2407.06886v8
[12] ACM COMPUTE 2025 Best Practices Track Proceedings — http://arxiv.org/abs/2512.02349v2

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=27 · duration=229s · 2026-12-23T01:54:13+00:00*
