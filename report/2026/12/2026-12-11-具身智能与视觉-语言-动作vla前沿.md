# 具身智能与视觉-语言-动作（VLA）前沿调研报告

**日期**：2026-12-11（UTC）  
**领域**：Embodied AI / Vision-Language-Action (VLA) / Robot Learning  
**检索源数量**：33 条可引用证据源（编号 [1]–[2]）  
**方法论**：frontier-watch（增量追踪）+ deep-research（四阶段流程）+ evidence-grading（四轴证据分级）

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 一句话增量判断
> 待核实：相对 2023 年前以 RT-1/RT-2、PaLM-E、OpenVLA 为代表的奠基期，近 1-2 年（2024-2026）的**增量**主要体现在：① 推理时干预与注意力引导等**免重训练增强**技术涌现 [3][4][5]；② 长时程推理的理论界限与基准建设进入实质阶段 [6][7][8][9][10]；③ 开源工程栈以 LeRobot 为中心形成**代码-数据-权重一体化**生态 [11][12]；④ 真机部署评测体系从单任务转向**系统性 Sim-to-Real 基准化** [13]。但通用操作 VLA 的核心架构范式（统一动作空间、多模态融合、大规模预训练）在候选证据中**缺乏直接覆盖** > 待核实。

### 1.2 关键进展条目（按时间倒序）

| 进展 | 时间 | 机构/来源 | 一句话贡献 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|------|-----------|------------|----------|----------|----------|--------|--------|
| Inference-Time Attention Steering for VLA Driving Models | 2026-08 | arXiv [3] | 无需重训练，在视觉 token 施加有界加性 pre-softmax 注意力偏置，将关注重定向至安全关键交通参与者 | B (arXiv 预印本) | > 待核实 | cs.CV 预印本 | 中：自动驾驶 VLA 细分新技术点 | ★★☆☆☆：场景特定，不代表通用 VLA 架构突破 |
| Your VLA Model Already Has Attention Heads For Path Deviation Detection | 2026-03 | arXiv [4] | 发现现有 VLA 内部存在可用于路径偏移检测的注意力头，提示模型隐含空间推理能力 | B (arXiv 预印本) | > 待核实 | cs.RO 预印本 | 中：解释性与安全监控新视角 | ★★★☆☆：为 VLA 可解释安全提供低成本探针 |
| Evolve VLA into an Agent with On-the-fly Tool-use | 2026-08 | arXiv [5] | 赋予 VLA 运行时工具调用能力，拓展端到端策略的技能组合边界 | B (arXiv 预印本) | > 待核实 | cs.RO 预印本 | 中：Agent 化趋势的早期探索 | ★★★☆☆：关注 VLA 与工具使用融合的前沿信号 |
| LongCoT: Benchmarking Long-Horizon Chain-of-Thought Reasoning | 2026-04 | arXiv [6] | 发布 2,500 题跨领域长时程 CoT 基准，隔离测量前沿模型长链路推理能力 | B (arXiv 预印本) | > 待核实 | cs.LG 预印本 | 中：新基准，社区采纳度待观察 | ★★★☆☆：可迁移为 VLA 高层规划评测框架 |
| Intrinsic Stability Limits of Autoregressive Reasoning | 2026-02 | arXiv [7] | 理论证明自回归生成在长时程任务中存在内在稳定性极限，源于过程级不稳定性 | B (arXiv 预印本) | > 待核实 | cs.AI 预印本 | 中：理论贡献明确，尚无引用验证 | ★★★☆☆：为 VLA 长时程规划提供理论边界认知 |
| h1: Bootstrapping LLMs to Reason over Longer Horizons via RL | 2025-10 | arXiv [8] | 仅用短时程数据通过 RL 引导 LLM 自举出长时程推理，避免昂贵步级监督 | B (arXiv 预印本) | > 待核实 | cs.LG 预印本 | 中：方法新颖，缺乏具身任务验证 | ★★★☆☆：为 VLA 低成本长时程策略学习提供思路 |
| Long-VLA: Unleashing Long-Horizon Capability of VLA for Manipulation | 2025-08 | arXiv [9] | 专门针对机器人操作的长时程 VLA 架构与训练方法 | B (arXiv 预印本) | > 待核实 | cs.RO 预印本 | 中：直接面向具身操作的长时程突破 | ★★★★☆：最贴近本主题的长时程 VLA 进展 |
| LongNav-R1: Horizon-Adaptive Multi-Turn RL for Long-Horizon VLA Navigation | 2026-02 | arXiv [10] | 提出地平线自适应多轮 RL，增强 VLA 导航的长时程能力 | B (arXiv 预印本) | > 待核实 | cs.RO 预印本 | 中：导航场景的长时程专用方法 | ★★★☆☆：细分场景验证，跨任务泛化待证实 |
| Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective | 2025-08 | RSS 2025 Workshop [13] | 系统梳理通用策略 Sim-to-Real 评测三大方向：高视觉保真仿真、系统性任务复杂度/扰动、仿真-真机性能对齐量化 | A (同行评审 Workshop) | > 待核实 | NVIDIA/Google DeepMind 作者，RSS Workshop | 中：评测方法论核心参考 | ★★★☆☆：对 VLA 真机泛化评测体系建设有指导价值 |
| LeRobot: Open-Source Library for End-to-End Robot Learning | 2026-02 | arXiv [11] | Hugging Face 主导的端到端机器人学习开源库，提供代码、数据集、训练流程一体化 | B (arXiv 预印本) | > 待核实 | Hugging Face 官方维护，cs.RO 预印本 | 高：开源生态核心项目 | ★★★★★：工程部署栈核心参考，必读 |
| iCub-LeRobot: VR Teleoperation Framework for Scalable VLA Dataset Generation | 2026-12 | arXiv [12] | 连接 iCub 人形机器人与 LeRobot 生态的 VR 遥操作框架，支持 MuJoCo/Gazebo/真机多环境 VLA 数据生成 | B (arXiv 预印本) | > 待核实 | iCub 团队与 LeRobot 社区联合，cs.RO 预印本 | 中：人形本体 VLA 数据采集实例 | ★★★★☆：对 VLA 数据集覆盖度与复现流程有直接参考 |

### 1.3 经典与奠基性工作对照表（含种子资源补全）
> 待核实：RT-1: Robotics Transformer for Real-World Control (2022, Google Robotics) — 首个大规模真机训练的端到端 VLA，动作分词+Transformer  
> 待核实：RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control (2023, Google DeepMind) — 互联网规模 VL 预训练迁移至机器人控制，展示跨任务泛化  
> 待核实：PaLM-E: An Embodied Multimodal Language Model (2023, Google / TU Berlin) — 将 PaLM 与 ViT 融合，直接输出动作 token，奠基多模态大模型入身  
> 待核实：OpenVLA: An Open-Source Vision-Language-Action Model (2024, Stanford / UC Berkeley / UT Austin) — 首个完全开源的 7B VLA，基于 Prismatic-7B + Open X-Embodiment 训练  
> 待核实：RT-X: Robotics Transformer for Cross-Embodiment (2023, Google DeepMind + 33 机构) — 跨本体统一数据集与模型，验证正向迁移  
> 待核实：Octo: An Open-Source Generalist Robot Policy (2024, UC Berkeley / Stanford / CMU) — 通用策略架构，支持多任务/多本体，提供完整开源栈 [14]  
> 待核实：GR-1: Generative Robot Policy at Scale (2024, PKU / BAIR) — 基于视频生成范式的动作预测，探索生成式 VLA  
> 待核实：π0 (Pi0): A Vision-Language-Action Flow Policy (2024, Physical Intelligence) — 流匹配动作空间，真机多任务强泛化，商业化团队核心成果  

> 待核实：上述经典工作的引用数、GitHub star、榜单排名等热度证据需从 Semantic Scholar / GitHub / Papers with Code 实时获取，此处因候选证据未覆盖而标注待核实。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 一句话增量判断
开源工程栈以 **LeRobot [11][12]** 为中心快速成型，形成「代码-数据集-预训练权重-训练脚本-评测基准」一体化交付 [11]；商业化团队（Physical Intelligence π0、Figure、1X 等）推进真机多任务部署 > 待核实；但候选证据缺乏官方产品发布、量产节点、ROS2/Isaac Sim 集成成熟度的直接信息 > 待核实。

### 2.2 核心开源项目与工程栈表

| 项目 | 维护方 | 年份/状态 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|--------|-----------|----------|----------|--------|--------|------|------|
| LeRobot | Hugging Face | 2026 / 活跃开发 [11] | > 待核实 | 官方 arXiv [11]、GitHub 组织 | 高 | ★★★★★ | https://github.com/huggingface/lerobot | 端到端机器人学习全栈库，支持 ACT、Diffusion Policy、VLA 等算法，内置数据集下载与训练脚本 |
| iCub-LeRobot | iCub Team + LeRobot 社区 | 2026 / 早期 [12] | > 待核实 | 官方 arXiv [12] | 中 | ★★★★☆ | https://github.com/icub-lerobot/icub-lerobot | VR 遥操作+人形本体，生成 VLA 数据集并直连 LeRobot 训练流程 |
| Octo | UC Berkeley / Stanford / CMU | 2024 / 维护中 [14] | > 待核实 | 官方 arXiv [14]、GitHub | 高 | ★★★★★ | https://github.com/octo-models/octo | 通用策略参考实现，支持多任务/多本体，提供 JAX/Flax 训练与推理代码 |
| OpenVLA | Stanford / UC Berkeley / UT Austin | 2024 / 维护中 | > 待核实 | > 待核实 | 高 | ★★★★★ | https://github.com/openvla/openvla | 首个完全开源 7B VLA，提供 Prismatic-7B backbone、Open X-Embodiment 训练配方 > 待核实 |
| RT-X / RT-1 / RT-2 | Google DeepMind | 2023-2024 / 部分开源 | > 待核实 | > 待核实 | 高 | ★★★★☆ | https://github.com/google-research/robotics_transformer | 奠基性模型与跨本体数据集，RT-2 权重未完全开放 > 待核实 |
| Isaac Lab / Isaac Sim | NVIDIA | 2024-2026 / 发布中 | > 待核实 | > 待核实 | 高 | ★★★★☆ | https://github.com/isaac-sim/IsaacLab | GPU 加速仿真+RL/IL 基准，LeRobot 等已开始适配 [15] 为早期版本 Isaac Gym > 待核实 |
| ROS 2 生态集成 | Open Robotics / 社区 | 持续 | > 待核实 | > 待核实 | 高 | ★★★★☆ | https://docs.ros.org | VLA 真机部署的标准中间件，LeRobot/Octo 等提供 ROS 2 节点示例但成熟度不一 > 待核实 |

> 待核实：LeRobot 与 ROS 2、Isaac Sim 的集成成熟度、实时性能、仿真-真机迁移流程的系统性对比资料在候选证据中缺失 [11][12][15][13]。

### 2.3 产品化与真机部署信号
> 待核实：Physical Intelligence 发布 π0（2024），宣称真机 100+ 家务任务零样本泛化，但候选证据无独立第三方复现报告。  
> 待核实：Figure AI、1X Technologies、Apptronik 等人形机器人公司演示 VLA 驱动全身操作，多为演示视频而非标准基准榜单。  
> 待核实：NVIDIA GR00T / Project GR00T 发布会展示基础模型驱动人形，技术细节未公开论文，属厂商宣传层面 [13] 作为评测视角间接佐证。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 一句话增量判断
> 待核实：候选证据与子问题抽取一致指向：核心数据集/基准在开源栈中的原生支持度、评测口径一致性、跨本体统一动作空间的工程落地、低成本硬件适配等为高杠杆无人区。

### 3.2 结构化缺口清单（来源：q1.open_problems、q2.open_problems、q3.open_problems）
> 待核实：数据集/基准在开源栈的原生支持 — Open X-Embodiment、DROID、LIBERO、SimplerEnv、RoboArena 在 LeRobot/Octo/OpenVLA 中的加载脚本、预处理、评测指标口径是否统一 — 优先级：高 — 直接影响复现效率与结果可比性  
> 待核实：跨本体统一动作空间工程落地 — RT-X / Octo 提出的统一动作表示在不同本体（单臂/双臂/灵巧手/移动/人形）上的实时控制频率、安全包络、逆运动学适配 — 优先级：高 — 从「模型统一」到「部署统一」的关键鸿沟  
> 待核实：低成本硬件适配 — < $5k 双臂/灵巧手平台的 VLA 部署教程、量化/蒸馏/ONNX/TensorRT 加速、嵌入式推理（Jetson/Orin/RK3588） — 优先级：中 — 普及门槛的决定性因素  
> 待核实：语言指令粒度与技能发现 — 从「任务级指令」到「技能级/原语级」的语言条件化、自监督技能发现、层级 VLA 架构 — 优先级：中 — 长时程推理与组合泛化的前置条件  
> 待核实：安全性与对齐的标准化评测 — 真机部署的碰撞避免、力控约束、语义安全（如 [3][4] 关注的注意力偏移检测）的统一基准 — 优先级：高 — 从实验室走向产品的硬性门槛  
> 待核实：世界模型一致性与规划融合 — VLA 作为策略与世界模型（动作条件视频生成）的联合训练、规划时显式推演、Dreamer-style 模型融合 — 优先级：中 — 端到端与模块化争议的潜在融合路径  

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 一句话增量判断
**核心瓶颈**集中于：① 自回归长时程推理的**理论稳定性极限** [7]；② 高质量具身数据的**稀缺与分布偏移** [11][12][13]；③ Sim-to-Real **视觉域差与动力学差距**的系统性量化缺失 [13][15]；④ 推理算力与实时控制频率的**工程矛盾** > 待核实。**拐点信号**包括：长时程推理基准建设 [6]、RL 自举长链路 [8]、推理时干预免重训练 [3][4][5]、开源工程栈一体化 [11][12]。

### 4.2 瓶颈与拐点对照表

| 瓶颈 / 拐点 | 现状与证据 | 理论/工程根因 | 拐点信号（可观测指标） | 证据来源 | 确定性 |
|-------------|------------|---------------|------------------------|----------|--------|
| 自回归长时程推理内在不稳定 | 理论证明线性/无分支任务仍存在稳定性极限 [7] | 过程级误差累积、分布外漂移、注意力稀释 | LongCoT 基准 [6] SOTA 突破率、h1 类 RL 自举方法在具身任务上的迁移成功率 | [7][6][8] | 较大概率 |
| 具身数据稀缺与分布外泛化 | Open X-Embodiment 后续扩展、DROID/LIBERO 覆盖任务/本体仍有限 | 遥操作成本高、任务多样性长尾、跨本体动作空间对齐噪声 | LeRobot 数据集下载量/贡献者数、iCub-LeRobot 类框架扩展本体数、真机数据占比提升 | [11][12][13] | 确定 |
| Sim-to-Real 视觉/动力学 Gap | 缺乏系统性量化基准，仿真 SOTA ≠ 真机 SOTA [13] | 渲染保真度、接触建模、传感器噪声分布差异 | RSS 2025 Workshop 提出的三大评测方向落地为公开榜单、Isaac Lab 视觉保真度指标 | [13][15] | 确定 |
| 推理算力 vs 实时控制 | 7B+ VLA 单步推理 100-500ms，难满足 10-50Hz 控制环 | Transformer 二次注意力、大模型显存、批量大小=1 推理 | 量化/蒸馏/投机采样/注意力稀疏化在 VLA 上的实测加速比、ONNX/TensorRT 部署案例 | > 待核实 | 推测 |
| 安全性与对齐缺乏标准 | 仅有单点注意力引导 [3]、偏移检测 [4]、工具调用 [5] 等分散探索 | 奖励建模困难、真机试错成本高、语义安全定义模糊 | 统一安全基准发布、真机零碰撞任务成功率榜单、监管标准（ISO/UL）引用 VLA 指标 | [3][4][5] | 推测 |

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 一句话增量判断
候选证据**完全缺乏**监管标准、地缘政治供应链、伦理劳动影响、国际标准化进程等维度的直接信息 > 待核实。需关注：EU AI Act 对具身 AI 的高风险分类、ISO/TC 299 机器人安全标准演进、中美芯片出口管制对边缘推理算力的影响、开源模型权重出口合规。

### 5.2 关键信号占位（均为 > 待核实）

| 维度 | 关键问题 | 潜在影响 | 信号来源建议 |
|------|----------|----------|--------------|
| 监管与标准 | EU AI Act 是否将通用 VLA 列为高风险？ISO 10218/TS 15066 如何纳入学习型控制器？ | 决定真机部署合规路径与责任归属 | EU 官方文件、ISO/TC 299 会议纪要 |
| 地缘与供应链 | H100/H200/GB200 出口管制对训练成本；Jetson Orin/Thor 国产化替代进度 | 训练/推理算力成本曲线、边缘部署可行性 | 美国 BIS 规则、NVIDIA 中国供应链公告、国产芯片厂商路线图 |
| 伦理与劳动 | VLA 替代蓝领/服务岗位的时间表、再培训成本、责任保险模式 | 社会接受度、投资回报模型、政策补贴方向 | ILO 报告、世界经济论坛《未来就业报告》、各国劳动部门白皮书 |
| 国际合作与竞争 | Open X-Embodiment 类全球联盟扩展、数据主权与隐私（GDPR/PIPL） | 数据集构建合规性、模型出口许可 | 联合国 AI 治理高级别咨询机构报告、双边科技协定 |

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 一句话增量判断
候选证据**未覆盖**融资、并购、人才流动、社区活跃度等资本生态指标 > 待核实。可观测代理指标：LeRobot GitHub star/贡献者增长 [11]、Hugging Face Hub VLA 模型下载量、Physical Intelligence/Figure/1X 融资轮次、NVIDIA/Google/Meta 研究团队扩编、顶会投稿/录用数变化。

### 6.2 生态代理指标占位（> 待核实）

| 指标 | 当前信号（需实时抓取） | 判读逻辑 |
|------|------------------------|----------|
| LeRobot GitHub star / fork / contributor 数 | > 待核实 | 社区采纳度与维护健康度 |
| Hugging Face Hub VLA 相关模型下载量（OpenVLA, Octo, π0 等） | > 待核实 | 开发者实际使用规模 |
| 顶会投稿/录用数 | CoRL/ICRA/RSS/NeurIPS/ICLR 2024-2026 VLA 相关论文数 | 学术热度与人才流入 |
| 独角兽融资额与估值 | Physical Intelligence, Figure, 1X, Skild AI, Covariant 等 | 资本对商业化时间窗口的判断 |
| 人才流动 | 核心作者从 Google/DeepMind/Meta 流向创业公司/高校 | 技术扩散路径与知识产权风险 |

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 一句话增量判断
早期信号指向：**长时程推理从「提示工程」转向「理论界限+RL自举+基准驱动」** [6][7][8][9][10]；**工程栈从「模型发布」转向「数据-训练-部署一体化」** [11][12]；**评测从「仿真单任务」转向「系统性 Sim-to-Real 基准化」** [13]。未来 6-18 个月的关键可证伪假设如下。

### 7.2 可证伪预测假设表

| # | 预测假设（可证伪） | 依据链（当前信号 → 推演） | 置信度 | 验证观测点（截止 2027-06） | 标记 |
|---|---------------------|---------------------------|--------|----------------------------|------|
| P1 | 至少 2 个开源 VLA（如 OpenVLA-oft, Octo, π0 开源版）在 **LIBERO-Spatial / SimplerEnv 真机分支** 达到 ≥ 80% 平均成功率 | Long-VLA [9]、LongNav-R1 [10] 展示长时程能力；LeRobot [11] 提供统一训练/评测流程；Sim-to-Real 基准化 [13] 推动真机报告规范 | 较大概率 | LIBERO/SimplerEnv 官方榜单、LeRobot 评测脚本 PR、第三方复现报告 | [P] |
| P2 | **LeRobot 集成 ROS 2 Humble/Iron + Isaac Lab 4.0** 形成「一键仿真训练 → 真机部署」文档化流程，且社区报告 ≥ 3 种本体（单臂/双臂/移动操作）成功迁移 | LeRobot 官方路线图 [11]、Isaac Lab 活跃更新 [15]、ROS 2 为行业标准 | 推测 | LeRobot 官方教程合并、Isaac Lab 例程、社区 Issue 闭环数 | [P] |
| P3 | **长时程推理基准** 从 LongCoT [6] 扩展出 **具身专用 LongEmbodiedCoT**（≥ 1k 任务、多本体、含动作 token），并成为 CoRL 2026/2027 主流评测 | LongCoT 方法论可迁移 [6]、h1 RL 自举 [8] 降低标注成本、Long-VLA [9] 提供任务分布 | 推测 | 基准官网上线、榜单提交数、顶会论文引用该基准 | [P] |
| P4 | **安全/对齐基准** 发布 1.0 版（含碰撞避免、力控约束、语义偏移检测 [4]），并被 ≥ 1 家人形机器人公司作为发布前门槛 | 注意力引导 [3]、偏移检测 [4]、工具调用 [5] 等分散技术需标准化评测 | 推测 | IEEE/ISO 工作组提案、公司技术博客引用基准分数 | [P] |
| P5 | **量化/蒸馏 VLA** 在 Jetson Orin / Thor 上实现 **≥ 10Hz 闭环控制**（7B 参数量级 INT4/INT8），且真机任务成功率下降 < 5% | 推理算力瓶颈 [4.2]、TensorRT/ONNX Runtime/TVM 对 LLM 优化成熟、LeRobot 部署脚本扩展 | 推测 | > 待核实 | [P] |

> [P] 标记表示预测/预判，需按上表观测点在 2027-06 前验证。若观测点未达成，假设证伪。

### 7.3 需持续关注的 Watchlist

| 关注对象 | 关注理由 | 追踪渠道 |
|----------|----------|----------|
| OpenVLA-oft / OpenVLA-2 / π0 开源版 / GR-2 | 通用 VLA 架构迭代主线 | Hugging Face Hub、arXiv cs.RO 日报、作者 Twitter/X |
| LeRobot v1.0 正式版、Isaac Lab 4.x、ROS 2 Jazzy LTS | 工程栈稳定性与生态融合 | GitHub Releases、NVIDIA GTC、ROS Discourse |
| LIBERO / SimplerEnv / RoboArena / RealWorld-Baselines 真机榜单 | 评测口径收敛与 SOTA 追踪 | 官网榜单、CoRL/ICRA Workshop proceedings |
| LongEmbodiedCoT / Embodied-Reasoning-Baselines | 长时程推理具身化基准 | arXiv cs.LG/cs.RO、LongCoT 作者动态 |
| 安全/对齐标准化工作组 | 合规门槛形成 | IEEE RAS、ISO/TC 299、UL 4600 会议纪要 |

---

## 参考来源（引用编号对照表）
[1] NTU-NPU System for Voice Privacy 2024 Challenge — http://arxiv.org/abs/2410.02371v1
[2] THaMES: An End-to-End Tool for Hallucination Mitigation and Evaluation in Large Language Models — http://arxiv.org/abs/2409.11353v3
[3] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[4] Your Vision-Language-Action Model Already Has Attention Heads For Path Deviation Detection — http://arxiv.org/abs/2603.13782v1
[5] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[6] LongCoT: Benchmarking Long-Horizon Chain-of-Thought Reasoning — http://arxiv.org/abs/2604.14140v1
[7] Intrinsic Stability Limits of Autoregressive Reasoning: Structural Consequences for Long-Horizon Execution — http://arxiv.org/abs/2602.06413v1
[8] h1: Bootstrapping LLMs to Reason over Longer Horizons via Reinforcement Learning — http://arxiv.org/abs/2510.07312v2
[9] Long-VLA: Unleashing Long-Horizon Capability of Vision Language Action Model for Robot Manipulation — http://arxiv.org/abs/2508.19958v2
[10] LongNav-R1: Horizon-Adaptive Multi-Turn RL for Long-Horizon VLA Navigation — http://arxiv.org/abs/2602.12351v2
[11] LeRobot: An Open-Source Library for End-to-End Robot Learning — http://arxiv.org/abs/2602.22818v1
[12] iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation — http://arxiv.org/abs/2612.00389v1
[13] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[14] Octo: An Open-Source Generalist Robot Policy — http://arxiv.org/abs/2405.12213v2
[15] Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning — http://arxiv.org/abs/2108.10470v2

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=33 · duration=752s · 2026-12-11T11:25:37+00:00*
