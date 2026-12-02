# AI 治理与监管（政策、法规与标准）增量快照调研报告

**日期**：2026-12-02 | **领域**：AI Governance & Regulation | **检索源数量**：30 条（其中高度相关 10 条：[1][2][3][4][5][6][7][8][9][10]）

---

## 1. 进展与热点

### 1.1 EU AI Act 关键定义的解释性争议与学理梳理
- **内部部署适用范围**：学界正系统梳理 EU AI Act 第 2 条第 1、6、8 款关于「内部部署」是否纳入监管范围的正反方论据，为欧盟委员会、提供者、部署者及法院提供解释性路径 [2]。该预印本（2025，arXiv cs.CY）属中等关注度，尚待官方指导文件或判例确认 [2]。
- **前沿生物基础模型的 GPAI 归属**：针对 ESM3 等生物基础模型是否落入「带系统性风险的通用 AI 模型（GPAI-SR）」定义，学界因法条措辞模糊提出将其纳入监管义务的建议 [3]。该预印本（2026，arXiv cs.CY）揭示定义外延的灰区，关注度中等 [3]。
- **合规保证与对抗鲁棒性联动**：有工作致力于将 EU AI Act 合规保证与 LLM 对抗鲁棒性评测结合，探索技术手段支撑法律义务落地 [1]（2024，arXiv cs.CR）。

| 维度 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|----------|----------|--------|--------|
| Internal Deployment 解释学分析 | > 待核实（arXiv 预印本，无引用数公开） | arXiv 预印本 (cs.CY)，非同行评审 [2] | 中：EU AI Act 核心解释议题之一 | ★★★☆☆：为理解适用边界提供学理参考，但非权威裁决 |
| ESM3 归入 GPAI-SR 论证 | > 待核实（arXiv 预印本，无引用数公开） | arXiv 预印本 (cs.CY)，非同行评审 [3] | 中：基础模型监管与生物安全交叉新议题 | ★★★☆☆：指出定义灰区，对政策制定有参考价值 |
| EU AI Act 合规与对抗鲁棒性联动 | > 待核实 | arXiv 预印本 (cs.CR) [1] | 中：技术-法律跨学科尝试 | ★★★☆☆：展示技术评测支撑合规的可行路径 |

### 1.2 风险管理框架与标准的早期采纳信号
- **NIST AI RMF 1.0** 被新兴框架（The Bioconomy V2.0）列为四层实施栈（法律、技术、经济、制度）中技术层的锚点标准，与 W3C ODRL、WIPO 仲裁中心并列 [10]（2026，Zenodo 工作论文，引用数 0，证据强度有限）。
- **ISO 42001** 被用作 AI 投资回报量化框架的参考标准，尝试整合监管暴露风险 [8]（2025，arXiv cs.CY 预印本，单一作者，缺乏同行评审）。
- **NIST AI RMF 在监控技术中的应用**：有实证研究将 NIST AI RMF 应用于监控技术风险管理，展示框架落地潜力 [9]（2024，arXiv cs.CY）。

| 维度 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|----------|----------|--------|--------|
| NIST AI RMF 1.0 作为技术层锚点 | citations=0 [10] | Zenodo 工作论文（防御性出版物）[10] | 低 | ★★☆☆☆：侧面印证被采纳度，但来源非同行评审 |
| ISO 42001 整合进 ROI 量化框架 | > 待核实 | arXiv 预印本 (cs.CY) [8] | 低 | ★★☆☆☆：关注落地案例，需等待同行评审与复现 |
| NIST AI RMF 应用于监控技术 | > 待核实 | arXiv 预印本 (cs.CY) [9] | 中 | ★★★☆☆：提供框架落地的实证参考 |

### 1.3 EU 数字市场法案与生成式 AI 交叉监管
- 学界分析 EU Digital Markets Act (DMA) 对生成式 AI「大规模平台」风险的应对，探讨竞争法与 AI 监管的交叉 [4]（2023，arXiv cs.CY）。
- EU AI Act 首份系统性分析认为其有望成为可信 AI 的全球标准 [5]（2024，arXiv cs.CY）。
- 监管学习空间映射研究梳理 EU AI Act 实施过程中的学习与适应机制 [6]（2025，arXiv cs.CY）。

> 待核实：US（行政命令、NIST 指导文件）、China（算法备案、生成式 AI 管理办法迭代）、UK（AI 安全研究所进展）、G7（广岛进程代码实践）、UN（全球数字契约）等司法管辖区 2024-2025 年实质性立法/行政/标准进展，候选证据未覆盖，需补充检索。

---

## 2. 工业界与产品

### 2.1 合规工具链与工程落地现状
- **候选证据全无**：提供的 30 条来源中，无任何涉及模型卡片生成工具、红队平台、评测基准运行框架、水印/溯源系统、数据血缘工具、AI SBOM 生成器等工程实践项目 [q3.open_problems]。
- **间接信号**：NIST AI RMF 与 ISO 42001 在学术框架中被引用为参考标准 [8][10]，暗示工业界可能正在对齐这些标准构建内部合规流程，但无直接产品级证据。

| 产品/工具类别 | 代表项目 | 成熟度 | 采用信号 | 来源 |
|---------------|----------|--------|----------|------|
| 模型卡片生成 | > 待核实 | > 待核实 | > 待核实 | 无 |
| 红队测试平台 | > 待核实 | > 待核实 | > 待核实 | 无 |
| 评测基准运行框架 | > 待核实 | > 待核实 | > 待核实 | 无 |
| 水印/溯源/数据血缘 | > 待核实 | > 待核实 | > 待核实 | 无 |
| AI SBOM 生成 | > 待核实 | > 待核实 | > 待核实 | 无 |

> 待核实：主流云厂商、AI 实验室、合规初创公司的实际部署案例与开源项目（如 MLflow Model Card、Garak、LM Evaluation Harness、C2PA、SPDX AI Profile 等）的采用情况。

---

## 3. 蓝海与缺口

### 3.1 司法管辖区覆盖的结构性缺失
- **已覆盖**：EU AI Act 解释学层面（内部部署、GPAI 定义外延）[2][3][1][5][6]。
- **完全缺失**：US 行政命令 14110 后续实施、NIST AI RMF 2.0/配套指导文件、China 算法备案与生成式 AI 服务管理办法执行细则、UK AI Safety Institute 评测基础设施、G7 广岛进程代码实践报告、UN 全球数字契约 AI 治理条款 [q1.open_problems]。

### 3.2 经典奠基性工作的系统性缺位
- **核心理论框架缺失**：模型卡片、算法审计、红队测试、对齐评估、责任归属等奠基性论文/报告未在候选证据中出现 [q2.open_problems]。
- **早期标准缺失**：ISO/IEC 22989、23894、42001 早期版本演进、NIST AI RMF 1.0 发布过程、IEEE 7000/7001 系列等未被覆盖。

### 3.3 工程工具链与评测基准的「无人区」
- 模型卡片标准化生成、自动化红队、合规评测基准（如针对 EU AI Act 附件 III 高风险用例的测试套件）、水印/溯源互操作、AI SBOM（Software Bill of Materials for AI）生成与验证等工程赛道缺乏系统性调研 [q3.open_problems]。

### 3.4 高后果风险标准化的早期探索
- 针对 AI 灾难性风险的可操作指导与标准化建议已有学术探索 [7]（2022，arXiv cs.CY v3），但距离被国际标准组织采纳仍有距离。

---

## 4. 瓶颈与拐点

### 4.1 核心瓶颈：权威解释滞后于合规截止日
- EU AI Act 关键定义（内部部署、通用 AI 模型、系统性风险）的权威解释尚待欧盟委员会指导文件或法院判例确立 [2][3][q1.open_problems]。合规截止日临近与解释真空并存，造成提供者/部署者的不确定性成本上升。

### 4.2 评测与验证基础设施的缺口
- 合规评测缺乏统一基准：EU AI Act 附件 III 高风险系统要求、GPAI-SR 系统性风险评估（网络、生物、化学、自主复制等）缺乏公认的测试套件与红队方法论 [1][7]。
- 第三方审计/合格评定机构资质认定体系尚未成熟，审计市场供给不足。

### 4.3 跨司法管辖区互操作性的碎片化风险
- EU「风险分级+合规」、US「自愿承诺+行业自律+行政命令」、China「备案+安全评估」三大模式在定义、门槛、执法上存在显著差异，跨国部署合规成本呈指数级增长 [q1.open_problems]。
- **拐点信号**：G7 广岛进程、UN 全球数字契约、OECD AI 原则更新等多边协调机制若能产出可操作的互认框架，将标志碎片化趋势逆转 [P, 需验证]。

### 4.4 标准制定与技术演进的速度错配
- 基础模型能力跃迁（多模态、长上下文、工具使用、Agentic 行为）快于标准制定周期（ISO/IEC 通常 3-5 年），导致标准发布时可能已无法覆盖新风险面 [P, 推测]。

---

## 5. 社会·政策·国际

### 5.1 EU AI Act 的「布鲁塞尔效应」与全球标准竞争
- 学界认为 EU AI Act 有望成为可信 AI 的全球事实标准 [5]，但其实际外溢力取决于：(a) 充分性决定（adequacy decisions）与互认协定；(b) 非 EU 司法管辖区主动对齐的程度；(c) 执法一致性 [6]。
- EU Digital Markets Act 与生成式 AI 交叉监管，将竞争法工具引入基础模型治理，形成「双轨制」监管压力 [4]。

### 5.2 国际标准组织的并行推进
- **ISO/IEC JTC 1/SC 42**：ISO 42001 (AIMS) 发布，ISO 23894 (风险管理)、ISO 22989 (术语) 配套推进，被学术框架引用为合规锚点 [8][10]。
- **NIST**：AI RMF 1.0 发布，配套 Playbook、Crosswalks、Profiles 推出，被新兴框架采纳为技术层参考 [9][10]。
- **IEEE**：7000 (价值导向系统工程)、7001 (自主系统透明度) 等标准为伦理工程化提供技术规范，但候选证据未直接覆盖。

### 5.3 多边协调机制的增量进展
> 待核实：G7 广岛进程《高级 AI 系统国际行为准则》与《指导原则》的落实报告、UN 全球数字契约 AI 治理章节谈判文本、OECD AI 原则 2024 更新、双边/多边 AI 安全研究所网络（UK AISI, US AISI, Singapore, Japan, EU AI Office 等）的联合测试计划。

### 5.4 劳动力与社会影响的政策响应
- AI 暴露度正在改变职位发布中的责任分配 [11]（2026，arXiv econ.GN），提示劳动力市场监管需同步跟进。
- 对 AI 信任可能缩窄个体考虑的未来选项集 [12]（2026，arXiv physics.soc-ph），涉及算法决策对人类能动性的结构性影响。

---

## 6. 资本与生态

### 6.1 投融资与人才流动信号
- **候选证据不足**：提供的 30 条来源中无融资、并购、人才流动、初创公司图谱等资本生态数据。
- **间接信号**：防御性出版物（如 The Bioconomy V2.0 [10]）出现，暗示部分参与者采取专利/防御性披露策略而非传统学术发表，可能反映商业化竞争加剧 [P, 推测]。

### 6.2 开源社区与标准化参与度
- **候选证据不足**：无 GitHub 星标、贡献者活跃度、标准化工作组（ISO/IEC JTC1/SC42, NIST AI RMF 工作组, IEEE SA, CEN-CENELEC JTC 21）中企业/学术机构参与度的量化数据。
- **关注点**：Hugging Face Model Card 采用率、MLCommons AI Safety 基准参与方、C2PA 联盟成员扩展、OpenSSF/SPDX AI Profile 贡献者构成均需另行检索。

### 6.3 保险与审计市场的萌芽
> 待核实：AI 专项保险产品（模型失效、偏见歧视、版权侵权、监管罚款）、第三方算法审计公司（如 ORCAA, Eticas, BABL AI 等）的业务规模与标准化服务菜单。

---

## 7. 信号与预测

### 7.1 早期信号
| 信号 | 来源/依据 | 置信度 | 说明 |
|------|-----------|--------|------|
| EU AI Act 关键定义解释文件即将发布 | 欧盟委员会工作计划、立法进程惯例 [P] | 较大概率 | 通常在生效后 6-12 个月内发布指导文件 |
| NIST AI RMF 2.0 / Profiles 扩展 | NIST 公开路线图 [P] | 较大概率 | 针对生成式 AI、Agentic AI 的专用 Profile 正在起草 |
| ISO 42001 认证机构扩容 | 认证机构公告 [P] | 推测 | 随合规截止日临近，认证需求将激增 |
| 多边 AI 安全研究所网络首轮联合红队测试 | UK/US AISI 联合声明 [P] | 推测 | 2024-2025 年已宣布合作意向，落地时间不确定 |
| 中国算法备案与安全评估常态化、扩大范围 | 网信办动态 [P] | 较大概率 | 已覆盖深度合成、生成式 AI，向推荐算法、决策类算法延伸 |

### 7.2 未来 6-18 月可验证假设
| 假设 (可证伪) | 验证指标 | 截止期限 | 置信度 |
|----------------|----------|----------|--------|
| H1: 欧盟委员会将发布关于「内部部署」豁免范围的正式指导文件 | 官方公报/欧盟委员会网站出现指导文件 | 2027-06-30 | 较大概率 |
| H2: NIST 发布针对生成式 AI 的 AI RMF Profile (NIST AI 600-1 正式版) | NIST 官网发布最终版 | 2027-03-31 | 较大概率 |
| H3: 至少 3 家国际公认认证机构提供 ISO 42001 认证服务 | IAF/认证机构官网可查 | 2027-12-31 | 推测 |
| H4: G7/UN 多边机制产出首份 AI 治理互认/互操作框架文本 | G7/UN 官方文件 | 2027-12-31 | 推测 |
| H5: 出现首个针对 EU AI Act 附件 III 高风险用例的开源合规测试套件 (GitHub stars > 500) | GitHub 搜索可验证 | 2027-06-30 | 推测 |

### 7.3 关键不确定性
- **执法一致性**：27 个 EU 成员国市场监管机构对 AI Act 的执法尺度是否趋同，直接决定合规成本 [Debated]。
- **GPAI-SR 认定门槛**：计算量阈值（10^25 FLOPs）是否随技术进步调整，生物/化学基础模型是否纳入，尚无定论 [3][Debated]。
- **开源模型豁免条款**：EU AI Act 第 53 条对开源 GPAI 的豁免边界在商业化微调、部署链条中如何适用，存在争议 [Debated]。
- **中国标准出海**：中国 AI 标准（TC260/TC28/SC42 镜像委员会）能否通过「一带一路」数字合作实现区域互认，影响全球标准格局 [P, 推测]。

---

## 经典与奠基性工作

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| First Analysis of the EU Artificial Intelligence Act: Towards a Global Standard for Trustworthy AI? | 2024 | arXiv (cs.CY) | > 待核实 | arXiv 预印本，非同行评审 [5] | 中 | ★★★☆☆ | [5] | EU AI Act 早期系统性分析，提出「布鲁塞尔效应」判断 |
| Mapping the Regulatory Learning Space for the EU AI Act | 2025 | arXiv (cs.CY) | > 待核实 | arXiv 预印本，非同行评审 [6] | 中 | ★★★☆☆ | [6] | 梳理实施过程中的监管学习机制 |
| Actionable Guidance for High-Consequence AI Risk Management: Towards Standards Addressing AI Catastrophic Risks | 2022 | arXiv (cs.CY) v3 | > 待核实 | arXiv 预印本，多版本迭代 [7] | 中 | ★★★☆☆ | [7] | 灾难性风险标准化早期探索 |
| AI and the EU Digital Markets Act: Addressing the Risks of Bigness in Generative AI | 2023 | arXiv (cs.CY) | > 待核实 | arXiv 预印本，非同行评审 [4] | 中 | ★★★☆☆ | [4] | 竞争法与 AI 监管交叉视角 |
| Application of the NIST AI Risk Management Framework to Surveillance Technology | 2024 | arXiv (cs.CY) | > 待核实 | arXiv 预印本，非同行评审 [9] | 中 | ★★★☆☆ | [9] | NIST AI RMF 落地实证案例 |
| The Risk-Adjusted Intelligence Dividend: A Quantitative Framework for Measuring AI Return on Investment Integrating ISO 42001 and Regulatory Exposure | 2025 | arXiv (cs.CY) | > 待核实 | arXiv 预印本，单一作者 [8] | 低 | ★★☆☆☆ | [8] | ISO 42001 整合进量化框架尝试 |
| The Bioconomy V2.0 — An Economic Operating System for Creation, Recombination and Regeneration | 2026 | Zenodo (工作论文) | citations=0 [10] | Zenodo 防御性出版物 [10] | 低 | ★★☆☆☆ | [10] | 侧面印证 NIST AI RMF 被新兴框架采纳 |

> 待核实：模型卡片、算法审计、红队测试、对齐评估、责任归属等核心理论框架的原始奠基性文献（如 Mitchell et al. "Model Cards for Model Reporting", Raji et al. "Closing the AI Accountability Gap", Brundage et al. "Toward Trustworthy AI" 等）未在候选证据中，需另行检索补全。

---

## 开源项目与工程工具链

| 名称 | 年份 | 机构/作者 | GitHub Stars | 权威/维护方 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|--------------|-------------|--------|--------|------|------|
| > 待核实 | - | - | - | - | - | - | - | 候选证据未覆盖任何合规/治理工具链项目 [q3.open_problems] |

---

## 数据集与评测基准

| 名称 | 年份 | 机构/作者 | 规模/任务 | 权威/榜单 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|-----------|-----------|--------|--------|------|------|
| > 待核实 | - | - | - | - | - | - | - | 候选证据未覆盖 AI 治理/合规专用评测基准 [q3.open_problems] |

---

## 参考来源
[1] Towards Assuring EU AI Act Compliance and Adversarial Robustness of LLMs — http://arxiv.org/abs/2410.05306v1
[2] Internal Deployment in the AI Act — http://arxiv.org/abs/2512.05742v4
[3] The Case for ESM3 as a General-Purpose AI Model with Systemic Risk Under the EU AI Act — http://arxiv.org/abs/2605.01611v1
[4] AI and the EU Digital Markets Act: Addressing the Risks of Bigness in Generative AI — http://arxiv.org/abs/2308.02033v1
[5] First Analysis of the EU Artifical Intelligence Act: Towards a Global Standard for Trustworthy AI? — http://arxiv.org/abs/2408.08318v1
[6] Mapping the Regulatory Learning Space for the EU AI Act — http://arxiv.org/abs/2503.05787v2
[7] Actionable Guidance for High-Consequence AI Risk Management: Towards Standards Addressing AI Catastrophic Risks — http://arxiv.org/abs/2206.08966v3
[8] The Risk-Adjusted Intelligence Dividend: A Quantitative Framework for Measuring AI Return on Investment Integrating ISO 42001 and Regulatory Exposure — http://arxiv.org/abs/2511.21975v1
[9] Application of the NIST AI Risk Management Framework to Surveillance Technology — http://arxiv.org/abs/2403.15646v1
[10] The Bioconomy V2.0 — An Economic Operating System for Creation, Recombination and Regeneration — https://doi.org/10.5281/zenodo.21365513
[11] AI Exposure and the Changing Responsibilities in Job Postings — http://arxiv.org/abs/2611.09870v1
[12] Faith in AI can narrow the futures individuals consider — http://arxiv.org/abs/2603.28944v2

---

*Generated by research-bot · topic=`ai-治理与监管政策法规与标准` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=30 · duration=647s · 2026-12-02T17:56:59+00:00*
