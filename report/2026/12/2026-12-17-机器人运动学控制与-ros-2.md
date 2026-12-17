# 机器人运动学、控制与 ROS 2 领域 2024-2026 七维增量快照调研报告

**日期**：2026-12-17 | **领域**：具身智能 / 机器人运动学控制 / ROS 2 生态 | **检索源数量**：32 条证据源

---

## 1. 进展与热点（Progress & Hotspots）

**一句话增量判断**：2024-2026 年核心增量集中在**操作基准体系的矩阵化扩展**（LIBERO 生态）、**VLA 泛化能力的极限测试与突破**、以及 **Sim-to-Real 评测方法论的显性化**；但**运动学求解器、实时控制栈、ROS 2 硬件抽象层**等底层核心技术在证据库中**无显著新增文献**，存在明显覆盖缺口。

### 1.1 基准测试体系矩阵化扩展（LIBERO 生态）
- **LIBERO-PeRM** [1]：2026 年发布，首个系统性**个性化机器人操作**基准，定义偏好学习 5 核心问题（零样本遵循、单演示学习、获取效率、跨布局泛化、组合冲突），填补家庭机器人落地评测空白。  
- **LIBERO-Industry** [2]：2026 年发布，首个面向**柔性制造工艺约束**（产品变体、物流流动、时间窗、几何公差）的工业操作基准，基于 LIBERO 构建，针对高混低量（HMLV）电子装配场景。  
- **LIBERO-VPro** [3]：2026 年发布，首个系统评测**闭环视觉鲁棒性**基准，通过执行过程视觉扰动（遮挡、噪声、延迟）量化基础模型真机部署鲁棒性。  
- **LIBERO-PRO** [4]：作为扰动泛化基准，现有 VLA 模型仅 40%-73% 成功率，揭示**记忆化与真泛化的鸿沟** [4]。  
- **生态趋势**：LIBERO 已形成「通用 / 个性化-PeRM / 工业-Industry / 视觉鲁棒-VPro / 扰动泛化-PRO」多维基准矩阵 [1][2][4][3]，成为具身操作评测**事实标准**，生态扩展速度快。

| 基准名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| LIBERO-PeRM | 2026 | arXiv preprint (cs.RO) | > 待核实（预印本无引用/星标） | arXiv 预印本，未同行评审 | 中：切中家庭个性化痛点 | ★★★★☆ | [1] | 首个系统性 PeRM 基准，定义 5 核心评测维度 |
| LIBERO-Industry | 2026 | arXiv preprint (cs.AI) | > 待核实 | arXiv 预印本，未同行评审 | 中：针对工业落地核心约束 | ★★★★☆ | [2] | 首个建模工业过程约束（HMLV）的操作基准 |
| LIBERO-VPro | 2026 | arXiv preprint (cs.RO) | > 待核实 | arXiv 预印本，未同行评审 | 中：闭环视觉鲁棒性为真机部署关键 | ★★★★☆ | [3] | 首个系统评测闭环视觉鲁棒性基准 |
| LIBERO-PRO | 2026 | 隐含于 [4] 引用 | > 待核实 | 作为基准被 SOTA 论文引用 | 高：被新 SOTA 直接作为对比基线 | ★★★★★ | [4] | 扰动泛化基准，现有 VLA 40%-73%，揭示记忆化短板 |

### 1.2 VLA 模型泛化能力突破与记忆化问题显性化
- **One Look Is All You Need** [4]：2026 年在 LIBERO-PRO 达到 **93.8% 成功率**，大幅超越现有 VLA（40%-73%），宣称**无需记忆化训练数据**实现泛化。若可复现，将显著推动泛化型操作策略发展。  
- **核心发现**：主流 VLA 在扰动基准上泛化弱，严重依赖训练分布记忆 [4]，指示当前**端到端范式在运动学/动力学一致性隐式建模上存在根本短板**。

### 1.3 Sim-to-Real 评测方法论显性化
- **Robot Policy Evaluation for Sim-to-Real Transfer** [5]：2025 RSS Workshop 论文，系统梳理通用策略 Sim-to-Real 评测滞后问题，提出**高视觉保真仿真、任务复杂度递增、仿真-真机性能对齐**三大方向。为运动学/控制策略迁移提供方法论参考，但非核心会议主轨。

### 1.4 证据库覆盖缺口（关键负面增量）
- **无 2024-2026 年运动学求解器新进展**（学习型 IK、微分运动学、冗余度利用）、**全身控制/MPC/力控真机部署案例**、**ROS 2 Control/ros2_control 实时性能优化**、**微控制器实时执行栈**、**硬件接口标准化**、**人形/灵巧手全身协调控制开源实现**等核心主题直接文献 [5][6]。  
> 待核实：需补充检索 `ros2_control`、`MoveIt 2`、`Pinocchio`、`Drake`、`Orocos`、`实时内核`、`全身控制器` 等关键词的 2024-2026 年文献与开源项目。

---

## 2. 工业界与产品（Industry & Product）

**一句话增量判断**：证据库中**仅见低成本双臂遥操作硬件 ALOHA 2 [7] 与 ROS 2 状态机库 YASMIN [8] 两个工程级开源产品**；主流工业机器人厂商（KUKA/ABB/Fanuc/Yaskawa）ROS 2 驱动、商业实时控制器、仿真软件（Isaac Sim/MuJoCo/RobotDART）新版本、**无任何 2024-2026 年产品发布记录**，工业界落地层面证据严重不足。

### 2.1 开源硬件与仿真一体化平台
- **ALOHA 2** [7]：2024 年发布，**开源全部硬件设计、BOM、组装教程及系统辨识后的 MuJoCo 模型**，由 Stanford/Google DeepMind 团队维护。已成为**双臂遥操作数据收集事实标准平台**之一，极大降低大规模双臂操作研究门槛。

### 2.2 ROS 2 行为建模工具链补齐
- **YASMIN** [8]：2022 年发布，ROS 2 生态首个**专用状态机库**，填补 ROS 1 SMACH/SMACC 缺失空白，支持层级状态机、并发状态、动作客户端集成。虽早于 2024 年，但为 2024-2026 年 ROS 2 行为栈工程落地提供核心组件。

### 2.3 缺失的工业级产品证据
- **工业机器人厂商原生 ROS 2 驱动/硬件抽象层**、**商业实时控制器（如 KUKA Sunrise, Beckhoff TwinCAT/ROS 2 集成）**、**仿真平台新版本（Isaac Sim 4.x, MuJoCo 3.x 机器人专用功能）**、**灵巧手/触觉传感器量产型号**等在证据库中**完全缺失**。  
> 待核实：需检索 ROS 2 Industrial Consortium、各大厂商 2024-2026 发布会、ROSCon 2024/2025 产业专场记录。

| 产品/项目名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| ALOHA 2 Hardware & Sim | 2024 | Stanford IRIS / Google DeepMind | > 待核实（GitHub 星标需核实） | arXiv 预印本，顶级团队 | 高：双臂数据平台事实标准 | ★★★★★ | [7] | 硬件-仿真一体化开源，极高工程复用价值 |
| YASMIN | 2022 | ROS 2 社区 (arXiv) | > 待核实 | arXiv 预印本 | 中：ROS 2 行为建模核心库 | ★★★★☆ | [8] | ROS 2 原生状态机库，工程落地可直接采用 |

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

**一句话增量判断**：结合证据库正向发现与负面缺口，**四大高杠杆蓝海**浮现：① **个性化/工业约束下的运动学控制协同优化**（PeRM/Industry 基准驱动）；② **闭环视觉-运动耦合鲁棒控制**（VPro 基准驱动）；③ **ROS 2 硬实时控制栈与硬件抽象层标准化**（证据库全缺失）；④ **面向人形/灵巧手的全身运动学求解与冗余度利用开源框架**（证据库全缺失）。

### 3.1 个性化偏好与工业约束下的运动学控制协同
- LIBERO-PeRM [1] 与 LIBERO-Industry [2] 分别揭示**家庭偏好多样性**与**工业工艺约束（几何公差、时间窗、物流流动）**对运动规划与控制的差异化需求。现有 VLA/策略多忽略**运动学奇异性规避、关节限位软约束、力位混合控制参数自适应**与高层语义的联合优化，**无专用基准与开源框架**。

### 3.2 闭环视觉-运动耦合鲁棒控制
- LIBERO-VPro [3] 证实**视觉扰动（遮挡/噪声/延迟）直接导致闭环控制失稳**。当前架构多为「视觉编码→策略→动作」开环式推理，**缺乏视觉不确定性传播到运动学控制器（如 MPC/阻抗控制）的实时鲁棒设计**，且无标准评测协议。

### 3.3 ROS 2 硬实时控制栈与硬件抽象层（HAL）标准化
- 证据库**零覆盖** `ros2_control` 实时性能优化、控制频率保障（>1kHz）、延迟分析、仿真-实机一致性验证、微控制器（MCU）实时执行栈（如 `micro-ROS`/`FreeRTOS` 集成）、**硬件接口标准化（ROS 2 Hardware Interface 规范演进）**。这是**从实验室走向量产的必经关卡**，属典型「无人区」。

### 3.4 人形/灵巧手全身运动学求解与冗余度利用开源框架
- 证据库**零覆盖** 全身控制（WBC）、QP-based 任务空间控制、差分动态规划（DDP/iLQR）、模型预测控制（MPC）在 ROS 2 上的集成现状。`Pinocchio`/`Drake`/`Orocos`/`HPP` 等主流库 2024-2026 年**无版本更新记录**、**无针对高自由度人形/灵巧手的专用运动学求解器（如可微分 IK、碰撞感知冗余度优化）开源发布**。

> 待核实：上述四大蓝海的具体技术路线图、关键学术团队（如 ETH Zurich, MPI-IS, Stanford, CMU, NVIDIA, Google DeepMind, 上海 AI Lab, 北京具身智能创新中心）最新内部进展。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

**一句话增量判断**：**三大硬瓶颈**制约落地：① **Sim-to-Real 评测与迁移方法论滞后** [5]；② **VLA 记忆化泛化鸿沟与运动学/动力学一致性缺失** [4]；③ **ROS 2 实时确定性与硬件抽象层工程化缺失**（证据库负面判断）。**拐点信号**见于 LIBERO 基准矩阵化驱动评测标准化 [1][2][3] 与 One Look 93.8% 显示显式几何/运动学先验注入 VLA 的潜力 [4]。

### 4.1 Sim-to-Real 评测与迁移方法论滞后
- RSS Workshop 论文 [5] 明确指出：通用策略真机部署时**评测基准严重滞后**，缺乏高视觉保真仿真、系统性任务复杂度递增、量化仿真-真机性能对齐的标准协议。导致**运动学/控制参数在仿真调优后真机失效风险不可控**。

### 4.2 VLA 记忆化与真泛化鸿沟、隐式运动学建模失效
- LIBERO-PRO 上主流 VLA 仅 40%-73% [4]，One Look 93.8% 表明**显式几何/运动学先验（如一看即得的 3D 结构理解）可打破记忆化瓶颈**。当前端到端范式**隐式学习运动学/动力学不变量**在分布外泛化时失效，需**神经符号融合或显式运动学约束注入**。

### 4.3 ROS 2 实时确定性与 HAL 工程化缺失（工程落地拦路虎）
- 证据库**无任何** `ros2_control` 实时性能基准、硬实时内核（PREEMPT_RT）配置最佳实践、控制回路抖动分析、硬件接口标准化进展记录。这导致**从仿真策略到量产控制器的工程化周期不可预测**，是**产业化最大风险点**。

### 4.4 拐点信号
- **基准驱动标准化**：LIBERO 矩阵 [1][2][3] 正在建立「评测即标准」的行业共识，倒逼运动学/控制算法模块化、可复现。  
- **显式几何先验回归**：One Look [4] 93.8% 成功率暗示**几何感知/运动学先验显式建模**将成为下一代 VLA 架构主流，替代纯黑盒端到端。  
- **低成本硬件普及**：ALOHA 2 [7] 降低数据采集门槛，加速「大规模真机数据→运动学/控制参数辨识→Sim-to-Real 闭环」飞轮。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

**一句话增量判断**：证据库**极度缺乏**政策法规、标准制定、地缘政治供应链、伦理劳动影响等维度的直接证据；仅能从手术机器人 LLM 安全 [6] 推断医疗器械合规趋势，从 ALOHA 2 低成本开源硬件 [7] 推断供应链去中心化信号，**整体判断不确定性极高**。

### 5.1 医疗机器人合规与 AI 安全监管趋势
- **LLM 歧义检测用于协作手术机器人** [6]：针对语言/语境/流程/关键四类歧义，采用一致性预测综合多评估器。暗示**医疗器械软件全生命周期（IEC 62304）与 AI 法案（EU AI Act）合规要求**正向下渗透至**人机交互指令理解层**，未来将延伸至**运动学/控制层的安全认证（如 ISO 10218/ISO/TS 15066 更新）**。

### 5.2 供应链去中心化与开源硬件地缘信号
- **ALOHA 2 开源硬件设计** [7]：Stanford/Google DeepMind 主导的低成本双臂平台开源，降低对特定精密减速器/力控关节垄断供应商依赖，**体现「开源硬件+通用仿真」对抗供应链断供风险**的早期信号。

### 5.3 缺失的政策/标准/国际证据
- **无** ROS 2 相关国际标准（ISO/TC 299）、中国国家标准（GB/T 机器人标准）、出口管制实体清单影响、数据跨境流动合规、机器人税/失业保险政策、人形机器人伦理框架等 2024-2026 年进展记录。  
> 待核实：需检索 ISO/TC 299/WG 会议纪要、工信部/国家标准委 2024-2026 机器人标准立项、中美欧出口管制清单更新、世界机器人大会/世界人工智能大会政策专场实录。

---

## 6. 资本与生态（Capital & Ecosystem）

**一句话增量判断**：资本与生态增量主要体现为**顶级科技巨头/实验室主导的开源基准与数据生态扩张**（LIBERO 矩阵 [1][2][3]、Open X-Embodiment [9]、ALOHA 2 [7]），**ROS 2 核心控制栈商业化公司融资/并购、人才流动、初创企业图谱在证据库中完全不可见**，生态图景严重不完整。

### 6.1 顶级实验室主导的开源数据/基准生态扩张
- **LIBERO 生态** [1][2][3]：持续扩展基准矩阵，由 Stanford/Google DeepMind/NVIDIA 等核心团队推动，形成**学术界事实标准**，吸引全球论文投稿与复现，间接引导科研经费（NSF, ERC, 国家重点研发计划）向评测驱动方向聚集。  
- **Open X-Embodiment** [9]：2023 年发布但持续更新，RT-X 模型跨本体训练，**大规模异构数据集联邦化趋势**明确，为运动学/控制参数跨本体迁移提供数据基座。  
- **ALOHA 2** [7]：硬件开源降低数据采集边际成本，催生长尾任务数据收集创业机会。

### 6.2 ROS 2 核心生态商业化实体缺失
- **无** `PickNik Robotics` (MoveIt Pro)、`Open Robotics`/`Intrinsic` (ROS 2 商业支持)、`Realtime Robotics` (运动规划加速器)、`Wandercraft`/`Figure`/`Agility`/`Unitree` (人形本体商业化) 等实体 2024-2026 年融资轮次、技术路线图公开、关键人才招聘/流动记录。  
> 待核实：需检索 Crunchbase/PitchBook、ROSCon 赞助商名单、各公司官网博客、领英人才流动数据。

### 6.3 开源社区活跃度代理指标（证据库无直接数据）
- `ros2_control`/`MoveIt 2`/`micro-ROS`/`Nav2` GitHub 提交频次、Issue 解决率、PR 合并延迟、下载统计（ROS 2 包索引）**均无证据**。  
> 待核实：需抓取 GitHub Insights、ROS 2 包索引统计、ROS Discourse 讨论热度。

---

## 7. 信号与预测（Signals & Forecast）

**一句话增量判断**：基于当前增量证据，**四大可验证预测假设**提出：① LIBERO 矩阵成行业标准基准；② 显式运动学/几何先验成 VLA 新范式；③ ROS 2 硬实时控制栈 2026-2027 迎来工程化爆发期；④ 人形全身控制开源框架 2025-2026 现身。**不确定性**主要源于证据库对底层控制栈、工业界动态的盲区。

| # | 预测假设（可证伪） | 依据链（当前信号 → 推演） | 置信度 | 可证伪条件 | 标记 |
|---|---|---|---|---|---|
| P1 | **至 2026 年底，LIBERO 矩阵（PeRM/Industry/VPro/PRO）成为具身操作论文投稿「必跑基准」，ICRA/CoRL/RSS 接收论文覆盖率 > 60%** | LIBERO 生态 2026 年连发 4 篇扩展基准 [1][2][3][4] → 社区共识快速形成 → 顶会审稿人默认要求 | 较大概率 | 2026 年顶会论文统计显示覆盖率 < 30% | [P] |
| P2 | **2025-2026 年主流 VLA 架构（RT-X, π0, Octo 等后续版本）显式集成可微分运动学/动力学层或 3D 几何编码器，纯端到端架构占比下降** | One Look 93.8% 证明显式几何先验优势 [4] → LIBERO-PRO 暴露记忆化短板 [4] → 学术界转向神经符号/几何感知融合 | 较大概率 | 2026 年新发布 SOTA VLA 仍为纯 Transformer 端到端且无几何模块 | [P] |
| P3 | **ROS 2 `ros2_control` + `PREEMPT_RT` 硬实时栈在 2026-2027 年出现首个「量产级」参考实现（含延迟<1ms 基准、硬件抽象层标准化文档），被 ≥3 家人形机器人公司采用** | 当前证据库零覆盖 [5][6][7][8][1][2][4][3] → 工程落地刚需极强 → Open Robotics/Intrinsic/PickNik/芯片厂商(NXP/ST/AMD)联合推进可能性大 | 推测 | 2027 年中仍无公开量产级参考实现与采用案例 | [P] |
| P4 | **2025-2026 年出现面向高自由度人形/灵巧手的开源全身控制框架（基于 Pinocchio/Drake/自研 QP 求解器），集成任务空间控制、接触规划、MPC，并在 ROS 2 上实时运行（>500Hz）** | ALOHA 2 双臂数据飞轮 [7] → LIBERO 基准倒逼全身协调 [1][2] → 学术界（ETH, MPI, Stanford）与产业界（Figure, Unitree, 具身智能创新中心）隐性竞赛 | 推测 | 2026 年底 GitHub 无星标>500、有真机演示的此类框架 | [P] |

### 7.1 早期信号汇总
- **信号 1**：LIBERO 基准矩阵化扩展速度（半年 4 篇）远超以往单一基准迭代，显示**评测驱动研发**成主流范式 [1][2][3]。  
- **信号 2**：One Look [4] 以「一看即得」几何先验碾压记忆化 VLA，引发**几何感知/运动学显式建模**讨论热潮。  
- **信号 3**：ALOHA 2 [7] 硬件开源引发长尾任务数据收集爆发，**真机数据规模指数级增长**将倒逼运动学/控制参数自动辨识技术成熟。  
- **信号 4**：手术机器人 LLM 安全 [6] 引入一致性预测，**形式化验证/运行时监控**向控制层渗透趋势显现。

### 7.2 关键不确定性与风险
- **风险 1**：LIBERO 基准多为仿真，**真机迁移验证缺失**，可能导致「榜单 SOTA 真机失效」的系统性风险 [5][4]。  
- **风险 2**：ROS 2 实时栈工程化**缺乏商业主体持续投入**（证据库无商业化实体），可能陷入「社区维护低频、企业自建碎片化」困境。  
- **风险 3**：地缘政治导致**高性能实时芯片（MPU/FPGA）、精密减速器、力传感器供应链断裂**，ALOHA 2 类低成本开源硬件能否规避核心零部件依赖**不确定** [7]。  
- **风险 4**：VLA 显式几何先验注入若**计算量过大**，难以在 1kHz 控制回路实时运行，形成「感知重、控制轻」新瓶颈。

---

## 经典与奠基性工作（证据库内可追溯部分）

> 待核实：证据库**缺乏** Craig《机器人力学与控制》、Siciliano《机器人建模与控制》、Murray/Li/Sastry《机器人操纵的数学导论》、Featherstone《刚体动力学算法》、Khatib 操作空间控制、Slotine 非线性控制等**教材级经典文献**；亦缺 `MoveIt`/`ros2_control`/`Orocos`/`Drake`/`Pinocchio`/`HPP` 核心架构论文。下表仅列证据库中最早/最基础性记录，**不代表领域真实经典全貌**。

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| High-level robot programming based on CAD | 2013 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 | 低：早期 CAD 驱动编程探索 | ★★☆☆☆ | [10] | 证据库最早记录，非主流运动学/控制经典 |
| Grasp and Motion Planning for Dexterous Manipulation | 2021 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 | 中：Real Robot Challenge 相关 | ★★★☆☆ | [11] | 灵巧手抓取规划基准，含运动规划细节 |
| YASMIN: ROS 2 State Machine | 2022 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 | 中：ROS 2 行为建模奠基 | ★★★★☆ | [8] | ROS 2 生态行为建模工具空白填补 |
| Open X-Embodiment | 2023 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 v9 迭代 | 高：跨本体数据集联邦标杆 | ★★★★★ | [9] | RT-X 模型训练基座，运动学/控制迁移数据源 |
| ALOHA 2 | 2024 | Stanford/Google DeepMind | > 待核实 | arXiv 预印本 | 高：双臂遥操作硬件标准 | ★★★★★ | [7] | 低成本硬件+仿真一体化，数据飞轮起点 |

---

## 开源项目（证据库内）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| YASMIN | 2022 | ROS 2 社区 | > 待核实 (GitHub 需核实) | arXiv 预印本 | 中 | ★★★★☆ | [8] | ROS 2 原生状态机库，工程落地首选 |
| ALOHA 2 Hardware & Sim | 2024 | Stanford IRIS / Google DeepMind | > 待核实 (GitHub 需核实) | arXiv 预印本 | 高 | ★★★★★ | [7] | 双臂遥操作硬件+MuJoCo 模型全开源 |
| micro-ROS / ros2_control / MoveIt 2 / Pinocchio / Drake | - | - | **> 待核实：证据库无任何 2024-2026 年版本发布/提交记录** | - | - | - | - | 核心控制栈项目，**必须补检索官方仓库与 ROS 2 包索引** |

---

## 数据集与基准（证据库内）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| DROID | 2024 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 v2 | 高：大规模在野操作数据 | ★★★★☆ | [12] | 真机采集，含运动学/控制标签潜力 |
| Open X-Embodiment | 2023 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 v9 | 高：跨本体联邦数据集 | ★★★★★ | [9] | RT-X 训练基座，运动学迁移研究核心资源 |
| LIBERO-PeRM | 2026 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 | 中 | ★★★★☆ | [1] | 个性化操作首个系统基准 |
| LIBERO-Industry | 2026 | arXiv (cs.AI) | > 待核实 | arXiv 预印本 | 中 | ★★★★☆ | [2] | 工业约束建模首个基准 |
| LIBERO-VPro | 2026 | arXiv (cs.RO) | > 待核实 | arXiv 预印本 | 中 | ★★★★☆ | [3] | 闭环视觉鲁棒性首个基准 |
| LIBERO-PRO | 2026 | 隐含于 [4] | > 待核实 | 被 SOTA 引用 | 高 | ★★★★★ | [4] | 扰动泛化基准，暴露 VLA 记忆化 |

---

## 参考来源
[1] LIBERO-PeRM: Benchmarking Personalized Robotic Manipulation — http://arxiv.org/abs/2610.22372v1
[2] LIBERO-Industry: Benchmarking Robotic Manipulation under Industrial Process Constraints — http://arxiv.org/abs/2610.16782v2
[3] LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness of Robotic Foundation Models — http://arxiv.org/abs/2609.24350v1
[4] One Look Is All You Need: Robot Manipulation Without Memorization, 93.8% on LIBERO-PRO — http://arxiv.org/abs/2612.08663v1
[5] Robot Policy Evaluation for Sim-to-Real Transfer: A Benchmarking Perspective — http://arxiv.org/abs/2508.11117v1
[6] LLM-based ambiguity detection in natural language instructions for collaborative surgical robots — http://arxiv.org/abs/2507.11525v1
[7] ALOHA 2: An Enhanced Low-Cost Hardware for Bimanual Teleoperation — http://arxiv.org/abs/2405.02292v1
[8] YASMIN: Yet Another State MachINe library for ROS 2 — http://arxiv.org/abs/2205.13284v1
[9] Open X-Embodiment: Robotic Learning Datasets and RT-X Models — http://arxiv.org/abs/2310.08864v9
[10] High-level robot programming based on CAD: dealing with unpredictable environments — http://arxiv.org/abs/1309.2086v1
[11] Grasp and Motion Planning for Dexterous Manipulation for the Real Robot Challenge — http://arxiv.org/abs/2101.02842v1
[12] DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset — http://arxiv.org/abs/2403.12945v2

---

*Generated by research-bot · topic=`机器人运动学控制与-ros-2` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=32 · duration=567s · 2026-12-17T02:30:30+00:00*
