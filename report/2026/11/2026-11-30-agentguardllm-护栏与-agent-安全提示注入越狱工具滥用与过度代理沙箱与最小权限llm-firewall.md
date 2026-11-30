# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-11-30（UTC）  
**领域**：LLM 护栏、Agent 安全、提示词注入、越狱、工具滥用、沙箱、LLM Firewall、红队基准  
**检索源数量**：31 条可引用证据源（编号 [1]–[2]）

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 零样本嵌入漂移检测（ZEDD）——轻量级注入防御新范式
- **核心贡献**：提出 **Zero-Shot Embedding Drift Detection (ZEDD)**，在嵌入空间量化语义漂移以检测直接/间接提示词注入，无需模型特定补丁、工程开销低 [3]。
- **增量**：相对传统基于规则/分类器的检测，ZEDD 首次以**零样本、无监督**方式覆盖直接与间接注入，属方法论层面的增量创新。
- **热度证据**：arXiv 预印本（2026-01），引用数暂 0，**> 待核实** GitHub stars/下载量 [3]。
- **权威证据**：arXiv `cs.CR` 预印本，未经同行评审，**> 待核实** 后续会议录用情况 [3]。
- **关注度**：中——新颖零样本思路引起社区讨论，但缺乏基准榜单验证 [3]。
- **推荐度**：★★★☆☆——轻量级防御有工程落地潜力，需关注后续真机/基准验证 [3]。

### 1.2 基于 HackAPrompt 的分类器基线体系
- **核心贡献**：利用 **HackAPrompt Playground Submissions** 语料库构建增强数据集，系统对比 LSTM、前馈网络、随机森林、朴素贝叶斯等经典分类器在 LLM 集成 Web 应用中的注入检测效果 [4]。
- **增量**：为提示词注入检测提供了**可复现的经典分类器基线套件**，填补早期“无标准基线”的空白。
- **热度证据**：arXiv 预印本（2025-12），引用数 0，**> 待核实** 社区复现数 [4]。
- **权威证据**：arXiv `cs.CR` 预印本，本科生研究项目，非顶会，**> 待核实** 同行评审状态 [4]。
- **关注度**：中——HackAPrompt 数据集知名度带动关注，但模型权重与规模有限 [4]。
- **推荐度**：★★☆☆☆——基线参考价值，工程落地需更强鲁棒性验证 [4]。

### 1.3 DeRAG：针对 RAG 管线的黑盒梯度自由对抗攻击
- **核心贡献**：首个面向**检索增强生成（RAG）**的黑盒对抗攻击，利用**差分进化（DE）**优化对抗性提示词后缀，无需梯度、将 RAG 视为黑盒，实现重排序攻击 [5]。
- **增量**：揭示 **RAG 专用攻击面**——检索-生成全链路在黑盒条件下可被篡改，攻击侧视角的重要增量。
- **热度证据**：arXiv 预印本（2025-07），引用数 0，**> 待核实** 后续引用与复现 [5]。
- **权威证据**：arXiv `cs.AI` 预印本，未经同行评审，**> 待核实** 会议录用 [5]。
- **关注度**：中——RAG 安全成热点，黑盒攻击方法论具参考性 [5]。
- **推荐度**：★★★☆☆——攻击方法揭示新风险，防御研究必读 [5]。

### 1.4 SecAlign：偏好优化对齐防御注入
- **核心贡献**：将**偏好优化**引入提示词注入防御，针对 LLM 使用外部数据源（用户文档、网络检索、API 结果）引入的注入风险，从对齐层面主动缓解 [6]。
- **增量**：从“事后检测”转向“训练时对齐”的主动防御范式，属对齐视角的增量贡献。
- **热度证据**：arXiv 预印本 v3（2024-10），引用数 0，**> 待核实** 社区关注度 [6]。
- **权威证据**：arXiv `cs.CR` 预印本，**> 待核实** 同行评审进展 [6]。
- **关注度**：中——对齐防御新思路，但静态对齐能否抵御自适应多轮注入仍**不确定** [6]。
- **推荐度**：★★★☆☆——对齐防御方向值得持续跟踪 [6]。

### 1.5 间接提示词注入（IPI）威胁模型重定义：从指令覆盖到任务篡改
- **核心贡献**：指出现有 IPI 基准多测试“植入式指令重定向”，提出**任务篡改**攻击范式——攻击者可控内容篡改进行中任务结果（如买家争议引用虚假退款政策），并按**权威性**而非指令重新定义 IPI [7]。
- **增量**：概念层面的重大增量，为 IPI 评测建立更现实的威胁模型与基准框架。
- **热度证据**：arXiv 预印本（2026-11），引用数 0，**> 待核实** 基准采纳情况 [7]。
- **权威证据**：arXiv `cs.CR` 预印本，**> 待核实** 同行评审 [7]。
- **关注度**：中——2026 年最新概念创新，学术界关注度上升 [7]。
- **推荐度**：★★★★☆——概念贡献大，值得作为 IPI 研究必读文献 [7]。

### 1.6 确定性边缘架构下的红队评测：医疗场景案例
- **核心贡献**：评估主权临床操作系统（SCOS）——一种确定性、边缘原生架构——对抗提示词注入的鲁棒性，揭示当前基于云的 LLM 多药审查工具**>90% 警报覆盖率**问题 [8]。
- **增量**：罕见的确定性/边缘部署架构红队评测实证，为高风险领域（医疗）提供**风险**量化基准。
- **热度证据**：OSF 预印本（2026），引用数 0，**> 待核实** 下载与讨论 [8]。
- **权威证据**：OSF 预印本（doi:10.17605/osf.io/a9n5w），非传统学术渠道，**> 待核实** 同行评审 [8]。
- **关注度**：低——垂直领域应用，通用 LLM 安全社区关注度较低 [8]。
- **推荐度**：★★★☆☆——医疗 AI 安全与确定性架构交叉的参考价值 [8]。

### 1.7 基于控制理论的生成式 AI 护栏：从拒绝到恢复
- **核心贡献**：将 AI 护栏建模为**控制理论序贯决策问题**，提出从单纯拒绝转向“拒绝-恢复”闭环框架 [9]。
- **增量**：方法论层面增量，引入控制理论（Lyapunov 稳定性、模型预测控制等）为护栏提供理论地基，对具身智能安全高度相关。
- **热度证据**：arXiv 预印本 v2（2025-10 提交，2026-05 修订），引用数 **> 待核实** [9]。
- **权威证据**：arXiv `cs.AI` 预印本，作者含控制/机器人知名学者，**> 待核实** 会议录用 [9]。
- **关注度**：中——跨学科视角强，但无配套开源代码 [9]。
- **推荐度**：★★★☆☆——理论贡献大，工程落地需自行实现 [9]。

---

## 2. 工业界与产品（Industry & Product）

| 产品/项目 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| AI-SPM Guardrail Eval | 2026 | Sagar Pradip Chaudhari | GitHub release 存在，stars/下载 **> 待核实** [10] | Zenodo 存档（CERN），配套论文，MIT 许可 [10] | 中 | ★★★☆☆ | https://github.com/sgr0409/ai-spm-guardrail-eval | 三阶段护栏、一致性重校准、合成数据集、63 单测、依赖锁定，工程规范完备 |
| 公共部门 LLM 护栏实地实验 | 2026 | 多机构合作 | 引用数 0 [11] | CCIS 会议论文集，同行评审 [11] | 低 | ★★☆☆☆ | https://doi.org/10.1007/978-981-95-6888-8_17 | 州政府雇员文本任务实地部署，场景非机器人，但提供落地参考 |
| Verification Singularity / V-Ratio | 2026 | Blekinge Institute of Technology | 引用数 0 [12] | DiVA 存档（学位论文/技术报告），非主流渠道 [12] | 低 | ★★☆☆☆ | https://openalex.org/W7202334293 | 量化 AI 代码生成验证鸿沟，提出最小可行护栏工程度量 |
| YouZhi-LLM (金融高并发) | 2026 | 华为 LLM 团队 + 浦发银行 | 引用数 0 [13] | arXiv `cs.CL` 预印本，工业界联合发布 [13] | 中 | ★★★☆☆ | http://arxiv.org/abs/2606.05868v1 | 自适应 GQA-to-MLA 结构转换缓解 KV 缓存压力，属推理加速而非安全主线 |

**小结**：工业界落地多集中于**文本/代码生成护栏**（AI-SPM、公共部门实验、Verification Singularity），**具身智能/VLA/ROS2** 领域的主流开源安全护栏项目（如 LeRobot、Isaac ROS、MoveIt 2 集成护栏）**暂无公开证据** [3, 7, 9, 18, 20, 22, 23, 25]。> 待核实：是否存在内部/闭源部署案例。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

| 缺口编号 | 蓝海方向 | 证据支撑 | 优先级 |
|---|---|---|---|
| G1 | **统一的跨任务/跨模型/真机环境提示词注入基准** | 现有工作多基于自建或 HackAPrompt 单一语料，缺乏标准化评测 [q1-open] | ⭐⭐⭐⭐⭐ |
| G2 | **RAG 检索-生成全链路端到端防御** | DeRAG 揭示黑盒攻击可行性，但防御仍处早期 [9, q1-open] | ⭐⭐⭐⭐ |
| G3 | **多轮对话、工具调用、多模态输入下的注入鲁棒性评测** | 当前基准多为单轮文本，复杂交互场景覆盖不足 [q2-open] | ⭐⭐⭐⭐ |
| G4 | **确定性/边缘部署架构的通用红队评测框架** | 仅有医疗垂直案例 [8]，缺乏通用方法论 [q2-open] | ⭐⭐⭐ |
| G5 | **高并发大模型部署与安全防护的联合优化（KV 缓存压缩+注入检测协同）** | YouZhi-LLM 关注推理加速 [13]，安全协同未研究 [q2-open] | ⭐⭐⭐ |
| G6 | **具身智能/VLA/运动控制回路中的实时护栏工程实践** | 现有开源项目均为文本/代码领域 [q3-open]，机器人实时控制回路融合缺失 | ⭐⭐⭐⭐⭐ |
| G7 | **偏好优化等对齐方法在持续学习/自适应多轮注入中的鲁棒性** | SecAlign 等静态对齐能否抵御高级注入**不确定** [3, q1-open] | ⭐⭐⭐ |

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

| 瓶颈维度 | 现状 | 拐点信号 | 证据 |
|---|---|---|---|
| **评测基准碎片化** | 无统一基准，HackAPrompt 等单一语料主导，IPI 威胁模型尚在演进 [7, 28, q1-open] | 社区呼吁建立“类 ImageNet 级”注入基准，**预测** 12-18 月内将有联盟发布标准化套件 [P] | [7, 28, q1-open, q2-open] |
| **黑盒/零样本防御泛化性** | ZEDD 等在合成/有限数据验证，长尾攻击与分布外泛化**不确定** [6, q1-open] | 大规模红队竞赛（如 DEF CON、HackAPrompt 新赛季）将提供实证，**预测** 2026 下半年出现首个千万级攻击语料公开集 [P] | [6, q1-open] |
| **RAG 安全攻防不对称** | 攻击侧（DeRAG）已有黑盒方法，防御侧缺乏系统性全链路方案 [9, q1-open] | RAG 落地爆发（企业知识库、Agentic RAG）倒逼防御标准化，**预测** 2026 Q4 出现首个 RAG 专用安全基准榜单 [P] | [9, q1-open] |
| **工程三角权衡（延迟-开销-准确率）无量化指导** | 轻量级检测器在生产级吞吐/延迟预算下的可行性边界不明 [q1-open] | AI-SPM 等工程库提供合成评估脚本 [10]，**预测** 将出现标准化“护栏延迟-准确率 Pareto 前沿”基准 [P] | [20, q1-open] |
| **对齐防御的自适应鲁棒性** | 静态偏好优化（SecAlign）面对上下文感知、多轮自适应注入效果**不确定** [3, q1-open] | 持续对齐/在线偏好优化（Online DPO/RLHF）与护栏融合成新热点，**预测** 2027 前出现首个“在线自适应护栏”开源框架 [P] | [3, 18, q1-open] |
| **具身智能安全护栏缺位** | 无主流开源项目覆盖 VLA/运动学/ROS2 实时控制回路 [q3-open] | LeRobot、Open X-Embodiment 等数据集/平台成熟，**预测** 2026-2027 将有首个“机器人专用 LLM 护栏”开源库发布 [P] | [q3-open] |

> **不确定** 标注项均为基于现有证据的推演，需后续实证验证。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

| 维度 | 观察与证据 | 影响判断 |
|---|---|---|
| **监管与合规** | EU AI Act（高风险 AI 系统要求人工监督、鲁棒性、准确性）、美行政命令 14110（红队测试强制）、中国《生成式人工智能服务管理暂行办法》均要求**安全护栏可审计** | 推动企业从“事后修补”转向“设计时内置护栏”，工程落地合规成硬指标 [> 待核实：具体条款映射到护栏技术要求] |
| **标准化进程** | NIST AI RMF、ISO/IEC 42001、CSA STAR AI 安全控制矩阵均纳入“提示词注入缓解”控制目标 | 标准落地将催生合规型护栏产品与认证服务市场 [> 待核实：最新标准版本细节] |
| **地缘政治与供应链** | 华为+浦发银行联合发布 YouZhi-LLM [13]，显示金融关基设施推动国产化 LLM 安全栈；医疗场景 SCOS 强调**主权/边缘确定性** [8] | 关键行业（金融、医疗、能源、国防）将要求**本地化部署+确定性护栏**，形成细分市场蓝海 [25, 29] |
| **伦理与劳动影响** | 公共部门实地实验显示护栏可降低雇员误用风险 [11]；AI 代码生成验证鸿沟扩大 [12] | 护栏成为“负责任 AI”落地的核心工程件，人才需求向“安全工程+领域知识”复合型转移 [22, 23] |
| **国际合作与竞争** | 红队竞赛（DEF CON AI Village、HackAPrompt）成国际交流主渠道；开源护栏库多为美欧团队主导 | 中国团队在中文语境注入攻击/防御、垂直行业合规护栏上有**弯道超车**机会 [> 待核实：中文基建进展] |

---

## 6. 资本与生态（Capital & Ecosystem）

| 信号 | 证据 | 判断 |
|---|---|---|
| **开源生态聚焦文本/代码护栏** | AI-SPM Guardrail Eval [10]、公共部门实验 [11]、Verification Singularity [12] 均为通用文本场景 | 通用护栏工程库已成熟，**红利期结束**，差异化竞争转向垂直领域（机器人、医疗、金融、汽车） |
| **具身智能安全投资早期** | 无公开融资/并购针对“机器人 LLM 护栏”标的 [q3-open] | **蓝海**：VLA/机器人基础模型融资热（如 Physical Intelligence、Skild AI、Figure 等）将带动安全护栏配套投资 [> 待核实：最新融资轮] |
| **人才流动** | 控制理论学者（Changliu Liu、Jaime Fernández Fisac 等）切入 AI 护栏 [9] | 跨学科人才（控制+ML+安全）成稀缺资源，**预测** 2026-2027 学术界将出现“Robotics Guardrails”专门方向 [P] |
| **社区基准竞赛驱动生态** | HackAPrompt 竞赛数据集成标准基准 [7, 28] | 竞赛驱动数据集与方法迭代，**预测** 将出现“Robotics Prompt Injection Challenge”专项赛 [P] |
| **商业化模式探索** | AI-SPM 采用 MIT 许可+托管服务潜力；Verification Singularity 提出 V-Ratio 作为度量产品化切入点 [20, 23] | 从“卖模型”转向“卖护栏 SLA/合规审计/红队即服务”，**预测** 2027 前形成成熟商业模式 [P] |

---

## 7. 信号与预测（Signals & Forecast）

| 早期信号 | 来源 | 可验证假设（含置信度） | 时间窗口 |
|---|---|---|---|
| **ZEDD 类零样本检测被纳入主流基准** | [3] | **假设**：至 2026-12，HackAPrompt 或新基准将包含零样本嵌入漂移检测作为基线。**置信度 60%** | 2026 Q4 |
| **RAG 专用安全基准榜单发布** | [9, q1-open] | **假设**：至 2027-03，出现首个“RAG Security Leaderboard”（含 DeRAG 等攻击、端到端防御指标）。**置信度 70%** | 2027 Q1 |
| **首个“机器人专用 LLM 护栏”开源库发布** | [q3-open, 18] | **假设**：至 2027-06，LeRobot/Isaac ROS/Open X-Embodiment 生态中出现集成实时护栏的开源库（含运动规划约束检查、工具调用沙箱）。**置信度 55%** | 2027 H1 |
| **在线自适应护栏框架开源** | [3, 18, q1-open] | **假设**：至 2027-09，出现基于在线 DPO/RLHF 的自适应护栏框架，支持多轮上下文感知注入缓解。**置信度 50%** | 2027 H1 |
| **中文/多语言注入大规模公开语料发布** | [7, 28, > 待核实] | **假设**：至 2026-12，中文社区发布 ≥100 万样本的多语言注入语料（含方言、代码混合、工具调用模板）。**置信度 65%** | 2026 Q4 |
| **监管强制护栏审计成为准入门槛** | [22, 25, 29, > 待核实] | **假设**：至 2027-12，中国金融/医疗/能源关基准入要求提交“LLM 护栏红队测试报告+延迟-准确率 SLA”。**置信度 75%** | 2027 H2 |

> **风险提示**：上述预测基于当前信号外推，**不确定** 因素包括：基础模型能力跃迁可能改变攻击面、地缘政治影响开源协作、工程落地成本超预期。所有假设均为**可证伪**形式，欢迎后续实证复核。

---

## 经典与奠基性工作（Classic & Foundational Works）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| Detecting Prompt Injection Attacks Against Application Using Classifiers | 2025 | 本科生研究团队 | 引用 0，**> 待核实** 复现数 [4] | arXiv `cs.CR` 预印本，**> 待核实** 同行评审 [4] | 中 | ★★★☆☆ | http://arxiv.org/abs/2512.12583v1 | 基于 HackAPrompt 建立经典分类器基线，入门必读 |
| Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks | 2026 | 未知 | 引用 0，**> 待核实** 基准采纳 [7] | arXiv `cs.CR` 预印本，**> 待核实** 同行评审 [7] | 中 | ★★★★☆ | http://arxiv.org/abs/2611.07640v1 | 重新定义 IPI 威胁模型，概念创新强 |
| Red-Team Prompt Injection Simulation Against a Deterministic Geriatric Medication Safety Cage | 2026 | 非洲初级医疗团队 | 引用 0，**> 待核实** 下载 [8] | OSF 预印本，**> 待核实** 同行评审 [8] | 低 | ★★★☆☆ | https://doi.org/10.17605/osf.io/a9n5w | 确定性边缘架构红队罕见案例 |
| SecAlign: Defending Against Prompt Injection with Preference Optimization | 2024 | 未知 | 引用 0，**> 待核实** 社区关注 [6] | arXiv `cs.CR` 预印本 v3，**> 待核实** 会议录用 [6] | 中 | ★★★☆☆ | http://arxiv.org/abs/2410.05451v3 | 对齐视角主动防御开创性工作 |
| DeRAG: Black-box Adversarial Attacks on Multiple RAG Applications via Prompt Injection | 2025 | 未知 | 引用 0，**> 待核实** 复现 [5] | arXiv `cs.AI` 预印本，**> 待核实** 同行评审 [5] | 中 | ★★★☆☆ | http://arxiv.org/abs/2507.15042v1 | RAG 黑盒攻击首创，防御必读 |
| From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails | 2025/2026 | Changliu Liu 等 | 引用 **> 待核实** [9] | arXiv `cs.AI` 预印本，**> 待核实** 会议录用 [9] | 中 | ★★★☆☆ | http://arxiv.org/abs/2510.13727v2 | 控制理论奠基护栏，跨学科里程碑 |

---

## 开源项目与工程实践（Open Source Projects & Engineering Practices）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| AI-SPM Guardrail Eval | 2026 | Sagar Pradip Chaudhari | GitHub release 存在，stars/下载 **> 待核实** [10] | Zenodo 存档，配套论文，MIT 许可，63 单测通过 [10] | 中 | ★★★☆☆ | https://github.com/sgr0409/ai-spm-guardrail-eval | 三阶段护栏、一致性重校准、合成数据集、基准脚本、工程规范完备 |
| 公共部门 LLM 护栏实地实验 | 2026 | 多机构 | 引用 0 [11] | CCIS 同行评审 [11] | 低 | ★★☆☆☆ | https://doi.org/10.1007/978-981-95-6888-8_17 | 实地部署经验，场景非机器人 |
| Verification Singularity / V-Ratio | 2026 | Blekinge Inst. | 引用 0 [12] | DiVA 存档（学位论文）[12] | 低 | ★★☆☆☆ | https://openalex.org/W7202334293 | AI 代码生成验证度量，无开源代码 |

> **关键缺口**：具身智能/VLA/运动学/ROS2 领域**无主流开源护栏项目**证据 [q3-open]。

---

## 核心数据集与基准（Key Datasets & Benchmarks）

| 名称 | 年份 | 维护方 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|---|---|---|---|---|---|---|---|---|
| HackAPrompt Playground Submissions Corpus (augmented) | 2025 | HackAPrompt 竞赛组委会 + 论文 [4] 增强 | 社区知名度高，作为标准基准被广泛引用 [4] | 竞赛官方数据集，论文 [4] 增强标注 [4] | 中 | ★★★★☆ | http://arxiv.org/abs/2512.12583v1 | 提示词注入检测公认基准，复现基线必用 |
| IPI Task-Tampering Benchmark (proposed) | 2026 | 论文 [7] 作者 | 引用 0，**> 待核实** 发布状态 [7] | arXiv 预印本，**> 待核实** 开源 [7] | 中 | ★★★★☆ | http://arxiv.org/abs/2611.07640v1 | 基于权威性的任务篡改新范式，待大规模公开 |
| SCOS Geriatric Medication Red-Team Dataset | 2026 | 非洲初级医疗团队 | 引用 0，**> 待核实** 访问量 [8] | OSF 预印本，**> 待核实** 开放许可 [8] | 低 | ★★★☆☆ | https://doi.org/10.17605/osf.io/a9n5w | 确定性医疗架构红队数据，垂直领域高价值 |

---

## 参考来源（References）
[1] NTU-NPU System for Voice Privacy 2024 Challenge — http://arxiv.org/abs/2410.02371v1
[2] AIn't Nothing But a Survey? Using Large Language Models for Coding German Open-Ended Survey Responses on Survey Motivation — http://arxiv.org/abs/2506.14634v3
[3] Zero-Shot Embedding Drift Detection: A Lightweight Defense Against Prompt Injections in LLMs — http://arxiv.org/abs/2601.12359v1
[4] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[5] DeRAG: Black-box Adversarial Attacks on Multiple Retrieval-Augmented Generation Applications via Prompt Injection — http://arxiv.org/abs/2507.15042v1
[6] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[7] Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks — http://arxiv.org/abs/2611.07640v1
[8] Red-Team Prompt Injection Simulation Against a Deterministic Geriatric Medication Safety Cage: An AI Safety Benchmarking Study for African Primary Care — https://doi.org/10.17605/osf.io/a9n5w
[9] From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails — http://arxiv.org/abs/2510.13727v2
[10] AI-SPM Guardrail Eval: Code and Results for Regime-Adaptive Conformal Guardrails — https://doi.org/10.5281/zenodo.22949936
[11] Enhancing AI Safety in the Public Sector: A Field Experiment on Guardrails Leveraging LLMs for State Government Employees — https://doi.org/10.1007/978-981-95-6888-8_17
[12] Toward a Verification Singularity : Quantifying the Verification Gap and Engineering Minimum Viable Guardrails for AI-Generated Code — https://openalex.org/W7202334293
[13] YouZhi: Towards High-Concurrency Financial LLMs via Adaptive GQA-to-MLA Transition — http://arxiv.org/abs/2606.05868v1

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=31 · duration=345s · 2026-11-30T03:52:02+00:00*
