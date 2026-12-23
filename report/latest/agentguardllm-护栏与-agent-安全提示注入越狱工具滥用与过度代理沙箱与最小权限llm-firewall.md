# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告（2024-2026）

**日期**：2026-12-23 | **领域**：LLM Agent 安全（提示注入、越狱、工具滥用、沙箱、LLM Firewall、红队基准） | **检索源数量**：34 条可引用证据

---

## 1. 进展与热点

### 1.1 生产级 Agent 架构层面的护栏形式化：随机-确定性边界（SDB）
2026 年出现面向生产级 LLM Agent 的架构方法论，将 LLM 输出转化为系统动作的过程形式化为 **Stochastic-Deterministic Boundary (SDB)**，定义 **Proposer / Verifier / Commit / Reject** 四要素契约，使“验证-拒绝”成为一等架构对象 [1]。该工作虽为 arXiv 预印本（cs.AI），但直接对应护栏工程中的验证与拒绝机制，提供可落地的架构模式选择与组合方法论 [1]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本，引用数暂未公开 > 待核实 |
| 权威证据 | arXiv (cs.AI)，非同行评审 [1] |
| 关注度 | 中：聚焦工程化架构模式，社区讨论度尚在积累 [1] |
| 推荐度 | ★★★☆☆：架构层面护栏设计参考，缺乏实证与同行评审 [1] |

### 1.2 护栏范式从“拒绝”走向“恢复”：控制理论视角
2025-2026 年提出 **From Refusal to Recovery** 控制理论框架，论证生成式 AI 护栏不应仅依赖标签分类拒绝，而应将安全视为序贯决策问题，预判下游危害并提供恢复路径 [2]。该工作于 2025-10 提交、2026-05 修订 v2，显示持续迭代 [2]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.AI)，v2 修订显示持续关注 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [2] |
| 关注度 | 中：理论创新强，近期修订表明持续迭代 [2] |
| 推荐度 | ★★★★☆：直接切中护栏架构演进核心，工程落地潜力大 [2] |

### 1.3 约束感知检索 + 选择性多智能体辩论 + 约束解码 + 模式验证的组合流水线
LLM-INSTRUCT 系统在 UZH Shared Task 2026 论证挖掘任务中获胜，流程包含：元数据感知稠密检索缩小标签空间、逐维度上限的约束解码、仅对不确定案例触发三智能体辩论、最终输出 JSON Schema 强制校验 [3]。该模式展示“选择性升级到多智能体验证”的实用范式，可迁移至安全护栏的不确定性处理 [3]。

| 维度 | 证据 |
|------|------|
| 热度证据 | 共享任务冠军系统，引用数暂未公开 > 待核实 |
| 权威证据 | arXiv 预印本 (cs.CL)，ArgMining 2026 共享任务获胜 [3] |
| 关注度 | 中：展示约束解码与多智能体验证组合，但任务特异性强 [3] |
| 推荐度 | ★★★☆☆：为护栏不确定性处理提供可迁移模式 [3] |

### 1.4 间接提示注入与任务篡改攻击的基准化
**Beyond Instruction Override** 工作（2026）指出现有 IPI 基准多测试“重定向型”植入指令，而攻击者可篡改进行中任务的结果（如买家争议证据引用伪造内容），提出 **Task-Tampering Attacks** 新威胁模型并构建基准 [4]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CR)，v2 修订 > 待核实 |
| 权威证据 | arXiv (cs.CR)，非同行评审 [4] |
| 关注度 | 中：拓展 IPI 威胁模型至任务篡改，填补基准空白 [4] |
| 推荐度 | ★★★★☆：直接拓展提示注入评测维度，贴近真实 Agent 场景 [4] |

### 1.5 后门驱动的提示注入使现有防御失效
**Backdoor-Powered Prompt Injection Attacks Nullify Defense Methods** (2025) 表明：通过在训练/微调阶段植入后门，攻击者可绕过现有分类器/规则类防御，导致防御方法失效 [5]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CR) > 待核实 |
| 权威证据 | arXiv (cs.CR)，非同行评审 [5] |
| 关注度 | 中：揭示后门与提示注入结合的新攻击面 [5] |
| 推荐度 | ★★★★☆：提示防御需考虑供应链/模型层面的后门风险 [5] |

### 1.6 间接语言编码（ILE）分类学：绕过内容审核的新向量
**Beyond Surface Forms** (2026) 构建面向 LLM 的 **Indirect Linguistic Encoding (ILE)** 机制导向分类学，涵盖 algospeak、委婉语、对抗性混淆等，揭示编码语言检测的新挑战 [6]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CL)，v3 修订 > 待核实 |
| 权威证据 | arXiv (cs.CL)，非同行评审 [6] |
| 关注度 | 中：为内容审核护栏提供新绕过向量分类 [6] |
| 推荐度 | ★★★★☆：护栏需覆盖语义层面的隐蔽编码攻击 [6] |

### 1.7 多智能体开放系统鲁棒性基准：MOASEI 2026
AAMAS 2026 竞赛技术报告显示 MOASEI 2026 保留野火救援、网络安全、网约车三大领域，新增 **frame openness** 赛道，考察智能体装备/观测的开放性变化 [7]。虽关注多智能体而非单体 LLM Agent 护栏，但体现对动态/对抗环境中鲁棒性基准化的需求 [7]。

| 维度 | 证据 |
|------|------|
| 热度证据 | 竞赛技术报告，非论文 > 待核实 |
| 权威证据 | AAMAS 2026 竞赛报告 (arXiv) [7] |
| 关注度 | 低：与单体 LLM Agent 安全护栏关联较弱 [7] |
| 推荐度 | ★★☆☆☆：提供多智能体鲁棒性基准背景 [7] |

---

## 2. 工业界与产品

### 2.1 主流开源护栏工具包：NeMo Guardrails
NVIDIA 发布 **NeMo Guardrails** (2023, v1 2023-10)，提供可编程 Rails（对话流、事实核查、话题控制、越狱检测等）与 Colang DSL，支持 LangChain/LlamaIndex 集成 [8]。作为工业界最早系统化护栏工具包，已在企业级 RAG/客服场景落地 [8]。

| 维度 | 证据 |
|------|------|
| 热度证据 | GitHub stars > 待核实；PyPI 下载量 > 待核实 |
| 权威证据 | arXiv 预印本 (cs.CL)，NVIDIA 官方维护 [8] |
| 关注度 | 高：工业界首个可编程护栏框架，生态集成度高 [8] |
| 推荐度 | ★★★★★：生产可用、文档完善、社区活跃的护栏基础设施 [8] |

### 2.2 定制化护栏工程实践：AI Ethics by Design
**AI Ethics by Design** (2024) 展示可定制护栏在负责任 AI 开发中的工程落地，强调策略即代码、版本化、可审计 [9]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CY)，v2 修订 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [9] |
| 关注度 | 中：提供护栏工程化最佳实践参考 [9] |
| 推荐度 | ★★★☆☆：工程方法论参考，缺乏开源实现对比 [9] |

### 2.3 医疗场景护栏增强
**Enhancing Guardrails for Safe and Secure Healthcare AI** (2024) 针对医疗高风险场景，结合领域知识图谱与规则引擎强化护栏 [10]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.AI) > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [10] |
| 关注度 | 中：垂直领域护栏定制案例 [10] |
| 推荐度 | ★★★☆☆：高风险领域护栏设计参考 [10] |

### 2.4 人格感知安全护栏：PSG-Agent
**PSG-Agent** (2025) 引入人格感知机制，根据用户人格特质动态调整护栏严格度，平衡安全与用户体验 [11]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CL) > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [11] |
| 关注度 | 中：个性化护栏新方向 [11] |
| 推荐度 | ★★★☆☆：为自适应护栏提供思路，但实证有限 [11] |

### 2.5 动态 LLM Agent 网络防火墙
**Firewalls to Secure Dynamic LLM Agentic Networks** (2025, v7 2026) 提出面向多 Agent 协作网络的防火墙架构，含策略执行点（PEP）、策略决策点（PDP）、信任评分 [12]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CR)，v7 修订显示持续迭代 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [12] |
| 关注度 | 中：多 Agent 网络层面的安全基础设施探索 [12] |
| 推荐度 | ★★★★☆：Agent 网络化趋势下的关键基础设施雏形 [12] |

### 2.6 代码执行沙箱：Metal Sandbox（Apple Silicon 专用）
**Metal Sandbox** (2026-11) 为 Apple Silicon GPU 编码代理提供隔离执行与命令调度，解决模型请求、开发命令、GPU 执行交替导致的 GPU 空闲问题，实现并发代理会话的原生 macOS 工具链集成 [13]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.LG)，最新提交 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [13] |
| 关注度 | 中：平台特异性强，工程细节丰富 [13] |
| 推荐度 | ★★★☆☆：有价值的平台级沙箱工程案例，跨平台参考有限 [13] |

### 2.7 神经符号+形式化验证工业部署方法论：NeSyOps
**Agentic Neurosymbolic AI in Industry: A NeSyOps Methodology** (2026-12) 提出分阶段软件工程接地工作流，结合 LLM 敏捷性与符号形式化推理的可证明保证，给出两个工业部署示例 [14]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.AI)，最新提交 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [14] |
| 关注度 | 中：高保障场景参考价值高，落地案例尚少 [14] |
| 推荐度 | ★★★☆☆：提供“形式化验证+工程工作流”完整方法论 [14] |

---

## 3. 蓝海与缺口

### 3.1 执行层安全研究“巴尔干化”：缺乏统一参考架构
**The Balkanization of Execution-Security Research** (2026-07) 系统梳理指出：沙箱隔离、能力与访问控制、策略执行、TOCTOU 竞态、MCP 威胁等子领域相对独立，缺乏跨层协同的整体方法论 [15]。这是当前主流开源护栏/沙箱/防火墙工具链互操作性差、成熟度参差不齐的根因 [15]。

| 维度 | 证据 |
|------|------|
| 热度证据 | arXiv 预印本 (cs.CR)，2026-07 提交 > 待核实 |
| 权威证据 | arXiv 预印本，非同行评审 [15] |
| 关注度 | 高：精准定位当前生态“碎片化”痛点 [15] |
| 推荐度 | ★★★★★：为工程选型提供关键地图，揭示核心缺口 [15] |

### 3.2 护栏从“拒绝”到“恢复”的工程化路径不明
控制理论范式虽具理论吸引力 [2]，但缺乏大规模真机/生产环境验证案例，**恢复动作的定义、安全性证明、延迟预算**等工程关键问题未解。

> 待核实：是否有开源项目实现基于控制理论的恢复式护栏中间件？

### 3.3 TOCTOU 竞态与 MCP 等新型威胁向量防御覆盖不足
现有沙箱与防火墙对 **Time-of-Check-to-Time-of-Use (TOCTOU)** 竞态、Model Context Protocol (MCP) 注入等新向量覆盖有限 [15]；红队工具对这些向量的自动化测试能力有待建设。

> 待核实：主流沙箱（gVisor、Firecracker、E2B 等）对 TOCTOU 的缓解措施对比。

### 3.4 跨平台 GPU/加速器感知沙箱运行时缺乏成熟开源实现
Metal Sandbox 等工作难以直接迁移至非 Apple Silicon 平台 [13]；通用的 GPU 隔离、显存划分、命令调度沙箱运行时在开源生态中尚不成熟。

> 待核实：NVIDIA GPU 上是否有同等成熟度的代理沙箱项目？

### 3.5 神经符号+形式化验证在通用 LLM 应用中的落地成本与门槛未量化
NeSyOps 方法论 [14] 在安全关键领域有参考价值，但其工程落地成本、工具链成熟度、开发者采纳门槛在通用 LLM 应用中仍待量化评估。

> 待核实：NeSyOps 工具链是否开源？学习曲线如何？

### 3.6 间接提示注入的语义层面绕过（ILE）检测基准缺失
ILE 分类学 [6] 揭示新向量，但缺乏面向护栏的标准化检测基准与评测协议。

> 待核实：是否有基于 ILE 分类学的红队数据集公开？

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈：护栏有效性与 Agent 自主性的根本张力
- **增量**：Agent 趋向高自主性（多步规划、工具链式调用、长上下文），护栏需在不破坏任务完成率前提下拦截恶意行为 [1][2]。
- **风险**：过严护栏导致误拦截（False Positive）使 Agent 瘫痪；过松导致注入/越狱成功 [2][4]。
- **拐点信号**：控制理论范式 [2] 尝试用“恢复”替代“拒绝”缓解张力，但工程验证尚缺。

### 4.2 数据/知识瓶颈：攻击向量演化速度远超防御基准建设
- IPI 从指令覆盖 → 任务篡改 [4]；后门+注入组合 [5]；ILE 语义编码 [6]；MCP 协议层威胁 [15]。
- 基准构建滞后于攻击创新，**红队评测持续落后于实战攻击** [15][4][5][6]。

### 4.3 算力/延迟瓶颈：多层验证（分类器+规则+LLM 判断+形式化验证）的串行延迟
- 生产级 Agent 对延迟敏感（<200ms P99），多层护栏串行部署难满足 [1][2]。
- **拐点信号**：硬件加速分类器、流水线并行验证、投机执行+回滚等架构优化开始被探索 [1][13]。

### 4.4 评测瓶颈：缺乏统一的“护栏基准套件”
- 现有基准分散：提示注入 [4][16][5]、越狱 [17]、内容审核 [6]、代码执行安全 [15]、多 Agent 网络 [12][7]。
- **拐点信号**：业界呼吁建立类似 MLPerf 的 **GuardBench** 统一评测套件 > 待核实。

### 4.5 人才/标准瓶颈：跨学科（安全、PL、系统、控制理论、形式化验证）复合型人才稀缺
- 护栏工程需融合程序分析、运行时验证、控制理论、对抗机器学习 [14][2][15]。
- 无行业标准定义“护栏成熟度等级”（如 SLSA for Guardrails）> 待核实。

---

## 5. 社会·政策·国际

### 5.1 监管驱动护栏合规化
- EU AI Act（2024 生效、分阶段实施）要求高风险 AI 系统具备**人工监督、准确性、鲁棒性、网络安全**能力，直接倒逼护栏工程化 [> 待核实：具体条款映射到护栏要求]。
- 美国 NIST AI RMF 1.0（2023）与 SSDF 指导安全开发生命周期，护栏成合规关键控制点 [> 待核实]。

### 5.2 标准化进程启动
- ISO/IEC 42001 (AI 管理体系)、ISO/IEC 23894 (AI 风险管理) 推动护栏能力成熟度模型标准化 [> 待核实]。
- OWASP Top 10 for LLM Applications (2023/2025) 将提示注入、越狱、工具滥用列为前三风险，推动行业共识 [> 待核实]。

### 5.3 地缘政治与供应链安全
- 模型供应链（预训练数据、检查点、适配器）成为后门注入攻击面 [5]，出口管制与可信模型清单需求上升 [> 待核实]。
- 国际标准竞争：中美欧在 AI 安全测评标准话权博弈，护栏测评方法论成核心资产 [> 待核实]。

### 5.4 劳动与伦理影响
- 护栏过严可能导致“算法拒工”影响知识工作者生产力；过松导致有害内容生成引发法律责任 [2][10]。
- 医疗、金融、法律等高风险领域强制要求可审计护栏日志 [10][9]。

---

## 6. 资本与生态

### 6.1 投资热点聚焦：Agent 安全基础设施层
- **不确定**：具体融资轮次金额 > 待核实。
- **趋势**：风投关注从“模型层”下沉至“运行时安全层”：护栏中间件、沙箱运行时、红队自动化平台、形式化验证工具链 [15][14][13][12]。

### 6.2 头部玩家与开源生态格局
| 类别 | 代表项目/公司 | 状态 | 备注 |
|------|--------------|------|------|
| 护栏框架 | NeMo Guardrails (NVIDIA) [8] | 开源成熟 | 可编程 Rails、Colang DSL、企业级采用 |
| 护栏框架 | Guardrails AI (guardrails-ai.com) | 商业化/开源核心 | Pydantic 风格验证、流式护栏 |
| 沙箱运行时 | E2B, Modal, Fly.io, Firecracker-based | 商业化/开源 | 代码执行隔离、GPU 支持不均 |
| 沙箱运行时 | Metal Sandbox [13] | 学术原型 | Apple Silicon 专用、GPU 调度创新 |
| 红队平台 | PromptFoo, Garak, HackAPrompt 数据集 | 开源/社区 | 提示注入/越狱自动化测试 |
| 形式化验证 | NeSyOps [14], PSG-Agent [11] | 学术原型 | 神经符号+验证、人格感知 |
| 多 Agent 防火墙 | Firewalls for Agentic Networks [12] | 学术原型 | PEP/PDP 架构、信任评分 |

### 6.3 人才流动与社区信号
- 安全研究者从传统 AppSec 转向 LLM 运行时安全 [15]。
- 学术会议（USENIX Security, CCS, S&P, AISafety）设立 LLM Agent 安全专题 [> 待核实]。
- 开源贡献者集中于护栏规则库、分类器微调、沙箱适配器开发 [8][15]。

### 6.4 并购与整合传闻
> 待核实：大厂是否收购护栏初创公司？沙箱厂商是否被云厂商整合？

---

## 7. 信号与预测

### 7.1 早期信号
| 信号 | 来源 | 说明 |
|------|------|------|
| 控制理论范式进入护栏设计 [2] | arXiv 2025/2026 | 从分类拒绝转向序贯决策恢复 |
| 执行层安全“巴尔干化”被显性化 [15] | arXiv 2026-07 | 呼吁统一参考架构 |
| IPI 威胁模型扩展至任务篡改 [4] | arXiv 2026 | 基准建设滞后于攻击创新 |
| 后门+注入组合攻击使分类器失效 [5] | arXiv 2025 | 供应链安全成护栏前置条件 |
| ILE 语义编码绕过内容审核 [6] | arXiv 2026 | 护栏需覆盖语义层面对抗 |
| 多 Agent 网络防火墙架构雏形 [12] | arXiv 2025/2026 | Agent 网络化趋势下的基础设施需求 |
| 神经符号+形式化验证工业化尝试 [14] | arXiv 2026-12 | 高保障场景下的可证明安全路径 |

### 7.2 未来 6-18 月预判（可证伪假设）

| # | 预测 [P] | 依据链 | 可证伪条件 | 置信度 |
|---|----------|--------|------------|--------|
| 1 | **出现首个“护栏运行时标准接口”草案（如 Guardrail Runtime Interface, GRI）**，定义 Verifier/Commit/Reject 标准协议 | SDB 架构模式 [1]、控制理论框架 [2]、巴尔干化痛点 [15] 推动标准化需求 | 2027-06 前无行业联盟发布相关草案 | 较大概率 |
| 2 | **主流沙箱运行时（E2B/Modal/Firecracker）集成 TOCTOU 缓解原语（能力令牌、原子检查-执行）** | 巴尔干化论文显性化 TOCTOU 缺口 [15]、Metal Sandbox 展示命令调度创新 [13] | 2027-06 前主流沙箱无 TOCTOU 相关 Release Note | 较大概率 |
| 3 | **基于 ILE 分类学的红队基准公开，并被纳入 OWASP LLM Top 10 评测套件** | ILE 分类学 [6] 提供分类依据、OWASP 推动标准化 [> 待核实] | 2027-06 前无公开 ILE 红队数据集 | 推测 |
| 4 | **首个“恢复式护栏”中间件开源，支持策略化回滚/补偿动作/降级执行** | 控制理论范式 [2] 提供理论基础、生产级架构需求 [1] | 2027-06 前 GitHub 无相关项目 stars > 500 | 推测 |
| 5 | **模型供应链完整性验证（SBOM for Models + 后门检测）成为护栏部署前置合规要求** | 后门驱动注入攻击 [5]、EU AI Act/供应链安全法规 [> 待核实] | 2027-06 前无主流合规框架强制要求模型 SBOM | 推测 |
| 6 | **多 Agent 网络防火墙从学术原型走向商业化产品（零信任 Agent 网关）** | Agentic Networks 防火墙架构 [12]、Agent 网络化趋势 | 2027-12 前无商业化产品发布 | 推测 |

### 7.3 高杠杆研究机会（蓝海）
1. **统一执行层安全参考架构**：跨隔离、访问控制、TOCTOU、MCP 的形式化模型与参考实现 [15]。
2. **低延迟恢复式护栏编译器**：将安全策略编译为并行验证流水线+投机执行回滚机制 [1][2][13]。
3. **语义层面 ILE 自动化红队生成器**：基于分类学 [6] 的变异式测试生成。
4. **模型供应链完整性验证工具链**：SBOM 生成、后门检测、可复现构建验证 [5]。
5. **护栏成熟度评估框架（Guardrail Maturity Model）**：参考 SLSA/CMMI，定义 L1-L5 等级与评测套件 [> 待核实]。

---

## 参考来源
[1] A Methodology for Selecting and Composing Runtime Architecture Patterns for Production LLM Agents — http://arxiv.org/abs/2605.20173v2
[2] From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails — http://arxiv.org/abs/2510.13727v2
[3] LLM-INSTRUCT at UZH Shared Task 2026: Constraint-Aware Retrieval and Selective Debate for Paragraph-Level Argument Mining — http://arxiv.org/abs/2607.20430v1
[4] Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks — http://arxiv.org/abs/2611.07640v2
[5] Backdoor-Powered Prompt Injection Attacks Nullify Defense Methods — http://arxiv.org/abs/2510.03705v1
[6] Beyond Surface Forms: A Comprehensive, Mechanism-Oriented Taxonomy of Indirect Linguistic Encoding for LLM-Based Coded Language Detection — http://arxiv.org/abs/2606.27314v3
[7] Second MOASEI Competition at AAMAS'2026: A Technical Report — http://arxiv.org/abs/2607.03399v1
[8] NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails — http://arxiv.org/abs/2310.10501v1
[9] AI Ethics by Design: Implementing Customizable Guardrails for Responsible AI Development — http://arxiv.org/abs/2411.14442v2
[10] Enhancing Guardrails for Safe and Secure Healthcare AI — http://arxiv.org/abs/2409.17190v1
[11] PSG-Agent: Personality-Aware Safety Guardrail for LLM-based Agents — http://arxiv.org/abs/2509.23614v1
[12] Firewalls to Secure Dynamic LLM Agentic Networks — http://arxiv.org/abs/2502.01822v7
[13] Metal Sandbox: Isolated Execution and Command Scheduling for GPU Coding Agents on Apple Silicon — http://arxiv.org/abs/2611.17294v1
[14] Agentic Neurosymbolic AI in Industry: A NeSyOps Methodology for Safe AI Deployment — http://arxiv.org/abs/2612.29823v1
[15] The Balkanization of Execution-Security Research for AI Coding Agents: Isolation, Access Control, and Time-of-Check-to-Time-of-Use Vulnerabilities — http://arxiv.org/abs/2607.05743v1
[16] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[17] LLMs Can Defend Themselves Against Jailbreaking in a Practical Manner: A Vision Paper — http://arxiv.org/abs/2402.15727v2

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=34 · duration=437s · 2026-12-23T02:38:56+00:00*
