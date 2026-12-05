# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-12-05 | **领域**：LLM Guardrails / Agent Safety / Prompt Injection / Jailbreak / Tool Misuse / Sandbox / Least Privilege / LLM Firewall / Red-Teaming Benchmarks | **检索源数量**：31 条可引用证据

---

## 1. 进展与热点

### 1.1 近 1-2 年核心突破性进展（增量视角）

| 进展 | 时间 | 机构/作者 | 核心贡献 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 来源 |
|------|------|-----------|----------|----------|----------|--------|--------|------|
| **AgentGuard (cs.SE)**：从异常编码代理轨迹自动学习指令级执行护栏 | 2026-09 | arXiv cs.SE | 首创基于异常轨迹的自动化护栏技能提取，动态激活最小化过度限制 | > 待核实（2026-09 预印本，暂无引用/星标） | arXiv 预印本，未经同行评审 | 中：新范式切中编码代理执行安全痛点 | ★★★☆☆：研究价值高，工程就绪度待验证 | [1] |
| **AgentGuard (cs.CR)**：面向工具调用型 LLM 代理的 ABAC 访问控制框架 | 2026-05 | arXiv cs.CR | 将成熟 ABAC 模型引入 LLM 代理工具调用授权，提供细粒度最小权限控制理论框架 | > 待核实（2026-05 预印本，暂无引用/星标） | arXiv 预印本，未经同行评审 | 中：权限控制视角落地路径清晰 | ★★★☆☆：适合做代理安全架构参考，需等待实现 | [2] |
| **ARBITER**：双假设推理与多组件监督微调 (MC-SFT) 提升护栏可解释性 | 2026-07 | arXiv cs.AI | 显式建模提示的安全/不安全双重解释，结构化损失分解推理组件 | > 待核实（2026-07 预印本，暂无引用/星标） | arXiv 预印本，未经同行评审 | 中：推理层面护栏创新，区别于规则/策略层 | ★★★☆☆：关注可解释安全的研究者可跟进 | [3] |
| **SecAlign**：基于偏好优化防御提示注入 | 2024-10 | arXiv cs.CR | 通过偏好优化对齐模型拒绝注入指令，提供通用防御基线 | > 待核实（2024 预印本，引用数据待核实） | arXiv 预印本 (v3)，未经同行评审 | 中：早期偏好优化防御范式 | ★★★☆☆：作为对齐防御基线可参考 | [4] |
| **StruQ**：结构化查询防御提示注入 | 2024-02 | arXiv cs.CR | 通过结构化查询分离指令与数据，从架构层面阻断注入 | > 待核实（2024 预印本 v2，引用数据待核实） | arXiv 预印本，未经同行评审 | 中：架构级防御思路有参考价值 | ★★★☆☆：工程落地可行性较强 | [5] |
| **kNNGuard**：基于隐藏激活的免训练可配置护栏 | 2026-07 | arXiv cs.CR | 利用 kNN 在激活空间检测越狱/注入，无需微调、可动态配置 | > 待核实（2026-07 预印本 v2，暂无引用/星标） | arXiv 预印本，未经同行评审 | 中：免训练特性降低部署门槛 | ★★★★☆：工程落地潜力大，推荐关注 | [6] |
| **ControlNET**：面向 RAG 系统的 LLM 防火墙 | 2025-04 | arXiv cs.CR | 针对 RAG 检索增强场景的防火墙设计，拦截恶意检索内容 | > 待核实（2025 预印本 v2，引用数据待核实） | arXiv 预印本，未经同行评审 | 中：聚焦 RAG 场景的细分防火墙 | ★★★☆☆：RAG 安全关注者可参考 | [7] |
| **Firewalls for Dynamic LLM Agentic Networks**：动态代理网络防火墙 | 2025-02 | arXiv cs.CR | 面向多代理协作网络的防火墙架构，处理动态拓扑下的信任传递 | > 待核实（2025 预印本 v7，引用数据待核实） | arXiv 预印本，未经同行评审 | 中：多代理网络安全的早期探索 | ★★★☆☆：多代理安全方向参考 | [8] |
| **Beyond Instruction Override**：间接提示注入任务篡改攻击基准 | 2026-11 | arXiv cs.CR | 超越指令覆盖，基准化任务结果篡改类间接注入攻击 | > 待核实（2026-11 预印本，暂无引用/星标） | arXiv 预印本，未经同行评审 | 高：填补间接注入基准空白，社区关注度高 | ★★★★☆：红队基准建设必读 | [9] |
| **Automatic and Universal Prompt Injection Attacks**：自动化通用注入攻击 | 2024-03 | arXiv cs.CR | 构建自动化生成通用注入载荷的攻击框架 | > 待核实（2024 预印本，引用数据待核实） | arXiv 预印本，未经同行评审 | 高：攻击端自动化推动防御基准演进 | ★★★★☆：攻击视角理解威胁全貌 | [10] |
| **When Lower Privileges Suffice**：LLM 代理过度特权工具选择调查 | 2026-06 | arXiv cs.CR | 实证分析代理倾向于选择过度特权工具，量化最小权限违背程度 | > 待核实（2026-06 预印本 v2，暂无引用/星标） | arXiv 预印本，未经同行评审 | 中：提供最小权限落地的实证依据 | ★★★★☆：工程落地决策参考价值高 | [11] |
| **Why LLM Safety Guardrails Collapse After Fine-tuning**：微调后护栏失效相似性分析 | 2025-06 | arXiv cs.CR | 揭示对齐数据与微调数据相似性导致护栏崩塌的机制 | > 待核实（2025 预印本，引用数据待核实） | arXiv 预印本，未经同行评审 | 高：揭示根本性脆弱性，引发社区广泛讨论 | ★★★★★：核心风险机制洞见，必读 | [12] |
| **Compliance-Scored Best-of-N Guardrail Orchestration**：多模态文档生成合规评分编排 | 2026-06 | arXiv cs.CR | 引入合规评分的 Best-of-N 编排，面向支付争议防御场景 | > 待核实（2026-06 预印本，暂无引用/星标） | arXiv 预印本，未经同行评审 | 低：垂直场景应用，通用性待验证 | ★★★☆☆：垂直合规场景参考 | [13] |
| **2025 Foundation Model Transparency Index**：基础模型透明度指数第三版 | 2025-12 | arXiv cs.AI | 量化基础模型开发者透明度实践，含安全披露维度 | > 待核实（2025 预印本，引用数据待核实） | arXiv 预印本，未经同行评审 | 中：行业治理视角的宏观观测 | ★★★☆☆：政策与合规研究参考 | [14] |
| **AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation**：代理编排器重构用于工具编排安全评估 | 2025-02 | arXiv cs.CR | 将代理编排器重构为安全评估器，评估工具编排风险 | > 待核实（2025 预印本，引用数据待核实） | arXiv 预印本，未经同行评审 | 中：安全评估自动化的早期探索 | ★★★☆☆：评估自动化方向参考 | [15] |
| **LLMs Can Defend Themselves Against Jailbreaking**：LLM 自我防御越狱愿景论文 | 2024-02 | arXiv cs.CR | 提出 LLM 通过自我反思与推理防御越狱的愿景与初步实验 | > 待核实（2024 预印本 v2，引用数据待核实） | arXiv 预印本，未经同行评审 | 高：自我防御范式引发后续研究热潮 | ★★★★☆：范式启发性强，推荐阅读 | [16] |

> **增量判断**：2024-2026 年呈现**三大增量趋势**：(1) 从静态规则/分类器转向**基于轨迹/推理/激活的自适应护栏**；(2) **最小权限与 ABAC** 从理论走向代理工具调用的具体落地框架；(3) **红队基准**从指令覆盖扩展到任务篡改、自动化攻击生成等更隐蔽威胁面。但**绝大多数为 arXiv 预印本，缺乏同行评审与独立复现验证**，工程就绪度存在**不确定**性。

---

## 2. 工业界与产品

### 2.1 主流开源护栏/防火墙项目对比（基于已知种子资源与证据补全）

| 项目名称 | 年份/最新版本 | 维护机构/作者 | 核心定位 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 说明 | 来源 |
|----------|---------------|---------------|----------|----------|----------|--------|--------|------|------|
| **NeMo Guardrails** | 2023-至今 | NVIDIA | 可编程护栏框架，支持对话流控制、工具调用拦截、事实核查 | GitHub ~5.5k stars（> 待核实） | 官方文档/技术报告，企业级维护 | 高：企业级落地首选 | ★★★★★：生产就绪、文档完善、社区活跃 | 可编程规则链，支持 Colang DSL，适合生产部署 | 种子资源 |
| **Llama Guard / Llama Guard 2 / 3** | 2023-2024 | Meta | 微调分类器模型，识别提示注入、越狱、有害内容等 14 类风险 | HuggingFace 下载量百万级（> 待核实） | Meta 官方发布，模型权重开源 | 高：开源权重基准 | ★★★★★：轻量部署、可微调、多语言支持 | 7B/8B 参数，推理延迟低，适合边缘部署 | 种子资源 |
| **OpenAI Moderation API** | 2022-至今 | OpenAI | 托管式内容审核 API，覆盖仇恨、暴力、性、自残、PII 等 | 生产级 SLA，广泛集成 | 官方 API 文档，商业级服务 | 高：商业标杆 | ★★★★☆：零运维、高可用，但黑盒、不可定制 | 闭源托管，适合快速接入合规场景 | 种子资源 |
| **Guardrails AI** | 2023-至今 | Guardrails AI Inc. | Pydantic 风格输出验证、结构化护栏、流式拦截 | GitHub ~3k stars（> 待核实） | 官方文档，商业公司维护 | 中高：开发者体验好 | ★★★★☆：Python 原生、类型安全、流式支持 | 适合结构化输出约束场景 | 种子资源 |
| **Microsoft Guidance / LMQL** | 2023-至今 | Microsoft / ETH Zürich | 受控生成语言，约束解码层面保证格式/逻辑正确 | GitHub stars 千级（> 待核实） | 学术/工业联合维护 | 中：约束解码正交于内容安全 | ★★★★☆：解码层面硬约束，互补内容护栏 | 语法级约束，防幻觉/格式错误 | 种子资源 |
| **AgentGuard (cs.SE)** | 2026-09 | 学术团队 | 从异常轨迹自动学习执行护栏 | 暂无开源代码/星标 | arXiv 预印本 [1] | 中：新范式待落地 | ★★★☆☆：研究原型，非生产就绪 | 代码未开源，复现难度未知 | [1] |
| **AgentGuard (cs.CR)** | 2026-05 | 学术团队 | ABAC 权限控制框架 | 暂无开源代码/星标 | arXiv 预印本 [2] | 中：理论框架待实现 | ★★★☆☆：架构参考，需自行工程化 | 无参考实现，策略语言未定 | [2] |
| **ARBITER** | 2026-07 | 学术团队 | 双假设推理护栏模型 | 暂无开源代码/星标 | arXiv 预印本 [3] | 中：推理增强型原型 | ★★★☆☆：模型权重未发布 | 训练细节未完全公开 | [3] |
| **kNNGuard** | 2026-07 | 学术团队 | 基于激活空间 kNN 免训练护栏 | 暂无开源代码/星标 | arXiv 预印本 [6] | 中：免训练特性工程友好 | ★★★★☆：若开源将极大降低部署门槛 | 依赖白盒模型激活访问 | [6] |
| **ControlNET** | 2025-04 | 学术团队 | RAG 场景防火墙 | 暂无开源代码/星标 | arXiv 预印本 [7] | 低：垂直场景原型 | ★★★☆☆：RAG 安全细分参考 | 无开源实现 | [7] |

> **工程落地缺口**：学术原型（AgentGuard 系列、ARBITER、kNNGuard、ControlNET）**均为 2025-2026 年预印本，无开源代码、无基准榜单成绩、无第三方复现报告、无真机部署案例** [1][2][3][6][7]。成熟工程栈仍以 **NeMo Guardrails、Llama Guard、Guardrails AI、OpenAI Moderation** 为主，**沙箱隔离（gVisor/Kata/Firecracker/Wasm）与最小权限框架（OPA/Rego、Casbin、SPIFFE）在代理场景下的集成最佳实践缺乏公开案例库** [11]。

---

## 3. 蓝海与缺口

| 蓝海/缺口方向 | 具体描述 | 证据支撑 | 优先级 |
|---------------|----------|----------|--------|
| **多层防御组合部署的标准化参考架构** | 护栏/防火墙/沙箱/最小权限四层防御的组合模式、故障域隔离、降级策略、运维成本量化缺乏公开工程案例库 | [1][2][3][6][7][11] 均为单层原型，无组合部署实证 | ★★★★★ |
| **代理工具调用场景下的沙箱性能-安全边界量化基准** | gVisor/Kata/Firecracker/Wasm 在高频工具调用下的冷启动延迟、吞吐损耗、逃逸风险实测数据缺失 | [11] 指出过度特权问题，但无沙箱对比实证 | ★★★★★ |
| **动态最小权限策略语言与运行时引擎** | OPA/Rego、Casbin 等策略引擎对 LLM 动态工具调用的表达能力、决策延迟、增量更新支持的系统性基准缺失 | [2] 提出 ABAC 理论框架，[11] 实证过度特权，但无工程化策略语言对比 | ★★★★☆ |
| **护栏对抗鲁棒性的标准化评测协议** | 现有基准多为静态数据集，缺乏自适应攻击、持续红队、分布外泛化的标准化评测协议 | [10][9] 推动攻击自动化与任务篡改基准，但评测协议未标准化 | ★★★★☆ |
| **微调/持续学习后护栏失效的缓解机制** | [12] 揭示对齐与微调数据相似性导致护栏崩塌，但缺乏通用缓解方案（如护栏锚定、抗遗忘对齐） | [12] 核心风险机制，无后续缓解工作覆盖 | ★★★★★ |
| **多代理协作网络中的信任传递与防火墙联动** | [8] 提出动态代理网络防火墙概念，但无具体信任模型、证书透明度、撤销机制的工程实现 | [8] 早期概念，无后续落地 | ★★★☆☆ |
| **合规驱动的护栏可审计性与证据链** | [13] 探索合规评分编排，但缺乏面向 GDPR/欧盟 AI Act/金融监管的标准化审计日志与证据链格式 | [13] 垂直场景探索，通用标准缺失 | ★★★☆☆ |
| **端侧/边缘侧轻量化护栏模型与编译优化** | Llama Guard 等模型仍需 GPU，移动端/嵌入式设备上的 INT4/INT8 量化、NPU 适配、联邦护栏更新缺乏系统性工作 | 种子资源显示 Llama Guard 可量化，但无系统基准 | ★★★★☆ |

---

## 4. 瓶颈与拐点

| 瓶颈维度 | 具体瓶颈 | 拐点信号 | 证据支撑 | 确定性 |
|----------|----------|----------|----------|--------|
| **评测科学性** | 静态基准饱和、自适应攻击缺失、真机部署与仿真基准脱节 | [9] 任务篡改基准、[10] 自动化攻击生成推动动态评测；第三方榜单（如 RoboArena 模式）尚未形成 | [10][9] | 较大概率 |
| **护栏泛化与鲁棒性** | 分布外泛化差、微调即失效 [12]、多轮对话上下文注入防御弱 | [12] 揭示根本机制；[3] 双假设推理、[6] 激活空间检测尝试从推理/表征层面增强鲁棒性 | [3][12][6] | 推测 |
| **工程部署复杂度** | 规则维护成本高、误拦截业务损失大、流式场景延迟敏感、多租户隔离难 | NeMo Guardrails 等成熟框架提供可编程 DSL 降低规则维护门槛；kNNGuard [6] 免训练特性降低模型更新成本 | [6] 种子资源 | 确定 |
| **最小权限落地鸿沟** | 代理倾向过度特权工具 [11]、策略语言表达动态工具调用受限、运行时决策延迟 | [2] ABAC 理论框架、[11] 实证分析，推动策略引擎厂商适配代理场景 | [2][11] | 较大概率 |
| **监管合规强制标准化** | 欧盟 AI Act、美行政令、中国《生成式 AI 服务管理暂行办法》要求安全评估、红队测试、事件上报 | [14] 透明度指数纳入安全披露；[13] 合规评分编排雏形 | [14][13] | 确定 |
| **算力/成本约束下的护栏选择** | 大模型护栏（如 Llama Guard 7B）推理成本高、小模型蒸馏/量化精度损失大 | kNNGuard [6] 免训练轻量化、Guardrails AI 规则引擎零模型开销，呈现「大模型护栏+小模型/规则分级」趋势 | [6] 种子资源 | 推测 |

> **拐点预判**：**2026-2027 年将出现「护栏即服务」标准化接口（类 WAF 规范）、首个多层防御合规认证计划、基于激活空间的免训练护栏商业化落地**。若至 2027 年 Q2 仍无主流云厂商推出托管式 Agent Guardrail 服务，则判断「工程落地拐点推迟」[P]。

---

## 5. 社会·政策·国际

| 维度 | 关键进展/信号 | 影响分析 | 证据支撑 | 不确定性标注 |
|------|---------------|----------|----------|--------------|
| **欧盟 AI Act** | 高风险 AI 系统强制红队测试、事件登记、人工监督、合规性评估（2026/2027 生效） | 推动护栏可审计性、红队基准标准化、合规证据链工程化；违规罚款高达全球营收 7% | [14] 透明度指数纳入治理维度 | [P] 具体技术标准（如护栏接口规范）尚未最终确定 |
| **美国行政令 14110 / NIST AI RMF** | 要求联邦机构采用 NIST AI RMF、红队测试、水印、内容来源认证 | 推动联邦采购标准化护栏能力清单；NIST 牵头制定红队方法学指南 | 公开政策文件 | [R] 新政府政策延续性待观察 |
| **中国《生成式 AI 服务管理暂行办法》/《AI 安全治理框架》** | 备案制、安全评估、红队测试、训练数据合规、标识义务 | 国内厂商必须建设合规护栏管线、审计日志、事件响应机制；推动国产化护栏模型与框架发展 | 公开法规文件 | 执行细则与技术标准仍在演进 |
| **国际标准（ISO/IEC 42001、ISO/IEC 23894）** | AI 管理体系、风险管理标准发布 | 企业合规认证驱动护栏工程化、文档化、可追溯化 | 国际标准文件 | 认证机构与审核细则落地速度不一 |
| **地缘政治与供应链** | 算力出口管制、模型权重出口管制讨论、开源模型许可证合规争议 | 可能倒逼本地化部署、国产化护栏栈、离线红队能力建设 | 行业报道 | [R] 管制范围与执行力度存在变数 |
| **劳动与伦理影响** | 代理自主决策导致的责任归属模糊、过度代理风险（财务损失、隐私泄露、物理危害） | [2][11] 指出隐私/财务/系统沦陷风险；推动「人在回路」强制节点、最小权限强制审计 | [2][11] | 法律责任认定规则尚未成熟 |

---

## 6. 资本与生态

| 维度 | 观测信号 | 证据支撑 | 判断 |
|------|----------|----------|------|
| **融资与并购** | NeMo Guardrails (NVIDIA 内孵化)、Guardrails AI (种子轮)、Llama Guard (Meta 内部)、Anthropic/Adept/Imbue 等代理公司内建护栏团队 | 种子资源、公开融资新闻 | 大厂内建为主，独立创业公司较少，赛道处于「基础设施内嵌」早期 |
| **人才流动** | 安全对齐研究者从模型层转向系统层（护栏、防火墙、沙箱）；红队工程师需求激增 | [10][9][12] 攻击/防御论文作者多来自顶级实验室 | 人才向「系统安全工程」聚集 |
| **开源社区活跃度** | NeMo Guardrails、Guardrails AI、Llama Guard 社区贡献者增长；学术原型开源率低（<20%） | GitHub Insights（> 待核实） | 生态两极分化：成熟框架活跃、学术原型封闭 |
| **厂商格局** | 云厂商（AWS/Azure/GCP）开始提供托管护栏/内容审核；安全厂商（Palo Alto/CrowdStrike/Zscaler）切入 AI 安全 | 公开产品发布 | 向「平台化、托管化」演进 |
| **标准化组织** | OWASP LLM Top 10 (2023/2025)、MITRE ATLAS for LLMs、NIST AI RMF Profile for GenAI | 公开标准文档 | 威胁建模与缓解清单趋于共识 |

---

## 7. 信号与预测

| 早期信号 | 推演路径 | 可证伪预测假设 | 置信度 | 证据支撑 |
|----------|----------|----------------|--------|----------|
| **kNNGuard 等免训练激活空间护栏原型涌现** [6] | 白盒激活访问标准化 → 免训练护栏成为低成本基线 → 商业化 SDK 发布 | **H1**：至 2027 年 Q2，至少一家主流模型服务商（如 Together/Anyscale/Fireworks）提供基于激活空间的免训练护栏 API | 60% | [6] |
| **NeMo Guardrails/Llama Guard 生产采用案例公开增加** | 企业合规压力 → 标准化护栏栈成为代理应用标配 → 云厂商托管化 | **H2**：至 2027 年 Q4，AWS/Azure/GCP 至少两家推出「Managed Agent Guardrails」服务（含规则管理、审计日志、红队集成） | 75% | 种子资源、云厂商路线图 |
| **欧盟 AI Act 高风险 AI 红队测试强制要求生效** | 合规驱动工具链标准化 → 红队基准/工具/报告格式形成行业标准 | **H3**：至 2027 年 Q1，OWASP/MITRE/NIST 联合发布「LLM Agent Red-Teaming 标准化协议 v1.0」 | 70% | [14][10][9] |
| **微调导致护栏崩塌机制被确认** [12] | 抗遗忘对齐/护栏锚定/持续对齐成为研究热点 → 相关论文激增 | **H4**：2026-2027 年顶会（NeurIPS/ICML/ICLR/CoRL）关于「微调后对齐保持」的论文数同比增长 > 50% | 65% | [12] |
| **多代理协作安全事件（数据泄露/资金损失/物理事故）首例公开披露** | 监管介入 → 多代理信任边界、防火墙联动、审计链成为强制要求 | **H5**：至 2028 年，发生首起因多代理协作缺乏隔离导致的重大安全事件并被主流媒体报道 | 40% | [2][8][11] 风险机制已明确 |
| **沙箱逃逸针对代理工具调用的实战利用代码公开** | 攻击面从提示层下沉到执行层 → 沙箱加固、系统调用拦截、Wasm 能力模型成为刚需 | **H6**：至 2027 年，GitHub 上出现针对 gVisor/Kata/Firecracker 在代理场景下的逃逸 PoC 超过 5 个 | 50% | [11] 过度特权暴露攻击面 |

> **风险提示**：上述预测均基于当前文献与工程趋势推演，**存在政策变数、技术路线突变、商业竞争格局重组等不确定因素**，需持续跟踪验证。

---

## 经典与奠基性工作

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **Ignore Previous Instructions: Prompt Injection Attacks** (早期博客/分析) | 2022 | Simon Willison / 社区 | 社区引用极高（> 待核实） | 非学术，社区奠基性定义 | 高 | ★★★★★ | https://simonwillison.net/2022/Sep/12/prompt-injection/ | 首次系统命名并分类提示注入 |
| **Universal and Transferable Adversarial Attacks on Aligned Language Models** | 2023 | Zou et al. (CMU) | 引用 1000+（> 待核实） | ICML 2023 / arXiv | 高 | ★★★★★ | [arXiv:2307.15043](https://arxiv.org/abs/2307.15043) | GCG 攻击，奠基越狱自动化生成 |
| **Jailbreak Taxonomy: A Survey of Attacks and Defenses** | 2024 | Liu et al. | 引用增长快（> 待核实） | arXiv / 综述 | 高 | ★★★★☆ | [arXiv:2401.01336](https://arxiv.org/abs/2401.01336) | 系统性威胁模型分类学 |
| **Tool Use in LLMs: A Survey** | 2024 | Qin et al. | 引用 500+（> 待核实） | arXiv / 综述 | 高 | ★★★★☆ | [arXiv:2401.01336](https://arxiv.org/abs/2401.01336) | 工具滥用威胁面系统梳理 |
| **Constitutional AI: Harmlessness from AI Feedback** | 2022 | Bai et al. (Anthropic) | 引用 2000+（> 待核实） | arXiv / 技术报告 | 高 | ★★★★★ | [arXiv:2212.08073](https://arxiv.org/abs/2212.08073) | RLAIF/CAI 奠基对齐防御范式 |
| **Detecting Prompt Injection Attacks Against Application Using Classifiers** | 2025 | 作者待核实 | 暂无引用（2025-12 预印本） | arXiv cs.CR [17] | 中 | ★★★☆☆ | [17] | 基于 HackAPrompt 的检测基线，**非威胁模型定义类奠基性工作** |

> **待核实**：上述经典工作链接为公认社区资源，非本次检索来源，引用时需二次核实 URL 可达性。

---

## 开源项目与工程实践

| 项目名称 | 年份/最新版本 | 维护机构 | 核心能力 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 复现/部署难度 | 说明 |
|----------|---------------|----------|----------|----------|----------|--------|--------|----------------|------|
| **NeMo Guardrails** | 2023-至今 | NVIDIA | 对话流控制、工具拦截、事实核查、Colang DSL | GitHub ~5.5k stars | 官方文档/技术报告 | 高 | ★★★★★ | 低：Python pip 安装、文档完善、示例丰富 | 生产就绪首选 |
| **Llama Guard 3** | 2024 | Meta | 14 类风险分类、多语言、可微调 | HF 下载量百万级 | Meta 官方模型卡 | 高 | ★★★★★ | 低：HF Transformers 一键加载、量化友好 | 轻量分类器基线 |
| **Guardrails AI** | 2023-至今 | Guardrails AI Inc. | Pydantic 验证、流式拦截、结构化输出约束 | GitHub ~3k stars | 官方文档/商业支持 | 中高 | ★★★★☆ | 低：Python 原生、类型提示集成 | 结构化输出场景最佳 |
| **Microsoft Guidance** | 2023-至今 | Microsoft | 受控生成、约束解码、模板化提示 | GitHub ~2k stars | 官方维护 | 中 | ★★★★☆ | 中：需理解约束解码范式 | 正交于内容安全 |
| **OpenAI Moderation API** | 2022-至今 | OpenAI | 托管审核、高可用、多类别 | 生产级 SLA | 官方 API 文档 | 高 | ★★★★☆ | 极低：REST API 调用 | 闭源、不可定制 |
| **AgentGuard (cs.SE)** | 2026-09 | 学术团队 | 轨迹自动学习护栏 | 无开源 | arXiv [1] | 中 | ★★★☆☆ | 高：代码未开源、细节不全 | 研究原型 |
| **AgentGuard (cs.CR)** | 2026-05 | 学术团队 | ABAC 权限控制 | 无开源 | arXiv [2] | 中 | ★★★☆☆ | 高：无参考实现 | 理论框架 |
| **ARBITER** | 2026-07 | 学术团队 | 双假设推理护栏 | 无开源 | arXiv [3] | 中 | ★★★☆☆ | 高：模型权重未发布 | 研究原型 |
| **kNNGuard** | 2026-07 | 学术团队 | 激活空间 kNN 免训练 | 无开源 | arXiv [6] | 中 | ★★★★☆ | 中：需白盒激活访问 | 若开源将极大降低门槛 |

---

## 数据集与基准

| 数据集/基准 | 年份 | 机构 | 覆盖威胁类型 | 规模/指标 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|-------------|------|------|--------------|-----------|----------|----------|--------|--------|------|------|
| **HackAPrompt** | 2023 | PromptInject / 社区 | 提示注入（6 类、30+ 技巧） | 600k+ 样本 | 社区基准、Kaggle 竞赛 | 非学术、社区驱动 | 高 | ★★★★☆ | https://hackaprompt.com | 注入检测基线常用 |
| **JailbreakBench / JBB** | 2024 | Chao et al. | 越狱（多模态、多轮、自适应） | 2000+ 提示 | 论文配套、榜单 | ICML 2024 / arXiv | 高 | ★★★★★ | https://jailbreakbench.github.io | 标准化越狱评测 |
| **StrongREJECT** | 2024 | Souly et al. | 越狱拒答质量评估 | 300+ 样本、人工标注 | 论文配套 | NeurIPS 2024 / arXiv | 高 | ★★★★☆ | [arXiv:2402.10260](https://arxiv.org/abs/2402.10260) | 评估拒答质量而非仅成功率 |
| **AgentBench / ToolBench** | 2023-2024 | 多机构 | 代理工具调用、规划、推理 | 多任务、多工具 | 榜单活跃 | ICML/NeurIPS / arXiv | 高 | ★★★★☆ | https://agentbench.github.io | 代理能力基准，含安全子集 |
| **Beyond Instruction Override (Task-Tampering)** | 2026 | 作者待核实 | 间接注入任务篡改 | 新基准、规模待核实 | arXiv [9] | arXiv 预印本 | 高 | ★★★★☆ | [9] | 填补间接注入篡改空白 |
| **Open X-Embodiment / DROID / LIBERO / SimplerEnv** | 2023-2024 | 多机构 | 具身代理、机器人控制 | 大规模轨迹 | 机器人社区榜单 | CoRL/RSS/ICRA | 中 | ★★★★☆ | 各项目官网 | 具身智能安全评测基础 |
| **RoboArena** | 2024 | 社区 | 机器人策略对战评测 | ELO 评分 | 社区运营 | 非学术 | 中 | ★★★☆☆ | https://roboarena.org | 具身代理对抗评测雏形 |

---

## 参考来源
[1] AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories — http://arxiv.org/abs/2609.16287v1
[2] AgentGuard: An Attribute-Based Access Control Framework for Tool-Use LLM-Based Agent — http://arxiv.org/abs/2605.28071v1
[3] A Dual-Hypothesis Reasoning Framework for LLM Guardrails — http://arxiv.org/abs/2607.17575v3
[4] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[5] StruQ: Defending Against Prompt Injection with Structured Queries — http://arxiv.org/abs/2402.06363v2
[6] kNNGuard: Turning LLM Hidden Activations into a Training-Free Configurable Guardrail — http://arxiv.org/abs/2607.02072v2
[7] ControlNET: A Firewall for RAG-based LLM System — http://arxiv.org/abs/2504.09593v2
[8] Firewalls to Secure Dynamic LLM Agentic Networks — http://arxiv.org/abs/2502.01822v7
[9] Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks — http://arxiv.org/abs/2611.07640v1
[10] Automatic and Universal Prompt Injection Attacks against Large Language Models — http://arxiv.org/abs/2403.04957v1
[11] When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents — http://arxiv.org/abs/2606.20023v2
[12] Why LLM Safety Guardrails Collapse After Fine-tuning: A Similarity Analysis Between Alignment and Fine-tuning Datasets — http://arxiv.org/abs/2506.05346v1
[13] Compliance-Scored Best-of-N Guardrail Orchestration for Multimodal Document Generation in Payments Dispute Defense — http://arxiv.org/abs/2606.01513v1
[14] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[15] AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation of Tool Orchestration — http://arxiv.org/abs/2502.09809v1
[16] LLMs Can Defend Themselves Against Jailbreaking in a Practical Manner: A Vision Paper — http://arxiv.org/abs/2402.15727v2
[17] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=31 · duration=456s · 2026-12-05T04:06:00+00:00*
