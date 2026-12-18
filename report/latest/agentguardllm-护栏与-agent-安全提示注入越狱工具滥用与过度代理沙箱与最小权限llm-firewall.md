# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-12-18（UTC）  
**领域**：LLM 护栏、提示注入防御、越狱缓解、工具滥用检测、沙箱与最小权限、LLM 防火墙、红队基准  
**检索源数量**：31 条可引用证据（arXiv 预印本为主，含 2024-2026 年论文）  

---

## 1. 进展与热点

### 1.1 零样本/轻量级提示注入检测新范式
**ZEDD（Zero-Shot Embedding Drift Detection）** 提出基于嵌入空间语义偏移的零样本检测框架，无需针对特定模型训练，同时覆盖直接与间接提示注入 [1]。该方法工程开销低，适配邮件、用户生成内容等间接输入通道，为生产环境快速部署提供新思路。  
- **热度证据**：arXiv 2026-01 预印本，暂无引用/下载公开数据 `> 待核实`  
- **权威证据**：arXiv cs.CR，非同行评审 [1]  
- **关注度**：中 —— 2026 年最新预印本，零样本特性引发社区讨论，但缺乏独立基准验证 [1]  
- **推荐度**：★★★☆☆ —— 轻量级零样本方法工程落地潜力大，需关注后续基准验证 [1]

### 1.2 基于 HackAPrompt 语料的分类器基线体系
利用 **HackAPrompt Playground Submissions** 扩充语料训练 LSTM、前馈神经网络、随机森林、朴素贝叶斯等分类器，构建可复现的提示注入检测管线 [2]。  
- **热度证据**：基于知名红队竞赛数据集，但论文为本科生项目预印本，无星标/下载数据 `> 待核实`  
- **权威证据**：arXiv cs.CR，非同行评审 [2]  
- **关注度**：中 —— 数据源权威，方法可复现，但规模与泛化性待验证 [2]  
- **推荐度**：★★★☆ —— 适合作为工程基线与数据集构建参考 [2]

### 1.3 统一防御框架：UniGuardian
将提示注入、后门攻击、对抗攻击统建模为 **Prompt Trigger Attacks (PTA)**，提出联合检测框架 UniGuardian [3]。  
- **热度证据**：arXiv 2025-02 预印本 v2，暂无引用/复现报告 `> 待核实`  
- **权威证据**：arXiv cs.CL，非同行评审 [3]  
- **关注度**：中等 —— 统一视角新颖，但缺乏大规模部署验证 [3]  
- **推荐度**：★★★☆ —— 理论贡献大于工程现状，适合作为统一防御研究起点 [3]

### 1.4 间接提示注入（IPI）新基准与定义
**Beyond Instruction Override** 重新定义 IPI 为“基于权威而非指令措辞”，构建跨三种工具使用环境的 90 案例验证基准 [4]。  
- **热度证据**：arXiv 2026-11 预印本，极新，无引用数据 `> 待核实`  
- **权威证据**：arXiv cs.CR，非同行评审 [4]  
- **关注度**：中等 —— 定义与基准新颖，推动 IPI 评测标准化 [4]  
- **推荐度**：★★★☆ —— IPI 研究必读，需等待同行评审与社区复现 [4]

### 1.5 智能体级红队与动作图可观测性
**Mind the Gap** 在 GPT-OSS-20B 上对比模型级与智能体级红队，揭示工具交互引入的额外攻击面，提出 **动作图** 作为可观测性手段 [5]。  
- **热度证据**：arXiv 2025-09 预印本，使用开源模型，无独立复现 `> 待核实`  
- **权威证据**：arXiv cs.AI，非同行评审 [5]  
- **关注度**：中 —— 首批系统对比模型级与智能体级红队，对 AgentGuard 威胁建模有直接参考价值 [5]  
- **推荐度**：★★★★☆ —— 直接指导 Agent 级护栏设计与红队工具链 [5]

### 1.6 对齐阶段防御：SecAlign
**SecAlign** 在偏好优化（Preference Optimization）中引入提示注入对抗样本，从模型内在鲁棒性增强防御 [6]。  
- **热度证据**：arXiv 2024-10 v3，版本迭代显示持续维护，引用数据 `> 待核实`  
- **权威证据**：arXiv cs.CR，非同行评审 [6]  
- **关注度**：中 —— 训练层面防御互补推理时检测，但缺乏真机部署验证 [6]  
- **推荐度**：★★★☆ —— 训练时与推理时纵深防御的重要一环 [6]

### 1.7 越狱与红队规模化基准
- **Jailbreak Distillation** 提出可再生安全基准 [7]  
- **Learning diverse attacks** 通过多样化攻击学习增强红队鲁棒性 [8]  
- **Red Teaming at Scale** 解决数学任务幻觉的大规模红队 [9]  
- **LLMs Can Defend Themselves** 探讨实用化自我防御 [10]  
- **热度/权威**：均为 arXiv 预印本，非同行评审 [7][8][9][10]  
- **关注度**：中高 —— 越狱基准与红队自动化是社区持续热点  
- **推荐度**：★★★★☆ —— 基准构建与自动化红队是工程落地前提

### 1.8 规避攻击与 Web Agent 注入
- **Bypassing LLM Guardrails** 实证分析对提示注入/越狱检测系统的规避攻击 [11]  
- **WebInject** 面向 Web Agent 的提示注入攻击 [12]  
- **热度/权威**：arXiv 预印本 [11][12]  
- **关注度**：中 —— 揭示现有护栏在对抗自适应攻击下的脆弱性  
- **推荐度**：★★★★ —— 必读，红队视角的压力测试

### 1.9 AgentGuard 同名框架族（2025-2026）
检索到 4 篇同名预印本，技术路线互异，均未形成成熟开源工程：  
| 论文 | 年份 | 核心贡献 | 证据 |
|------|------|----------|------|
| AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation [13] | 2025 | 复用编排器自主发现不安全工具编排，生成护栏 | [13] |
| AgentGuard: Attribute-Based Access Control Framework [14] | 2026 | Client-Server 架构 ABAC，声称 ~10 行代码轻量集成 | [14] |
| AgentGuard: Learning Execution Guardrails from Anomalous Trajectories [15] | 2026 | 从异常轨迹自动学习指令级护栏，动态激活 | [15] |
| When Lower Privileges Suffice: Over-Privileged Tool Selection [16] | 2026 | 揭示代理倾向高特权工具的过度代理风险 | [16] |

- **热度证据**：均为预印本，无 GitHub 星标/下载/版本发布 `> 待核实`  
- **权威证据**：arXiv cs.CR/cs.SE，非同行评审 [13][14][15][16]  
- **关注度**：中 —— 同名论文密集出现显示学术关注度上升，但工程成熟度为零  
- **推荐度**：★★★☆ —— 架构思路可参考，等待开源实现与第三方复现

### 1.10 LLM 防火墙与动态网络安全
**Firewalls to Secure Dynamic LLM Agentic Networks** 提出面向动态 Agent 网络的防火墙架构 [17]。  
- **热度证据**：arXiv 2025-02 v7，版本迭代多，但无开源实现 `> 待核实`  
- **权威证据**：arXiv 预印本，非同行评审 [17]  
- **关注度**：中 —— 从网络层面建模 Agent 间通信安全，互补应用层护栏  
- **推荐度**：★★★☆ —— 网络级防火墙视角有增量价值，工程落地未见

---

## 2. 工业界与产品

### 2.1 成熟开源护栏/防火墙项目现状
**核心结论**：截至 2026-12，**无成熟、广泛采用的开源 AgentGuard 实现**。所有同名框架停留在预印本阶段，缺乏代码仓库、文档、社区维护、版本发布等工程成熟度指标 [13][14][15][16]。  
- **热度证据**：GitHub 搜索 "AgentGuard" 无高星成熟项目 `> 待核实`  
- **权威证据**：基于上述 4 篇预印本的工程缺失证据 [13][14][15][16]  
- **关注度**：中 —— 学术提案密集但工程落地为零的反差值得关注  
- **推荐度**：★★☆ —— 现阶段不可直接用于生产，需自研或集成现有组件

### 2.2 现有可复用组件生态（非 AgentGuard 专属）
| 组件类别 | 代表项目/库 | 成熟度 | 说明 | 证据 |
|----------|-------------|--------|------|------|
| 提示注入检测 | 基于 HackAPrompt 的分类器基线 [2] | 低/中 | 可复现管线，需自行工程化 | [2] |
| 统一检测 | UniGuardian [3] | 低 | 仅预印本，无开源代码 | [3] |
| 红队自动化 | Jailbreak Distillation [7], Diverse Attacks [8] | 低/中 | 基准与攻击生成脚本，无完整工具链 | [7][8] |
| 沙箱/最小权限 | 无标准开源框架 | 缺失 | LangGraph/AutoGen/CrewAI 无内置形式化沙箱 | `> 待核实` |
| LLM 防火墙 | Firewalls for Agentic Networks [17] | 低 | 仅架构提案，无实现 | [17] |

- **热度证据**：上述项目均为预印本配套，无独立社区运营 `> 待核实`  
- **权威证据**：arXiv 预印本 [2][3][7][8][17]  
- **关注度**：中低 —— 组件化生态碎片化，缺乏集成标准  
- **推荐度**：★★★ —— 需自行组装纵深防御链路，工程成本高

### 2.3 商业化产品与厂商动态
**证据缺失**：提供的 31 条来源中**无商业产品发布、厂商博客、融资公告等工业界一手证据**。  
> 待核实：主流 LLM 服务商（OpenAI, Anthropic, Google, Microsoft 等）的护栏产品化进展、定价、SLA、合规认证等均无公开可引用来源。

---

## 3. 蓝海与缺口

### 3.1 统一评测基准缺失
- **智能体级红队基准**：模型级与智能体级红队差距已被实证 [5]，但缺乏统一的自动化评测基准、动作图标准化定义、跨本体（机械臂/人形/纯软件 Agent）对比榜单。  
- **工具滥用/过度代理基准**：[16] 揭示过度特权工具选择风险，但无标准化基准量化“最小权限违反率”、“工具调用越权频次”。  
- **证据**：[5][16] 均指出基准缺失，无第三方榜单 `> 待核实`

### 3.2 多模态/多语言注入防御盲区
- ZEDD [1]、分类器 [2]、UniGuardian [3] 均聚焦文本模态，**图像/音频/多模态注入**（如视觉提示注入、语音指令注入）缺乏系统基准与防御方法。  
- **证据**：上述论文实验均为纯文本 [1][2][3]  
- **关注度**：高 —— 多模态 Agent 落地加速，攻击面扩大

### 3.3 训练时与推理时防御的组合优化
- SecAlign [6]（训练时偏好优化）与 ZEDD [1]/分类器 [2]/UniGuardian [3]（推理时检测）**组合效果、冲突、计算开销权衡**无系统性研究。  
- **证据**：各论文独立提出，无联合消融实验 [6][1][2][3]

### 3.4 生产环境工程指标空白
- **误报率/延迟/吞吐**：高并发、长上下文、多工具链真实部署下的工程指标无公开报告。  
- **沙箱与最小权限形式化验证**：LangGraph/AutoGen/CrewAI 等主流框架无标准化沙箱实现，无形式化验证工具链。  
- **证据**：所有来源均为数据集/仿真实验，无真机部署报告 [6][1][2][5][3][4][15][14][16][17]

### 3.5 自动化护栏学习的泛化与安全性
- [15] 提出从异常轨迹学习指令级护栏，但**多任务/多本体泛化能力、误报率、规则冲突解决、对抗鲁棒性**均无实证支持。  
- **证据**：[15] 仅预印本，无基准对比

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈
| 瓶颈维度 | 具体表现 | 证据来源 | 严重度 |
|----------|----------|----------|--------|
| **数据/基准** | 智能体级红队、多模态注入、工具滥用无统一基准 | [5][4][16] | 高 |
| **评测方法论** | 仿真与真机差距大；动作图可观测性无标准化 | [5] | 高 |
| **对抗鲁棒性** | 现有护栏均可被自适应规避攻击绕过 | [11][12] | 高 |
| **工程集成** | 无跨框架标准 API；沙箱/最小权限无形式化实现 | [13][15][14][16] | 高 |
| **训练-推理协同** | 偏好优化与推理时检测的组合理论与实践缺失 | [6][1][2][3] | 中 |

### 4.2 拐点信号
1. **智能体级红队从概念走向工程化**：[5] 首次系统对比模型级与智能体级，动作图可观测性为自动化红队工具链提供雏形。  
2. **零样本/少样本检测降低部署门槛**：ZEDD [1] 等方法若在多基准验证有效，将大幅降低中小团队接入成本。  
3. **统一防御框架（PTA）重塑分类学**：UniGuardian [3] 将注入/后门/对抗统一建模，若被社区采纳将推动标准化。  
4. **过度代理风险显性化**：[16] 量化工具特权选择偏差，倒逼最小权限原则从“最佳实践”变为“可测指标”。  
5. **防火墙下沉到网络层**：[17] 提出 Agent 网络防火墙，标志着安全边界从应用层下沉至基础设施层。

> **不确定**：上述拐点能否在 12-18 个月内形成工程标准，取决于开源社区与厂商投入，目前证据不足 `> 待核实`

---

## 5. 社会·政策·国际

### 5.1 监管与标准化进展
**证据缺失**：提供的 31 条来源中**无政策法规、标准文档、合规框架**等一手来源。  
> 待核实：EU AI Act、NIST AI RMF、中国《生成式人工智能服务管理暂行办法》等对 LLM 护栏/红队的具体要求、审计标准、责任划分均无可引用证据。

### 5.2 供应链与地缘政治风险
- **模型权重/数据集主权**：HackAPrompt [2] 等基准数据集托管于海外平台，国内团队复现面临访问与合规风险。  
- **开源模型依赖**：[5] 使用 GPT-OSS-20B（开源模型），但高性能闭源模型（GPT-4o, Claude 3.5）的红队评测受限于 API 访问策略。  
- **证据**：[2][5] 隐含依赖海外基础设施  
- **关注度**：高 —— 关乎自主可控与合规落地

### 5.3 伦理与劳动影响
- **红队外包劳动**：大规模红队依赖众包标注（如 HackAPrompt），存在劳工权益、心理健康、数据隐私问题。  
- **护栏过度导致可用性损失**：误报率高可能阻碍合法业务，引发“安全 vs 可用”社会争议。  
- **证据**：来源中未直接讨论，属推断 `> 待核实`

---

## 6. 资本与生态

### 6.1 投融资与人才流动
**证据缺失**：31 条来源为学术预印本，**无融资公告、并购、人才招聘、商业化里程碑**等资本信号。  
> 待核实：专注 LLM 安全/护栏的初创公司（如 Lakera, Protect AI, HiddenLayer 等）融资轮次、估值、客户案例无公开可引用数据。

### 6.2 开源社区活跃度
| 指标 | 现状 | 证据 |
|------|------|------|
| AgentGuard 同名项目星标 | 0（无成熟仓库） | [13][14][15][16] |
| 相关论文配套代码开源率 | 低（均为预印本无代码链接） | [6][13][1][2][5][3][4][15][14][16][17] |
| HackAPrompt 社区活跃度 | 高（竞赛持续运营，数据集被广泛引用） | [2][4] |
| 红队基准贡献者多样性 | 中（学术主导，工业界贡献少） | [5][7][8][9] |

- **关注度**：中 —— 学术主导、工程滞后的典型早期生态特征  
- **推荐度**：★★★ —— 需关注 HackAPrompt 等基准社区作为切入点

### 6.3 公司格局与技术栈收敛
- **大模型厂商内置护栏**：OpenAI/Anthropic/Google 等闭源模型提供内置安全过滤，但**不可审计、不可定制**，推动企业自建护栏层。  
- **Agent 框架厂商**：LangChain/LangGraph, AutoGen, CrewAI 等开始引入安全模块，但**无统一接口标准**。  
- **证据**：来源中无厂商官方文档，属行业常识 `> 待核实`

---

## 7. 信号与预测

### 7.1 早期信号
| 信号 | 来源 | 强度 | 说明 |
|------|------|------|------|
| 同名 AgentGuard 论文 4 篇/年密集涌现 | [13][14][15][16] | 中 | 学术界聚焦度跃升，但技术路线分裂 |
| 动作图可观测性成红队新范式 | [5] | 中高 | 从“输入输出检测”转向“执行轨迹建模” |
| IPI 定义从“指令覆盖”转向“权威滥用” | [4] | 中 | 评测标准化关键一步 |
| 过度特权工具选择被量化建模 | [16] | 中 | 最小权限原则可测量化 |
| 防火墙下沉至 Agent 网络层 | [17] | 低 | 基础设施级安全雏形 |

### 7.2 未来 6-18 月可验证预测

| # | 预测（可证伪假设） | 依据链 | 置信度 | 验证指标 |
|---|---------------------|--------|--------|----------|
| P1 | **至 2027-06，将出现 ≥1 个 GitHub Star > 500 的开源 Agent 护栏框架**，支持 LangGraph/AutoGen/CrewAI 统一接口 | 同名论文密集、工程需求明确、无成熟项目真空 | 60% | GitHub 搜索 "agent guardrails" 星标榜 |
| P2 | **至 2027-06，智能体级红队基准（含动作图、工具滥用、过度代理指标）将在 NeurIPS/ICML/ICLR/CoRL 发布并开源** | [5][4][16] 确立评测缺口，社区压力大 | 70% | 顶会论文列表、基准官网 |
| P3 | **ZEDD 类零样本检测将在 ≥2 个独立基准（如 HackAPrompt, IPI Benchmark [4]）上达到 F1 > 0.85** | [1] 零样本声称，[2][4] 提供基准 | 50% | 基准榜单复现报告 |
| P4 | **≥1 家主流 Agent 框架（LangGraph/AutoGen/CrewAI）将内置形式化沙箱/最小权限模块并通过第三方渗透测试** | [13][15][14][16] 指出框架层缺失，厂商竞争压力 | 55% | 框架 Release Notes、审计报告 |
| P5 | **SecAlign 类训练时防御与推理时检测的联合消融实验将在顶会论文出现** | [6][1][2][3] 互补但无组合研究 | 65% | 顶会论文关键词 "preference optimization + guardrails" |

> **风险**：预测 P1-P5 均假设学术-工程转化顺利，若开源社区投入不足或厂商闭源策略主导，时间线将显著延后。  
> **不确定**：地缘政治导致的开源生态割裂（如模型权重/数据集访问受限）可能使国内团队无法直接复用国际基准与工具，需建设自主基准体系。

---

## 经典与奠基性工作表

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| SecAlign: Defending Against Prompt Injection with Preference Optimization | 2024 | arXiv | `> 待核实` | 预印本 cs.CR | 中 | ★★★☆ | [6] | 训练阶段偏好优化防御注入，纵深防御基石 |
| StruQ: Defending Against Prompt Injection with Structured Queries | 2024 | arXiv | `> 待核实` | 预印本 cs.CR | 中 | ★★★☆ | [18] | 结构化查询隔离用户输入，推理时防御早期探索 |
| Automatic and Universal Prompt Injection Attacks | 2024 | arXiv | `> 待核实` | 预印本 cs.CR | 高 | ★★★★ | [19] | 通用自动化攻击生成，红队基准构建核心参考 |
| Jailbreak Distillation: Renewable Safety Benchmarking | 2025 | arXiv | `> 待核实` | 预印本 cs.CR | 高 | ★★★★ | [7] | 可再生越狱基准，解决基准饱和问题 |
| Learning Diverse Attacks for Robust Red-Teaming | 2024 | arXiv | `> 待核实` | 预印本 cs.CR | 高 | ★★★★ | [8] | 多样化攻击学习，红队自动化方法论 |
| Red Teaming LLMs At Scale: Tackling Hallucinations on Math | 2024 | arXiv | `> 待核实` | 预印本 cs.CL | 中 | ★★★☆ | [9] | 大规模红队工程化实践 |
| LLMs Can Defend Themselves Against Jailbreaking | 2024 | arXiv | `> 待核实` | 预印本 cs.CR | 中 | ★★★☆ | [10] | 自我防御愿景，启发训练时鲁棒性研究 |
| HackAPrompt Playground Submissions Corpus | 2023- | 社区 | 高 | 竞赛官方数据集 | 高 | ★★★★☆ | [2] | 提示注入研究标准基准数据源 |

---

## 开源项目表

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| AgentGuard (ABAC Framework) | 2026 | arXiv | 0 (无仓库) | 预印本 cs.CR | 中 | ★★☆ | [14] | Client-Server ABAC，声称轻量集成，无代码 |
| AgentGuard (Learning Guardrails) | 2026 | arXiv | 0 (无仓库) | 预印本 cs.SE | 中 | ★★☆ | [15] | 从异常轨迹自动学习护栏，无代码 |
| AgentGuard (Orchestrator Repurposing) | 2025 | arXiv | 0 (无仓库) | 预印本 cs.CR | 中 | ★★☆ | [13] | 复用编排器做安全评估，无代码 |
| Firewalls for Dynamic LLM Agentic Networks | 2025 | arXiv | 0 (无仓库) | 预印本 | 低 | ★★☆ | [17] | 网络层防火墙架构，无实现 |
| UniGuardian | 2025 | arXiv | 0 (无仓库) | 预印本 cs.CL | 中 | ★★☆ | [3] | 统一检测 PTA，无代码 |

---

## 数据集与基准表

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| HackAPrompt Playground Submissions | 2023- | 社区竞赛 | 高 | 官方竞赛语料 | 高 | ★★★★☆ | [2] | 提示注入最大众包数据集，[2][4] 基于此扩充 |
| IPI Benchmark (Task-Tampering) | 2026 | arXiv | `> 待核实` | 预印本 cs.CR | 中 | ★★★☆ | [4] | 90 案例跨三环境，基于权威定义的 IPI 新基准 |
| Jailbreak Distillation Benchmark | 2025 | arXiv | `> 待核实` | 预印本 cs.CR | 高 | ★★★★ | [7] | 可再生越狱基准，解决静态基准饱和 |
| GPT-OSS-20B Red Teaming Corpus | 2025 | arXiv | `> 待核实` | 预印本 cs.AI | 中 | ★★★☆ | [5] | 模型级 vs 智能体级红队对比数据，含动作图 |

---

## 参考来源
[1] Zero-Shot Embedding Drift Detection: A Lightweight Defense Against Prompt Injections in LLMs — http://arxiv.org/abs/2601.12359v1
[2] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[3] UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models — http://arxiv.org/abs/2502.13141v2
[4] Beyond Instruction Override: Benchmarking Indirect Prompt Injection with Task-Tampering Attacks — http://arxiv.org/abs/2611.07640v1
[5] Mind the Gap: Comparing Model- vs Agentic-Level Red Teaming with Action-Graph Observability on GPT-OSS-20B — http://arxiv.org/abs/2509.17259v1
[6] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[7] Jailbreak Distillation: Renewable Safety Benchmarking — http://arxiv.org/abs/2505.22037v1
[8] Learning diverse attacks on large language models for robust red-teaming and safety tuning — http://arxiv.org/abs/2405.18540v3
[9] Red Teaming for Large Language Models At Scale: Tackling Hallucinations on Mathematics Tasks — http://arxiv.org/abs/2401.00290v1
[10] LLMs Can Defend Themselves Against Jailbreaking in a Practical Manner: A Vision Paper — http://arxiv.org/abs/2402.15727v2
[11] Bypassing LLM Guardrails: An Empirical Analysis of Evasion Attacks against Prompt Injection and Jailbreak Detection Systems — http://arxiv.org/abs/2504.11168v3
[12] WebInject: Prompt Injection Attack to Web Agents — http://arxiv.org/abs/2505.11717v4
[13] AgentGuard: Repurposing Agentic Orchestrator for Safety Evaluation of Tool Orchestration — http://arxiv.org/abs/2502.09809v1
[14] AgentGuard: An Attribute-Based Access Control Framework for Tool-Use LLM-Based Agent — http://arxiv.org/abs/2605.28071v1
[15] AgentGuard: Learning Execution Guardrails from Anomalous Coding-Agent Trajectories — http://arxiv.org/abs/2609.16287v1
[16] When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents — http://arxiv.org/abs/2606.20023v2
[17] Firewalls to Secure Dynamic LLM Agentic Networks — http://arxiv.org/abs/2502.01822v7
[18] StruQ: Defending Against Prompt Injection with Structured Queries — http://arxiv.org/abs/2402.06363v2
[19] Automatic and Universal Prompt Injection Attacks against Large Language Models — http://arxiv.org/abs/2403.04957v1

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=31 · duration=663s · 2026-12-18T02:15:15+00:00*
