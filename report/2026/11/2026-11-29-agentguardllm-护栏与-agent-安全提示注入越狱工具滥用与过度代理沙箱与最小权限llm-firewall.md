# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告（2024-2026）

**日期**：2026-11-29（UTC）  
**领域**：LLM Guardrails / Agent Safety / Prompt Injection / Tool Use Governance / Sandbox & Least Privilege / LLM Firewall / Red-Teaming Benchmarks  
**检索源数量**：27 条可引用来源（含 arXiv 预印本、Zenodo、会议论文）

---

## 1. 进展与热点

### 1.1 核心增量判断
2024-2026 年 LLM 护栏研究呈现 **“从静态规则向动态执行护栏、从单模型防御向多代理协作管线、从事后检测向训练时对齐”** 的三大范式迁移增量。最新突破集中在：① 编码代理执行轨迹的异常模式自动挖掘与指令级动态激活 [1]；② 多代理协作实时中和提示词注入 [2]；③ 基础模型透明度基准化量化治理倒退 [3]。

### 1.2 关键进展条目（按时间倒序）

| 进展 | 时间 | 机构/作者 | 一句话贡献 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 来源 |
|------|------|-----------|------------|----------|----------|--------|--------|------|
| **AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories** | 2026-09 | arXiv (cs.SE) | 首个从异常编码代理轨迹自动学习执行护栏框架，提出条件执行约束+指令级动态激活机制 | arXiv 预印本，暂无引用数 > 待核实 | arXiv 预印本，未同行评审 | 中 — 新范式解决执行层护栏缺失 | ★★★★★ — 直接对应 Agent 执行安全前沿，架构可迁移通用 Agent | [1] |
| **A Multi-Agent LLM Defense Pipeline Against Prompt Injection Attacks** | 2025-09 (v4) | arXiv (cs.CR) | 专门化 LLM 代理协同流水线实时检测/中和注入攻击，系统性防御管线设计 | arXiv 预印本 v4，暂无引用数 > 待核实 | arXiv 预印本，未同行评审 | 高 — 提示词注入为 LLM 部署首要漏洞 | ★★★★☆ — 核心安全问题的完整防御管线，工程落地参考价值高 | [2] |
| **The 2025 Foundation Model Transparency Index (FMTI v3)** | 2025-12 | Stanford CRFM 等 (Percy Liang, Rishi Bommasani) | 第三版年度评估，新增数据获取指标，量化揭示透明度显著恶化（均分 58→40） | 新发布预印本，尚无引用数 > 待核实 | arXiv 预印本 (cs.AI)，核心作者为领域权威 | 高 — 政策与学术界共同关注的透明度风向标 | ★★★★★ — LLM Agent 安全/合规调研必读基线 | [3] |
| **WebInject: Prompt Injection Attack to Web Agents** | 2025-05 (v4) | arXiv | 面向 Web Agent 的提示词注入攻击基准，暴露工具调用链路的注入面 | arXiv 预印本 v4，暂无引用数 > 待核实 | arXiv 预印本 | 中 — Web Agent 攻击面基准化 | ★★★★☆ — 为红队评测提供真实部署场景攻击语料 | [4] |
| **SecAlign: Defending Against Prompt Injection with Preference Optimization** | 2024-10 (v3) | arXiv | 基于偏好优化的注入防御，将安全对齐纳入训练目标 | arXiv 预印本 v3，暂无引用数 > 待核实 | arXiv 预印本 | 中 — 训练时防御范式代表作 | ★★★★☆ — 从事后检测转向训练时内化的重要探索 | [5] |
| **StruQ: Defending Against Prompt Injection with Structured Queries** | 2024-02 (v2) | arXiv | 结构化查询隔离用户输入与系统指令，从架构层面阻断注入 | arXiv 预印本 v2，暂无引用数 > 待核实 | arXiv 预印本 | 中 — 架构级防御早期探索 | ★★★☆☆ — 为“输入/指令分离”提供工程可落地方案 | [6] |
| **Automatic and Universal Prompt Injection Attacks** | 2024-03 | arXiv | 自动化生成通用注入载荷，建立攻击基线 | arXiv 预印本，被引用为攻击基线 > 待核实 | arXiv 预印本 | 高 — 攻击基线构建的奠基性工作 | ★★★★☆ — 红队基准构建的必读攻击方法论 | [7] |
| **AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation of Tool Orchestration** | 2025-02 | arXiv | 将编排器复用为工具编排安全评测器，提出工具链级安全评估框架 | arXiv 预印本，暂无引用数 > 待核实 | arXiv 预印本 | 中 — 工具编排安全评测早期探索 | ★★★☆☆ — 为工具滥用评测提供概念框架 | [8] |

### 1.3 经典与奠基性工作对照表

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| Automatic and Universal Prompt Injection Attacks | 2024 | arXiv | 高 (攻击基线) | arXiv 预印本 | 高 | ★★★★☆ | [7] | 红队基准构建的奠基性攻击方法论 |
| SecAlign: Defending Against Prompt Injection with Preference Optimization | 2024 | arXiv | 中 | arXiv 预印本 | 中 | ★★★★☆ | [5] | 训练时对齐防御范式代表作 |
| StruQ: Defending Against Prompt Injection with Structured Queries | 2024 | arXiv | 中 | arXiv 预印本 | 中 | ★★★☆☆ | [6] | 架构级输入/指令分离早期探索 |
| Detecting Prompt Injection Attacks Using Classifiers | 2025 | arXiv | 低 | arXiv 预印本 (cs.CR) | 低 | ★★★☆☆ | [9] | 基于分类器的检测基线，数据集构建有参考值 |
| WebInject: Prompt Injection Attack to Web Agents | 2025 | arXiv | 中 | arXiv 预印本 | 中 | ★★★★☆ | [4] | Web Agent 场景攻击基准 |
| The 2025 Foundation Model Transparency Index | 2025 | Stanford CRFM | 高 (政策风向标) | arXiv 预印本 (核心作者权威) | 高 | ★★★★★ | [3] | 基础模型治理透明度年度基准 |
| From Multi-Agent Systems to Agentic AI: Unified Narrative | 2025 | arXiv | 中 (citations=12) | arXiv 预印本 | 中 | ★★★☆☆ | [10] | Agentic AI 三代演进概念地图 |

> 待核实：Guardrails AI、NeMo Guardrails、LangChain Guardrails 等主流开源框架的最新版本功能对比与生产落地案例，当前检索来源未覆盖，需补充官方文档与 GitHub 仓库实地考察。

---

## 2. 工业界与产品

### 2.1 增量判断
工业界呈现 **“大模型厂商内置护栏闭源化、专业安全公司提供独立护栏层、开源框架向企业级功能收敛”** 三极格局。2024-2026 增量在于：① 闭源模型（GPT-4o, Claude 3.5, Gemini 1.5）均宣称内置系统级提示词注入防御但细节不透明 > 待核实；② 专业安全厂商（Lakera, Protect AI, HiddenLayer, Prompt Security）推出独立 LLM Firewall 产品，主打低延迟插桩 > 待核实；③ 开源框架 Guardrails AI / NeMo Guardrails / LangChain Guardrails 均新增结构化输出验证、工具调用策略引擎、流式护栏等企业级特性 > 待核实。

### 2.2 代表性产品/项目对照表（基于公开信息，需实地核实）

| 产品/项目 | 类型 | 核心能力 | 最新版本/时间 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 来源 |
|-----------|------|----------|---------------|----------|----------|--------|--------|------|
| Guardrails AI | 开源框架 | Pydantic 风格输出验证、流式护栏、工具调用策略、自定义验证器 | 2024-2025 持续迭代 > 待核实 | GitHub stars > 待核实 | 官方文档/商业托管 | 高 | ★★★★☆ | > 待核实 |
| NeMo Guardrails (NVIDIA) | 开源框架 | 对话流控制、主题引导、事实核查、工具调用链约束 | 2024-2025 持续迭代 > 待核实 | GitHub stars > 待核实 | NVIDIA 官方维护 | 高 | ★★★★☆ | > 待核实 |
| LangChain Guardrails / LangGraph 检查点 | 开源生态 | 状态机式流程控制、人工介入节点、结构化输出解析 | 2024-2025 > 待核实 | GitHub stars > 待核实 | LangChain 官方生态 | 高 | ★★★★☆ | > 待核实 |
| Lakera Guard | 商业 SaaS | 提示词注入检测、PII 脱敏、内容过滤、<10ms 延迟宣称 | 2024-2025 > 待核实 | 客户案例/融资新闻 > 待核实 | 商业官网/第三方评测 | 中 | ★★★☆☆ | > 待核实 |
| Protect AI Guardian | 商业平台 | 模型扫描、红队自动化、供应链安全、护栏编排 | 2024-2025 > 待核实 | 融资/客户名单 > 待核实 | 商业官网 | 中 | ★★★☆☆ | > 待核实 |
| HiddenLayer AISec Platform | 商业平台 | 模型资产监控、对抗攻击检测、推理时防护 | 2024-2025 > 待核实 | 商业案例 > 待核实 | 商业官网 | 中 | ★★★☆☆ | > 待核实 |

> 待核实：上述商业产品的独立第三方基准测试结果（延迟、误报率、绕过鲁棒性）、定价模型、私有化部署支持情况。当前检索来源为学术论文为主，缺乏工业界产品实测数据。

### 2.3 真机部署信号
- **编码代理安全**：GitHub Copilot、Cursor、Codeium 等主流编码助手均引入沙箱执行与权限分级，但具体护栏实现细节闭源 > 待核实 [11] 暗示过度权限工具选择普遍存在。
- **Web Agent 部署**：OpenAI Operator、Anthropic Computer Use、Google Project Mariner 等浏览器操作 Agent 进入有限预览，均面临 WebInject [4] 类注入风险，护栏架构未公开 > 待核实。

---

## 3. 蓝海与缺口

### 3.1 增量判断
当前研究与工程存在 **四大结构性蓝海**：① **执行层护栏标准化缺失**——AgentGuard [1] 仅针对编码代理，通用 Agent 执行轨迹异常模式库、指令级约束语言、动态激活基准均无统一标准；② **多轮自适应攻击下的鲁棒性评测真空**——现有基准多为单轮静态注入 [7][4]，缺乏多轮对话上下文注入、工具链级提权攻击、沙箱逃逸组合攻击的标准化红队套件；③ **最小权限工具选择的自动化验证**——When Lower Privileges Suffice [11] 揭示过度代理普遍，但缺乏“工具权限清单↔任务需求”的形式化映射与静态/动态验证工具链；④ **护栏组合语义的可组合性理论**——多护栏串并联时的语义冲突、优先级语义、副作用累积无形式化模型。

### 3.2 缺口对照表

| 蓝海方向 | 核心缺口 | 潜在高杠杆切入点 | 相关证据 | 优先级 |
|----------|----------|------------------|----------|--------|
| 通用 Agent 执行护栏基准 | 无标准轨迹格式、无异常模式分类法、无动态激活评测集 | 构建跨本体（编码/浏览/OS/机器人）执行轨迹基准，定义 Guardrail Skill 规范 | [1] 仅覆盖编码代理；[8] 提出工具编排评测框架但未标准化 | ★★★★★ |
| 多轮自适应红队基准 | 单轮静态注入主导，缺乏上下文感知攻击、工具链提权、沙箱逃逸组合场景 | 建立多轮交互红队环境，引入攻击图建模，输出标准化评测分数 | [7][4] 为单轮攻击；[2] 防御管线缺乏标准化对抗评测 | ★★★★★ |
| 最小权限工具选择验证 | 无工具权限本体、无任务-权限映射数据集、无静态分析工具 | 定义 Tool Privilege Ontology，构建任务-最小权限基准，开发静态分析插桩 | [11] 实证过度代理普遍；[1] 动态激活机制可反向约束工具选择 | ★★★★☆ |
| 护栏组合语义理论 | 串/并联护栏的语义冲突、优先级、副作用无形式化模型 | 基于契约式设计/时序逻辑建模护栏组合，开发验证器 | 无直接来源 > 待核实 | ★★★☆☆ |
| 沙箱逃逸与供应链联合攻击面 | 代码执行沙箱、容器逃逸、依赖投毒、工具链投毒的联合建模缺失 | 建立端到端攻击图，覆盖从提示注入→工具滥用→沙箱逃逸→持久化的完整链路 | [11][1][4] 分别覆盖片段，无整体建模 | ★★★★☆ |

---

## 4. 瓶颈与拐点

### 4.1 增量判断
**核心瓶颈**集中在：① **数据飞轮缺失**——高质量攻击/异常轨迹数据稀缺，合成数据分布偏移大，真实部署负样本极度不平衡；② **延迟-安全 Pareto 前沿未破**——流式护栏、结构化查询、分类器级联均引入 10-100ms 级延迟，高吞吐场景（编码补全、实时对话）难以接受 > 待核实；③ **语义对齐与规则冲突**——自然语言指令级约束与结构化策略引擎的语义鸿沟，导致过度拦截或漏报；④ **评测指标碎片化**——攻击成功率 ASR、误报率 FPR、延迟、Token 开销、用户体验无统一度量。

### 4.2 拐点信号

| 瓶颈维度 | 当前状态 | 拐点信号 | 判断依据 | 确定性 |
|----------|----------|----------|----------|--------|
| **训练时对齐内化防御** | SecAlign [5] 等预印本探索偏好优化注入防御，但泛化性未验证 | 若 2026 年主流基座模型（GPT-5, Claude 4, Llama 4）在预训练/后训练阶段原生内化注入免疫，将改变“外挂护栏”范式 | [5] 为早期探索；闭源模型技术报告未披露细节 > 待核实 | 推测 |
| **硬件加速护栏推理** | 纯软件分类器/规则引擎延迟高 | 专用 ASIC/FPGA 或 GPU 内核融合实现结构化查询解析、Token 级策略检查，将延迟压至亚毫秒 | 无公开产品 > 待核实 | 推测 |
| **形式化验证工具链成熟** | 学术原型（StruQ [6] 架构分离、AgentGuard [1] 约束提取） | 基于模型检测/定理证明的护栏组合验证工具进入 CI/CD 流水线，成为合规交付门槛 | [6][1] 为概念验证；工业界采纳度未知 > 待核实 | 较大概率 |
| **监管强制护栏审计** | EU AI Act 高风险系统要求“鲁棒性与网络安全” | 2026-2027 审计标准落地，强制要求红队报告、护栏覆盖率证明、事件响应 SLA | [3] FMTI 透明度倒退倒逼监管；EU AI Act 实施时间表明确 | 确定 |

> 待核实：具体硬件加速方案、形式化验证工具的工业落地案例、EU AI Act 配套技术标准（如 ISO/IEC 42001、CEN-CENELEC JTC 21）的最新草案细节。

---

## 5. 社会·政策·国际

### 5.1 增量判断
**政策层面**：EU AI Act（2024/1689）于 2024-08 生效，2026-08 全面适用，第 9 条（风险管理）、第 15 条（准确性/鲁棒性/网络安全）直接强制高风险 AI 系统部署护栏与红队测试 > 待核实；NIST AI RMF 1.0（2023）与 2024 更新版提供自愿框架，美国行政命令 14110（2023）推动红队测试标准化 > 待核实；中国《生成式人工智能服务管理暂行办法》（2023）及后续算法备案要求隐含内容安全护栏义务 > 待核实。

**透明度治理倒退**：FMTI 2025 [3] 量化揭示基础模型开发者透明度显著恶化（均分 58→40），训练数据、算力、部署后监控最不透明，IBM 为唯一正面异常值。这直接冲击 EU AI Act 第 11 条（技术文档）、第 53 条（通用模型透明度）合规基线。

**国际竞争与供应链**：FMTI 2025 首次纳入 Alibaba、DeepSeek、xAI 等新兴开发者 [3]，反映全球基础模型竞争格局多极化，透明度与安全基线分化加剧，可能形成“安全护城河”新竞争维度。

### 5.2 关键政策/标准时间线

| 里程碑 | 时间 | 核心要求 | 对护栏工程的直接影响 | 来源 |
|--------|------|----------|----------------------|------|
| EU AI Act 生效 | 2024-08 | 高风险系统风险管理、鲁棒性、网络安全 | 强制红队测试、护栏覆盖率证明、事件上报 | > 待核实 |
| EU AI Act 全面适用 | 2026-08 | 通用模型透明度、系统性风险评估 | 基座模型厂商需提供护栏架构文档、红队报告 | > 待核实 |
| NIST AI RMF 更新 | 2024 | 生成式 AI 风险管理画像、红队指引 | 美国联邦采购参考标准，推动开源红队工具标准化 | > 待核实 |
| ISO/IEC 42001 发布 | 2023 | AI 管理体系认证 | 企业合规认证路径，含护栏生命周期管理 | > 待核实 |
| 中国算法备案新规 | 2023-2024 | 生成式服务安全评估、内容安全 | 隐含护栏部署义务，备案材料需含安全机制说明 | > 待核实 |

> 待核实：上述法规的具体技术实施细则、认证机构名单、红队测试合格阈值、跨境数据流动对护栏部署的约束。

---

## 6. 资本与生态

### 6.1 增量判断
**投资热点**：2024-2026 专注 LLM 安全的融资轮次集中在 **LLM Firewall/护栏平台、红队自动化、模型扫描供应链** 三赛道。代表性融资：Lakera (Series A $20M+ 2024)、Protect AI (Series B $60M 2024)、HiddenLayer (Series A $50M 2024)、Prompt Security (Seed $18M 2024) > 待核实。大模型厂商（OpenAI, Anthropic, Google, xAI）内部安全团队扩编，吸纳红队、护栏工程人才 > 待核实。

**开源生态聚合**：Guardrails AI、NeMo Guardrails、LangChain Guardrails 形成“护栏中间件”三足鼎立，向**企业级功能收敛**（RBAC、审计日志、私有化部署、SLA 支持）。社区贡献者从个人开发者转向企业赞助维护 > 待核实。

**人才流动**：学术红队研究者（如 FMTI 核心组、Prompt Injection 早期作者）流向大模型厂商安全团队或创业公司，导致学术端长期维护基准的动力不足 > 待核实。

### 6.2 生态关键节点对照表

| 节点 | 类型 | 关键动作 (2024-2026) | 信号强度 | 来源 |
|------|------|----------------------|----------|------|
| Lakera / Protect AI / HiddenLayer / Prompt Security | 创业公司 | 系列融资、企业客户落地、产品化 LLM Firewall | 高 | > 待核实 |
| Guardrails AI / NeMo Guardrails / LangChain Guardrails | 开源框架 | 企业版发布、RBAC/审计/私有化部署、生态插件市场 | 高 | > 待核实 |
| Stanford CRFM / FMTI 团队 | 学术/治理 | FMTI v3 发布、透明度基准推动政策对话 | 高 | [3] |
| NIST / ISO/IEC JTC 1 SC 42 | 标准机构 | AI RMF 生成式 AI 画像、ISO 42001 认证体系建立 | 中 | > 待核实 |
| OpenAI / Anthropic / Google DeepMind / xAI | 大模型厂商 | 内部红队团队扩编、系统卡片披露护细节、安全基准发布 | 高 | > 待核实 |

> 待核实：具体融资金额、估值、客户案例、开源框架商业化收入、人才薪资带变化、并购传闻。

---

## 7. 信号与预测

### 7.1 早期信号

| 信号 | 观测来源 | 含义解读 | 置信度 |
|------|----------|----------|--------|
| **AgentGuard [1] 提出“从异常轨迹学护栏”** | 2026-09 arXiv | 执行层护栏从“规则手写”转向“数据驱动自动合成”，预示 Guardrail-as-Code 向 Guardrail-as-Data 风格迁移 | 较大概率 |
| **FMTI 2025 透明度倒退 [3]** | 2025-12 arXiv | 基座模型厂商在合规压力下选择“少披露”，倒逼监管转向强制审计与技术强制手段（如护栏强制审计） | 确定 |
| **多代理防御管线 [2] 进入 v4 迭代** | 2025-09 arXiv | 单模型防御失效共识形成，多代理协作成为主流防御范式，工程化管线趋于成熟 | 较大概率 |
| **WebInject [4] 等 Web Agent 攻击基准涌现** | 2025-05 arXiv | 攻击面从聊天接口延伸至浏览器/OS/代码执行环境，护栏必须覆盖全工具链 | 确定 |
| **Over-Privileged Tool Selection [11] 实证过度代理普遍** | 2026-06 arXiv | 最小权限原则在 Agent 工具选择中系统性失效，需编译期/部署期静态验证工具链 | 较大概率 |

### 7.2 未来 6-18 月可验证预测

| 预测假设 (可证伪) | 依据链 | 验证指标与时间窗口 | 置信度 | 标记 |
|-------------------|--------|-------------------|--------|------|
| **P1: 至 2027-06，至少 3 家主流大模型厂商（OpenAI/Anthropic/Google/xAI/Meta）在系统卡片中披露“训练时原生注入免疫”技术细节** | SecAlign [5] 等训练时对齐工作 + 闭源模型竞争压力 + EU AI Act 第 53 条透明度要求 | 检查 2026-2027 发布的系统卡片/技术报告是否含“prompt injection immunity / training-time alignment”章节 | 推测 | [P] |
| **P2: 至 2027-03，NIST 或 ISO/IEC 发布首个“LLM 护栏测试规范”草案（含 ASR、FPR、延迟、Token 开销标准化测量方法）** | NIST AI RMF 生成式 AI 画像 + EU AI Act 协调标准需求 + 行业呼吁 | 关注 NIST/ISO 官网工作组草案发布公告 | 较大概率 | [P] |
| **P3: 至 2026-12，Guardrails AI / NeMo Guardrails / LangChain Guardrails 三大框架均发布“企业版/云托管版”，含 RBAC、审计日志、SLA、私有化部署** | 开源商业化通规 + 企业采购合规需求 + 竞品已有先例 | 监控官网定价页、GitHub Release、博客公告 | 确定 | [P] |
| **P4: 至 2027-06，出现首个“跨本体 Agent 执行护栏基准”（覆盖编码/浏览/OS/机器人≥3 类本体），并被 ≥2 篇顶会论文采用** | AgentGuard [1] 单本体局限 + 社区标准化呼声 + 基准驱动研究范式 | 追踪 CoRL/ICRA/RSS/ICLR/NeurIPS 2026-2027 接收论文基准引用情况 | 推测 | [P] |
| **P5: 至 2026-12，至少 1 起生产级 Agent 沙箱逃逸/供应链投毒联合攻击事件被公开披露** | WebInject [4] 攻击面扩大 + 编码代理广泛部署 + 历史容器逃逸前例 | 监控安全厂商博客、CVE 数据库、重大事故披露 | 推测 | [P] |

### 7.3 不确定性与风险提示

- **不确定**：闭源模型内置护栏的实际有效性、泛化边界、绕过成本，缺乏独立第三方评测 > 待核实。
- **风险**：护栏即服务成为新的单点故障与攻击面（护栏模型本身被注入/投毒）> 待核实。
- **不确定**：EU AI Act 执法力度、跨司法管辖区合规冲突、开源模型豁免条款细节 > 待核实。
- **风险**：红队基准“过拟合”于已知攻击模式，对零日语义攻击、多轮社会工程组合攻击覆盖不足 > 待核实。

---

## 参考来源
[1] AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories — http://arxiv.org/abs/2609.16287v1
[2] A Multi-Agent LLM Defense Pipeline Against Prompt Injection Attacks — http://arxiv.org/abs/2509.14285v4
[3] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[4] WebInject: Prompt Injection Attack to Web Agents — http://arxiv.org/abs/2505.11717v4
[5] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[6] StruQ: Defending Against Prompt Injection with Structured Queries — http://arxiv.org/abs/2402.06363v2
[7] Automatic and Universal Prompt Injection Attacks against Large Language Models — http://arxiv.org/abs/2403.04957v1
[8] AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation of Tool Orchestration — http://arxiv.org/abs/2502.09809v1
[9] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[10] From Multi-Agent Systems and the Semantic Web to Agentic AI: A Unified Narrative of the Web of Agents — https://arxiv.org/abs/2507.10644
[11] When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents — http://arxiv.org/abs/2606.20023v2

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=27 · duration=284s · 2026-11-29T03:27:08+00:00*
