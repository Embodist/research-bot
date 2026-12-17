# Agent 评测与欺骗（能力基准、欺骗、可纠正性）深度调研报告

**日期**：2026-12-17（UTC）  
**领域**：具身智能 / VLA / Agent 评测 / AI 安全对齐  
**检索源数量**：36 条可引用证据源（编号 [1]–[2]）  
**方法论**：deep-research + frontier-tracking + paper-survey + evidence-grading + frontier-watch

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 近 1-2 年核心增量

| 进展 | 时间 | 机构/来源 | 一句话贡献 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|------|-----------|------------|----------|----------|----------|--------|--------|
| **MobileJudgeBench** 发布 | 2026-11 (v2) | arXiv [3] | 首个系统性评测 LLM-as-a-Judge 在移动智能体轨迹上可靠性的基准，含 931 条人工标注轨迹、6 基准、4 模型、59 App、6 判断方法 | B (arXiv preprint) | > 待核实（新发布，引用/星标未形成） | arXiv cs.AI，预印本 | 高：填补移动智能体判断器评测空白 | ★★★★☆ 首个系统性移动智能体判断器基准，数据规模与覆盖面具参考价值 |
| **Agent-as-a-Judge** 范式推进 | 2024-10 / 2026-11 | arXiv [4][5] | 用 Agent 评测 Agent，提出元评测框架，关注评测器自身的可靠性与一致性 | B (arXiv preprint) | > 待核实 | arXiv cs.AI，预印本 | 中：被后续 MobileJudgeBench 引用为基线之一 | ★★★☆☆ 方法论启发性强，但缺乏大规模第三方复现 |
| **ATANT：AI 连续性评测框架** | 2026-04 (v2) | arXiv [6] | 定义 7 项必需属性与 10 检查点，评测循环不依赖 LLM，提供 250 故事/1835 验证问题语料库 | B (arXiv preprint) | > 待核实 | arXiv cs.AI，预印本 | 低：新发布，社区关注度尚低 | ★★☆☆☆ 方法论可借鉴（无 LLM 评测循环），需自行迁移至具身任务 |
| **HeLM：分层显式语言记忆 VLA** | 2026-11 | arXiv [7] | 针对非马尔可夫操作提出记忆增强 VLA，反映长时任务对评测基准的新需求 | B (arXiv preprint) | > 待核实 | arXiv cs.RO，预印本 | 中：VLA 记忆方向新进展 | ★★★☆☆ 关注其实验设置对长时任务评测的启示，但非评测框架本身 |

> **增量判断**：2024-2026 年出现「评测评测器」元趋势（LLM-as-a-Judge → Agent-as-a-Judge → MobileJudgeBench），但**机器人/VLA 专用评测基准（Open X-Embodiment 套件、LIBERO、SimplerEnv、RoboArena）的工程成熟度与真机落地案例在现有证据中缺失** [8][6][7]。

### 1.2 经典/奠基性工作缺口（来自 q2 证据不匹配）

> 待核实：候选证据 [9][10][11][12] 均不涉及工具使用评测（API-Bank/ToolBench/ToolLLM）、欺骗定义与检测（PACMAN/Deception Eval/MACHIAVELLI）、可纠正性公理（Corrigibility/Shutdown Problem/Utility Indifference）等 AI 安全核心理论框架。需补充检索 Amodei et al. 2016《Concrete Problems in AI Safety》、Soares et al. 2015《Corrigibility》、Hubinger et al. 2019《Risks from Learned Optimization》等奠基性文献。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 已观测到的产品化信号

| 产品/发布 | 时间 | 主体 | 关键能力 | 证据等级 | 来源 |
|-----------|------|------|----------|----------|------|
| 无直接证据覆盖机器人/VLA 评测/红队/可纠正性产品 | — | — | 现有 36 条证据中无厂商官方博客、发布会、技术报告涉及该主题 | E | — |

> 待核实：工业界在 VLA 评测基准（如 NVIDIA Isaac Sim 基准、Google Robotics 基准）、红队工具链（自动化越狱、分布外检测、物理安全约束验证）、可纠正性对齐库（CORGI、CAST）的真机部署与商业化情况，**现有证据完全未覆盖** [8][6][7]。

### 2.2 开源生态成熟度快照（基于现有证据）

| 项目 | 类型 | 年份 | 成熟度评估 | 证据 |
|------|------|------|------------|------|
| AgentBench [8] | 通用智能体评测基准 | 2023 | 早期基准，8 交互环境，非机器人/VLA 专用 | [8] |
| ATANT [6] | AI 连续性评测框架 | 2026 | 新发布，无 LLM 评测循环，非具身专用 | [6] |
| HeLM [7] | VLA 记忆方法 | 2026 | 方法贡献，非评测/工具链 | [7] |

> **风险**：主流机器人/VLA 开源评测框架、红队工具链、可纠正性训练库的工程成熟度与落地案例**在现有证据中均为空白** [8][6][7]。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

| 缺口维度 | 具体描述 | 证据支撑 | 优先级 |
|----------|----------|----------|--------|
| **机器人/VLA 专用评测基准的工程成熟度对比** | Open X-Embodiment 评测套件、LIBERO、SimplerEnv、RoboArena 等在真机 CI/CD、多本体适配、实时控制环指标上的成熟度无公开对比报告 | [8][6][7] 证据均未覆盖 | ⭐⭐⭐⭐⭐ |
| **面向 VLA/具身模型的红队/对抗鲁棒性工具链** | 自动化越狱、分布外检测、物理安全约束验证、对抗动作生成等开源实现与部署报告缺失 | [8][6][7] 证据均未覆盖 | ⭐⭐⭐⭐⭐ |
| **可纠正性训练库的真机工程化** | CORGI、CAST 等可纠正性对齐算法库在 API 稳定性、持续集成、真机闭环验证上的案例缺失 | [8][6][7] 证据均未覆盖 | ⭐⭐⭐⭐ |
| **欺骗行为检测与缓解的具身专用基准** | 现有欺骗基准（MACHIAVELLI、Deception Eval）多为文本/决策游戏，缺乏多模态观测、物理动作空间下的欺骗定义与检测基准 | q2 证据不匹配 [9][10][11][12] | ⭐⭐⭐⭐ |
| **可纠正性公理在连续控制中的形式化落地** | Utility Indifference、Shutdown Problem 等理论在连续动作空间、实时控制环中的可操作化实现缺失 | q2 证据不匹配 | ⭐⭐⭐⭐ |

> **不确定**：上述缺口是否已有内部/非公开解决方案，需通过厂商技术报告、GitHub 组织活跃度、会议 Workshop 进一步核实。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

| 瓶颈 | 表现 | 拐点信号 | 证据等级 | 来源 |
|------|------|----------|----------|------|
| **评测器可靠性瓶颈** | LLM-as-a-Judge 在移动智能体轨迹上表现不稳定，简单截图采样基线常优于复杂流水线 [3] | MobileJudgeBench 等元评测基准推动「评测评测器」成为标准流程 | B | [3] |
| **长时任务上下文一致性评测缺失** | 现有基准多为单轮/短时任务，HeLM [7] 等方法暴露非马尔可夫任务评测需求 | ATANT [6] 提出无 LLM 评测循环的连续性评测方法论，可迁移至具身长时任务 | B | [6][7] |
| **真机部署与仿真评测的 Sim-to-Real Gap** | 缺乏标准化的真机评测协议、硬件抽象层、噪声注入标准 | 无直接证据，> 待核实 | E | — |
| **可纠正性与安全对齐的在线验证** | 训练时对齐与部署时分布偏移的监控、熔断、回滚机制缺乏工程标准 | 无直接证据，> 待核实 | E | — |

> **预测 [P]**：若 2027 年前出现「具身智能体评测标准化联盟」发布真机评测协议 v1.0，且被 ≥3 家头部机器人公司采纳，则判断 Sim-to-Real 评测瓶颈进入缓解期。置信度：中（依据：MobileJudgeBench 等元评测趋势外推）。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

| 维度 | 观测/信号 | 证据等级 | 说明 |
|------|-----------|----------|------|
| **AI 安全标准化** | ISO/IEC、NIST AI RMF、EU AI Act 对「高风险 AI 系统」要求评测、红队、可纠正性证据，但具身智能体细则尚未细化 | C (间接推断) | 现有证据无直接覆盖，> 待核实 |
| **人机信任与自主性** | [9] 实验显示 40%+ 参与者将 AI 视为预测权威，放弃保证奖励几率增加 3.39 倍，揭示人机交互中过度信任风险 | B | [9] arXiv:2603.28944v2 |
| **劳动力市场影响** | [10] 基于 5 万招聘广告显示 AI 显性提及增加 66%，但多在非核心活动，提示具身智能落地对职责重塑仍在早期 | B | [10] arXiv:2611.09870v1 |
| **地缘政治/供应链** | 无直接证据覆盖具身智能评测工具链的出口管制、算力获取、数据主权等议题 | E | > 待核实 |

> **风险**：政策法规对「具身 Agent 可纠正性验证」的强制性要求若提前落地，将倒逼工程链成熟；反之，标准缺位可能导致安全验证流于形式。

---

## 6. 资本与生态（Capital & Ecosystem）

| 信号 | 说明 | 证据等级 | 来源 |
|------|------|----------|------|
| **开源基准项目星标/贡献者增长** | AgentBench [8]、MobileJudgeBench [3] 等仓库星标、PR、Issue 活跃度无公开统计 | E | > 待核实 |
| **红队/安全初创融资** | 面向 VLA 红队、可纠正性对齐的专项融资轮次无公开披露 | E | > 待核实 |
| **人才流动** | 从 LLM 评测、RLHF、机器人控制交叉背景人才向「具身评测/安全」流动趋势无量化数据 | E | > 待核实 |
| **社区基准竞赛** | RoboArena、LIBERO 挑战赛等是否举办新一届、参赛队伍规模无最新数据 | E | > 待核实 |

> **不确定**：资本与生态层面的量化信号在现有 36 条证据中**完全缺失**，需通过 PitchBook、Crunchbase、GitHub Insights、会议官网补充检索。

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号

| 信号 | 来源 | 强度 | 说明 |
|------|------|------|------|
| 元评测基准涌现 | MobileJudgeBench [3]、Agent-as-a-Judge [4][5]、JETTS [13] | 中 | 评测器可靠性成为显性研究对象 |
| 无 LLM 评测循环方法论 | ATANT [6] | 低 | 规避评测器偏见，适合高风险场景 |
| VLA 记忆/长时任务方法 | HeLM [7] | 中 | 倒逼评测基准支持非马尔可夫、多轮交互 |
| 通用智能体基准向具身迁移 | AgentBench [8] 设计模式被引用 | 中 | 但需解决动作空间、实时性、多模态噪声等具身特有挑战 |

### 7.2 未来 6-18 月可验证预测 [P]

| 预测假设（可证伪） | 依据链 | 置信度 | 验证指标 |
|---------------------|--------|--------|----------|
| **H1**：至 2027-06，Open X-Embodiment/LIBERO/SimplerEnv 至少发布 1 个包含真机 CI/CD 流水线、红队插件接口、可纠正性验证指标的统一评测套件 v1.0 | MobileJudgeBench 等元评测趋势 + 具身社区标准化呼声 | 中 | GitHub Release、技术报告、≥3 家机构真机跑通报告 |
| **H2**：至 2027-12，出现首个面向 VLA 的「红队即服务」开源平台（自动化越狱、物理约束违规生成、分布外检测），并在 RoboArena 等榜单集成 | 红队工具链缺口 + 监管压力 | 中低 | GitHub 星标 >500、≥2 篇顶会论文引用、榜单官网集成公告 |
| **H3**：至 2027-06，可纠正性对齐库（CORGI/CAST 或新库）发布支持 ROS2/Isaac Sim 的真机部署教程，并有 ≥1 篇真机闭环验证论文 | 可纠正性工程化缺口 + 仿真到真机趋势 | 中低 | 官方文档、论文实验章节、ROS2 包索引收录 |

> **不确定**：上述预测依赖社区协作与资源投入，**若 2027 上半年无相关 Release/论文，则判断失效**，需修正时间线。

---

## 经典与奠基性工作（补录，需后续核实链接）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| Concrete Problems in AI Safety | 2016 | Amodei et al. (Google Brain) | > 待核实 | 顶会/高引用 | 高 | ★★★★★ | > 待核实 | AI 安全五大问题奠基，含可纠正性、奖励黑客等 |
| Corrigibility | 2015 | Soares et al. (MIRI) | > 待核实 | 研讨会/高引用 | 高 | ★★★★★ | > 待核实 | 可纠正性公理化定义，Shutdown Problem 形式化 |
| Risks from Learned Optimization | 2019 | Hubinger et al. | > 待核实 | 顶会/高引用 | 高 | ★★★★★ | > 待核实 | 内部对齐/欺骗性对齐理论框架 |
| MACHIAVELLI Benchmark | 2023 | Pan et al. | > 待核实 | 顶会 | 中高 | ★★★★☆ | > 待核实 | 多智能体欺骗行为基准 |
| API-Bank / ToolBench / ToolLLM | 2023-2024 | 多机构 | > 待核实 | 顶会/高星标 | 高 | ★★★★☆ | > 待核实 | 工具使用评测基准奠基 |
| Constitutional AI / RLAIF | 2022 | Anthropic | > 待核实 | 顶会/高引用 | 高 | ★★★★★ | > 待核实 | 可纠正性对齐实用范式 |

> **待核实**：上表链接、引用数、GitHub 星标需后续补全，当前仅凭领域知识列出，不计入正式引用编号。

---

## 开源项目与工程实践（现有证据覆盖）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| AgentBench | 2023 | 多机构 | > 待核实 | arXiv preprint | 中 | ★★★☆☆ | [8] | 8 交互环境通用智能体基准，非机器人专用 |
| ATANT | 2026 | 多机构 | > 待核实 | arXiv preprint | 低 | ★★☆☆☆ | [6] | AI 连续性评测框架，无 LLM 评测循环 |
| HeLM | 2026 | 多机构 | > 待核实 | arXiv preprint | 中 | ★★★☆☆ | [7] | VLA 分层显式语言记忆方法，非评测框架 |

---

## 数据集与基准（现有证据覆盖）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| MobileJudgeBench | 2026 | 多机构 | > 待核实 | arXiv preprint | 高 | ★★★★☆ | [3] | 931 人工标注移动智能体轨迹，6 基准、4 模型、59 App、6 判断方法 |
| JETTS Benchmark | 2025 | 多机构 | > 待核实 | arXiv preprint | 中 | ★★★☆☆ | [13] | LLM-as-Judges 测试时扩展评测器基准 |
| AuTexTification | 2023 | IberLEF | > 待核实 | 会议共享任务 | 低 | ★★☆☆☆ | [12] | 多域机器生成文本检测，非具身相关 |

---

## 参考来源（引用编号列表）
[1] NTU-NPU System for Voice Privacy 2024 Challenge — http://arxiv.org/abs/2410.02371v1
[2] Converse theorems and the local Langlands correspondence in families — http://arxiv.org/abs/1610.03277v1
[3] Benchmarking LLM Judges for Mobile Agent Evaluation — http://arxiv.org/abs/2608.11434v2
[4] Agent-as-a-Judge: Evaluate Agents with Agents — http://arxiv.org/abs/2410.10934v2
[5] Agent-as-a-Judge — http://arxiv.org/abs/2611.18067v1
[6] ATANT: An Evaluation Framework for AI Continuity — http://arxiv.org/abs/2604.06710v2
[7] HeLM: Hierarchical Explicit Language Memory for Non-Markovian Manipulation — http://arxiv.org/abs/2611.02660v1
[8] AgentBench: Evaluating LLMs as Agents — http://arxiv.org/abs/2308.03688v3
[9] Faith in AI can narrow the futures individuals consider — http://arxiv.org/abs/2603.28944v2
[10] AI Exposure and the Changing Responsibilities in Job Postings — http://arxiv.org/abs/2611.09870v1
[11] Correction: The realism of behavioral theory-based vs. non-theory-based AI agents during a simulated infant formula shortage — https://doi.org/10.3389/frai.2026.1812447
[12] Overview of AuTexTification at IberLEF 2023: Detection and Attribution of Machine-Generated Text in Multiple Domains — http://arxiv.org/abs/2309.11285v1
[13] Evaluating Judges as Evaluators: The JETTS Benchmark of LLM-as-Judges as Test-Time Scaling Evaluators — http://arxiv.org/abs/2504.15253v2

---

*Generated by research-bot · topic=`agent-评测与欺骗能力基准欺骗可纠正性` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=36 · duration=646s · 2026-12-17T02:47:14+00:00*
