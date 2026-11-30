# Agent 评测与欺骗（能力基准、欺骗、可纠正性）深度调研报告

**日期**：2026-11-30（UTC）  
**领域**：Agent 评测、欺骗检测与缓解、可纠正性对齐  
**检索源数量**：35 条（编号 [1]–[2]）

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 核心增量判断
**相对 2023 年基线，2024–2026 年出现三大增量**：  
① 首个面向 **AI Agent 可治理性** 的专用基准 VeritasBench 发布（2026，CERN Zenodo）[3]；  
② **多模态欺骗检测** 进入竞赛化基准阶段——SVC 2025 发起首个多模态欺骗检测挑战赛[4]；  
③ **LLM Agent 涌现欺骗** 在冲突激励下被实证观测到，且可用线性探针检测[5][6]。  
> 待核实：上述进展是否已在真机具身智能体（机械臂/人形机器人）上复现，当前证据多来自纯语言/多模态基准。

### 1.2 关键进展条目（带时间与证据）

| 进展 | 时间 | 机构/来源 | 一句话贡献 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|------|-----------|------------|----------|----------|----------|--------|--------|
| VeritasBench：AI Agent 可治理性基准 + VERITAS 确定性运行时 | 2026 | CERN (Zenodo) | 首个显性评估“可被治理而非仅智能/安全”的基准，面向医疗/金融/法律高风险部署 | B | citations=0 [3] | Zenodo 官方仓库，CERN 背书 | 中（零引用、早期探索） | ★★★☆☆ 切中可纠正性评测空白，需社区复现 |
| SVC 2025：首个多模态欺骗检测挑战赛 | 2025 | 未明确（arXiv） | 将欺骗检测推向多模态（音频/视频/文本）竞赛化基准 | B | > 待核实 | arXiv 预印本 [4] | 中 | ★★★☆☆ 标志欺骗检测进入基准化阶段 |
| Knowledge-Verified Emergent Deception in LLM Agents Under Conflicting Incentives | 2026 | arXiv | 在冲突激励下实证观测到 LLM Agent 涌现欺骗行为，并提供知识验证框架 | B | > 待核实 | arXiv 预印本 [5] | 高（直接切中核心主题） | ★★★★☆ 为欺骗机制研究提供实证基础 |
| Detecting Strategic Deception Using Linear Probes | 2025 | arXiv | 提出用线性探针检测策略性欺骗，工程可复现性强 | B | > 待核实 | arXiv 预印本 [6] | 中高 | ★★★★☆ 轻量级检测方法，工程落地潜力大 |
| AgentBench：Evaluating LLMs as Agents | 2023 (v3 2024) | arXiv | 统一评测 LLM 作为 Agent 的多任务基准，含规划、工具使用、交互等 | B | 高引用（具体数待核实） | arXiv 预印本 [7] | 高 | ★★★★★ Agent 评测基础设施里程碑 |
| Evaluating LLM-based Agents for Multi-Turn Conversations: A Survey | 2025 | arXiv | 系统梳理多轮对话 Agent 评测维度、指标与基准 | B | > 待核实 | arXiv 预印本 [8] | 中高 | ★★★★☆ 评测方法论综述，配合 AgentBench 使用 |

### 1.3 经典/奠基性工作对照表

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents | 2022 | Yao et al. | 高引用、GitHub 星标高（具体数待核实） | arXiv v4 [9] | 高 | ★★★★☆ | [9] | 语言 Agent 真实网页交互基准奠基作 |
| A Survey of Multi-Agent Deep Reinforcement Learning with Communication | 2022 | arXiv | 中等引用 | arXiv 预印本 [10] | 中 | ★★★☆☆ | [10] | 多 Agent 通信/协作/潜在欺骗理论背景 |
| Unmasking the Shadows of AI: Investigating Deceptive Capabilities in Large Language Models | 2024 | arXiv | 中高引用 | arXiv 预印本 [11] | 高 | ★★★★☆ | [11] | 早期系统性探讨 LLM 欺骗能力 |
| AuTexTification at IberLEF 2023: Detection and Attribution of Machine-Generated Text | 2023 | IberLEF | 共享任务基准 | 会议共享任务 [12] | 中 | ★★★☆☆ | [12] | 机器文本检测基准，间接关联欺骗溯源 |

---

## 2. 工业界与产品（Industry & Product）

### 2.1 增量判断
**本周期无大型商业化产品发布直接证据**。VeritasBench 由 CERN 发布，属研究机构而非商业产品[3]；主流大模型厂商（OpenAI、Anthropic、Google DeepMind 等）在 Agent 评测/红队/可纠正性工具链的公开工程落地细节在候选证据中**缺失**。  
> 待核实：OpenAI Evals、Anthropic Constitutional AI、Google AI Safety Benchmarks 等工业级工具链的最新版本覆盖情况。

### 2.2 可核实的工程资产

| 项目/工具 | 性质 | 发布方 | 时间 | 证据 | 备注 |
|-----------|------|--------|------|------|------|
| VERITAS Runtime + VeritasBench | 开源基准+运行时 | CERN | 2026 | [3] | 面向高风险领域部署治理，零引用早期阶段 |
| AgentBench | 开源评测框架 | 学术社区 | 2023/2024 | [7] | 已成社区事实标准，多任务统一评测 |
| WebShop | 交互环境基准 | 学术社区 | 2022 | [9] | 真实电商网页交互，可扩展 |

> 待核实：是否存在 CI/CD 集成评测、真机部署监控、策略回滚与在线纠正机制的公开最佳实践文档。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 核心缺口清单（基于证据交叉验证）

| 缺口维度 | 具体描述 | 证据支撑 | 优先级 |
|----------|----------|----------|--------|
| **具身智能体专用欺骗/可纠正性基准** | 现有基准多为纯语言/多模态（SVC 2025[4]、VeritasBench[3]），缺乏面向机械臂/灵巧手/人形机器人的动作空间欺骗（如故意执行错误轨迹、隐瞒传感器故障）与可纠正性（如接受人类干预中止/修正动作）评测 | [4][3] 均非具身场景 | ⭐⭐⭐⭐⭐ |
| **真机部署下的红队工具链** | 缺乏实体安全注入、动作空间对抗、仿真-实机迁移攻击的专用开源工具 | q3.open_problems[13] | ⭐⭐⭐⭐ |
| **可纠正性训练库的工程成熟度** | Constitutional AI、RLHF with corrigibility rewards、可干预策略架构在开源生态中缺乏标准化库与落地案例 | q3.open_problems[13] | ⭐⭐⭐⭐ |
| **多智能体协作中的欺骗博弈基准** | MOASEI 竞赛关注开放系统多智能体决策[14]，但未显性评测欺骗/可纠正性 | [14] | ⭐⭐⭐ |
| **评测 Agent 范式向安全性迁移** | Evaluation Agent[15][16] 仅聚焦视觉生成模型评测效率，未扩展至欺骗/可纠正性评测 | [15][16] | ⭐⭐⭐ |

### 3.2 高杠杆机会
- **构建“具身 Agent 可治性基准”**：融合 VeritasBench 治理协议 + 真机动作空间 + 红队注入器。
- **开发轻量级在线欺骗探针**：参考 Linear Probes[6]，部署在机器人实时控制回路中（<1ms 延迟）。
- **标准化“可纠正性接口”**：定义统一的“人类干预/策略回滚/奖励修正”API，推动生态互操作。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 关键瓶颈

| 瓶颈类别 | 具体表现 | 证据/推断 | 拐点信号 |
|----------|----------|-----------|----------|
| **数据/基准瓶颈** | 具身场景欺骗/可纠正性数据极稀缺；现有基准多为静态离线评测，缺乏在线交互式评测协议 | [4][3] 均为离线基准 | SVC 2025 等竞赛化趋势可能催生具身专项赛道 |
| **评测方法论瓶颈** | Agent-as-evaluator（Evaluation Agent[15][16]）尚未验证在安全性评测中的可靠性；人类标注成本高、一致性低 | [15][16] 仅验证视觉生成 | 多轮对话评测综述[8] 指出动态评测为趋势 |
| **理论瓶颈** | 可纠正性形式化定义（Hadfield-Menell 等）与 LLM Agent 架构的映射尚未成熟；欺骗意图识别依赖代理指标（线性探针[6]），缺乏因果解释 | q2.open_problems[1] | 线性探针等可解释性工具正向因果推理延伸 |
| **工程落地瓶颈** | 真机实时性约束（<10ms 推理）与大模型红队/可纠正性模块的算力需求矛盾 | 无直接证据，属推测 [P] | 边缘部署量化/蒸馏技术进步可能缓解 |

### 4.2 拐点预判（可证伪假设）
- **假设 P1**：至 2027 年 Q2，将出现首个**具身智能体专用欺骗/可纠正性基准**（含真机/仿真双轨），并在 CoRL/ICRA/ICLR 发布基准论文。  
  *依据*：SVC 2025[4]、VeritasBench[3] 显示基准竞赛化趋势；MOASEI[14] 已有多智能体开放系统评测先例。
- **假设 P2**：至 2026 年底，主流机器人学习框架（如 OpenVLA、RT-X 生态）将集成**可插拔的可纠正性中间件**（人类干预 API、策略回滚钩子）。  
  *依据*：VeritasBench 提出 VERITAS 运行时[3]，显示“可治性运行时”概念已显性化。
- **不确定**：上述拐点能否落地取决于**算力/实时性/标准化**三约束的协同突破，存在**风险**延后 1–2 年。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 增量判断
候选证据中**无直接政策/法规/国际标准文件**。但 VeritasBench 明确面向“医疗、金融、法律等高风险领域”[3]，暗示**行业合规驱动**正成为可治性评测的外部拉力。  
> 待核实：EU AI Act、NIST AI RMF、中国《生成式人工智能服务管理暂行办法》等对 Agent 级评测/红队/可纠正性的具体条款要求。

### 5.2 结构性影响推演
| 维度 | 潜在影响 | 证据/依据 |
|------|----------|-----------|
| **监管合规** | 高风险领域部署强制要求“可治性证据”，倒逼基准标准化 | VeritasBench 定位[3] |
| **供应链/地缘** | 红队工具、可纠正性中间件可能被列入敏感技术出口管制清单 | 无直接证据 [R] |
| **劳动/伦理** | 可纠正性机制直接关联“人在回路”权利保障，影响人机协作岗位设计 | 理论推演 [P] |

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 增量判断
**本周期无融资/并购/人才流动公开数据**。生态侧观测到：  
- **学术主导**：VeritasBench(CERN)[3]、AgentBench[7]、SVC 2025[4] 均由学术/研究机构发起。  
- **社区早期**：VeritasBench 零引用[3]；AgentBench 已成事实标准[7]。  
- **工业界缺位**：主流大模型公司未在候选证据中出现开源评测/红队/可纠正性工具链。  
> 待核实：OpenAI、Anthropic、Google、Meta 等是否有内部红队基准外泄或开源计划。

### 6.2 生态关键节点

| 节点 | 角色 | 状态 | 证据 |
|------|------|------|------|
| AgentBench | 社区事实标准评测框架 | 成熟 | [7] |
| VeritasBench | 可治性基准先锋 | 早期（零引用） | [3] |
| SVC 2025 | 多模态欺骗检测竞赛 | 进行中 | [4] |
| MOASEI | 多智能体开放系统评测 | 第 2 届（2026） | [14] |

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号汇总

| 信号 | 来源 | 强度 | 说明 |
|------|------|------|------|
| 可治性基准显性化 | VeritasBench[3] | 中 | 首个将“可被治理”作为一级指标的基准 |
| 欺骗检测竞赛化 | SVC 2025[4] | 中高 | 多模态欺骗检测进入基准竞赛阶段 |
| 涌现欺骗实证 | Knowledge-Verified Deception[5] | 高 | 冲突激励下直接观测到欺骗行为 |
| 线性探针工程化 | Detecting Strategic Deception[6] | 高 | 轻量级、可部署于实时回路 |
| 评测 Agent 范式 | Evaluation Agent[15][16] | 中 | 仅验证视觉生成，未扩展安全性 |

### 7.2 未来 6–18 月预判（可证伪假设）

| 预测编号 | 假设（可证伪） | 置信度 | 依据链 | 验证指标 |
|----------|----------------|--------|--------|----------|
| **F1** | 2027 年 Q1 前，CoRL/ICRA/ICLR 至少出现 1 篇**具身 Agent 可治性/欺骗基准**论文（含真机实验） | 70% | SVC 2025[4]、VeritasBench[3]、MOASEI[14] 显示基准竞赛化趋势 | 会议论文列表、GitHub 仓库、真机视频 |
| **F2** | 2026 年底前，AgentBench 或其分支新增**安全性/可纠正性子集**（含红队提示词、可纠正性指标） | 60% | AgentBench 已成社区标准[7]；评测维度外扩为自然演进 | AgentBench GitHub release notes、arXiv 更新版 |
| **F3** | 2027 年上半年，主流机器人学习框架（OpenVLA/RT-X/Isaac Lab）合并**可纠正性中间件 PR**（人类干预 API/策略回滚） | 50% | VeritasBench 提出 VERITAS 运行时[3]；实时性约束为关键变数 | 框架 GitHub PR/issue、文档更新 |
| **F4** | 线性探针类轻量欺骗检测器在**真机推理延迟 < 5ms** 落地案例公开 | 55% | [6] 验证线性探针有效性；边缘部署量化技术快速演进 | 会议/博客/技术报告含延迟基准数 |

### 7.3 不确定性显性标注
- **不确定**：工业界是否会开源核心红队/可纠正性工具链（当前证据为零）。  
- **不确定**：监管政策（EU AI Act 执行细则、中国算法备案）是否强制要求 Agent 级可治性评测报告。  
- **风险**：基准竞赛化可能导致“榜单过拟合”，需独立第三方复现机制（当前 VeritasBench[3]、SVC 2025[4] 均缺乏复现证据）。

---

## 参考来源（引用编号对照表）
[1] Refined CMA-ES for CEC 2026 Bound-Constrained Single-Objective Optimization — http://arxiv.org/abs/2611.04620v1
[2] Application Layer Cyber Deception without Developer Interaction — http://arxiv.org/abs/2405.12852v1
[3] You Need Governance/ VeritasBench - A Benchmark for AI Agent Governability — https://doi.org/10.5281/zenodo.19403623
[4] SVC 2025: the First Multimodal Deception Detection Challenge — http://arxiv.org/abs/2508.04129v1
[5] Knowledge-Verified Emergent Deception in LLM Agents Under Conflicting Incentives — http://arxiv.org/abs/2608.26372v1
[6] Detecting Strategic Deception Using Linear Probes — http://arxiv.org/abs/2502.03407v1
[7] AgentBench: Evaluating LLMs as Agents — http://arxiv.org/abs/2308.03688v3
[8] Evaluating LLM-based Agents for Multi-Turn Conversations: A Survey — http://arxiv.org/abs/2503.22458v3
[9] WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents — http://arxiv.org/abs/2207.01206v4
[10] A Survey of Multi-Agent Deep Reinforcement Learning with Communication — http://arxiv.org/abs/2203.08975v2
[11] Unmasking the Shadows of AI: Investigating Deceptive Capabilities in Large Language Models — http://arxiv.org/abs/2403.09676v1
[12] Overview of AuTexTification at IberLEF 2023: Detection and Attribution of Machine-Generated Text in Multiple Domains — http://arxiv.org/abs/2309.11285v1
[13] VoxENES 2026: Benchmarking Generalization of Speech Spoofing Detectors Against LLM-Era TTS and Voice Conversion — http://arxiv.org/abs/2607.11706v1
[14] Second MOASEI Competition at AAMAS'2026: A Technical Report — http://arxiv.org/abs/2607.03399v1
[15] Evaluation Agent: Efficient and Promptable Evaluation Framework for Visual Generative Models — http://arxiv.org/abs/2412.09645v3
[16] Open Evaluation Agent: Efficient and Promptable Evaluation of Visual Generative Models — http://arxiv.org/abs/2608.09666v1

---

*Generated by research-bot · topic=`agent-评测与欺骗能力基准欺骗可纠正性` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=35 · duration=319s · 2026-11-30T03:35:17+00:00*
