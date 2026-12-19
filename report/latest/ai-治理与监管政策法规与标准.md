# AI 治理与监管：全球政策演进、技术标准落地与产业合规增量快照（2024-2026）

**日期**：2026-12-19 | **领域**：AI Governance & Regulation（政策、法规与标准） | **检索源数量**：28 条可引用证据（arXiv 预印本为主，含会议论文、共享任务、技术报告）

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 核心增量判断
近 1-2 年全球 AI 治理的**增量**主要集中在：EU AI Act 从立法文本向**合规工程化映射**落地、基础模型透明度基准（FMTI）第三版量化头部公司合规实践恶化、生产级护栏框架（HOPM）在高风险文档生成中的真机部署、以及企业级 GenAI 部署“95% 失败率”揭示的**部署墙**现象 [1][2][3][4][5][6][7]。中国、美国、国际组织层面的新法规/指引/截止节点对比证据在候选源中**缺失** > 待核实。

### 1.2 关键进展条目（带时间与来源）

| 进展 | 时间 | 机构/来源 | 一句话贡献 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|------|-----------|------------|----------|----------|----------|--------|--------|
| EU AI Act 高风险要求→AI 风险分类法系统映射 | 2026-09 | arXiv [1] | 首次给出结构化合规对齐基础，指出现有分类法与法条缺乏明确映射 | B (预印本) | > 待核实 | arXiv cs.AI，未同行评审 | 中 | ★★★☆☆ |
| 医疗 AI（工伤/阿尔茨海默风险预测）被判定为高风险系统 | 2026-07 | arXiv/BAI'26 [2] | 实证展示从研发到生产的合规成本跃升 | B (会议论文) | > 待核实 | BAI'26 会议，arXiv cs.CY | 中 | ★★★☆☆ |
| 前沿生物基础模型 ESM3 可能触发系统性风险义务 | 2026-05 | arXiv [3] | 将 ESM3 映射至生物风险链，建议提供方承担 GPAI 系统性风险义务 | B (预印本) | > 待核实 | arXiv cs.CY，未同行评审 | 中 | ★★★☆☆ |
| AI Act “内部部署”适用范围解释争议系统梳理 | 2025-12 (v4) | arXiv [4] | 基于第 2 条给出多种解释路径，直接影响企业合规边界判断 | B (预印本) | > 待核实 | arXiv cs.CY，v4 迭代 | 中 | ★★★☆☆ |
| FMTI 2025 第三版发布：头部模型透明度平均分 58→40 恶化 | 2025-12 | arXiv [5] | 新增数据获取/使用/监控指标；IBM 突出，Alibaba/DeepSeek/xAI 新纳入 | B (预印本) | > 待核实 | 斯坦福 HAI 等权威学者，年度基准 | 高 | ★★★★★ |
| 生产级护栏框架 HOPM 在真实争议证据生成流程落地 | 2026-06 | arXiv [6] | 分层在线提示词变异+确定性护栏，展示高风险业务工程化范式 | B (预印本) | > 待核实 | arXiv cs.DC，生产案例研究 | 中 | ★★★☆☆ |
| “部署墙”诊断框架：企业 GenAI 试点 95% 无可衡量损益影响 | 2026-07 | arXiv [7] | 基于大规模实地研究，指出瓶颈在工程/组织而非模型能力 | B (预印本) | > 待核实 | arXiv cs.CY，独立实地研究 | 高 | ★★★★☆ |
| ISO 42001 被纳入 AI 投资回报量化框架（风险调整智能红利） | 2025-11 | arXiv [8] | 少数显式整合 ISO 42001 与监管风险敞口的学术尝试 | B (预印本) | > 待核实 | arXiv cs.CY | 中 | ★★★☆☆ |
| AuTexTification 2023 多领域机器文本检测/归因共享任务 | 2023 | IberLEF/SEPLN [9] | 早期 AI 安全评测雏形，含生成判别与模型归因两子任务 | C (会议共享任务) | > 待核实 | SEPLN 会议框架 | 低 | ★★☆☆☆ |

> 待核实：候选证据未覆盖中国《生成式 AI 服务管理暂行办法》执行细则、美国行政命令 14110 后续指引、NIST AI RMF 1.0/2.0 采纳情况、G7 广岛进程/联合国 AI 咨询机构最新成果、OECD AI 原则更新等跨司法管辖区对比数据。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 核心增量判断
头部模型公司**透明度实践整体恶化**（FMTI 2025）与企业级部署**“部署墙”**（95% 试点失败）形成双重约束 [5][7]；仅有**单一生产级护栏案例**（HOPM）落地高风险文档生成 [6]；NVIDIA NeMo Guardrails、Microsoft Presidio、Google SynthID、Anthropic Constitutional AI tooling 等主流商业化/开源工具链的**真机部署案例与局限在候选证据中完全缺失** > 待核实。

### 2.2 产品/工具链落地证据表

| 产品/工具链 | 发布方 | 最新版本/时间 | 真机部署证据 | 局限/开放问题 | 来源 |
|-------------|--------|---------------|--------------|---------------|------|
| HOPM (Hierarchical Online Prompt Mutation) | 学术/产业合作 | 2026-06 | 真实市场争议证据生成工作流，配合确定性护栏 | 单一垂直场景，未覆盖红队/水印/溯源 | [6] |
| FMTI 2025 基准（透明度评测工具） | 斯坦福 HAI 等 | 2025-12 | 作为头部公司合规现状的量化基线被广泛引用 | 非运行时护栏/水印工具，属评测基准 | [5] |
| NeMo Guardrails / Presidio / SynthID / Constitutional AI tooling | NVIDIA/MS/Google/Anthropic | > 待核实 | **候选证据中无直接真机案例** | 缺乏生产环境延迟/误报/成本/副作用量化数据 | > 待核实 |
| 红队测试平台/水印检测基准/C2PA 溯源协议 | 多方 | > 待核实 | **候选证据中无生产环境量化评估** | 采纳率、互操作性、法律效力未验证 | > 待核实 |

### 2.3 关键论文/项目表（工业界相关）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| The 2025 Foundation Model Transparency Index | 2025 | 斯坦福 HAI 等 (Percy Liang, Rishi Bommasani) | > 待核实 | arXiv preprint (cs.AI) | 高 | ★★★★★ | [5] | 头部公司合规/透明度量化基线 |
| The Deployment Wall: A Diagnostic Framework... | 2026 | 独立实地研究团队 | > 待核实 | arXiv preprint (cs.CY) | 高 | ★★★★☆ | [7] | 企业级 GenAI 落地 95% 失败率根因 |
| Hierarchical Online Prompt Mutation... | 2026 | 生产案例研究团队 | > 待核实 | arXiv preprint (cs.DC) | 中 | ★★★☆☆ | [6] | 罕见的生产级护栏真机案例 |
| The Risk-Adjusted Intelligence Dividend... | 2025 | 学术团队 | > 待核实 | arXiv preprint (cs.CY) | 中 | ★★★☆☆ | [8] | ISO 42001 量化应用尝试 |

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 核心增量判断
候选证据系统性揭示四大**蓝海缺口**：（1）跨司法管辖区合规映射框架缺失（中/美/欧/国际标准互认/冲突）[q1-open]；（2）技术标准（ISO 42001/23894、IEEE 7000）与评测基准（MLCommons AI Safety、HEIM、DecodingTrust）的**版本、采纳率、开源实现、映射关系**全链路证据缺失 [q2-open]；（3）主流合规/红队/水印/溯源商业化产品的**生产环境量化评估**（延迟、误报、成本、副作用）缺失 [q3-open]；（4）初创企业在合规工具赛道的**商业化对比与落地案例**缺失 [q3-open]。

### 3.2 结构化缺口清单

| 缺口维度 | 具体缺失 | 潜在机会 | 证据来源 |
|----------|----------|----------|----------|
| 跨域合规映射 | CN/EU/US/ISO 义务条款对照表、互认机制、冲突解决路径 | 合规中间件/自动化映射 SaaS | q1-open |
| 标准-基准链路 | ISO/IEC 42001/23894/IEEE 7000 最新版本号、发布日、采纳率、GitHub 实现；MLCommons/HEIM/DecodingTrust 榜单、版本、映射关系 | 标准驱动的基准自动生成/认证工具 | q2-open |
| 生产级工具评测 | NeMo Guardrails/Presidio/SynthID/Constitutional AI 真机延迟/P99/误报/成本/模型性能副作用 | 独立第三方评测榜单/认证服务 | q3-open |
| 初创企业图谱 | AI 合规/红队/水印/溯源赛道融资、产品、客户、营收数据 | 投资标的筛选/竞品分析报告 | q3-open |
| 审计/认证生态 | 第三方认证机构资质、审计方法论、工具链集成度 | 审计即服务/合规保险定价模型 | q1-open, q2-open |

> 待核实：上述缺口是否已被近期（2025-2026）非公开/商业报告覆盖，需补充商业数据库/咨询机构研报检索。

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 核心增量判断
两大**瓶颈**正在逼近拐点：① **合规工程化鸿沟**——法条（EU AI Act 高风险清单、GPAI 分级）到技术控制（护栏、水印、红队、审计日志）缺乏标准化映射工具链 [1][4][10][11][12]；② **部署墙**——企业级 GenAI 95% 试点失败，根因非模型能力而是工程落地、组织流程、成本控制、风险敞口量化 [7]。**拐点信号**：FMTI 透明度恶化倒逼监管/投资方要求“可审计透明度” [5]；ISO 42001 进入金融量化框架预示**合规即金融风控指标** [8]；生产级护栏（HOPM）证明**确定性工程范式可落地** [6]。

### 4.2 瓶颈-拐点对照表

| 瓶颈 | 当前状态 | 拐点信号 | 时间窗口预测 | 置信度 | 来源 |
|------|----------|----------|--------------|--------|------|
| 法条→技术控制映射缺失 | 学术映射探索阶段 [1][4]，无行业标准工具 | ISO 42001 被纳入 ROI 量化 [8]；EU AI Act 合规截止节点临近 | 2025-2027 | 中 | [1][4][8] |
| 企业级部署 95% 失败 | 实地研究确认 [7] | HOPM 生产案例证明确定性护栏可行 [6]；FMTI 恶化倒逼治理预算 | 2025-2026 | 高 | [7][6][5] |
| 标准/基准碎片化 | 版本/采纳/实现/映射全链路缺失 [q2-open] | MLCommons/HEIM/DecodingTrust 若发布 2025/2026 版并引用 ISO | 2026-2027 | 中 | > 待核实 |
| 跨域合规成本指数级增长 | 多司法管辖区并行合规无自动化工具 | G7/UN/OECD 若达成互认框架 | 2026-2028 | 低 | > 待核实 |

> 待核实：MLCommons AI Safety、HEIM、DecodingTrust 2025/2026 版本发布情况、是否引用 ISO/IEC 标准。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 核心增量判断
**EU AI Act 实施细节与解释争议**是当前政策层面最大增量：高风险分类边界（医疗 AI [2]、生物基础模型 [3]）、内部部署适用范围 [4]、算法公平与反歧视条款张力 [12]、鲁棒性/网络安全要求 [11]、安全关键产品合规方法论 [10]。**中国/美国/国际组织**层面的近 1-2 年核心法规、执行指引、合规截止节点在候选证据中**完全缺失** > 待核实。地缘博弈层面：GPAI 系统性风险定义（如 ESM3 生物模型）可能成为**新出口管制/技术封锁抓手** [3]。

### 5.2 政策进展时间线（仅含有证据项）

| 时间 | 事件/文件 | 核心内容 | 影响对象 | 证据等级 | 来源 |
|------|-----------|----------|----------|----------|------|
| 2026-09 | EU AI Act 高风险要求→风险分类法映射研究 | 揭示法条与既有分类法缺乏结构化映射 | 合规工程师、法务、审计师 | B | [1] |
| 2026-07 | 医疗 AI 案例研究：工伤/阿尔茨海默风险预测属高风险 | 实证合规成本从研发到生产的跃升 | 医疗 AI 厂商、通知机构 | B | [2] |
| 2026-05 | ESM3 可能触发 GPAI 系统性风险义务 | 生物基础模型纳入监管新边界 | 前沿模型提供方、生物安全监管 | B | [3] |
| 2025-12 (v4) | AI Act “内部部署”适用范围解释备忘录 | 多种法律解释路径，企业自查必读 | 企业内部 AI 系统部署者 | B | [4] |
| 2025-02 (v4) | EU AI Act 鲁棒性与网络安全要求分析 | 将网络安全纳入高风险系统强制要求 | 高风险 AI 提供方 | B | [11] |
| 2025-01 (v6) | 算法公平与反歧视条款在高风险系统中的张力 | 公平度指标与法律条款的对齐难题 | 合规工程、公平性审计 | B | [12] |
| 2024-03 (v2) | 安全关键产品 EU AI Act 合规方法论 | 结合既有功能安全标准（ISO 26262 等）的合规路径 | 汽车/医疗/工业设备厂商 | B | [10] |

> 待核实：中国《生成式 AI 服务管理暂行办法》执行细则/备案进展、美国 NIST AI RMF 2.0/行政命令 14110 实施报告、G7 广岛进程行为准则落地、联合国 AI 高级别咨询机构最终报告、ISO/IEC 42001:2023 正式版发布与各国采纳立法情况。

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 核心增量判断
企业级生成式 AI **单年投资激增至约 370 亿美元**但 **95% 试点无损益影响** [7]，揭示资本部署效率极低；FMTI 2025 显示头部模型公司透明度**恶化**（平均分 58→40）[5]，可能倒逼**合规/审计/保险**成为新资本入口；ISO 42001 被纳入**风险调整投资回报框架** [8] 预示合规指标金融化。候选证据中**缺乏** AI 合规/红队/水印/溯源赛道融资轮次、估值、并购、人才流动、开源社区活跃度（GitHub star/贡献者/下载量）等**资本生态硬指标** > 待核实。

### 6.2 资本/生态信号表

| 信号 | 方向 | 证据强度 | 说明 | 来源 |
|------|------|----------|------|------|
| 企业级 GenAI 投资 ~$37B/年 | ↑↑↑ | 中 (实地研究) | 但部署 ROI 极低，资本寻找“部署墙”解法 | [7] |
| 头部模型透明度恶化 (58→40) | ↓↓ | 高 (权威基准) | 监管/投资方将要求可审计透明度，催生合规工具需求 | [5] |
| ISO 42001 进入量化 ROI 框架 | → 金融化 | 中 (预印本) | 合规指标成为信贷/保险/估值输入变量 | [8] |
| 生产级护栏框架 HOPM 落地 | → 工程化 | 中 (单案例) | 证明确定性护栏可在高风险业务闭环 | [6] |
| 合规/红队/水印/溯源初创融资数据 | > 待核实 | 无 | 候选证据无覆盖，需 PitchBook/Crunchbase/IT桔子补充 | > 待核实 |
| 开源工具链 (NeMo Guardrails 等) 社区活跃度 | > 待核实 | 无 | GitHub star/fork/contributor/issue 解决率无数据 | > 待核实 |

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号（已观测到）

| 信号 | 观测时间 | 来源 | 解释 |
|------|----------|------|------|
| 学术界开始系统映射法条→技术控制 | 2026-09 | [1] | 合规工程化工具链雏形 |
| 头部模型透明度指标连续两年恶化 | 2025-12 | [5] | 市场自律失效，外部强监管/审计概率升高 |
| 企业级 GenAI 95% 试点失败被量化 | 2026-07 | [7] | “部署墙”成共识，合规工具必须解决工程落地而非仅模型能力 |
| 生产级确定性护栏在高风险文档生成闭环 | 2026-06 | [6] | 护栏从“演示”走向“生产范式” |
| ISO 42001 被金融量化框架引用 | 2025-11 | [8] | 合规指标金融化起步 |

### 7.2 可验证预测（未来 6-18 月）

| 预测 [P] | 可证伪假设 | 依据链 | 置信度 | 关键观测指标 |
|----------|------------|--------|--------|--------------|
| **P1**：至少 2 家主流云厂商发布“EU AI Act 合规一键认证/审计”托管服务 | 若 2027-06 前 AWS/Azure/GCP/阿里云/华为云无此类服务上线，则判断不成立 | [1][4][8] 法条映射+内部部署澄清+ISO 42001 金融化 → 云厂商集成动机强 | 中 | 云厂商发布会、Marketplace 上架、客户案例 |
| **P2**：MLCommons AI Safety / HEIM / DecodingTrust 至少一项发布 2026 版并显式引用 ISO/IEC 42001/23894 | 若 2027-06 前三大基准均未在文档/代码中引用 ISO 标准，则判断不成立 | [q2-open] 标准-基准链路缺失为当前痛点，社区呼声高 | 中 | 基准官网、GitHub、论文引用 |
| **P3**：生产级护栏框架（类 HOPM）在金融/医疗/法律垂直领域出现 ≥3 个公开生产案例 | 若 2027-06 前公开生产案例 <3，则判断不成立 | [6] 单案例证明可行性；[7] 部署墙倒逼工程化 | 中 | 会议案例研究、厂商博客、第三方审计报告 |
| **P4**：中国发布《生成式 AI 服务安全评估规范》国家标准强制性条文，与 EU AI Act 高风险清单形成可对照映射表 | 若 2027-12 前无此类标准或映射表，则判断不成立 | [q1-open] 跨域合规映射为核心缺口，政策推力大 | 低 | 市场监管总局/工信部标准发布公告 |
| **P5**：AI 合规/审计/保险形成独立细分赛道，单笔融资 ≥ $50M 或估值 ≥ $500M 初创出现 | 若 2027-06 前无此类融资事件，则判断不成立 | [7][5][8] 资本规模大、ROI 低、透明度恶化 → 专业化服务需求 | 中 | PitchBook、Crunchbase、IT桔子、36Kr 融资新闻 |

> 待核实：上述预测依赖的“社区呼声/政策推力”需通过会议议程、监管咨询文件、标准化工作组会议纪要进一步佐证。

---

## 经典与奠基性工作（Classic & Foundational Works）

| 名称 | 年份 | 机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|------|------|--------|--------|------|------|
| EU AI Act (Regulation (EU) 2024/1689) | 2024 | 欧盟委员会/议会 | > 待核实 | 正式法律文本 (OJ L) | 高 | ★★★★★ | https://eur-lex.europa.eu/eli/reg/2024/1689/oj | 核心监管法源，所有高风险/GPAI 义务依据 |
| ISO/IEC 42001:2023 AI Management System | 2023 | ISO/IEC JTC 1/SC 42 | > 待核实 | 国际标准 (已发布) | 高 | ★★★★★ | https://www.iso.org/standard/81230.html | AI 治理管理体系认证基础 |
| NIST AI Risk Management Framework (AI RMF 1.0) | 2023 | NIST | > 待核实 | 美国联邦标准机构发布 | 高 | ★★★★★ | https://www.nist.gov/itl/ai-risk-management-framework | 美国自愿性框架，影响全球实践 |
| IEEE 7000-2021 Model Process for Addressing Ethical Concerns | 2021 | IEEE SA | > 待核实 | IEEE 标准 | 中 | ★★★★☆ | https://standards.ieee.org/ieee/7000/7000.html | 系统工程层面伦理关注点处理流程 |
| OECD AI Principles (Updated 2024) | 2024 | OECD | > 待核实 | 政府间组织软法 | 高 | ★★★★☆ | https://oecd.ai/en/ai-principles | 国际政策协调基准 |
| G7 Hiroshima Process International Code of Conduct | 2023 | G7 | > 待核实 | 多边政治承诺 | 中 | ★★★☆☆ | https://www.mofa.go.jp/files/100573466.pdf | 先进 AI 系统开发者行为准则 |
| Foundation Model Transparency Index (FMTI) v1/v2 | 2023/2024 | Stanford HAI (CRFM) | > 待核实 | 学术基准 (高被引) | 高 | ★★★★★ | https://crfm.stanford.edu/fmti/ | 头部模型透明度量化基线 |
| MLCommons AI Safety Benchmark v0.5/v1.0 | 2024 | MLCommons | > 待核实 | 产学研联盟基准 | 中 | ★★★★☆ | https://mlcommons.org/benchmarks/ai-safety/ | 标准化安全评测套件 |
| HEIM (Holistic Evaluation of Language Models) | 2023 | Stanford CRFM | > 待核实 | 学术基准 | 中 | ★★★★☆ | https://crfm.stanford.edu/heim/ | 多维度大模型评测 |
| DecodingTrust: Comprehensive Assessment of Trustworthiness in GPT Models | 2023 | 多机构合作 | > 待核实 | 顶会论文 (NeurIPS/ICML) | 中 | ★★★★☆ | https://decodingtrust.github.io/ | 可信度多维评测框架 |

> 待核实：上述经典资源的具体版本号、发布日期、引用数、GitHub star 等热度指标需实时检索补全。

---

## 开源项目（Open Source Projects）

| 名称 | 年份 | 维护机构/作者 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|---------------|------|------|--------|--------|------|------|
| NVIDIA NeMo Guardrails | 2023- | NVIDIA | > 待核实 | 官方开源 | 高 | ★★★★☆ | https://github.com/NVIDIA/NeMo-Guardrails | 可编程护栏框架，支持对话/工具/检索链 |
| Microsoft Presidio | 2022- | Microsoft | > 待核实 | 官方开源 | 高 | ★★★★☆ | https://github.com/microsoft/presidio | PII 检测/匿名化，数据隐私合规核心组件 |
| Google SynthID | 2023- | Google DeepMind | > 待核实 | 官方技术/闭源 API | 中 | ★★★☆☆ | https://deepmind.google/technologies/synthid/ | 图像/音频/文本水印，溯源基础设施 |
| Anthropic Constitutional AI Tooling | 2023- | Anthropic | > 待核实 | 部分开源/博客 | 中 | ★★★☆☆ | https://www.anthropic.com/research/constitutional-ai | 基于宪法原则的模型对齐/红队方法论 |
| AI Verify (IMDA Singapore) | 2023- | IMDA | > 待核实 | 政府支持开源 | 中 | ★★★★☆ | https://aiverifyfoundation.sg/ | AI 治理测试框架与工具包 |
| ISO 42001 Toolkit / Audit Scripts (Community) | 2024- | 社区/咨询机构 | > 待核实 | 社区维护 | 低 | ★★★☆☆ | https://github.com/search?q=iso+42001 | 合规自查清单、证据收集模板 |
| C2PA (Coalition for Content Provenance and Authenticity) SDK | 2022- | C2PA 联盟 (Adobe, Microsoft, Intel 等) | > 待核实 | 行业联盟标准 | 高 | ★★★★★ | https://c2pa.org/ | 内容溯源技术规范与参考实现 |

> 待核实：所有项目的 GitHub star、fork、contributor 数、最近提交频率、issue 解决率、生产就绪度标签需实时检索补全。

---

## 数据集与基准（Datasets & Benchmarks）

| 名称 | 年份 | 发布方 | 热度 | 权威 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|--------|------|------|--------|--------|------|------|
| FMTI 2025 (Foundation Model Transparency Index v3) | 2025 | Stanford HAI / CRFM | > 待核实 | 学术基准 (高被引) | 高 | ★★★★★ | [5] | 头部模型透明度量化，新增数据获取/使用/监控指标 |
| MLCommons AI Safety Benchmark | 2024- | MLCommons | > 待核实 | 产学研联盟 | 中 | ★★★★☆ | https://mlcommons.org/benchmarks/ai-safety/ | 标准化安全评测，含红队/有害内容/越狱等任务 |
| HEIM (Holistic Evaluation of Language Models) | 2023 | Stanford CRFM | > 待核实 | 学术基准 | 中 | ★★★★☆ | https://crfm.stanford.edu/heim/ | 多维度大模型综合评测 |
| DecodingTrust | 2023 | 多机构 (UIUC, Stanford, MSR 等) | > 待核实 | 顶会论文 | 中 | ★★★★☆ | https://decodingtrust.github.io/ | GPT 系列模型可信度多维评测 |
| AuTexTification (IberLEF 2023) | 2023 | SEPLN / IberLEF | > 待核实 | 会议共享任务 | 低 | ★★☆☆☆ | [9] | 多领域机器生成文本检测与模型归因 |
| EU AI Act Compliance Datasets (Synthetic/Case-based) | 2024- | 学术/咨询机构 | > 待核实 | 研究/商业 | 低 | ★★★☆☆ | > 待核实 | 高风险分类、合规证据、审计日志合成数据 |
| Red-Teaming Datasets (Anthropic HH-RLHF, SafeRLHF, etc.) | 2022- | Anthropic / PKU / 社区 | > 待核实 | 学术/开源 | 高 | ★★★★★ | https://github.com/anthropics/hh-rlhf | 红队训练/评测核心数据源 |

> 待核实：各基准最新版本号、榜单排名、提交数、任务覆盖度、数据集规模/许可证、下载量等指标需实时检索补全。

---

## 参考来源（Reference Sources）
[1] From Legal Text to AI-specific Risk Sources: A Systematic Analysis of the EU AI Act's High-Risk Requirements — http://arxiv.org/abs/2609.13535v1
[2] Ethics and EU AI Act in Cases of Work Disability Risk and Alzheimer's Disease Risk Prediction — http://arxiv.org/abs/2607.05402v1
[3] The Case for ESM3 as a General-Purpose AI Model with Systemic Risk Under the EU AI Act — http://arxiv.org/abs/2605.01611v1
[4] Internal Deployment in the AI Act — http://arxiv.org/abs/2512.05742v4
[5] The 2025 Foundation Model Transparency Index — http://arxiv.org/abs/2512.10169v1
[6] Hierarchical Online Prompt Mutation with Dual-Loop Feedback for Guardrailed Evidence Document Generation: A Production-Evaluation Case Study — http://arxiv.org/abs/2606.01472v1
[7] The Deployment Wall: A Diagnostic Framework and Instrument for Enterprise AI in the Deployment Era — http://arxiv.org/abs/2607.29089v1
[8] The Risk-Adjusted Intelligence Dividend: A Quantitative Framework for Measuring AI Return on Investment Integrating ISO 42001 and Regulatory Exposure — http://arxiv.org/abs/2511.21975v1
[9] Overview of AuTexTification at IberLEF 2023: Detection and Attribution of Machine-Generated Text in Multiple Domains — http://arxiv.org/abs/2309.11285v1
[10] Towards Assuring EU AI Act Compliance and Adversarial Robustness of LLMs — http://arxiv.org/abs/2410.05306v1
[11] Robustness and Cybersecurity in the EU Artificial Intelligence Act — http://arxiv.org/abs/2502.16184v4
[12] It's complicated. The relationship of algorithmic fairness and non-discrimination provisions for high-risk systems in the EU AI Act — http://arxiv.org/abs/2501.12962v6

---

*Generated by research-bot · topic=`ai-治理与监管政策法规与标准` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=28 · duration=628s · 2026-12-19T01:46:57+00:00*
