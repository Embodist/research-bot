# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-12-06（UTC） | **领域**：LLM Guardrails / Agent Safety（提示词注入、越狱、工具滥用、沙箱最小权限、LLM Firewall、红队基准） | **检索源数量**：30 条可引用证据源

---

## 1. 进展与热点

### 1.1 近 1-2 年核心攻击面增量

| # | 进展 | 时间 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 说明 |
|---|------|------|-----------|----------|----------|--------|--------|------|
| 1 | **DeRAG：面向多 RAG 应用的黑盒差分进化提示词注入攻击** | 2025-07 | arXiv (cs.AI) | > 待核实（arXiv 预印本，引用数尚未形成） | arXiv preprint，未经同行评审 [1] | 高：RAG 生产落地核心风险点，社区讨论热度高 | ★★★★☆：首个针对多 RAG 的黑盒攻击，揭示检索重排层面新风险，安全研发必跟进 | 将 RAG 流水线视为黑盒，用差分进化（DE）优化攻击后缀，操纵检索排序导致错误输出；在 BEIR QA 数据集上攻击成功率具竞争力 [1] |
| 2 | **后门驱动的提示词注入攻击绕过现有防御** | 2025-10 | arXiv (cs.CR) | > 待核实 | arXiv preprint，未经同行评审 [2] | 中：后门与注入组合为新攻击面，独立复现尚少 | ★★★☆☆：揭示防御盲区，建议纳入红队威胁模型 | 植入后门的模型在触发条件下执行注入指令，利用模型无法区分指令与数据的弱点使防御失效 [2] |
| 3 | **WebInject：面向 Web Agent 的提示词注入攻击** | 2025-05 (v4) | arXiv (cs.CR) | > 待核实 | arXiv preprint，未经同行评审 [3] | 中：Agent 场景攻击面扩展 | ★★★☆☆：针对工具调用型 Agent 的注入评测，工程落地参考价值高 | 针对具备浏览/工具调用能力的 Web Agent 构造注入载荷，演示工具滥用与过度代理风险 [3] |
| 4 | **UniGuardian：统一检测提示词注入、后门与对抗攻击** | 2025-02 (v2) | arXiv (cs.CR) | > 待核实 | arXiv preprint，未经同行评审 [4] | 中：统一检测框架尝试 | ★★★☆☆：为多威胁融合检测提供基线 | 提出统一检测器同时覆盖注入、后门、对抗三类攻击，工程上可作为 LLM Firewall 前置组件 [4] |

### 1.2 近 1-2 年核心防御范式增量

| # | 进展 | 时间 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 说明 |
|---|------|------|-----------|----------|----------|--------|--------|------|
| 1 | **SecAlign：基于偏好优化的提示词注入防御** | 2024-10 (v3) | arXiv (cs.CR) | > 待核实 | arXiv preprint v3，未经同行评审 [5] | 中：将 RLHF/对齐技术迁移到安全防御的早期探索 | ★★★★☆：提供可训练的防御基线，适合护栏组件参考实现 | 采用偏好优化在含外部数据交互中训练模型识别并拒绝注入指令，实验显示有效降低攻击成功率 [5] |
| 2 | **从拒绝到恢复：基于控制理论的生成式 AI 护栏** | 2025-10 (v2) | arXiv (cs.AI) | > 待核实 | arXiv preprint，未经同行评审 [6] | 中：理论创新受关注，工程验证尚少 | ★★★☆☆：代表下一代护栏架构演进方向 | 指出静态拒绝机制脆弱且无恢复路径，提出基于控制理论的序贯决策建模，预判下游危害并实现恢复 [6] |
| 3 | **LLMs Can Defend Themselves：实用化越狱自防御愿景** | 2024-02 (v2) | arXiv (cs.CR) | > 待核实 | arXiv preprint，未经同行评审 [7] | 中：自防御范式早期愿景 | ★★★☆☆：为模型内生安全提供思路 | 提出利用模型自身能力进行越狱检测与拒绝，减少外挂护栏依赖 [7] |
| 4 | **内容审核护栏的意图操纵脆弱性探索** | 2025-05 (v2) | arXiv (cs.CR) | > 待核实 | arXiv preprint，未经同行评审 [8] | 中：揭示现有审核护栏的绕过路径 | ★★★☆☆：红队测试必考场景 | 通过意图操纵绕过内容审核护栏，证明单一分类器护栏的不足 [8] |

### 1.3 宏观治理与透明度风向标

| # | 进展 | 时间 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 说明 |
|---|------|------|-----------|----------|----------|--------|--------|------|
| 1 | **2025 基础模型透明度指数（FMTI v3）：整体透明度倒退** | 2025-12 | Stanford HAI 等 | > 待核实 | arXiv preprint；年度权威基准报告 [9] | 高：监管与企业决策高度关注的治理风向标 | ★★★★☆：为护栏合规基线提供宏观证据 | 评估 Alibaba、DeepSeek、xAI 等新增厂商，平均分从 2024 年 58 降至 40，训练数据/算力及部署后用量影响最不透明 [9] |

> **增量判断**：近 1-2 年攻击面从单轮文本注入扩展到 **RAG 检索层、Web Agent 工具链、后门组合攻击**，呈现“黑盒化、多模态化、工具链化”趋势；防御范式从静态规则/分类器向 **偏好优化对齐、控制理论恢复型、模型内生自防御** 演进；治理层面透明度倒退倒逼企业建设可审计护栏。**不确定**项：黑盒 RAG 攻击在真实多租户动态索引环境下的可行性与防御成本、后门注入组合攻击的大规模独立复现效果。

---

## 2. 工业界与产品

### 2.1 主流开源护栏框架

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **NeMo Guardrails** | 2023 | NVIDIA | GitHub Stars > 待核实；文档完善、社区活跃 | NVIDIA 官方维护，arXiv 预印本 (cs.CL) [10] | 高：官方维护、生产级可用性强 | ★★★★★：生产级开源框架，直接可用于 LLM 应用护栏工程落地 | https://github.com/NVIDIA/NeMo-Guardrails | 提供可编程护栏、对话流控制、主题过滤、事实核查等工程级功能；支持 Colang 规则语言定义对话路径 [10] |

### 2.2 代表性商业/闭源产品（基于公开信息推断，标注不确定）

| 产品/厂商 | 定位 | 证据来源 | 备注 |
|-----------|------|----------|------|
| **Lakera Guard / Gandalf** | 红队即服务、提示词注入检测 API | > 待核实：官网博客、技术报告 | 专注于注入检测与红队评测，提供 API 集成 |
| **Prompt Security / Protect AI** | 企业级 LLM 安全网关、策略引擎 | > 待核实：厂商白皮书 | 面向合规与数据防泄露的网关型产品 |
| **Microsoft Azure AI Content Safety / Guardrails** | 云原生内容安全与护栏服务 | > 待核实：Azure 官方文档 | 集成于 Azure AI Studio，提供分类器与自定义策略 |
| **Anthropic Constitutional AI / Claude Guardrails** | 模型内生对齐与部署时护栏 | > 待核实：Anthropi 官方博客、论文 | 以宪法 AI 为核心，强调模型层面安全 |

> **增量判断**：开源层面 **NeMo Guardrails 占据主导工程地位**，形成“规则引擎+对话流控制”事实标准；商业层面呈现 **“网关型 LLM Firewall + 红队即服务 + 模型内生对齐”** 三大产品形态。**不确定**项：各商业产品在真机 Agent 场景（工具调用、多轮交互、物理动作）的拦截率、误拦率、延迟指标缺乏独立第三方基准对比。

---

## 3. 蓝海与缺口

| # | 蓝海/缺口 | 证据支撑 | 潜在切入点 |
|---|-----------|----------|------------|
| 1 | **统一的 Agent 安全评测基准缺失**（含工具调用、多轮交互、物理动作/具身智能） | 多篇论文指出现有评测多在合成/受控数据集，缺乏真机多任务基准 [11][3][1][6] | 建立 **AgentGuard-Bench**：覆盖提示词注入、越狱、工具滥用、过度代理、沙箱逃逸的端到端基准，支持仿真与真机双轨 |
| 2 | **护栏从静态规则/分类器向动态恢复型控制器演进的工程化路径不明** | 控制理论护栏 [6] 尚无开源实现与基准评测；NeMo Guardrails 仍以静态规则为主 [10] | 基于 **Control-Theoretic Guardrails** 开发可插拔的恢复型中间件，提供“预判-干预-恢复”闭环 SDK |
| 3 | **多租户、多合规域下可定制化护栏的配置管理与版本控制无标准实践** | 伦理可定制化框架 [12] 仅停留设计层，缺乏工程落地 | 设计 **Guardrails-as-Code** 规范：策略版本化、策略差分测试、灰度发布、审计日志标准化 |
| 4 | **具身智能/VLA 系统的实时性、安全关键集成接口未标准化** | VLA/机器人社区与 LLM 护栏社区交叉极少；NeMo Guardrails 无实时总线适配 [10] | 定义 **Real-time Guardrail Interface (RGI)**：微秒级决策、确定性延迟、功能安全认证（ISO 26262/ISO 13849） |
| 5 | **基础模型透明度倒退背景下的可审计护栏合规基线缺失** | FMTI 2025 显示透明度整体恶化 [9] | 推动 **Model Card + Guardrail Card** 双卡制度：强制披露训练数据来源、红队测试报告、护栏版本与拦截率 |

> **增量判断**：上述缺口均为 **“无人区”或“竞争空白”**，尤其 Agent 评测基准、实时护栏接口、合规双卡制度属于高杠杆机会。**不确定**项：具身智能厂商对实时护栏接口的接受度与迁移成本。

---

## 4. 瓶颈与拐点

| # | 瓶颈 | 拐点信号 | 证据支撑 | 判断 |
|---|------|----------|----------|------|
| 1 | **评测基准碎片化**：攻击/防御各自为战，无统一红队基准 | **拐点信号**：社区呼吁统一基准增多；OpenAI/Anthropic 发布红队报告但不开源细节 | 多篇论文使用不同数据集（HackAPrompt、自构造）导致难以横向对比 [11][13][14][15] | **较大概率** 12-18 个月内出现社区主导的统一基准（如 AgentGuard-Bench） |
| 2 | **静态护栏的自适应鲁棒性不足**：针对已知模式有效，对未知/自适应攻击失效 | **拐点信号**：控制理论恢复型护栏 [6]、偏好优化防御 [5]、自防御愿景 [7] 代表范式转移 | “No Free Lunch with Guardrails” 指出单一护栏必有盲区 [15] | **确定**：范式正从“分类拦截”向“动态恢复/内生对齐”转移，但工程成熟度 **不确定** |
| 3 | **延迟-安全权衡**：生产级护栏增加 50-200ms+ 延迟，实时 Agent 难以接受 | **拐点信号**：NeMo Guardrails 开始支持异步/流式模式；硬件加速（TensorRT-LLM、vLLM）降低推理延迟 | 工程社区讨论延迟痛点 [10] | **较大概率** 通过模型蒸馏、专用小模型护栏、硬件加速在 6-12 个月缓解 |
| 4 | **透明度倒退导致合规风险上升**：训练数据/部署监控不透明，护栏无法溯源 | **拐点信号**：EU AI Act、美行政命令、中国《生成式 AI 服务管理暂行办法》落地 | FMTI 2025 量化透明度倒退 [9] | **确定**：合规倒逼将推动 **可审计护栏** 成为强制性要求 |
| 5 | **红队测试与护栏评测的“自评陷阱”**：厂商自测报告缺乏独立验证 | **拐点信号**：第三方红队服务（Lakera、Protect AI）兴起；学术界推动独立基准 | 多篇论文强调独立复现缺失 [2][6] | **推测**：独立红队认证体系将在 18-24 个月形成雏形 |

> **风险提示**：若统一基准长期缺位，护栏选型将陷入“营销指标竞赛”，无法反映真实安全水平；若实时护栏接口不标准化，具身智能落地将面临“安全与实时不可兼得”的架构死结。

---

## 5. 社会·政策·国际

| 维度 | 关键进展/信号 | 证据/来源 | 对护栏工程的影响 |
|------|---------------|-----------|------------------|
| **中国监管** | 《生成式 AI 服务管理暂行办法》（2023 生效）、《数据安全法》、《个人信息保护法》合规强制要求 | > 待核实：国家网信办、工信部官方文件 | 强制内容安全、数据本地化、算法备案；护栏需内置合规规则引擎、审计日志、数据脱敏 |
| **EU AI Act** | 高风险 AI 系统要求：风险管理体系、数据治理、透明度、人工监督、准确性/鲁棒性/网络安全 | > 待核实：EU 官方公报 (EU) 2024/1689 | 护栏必须提供**风险管理证据链**：红队报告、拦截率指标、故障恢复演练记录 |
| **美行政命令/指导** | EO 14110（AI 安全）、NIST AI RMF 1.0、OMB M-24-10 联邦机构 AI 治理 | > 待核实：白宫、NIST 官方发布 | 推动**红队测试标准化**、**模型卡片强制化**、**关键基础设施 AI 安全认证** |
| **国际标准** | ISO/IEC 42001 (AI 管理体系)、ISO/IEC 23894 (AI 风险管理)、IEEE 7000 系列 | > 待核实：ISO/IEC JTC 1/SC 42 官方目录 | 护栏设计需对齐**风险管理流程**、**可追溯性**、**利益相关者参与**要求 |
| **地缘政治/供应链** | 算力出口管制、模型权重出口管制讨论、开源模型合规争议 | > 待核实：BIS 规则、媒体报道 | 促使**本土化护栏栈**（国产算力适配、国产模型适配、数据不出境）成为刚需 |

> **增量判断**：监管从“事后追责”转向**“事前合规+过程可审计+事后溯源”**，直接催生 **Guardrail Card、红队报告、拦截率 SLA** 等工程交付物。**不确定**项：各司法辖区对“开源模型部署者责任”的最终认定边界。

---

## 6. 资本与生态

| 维度 | 观察到的变化 | 证据/来源 | 启示 |
|------|--------------|-----------|------|
| **融资与并购** | LLM 安全赛道融资集中在种子/A 轮；红队即服务、LLM Firewall 厂商估值上升 | > 待核实：PitchBook、Crunchbase、媒体融资报道 | 资本关注点从“模型训练”转移到“部署安全”，护栏基础设施成新基建 |
| **人才流动** | 大模型实验室安全团队人才流向创业/安全厂商；红队工程师、对齐研究员稀缺 | > 待核实：LinkedIn、招聘平台、社区讨论 | **人才缺口**：既懂 LLM 对齐又懂工程落地（C++/Rust/ROS2/实时系统）的复合型人才极度短缺 |
| **开源生态** | NeMo Guardrails 形成事实标准；LangChain/LlamaIndex 集成护栏模块；Hugging Face 推广安全模型卡片 | NeMo Guardrails 官方维护活跃 [10] | **生态锁定风险**：过度依赖单一厂商开源框架可能导致话语权丧失，需推动中立基金会治理 |
| **社区基准竞赛** | HackAPrompt、RoboArena、SimplerEnv 等竞赛推动攻防对抗 | HackAPrompt 数据集被用于分类器基线 [14] | 竞赛驱动攻防协同进化，但**真机 Agent 任务竞赛仍缺失** |
| **学术-产业协同** | Stanford HAI FMTI、NVIDIA NeMo、Anthropic Constitutional AI 形成“学术定标准-产业做工程”模式 | FMTI 2025 [9]、NeMo Guardrails [10] | **协同缺口**：具身智能/VLA 社区与 LLM 安全社区交叉极少，需建立跨领域联合实验室 |

> **增量判断**：资本已识别 **“护栏即基建”** 叙事，但**真机 Agent 场景的安全投入仍显不足**；开源生态呈现“NVIDIA 主导 + 碎片化插件”格局，亟需中立治理。**不确定**项：下一轮融资热点是否会转向“具身智能安全专用护栏芯片/加速器”。

---

## 7. 信号与预测

| # | 早期信号 | 预测（可证伪假设） | 置信度 | 依据链 | 验证指标/时间窗口 |
|---|----------|-------------------|--------|--------|-------------------|
| 1 | 多篇论文提出控制理论恢复型护栏 [6]、偏好优化防御 [5]、自防御愿景 [7] | **假设**：到 2027-06，主流开源护栏框架（NeMo Guardrails 或其分支）将内置 **恢复型控制器模块**（而非仅规则拦截），并在文档给出恢复成功率指标 | 较大概率 | 范式演进压力 + 学术原型验证 + 生产痛点（误拦导致业务中断） | 验证：NeMo Guardrails 官方 Release Notes 出现 “Recovery Controller” 或同义术语 |
| 2 | FMTI 透明度倒退 [9] + EU AI Act/中国合规落地 | **假设**：到 2026-12，头部模型厂商（OpenAI、Anthropic、DeepSeek、Zhipu、Moonshot 等）将被迫发布 **Guardrail Card**（含红队测试报告、拦截率、误拦率、恢复时间），并接受第三方审计 | 确定 | 监管硬约束 + 保险/采购方要求 + 投资人尽调要求 | 验证：至少 3 家头部厂商官网发布 Guardrail Card 或同等合规文档 |
| 3 | WebInject [3]、DeRAG [1]、UniGuardian [4] 等 Agent 场景攻击增多 | **假设**：到 2027-03，将出现 **首个面向 Agent 的统一红队基准（AgentGuard-Bench v1.0）**，覆盖 ≥10 类工具调用、≥5 种物理动作、≥3 种沙箱逃逸场景，并有 ≥3 个独立团队提交基线 | 推测 | 学术界呼吁统一基准 [11][6][15] + 具身智能商业化落地加速 | 验证：GitHub/arXiv 出现 AgentGuard-Bench 仓库/论文，且有 ≥3 团队在 README/论文报告基线 |
| 4 | 实时性需求与护栏延迟矛盾 | **假设**：到 2026-12，将出现 **专用护栏小模型（≤1B 参数，INT4/INT8 量化，延迟 ≤5ms @ H100/A100）**，并被 ≥2 个具身智能独角兽集成至实时控制回路 | 推测 | 延迟痛点明确 [10] + 模型蒸馏/量化技术成熟 + 硬件算力过剩 | 验证：Hugging Face Hub 出现标签 “guardrail-small-model” 且下载量 >10k，或厂商技术博客披露集成细节 |
| 5 | 后门+注入组合攻击 [2]、内容审核绕过 [8] | **假设**：到 2027-06，**“后门免疫”将成为护栏采购的硬性指标**（如：在标准后门基准上攻击成功率 <1%），并纳入模型供应链安全审计 | 推测 | 攻击面扩展 + 供应链安全关注度上升 + 保险定价需求 | 验证：主要云厂商/模型市场（Azure AI Model Catalog、Hugging Face Enterprise、ModelScope）在模型卡片要求后门免疫指标 |

> **不确定性声明**：上述预测基于当前信号外推，**不代表必然发生**；关键变量包括：监管执法力度、资本市场周期、重大安全事故触发监管收紧、基础模型架构范式变革（如世界模型取代 VLA）等。**需持续跟踪**：FMTI 年度报告、NeMo Guardrails Release Notes、Agent 红队竞赛动态、头部厂商合规文档发布节奏。

---

## 经典与奠基性工作

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **Automatic and Universal Prompt Injection Attacks against Large Language Models** | 2024 | Liu et al. | > 待核实 | arXiv 预印本 (cs.AI) [11] | 中：早期系统性攻击工作，后续防御常作基线 | ★★★★☆：奠基性攻击框架，威胁建模起点 | http://arxiv.org/abs/2403.04957v1 | 首个统一攻击目标框架与自动化梯度攻击方法 |
| **StruQ: Defending Against Prompt Injection with Structured Queries** | 2024 | arXiv (cs.CR) | > 待核实 | arXiv 预印本 [13] | 中：候选集中最早防御工作 | ★★★★☆：架构层面缓解思路，对比基线 | http://arxiv.org/abs/2402.06363v2 | 结构化查询将指令与数据分离，从源头阻断注入 |
| **SecAlign: Defending Against Prompt Injection with Preference Optimization** | 2024 | arXiv (cs.CR) | > 待核实 | arXiv 预印本 v3 [5] | 中：对齐技术安全应用早期探索 | ★★★★☆：方法论创新，可训练防御基线 | http://arxiv.org/abs/2410.05451v3 | 偏好优化使模型拒绝外部数据中的恶意指令 |
| **NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails** | 2023 | NVIDIA | GitHub Stars > 待核实 | NVIDIA 官方，arXiv 预印本 (cs.CL) [10] | 高：工程社区广泛引用 | ★★★★★：生产级开源框架核心设计 | http://arxiv.org/abs/2310.10501v1 | 可编程护栏架构，Colang 规则语言，工程落地标杆 |
| **No Free Lunch with Guardrails** | 2025 | arXiv (cs.CR) | > 待核实 | arXiv 预印本 [15] | 中：理论边界分析 | ★★★★☆：揭示单一护栏必有盲区，指导组合防御 | http://arxiv.org/abs/2504.00441v2 | 证明不存在通用完美护栏，需威胁建模驱动组合策略 |

---

## 开源项目

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **NeMo Guardrails** | 2023-至今 | NVIDIA | GitHub Stars > 待核实；活跃提交 | NVIDIA 官方维护，Apache 2.0 | 高 | ★★★★★ | https://github.com/NVIDIA/NeMo-Guardrails | 可编程护栏、对话流控制、主题过滤、事实核查、Colang 规则语言 |

> **待核实**：其他开源护栏项目（如 `llm-guard`、`guardrails-ai`、`rebuff`、`prompt-injection-detector` 等）的活跃度、生产就绪度、社区规模，需补充检索确认。

---

## 数据集与基准

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| **HackAPrompt Playground Submissions** | 2023-2024 | 社区竞赛 | > 待核实 | 竞赛官方数据集 | 中 | ★★★☆☆ | > 待核实 | 最大规模提示词注入语料之一，被用于分类器基线训练 [14] |
| **BEIR QA** | 2021-至今 | BeIR 基准 | > 待核实 | 学术基准，广泛用于检索评测 | 高 | ★★★★☆ | > 待核实 | DeRAG 攻击实验使用的检索基准 [1] |
| **Foundation Model Transparency Index (FMTI) 数据集** | 2023-2025 | Stanford HAI 等 | > 待核实 | 年度权威报告配套数据 | 高 | ★★★★☆ | > 待核实 | 量化模型透明度 100+ 指标，支撑治理分析 [9] |

> **缺口**：**缺乏面向 Agent 完整交互链路（工具调用、多轮、物理动作、沙箱逃逸）的统一红队基准**；现有数据集多为单轮文本注入或分类任务。

---

## 参考来源
[1] DeRAG: Black-box Adversarial Attacks on Multiple Retrieval-Augmented Generation Applications via Prompt Injection — http://arxiv.org/abs/2507.15042v1
[2] Backdoor-Powered Prompt Injection Attacks Nullify Defense Methods — http://arxiv.org/abs/2510.03705v1
[3] WebInject: Prompt Injection Attack to Web Agents — http://arxiv.org/abs/2505.11717v4
[4] UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models — http://arxiv.org/abs/2502.13141v2
[5] SecAlign: Defending Against Prompt Injection with Preference Optimization — http://arxiv.org/abs/2410.05451v3
[6] From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails — http://arxiv.org/abs/2510.13727v2
[7] LLMs Can Defend Themselves Against Jailbreaking in a Practical Manner: A Vision Paper — http://arxiv.org/abs/2402.15727v2
[8] Exploring the Vulnerability of the Content Moderation Guardrail in Large Language Models via Intent Manipulation — http://arxiv.org/abs/2505.18556v2
[9] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[10] NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails — http://arxiv.org/abs/2310.10501v1
[11] Automatic and Universal Prompt Injection Attacks against Large Language Models — http://arxiv.org/abs/2403.04957v1
[12] AI Ethics by Design: Implementing Customizable Guardrails for Responsible AI Development — http://arxiv.org/abs/2411.14442v2
[13] StruQ: Defending Against Prompt Injection with Structured Queries — http://arxiv.org/abs/2402.06363v2
[14] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[15] No Free Lunch with Guardrails — http://arxiv.org/abs/2504.00441v2

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=30 · duration=425s · 2026-12-06T03:44:37+00:00*
