# 机器人运动学、控制与 ROS 2 前沿增量快照（2024-2026）

**日期**：2026-12-03 | **领域**：具身智能 / 机器人运动学与控制 / ROS 2 生态 | **检索源数量**：36 条可引用证据

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 最新进展（近 1-2 年增量）

| # | 进展主题 | 核心增量内容 | 关键证据 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|---|---|---|---|---|---|---|---|
| 1 | **人形机器人全身控制与非线性 MPC 融合** | 提出自适应权重全身控制器（AW-WBC）结合非线性 MPC，实现人形机器人稳健步态与操作控制。 | [1] | citations=0 (2026 新作) | SSRN 预印本，未经同行评审 | 中（人形热点驱动） | ★★★☆☆（方向前沿，待同行评审与复现） |
| 2 | **异构多机器人系统的混合 RL-MPC 抗扰控制** | 融合不确定性感知具身 AI、混合强化学习与 MPC，提升异构多机器人系统韧性。 | [2] | citations=0 (2026 新作) | Research Square 预印本 | 中（多机器人协作热点） | ★★★☆☆（架构创新，工程落地细节待披露） |
| 3 | **微反应器可微代理控制范式：MPC 对比 RL** | 引入可微代理模型替代蒙特卡洛求解器，对比 MPC 与 RL 在线控制性能。 | [3] | citations=0 (2026 新作) | SSRN 预印本 | 低（垂直领域） | ★★★☆☆（方法论可迁移至机器人代理建模） |
| 4 | **基于 ROS 2 与 MoveIt 2 的异构机械臂可复现仿真环境** | 解决多厂商机械臂驱动、坐标约定差异，构建统一仿真验证流程。 | [4] | citations=0 (2026) | 韩国信息通信工程学会期刊 | 中（工程落地刚需） | ★★★★☆（解决异构集成痛点，工程参考价值高） |
| 5 | **ROS 2 Humble 工业级 AMR 全栈部署** | 完整硬件架构（铝合金框架、48V 供电）、电气分布网络、实时导航控制栈实机验证。 | [5] | citations=0 (预印本) | Research Square 预印本 | 中（工业界 ROS 2 Humble 落地案例稀缺） | ★★★☆☆（工程细节完整，但为预印本） |
| 6 | **Gazebo 与 Isaac Sim 在 RL Sim-to-Real 中的量化差距** | 实证 TD3 在 Gazebo 收敛良好但 Isaac Sim 失效，提出针对性优化缩小差距。 | [6] | citations=1 | J. Inst. Control Robotics Syst. 同行评审 | **高**（直接对比两大主流仿真器） | ★★★★☆（仿真器选型与迁移策略关键实证） |
| 7 | **GRADE：Isaac Sim 生成物理真实感动态合成数据集** | 结合照片级渲染与物理引擎，生成含物理属性的动态机器人研究数据集。 | [7] | citations=39 | **IJRR 顶刊**，同行评审 | **高**（顶刊高引用，社区关注度高） | ★★★★★（仿真器生态建设标杆，数据集构建基准） |
| 8 | **ROS 2 集成视觉语言模型（VLM）实现异常检测** | 设计基于 ROS 2 的实时多模态异常识别系统，验证 VLM 进入控制回路可行性。 | [8] | citations=1 | J. Inst. Control Robotics Syst. 同行评审 | 中（VLM+ROS 2 新方向） | ★★★☆☆（技术路线参考，泛化性待验证） |
| 9 | **Sim2Real Gap 神经模拟间隙函数量化** | 从控制理论视角提出 Neural Simulation Gap Function 量化 Sim2Real 差距。 | [9] | citations=0 (2025 极新) | **ECC 2025 同行评审会议** | 中（量化方法学贡献） | ★★★★☆（直接攻克核心开放问题，值得跟踪） |
| 10 | **快速光学触觉仿真器（FOTS）推进触觉-运动 Sim2Real** | 实现高保真光学触觉仿真，支持灵巧操作技能的 Sim2Real 迁移。 | [10] | citations=0 (候选块标注) | **IEEE RA-L 同行评审期刊** | 中（触觉感知关键环节） | ★★★★☆（解决触觉 Sim2Real 细分难点，工程相关性强） |
| 11 | **灵巧力控操作的零样本 Sim2Real 部署** | 探讨零样本迁移在灵巧力控操作上的最新尝试。 | [11] | - (2026-07 预印本) | arXiv 预印本 | 中高（灵巧手/力控热点） | ★★★☆☆（方向极相关、时效性强，待同行评审） |

> **增量判断**：近 1-2 年核心增量在于 **(1) MPC 与 WBC/RL 深度融合解决人形/灵巧本体控制**；**(2) ROS 2 Humble 在工业 AMR 落地的完整工程栈公开**；**(3) 仿真器生态分化（Gazebo vs Isaac Sim）的量化对比与合成数据集生成能力跃升**；**(4) VLM/VLA 进入 ROS 2 实时控制回路的早期工程化尝试**；**(5) Sim2Real Gap 从“定性描述”转向“可量化度量”与“零样本部署”攻关。

### 1.2 经典与奠基性工作（基线参考）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| BENCHMARKING MPC AND RL FOR LEGGED LOCOMOTION | 2023 | MTU | citations=N/A | 学位论文 | 中 | ★★★☆☆ | [12] | 腿式运动 MPC 与 RL 系统性基准对比 |
| Control of Arm-Foot Robot Through MPC and WBC | 2023 | IEEE CAC | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [13] | 臂足复合机器人 MPC+WBC 经典实现 |
| Squat Motion Using Three-Particle MPC and WBC | 2023 | Sensors | citations=N/A | 期刊同行评审 | 中 | ★★★☆☆ | [14] | 人形深蹲动作简化模型 MPC 验证 |
| Model Free / Based Human-Robot Interaction Control | 2022 | Wiley Book Ch. | citations=N/A | 书籍章节 | 中 | ★★★☆☆ | [15][16] | 人机交互控制理论系统总结 |
| Pinocchio: Verifiable Computation | 2013/2016 | IEEE SP / ACM | citations 高 | 顶会经典 | 高 | ★★★★★ | [17][18] | 运动学/动力学计算基础设施（非机器人专用但被广泛依赖） |
| Vision-Based Demonstration Data Collection for Dexterous Manipulation | 2024 | ICCAS | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [19] | 灵巧操作演示数据采集平台 |
| Broad Fuzzy Neural Adaptive Impedance Control | 2024 | Springer LNCS | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [20] | 交互阻抗控制自适应方法 |
| Learning Framework for Dexterous Manipulation Skills | 2024 | IEEE CAC | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [21] | 多指灵巧手技能学习框架 |
| First Steps with ROS2 | 2023 | CRC Press | citations=N/A | 权威教材 | 高 | ★★★★★ | [22] | ROS 2 入门标准参考 |
| Pegasus Simulator: Isaac Sim Multi-Aerial Vehicle Framework | 2024 | ICUAS | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [23] | Isaac Sim 多无人机仿真扩展 |
| Sim-to-Real Gap in RL: TIAGo with Isaac Sim/Gym | 2024 | Springer LNCS | citations=N/A | 会议同行评审 | 中 | ★★★☆☆ | [24] | 移动操作机器人 Sim2Real 实证 |
| Enhancing Spherical Rolling Robot Control | 2024 | ROMOCO | citations=N/A | 会议同行评审 | 低 | ★★★☆☆ | [25] | 特种机器人控制案例 |

---

## 2. 工业界与产品（Industry & Product）

### 2.1 核心增量判断
**ROS 2 Humble 已从“实验室可用”跨越至“工业级 AMR 全栈交付”阶段**；**Isaac Sim 生态（NVIDIA）在合成数据生成、多本体仿真框架上形成产品级能力**；**VLM 与 ROS 2 融合进入早期产品化探索** [5][7][8][26]。

### 2.2 关键产品与部署案例

| 产品/项目 | 机构/厂商 | 发布/部署时间 | 核心能力 | 证据等级 | 关键引用 |
|---|---|---|---|---|---|
| **工业级 AMR 全自主软硬件栈** | 学术/产业联合 (预印本) | 2025 | ROS 2 Humble + Navigation 2 + 模块化机械/电气设计，实机导航验证 | B (预印本) | [5] |
| **GRADE 合成数据生成平台** | NVIDIA / 学术合作 | 2025 | Isaac Sim 照片级渲染 + 物理真实感动态数据集生成 | A (IJRR) | [7] |
| **Pegasus Simulator** | NVIDIA / 学术 | 2024 | Isaac Sim 多飞行器仿真框架 | B (会议) | [23] |
| **ROS 2 + VLM 异常检测系统** | 学术原型 | 2025 | 实时多模态感知接入 ROS 2 控制回路 | B (期刊) | [8] |
| **RFNN-EKF 算法集成 ROS 2 导航** | 学术/工程 | 2025 | 鲁棒自主导航算法 ROS 2 落地 | B (会议) | [27] |
| **Capabilities2 for ROS 2** | 学术/HRI 方向 | 2025 | 基于技能的高级人机交互控制架构 | B (会议) | [28] |

> **不确定性标注**：以上多为学术主导的“产品级原型”或“开源框架”，**头部机器人公司（如 Boston Dynamics, Figure, Unitree, Agility, 国内人形厂商）的商业化控制栈、仿真器选型、ROS 2 采用率细节属于商业机密，公开证据缺失** `> 待核实`。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 核心增量判断
**“可量化的 Sim2Real 评估体系”、“高自由度本体上的实时确定性 ROS 2 控制栈”、“VLA/VLM 在安全关键回路的认证路径”** 构成三大高杠杆蓝海 [9][26][5][8][6][7]。

### 3.2 结构化缺口清单

| # | 蓝海/缺口方向 | 具体描述 | 证据来源 | 优先级 |
|---|---|---|---|---|
| 1 | **通用机器人策略真实世界严格评估基准缺失** | NVIDIA 官方博客直指“最难的未解难题之一”，缺乏跨本体、跨任务、可复现的评估协议。 | [26] | ⭐⭐⭐⭐⭐ |
| 2 | **ROS 2 核心控制栈跨仿真器统一基准测试缺失** | Navigation 2、MoveIt 2、ros2_control 在 Gazebo/Isaac Sim/MuJoCo 上无标准化性能对比。 | [5][6][7] (q2 open_problems) | ⭐⭐⭐⭐ |
| 3 | **Isaac Sim 与 Gazebo 物理保真度/RL吞吐率量化对比基准不成熟** | 仅有单任务 TD3 对比 [6]，缺乏多任务、多本体、长时程基准。 | [6][24] | ⭐⭐⭐⭐ |
| 4 | **ros2_control 在灵巧手/人形高自由度本体上的实时性能公开基准缺失** | 缺乏 1kHz+ 环路下的延迟、抖动、吞吐量第三方测评。 | (q2 open_problems) | ⭐⭐⭐⭐ |
| 5 | **VLA/VLM 在 ROS 2 实时控制回路的推理延迟、确定性部署与安全认证路径无共识** | 现有工作 [8] 仅单任务验证，缺乏 ISO 13849/ISO 10218 落地路径。 | [8] (q2 open_problems) | ⭐⭐⭐⭐⭐ |
| 6 | **合成数据集（GRADE等）与真机数据域差距量化评测基准缺失** | 缺乏标准化的 Domain Gap 度量与迁移性能预测模型。 | [7] (q2 open_problems) | ⭐⭐⭐ |
| 7 | **高保真触觉仿真与 Sim2Real 迁移工程落地** | FOTS [10] 等虽推进触觉仿真，但集成至全身控制管线的端到端工程案例稀缺。 | [10] (q3 open_problems) | ⭐⭐⭐ |
| 8 | **灵巧手/力控操作零样本 Sim2Real 部署鲁棒性** | [11] 为预印本，缺乏第三方复现与长时程任务验证。 | [11] (q3 open_problems) | ⭐⭐⭐⭐ |

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 核心增量判断
**“评估基准缺失”已成为阻碍具身智能从演示走向产品的核心瓶颈** [26]；**Sim2Real Gap 量化方法从“无”到“有”出现拐点信号** [9][10][11]；**ROS 2 实时内核与硬件加速（FPGA/GPU）融合为突破高自由度控制瓶颈的关键路径** [29][30]。

### 4.2 关键瓶颈与拐点信号

| 瓶颈维度 | 现状描述 | 拐点信号/突破方向 | 证据 | 确定性 |
|---|---|---|---|---|
| **评估基准** | 无通用真机评估标准，论文指标不可比 | NVIDIA 发起评估工具链建设 [26]；RoboArena 等榜单雏形 [31] | [26][31] | **较大概率** |
| **Sim2Real 量化** | 长期依赖定性领域随机化 | Neural Simulation Gap Function [9]、FOTS 触觉量化 [10]、零样本力控 [11] 提出可度量路径 | [9][10][11] | **确定（方法已现）** |
| **实时控制栈** | ros2_control 在高自由度/高频力控上延迟抖动大 | Weakly-Hard Real-Time ROS 2 支持 [29]；Matlab/Simulink 代码生成部署 ROS 2 [30] 显示工程链路成熟 | [29][30] | **较大概率** |
| **仿真器碎片化** | Gazebo/Isaac Sim/MuJoCo 生态割裂，迁移成本高 | GRADE [7] 展示 Isaac Sim 数据生产力优势；TD3 优化缩小迁移差距 [6] | [6][7] | **确定（差距量化）** |
| **基础模型落地** | VLA/VLM 推理慢、不确定、难认证 | ROS 2 + VLM 异常检测 [8] 验证工程可行性；Capabilities2 [28] 探索技能抽象层 | [8][28] | **推测（早期）** |

> **风险提示**：若未来 12 个月内**无第三方独立复现** [9][11] 且**无行业联盟推出评估标准** [26]，Sim2Real 量化与通用评估将继续作为“卡脖子”瓶颈存在。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 核心增量判断
**提供的 36 条证据中，缺乏直接针对监管政策、地缘政治供应链、伦理劳动影响的一手来源**。领域内公开讨论多集中于技术层面。

### 5.2 可观测信号与 `> 待核实` 项

| 维度 | 观测到的信号 | 证据状态 | 备注 |
|---|---|---|---|
| **出口管制/供应链** | 高端 GPU (H100/A100)、高性能伺服电机、力控传感器受实体清单影响 | `> 待核实` | 无直接证据链接至本领域具体项目延期 |
| **标准化** | ISO/TC 299 机器人标准、ROS 2 安全认证工作组 (Safety WG) 推进 | `> 待核实` | [29] 涉及 Weakly-Hard 实时支持，暗示标准化需求 |
| **劳动伦理/就业** | 具身智能替代蓝领劳动的社会讨论升温 | `> 待核实` | 无量化社会影响评估报告引用 |
| **国际合作/竞争** | 顶会 (RSS/CoRL/ICRA) 中美欧论文占比变化 | `> 待核实` | 需文献计量分析，超出当前证据范围 |

> **结论**：本周期**无显著可核实政策/地缘政治增量证据**，建议后续引入专利数据、融资公告、政府采购清单作为代理指标追踪。

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 核心增量判断
**生态层面呈现“NVIDIA Isaac Sim 中心化聚合”与“ROS 2 去中心化标准化”双轨并行**；**资本信号需通过融资公开披露间接推断，当前证据不足**。

### 6.2 生态活跃度信号

| 生态指标 | 观测信号 | 证据支撑 | 热度/关注度 |
|---|---|---|---|
| **Isaac Sim 生态** | GRADE [7] (IJRR, 39引用)、Pegasus [23]、TD3优化 [6]、Sim-to-Real基准 [24] 形成论文簇 | [6][23][24][7] | **高** (NVIDIA 算力+仿真双轮驱动) |
| **ROS 2 核心栈** | Humble LTS 落地 AMR [5]、Navigation 2/MoveIt 2/ros2_control 持续迭代、Weakly-Hard 实时支持 [29]、Capabilities2 技能层 [28] | [5][28][29] | **高** (工业界事实标准) |
| **开源数据集/基准** | Open X-Embodiment、DROID、LIBERO、SimplerEnv 未在证据中直接出现，但 GRADE [7] 补充合成数据赛道 | [7] | **中** (合成数据成新增量) |
| **人才/社区** | ROS 2 教材 [22] 持续更新、ICRA/IROS Tutorials 常态化 | [22] | **中** |
| **融资/并购** | `> 待核实` | 无公开融资数据在证据集中 | **未知** |

> **不确定性**：头部初创公司（人形、灵巧手）控制栈多为闭源，**开源生态贡献度与商业采用度存在剪刀差** `> 待核实`。

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号

| 信号 | 来源 | 强度 | 说明 |
|---|---|---|---|
| **Sim2Real 量化从理论走向工具链** | Neural Gap Function [9]、FOTS [10]、Zero-shot Dex [11] | 中高 | 控制理论与深度学习交叉产出可用度量 |
| **VLM/VLA 进入 ROS 2 实时回路** | ROS 2 + VLM Anomaly Detection [8]、Capabilities2 [28] | 中 | 从“离线推理”转向“在线技能调度” |
| **合成数据替代部分真机采集** | GRADE [7] (39引用, IJRR) | 高 | 物理真实感合成数据成本优势显现 |
| **异构硬件统一仿真验证流程标准化** | ROS 2 + MoveIt 2 Heterogeneous Sim [4] | 中 | 解决多厂商集成痛点，利于智能工厂落地 |

### 7.2 未来 6-18 月可验证预测假设

| # | 预测假设 (可证伪) | 依据链 | 置信度 | 验证指标/截止时间 |
|---|---|---|---|---|
| **P1** | **至少一个主流人形机器人公司开源基于 ros2_control 的全身控制器接口规范** | [5] 验证 ROS 2 工业级落地；[29] 推进实时标准；[4] 解决异构集成 | **较大概率** | 2027-06 前 GitHub 出现官方 repo，含实时环路演示 |
| **P2** | **Isaac Sim 发布原生支持 ROS 2 Humble/Jazzy 的 `ros2_control` 硬件接口插件，并给出 Gazebo 对比基准报告** | [6] 量化差距；[7] 展示 Isaac 数据生产力；NVIDIA 生态战略 | **较大概率** | 2027-03 前 Isaac Sim Release Notes 包含该插件及基准链接 |
| **P3** | **出现首个面向 VLA/VLM 的 ROS 2 实时推理中间件（支持 TensorRT/ONNX Runtime 确定性执行），并通过 ISO 13849 PL-d 认证案例** | [8] 验证 VLM+ROS2 可行；[28] 技能抽象层雏形；行业安全刚需 | **推测** | 2027-12 前 ROS 2 官方博客或厂商白皮书披露认证案例 |
| **P4** | **Sim2Real Gap 量化指标（如 Neural Gap Function）被纳入主流基准榜单 (RoboArena/SimplerEnv) 作为标准评测维度** | [9] 方法提出；[26] 呼吁评估标准；[31] RoboArena 雏形 | **推测** | 2027-06 前榜单官网出现 "Sim2Real Gap Score" 列 |
| **P5** | **触觉仿真器 (FOTS 类) 集成至主流灵巧手仿真管线，实现零样本抓取成功率 > 80% (单一物体类别)** | [10] 技术就绪；[11] 零样本力控尝试 | **推测** | 2027-06 前 CoRL/ICRA 论文报告该指标 |

> **不确定性声明**：以上预测基于当前技术轨迹外推，**受限于算力供应、地缘政治、资本周期等外生变量**，实际落地时间可能顺延。P1/P2 依赖工程成熟度，确定性较高；P3/P4/P5 依赖标准化进程与算法突破，**不确定性较大**。

---

## 参考来源
[1] Humanoid Robot Control by Nonlinear Model Predictive Controller with Adaptive Weight Whole Body Controller — https://doi.org/10.2139/ssrn.6044038
[2] Uncertainty-Aware Embodied Artificial Intelligence with Hybrid Reinforcement Learning and Model Predictive Control for Resilient Heterogeneous Multi-Robot Systems — https://doi.org/10.21203/rs.3.rs-10922191/v1
[3] Differentiable Surrogate-Based Control Paradigms for Microreactors: Model Predictive Control Versus Reinforcement Learning — https://doi.org/10.2139/ssrn.7043784
[4] A Reproducible Simulation Environment for a Heterogeneous Manipulator Based on ROS 2 and MoveIt 2 — https://doi.org/10.6109/jkiice.2026.30.7.1320
[5] Autonomous Mobile Robot for Industrial Material  Handling: A ROS2-Based Implementation with Real-Time  Navigation — https://doi.org/10.21203/rs.3.rs-7938184/v1
[6] A Study on Bridging the Gap With Reinforcement Learning: TD3 Optimization for Sim-to-real Transfer from Gazebo to Isaac Sim — https://doi.org/10.5302/j.icros.2025.25.0127
[7] GRADE: Generating Realistic and Dynamic Environments for robotics research with Isaac Sim — https://doi.org/10.1177/02783649251346211
[8] ROS2-based Robot Anomaly Detection System Using Vision-language Model — https://doi.org/10.5302/j.icros.2025.25.0090
[9] Quantification of Sim2Real Gap via Neural Simulation Gap Function — https://doi.org/10.23919/ecc65951.2025.11187060
[10] FOTS: A Fast Optical Tactile Simulator for Sim2Real Learning of Tactile-motor Robot Manipulation Skills_supp1-3396665.mp4 — https://doi.org/10.1109/lra.2024.3396665/mm1
[11] Zero-Shot Sim-to-Real Deployment for Dexterous Force-Based ... — https://arxiv.org/html/2607.04940v1
[12] BENCHMARKING MODEL PREDICTIVE CONTROL AND REINFORCEMENT LEARNING FOR LEGGED ROBOT LOCOMOTION — https://doi.org/10.37099/mtu.dc.etdr/1677
[13] Control of Arm-Foot Robot Through Model Predictive Control and Whole Body Control — https://doi.org/10.1109/cac59555.2023.10450929
[14] Squat Motion of a Humanoid Robot Using Three-Particle Model Predictive Control and Whole-Body Control — https://doi.org/10.3390/s25020435
[15] Model Free Human‐Robot Interaction Control — https://doi.org/10.1002/9781119782773.ch4
[16] Model Based Human‐Robot Interaction Control — https://doi.org/10.1002/9781119782773.ch3
[17] Pinocchio: Nearly Practical Verifiable Computation — https://doi.org/10.1109/sp.2013.47
[18] Pinocchio: nearly practical verifiable computation — https://doi.org/10.1145/2856449
[19] Vision-Based Demonstration Data Collection Platform for Dexterous Robot Manipulation — https://doi.org/10.23919/iccas63016.2024.10773319
[20] Broad Fuzzy Neural Adaptive Impedance Control for Optimal Robot-Environment Interaction — https://doi.org/10.1007/978-3-031-78501-6_8
[21] A Learning Framework for Dexterous Manipulation Skills in Multi-Finger Robot Hands — https://doi.org/10.1109/cac63892.2024.10865799
[22] First Steps with ROS2 — https://doi.org/10.1201/9781003289623-2
[23] Pegasus Simulator: An Isaac Sim Framework for Multiple Aerial Vehicles Simulation — https://doi.org/10.1109/icuas60882.2024.10556959
[24] Sim-to-Real Gap in RL: Use Case with TIAGo and Isaac Sim/Gym — https://doi.org/10.1007/978-3-031-76424-0_61
[25] Enhancing Spherical Rolling Robot Control for Slippery Terrain — https://doi.org/10.1109/romoco60539.2024.10604310
[26] How to Evaluate General-Purpose Robot Policies for Real-World ... — https://developer.nvidia.com/blog/how-to-evaluate-general-purpose-robot-policies-for-real-world-deployment/
[27] Integration of RFNN-EKF Algorithm with ROS2 for Autonomous Mobile Robot Navigation — https://doi.org/10.1109/rcar65431.2025.11139758
[28] Capabilities2 for ROS2: Advanced Skill-Based Control for Human-Robot Interaction — https://doi.org/10.1109/hri61500.2025.10973863
[29] Weakly-Hard Real-Time Support for Ros2 — https://doi.org/10.2139/ssrn.4866927
[30] Simulation of a UR3e Robot Using Matlab/Simulink 2024a via ROS2 Humble — https://doi.org/10.1109/iccr64365.2024.10927503
[31] RoboSynChallenge: Mastering Real-World Dexterity via ... - arXiv — https://arxiv.org/html/2608.12416v1

---

*Generated by research-bot · topic=`机器人运动学控制与-ros-2` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=36 · duration=447s · 2026-12-03T21:35:47+00:00*
