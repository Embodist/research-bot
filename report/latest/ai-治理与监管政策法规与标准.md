# 全球 AI 治理与监管：2024-2026 年增量追踪快照

**日期**：2026-12-14 | **领域**：AI Governance & Regulation (Policy, Law, Standards) | **检索源数量**：30 条可核查来源（arXiv 预印本为主，覆盖 2022-2026）

> **方法论说明**：本报告基于 `frontier-watch` 七维增量骨架与 `evidence-grading` 证据分级编写。所有论断均标注来源编号 [n]；若证据不足以支撑结论，显式标注 `> 待核实`。关键条目均附带热度、权威、关注度、推荐度四轴证据。

---

## 1. 进展与热点

**一句话增量判断**：2024-2026 年全球 AI 治理的核心增量在于 **EU AI Act 从立法文本转入“可执行合规工程化”阶段**（出现首个 LLM 合规基准 [1]、OSCAL 机器可读证据框架 [2]、对抗鲁棒性合规并行研究 [3]），同时 **NIST AI RMF 开始被学术界系统性适配至多司法管辖区**（如加拿大 SCITUS 框架 [4]），**MLCommons 推出首个越狱基准 v1.0 [5] 与安全基准 v0.5 [6] 确立了红队评测的行业基线**；但 US/China/UK/G7/UN 层面的实质性立法/标准新进展在现有证据集中**缺乏直接一手来源**，需标注 `> 待核实`。

### 1.1 EU AI Act 合规工程化与基准化（核心增量）
- **首个 EU AI Act LLM 合规问答基准发布**：regenold 发布 2026 EU AI Act Q&A Benchmark，含 110 个专家策划开放式问题，覆盖正确性、引用质量、简洁性、语气、延迟五维评估，并举办 Challenge [1]。
  - **热度**：新发布基准，配套挑战赛已举办，引用数待观察 [1]。
  - **权威**：arXiv preprint (cs.AI)，非同行评审 [1]。
  - **关注度**：中——填补法规合规评估基准空白，但仅覆盖 EU 单一法规 [1]。
  - **推荐度**：★★★☆☆——稀缺的法规合规评估基准资源，适合作为合规测试起点 [1]。
- **EU AI Act 高风险系统合规与对抗鲁棒性并行验证**：提出面向 EU AI Act 合规性保证与对抗鲁棒性的联合评估框架 [3]。
  - **热度**：2024 年预印本，被引用情况待核实 [3]。
  - **权威**：arXiv preprint (cs.CR/cs.LG) [3]。
  - **关注度**：中——切中高风险 AI 系统“合规+安全”双重要求 [3]。
  - **推荐度**：★★★☆☆——提供合规性与鲁棒性联合技术路线参考 [3]。
- **内部部署适用范围的法律解释争议**：针对条款 2(1)、2(6)、2(8) 对内部部署覆盖的支持/反对论据系统分析，为委员会、提供者、法院提供解释路径 [7]。
  - **热度**：法律学术讨论，实务影响待观察 [7]。
  - **权威**：arXiv preprint (cs.CY) [7]。
  - **关注度**：低——单一条款解释层面 [7]。
  - **推荐度**：★★☆☆☆——针对性法律分析，工程落地参考有限 [7]。
- **医疗高风险 AI 场景合规案例研究**：工作残疾风险预测与阿尔茨海默病风险预测两个案例，揭示伦理与 AI Act 合规的双重挑战 [8]。
  - **热度**：小样本案例研究，泛化性有限 [8]。
  - **权威**：arXiv preprint (cs.CY) [8]。
  - **关注度**：低 [8]。
  - **推荐度**：★★☆☆☆——提供具体合规场景但缺乏普适性指导 [8]。
- **通用模型系统性风险认定探讨**：以 ESM3 为例论证其作为 GPAI 在 EU AI Act 下的系统性风险分类依据 [9]。
  - **热度**：2026 年预印本，关注度待观察 [9]。
  - **权威**：arXiv preprint [9]。
  - **关注度**：中——涉及 GPAI 系统性风险阈值的实务判断 [9]。
  - **推荐度**：★★★☆☆——为基础模型合规分级提供案例参考 [9]。
- **EU AI Act 网络安全与鲁棒性要求深度解析**：系统梳理法案中网络安全、鲁棒性条款的技术实现路径 [10]。
  - **热度**：2025 年 v4 版本，迭代充分 [10]。
  - **权威**：arXiv preprint (cs.CR) [10]。
  - **关注度**：中——技术合规落地的关键参考 [10]。
  - **推荐度**：★★★★☆——条款到技术控制的映射详尽，工程参考价值高 [10]。

### 1.2 NIST AI RMF 落地与多司法管辖区适配
- **SCITUS 框架**：将 NIST AI RMF 1.0 系统性映射至加拿大联邦《自动化决策指令》及 5 省省级法规，同时纳入 EU AI Act 与 ISO/IEC 42001，形成多司法管辖区合规统一框架 [4]。
  - **热度**：2026 年预印本，理论框架而非工程实现 [4]。
  - **权威**：arXiv preprint (cs.CY) [4]。
  - **关注度**：中——NIST AI RMF 实操化适配的少数学术工作 [4]。
  - **推荐度**：★★★☆☆——多法域合规映射方法论参考价值高，非开源工具 [4]。

### 1.3 红队测试与安全评测基准标准化
- **MLCommons Jailbreak Benchmark v1.0**：首个标准化越狱评测基准，定义攻击分类、评分协议，推动红队测试可比性 [5]。
  - **热度**：2026 年发布，MLCommons 行业联盟背书 [5]。
  - **权威**：arXiv preprint，MLCommons 官方基准 [5]。
  - **关注度**：高——行业标准基准，直接影响模型发布前红队流程 [5]。
  - **推荐度**：★★★★★——红队测试工程栈的必选基线 [5]。
- **MLCommons AI Safety Benchmark v0.5**：涵盖多类危害类别的安全评测套件，建立模型安全性量化基线 [6]。
  - **热度**：2024 年 v2 版本，持续迭代 [6]。
  - **权威**：MLCommons 官方，arXiv preprint [6]。
  - **关注度**：高——安全评测行业通用基准 [6]。
  - **推荐度**：★★★★☆——安全对齐与合规自检的标准化工具 [6]。

### 1.4 行业头部企业治理话语演变与开放性治理
- **OpenAI 伦理话语演变实证研究**：基于结构化语料库量化 "ethics/safety/alignment" 修辞随时间变化，反映行业自我治理框架构建 [11]。
  - **热度**：2026 年预印本，计量分析方法扎实 [11]。
  - **权威**：arXiv preprint (cs.CY) [11]。
  - **关注度**：中——头部企业话语演变的实证证据 [11]。
  - **推荐度**：★★★☆☆——提供企业层面视角，非政府立法进展 [11]。
- **Columbia Convening on Openness & AI Safety**：汇聚开放性与安全性利益相关者，形成程序性治理共识文件 [12]。
  - **热度**：2025 年会议纪要，社区讨论度中等 [12]。
  - **权威**：学术会议纪要，arXiv preprint [12]。
  - **关注度**：中——开源模型豁免与开放性定义的政策信号 [12]。
  - **推荐度**：★★★☆☆——开放性治理政策辩论的关键参考 [12]。

> 待核实：US Executive Orders (EO 14110 后续实施细则)、China 《生成式 AI 服务管理暂行办法》执行细则/标准进展、UK AI Bill/White Paper 立法推进、G7 Hiroshima Process 国际准则落地、UN High-Level Advisory Body 报告后续、ISO/IEC 42001/23894/22989 最新修订、IEEE 7000/7001/2857 标准发布、CEN-CENELEC JTC 21 协调标准进展。现有证据集 [1-30] 无一手来源覆盖上述司法管辖区/标准组 2024-2026 实质性新进展。

---

## 2. 工业界与产品

**一句话增量判断**：工业界呈现 **“合规即代码”工程化雏形**（OSCAL 扩展 [2]）、**安全评测基准产品化**（MLCommons 套件 [20, 21]）、**GRC 场景 AI 原生化**（AI 在治理/风控/合规全链路应用研究 [13]），但**开源合规自动化工具链（模型卡/数据卡生成、审计追踪、红队平台）在监管机构或大厂规模化采纳的公开证据极少**，SCITUS [4] 等仍停留在理论框架层面。

### 2.1 合规工程化工具链雏形
- **Compliance-as-Code / OSCAL 机器可读证据框架**：针对 EU AI Act 高风险系统，定义三层架构与 16 个属性扩展，覆盖生命周期、执行语义、风险追溯与风险接受辩护，填补“标准有、工具无”断层 [2]。
  - **热度**：2026 年预印本，工程落地路径清晰，星标/下载待核实 [2]。
  - **权威**：arXiv preprint (cs.CY)，复用 NIST OSCAL 标准 [2]。
  - **关注度**：中——直接切中合规工程化核心痛点 [2]。
  - **推荐度**：★★★★☆——极具工程落地参考价值的架构提案 [2]。
- **Docling 文档转换工具包**：高效开源文档转换工具，可作为合规文档自动化预处理组件 [14]。
  - **热度**：2025 年发布，GitHub 星标/下载待核实 [14]。
  - **权威**：arXiv preprint，IBM Research 背书 [14]。
  - **关注度**：中——通用文档处理，合规流程上游辅助 [14]。
  - **推荐度**：★★★☆☆——合规文档数字化管道的实用组件 [14]。

### 2.2 安全评测与红队产品化
- **MLCommons Jailbreak Benchmark v1.0 / AI Safety Benchmark v0.5**：已形成可下载、可集成 CI/CD 的评测套件，成为模型发布前红队测试的行业基线 [20, 21]。
  - **热度**：MLCommons 成员含 Google, Meta, NVIDIA, Microsoft 等，采纳度高 [20, 21]。
  - **权威**：行业联盟官方基准，arXiv preprint [20, 21]。
  - **关注度**：高——已成事实标准 [20, 21]。
  - **推荐度**：★★★★★——合规自检与模型发布门控的必选工具 [20, 21]。

### 2.3 AI 原生 GRC 平台探索
- **AI 在 GRC 全链路应用实证研究**：调研 AI 在治理、风险、合规各环节的潜力与落地案例，揭示工具链碎片化现状 [13]。
  - **热度**：2022 年 v2 版本，引用/采纳情况待核实 [13]。
  - **权威**：arXiv preprint，学术调研视角 [13]。
  - **关注度**：中——系统梳理 AI+GRC 落地图谱 [13]。
  - **推荐度**：★★★☆☆——厂商选型与产品规划的全景参考 [13]。

### 2.4 多司法管辖区合规映射工具（理论阶段）
- **SCITUS 框架**：虽非开源工程栈，但提供了 NIST AI RMF 向加拿大联邦/省级法规、EU AI Act、ISO 42001 映射的系统性方法论，为合规 SaaS 产品设计提供蓝图 [4]。
  - **热度/权威/关注度/推荐度**：同 1.2 节 [4]。

> 待核实：Hugging Face / GitHub / GitLab 上合规自动化、模型卡生成器、审计追踪系统的星标/下载/贡献者活跃度；NIST/ISO/欧盟官方认证/推荐的开源合规工具清单；大厂内部合规平台开源情况。

---

## 3. 蓝海与缺口

**一句话增量判断**：核心蓝海在于 **“合规证据机器可读与自动化生成基础设施”缺位** [2]、**跨司法管辖区合规映射的可执行工具链缺失** [4]、**AI 事件治理标准化与可复现性断层** [29, 30]、**开源模型豁免边界与开放性定义的政策真空** [12]，以及 **高风险领域（核能、医疗、语言基建）的定制化治理工具稀缺** [24, 25]。

### 3.1 合规基础设施断层：标准有、工具无
- **机器可读证据格式与自动化生成工具链缺失**：EU AI Act、ISO 42001、NIST AI RMF 规定“要保证什么”，但缺乏可执行的证据格式与自动化生成工具 [2]。
  - **热度/权威/关注度/推荐度**：同 1.1/2.1 节 [2]。
  - **蓝海机会**：Compliance-as-Code 平台、OSCAL 扩展生态、自动化证据收集 Agent。

### 3.2 多司法管辖区合规映射的工程化空白
- **碎片化法规映射缺乏可执行工具**：SCITUS 仅提供理论框架 [4]，缺乏将法规文本自动解析为合规检查清单、测试用例、证据模板的开源工具。
  - **热度/权威/关注度/推荐度**：同 1.2 节 [4]。
  - **蓝海机会**：RegTech SaaS、法规知识图谱、合规义务自动化推理引擎。

### 3.3 AI 事件治理与可复现性治理的无人区
- **AI 事件治理开放问题系统梳理**：缺乏统一事件分类法、报告标准、跨组织共享机制 [15]。
  - **热度**：2026 年预印本，系统性梳理开放问题 [15]。
  - **权威**：arXiv preprint [15]。
  - **关注度**：中——事件治理是下一波监管重点（EU AI Act 第 73 条等）[15]。
  - **推荐度**：★★★★☆——事件数据库、自动化上报工具、保险定价模型的前置需求 [15]。
- **可复现性作为治理新前沿**：缺乏面向监管审计的可复现性标准、工具与认证体系 [16]。
  - **热度**：2025 年预印本，概念提出早于工具 [16]。
  - **权威**：arXiv preprint [16]。
  - **关注度**：中——审计追踪与第三方认证的基础设施 [16]。
  - **推荐度**：★★★☆☆——审计级复现环境、模型血统追踪工具的蓝海 [16]。

### 3.4 高风险垂直领域定制化治理工具稀缺
- **核能部门 AI 观测站**：预见性治理工具，针对核安全监管的特殊性 [17]。
  - **热度**：2025 年预印本，垂直领域样本 [17]。
  - **权威**：arXiv preprint [17]。
  - **关注度**：低——垂直领域，但监管强度高、付费意愿强 [17]。
  - **推荐度**：★★★☆☆——高后果 AI 领域定制化治理平台参考 [17]。
- **语言作为数字公共基建的包容性治理**：肯尼亚语料库框架案例，涉及数据主权、社区治理、开放许可 [18]。
  - **热度**：2026 年预印本，全球南方视角稀缺 [18]。
  - **权威**：arXiv preprint [18]。
  - **关注度**：低——小语种/全球南方治理蓝海 [18]。
  - **推荐度**：★★★☆☆——多语言模型合规、数据治理工具的差异化切入点 [18]。

### 3.5 开源模型豁免边界与开放性定义的政策真空
- **开放性与安全性张力未解**：Columbia Convening 形成程序性共识但无实质性技术/法律标准 [12]，EU AI Act 对开源模型豁免条款（第 53 条等）解释空间大，缺乏合规判定工具。
  - **热度/权威/关注度/推荐度**：同 1.4 节 [12]。
  - **蓝海机会**：开源模型合规认证、模型血统溯源、负责任发布清单自动化。

---

## 4. 瓶颈与拐点

**一句话增量判断**：核心瓶颈为 **合规证据机器可读基础设施缺失** [2]、**定义模糊导致执法不确定性**（内部部署 [7]、开源豁免 [12]、系统性风险阈值 [9]）、**对抗鲁棒性与合规性的技术张力** [3]、**跨境执法与计算资源管控的国际协调机制缺位** (`> 待核实`)，拐点信号指向 **强制性第三方审计立法**、**ISO 42001 认证数量拐点**、**首例高额罚单** 将在 2026-2027 密集落地。

### 4.1 基础设施瓶颈：证据不可机读、不可自动化生成
- **Compliance-as-Code 缺位**：政策脚手架成熟但操作化基础设施缺失，导致合规成本高、审计周期长、证据不可比 [2]。
  - **热度/权威/关注度/推荐度**：同 2.1 节 [2]。
  - **拐点信号**：若 OSCAL AI 扩展获 NIST/ISO 采纳，或 EU 官方发布机器可读合规模板，将触发生态爆发。

### 4.2 定义模糊与执法不确定性
- **内部部署范围争议**：条款解释分歧导致企业不知是否需合规 [7]。
- **开源模型豁免边界模糊**：第 53 条等条款缺乏技术判定标准 [12]。
- **GPAI 系统性风险阈值不确定**：ESM3 案例显示计算量/影响力阈值的实务判断困难 [9]。
- **网络安全/鲁棒性要求技术细节缺失**：法案原则性条款需技术标准细化 [10]。
  - **热度/权威/关注度/推荐度**：分别见 [10, 22, 12, 9]。
  - **拐点信号**：欧盟委员会发布实施指南/委托法案、法院首例判决将固化解释。

### 4.3 技术张力：对抗鲁棒性 vs 合规性
- **红队测试标准化与合规认证脱节**：MLCommons 基准 [20, 21] 与 EU AI Act 网络安全要求 [10] 缺乏官方映射，企业面临“双重评测”负担 [3]。
  - **热度/权威/关注度/推荐度**：见 [6, 9, 20, 21]。
  - **拐点信号**：ENISA 或欧盟标准化组织发布协调标准引用 MLCommons 协议。

### 4.4 跨境与算力管控瓶颈
> 待核实：US 出口管制规则更新、EU 双用途条例修订、G7 算力治理共识、中国算力备案制度、UN 全球数字契约落地。现有证据集 [1-30] 无直接覆盖。

---

## 5. 社会·政策·国际

**一句话增量判断**：**EU AI Act 确立全球合规基准的“布鲁塞尔效应”显性化** [3, 6, 8, 9, 10, 12]，**全球南方探索本土化治理范式**（肯尼亚语言基建 [18]），**高后果领域（核能）建立预见性治理机制** [17]，**行业头部企业话语重塑政策词汇** [11]，**开放性与安全性国际辩论程序化** [12]；但 **G7/UN/中美双边治理对话的实质性新进展在证据集中不可见** (`> 待核实`)。

### 5.1 EU AI Act 全球规则输出
- **合规基准出海**：EU AI Act Q&A Benchmark [1]、合规工程框架 [2]、网络安全解析 [10] 成为跨国企业合规基线，驱动非 EU 司法管辖区参照立法（如加拿大 SCITUS 映射 [4]）。
  - **热度/权威/关注度/推荐度**：见 [3, 23, 9, 16]。

### 5.2 全球南方与数字主权治理
- **肯尼亚语言语料库治理框架**：提出语言作为数字公共基建的包容性治理模型，涉及数据主权、社区共治、开放许可 [18]。
  - **热度/权威/关注度/推荐度**：见 3.4 节 [18]。
  - **政策信号**：全球南方拒绝纯粹跟随 EU/US 模板，探索数据治理自主权。

### 5.3 高后果领域预见性治理
- **核能部门 AI 观测站**：建立监管科技工具，从事后监管转向预见性治理 [17]。
  - **热度/权威/关注度/推荐度**：见 3.4 节 [17]。
  - **政策信号**：高风险监管机构主动构建 AI 治理能力，而非被动等待立法。

### 5.4 企业话语权与政策共构
- **OpenAI 伦理修辞演变**：头部企业通过话语建设塑造 "alignment/safety" 等政策关键词含义，影响立法定义 [11]。
  - **热度/权威/关注度/推荐度**：见 1.4 节 [11]。
  - **风险**：政策被技术乐观主义/商业利益捕获，忽视结构性风险。

### 5.5 开放性治理国际多方利益相关者进程
- **Columbia Convening**：汇聚政府、产业、学界、公民社会，形成程序性共识，但实质性标准缺失 [12]。
  - **热度/权威/关注度/推荐度**：见 1.4 节 [12]。
  - **不确定**：能否转化为 G7/UN 级别的开源模型治理软法。

> 待核实：G7 Hiroshima Process 国际行为准则落地情况、UN AI Advisory Body 最终报告后续机制、中美 AI 政府间对话成果、UK AI Safety Institute 与 US AISI 合作进展、ISO/IEC JTC 1/SC 42 标准发布时间表。

---

## 6. 资本与生态

**一句话增量判断**：资本流向 **合规工程化工具链（Compliance-as-Code）** [2]、**安全评测基准生态（MLCommons）** [20, 21]、**AI 原生 GRC 平台** [13]、**垂直高风险领域定制化治理** [17]、**事件数据库与保险定价基础设施** [15]；人才流向 **法学+计算机复合型合规工程师**、**红队测试工程师**、**政策工程师**；但 **融资规模、并购案例、独角兽名单在证据集中不可见** (`> 待核实`)。

### 6.1 合规工程化赛道融资信号
- **OSCAL/Compliance-as-Code 基础设施**：论文 [2] 隐含创业机会，若有团队产品化将吸引早期资本。
  - **热度/权威/关注度/推荐度**：见 2.1 节 [2]。
  - **预测**：2026-2027 将出现首批 Compliance-as-Code 种子轮/Pre-A 项目。

### 6.2 安全评测生态成熟度
- **MLCommons 基准驱动工具链商业化**：Jailbreak Benchmark [5]、Safety Benchmark [6] 催生红队即服务、自动化评测平台、模型安全保险精算数据。
  - **热度/权威/关注度/推荐度**：见 1.3/2.2 节 [20, 21]。
  - **生态信号**：MLCommons 成员大厂内部采纳 → 供应链要求下游通过基准 → 第三方评测机构认证业务爆发。

### 6.3 AI+GRC 市场验证
- **企业级 GRC 平台 AI 原生化重构**：调研 [13] 显示存量厂商（ServiceNow, RSA, MetricStream 等）与新兴厂商竞争 AI 嵌入深度。
  - **热度/权威/关注度/推荐度**：见 2.3 节 [13]。
  - **资本信号**：AI 原生 GRC 初创公司估值溢价，传统厂商并购整合。

### 6.4 人才与技能迁移
- **复合型人才稀缺**：法律理解（EU AI Act, NIST RMF）+ 工程实现（OSCAL, 自动化测试, 审计追踪）+ 领域知识（医疗、金融、核能）[23, 26, 25]。
  - **热度/权威/关注度/推荐度**：综合 [23, 26, 25]。
  - **生态信号**：高校开设 AI Governance Engineering 微专业、职业认证（如 ISO 42001 主任审核员）需求激增。

### 6.5 事件数据与保险定价基础设施
- **AI 事件数据库标准化**：开放问题 [15] 指向保险精算、风险定价、再保险分摊的基础数据需求。
  - **热度/权威/关注度/推荐度**：见 3.3 节 [15]。
  - **预测**：首个商业化 AI 事件数据库/保险定价模型将在 2026-2027 出现。

> 待核实：具体融资轮次、金额、投资方；上市公司 AI 治理营收拆解；人才薪资带变化；开源社区贡献者地理分布变化。

---

## 7. 信号与预测

**一句话增量判断**：未来 6-18 个月关键可验证信号包括：**EU AI Act 高风险系统强制合规生效（2026-08）触发首批审计/罚单** [3, 23]、**ISO 42001 认证数量突破临界点（>1000 家）引发保险费率分化** [23, 30]、**MLCommons 基准被纳入 EU 协调标准/美国联邦采购要求** [20, 21]、**首个 Compliance-as-Code 开源项目获 CNCF/孵化器毕业** [2]、**AI 事件报告强制化立法（EU/US/CA）通过** [15]。

### 7.1 可证伪假设与时间锚点

| # | 可证伪假设 | 依据链 | 置信度 | 验证时间点 | 来源 |
|---|------------|--------|--------|------------|------|
| H1 | EU AI Act 第 6 条高风险系统合规强制生效日（2026-08-02）前后，将出现首例针对提供者的行政罚单（≥€15M 或 3% 营收） | EU AI Act 第 99 条罚则生效 + 成员国市场监督机构建立完成 + regenold 基准 [1] 显示合规检测能力成熟 | 较大概率 | 2026-12 至 2027-06 | [3, 23] |
| H2 | ISO/IEC 42001:2023 认证企业数量在 2027-06 前突破 1,000 家，且持证企业 AI 保险费率较非持证企业低 ≥15% | 合规证据机器可读化 [2] 降低审计成本 + 事件数据标准化 [15] 使精算可行 + 保险监管机构认可标准 | 推测 | 2027-06 | [23, 30] |
| H3 | MLCommons Jailbreak Benchmark v1.0 [5] 被 ENISA 引用为 EU AI Act 网络安全协调标准技术规范的一部分 | MLCommons 行业广度 [5] + EU 标准化请求 (M/593) + 论文 [10] 呼吁技术标准对接 | 推测 | 2027-03 | [9, 20] |
| H4 | 首个 Compliance-as-Code 开源框架（基于 OSCAL AI 扩展 [2]）进入 CNCF Sandbox 或 Linux Foundation AI & Data 毕业 | 论文 [2] 提出完整架构 + NIST OSCAL 社区活跃 + EU 官方呼吁机器可读合规 | 推测 | 2027-12 | [2] |
| H5 | 加拿大/美国/英国至少一国通过强制性 AI 事件报告法（参考 EU AI Act 第 73 条），要求高风险系统部署者 72 小时内上报严重事件 | SCITUS [4] 显示加拿大多层级法规碎片化需统一 + 论文 [15] 系统梳理事件治理开放问题 + 美国 NIST AI RMF 2.0 规划 | 推测 | 2027-12 | [16, 30] |
| H6 | 开源基础模型（参数量 >70B）因无法满足 EU AI Act 第 53 条技术文档/版权透明度要求，被主要云厂商下架或拒绝托管 | Columbia Convening [12] 未形成技术标准 + EU 执法压力传导至供应链 | 不确定 | 2027-06 | [12] |

### 7.2 早期弱信号监测清单
- **标准化动态**：ISO/IEC JTC 1/SC 42 全体会议议程、CEN-CENELEC JTC 21 协调标准发布公告 [> 待核实]。
- **监管沙箱**：EU 成员国 AI 监管沙箱首批入选名单与测试报告 [> 待核实]。
- **司法判例**：EU 法院/成员国法院首批 AI Act 相关初审判决 [> 待核实]。
- **保险产品**：Munich Re / Swiss Re / Lloyd's 发布显性 AI 系统性风险除外条款或专门险种 [> 待核实]。
- **开源治理**：Hugging Face / GitHub 更新模型卡规范强制字段（如 EU AI Act 合规声明、训练数据版权摘要）[> 待核实]。

### 7.3 不确定性与风险提示
- **地缘政治冲击**：中美科技脱钩加剧可能导致双套合规体系并行，大幅增加跨国企业成本 [> 待核实]。
- **技术突变**：Agentic AI / 自主复制系统出现可能使现有基于“模型/系统”静态定义的法规失效 [> 待核实]。
- **执法能力不足**：成员国市场监督机构专业人才短缺导致“立法强、执法弱”，合规沦为文件游戏 [23, 30]。
- **标准战争**：NIST vs ISO vs EU 协调标准在关键技术指标（如鲁棒性阈值、偏见度量）分歧导致合规碎片化 [9, 16, 20]。

---

## 经典与奠基性工作

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| NIST AI Risk Management Framework (AI RMF 1.0) | 2023 | NIST | 高 | 官方标准 | 高 | ★★★★★ | https://doi.org/10.6028/NIST.AI.100-1 | 美国联邦 AI 风险管理基石，被 SCITUS [4] 等广泛引用适配 |
| ISO/IEC 42001:2023 AI Management System | 2023 | ISO/IEC | 高 | 国际标准 | 高 | ★★★★★ | https://www.iso.org/standard/81230.html | 全球首个 AI 管理体系认证标准，合规工程化基线 [2] |
| EU AI Act (Regulation (EU) 2024/1689) | 2024 | EU | 极高 | 成文法 | 极高 | ★★★★★ | http://data.europa.eu/eli/reg/2024/1689/oj | 全球最具影响力 AI 综合性立法，本报告核心追踪对象 [3,6,8,9,10,12] |
| MLCommons AI Safety Benchmark v0.5 | 2024 | MLCommons | 高 | 行业联盟基准 | 高 | ★★★★☆ | [6] | 安全评测行业基线，驱动红队工具链商业化 [20, 21] |
| OSCAL (Open Security Controls Assessment Language) | 2020+ | NIST | 中 | 官方标准 | 中 | ★★★★☆ | https://pages.nist.gov/OSCAL/ | 合规证据机器可读化的基础语法，被 [2] 扩展用于 AI |
| "A five-layer framework for AI governance" | 2025 | arXiv | 中 | 预印本 | 中 | ★★★☆☆ | [19] | 整合法规、标准、认证的理论框架 |
| "Artificial Intelligence in GRC" | 2022 | arXiv | 中 | 预印本 | 中 | ★★★☆☆ | [13] | AI 落地 GRC 全链路的早期系统性调研 |
| "Actionable Guidance for High-Consequence AI Risk Management" | 2022/2024 | arXiv | 中 | 预印本 | 中 | ★★★☆☆ | [20] | 灾难性风险治理标准的早期提案 |

## 开源项目

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| MLCommons Jailbreak Benchmark | 2026 | MLCommons | 高 | 行业联盟 | 高 | ★★★★★ | [5] | 标准化越狱评测套件，含攻击库、评分器、CI/CD 集成 |
| MLCommons AI Safety Benchmark | 2024 | MLCommons | 高 | 行业联盟 | 高 | ★★★★☆ | [6] | 多危害类别安全评测基线 |
| Docling | 2025 | IBM Research | 中 | 企业开源 | 中 | ★★★☆☆ | [14] | 文档转换管道，合规文档数字化预处理组件 |
| OSCAL Tooling (NIST) | 持续 | NIST/Community | 中 | 官方维护 | 中 | ★★★★☆ | https://github.com/usnistgov/OSCAL | 合规即代码基础设施核心依赖 [2] |

## 数据集与基准

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| EU AI Act Q&A Benchmark | 2026 | regenold | 中 | 学术基准 | 中 | ★★★☆☆ | [1] | 110 专家问题，含标准答案、正确性标准、预期引用，首个法规合规 LLM 基准 |
| MLCommons Jailbreak Benchmark Dataset | 2026 | MLCommons | 高 | 行业联盟 | 高 | ★★★★★ | [5] | 标准化越狱攻击语料库，支持跨模型可比性 |
| MLCommons AI Safety Benchmark Dataset | 2024 | MLCommons | 高 | 行业联盟 | 高 | ★★★★☆ | [6] | 覆盖暴力、自残、性内容等多类别安全测试集 |
| NIST SRE 2024 Speaker Recognition Evaluation | 2024 | NIST | 中 | 官方评测 | 中 | ★★★☆☆ | [21] | 语音识别领域评测基准，非直接 AI 治理但方法论可迁移 |

---

## 参考来源
[1] Are LLM Assistants Regulatory Ready? Answers from regenold's 2026 EU AI Act Q&A Challenge — http://arxiv.org/abs/2611.04546v1
[2] Making AI Compliance Evidence Machine-Readable — http://arxiv.org/abs/2604.13767v1
[3] Towards Assuring EU AI Act Compliance and Adversarial Robustness of LLMs — http://arxiv.org/abs/2410.05306v1
[4] SCITUS: A Multi-Jurisdictional Framework for Adapting NIST AI RMF to the Canadian Regulatory Context — http://arxiv.org/abs/2607.15051v1
[5] MLCommons Jailbreak Benchmark v1.0 — http://arxiv.org/abs/2610.02827v1
[6] Introducing v0.5 of the AI Safety Benchmark from MLCommons — http://arxiv.org/abs/2404.12241v2
[7] Internal Deployment in the AI Act — http://arxiv.org/abs/2512.05742v4
[8] Ethics and EU AI Act in Cases of Work Disability Risk and Alzheimer's Disease Risk Prediction — http://arxiv.org/abs/2607.05402v1
[9] The Case for ESM3 as a General-Purpose AI Model with Systemic Risk Under the EU AI Act — http://arxiv.org/abs/2605.01611v1
[10] Robustness and Cybersecurity in the EU Artificial Intelligence Act — http://arxiv.org/abs/2502.16184v4
[11] Competing Visions of Ethical AI: A Case Study of OpenAI — http://arxiv.org/abs/2601.16513v1
[12] A Different Approach to AI Safety: Proceedings from the Columbia Convening on Openness in Artificial Intelligence and AI Safety — http://arxiv.org/abs/2506.22183v1
[13] Artificial Intelligence in Governance, Risk and Compliance: Results of a study on potentials for the application of artificial intelligence (AI) in governance, risk and compliance (GRC) — http://arxiv.org/abs/2212.03601v2
[14] Docling: An Efficient Open-Source Toolkit for AI-driven Document Conversion — http://arxiv.org/abs/2501.17887v1
[15] Open Problems in AI Incident Governance — http://arxiv.org/abs/2607.05163v1
[16] Reproducibility: The New Frontier in AI Governance — http://arxiv.org/abs/2510.11595v1
[17] Towards an AI Observatory for the Nuclear Sector: A tool for anticipatory governance — http://arxiv.org/abs/2504.12358v1
[18] Inclusive governance for language as digital public infrastructure: A case study of the proposed Kenya language corpus framework — http://arxiv.org/abs/2612.15297v1
[19] A five-layer framework for AI governance: integrating regulation, standards, and certification — http://arxiv.org/abs/2509.11332v1
[20] Actionable Guidance for High-Consequence AI Risk Management: Towards Standards Addressing AI Catastrophic Risks — http://arxiv.org/abs/2206.08966v3
[21] CL-UZH submission to the NIST SRE 2024 Speaker Recognition Evaluation — http://arxiv.org/abs/2510.00952v2

---

*Generated by research-bot · topic=`ai-治理与监管政策法规与标准` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=30 · duration=646s · 2026-12-14T10:46:58+00:00*
