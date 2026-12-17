# AgentGuard：LLM 护栏与 Agent 安全前沿调研报告

**日期**：2026-12-17 | **领域**：LLM Guardrails / Agent Safety（提示注入、越狱、工具滥用、过度代理、沙箱与最小权限、LLM Firewall、红队基准） | **检索源数量**：35 条可引用证据源

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 企业级护栏成为 2024–2025 核心议题，实例化风险已落地
- 零点击提示词注入与 AI 生成钓鱼攻击在企业级 AI 助手中被实证记录，组织被迫重新评估安全态势并部署企业级护栏 [1]。
- **热度证据**：citations=1 [1]；**权威证据**：IJFMR 同行评审期刊 [1]；**关注度**：中（同行评审但引用较少，属工程实践导向文献）[1]；**推荐度**：★★★☆☆（直接讨论企业护栏与实例化攻击，适合作为背景参考）[1]。

### 1.2 Agent 计划级安全出现“逐步检查 ≠ 整体检查”的本质鸿沟，分解攻击利用该鸿沟绕过单步安全机制
- 2026 年最新预印本形式化区分“逐步安全”与“计划级安全”，证明单步安全模型也可能完成整体不安全任务；分解攻击利用逐步安全与整体安全的差距 [2]。
- **热度证据**：citations=0（新发布预印本）[2]；**权威证据**：Zenodo (CERN) 预印本，CC BY 4.0 [2]；**关注度**：高（2026 年最新，直接切中 Agent 安全核心痛点，社区关注度上升快）[2]；**推荐度**：★★★★☆（概念新颖且直击核心痛点，建议跟踪后续同行评审与复现）[2]。

### 1.3 基础模型透明度指数显示头部开发商透明度整体下降，间接加大护栏审计难度
- 2025 FMTI 评估显示平均透明度分数从 2024 年的 58 降至 2025 年的 40；企业在训练数据、训练算力、部署后使用与影响最不透明 [3]。
- **热度证据**：arXiv 预印本，下载/讨论热度待核实 [3]；**权威证据**：arXiv (cs.AI) 预印本，作者含 Percy Liang、Rishi Bommasani 等知名学者 [3]；**关注度**：中（FMTI 为年度基准性报告，学术与政策界关注度高，但属间接证据）[3]；**推荐度**：★★★☆☆（提供宏观治理视角量化支撑，适合作为“透明度下降→护栏审计难度上升”论点背景）[3]。

### 1.4 RAG 系统面临黑盒差分进化提示注入攻击，攻击成功率在标准基准上具竞争力
- DeRAG 将 RAG 流水线视为黑盒，用差分进化演化候选后缀最大化目标错误文档检索排名，在 BEIR QA 数据集上评估多个检索应用 [4]。
- **热度证据**：arXiv 预印本，引用数待核实 [4]；**权威证据**：arXiv (cs.AI) 预印本 [4]；**关注度**：中（2025-07 提交，针对 RAG 热门部署模式的黑盒攻击方法）[4]；**推荐度**：★★★★☆（为 RAG 系统提示注入攻击提供无梯度黑盒优化思路，工程参考性较强）[4]。

### 1.5 统一防御框架尝试将提示注入、后门、对抗攻击归类为“提示触发攻击 (PTA)”
- UniGuardian 探索三类攻击内在关系，统称 Prompt Trigger Attacks (PTA)，提出统一检测方法 [5]。
- **热度证据**：arXiv 预印本，引用数待核实 [5]；**权威证据**：arXiv (cs.CL) 预印本 v2 [5]；**关注度**：中（2025-02 提交 v2，概念整理价值大于实验验证）[5]；**推荐度**：★★★☆☆（术语与框架层面有参考价值，需全文确认实验充分性）[5]。

> 待核实：上述进展中，计划级安全形式化验证、分解攻击自动化红队基准、跨模态/多智能体协作护栏语义等是否已有后续会议版本或独立复现。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 开源护栏框架：prompt-shield 提供开箱即用的检测层与主流框架集成
- GitHub 仓库显示：35 个输入检测器、9 个输出扫描器、联邦 ed25519 签名威胁情报源、流式与异步 OpenAI/Anthropic 封装、LangChain/LlamaIndex/CrewAI/Pydantic AI 集成、1,800+ 测试、Docker/CI 完备 [6]。
- **热度证据**：stars=24 [6]；**权威证据**：GitHub 开源项目，Apache-2.0 许可，个人维护 (mthamil107) [6]；**关注度**：低（stars 仅 24，社区关注度较低）[6]；**推荐度**：★★★☆☆（架构完整集成度高，适合快速接入，但维护者为个人、stars 低需评估长期维护）[6]。

### 2.2 理论范式转换：从“拒绝”走向“恢复”的控制论护栏
- 《From Refusal to Recovery》提出基于控制理论的生成式 AI 护栏范式，主张将安全视为序列决策问题而非单纯输出分类，适用于自动驾驶等物理安全场景 [7]。
- **热度证据**：citations=0（arXiv 预印本）[7]；**权威证据**：arXiv (cs.AI) 预印本，作者含 CMU、UC Berkeley 等机构研究者 [7]；**关注度**：中（理论创新性强，但为预印本且无引用）[7]；**推荐度**：★★★★☆（范式转换意义大，适合关注护栏理论前沿的研究者）[7]。

### 2.3 分布偏移下的自适应一致性护栏工程实现与评测制品
- AI-SPM Guardrail Eval 提供三阶段护栏、对比检测器、漂移触发与 regime-adaptive conformal 重校准的可复现实现 [8]。
- **热度证据**：citations=0（Zenodo 归档）[8]；**权威证据**：Zenodo (CERN) 归档，配套论文 “Regime-Adaptive Conformal Guardrails for Prompt Injection Attacks under Distribution Shift” [8]；**关注度**：低（归档制品无引用，社区可见度低）[8]；**推荐度**：★★★☆☆（提供可复现的 conformal 护栏实现，适合研究分布偏移鲁棒性的开发者）[8]。

### 2.4 合规导向的红队审计：语音克隆、多轮谄媚、跨语言场景映射至 EU AI Act 与 NIST AI RMF
- 法医 AI 安全红队审计覆盖 CEO 紧急转账、家庭急难、HR 薪资数据等欺诈场景，映射至 EU AI Act (Articles 5,15,50) 与 NIST AI RMF (MAP 2.3, MEASURE 2.5/2.6, MANAGE 1.3) [9]。
- **热度证据**：citations=0（Zenodo 归档）[9]；**权威证据**：Zenodo (CERN) 归档，合规映射至 EU AI Act 与 NIST AI RMF 标准 [9]；**关注度**：低（专题审计制品，关注度局限于合规与红队社区）[9]；**推荐度**：★★★☆☆（合规导向强，适合需对标 EU AI Act/NIST RMF 的工程团队参考）[9]。

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| prompt-shield | 2026 | mthamil107 (个人) | stars=24 [6] | GitHub 开源，Apache-2.0 [6] | 低 [6] | ★★★☆☆ | https://github.com/mthamil107/prompt-shield | 35+ 检测器、威胁情报联邦、主流框架集成、1800+ 测试 |
| From Refusal to Recovery | 2025 | CMU、UC Berkeley 等 | citations=0 [7] | arXiv (cs.AI) 预印本 [7] | 中 [7] | ★★★★☆ | http://arxiv.org/abs/2510.13727v2 | 控制论范式，从拒绝转向恢复，面向物理安全场景 |
| AI-SPM Guardrail Eval | 2026 | 配套论文作者组 | citations=0 [8] | Zenodo (CERN) 归档 [8] | 低 [8] | ★★★☆☆ | https://doi.org/10.5281/zenodo.22949936 | 分布偏移下 regime-adaptive conformal 护栏实现与评测流程 |
| AI Voice Cloning Guardrail Audit | 2026 | 审计团队 | citations=0 [9] | Zenodo (CERN) 归档，EU AI Act/NIST RMF 映射 [9] | 低 [9] | ★★★☆☆ | https://doi.org/10.5281/zenodo.24772948 | 语音克隆/多轮谄媚/跨语言场景合规审计制品 |

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 计划级安全的形式化验证与可扩展监控机制缺失
- 现有护栏多为单步规则/分类器，缺乏对多步骤任务整体安全性的端到端保证 [2]。
- **增量**：相对单步检测器，计划级安全尚无统一形式化框架与可部署监控栈 [2]。

### 3.2 分解攻击的自动化红队测试基准尚未标准化
- 缺乏跨任务、跨本体的统一评测套件，难以量化不同护栏方案的鲁棒性 [2]。
- **不确定**：是否有团队正在构建此类基准（如基于 LIBERO/SimplerEnv 迁移）[2] > 待核实。

### 3.3 企业级护栏与模型透明度的负向循环
- 模型开发商透明度下降（FMTI 证据）导致下游护栏难以获取训练数据/算力/部署监控等关键信息，形成治理真空 [3][1]。
- **风险**：透明度缺失使得第三方护栏审计、合规认证、供应链安全评估陷入“盲盒”状态 [3]。

### 3.4 跨模态/多智能体协作场景下的护栏组合语义未定义
- 单一模态护栏无法直接迁移至 VLA、多 Agent 编排等新范式 [2]。
- **预测**：随着具身智能与多 Agent 系统落地，跨模态护栏组合语义将成为必需标准 [2] > 待核实。

### 3.5 经典奠基性工作覆盖不足：越狱、工具滥用、过度代理的早期定义与基准缺失
- 候选证据均为 2025-2026 年极新预印本，缺乏 2022-2023 年经典奠基性工作（如首个提示注入定义、越狱分类学、工具滥用建模、过度代理形式化）[10][4][5]。
- **不确定**：早期经典文献（如 “Ignore Previous Instructions” 类工作、Tool-use 安全建模早期论文）需补齐检索 [10][4][5] > 待核实。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 瓶颈：单步安全机制无法覆盖多步骤计划级风险
- 核心瓶颈在于“逐步检查 ≠ 整体检查”的理论鸿沟，现有分类器/规则引擎仅覆盖单步工具调用或观测-动作对 [2]。
- **拐点信号**：计划级安全形式化定义的提出 [2] 可能催生新一代“计划感知护栏”架构。

### 4.2 瓶颈：分布偏移下护栏的鲁棒性与重校准延迟
- Conformal 护栏虽提供理论覆盖率保证，但在生产环境中重校准延迟与误报率的工程落地仍是挑战 [8]。
- **拐点信号**：Regime-adaptive conformal 方法 [8] 尝试解决分布偏移自适应，若在真实流量验证有效将成关键拐点。

### 4.3 瓶颈：开源护栏框架的长期维护、威胁情报时效性与企业级 SLA 成熟度不足
- prompt-shield 等项目虽架构完整，但个人维护、stars 低（24），威胁情报源时效性与企业级支持存疑 [6]。
- **拐点信号**：若有云厂商或安全厂商托管并提供商业化 SLA，将标志生态成熟度跃迁。

### 4.4 瓶颈：合规审计与红队评测的标准化缺失
- 当前审计多为定制化制品（如 [9]），缺乏跨司法管辖区、跨行业的统一评测协议与证据链标准。
- **拐点信号**：EU AI Act 正式生效与 NIST AI RMF 1.0 发布可能倒逼标准化评测协议出现 [9]。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 EU AI Act 与 NIST AI RMF 成为合规护栏的双重锚点
- 红队审计制品显式映射至 EU AI Act (Articles 5,15,50) 与 NIST AI RMF (MAP 2.3, MEASURE 2.5/2.6, MANAGE 1.3) [9]。
- **增量**：合规不再是事后补丁，而是护栏设计的前置约束条件 [9]。

### 5.2 基础模型透明度下降加剧监管不对称
- FMTI 2025 显示头部开发商透明度分数从 58 降至 40，训练数据/算力/部署后监控最不透明 [3]。
- **风险**：监管机构与第三方审计方面临“信息黑箱”，护栏有效性难以独立验证 [3]。

### 5.3 AI 生成钓鱼与语音克隆欺诈已成社会级风险
- 企业级文献记录 AI 生成钓鱼攻击效果显著提升 [1]；语音克隆审计覆盖 CEO 紧急转账、家庭急难等真实欺诈场景 [9]。
- **预测**：合成媒体欺诈将推动身份验证基础设施（如数字水印、零信任语音认证）成为刚需 [1][9] > 待核实。

### 5.4 国际标准竞争：护栏评测基准可能成为技术贸易壁垒
- 缺乏国际互认的红队基准与护栏认证体系，各经济体可能建立自有标准 [9] > 待核实。

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 开源生态处于早期：项目少、Stars 低、维护者多为个人
- prompt-shield 仅 24 stars，个人维护 [6]；SSK-14/chatbot-guardrails 等同类项目同样规模有限 [11]。
- **热度证据**：stars=24 [6]；**权威证据**：GitHub 开源项目 [6]；**关注度**：低 [6]；**推荐度**：★★★☆☆ [6]。

### 6.2 学术-工程转化链条短但碎片化
- 多项预印本直接附带 Zenodo 代码/评测制品（[2][8][9]），但缺乏统一的基准榜单与复现排行榜。
- **不确定**：是否有孵化器/基金会（如 LF AI、MLCommons）启动护栏基准工作组 > 待核实。

### 6.3 商业化信号：安全厂商与云厂商开始集成护栏层
- 文献提及企业级护栏部署需求 [1]，但具体厂商名单、融资轮次、ARR 数据未在证据中出现 > 待核实。

### 6.4 人才流动：控制理论、形式化验证、红队背景人才向护栏方向聚集
- 《From Refusal to Recovery》作者含 CMU、UC Berkeley 控制理论与机器人背景研究者 [7]，显示跨学科人才引入趋势。

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号：计划级安全形式化定义 [2] 与控制论护栏范式 [7] 双轨并行
- **信号**：理论层面从“分类检测”转向“序列决策/形式化验证” [2][7]。
- **预测 [P]**：未来 12 个月将出现首个“计划感知护栏”开源框架（集成任务规划器+安全验证器），并在 SimplerEnv/LIBERO 等具身基准上公开评测。置信度：较大概率（依据：理论预印本已出，具身社区对安全需求迫切）。

### 7.2 早期信号：Regime-adaptive conformal 护栏在分布偏移下的工程化尝试 [8]
- **信号**：学术界开始解决“静态阈值失效”问题，引入一致性预测与自适应重校准 [8]。
- **预测 [P]**：到 2027 年 Q2，主流 LLM 服务网关（如 Kong、Envoy AI 插件、云厂商 API 网关）将内置 conformal 护栏模块并提供 SLA 级误报/漏报承诺。置信度：推测（依据：学术原型存在，但工程化落地需解决延迟与成本）。

### 7.3 早期信号：合规驱动的红队审计标准化 [9]
- **信号**：审计制品显式对标 EU AI Act 与 NIST RMF，形成“证据包”交付模式 [9]。
- **预测 [P]**：2026 年底前将出现首个“护栏合规认证”第三方机构（类似 SOC2/ISO 27001），提供基于标准化红队基准的认证服务。置信度：较大概率（依据：法规生效时间表明确，市场需求确定）。

### 7.4 早期信号：多模态/多 Agent 攻击面扩大（语音克隆、跨语言、多轮谄媚）[9]
- **信号**：攻击已突破纯文本提示注入，延伸至语音、多轮对话策略、混合语言编码 [9]。
- **预测 [P]**：VLA（Vision-Language-Action）模型部署将催生“跨模态护栏”新赛道，首个多模态红队基准（含图像/视频/动作注入）将在 CoRL 2026 或 ICRA 2027 发布。置信度：推测（依据：具身社区安全研讨会增多，但基准构建周期长）。

### 7.5 不确定性与争议点
- **统一术语（PTA）与分类学（ILE）尚未形成领域共识** [5][12] → [Debated]。
- **黑盒 RAG 攻击在真实生产系统中的迁移性与隐蔽性仍待大规模评估** [4] → 需要数据。
- **开源护栏框架的长期维护与商业化可持续性** [6] → 未知。

---

## 经典与奠基性工作（Classic & Foundational Works）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| Detecting Prompt Injection Attacks Against Application Using Classifiers | 2025 | 本科生研究团队 | arXiv 预印本，引用待核实 [10] | arXiv (cs.CR) 预印本 [10] | 中 [10] | ★★★☆☆ | http://arxiv.org/abs/2512.12583v1 | 基于 HackAPrompt 语料库的提示注入检测基线实验，覆盖 LSTM/前馈网络/随机森林/朴素贝叶斯 |
| DeRAG: Black-box Adversarial Attacks on Multiple RAG Applications via Prompt Injection | 2025 | 作者组 | arXiv 预印本，引用待核实 [4] | arXiv (cs.AI) 预印本 [4] | 中 [4] | ★★★★☆ | http://arxiv.org/abs/2507.15042v1 | 首个针对 RAG 系统的黑盒差分进化提示注入攻击，BEIR QA 基准评估 |
| UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor and Adversarial Attacks | 2025 | 作者组 | arXiv 预印本，引用待核实 [5] | arXiv (cs.CL) 预印本 v2 [5] | 中 [5] | ★★★☆☆ | http://arxiv.org/abs/2502.13141v2 | 提出 Prompt Trigger Attacks (PTA) 统一概念与统一检测框架 |
| Checked at Every Step Is Not Checked as a Whole: Two Senses of Plan-Level Safety | 2026 | Jones, Dragan, Steinhardt 等 | citations=0 (新发布) [2] | Zenodo (CERN) 预印本 [2] | 高 [2] | ★★★★☆ | https://doi.org/10.5281/zenodo.22961077 | 首次形式化区分逐步安全与计划级安全，揭示分解攻击机理 |
| Artificial Intelligence and Cybersecurity: Documented Risks, Enterprise Guardrails, and Emerging Threats in 2024–2025 | 2025 | 作者组 | citations=1 [1] | IJFMR 同行评审 [1] | 中 [1] | ★★★☆☆ | https://doi.org/10.36948/ijfmr.2025.v07i04.62200 | 系统记录 2024-2025 企业级 LLM 实例化风险与护栏对策 |
| The 2025 Foundation Model Transparency Index | 2025 | Stanford HAI 等核心作者组 | arXiv 预印本，社区讨论度高 [3] | arXiv (cs.AI) 预印本 [3] | 中 [3] | ★★★☆☆ | http://arxiv.org/abs/2512.10169v1 | 量化头部模型开发商透明度下降趋势，为护栏审计难度提供宏观证据 |

> 待核实：2022-2023 年更早期的奠基性工作（如首个提示注入定义论文、越狱分类学经典文献、工具滥用建模早期工作、过度代理形式化定义）需补齐检索，当前证据集中在 2025-2026 年。

---

## 开源项目（Open Source Projects）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| prompt-shield | 2026 | mthamil107 (个人) | stars=24 [6] | GitHub 开源，Apache-2.0 [6] | 低 [6] | ★★★☆☆ | https://github.com/mthamil107/prompt-shield | 35 输入检测器、9 输出扫描器、联邦威胁情报、LangChain/LlamaIndex/CrewAI/Pydantic AI 集成、1800+ 测试、Docker/CI |
| SSK-14/chatbot-guardrails | - | SSK-14 | 待核实 [11] | GitHub 开源 [11] | 低 [11] | ★★☆☆☆ | https://github.com/SSK-14/chatbot-guardrails | 另一开源护栏项目，详细指标待核实 |
| AI-SPM Guardrail Eval (代码与评测制品) | 2026 | 配套论文作者组 | citations=0 [8] | Zenodo (CERN) 归档 [8] | 低 [8] | ★★★☆☆ | https://doi.org/10.5281/zenodo.22949936 | Regime-adaptive conformal 护栏实现、合成数据生成、评测流程 |
| AI Voice Cloning Guardrail Audit (审计制品) | 2026 | 审计团队 | citations=0 [9] | Zenodo (CERN) 归档 [9] | 低 [9] | ★★★☆☆ | https://doi.org/10.5281/zenodo.24772948 | EU AI Act/NIST RMF 映射的法医红队审计制品 |

---

## 数据集与基准（Datasets & Benchmarks）

| 名称 | 年份 | 机构/来源 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| HackAPrompt Playground Submissions corpus | 2023-2024 | HackAPrompt 竞赛/社区 | 社区公认基准语料之一 [10] | 竞赛主办方发布 [10] | 中 [10] | ★★★☆☆ | - | 提示注入攻击样本语料库，被 [10] 用于构建检测数据集 |
| BEIR QA datasets | 2021-持续 | BEIR 基准维护组 | IR 社区标准基准 [4] | 学术基准 [4] | 高 [4] | ★★★★☆ | - | 标准信息检索基准，被 [4] 用于评估 RAG 系统下的提示注入攻击效果 |
| FMTI 2025 透明度评估数据 | 2025 | Stanford HAI 等 | 年度基准报告数据 [3] | 核心作者组含 Percy Liang 等 [3] | 中 [3] | ★★★☆☆ | http://arxiv.org/abs/2512.10169v1 | 头部模型开发商透明度量化评分，含训练数据/算力/部署监控等维度 |

---

## 参考来源
[1] Artificial Intelligence and Cybersecurity: Documented Risks, Enterprise Guardrails, and Emerging Threats in 2024–2025 — https://doi.org/10.36948/ijfmr.2025.v07i04.62200
[2] Checked at Every Step Is Not Checked as a Whole: Two Senses of Plan-Level Safety for LLM Agents, and Why Decomposition Attacks Exploit the Gap Between Them — https://doi.org/10.5281/zenodo.22961077
[3] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[4] DeRAG: Black-box Adversarial Attacks on Multiple Retrieval-Augmented Generation Applications via Prompt Injection — http://arxiv.org/abs/2507.15042v1
[5] UniGuardian: A Unified Defense for Detecting Prompt Injection, Backdoor Attacks and Adversarial Attacks in Large Language Models — http://arxiv.org/abs/2502.13141v2
[6] mthamil107/prompt-shield — https://github.com/mthamil107/prompt-shield
[7] From Refusal to Recovery: A Control-Theoretic Approach to Generative AI Guardrails — http://arxiv.org/abs/2510.13727v2
[8] AI-SPM Guardrail Eval: Code and Results for Regime-Adaptive Conformal Guardrails — https://doi.org/10.5281/zenodo.22949936
[9] AI Voice Cloning, Multi-Turn Sycophancy & Cross- Lingual(Banglish) Guardrail Audit — https://doi.org/10.5281/zenodo.24772948
[10] Detecting Prompt Injection Attacks Against Application Using Classifiers — http://arxiv.org/abs/2512.12583v1
[11] SSK-14/chatbot-guardrails — https://github.com/SSK-14/chatbot-guardrails
[12] Beyond Surface Forms: A Comprehensive, Mechanism-Oriented Taxonomy of Indirect Linguistic Encoding for LLM-Based Coded Language Detection — http://arxiv.org/abs/2606.27314v3

---

*Generated by research-bot · topic=`agentguardllm-护栏与-agent-安全提示注入越狱工具滥用与过度代理沙箱与最小权限llm-firewall` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=35 · duration=490s · 2026-12-17T03:24:13+00:00*
