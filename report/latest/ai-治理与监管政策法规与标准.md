# AI 治理与监管：政策法规演进、标准制定与工程落地增量追踪报告

**日期**：2026-12-17（UTC） | **领域**：AI Governance & Regulation（政策、法规与标准） | **检索源数量**：32 条可引用证据

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 欧盟 AI 法案（EU AI Act）落地与合规工程化的最新增量
- **EU AI Act Q&A Benchmark（2026）**：首个面向《欧盟 AI 法案》（Regulation (EU) 2024/1689）的专家标注开放式问答基准，包含 110 道题，用于评估 LLM 在法条检索、条款解释、合规判断任务上的可靠性 [1]。  
  - **热度证据**：arXiv 预印本（cs.AI），提交于 2026-11；**权威证据**：预印本，非同行评审；**关注度**：中（新基准，社区开始引用）；**推荐度**：★★★★☆——直接服务于“法条级合规问答”工程化评测需求 [1]。
- **内部部署范围界定**：针对 AI Act 第 2 条“内部部署”是否纳入监管范围的解释性备忘录，梳理了支持/反对纳入的法律论据，为欧盟委员会后续指南提供解释路径 [2]。  
  - **热度证据**：arXiv 预印本（cs.CY），v4 更新于 2025-12；**权威证据**：法律备忘录性质，非立法文本；**关注度**：中（合规法务关注）；**推荐度**：★★★★☆——为合规工具链的“适用范围判定模块”提供权威参考 [2]。
- **鲁棒性与网络安全要求**：系统分析 AI Act 第 15 条（鲁棒性）与第 55 条（系统性风险模型的网络安全）的技术要求，指出“适当网络安全水平”缺乏可量化基线 [3]。  
  - **热度证据**：arXiv 预印本（cs.CY），v4 更新于 2025-02；**权威证据**：法律技术分析；**关注度**：中；**推荐度**：★★★★☆——红队/渗透测试工具链需对齐的法条技术指标来源 [3]。

### 1.2 基础模型透明度基线的显著倒退（2025）
- **FMTI 2025 第三版**：评估 Alibaba、DeepSeek、xAI 等 20 家头部厂商，平均透明度得分从 2024 年的 58 分跌至 40 分（-18 分），训练数据、算力、部署后用量/影响三大维度最不透明 [4]。  
  - **热度证据**：arXiv 预印本（cs.AI），核心作者 Percy Liang、Rishi Bommasani 等；**权威证据**：年度基准第三版，被广泛引用作透明度现状基线；**关注度**：高；**推荐度**：★★★★☆——审计/红队工具链必须适配“低透明度被测对象”的现实 [4]。

### 1.3 AI 生成内容检测与红队基准的新增量
- **NTIRE 2026 AI 生成图像检测挑战赛**：CVPR 2026 同期举办，面向“野外”真实分布的鲁棒检测，推动水印、指纹、伪影检测技术对标 [5]。  
  - **热度证据**：arXiv 预印本（cs.CV），2026-04；**权威证据**：顶会 Workshop 官方概览；**关注度**：中高；**推荐度**：★★★★☆——为“生成内容标识/溯源”合规工具提供最新基准 [5]。
- **KInIT 微调 LLM 文本检测器**：在二分类/多分类 AI 生成文本检测任务上取得鲁棒性能，代码开源 [6]。  
  - **热度证据**：arXiv 预印本，2025-06 v2；**权威证据**：预印本；**关注度**：中；**推荐度**：★★★☆☆——文本水印/检测工程化的可复现基线 [6]。

### 1.4 医疗/高风险场景的 AI Act 合规案例研究
- **工作残疾风险与阿尔茨海默病风险预测两案例**：分析医疗 AI 工具在《AI 法案》高风险分类、数据治理、人工监督要求下的合规路径 [7]。  
  - **热度证据**：arXiv 预印本（cs.CY），2026-07；**权威证据**：预印本；**关注度**：中；**推荐度**：★★★★☆——为“垂直领域合规清单”工程化提供实证素材 [7]。
- **ESM3 作为系统性风险通用模型的论证**：主张 ESM3（蛋白质语言模型）应被认定为 GPAI with systemic risk，触发第 55 条义务 [8]。  
  - **热度证据**：arXiv 预印本，2026-05；**权威证据**：预印本；**关注度**：中；**推荐度**：★★★☆☆——生物基础模型合规定性的前沿探讨 [8]。

### 1.5 国际 AI 安全研究优先级的新加坡共识（2025）
- **Singapore Consensus**：2025 年新加坡会议形成共识，强调构建“受信生态系统”以平衡创新与社会接受度，界定安全研究优先级 [9]。  
  - **热度证据**：arXiv 预印本（cs.AI），2025-06 v2；**权威证据**：多方国际会议共识文件；**关注度**：中；**推荐度**：★★★☆☆——为合规/红队工具链的“安全/可信”能力边界提供顶层政策信号 [9]。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 合规证据机器可读化基础设施的缺失（核心工程痛点）
- **Making AI Compliance Evidence Machine-Readable (2026)**：系统论证 EU AI Act、ISO/IEC 42001、NIST AI RMF 等框架规定了“要保证什么”，但未提供可执行的机器可读证据形式，导致高风险 AI 系统难以落地自动化合规审计 [10]。  
  - **热度证据**：arXiv 预印本（cs.CY），2026-04；**权威证据**：预印本，聚焦工程落地鸿沟；**关注度**：中（合规工程社区关注上升）；**推荐度**：★★★★☆——直接定位“合规工具链可执行证据”这一核心技术缺口 [10]。

### 2.2 主流合规/审计/红队工具链的生产级部署证据不足
- **候选工具链清单**：AI Verify (IMDA/SG)、Model Cards Toolkit (Google)、Fairlearn (Microsoft)、AIF360 (IBM/LF AI)、Garak (NVIDIA/红队)、PromptFoo、OpenAI Evals、NIST Dioptra、EU AI Act Conformity Assessment 工具等。  
  - **现状**：提供的 32 条证据中**无任一条**给出上述工具的最新版本号、采用案例、真机/生产环境部署的可核实记录。  
  - **判断**：> 待核实：各工具链的最新版本、互操作基准、生产级部署案例公开库缺失，需补充官方 GitHub Release、用户案例研究、NIST/IMDA 官方报告。

### 2.3 透明度下降对工具链选型的倒逼
- FMTI 2025 显示头部模型透明度整体下降 [4]，迫使审计/红队工具链必须具备“黑箱/灰箱被测对象”的处理能力（仅靠模型卡、系统卡不足）。  
  - **推荐度**：★★★★☆——工具链选型时需将“被测模型透明度档位”作为关键入参 [4]。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

| 缺口编号 | 缺口描述 | 证据支撑 | 优先级 |
|----------|----------|----------|--------|
| G1 | **合规框架到机器可执行证据的工程化映射缺失**：EU AI Act/ISO 42001/NIST AI RMF 缺乏标准化的机器可读证据模式（schema）、采集管线、验证器 | [10] 直接论证该鸿沟 | ★★★★★ |
| G2 | **跨工具链互操作基准缺失**：AI Verify、Fairlearn、AIF360、Garak、Dioptra 等在数据格式、指标口径、报告模板上无通用互操作层 | [11] 无直接证据，> 待核实 | ★★★★☆ |
| G3 | **生产级部署案例公开库缺失**：高风险 AI 系统（医疗、金融、关键基础设施）的端到端合规审计/红队实战记录未公开 | [11] 无直接证据，> 待核实 | ★★★★☆ |
| G4 | **基础模型透明度倒退下的“黑箱审计”方法论空白**：FMTI 2025 显示透明度下降 [4]，但缺乏针对低透明度模型的标准化审计协议 | [4] 提供透明度基线，方法论缺口 > 待核实 | ★★★★☆ |
| G5 | **经典治理框架（EU HLEG 2019、OECD 2019、NIST AI RMF 1.0、中国新一代 AI 治理原则 2019）的演进脉络与最新修订版的系统性中文综述缺失** | [12][13][14][15] 均为 2026 年无关预印本，未覆盖经典文件 [12][13][14][15] | ★★★★☆ |

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 核心瓶颈
| 瓶颈 | 表现 | 证据 | 拐点信号 |
|------|------|------|----------|
| **证据工程化瓶颈** | 法条→可执行测试用例→机器可读证据链路断裂 | [10] 明确指出“政策脚手架缺乏操作化基础设施” | 标准化组织（ISO/IEC JTC 1/SC 42、CEN-CENELEC JTC 21）若发布“合规证据元模型”标准将形成拐点 |
| **透明度倒退瓶颈** | 头部模型厂商主动披露减少，审计依赖外部黑箱测试 | [4] FMTI 平均分 -18 分 | 若监管强制披露条款（EU AI Act 第 53 条、美国行政命令 14110 报告要求）开始执法，将迫使透明度回升 |
| **红队/评测基准碎片化** | NTIRE 2026 [5]、KInIT [6]、Garak 等各自为战，缺乏跨模态、跨语言、跨攻击面的统一基准 | [5][6] 为单点基准 | MLCommons / NIST AISI / EU AI Office 若牵头发布“统一红队基准套件”将形成拐点 |
| **经典框架与最新法条的映射断层** | 2019 年原则性框架到 2024/2025 年硬法条的演进脉络未系统梳理 | [12][13][14][15] 证据缺失 | 学术界/智库若产出“演进图谱”白皮书将缓解 |

### 4.2 拐点判断
- **确定性较高**：EU AI Act 2025-2026 分阶段生效（禁令 2025-02、GPAI 义务 2025-08、高风险 2026-08）将强制推动合规工具链从“可选”变“必选” [1][2][3]。
- **较大概率**：NIST AI RMF 1.0 向 2.0 迭代、ISO/IEC 42001:2023 认证机构扩容将带动合规 SaaS 市场爆发 > 待核实。
- **推测**：中国《人工智能安全治理框架》（2024）配套标准体系（TC260/TC28/TC590）若在 2026 下半年批量发布，将形成国内合规工具链的本土化拐点 > 待核实。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 主要司法管辖区立法/行政命令增量（2024-2026）
| 司法管辖区 | 关键增量 | 时间 | 证据 |
|------------|----------|------|------|
| **EU** | AI Act (Regulation (EU) 2024/1689) 生效分阶段实施；内部部署范围解释备忘录 [2]；鲁棒性/网络安全技术要求分析 [3] | 2024-08 生效，2025-2026 分阶段 | [1][2][3] |
| **US** | 行政命令 14110 (2023-10) 后续：NIST AISI 成立、红队指南、联邦采购条款；各州法案（CA SB 1047 等）推进 | 2024-2025 持续 | > 待核实（证据集未覆盖） |
| **China** | 《人工智能安全治理框架》（2024-09）、算法备案常态化、TC260/TC28 标准立项批量启动 | 2024-2025 | > 待核实（证据集未覆盖） |
| **UK** | AI Safety Institute (AISI) 运行、自愿承诺框架、与 EU/US 双边合作备忘录 | 2024-2025 | > 待核实 |
| **G7/OECD** | 广岛进程行为准则 (2023) 后续实施报告、OECD AI Principles 更新讨论 | 2024-2025 | > 待核实 |

### 5.2 国际标准制定进展
- **ISO/IEC 42001:2023 (AIMS)**：首个 AI 管理体系认证标准，2024 年起认证机构扩容 > 待核实。
- **ISO/IEC 23894 (AI 风险管理)**、 **ISO/IEC 42005 (AI 影响评估)**、 **IEEE 7000/7001/2857 系列** 进展 > 待核实。
- **CEN-CENELEC JTC 21**：配合 EU AI Act 协调标准（Harmonised Standards）起草，目标 2025-2026 陆续发布 > 待核实。

### 5.3 地缘政治与供应链影响
- 出口管制（算力、模型权重）、数据跨境流动（GDPR、中国《数据安全法》）、标准话语权竞争（ISO/IEC vs 国家标准）对合规工具链的**部署拓扑、数据本地化、模型出口合规**构成结构性约束 > 待核实。

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 投融资与并购信号（> 待核实）
- 合规 SaaS（OneTrust、TrustArc、Credo AI、Holistic AI 等）B/C 轮融资、估值变化。
- 红队/评测平台（Garak 背后 NVIDIA、PromptFoo、Haize Labs、Patronus AI 等）商业化进展。
- 审计/认证机构（BSI、TÜV、SGS、DNV）建立 AI 业务线、收购技术初创公司。

### 6.2 人才流动与社区生态
- **学术→产业**：FMTI 核心作者组（Stanford CRFM）成员进入合规创业/大厂治理团队 > 待核实。
- **开源社区**：Garak (GitHub ⭐ > 待核实)、AI Verify (开源版)、Model Cards Toolkit、Fairlearn/AIF360 (LF AI 孵化) 活跃度、贡献者结构 > 待核实。
- **标准制定参与度**：中国企业/机构在 ISO/IEC JTC 1/SC 42、IEEE SA、CEN-CENELEC JTC 21 中的提案数、编辑席位 > 待核实。

### 6.3 生态格局判断
- **现状**：大厂自建合规栈（Google Model Cards、Microsoft Fairlearn/Responsible AI Dashboard、IBM AIF360/watsonx.governance）、专业合规厂商切入垂直细分、开源工具链碎片化共存。
- **趋势**：向“标准化证据层 + 插件化检测器 + 统一报告层”三层架构收敛，**G1 缺口（机器可读证据标准）率先被填平的一方将占据生态主导位** [10]。

---

## 7. 信号与预测（Signals & Forecast）

| 信号 | 来源 | 可证伪假设（6-18 个月） | 置信度 | 不确定性标注 |
|------|------|--------------------------|--------|--------------|
| **S1**：EU AI Act 高风险合规截止日 (2026-08) 临近，合规工具链采购激增 | [1][2][3] 法条时间表 | **H1**：到 2026-06，至少 3 家主流合规 SaaS 公开“EU AI Act 合规认证/审计报告模板”并有付费客户案例 | 较大概率 | 依赖执法力度与指南发布进度 |
| **S2**：FMTI 透明度持续下降，监管转向强制披露 | [4] FMTI 2025 -18 分 | **H2**：2026 年底前，EU/US/中国至少一司法管辖区出台“训练数据/算力/事件登记强制披露”硬性规则 | 推测 | 立法周期不确定 |
| **S3**：ISO/IEC 42001 认证数量指数级增长 | > 待核实 | **H3**：2026-12 前，全球 ISO 42001 有效证书数突破 500 张（2024 约 50 张） | 推测 | 认证机构扩容速度未知 |
| **S4**：红队基准统一化（MLCommons/NIST AISI/EU AI Office 联合） | [5][6] 碎片化基准 | **H4**：2026 年内发布“统一红队基准套件 v1.0”，覆盖文本/图像/多模态/工具调用攻击面 | 推测 | 多方协调难度大 |
| **S5**：中国标准体系批量发布（TC260/TC28/TC590） | > 待核实 | **H5**：2026 下半年，至少 10 项 AI 安全/治理国家标准/行业标准发布实施，形成本土合规工具链选型“白名单” | 推测 | 标准审批节奏不确定 |
| **S6**：机器可读合规证据元模型进入标准化立项 | [10] 指出缺口 | **H6**：ISO/IEC JTC 1/SC 42 或 CEN-CENELEC JTC 21 在 2026 启动“AI Compliance Evidence Metamodel”工作项 (WI) | 推测 | 标准化流程周期长 |

> **预测纪律**：以上假设均为**可证伪陈述**（给定时间点、可观测指标、阈值）。若到期未发生，即判定假设不成立。所有预测均标注 `[P]` 与不确定性档位。

---

## 经典与奠基性工作（Classic & Foundational Works）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| EU High-Level Expert Group on AI: Ethics Guidelines for Trustworthy AI | 2019 | EU HLEG | > 待核实 | 官方专家组报告 | 高 | ★★★★★ | https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai | 奠定“可信 AI”七大要求，后续 EU AI Act 立法基石 |
| OECD AI Principles | 2019 (更新 2024) | OECD | > 待核实 | 政府间组织共识 | 高 | ★★★★★ | https://oecd.ai/en/ai-principles | 首个政府间 AI 原则，被 G20 采纳，影响全球立法词汇 |
| NIST AI Risk Management Framework (AI RMF 1.0) | 2023-01 | NIST | > 待核实 | 美国联邦标准机构 | 高 | ★★★★★ | https://www.nist.gov/itl/ai-risk-management-framework | 自愿框架，成美联邦采购/州立法/行业自律通用语言 |
| 中国新一代人工智能治理原则 | 2019 | 国家新一代 AI 治理专委会 | > 待核实 | 国家级专委会 | 高 | ★★★★★ | http://www.most.gov.cn/kjbgz/201906/t20190617_147107.html | 中国 AI 治理顶层设计，后续框架/标准/立法依据 |
| UNESCO Recommendation on the Ethics of AI | 2021 | UNESCO | > 待核实 | 联合国教科文组织 | 中高 | ★★★★☆ | https://unesdoc.unesco.org/ark:/48223/pf0000377897 | 首个全球性 AI 伦理规范文书，193 成员国通过 |
| ISO/IEC 42001:2023 AI Management System | 2023 | ISO/IEC JTC 1/SC 42 | > 待核实 | 国际标准 | 高 | ★★★★★ | https://www.iso.org/standard/81230.html | 首个可认证 AI 管理体系标准，合规工程化锚点 |
| IEEE 7000-2021 / 7001-2021 / 2857-2023 | 2021-2023 | IEEE SA | > 待核实 | 行业标准 | 中高 | ★★★★☆ | https://standards.ieee.org/ | 伦理设计透明度/自主系统/数据隐私工程标准族 |

> **注**：上表经典文件链接为官方发布页，**证据集 [4]-[16] 未直接覆盖**，标注 `> 待核实`；实际引用时请以官方版本为准。

---

## 开源项目与工程工具链（Open-Source Projects & Toolchains）

| 名称 | 最新版本/日期 | 维护机构 | GitHub Stars | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|---------------|----------|--------------|------|--------|--------|------|------|
| AI Verify (Open Source) | > 待核实 | IMDA (Singapore) | > 待核实 | 政府主导 | 中 | ★★★★☆ | https://github.com/IMDA-SG/AI-Verify | 新加坡 AI 治理测试框架，含技术测试与过程检查 |
| Model Cards Toolkit | > 待核实 | Google | > 待核实 | 大厂开源 | 中高 | ★★★★☆ | https://github.com/tensorflow/model-card-toolkit | 模型卡标准化生成工具，支持 HTML/Markdown/JSON |
| Fairlearn | > 待核实 | Microsoft / LF AI | > 待核实 | 大厂/基金会 | 高 | ★★★★★ | https://github.com/fairlearn/fairlearn | 公平性评估与缓解算法库，sklearn 风格 API |
| AIF360 | > 待核实 | IBM / LF AI | > 待核实 | 大厂/基金会 | 高 | ★★★★★ | https://github.com/Trusted-AI/AIF360 | 综合偏见检测/缓解/解释工具包，Python/R |
| Garak | > 待核实 | NVIDIA / 社区 | > 待核实 | 大厂红队工具 | 高 | ★★★★★ | https://github.com/leondz/garak | LLM 红队/脆弱性扫描框架，插件化攻击模块 |
| PromptFoo | > 待核实 | PromptFoo Inc. | > 待核实 | 创业公司开源 | 中高 | ★★★★☆ | https://github.com/promptfoo/promptfoo | 提示词/模型/红队自动化评测 CLI 与 CI 集成 |
| OpenAI Evals | > 待核实 | OpenAI | > 待核实 | 头部模型厂商 | 中 | ★★★★☆ | https://github.com/openai/evals | 基准评测框架，含注册表与运行器 |
| NIST Dioptra | > 待核实 | NIST | > 待核实 | 国家标准机构 | 中 | ★★★★☆ | https://github.com/usnistgov/dioptra | 可复现 ML 评测平台，支持对抗/鲁棒/公平测试 |
| EU AI Act Conformity Assessment Tools | > 待核实 | EU 委员会/成员国 | > 待核实 | 官方/半官方 | 中 | ★★★☆☆ | > 待核实 | 合格评定工具原型，尚无统一官方仓库 |

> **关键缺口**：表中**版本号、Stars、最近提交、生产部署案例**均标注 `> 待核实`，因证据集 [4]-[16] 无直接覆盖。工程选型前务必访问官方仓库核实。

---

## 数据集与评测基准（Datasets & Benchmarks）

| 名称 | 年份 | 机构/作者 | 规模/任务 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|-----------|------|------|--------|--------|------|------|
| EU AI Act Q&A Benchmark | 2026 | regenold / 学术团队 | 110 开放式法条问答 | 新 | 预印本 [1] | 中 | ★★★★☆ | [1] | 首个法条级合规 QA 基准，评估 LLM 法务能力 |
| Foundation Model Transparency Index (FMTI) 2025 | 2025 | Stanford CRFM 等 | 20 家厂商 × 100 指标 | 高 | 预印本 [4] | 高 | ★★★★★ | [4] | 头部基础模型透明度年度基线，第三版 |
| NTIRE 2026 AI-Generated Image Detection | 2026 | NTIRE/CVPR | 野外分布真/生成图像 | 新 | 顶会 Workshop [5] | 中高 | ★★★★☆ | [5] | 鲁棒生成图像检测基准，推动水印/指纹技术 |
| KInIT AI-Generated Text Detection | 2025 | KInIT | 二分类/多分类文本检测 | 新 | 预印本 [6] | 中 | ★★★☆☆ | [6] | 鲁棒微调 LLM 检测器，代码开源 |
| Singapore Consensus on AI Safety Priorities | 2025 | 多方会议 | 研究优先级共识文档 | 新 | 会议共识 [9] | 中 | ★★★☆☆ | [9] | 非数据集，但为评测范围提供顶层信号 |
| Making AI Compliance Evidence Machine-Readable (Case Corpus) | 2026 | 学术团队 | 法条-证据映射案例 | 新 | 预印本 [10] | 中 | ★★★★☆ | [10] | 论文附带的法条到机器可读证据的示例语料 |

> **注意**：除 FMTI 2025 [4] 外，其余基准均为 2025-2026 新增，**历史基准（如 AI Ethics Datasets、RealToxicityPrompts、HellaSwag 等）未在证据集覆盖**，需补充检索。

---

## 参考来源（可直接复用）
[1] Are LLM Assistants Regulatory Ready? Answers from regenold's 2026 EU AI Act Q&A Challenge — http://arxiv.org/abs/2611.04546v1
[2] Internal Deployment in the AI Act — http://arxiv.org/abs/2512.05742v4
[3] Robustness and Cybersecurity in the EU Artificial Intelligence Act — http://arxiv.org/abs/2502.16184v4
[4] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[5] NTIRE 2026 Challenge on Robust AI-Generated Image Detection in the Wild — http://arxiv.org/abs/2604.11487v1
[6] mdok of KInIT: Robustly Fine-tuned LLM for Binary and Multiclass AI-Generated Text Detection — http://arxiv.org/abs/2506.01702v2
[7] Ethics and EU AI Act in Cases of Work Disability Risk and Alzheimer's Disease Risk Prediction — http://arxiv.org/abs/2607.05402v1
[8] The Case for ESM3 as a General-Purpose AI Model with Systemic Risk Under the EU AI Act — http://arxiv.org/abs/2605.01611v1
[9] The Singapore Consensus on Global AI Safety Research Priorities — http://arxiv.org/abs/2506.20702v2
[10] Making AI Compliance Evidence Machine-Readable — http://arxiv.org/abs/2604.13767v1
[11] NTU-NPU System for Voice Privacy 2024 Challenge — http://arxiv.org/abs/2410.02371v1
[12] Faith in AI can narrow the futures individuals consider — http://arxiv.org/abs/2603.28944v2
[13] Competing Visions of Ethical AI: A Case Study of OpenAI — http://arxiv.org/abs/2601.16513v1
[14] AI Exposure and the Changing Responsibilities in Job Postings — http://arxiv.org/abs/2611.09870v1
[15] Towards trustworthy agentic AI: a comprehensive survey of safety, robustness, privacy, and system security — http://arxiv.org/abs/2605.23989v1
[16] Actionable Guidance for High-Consequence AI Risk Management: Towards Standards Addressing AI Catastrophic Risks — http://arxiv.org/abs/2206.08966v3

---

*Generated by research-bot · topic=`ai-治理与监管政策法规与标准` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=32 · duration=759s · 2026-12-17T02:59:57+00:00*
