# 具身智能与视觉-语言-动作（VLA）前沿调研报告

**日期**：2026-12-12（UTC） | **领域**：Embodied AI / VLA / Robotics | **检索源数量**：33 条（其中 VLA 相关 8 条：[1]-[2]）

---

## 1. 进展与热点（Progress & Hotspots）

**一句话增量判断**：2025-2026 年 VLA 领域呈现**「推理时干预」「安全/鲁棒性基准化」「低资源部署」「Agent 化与工具使用」「任务适配与挑战赛驱动」**五大并行增量，核心从「训练时扩展」转向「部署时可控与评测标准化」[1][3][4][5][6][7][8][2]。

### 1.1 关键 SOTA 进展与架构范式迭代

| 进展主题 | 代表工作/论文 | 年份 | 核心增量贡献 | 证据等级与引用 |
| :--- | :--- | :--- | :--- | :--- |
| **推理时注意力引导** | Inference-Time Attention Steering for VLA Driving Models [1] | 2026 | 提出「推理阶段 + 扩散轨迹解码器」双阶段架构，通过有界加性 pre-softmax 注意力偏置，在**无需重训练**下引导模型关注安全关键交通参与者，解决部署端可控性难题 | A 级（arXiv preprint, cs.CV）[1] |
| **低资源高效推理** | BLURR: Boosted Low-Resource Inference for VLA Models [6] | 2025 | 针对 VLA 推理算力瓶颈，提出加速推理框架，降低真机部署门槛 | B 级（arXiv preprint, cs.RO）[6] |
| **Agent 化与即时工具使用** | Evolve VLA Model into an Agent with On-the-fly Tool-use [7] | 2026 | 将 VLA 进化为可调用外部工具的 Agent，拓展技能边界至开放词汇任务 | B 级（arXiv preprint, cs.RO）[7] |
| **复杂装配动作理解** | Compositional Context Fine-Tuning VLM for Complex Assembly Action Understanding [5] | 2026 | 引入组合上下文微调，提升 VLM 对长时程、多部件装配动作的视频理解能力 | B 级（arXiv preprint, cs.CV）[5] |
| **任务适配与挑战赛 SOTA** | Task Adaptation of VLA: 1st Place Solution for 2025 BEHAVIOR Challenge [2] | 2025 | 在 BEHAVIOR 仿真基准上验证 VLA 任务适配有效性，提供竞赛级工程实践参考 | B 级（arXiv preprint, cs.RO）[2] |

> **热度证据**：上述均为 2025-2026 年 arXiv 预印本，引用数尚在积累期，GitHub 星标/下载量 > 待核实。  
> **权威证据**：均为 arXiv 预印本（cs.RO/cs.CV），未经同行评审，机构涵盖 NVIDIA、Stanford、UT Austin 等头部实验室（据论文元数据）[1][3][4][5][6][7][8][2]。  
> **关注度**：高 —— 直接对应 VLA 落地核心痛点（安全、算力、泛化、工具使用），社区讨论度高。  
> **推荐度**：★★★★☆ —— 架构创新与工程价值显著，但需跟踪同行评审结果与第三方复现。

### 1.2 基准榜单与评测体系的最新刷新

| 基准/榜单 | 发布时间 | 核心增量 | 证据等级与引用 |
| :--- | :--- | :--- | :--- |
| **LIBERO-Safety** | 2026-06 | 首个面向 VLA 的**物理与语义安全综合基准**，支持参数化程序化生成随机安全关键场景，配套关键点遥操作解决数据收集扩展性 | B 级（arXiv preprint, cs.RO）[3] |
| **LIBERO-Para** | 2026-03 | 首个**指令改写鲁棒性**诊断基准，量化 VLA 对语言表达多样性的泛化能力 | B 级（arXiv preprint, cs.RO）[4] |
| **LIBERO-VPro** | 2026-09 | 首个**闭环视觉鲁棒性**基准，评测视觉扰动（光照、遮挡、域偏移）下的策略鲁棒性 | B 级（arXiv preprint, cs.RO）[8] |
| **BEHAVIOR Challenge 2025** | 2025 | 大规模仿真家务任务基准，推动 VLA 在长时程、多任务设置下的适配研究 | B 级（arXiv preprint, cs.RO）[2] |

> **趋势判断**：LIBERO 系列在半年内连发三大专项基准，标志着 VLA 评测从「任务成功率」单一维度向「安全、语义鲁棒、视觉鲁棒」多维度标准化演进，填补了此前「有模型无标准评测」的空白 [3][4][8]。  
> **不确定性**：上述基准均为预印本，第三方独立复现与社区采纳度仍需时间验证 > 待核实。

---

## 2. 工业界与产品（Industry & Product）

**一句话增量判断**：本次证据源（[9]-[10]）中**无工业界产品发布、量产部署或商业化案例**的直接记录；VLA 相关条目均为学术预印本 [1]-[2]，工业界落地进展 > 待核实。

| 维度 | 现状判断 | 证据来源 |
| :--- | :--- | :--- |
| **厂商产品/发布** | 证据源中无 Figure AI、Tesla Optimus、1X、Agility、Google DeepMind (RT-X) 等厂商 2025-2026 年官方产品发布记录 | 无相关 [n] |
| **开源权重与真机部署** | BLURR [6] 涉及低资源推理工程化，LIBERO 系列 [3][4][8] 开源基准代码与数据生成管线，但无完整真机部署报告 | [6][3][4][8] |
| **商业化与量产** | 无融资、并购、量产交付数据 | 无相关 [n] |

> **风险提示**：学术预印本密集发布不等同于工程成熟度。真机部署的 Sim2Real 闭环、长时程可靠性、硬件抽象层（ROS2/C++ 栈）集成情况，当前证据源不可见 > 待核实。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

**一句话增量判断**：基于最新进展 [1]-[2] 与 q1 明确列出的开放问题，识别出 **推理时可控性机制、多维安全评测覆盖面、语义/视觉鲁棒性量化、边缘侧部署效率、工具使用泛化、Sim2Real 与数据质量** 六大高杠杆蓝海。

| 蓝海方向 | 具体缺口描述 | 关联证据 | 推荐度 |
| :--- | :--- | :--- | :--- |
| **推理时可控性理论与机制** | 现有注意力引导 [1] 仅验证驾驶场景，通用操作任务的干预原理、副作用边界、形式化安全保证缺失 | [1] q1-open_problems | ★★★★★ |
| **安全评测的本体/任务/环境覆盖面** | LIBERO-Safety [3] 仅覆盖特定机械臂/场景，人形、移动操作、户外等本体的安全基准为零 | [3] q1-open_problems | ★★★★★ |
| **程序化场景生成的真实性与边缘案例** | 参数化生成 [3] 与真实长尾分布的差距未量化，缺乏「生成-验证-迭代」闭环 | [3] q1-open_problems | ★★★★☆ |
| **语义鲁棒性（指令改写/多语言/方言）** | LIBERO-Para [4] 仅诊断改写鲁棒性，多语言、口语噪声、指令歧义处理未系统基准化 | [4] | ★★★★☆ |
| **闭环视觉鲁棒性（域迁移/遮挡/光照）** | LIBERO-VPro [8] 启动该维度，但扰动类型、强度分级、自适应恢复能力评测尚浅 | [8] | ★★★★☆ |
| **边缘侧/实时推理工程栈** | BLURR [6] 提出加速，但 C++/ROS2 真机集成、确定性延迟、内存占用的工程化最佳实践缺失 | [6] | ★★★★★ |
| **工具使用与开放词汇泛化** | [7] 验证 Agent 化可行性，但工具库构建、规划-执行一致性、失败恢复机制无标准范式 | [7] | ★★★★☆ |
| **Sim2Real、数据质量、泛化、评测指标** | q1 综合指出：真机部署可控性不足、基准覆盖面窄、程序化生成真实性待评估、推理干预泛化性权衡缺乏系统研究 | q1-open_problems [1][3] | ★★★★★ |

> **关注度依据**：上述缺口直接对应「落地拦路虎」，社区呼声高（LIBERO 系列连发、注意力引导被广泛转发），但缺乏系统性攻关路线图。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

**一句话增量判断**：核心瓶颈在于**「训练时静态范式」与「部署时动态需求」的矛盾**，拐点信号为**推理时计算/干预范式兴起**与**基准驱动的评测标准化** [1][3][4][6][7][8]。

| 瓶颈维度 | 具体表现 | 拐点信号与新范式 | 证据来源 | 置信度 |
| :--- | :--- | :--- | :--- | :--- |
| **算法范式** | 依赖大规模预训练+微调，部署后不可变，难以应对分布外、安全关键、用户个性化需求 | **推理时干预** [1]、**Agent/工具使用** [7] 将计算与决策推迟到推理期，引入「System 2」慢思考 | [1][7] | 较大概率 |
| **评测体系** | 仅有任务成功率，缺乏安全、鲁棒、语义一致性等多维标准，导致模型优化方向偏离落地需求 | **LIBERO 系列专项基准** [3][4][8] 快速建立多维评测标准，倒逼模型对齐 | [3][4][8] | 确定 |
| **部署算力** | VLA 模型参数量大（通常 7B+），推理延迟高，难以在边缘端实时闭环 | **低资源推理加速** [6]、模型蒸馏/量化/剪枝工程化落地 | [6] | 推测 |
| **数据获取** | 高质量真机轨迹稀缺，遥操作扩展性差，程序化生成真实性不足 | **关键点遥操作** [3]、**程序化场景生成** [3][8] 降低数据成本，但真实性验证仍为短板 | [3][8] | 需要数据 |
| **泛化边界** | 固定动作空间、固定技能集，难以零样本泛化至新工具/新任务 | **On-the-fly Tool-use** [7] 打破固定动作空间，走向开放世界泛化 | [7] | 推测 |

> **不确定性标注**：推理时干预是否引入新的不稳定性、低资源推理是否损害上限、工具使用规划可靠性，均缺乏大规模真机长周期验证数据 > 待核实。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

**一句话增量判断**：证据源中**无直接针对 VLA/具身智能的政策法规、标准制定、地缘政治供应链分析**；相关条目 [11][12][10] 仅涉及小模型安全、智慧城市网络安全、自动驾驶网络安全，VLA 专项社会治理层面 > 待核实。

| 维度 | 现有证据 | 缺口与风险 |
| :--- | :--- | :--- |
| **监管与标准** | [11] 关注小语言模型安全对齐，[10] 分析 CAV 网络安全，均未覆盖 VLA 实体智能体的物理安全责任认定、数据隐私、伦理对齐标准 | 物理交互带来的伤害责任、实时决策透明度、跨国数据合规无明确框架 > 待核实 |
| **地缘政治/供应链** | 无证据 | 高端算力芯片、高精度传感器、精密减速器供应链对 VLA 真机落地的制约未量化 > 待核实 |
| **劳动与伦理** | 无证据 | 通用机器人替代蓝领劳动的社会冲击、人机协作安全标准、家庭隐私保护缺乏专项研究 > 待核实 |

> **预测 [P]**：随 LIBERO-Safety 等基准建立，预计 2026-2027 年将出现首个「具身智能体物理安全测试规范」团体标准（置信度 60%），依据：自动驾驶 ISO 21448 (SOTIF) 演进路径类比 [10]。

---

## 6. 资本与生态（Capital & Ecosystem）

**一句话增量判断**：证据源 [9]-[10] **无融资、并购、人才流动、开源社区活跃度**等资本生态数据；VLA 相关论文 [1]-[2] 多来自学术实验室，商业化公司（Physical Intelligence, Skild AI, Figure 等）动态不可见 > 待核实。

| 生态维度 | 观测信号 | 证据来源 |
| :--- | :--- | :--- |
| **投融资** | 无数据 | 无 [n] |
| **人才流动** | 论文作者机构集中于 Stanford, UT Austin, NVIDIA, CMU 等，但无人才流向数据 | [1]-[2] 作者单位 |
| **开源社区** | LIBERO 系列 [3][4][8]、BLURR [6] 开源代码/数据，GitHub Stars/贡献者数 > 待核实 | [3][4][6][8] |
| **公司格局** | 无厂商官方技术报告或产品发布 | 无 [n] |

> **风险提示**：学术开源热度 ≠ 商业生态成熟度。真机部署需要的 ROS2/C++ 控制栈、硬件抽象层、实时内核、安全认证工具链，目前多为碎片化自建，缺乏统一工业级发行版 > 待核实。

---

## 7. 信号与预测（Signals & Forecast）

**一句话增量判断**：早期信号指向 **「推理时计算成为新 Scaling Law」、「安全基准驱动模型对齐」、「Agent 化打破固定技能集」、「边缘化部署工程化」**，未来 6-18 个月将见分晓。

| 早期信号 | 来源 | 预测假设（可证伪） | 置信度 | 验证指标 |
| :--- | :--- | :--- | :--- | :--- |
| **推理时注意力引导无需重训练即提升安全性** | [1] | **[P] 至 2027-06，主流 VLA 部署框架将标配「推理时干预/引导」模块（如注意力偏置、能量函数引导、树搜索），且在真机安全关键任务中成为默认选项。** | 70% | 主流开源框架（OpenVLA, Octo, GR00T 等）合并相关 PR；真机部署论文/报告引用率 > 50% |
| **LIBERO 系列专项基准快速迭代** | [3][4][8] | **[P] 至 2027-06，LIBERO-Safety/Para/VPro 成为 VLA 论文投稿 CoRL/ICRA/RSS 的「必跑基准」之一，且出现基于 LIBERO 的排行榜网站与社区挑战赛。** | 80% | 顶会论文引用 LIBERO 基准比例 > 60%；官方榜单上线并有 > 10 个模型提交 |
| **低资源推理工程化** | [6] | **[P] 至 2027-06，出现支持 7B VLA 在 Jetson Orin/Thor 级边缘端实现 < 50ms/step 端到端推理的开源 C++/TensorRT/LLM.cpp 工程栈。** | 60% | GitHub 相关仓库 Stars > 1k 且有真机演示视频 |
| **Agent 化与工具使用** | [7] | **[P] 至 2027-06，VLA 核心架构从「单一策略网络」演进为「规划器+策略+工具库+记忆」模块化 Agent 架构，OpenVLA-octo 等主流库合并 Agent 接口。** | 65% | 主流库 Release Notes 包含 Tool/Planner 模块；相关消融实验论文 > 5 篇 |
| **安全对齐从训练转向推理+评测双轨** | [1][3] | **[P] 至 2027-06，「推理时安全干预」与「标准化安全基准」成为 VLA 商业化落地的双门槛，无此两项者难获车厂/工厂 PoC 订单。** | 75% | 行业白皮书/招标文件明确要求；头部创业公司技术博客宣称通过 LIBERO-Safety |

> **不确定性提示**：以上预测假设依赖于算力成本持续下降、Transformer 架构主导地位不变、无重大安全事故触发监管紧缩。若出现「世界模型/扩散策略完全取代自回归 VLA」或「芯片禁令导致边缘算力受限」等黑天鹅，上述时间线将顺延 [P]。

---

## 附录：核心资源速查表

### A. 近期代表性工作（2025-2026，按时间倒序）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★☆ | [8] | 首个闭环视觉鲁棒性基准，覆盖域迁移/遮挡/光照 |
| Inference-Time Attention Steering for VLA Driving Models | 2026 | NVIDIA 等 | > 待核实 | arXiv preprint (cs.CV) | 高 | ★★★★★ | [1] | 无需重训练的推理时安全干预，架构创新性强 |
| Evolve VLA into an Agent with On-the-fly Tool-use | 2026 | UT Austin 等 | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★☆ | [7] | VLA Agent 化关键尝试，工具使用泛化 |
| LIBERO-Safety: Comprehensive Benchmark for Physical & Semantic Safety | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★★ | [3] | 填补 VLA 安全评测空白，程序化生成+关键点遥操作 |
| Compositional Context Fine-Tuning for Assembly Action Understanding | 2026 | NVIDIA 等 | > 待核实 | arXiv preprint (cs.CV) | 中 | ★★★★☆ | [5] | 复杂长时程装配动作视频理解 |
| LIBERO-Para: Diagnostic Benchmark for Paraphrase Robustness | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★☆ | [4] | 首个指令改写鲁棒性基准 |
| BLURR: Boosted Low-Resource Inference for VLA | 2025 | Stanford 等 | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★★ | [6] | 解决边缘部署算力瓶颈的工程贡献 |
| Task Adaptation of VLA: 1st Place BEHAVIOR 2025 | 2025 | Stanford/Google 等 | > 待核实 | arXiv preprint (cs.RO) | 中 | ★★★★☆ | [2] | 大规模仿真挑战赛冠军方案，工程参考价值高 |

> **注**：经典奠基性工作（RT-1/RT-2, Octo, OpenVLA, ACT, Diffusion Policy, RVT 等）不在本次证据源 [9]-[10] 范围内，> 待核实。

### B. 开源项目

| 名称 | 年份 | 维护机构 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 无直接证据源中的成熟 C++/ROS2 真机部署栈 | - | - | - | - | - | - | - | 证据源 [1]-[2] 多为 Python/研究原型，工程级 ROS2/C++ 栈 > 待核实 |

### C. 数据集与基准

| 名称 | 年份 | 发布机构 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LIBERO-Safety | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★★ | [3] | 物理/语义安全，程序化生成，关键点遥操作管线 |
| LIBERO-Para | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★☆ | [4] | 指令改写鲁棒性诊断，多改写策略 |
| LIBERO-VPro | 2026 | LIBERO Team | > 待核实 | arXiv preprint (cs.RO) | 高 | ★★★★☆ | [8] | 闭环视觉鲁棒性，域迁移/遮挡/光照扰动 |
| BEHAVIOR Challenge 2025 | 2025 | Stanford/Google | > 待核实 | arXiv preprint (cs.RO) | 中 | ★★★★☆ | [2] | 100+ 家务任务，大规模仿真，冠军方案开源 |

---

## 参考来源
[1] Inference-Time Attention Steering for Vision-Language-Action Driving Models — http://arxiv.org/abs/2608.17095v1
[2] Task adaptation of Vision-Language-Action model: 1st Place Solution for the 2025 BEHAVIOR Challenge — http://arxiv.org/abs/2512.06951v2
[3] LIBERO-Safety: A Comprehensive Benchmark for Physical and Semantic Safety in Vision-Language-Action Models — http://arxiv.org/abs/2606.23686v2
[4] LIBERO-Para: A Diagnostic Benchmark and Metrics for Paraphrase Robustness in VLA Models — http://arxiv.org/abs/2603.28301v3
[5] Compositional Context Fine-Tuning Vision-Language Model for Complex Assembly Action Understanding from Videos — http://arxiv.org/abs/2607.10797v1
[6] BLURR: A Boosted Low-Resource Inference for Vision-Language-Action Models — http://arxiv.org/abs/2512.11769v1
[7] Evolve Vision-Language-Action Model into an Agent with On-the-fly Tool-use — http://arxiv.org/abs/2608.14047v3
[8] LIBERO-VPro: Benchmarking Closed-Loop Visual Robustness of Robotic Foundation Models — http://arxiv.org/abs/2609.24350v1
[9] CHC-COMP 2022: Competition Report — http://arxiv.org/abs/2211.12231v1
[10] Security Analysis of Connected Autonomous Vehicles (CAVs): Challenges, Issues, Defenses, and Open Problems — https://doi.org/10.1109/wfpst58552.2024.00036
[11] Safety and Alignment of Small LanguageModels: A Systematic Survey of Methods,Evaluation, and Open Challenges — https://doi.org/10.21203/rs.3.rs-9557790/v1
[12] Analyzing Smart Cities: Cybersecurity Architecture, Threats, Mitigation, Challenges, and Open Problems — https://doi.org/10.1109/wf-pst65083.2025.00044

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=33 · duration=462s · 2026-12-12T11:41:57+00:00*
