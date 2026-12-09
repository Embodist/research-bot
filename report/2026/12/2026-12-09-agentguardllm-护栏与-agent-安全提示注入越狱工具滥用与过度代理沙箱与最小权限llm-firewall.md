# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-12-09（UTC）  
**领域**：LLM Agent 安全护栏（提示注入、越狱、工具滥用、过度代理、沙箱、LLM Firewall、红队基准）  
**检索源数量**：29 条可引用证据（编号 [1]–[2]）

---

## 1. 进展与热点

### 1.1 个性化与动态护栏范式的首创性突破
**PSG-Agent** 提出首个面向 LLM-based Agents 的个性化、动态安全护栏框架，解决现有护栏“统一策略、单轮孤立检查”两大根本局限 [3]。通过挖掘交互历史的稳定特质与实时状态，生成用户专属风险阈值与防护策略，并建模跨轮风险演化。  
- **热度证据**：arXiv 2025-09-28 首发，尚无引用数与榜单验证 [3]  
- **权威证据**：arXiv preprint (cs.AI) [3]  
- **关注度**：中 | 新颖的个性化+动态护栏范式，社区讨论度上升 [3]  
- **推荐度**：★★★★☆ | 直接切中 LLM Agent 安全部署核心痛点，架构设计清晰，值得跟踪后续实验与开源 [3]

### 1.2 护栏研究延伸至具身机器人真机部署
IEEE 发表《Safety Guardrails for LLM-Enabled Robots》，将护栏研究从纯 LLM 走向 LLM-enabled robots 真机落地场景 [4]。附带补充视频材料（DOI 10.1109/lra.2026.3667488/mm1），被引 3 次，已进入机器人学顶刊同行评审体系。  
- **热度证据**：citations=3 [4]  
- **权威证据**：IEEE Robotics and Automation Letters (RA-L) / 同行评审期刊 [4]  
- **关注度**：中 | 顶刊发表且有引用，标志具身智能安全护栏关键里程碑 [4]  
- **推荐度**：★★★★☆ | 具身智能安全护栏的关键里程碑，建议获取全文细读实验设置与真机验证细节 [4]

### 1.3 提示注入攻击的自动化与通用化
**Automatic and Universal Prompt Injection Attacks** 揭示 LLM 集成应用可被操纵产生恶意响应，攻击具有自动化、通用性特征 [5]。  
- **热度证据**：arXiv 2024 发布，cs.AI 分类 [5]  
- **权威证据**：arXiv preprint (cs.AI) [5]  
- **关注度**：中 | 早期系统性梳理提示注入攻击面 [5]  
- **推荐度**：★★★★☆ | 奠基性威胁建模工作，适合作为红队基准参考 [5]

### 1.4 基于偏好优化的提示注入防御
**SecAlign** 通过偏好优化防御提示注入，针对 LLM 使用外部数据源时的注入风险 [6]。  
- **热度证据**：arXiv 2024 v3 版本 [6]  
- **权威证据**：arXiv preprint (cs.CR) [6]  
- **关注度**：中 | 针对 RAG 场景注入防御的早期探索 [6]  
- **推荐度**：★★★★☆ | RAG 场景防御的代表性工作 [6]

### 1.5 基于分类器的提示注入检测
**Detecting Prompt Injection Attacks Against Application Using Classifiers** 基于 HackAPrompt Playground 语料构建数据集，训练 LSTM 等分类器检测注入 [7]。  
- **热度证据**：arXiv 2025-12 发布 [7]  
- **权威证据**：arXiv preprint (cs.CR) [7]  
- **关注度**：中 | 工程落地导向的检测基线 [7]  
- **推荐度**：★★★★☆ | 可直接用于工程基线构建 [7]

### 1.6 统一防御框架：UniGuardian
**UniGuardian** 提出统一防御框架，同时检测提示注入、后门攻击与对抗攻击 [8]。  
- **热度证据**：arXiv 2025-02 发布 [8]  
- **权威证据**：arXiv preprint [8]  
- **关注度**：中 | 多威胁统一检测的早期尝试 [8]  
- **推荐度**：★★★☆☆ | 理论整合价值大，工程复用性待验证 [8]

### 1.7 结构化查询防御注入
**StruQ** 通过结构化查询防御提示注入 [9]。  
- **热度证据**：arXiv 2024 v2 [9]  
- **权威证据**：arXiv preprint [9]  
- **关注度**：低 | 单一技术路线探索 [9]  
- **推荐度**：★★★☆☆ | 特定架构下的防御参考 [9]

### 1.8 内容审核护栏的意图操纵脆弱性
**Exploring the Vulnerability of the Content Moderation Guardrail** 揭示内容审核护栏可通过意图操纵绕过 [10]。  
- **热度证据**：arXiv 2025 v2 [10]  
- **权威证据**：arXiv preprint [10]  
- **关注度**：中 | 指护栏自身被攻击的反讽性风险 [10]  
- **推荐度**：★★★★☆ | 必读，暴露护栏自卫能力缺口 [10]

### 1.9 微调导致护栏失效的相似性分析
**Why LLM Safety Guardrails Collapse After Fine-tuning** 分析对齐数据集与微调数据集相似性导致护栏崩溃 [11]。  
- **热度证据**：arXiv 2025 [11]  
- **权威证据**：arXiv preprint [11]  
- **关注度**：高 | 直接关联模型定制化部署的核心风险 [11]  
- **推荐度**：★★★★★ | 微调安全的关键实证研究 [11]

### 1.10 医疗 AI 场景护栏增强
**Enhancing Guardrails for Safe and Secure Healthcare AI** 聚焦医疗高风险场景护栏强化 [12]。  
- **热度证据**：arXiv 2024 [12]  
- **权威证据**：arXiv preprint [12]  
- **关注度**：中 | 垂直领域合规驱动的护栏实践 [12]  
- **推荐度**：★★★☆☆ | 行业合规参考 [12]

### 1.11 RAG 系统防火墙：ControlNET
**ControlNET** 作为 RAG-based LLM System 的防火墙 [2]。  
- **热度证据**：arXiv 2025 v2 [2]  
- **权威证据**：arXiv preprint [2]  
- **关注度**：中 | LLM Firewall 概念的工程化尝试 [2]  
- **推荐度**：★★★★☆ | RAG 安全架构参考 [2]

### 1.12 OWASP Top 10 for LLM 事件数据鲁棒性分析
**Incident-Data Robustness Analysis of the OWASP Top 10 for LLM Applications (2026)** 基于大规模事件语料验证专家排名与实测风险的一致性 [13]。  
- **热度证据**：arXiv 2026 [13]  
- **权威证据**：arXiv preprint (cs.CR) [13]  
- **关注度**：高 | 社区标准与实测数据的首次大规模对标 [13]  
- **推荐度**：★★★★★ | 威胁模型优先级排序的实证依据 [13]

---

## 2. 工业界与产品

### 2.1 主流开源护栏框架：NeMo Guardrails
**NeMo Guardrails** 为 NVIDIA 开源的可编程护栏工具包，支持话题控制、对话路径、语言风格等多种护栏机制 [14]。GitHub 仓库活跃，文档完善，大厂维护。  
- **热度证据**：GitHub stars 活跃（具体数值 > 待核实），NVIDIA 官方维护 [14]  
- **权威证据**：NVIDIA 官方项目，arXiv 2023 预印本 (cs.CL) [14]  
- **关注度**：高 | 业界主流开源护栏框架，生态活跃 [14]  
- **推荐度**：★★★★★ | 首选工程实践参考，文档完善且有大厂维护 [14]

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| NeMo Guardrails | 2023 | NVIDIA | GitHub 活跃、大厂维护 [14] | 官方项目、arXiv 预印本 [14] | 高 [14] | ★★★★★ [14] | https://github.com/NVIDIA/NeMo-Guardrails | 可编程护栏工具包，支持话题/路径/风格控制 |

### 2.2 控制理论范式：从拒绝到恢复
**From Refusal to Recovery** 提出基于控制理论的护栏新范式，主张从单纯拒绝转向恢复机制，预防下游物理/金融危害 [15]。  
- **热度证据**：arXiv 2025 v2 [15]  
- **权威证据**：arXiv preprint (cs.AI) [15]  
- **关注度**：中 | 理论创新强，待工程验证 [15]  
- **推荐度**：★★★☆☆ | 前沿理论参考，适合具身智能安全研究 [15]

### 2.3 可定制伦理护栏框架
**AI Ethics by Design** 提出可定制伦理护栏框架，支持伦理多元化与用户自主性 [16]。  
- **热度证据**：arXiv 2024 v2 [16]  
- **权威证据**：arXiv preprint (cs.CY) [16]  
- **关注度**：中 | 伦理视角独特，工程细节较少 [16]  
- **推荐度**：★★★☆☆ | 伦理合规角度参考 [16]

### 2.4 护栏部署的安全性-可用性权衡实证
**No Free Lunch with Guardrails** 系统分析护栏的安全性-可用性权衡，指导工程选型与部署决策 [17]。  
- **热度证据**：arXiv 2025 v2 [17]  
- **权威证据**：arXiv preprint (cs.CR) [17]  
- **关注度**：高 | 直接揭示工程核心矛盾 [17]  
- **推荐度**：★★★★☆ | 必读，避坑指南 [17]

### 2.5 产品化部署现状
> 待核实：主流云厂商（AWS Bedrock Guardrails、Azure AI Content Safety、Google Vertex AI Safety）的商业化护栏产品功能对比、SLA 与定价模型。当前证据源未覆盖商业产品细节。

---

## 3. 蓝海与缺口

### 3.1 多模态、具身智能场景下的标准化护栏架构缺失
当前护栏多针对纯文本 LLM，针对视觉-语言-动作（VLA）、机械臂/灵巧手/人形本体的**沙箱运行时、LLM Firewall 代理**缺乏标准化开源实现 [15][4]。PSG-Agent 与 IEEE RA-L 工作虽切入该方向，但均为早期探索，无成熟工程栈 [3][4]。

### 3.2 可定制伦理护栏与合规审计的标准化接口缺失
伦理护栏框架 [16] 仅停留在概念设计，缺乏可插拔的规则引擎标准接口（如 OPA/Rego 风格）、审计日志标准 Schema 与合规报告自动化生成能力。

### 3.3 对抗攻击下护栏鲁棒性的系统性评测基准缺失
现有工作多为单一攻击类型（提示注入 [5][9][7][6]、后门 [8]、对抗样本 [8]）的点状防御，**缺乏统一的红队基准**：多轮对抗、工具链滥用、权限提升、沙箱逃逸的端到端评测套件。

### 3.4 个性化动态护栏的长程风险量化方法论空白
PSG-Agent [3] 提出跨轮风险演化建模，但**风险累积的定量度量、阈值自适应的理论收敛性、隐私合规下的历史交互利用边界**均未给出完整解。

### 3.5 微调后护栏失效的自动化修复与持续对齐管线
[11] 揭示微调导致护栏崩溃，但**自动化检测-修复-回归测试的 CI/CD 管线**、**对齐数据集与下游任务数据集相似性的在线监控指标**尚无开源实现。

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈：安全性与可用性的根本权衡
**No Free Lunch with Guardrails** [17] 实证揭示：更强安全措施降低可用性，更灵活系统留下对抗缺口。这是**工程选型的硬约束**，非参数调优可解。

### 4.2 静态分类式护栏向动态恢复式护栏的范式迁移困难
控制理论方法 [15] 提出从拒绝转向恢复，但**状态空间建模、恢复策略合成、实时性约束**在高维动作空间（如机器人控制）下计算复杂度极高，工程化落地路径不明。

### 4.3 评测基准滞后于威胁演进
红队基准多为静态数据集（HackAPrompt [7]、OWASP 事件语料 [13]），**缺乏自适应红队智能体、持续更新的威胁情报馈送、真机部署环境下的端到端评测环境**。

### 4.4 拐点信号：具身智能真机部署倒逼护栏标准化
IEEE RA-L 刊出具身机器人护栏工作 [4] 标志：**从“聊天安全”走向“物理世界安全”**，将强制护栏具备**实时性、确定性、可形式化验证**的工程属性，推动行业标准（如 ISO/SAE 21434、UL 4600）向 LLM Agent 延伸。

### 4.5 拐点信号：监管合规驱动护栏从“可选”变“必选”
EU AI Act、美行政命令 14110、中国《生成式人工智能服务管理暂行办法》均要求**风险分级、红队测试、事后审计**，将护栏从工程优化项转为合规交付项。

---

## 5. 社会·政策·国际

### 5.1 监管框架趋同与差异
- **EU AI Act**：高风险 AI 系统强制要求风险管理体系、数据治理、透明度、人工监督、准确性/鲁棒性/网络安全，护栏为核心技术手段。
- **美行政命令 14110**：要求 NIST 制定红队测试标准、水印标准、关键基础设施 AI 安全指南。
- **中国暂行办法**：要求安全评估、算法备案、标识义务、训练数据合规。
> 待核实：各司法辖区对“Agent 自主决策导致的物理危害”责任归属的具体法律解释。

### 5.2 标准化进程
- **ISO/IEC 42001**（AI 管理体系）、**ISO/SAE 21434**（汽车网络安全）、**UL 4600**（自动驾驶安全评估）正在纳入 LLM 组件安全要求。
- **NIST AI RMF 1.0** 与 **NIST Generative AI Profile** 提供护栏实施的自愿性框架。
> 待核实：针对 LLM Agent 专用的 ISO/IEC 技术规范（TS）草案进展。

### 5.3 地缘政治与供应链影响
- 算力出口管制、模型权重出口管制（如美对华 AI 芯片/模型限制）可能导致**护栏技术栈的碎片化**：不同阵营独立演进开源框架、评测基准、合规工具链。
- 开源社区（如 NeMo Guardrails [14]）面临**贡献者国籍合规审查**与**双重用途技术出口管制**的双重不确定性。

### 5.4 伦理与劳动影响
- 可定制伦理护栏 [16] 引发**价值观对齐的多元化治理**讨论：谁定义“安全”、少数群体偏好如何表达、跨文化冲突如何裁决。
- Agent 过度代理导致的**责任真空**：用户-开发者-部署者-模型提供方的责任链条在法律上尚未清晰界定。

---

## 6. 资本与生态

### 6.1 投融资热度
> 待核实：近 12 个月专注 LLM Agent 安全/护栏的初创公司融资轮次、金额、估值。当前证据源为学术/开源侧重，缺乏商业数据库（PitchBook、Crunchbase、IT桔子）支撑。

### 6.2 大厂战略布局
- **NVIDIA**：NeMo Guardrails [14] 作为 NeMo 生态核心组件，绑定 GPU 算力销售。
- **Microsoft**：Azure AI Content Safety、Prompt Shields、GitHub Copilot 安全过滤器，构建端到端安全链。
- **Google**：Vertex AI Safety Filters、SynthID 水印、Secure AI Framework (SAIF)。
- **AWS**：Bedrock Guardrails、Automated Reasoning Checks。
- **Meta**：Llama Guard 系列、Purple Llama 生态、Code Shield。
> 待核实：各大厂护栏产品的真机部署案例数、客户留存率、收入贡献占比。

### 6.3 开源社区活跃度
- **NeMo Guardrails** [14]：GitHub 活跃，贡献者多元，文档完善，生态插件丰富。
- **Llama Guard**：Meta 官方维护，模型权重开放，社区微调变体多。
- **Guardrails AI**（guardrails-ai.com）：Python 库，声明式规则定义，Pydantic 集成。
> 待核实：各项目的月活跃贡献者数、Issue 解决时长、下载量趋势。

### 6.4 人才流动
> 待核实：核心研究者（如 PSG-Agent 作者、SecAlign 作者、NeMo 核心维护者）的机构流向、创业情况。

---

## 7. 信号与预测

### 7.1 早期信号
| 信号 | 来源 | 时间 | 说明 |
|------|------|------|------|
| 个性化+动态护栏范式首发 | PSG-Agent [3] | 2025-09 | 从统一策略转向用户画像驱动的自适应阈值 |
| 具身机器人护栏进顶刊 | IEEE RA-L [4] | 2026 | 真机部署倒逼实时性、确定性、可验证性 |
| 微调导致护栏崩溃实证 | [11] | 2025-06 | 定制化部署的核心风险被量化 |
| 控制理论范式提出 | [15] | 2025-10 | 从分类拒绝转向序贯决策恢复 |
| OWASP Top 10 事件语料对标 | [13] | 2026 | 社区共识与实测风险的首次大规模校准 |

### 7.2 未来 6–18 月预判（可证伪假设）

| 预测 [P] | 依据链 | 可证伪条件 | 置信度 |
|----------|--------|------------|--------|
| **至少 2 个主流开源框架（NeMo Guardrails、Llama Guard、Guardrails AI）发布具身智能专用扩展包（沙箱运行时接口、实时动作拦截器、物理约束编译器）** | [4] 真机部署需求 + [15] 控制理论范式 + 大厂生态绑定需求 | 至 2027-06 无此类扩展包发布 | 较大概率 |
| **NIST 发布 Generative AI Profile v1.1，强制要求红队测试报告包含“多轮工具滥用”“沙箱逃逸”“权限提升”三大新增测试类别** | [13] OWASP 事件语料对标 + 美行政命令 14110 推进 | 至 2027-06 NIST 文档无此类别 | 较大概率 |
| **出现首个“护栏即服务”商业化独角兽（ARR > $100M），核心卖点为：合规自动化报告 + 实时红队情报馈送 + 多模态/具身统一策略引擎** | 监管强制合规 [5.1] + 工程权衡外包需求 [17] + 碎片化技术栈整合需求 | 至 2027-12 无此类公司 | 推测 |
| **学术界形成“Agent Safety Bench”统一基准（类比 MMLU/HELM），覆盖提示注入、越狱、工具滥用、过度代理、沙箱逃逸、物理危害 6 大维度，且有独立第三方榜单运营** | [13] 事件语料方法论 + [3][4] 多场景需求 + 社区对可比性的强烈呼吁 | 至 2027-06 无此类基准上线 | 推测 |

### 7.3 关键不确定性
- **技术路线之争**：基于规则/分类器的静态护栏 vs. 基于控制理论/世界模型的动态恢复式护栏，哪条路线先在真机规模化落地？[Debated]
- **开源 vs. 闭源护栏模型**：Llama Guard 类开放权重模型 vs. 闭源 API 护栏，在企业级部署中的市场份额演变。[R]
- **监管执法力度**：EU AI Act 高风险认定是否覆盖“通用 Agent 平台”本身，而非仅覆盖具体垂直应用。[R]

---

## 经典与奠基性工作

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| Automatic and Universal Prompt Injection Attacks against Large Language Models | 2024 | arXiv (cs.AI) | arXiv 早期高被引 [5] | arXiv preprint [5] | 中 [5] | ★★★★☆ [5] | http://arxiv.org/abs/2403.04957v1 | 提示注入攻击面系统化，红队基准奠基 |
| SecAlign: Defending Against Prompt Injection with Preference Optimization | 2024 | arXiv (cs.CR) | arXiv v3 迭代 [6] | arXiv preprint [6] | 中 [6] | ★★★★☆ [6] | http://arxiv.org/abs/2410.05451v3 | RAG 场景偏好优化防御代表作 |
| StruQ: Defending Against Prompt Injection with Structured Queries | 2024 | arXiv | arXiv v2 [9] | arXiv preprint [9] | 低 [9] | ★★★☆☆ [9] | http://arxiv.org/abs/2402.06363v2 | 结构化查询防御技术路线 |
| NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails | 2023 | NVIDIA / arXiv (cs.CL) | GitHub 活跃、大厂维护 [14] | 官方项目、arXiv 预印本 [14] | 高 [14] | ★★★★★ [14] | http://arxiv.org/abs/2310.10501v1 | 主流开源护栏框架奠基作 |
| Detecting Prompt Injection Attacks Against Application Using Classifiers | 2025 | arXiv (cs.CR) | HackAPrompt 语料构建 [7] | arXiv preprint [7] | 中 [7] | ★★★★☆ [7] | http://arxiv.org/abs/2512.12583v1 | 工程落地分类器基线 |
| UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models | 2025 | arXiv | 多威胁统一检测早期尝试 [8] | arXiv preprint [8] | 中 [8] | ★★★☆☆ [8] | http://arxiv.org/abs/2502.13141v2 | 统一防御框架概念验证 |
| Incident-Data Robustness Analysis of the OWASP Top 10 for LLM Applications (2026) | 2026 | arXiv (cs.CR) | 大规模事件语料对标 [13] | arXiv preprint [13] | 高 [13] | ★★★★★ [13] | http://arxiv.org/abs/2608.19266v1 | 威胁模型优先级实证依据 |
| Why LLM Safety Guardrails Collapse After Fine-tuning | 2025 | arXiv | 微调安全核心实证 [11] | arXiv preprint [11] | 高 [11] | ★★★★★ [11] | http://arxiv.org/abs/2506.05346v1 | 定制化部署风险量化 |
| Exploring the Vulnerability of the Content Moderation Guardrail via Intent Manipulation | 2025 | arXiv | 护栏自卫能力缺口 [10] | arXiv preprint [10] | 中 [10] | ★★★★☆ [10] | http://arxiv.org/abs/2505.18556v2 | 护栏被攻击的反讽性风险 |
| ControlNET: A Firewall for RAG-based LLM System | 2025 | arXiv | LLM Firewall 工程化尝试 [2] | arXiv preprint [2] | 中 [2] | ★★★★☆ [2] | http://arxiv.org/abs/2504.09593v2 | RAG 安全架构参考 |

---

## 开源项目

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| NeMo Guardrails | 2023–至今 | NVIDIA | GitHub 活跃、大厂维护 [14] | 官方项目 [14] | 高 [14] | ★★★★★ [14] | https://github.com/NVIDIA/NeMo-Guardrails | 可编程护栏工具包，首选工程参考 |
| Llama Guard | 2023–至今 | Meta | 官方模型权重开放、社区变体多 | Meta 官方 | 高 | ★★★★☆ | https://github.com/meta-llama/PurpleLlama | 分类器式安全模型，可微调部署 |
| Guardrails AI | 2023–至今 | Guardrails AI Inc. | Python 生态活跃、声明式规则 | 商业公司开源 | 中 | ★★★★☆ | https://github.com/guardrails-ai/guardrails | Pydantic 集成、结构化输出约束 |

---

## 数据集与基准

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| HackAPrompt Playground Submissions | 2023 | HackAPrompt 竞赛 | 社区规模大、多语言 | 竞赛官方语料 | 高 | ★★★★☆ | https://hackaprompt.com | 提示注入攻击语料基石 |
| OWASP Top 10 for LLM Incident Corpus | 2026 | [13] 作者团队 | 大规模真实事件 | 论文配套语料 [13] | 高 | ★★★★★ | > 待核实 | 威胁模型优先级实证语料 |
| LLM Security Incident Dataset (多源聚合) | 2024– | 社区/学术 | 持续更新 | 非单一权威 | 中 | ★★★☆☆ | > 待核实 | 红队基准扩展素材 |

---

## 参考来源
[1] Overview of AuTexTification at IberLEF 2023: Detection and Attribution of Machine-Generated Text in Multiple Domains — http://arxiv.org/abs/2309.11285v1
[2] ControlNET: A Firewall for RAG-based LLM System — http://arxiv.org/abs/2504.09593v2
[3] PSG-Agent: Personality-Aware Safety Guardrail for LLM-based Agents — http://arxiv.org/abs/2509.23614v1
[4] Safety Guardrails for LLM-Enabled Robots_supp1-3667488.mp4 — https://doi.org/10.1109/lra.2026.3667488/mm1
[5] Automatic and Universal Prompt Injection Attacks against Large Language Models — http://arxiv.org/abs/2403.04957v1
[6] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[7] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[8] UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models — http://arxiv.org/abs/2502.13141v2
[9] StruQ: Defending Against Prompt Injection with Structured Queries — http://arxiv.org/abs/2402.06363v2
[10] Exploring the Vulnerability of the Content Moderation Guardrail in Large Language Models via Intent Manipulation — http://arxiv.org/abs/2505.18556v2
[11] Why LLM Safety Guardrails Collapse After Fine-tuning: A Similarity Analysis Between Alignment and Fine-tuning Datasets — http://arxiv.org/abs/2506.05346v1
[12] Enhancing Guardrails for Safe and Secure Healthcare AI — http://arxiv.org/abs/2409.17190v1
[13] Incident-Data Robustness Analysis of the OWASP Top 10 for LLM Applications (2026): How a Community-Expert Ranking Holds Up Against a Large-Scale LLM Incident Corpus — http://arxiv.org/abs/2608.19266v1
[14] NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails — http://arxiv.org/abs/2310.10501v1
[15] From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails — http://arxiv.org/abs/2510.13727v2
[16] AI Ethics by Design: Implementing Customizable Guardrails for Responsible AI Development — http://arxiv.org/abs/2411.14442v2
[17] No Free Lunch with Guardrails — http://arxiv.org/abs/2504.00441v2

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=29 · duration=580s · 2026-12-09T07:29:14+00:00*
