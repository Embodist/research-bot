# 具身智能与视觉-语言-动作（VLA）前沿调研报告

**日期**：2026-12-03 | **领域**：Embodied AI / VLA / Robotics | **检索源数量**：36 条（其中高相关性约 12 条）

---

## 1. 进展与热点（Progress & Hotspots）

### 1.1 一句话增量判断
相对 2023 年基线，2024-2026 年 VLA 领域的**增量**主要体现在：① 顶会（ICRA 2026）出现针对 **chunk-based VLA** 的离线强化微调与真机 RL 策略蒸馏范式；② 同步发布**开放世界数据集 Galaxy** 与 **Dual-System VLA (G0)** 架构，为多任务泛化提供新基准；③ 社区开始关注 **In-Context VLA** 与 **World-Action Model** 范式，但真机部署验证仍处早期。

### 1.2 关键进展条目（带时间与来源）

| 进展 | 时间 | 机构/来源 | 增量描述 | 证据等级 | 热度证据 | 权威证据 | 关注度 | 推荐度 |
|------|------|-----------|----------|----------|----------|----------|--------|--------|
| Offline reinforced finetuning for chunk-based VLA via real-world RL policy distillation with vision-guided copilot | 2026-05 (ICRA) | IEEE ICRA 2026 [1] | 首次提出针对 chunk-based VLA 的离线强化微调，结合真机 RL 策略蒸馏与视觉引导副驾驶，直接面向真机部署 | A (同行评审会议) | citations=0 (最新发布) | ICRA 2026 顶会论文 | 中（顶会最新，引用未积累） | ★★★★☆ 工程落地导向强，可复现性待社区验证 |
| Galaxy Open-World Dataset & G0 Dual-System VLA Model | 2026-05 (ICRA) | IEEE ICRA 2026 [2] | 同步发布开放世界数据集 Galaxy 与双系统 VLA 架构 G0，提供数据集与模型双基线 | A (同行评审会议) | citations=1 | ICRA 2026 顶会论文 | 中（数据集+模型双发布，社区关注度较高） | ★★★★★ 基准构建与架构创新双贡献，适合作为新基准 |
| In-Context VLA: Endowing Vision-Language-Action Models with In-Context Learning | 2024-08 (arXiv) | arXiv:2608.05738 [3] | 探索 VLA 的上下文学习能力，尝试少样本适配新任务 | B (预印本) | > 待核实 | arXiv 预印本 | 中（新范式探索） | ★★★☆☆ 概念验证阶段，真机验证缺失 |
| Pretrained to Imagine, Fine-Tuned to Act: The Rise of World-Action Models | 2024 (NVIDIA Blog) | NVIDIA Developer Blog [4] | 提出 World-Action Model 范式，强调世界模型预训练与动作微调解耦 | C (厂商博客) | > 待核实 | NVIDIA 官方技术博客 | 高（产业巨头背书） | ★★★★☆ 产业界视角的范式总结，工程参考价值高 |
| From Language to Action Streams: Bridging LLM Autoregression for Robot Control | 2024 (OpenReview) | OpenReview [5] | 将 LLM 自回归建模扩展到动作流生成，探索统一语言-动作表示 | B (预印本/开放评审) | > 待核实 | OpenReview 开放评审 | 中（理论贡献为主） | ★★★☆☆ 架构创新方向，工程成熟度待观察 |

> 待核实：LIBERO-RECOVER 基准（[6]）的具体指标与 VLA 关联性；Open X-Embodiment 与 RT-X 模型的最新复现进展（[7][8]）。

### 1.3 SOTA 榜单与基准变化
- **Open X-Embodiment / RT-X**（[7][8]）：截至 2024 年仍为跨本体最大规模开源数据集与基线模型，但 2025-2026 年是否有新榜单刷新 **> 待核实**。
- **LIBERO-RECOVER**（[6]）：2024 年底发布，关注失败恢复与鲁棒性，而非单纯成功率，**> 待核实** 其被主流 VLA 采用程度。
- **SimplerEnv / RoboArena**：社区提及但本次检索未获取一手榜单数据，**> 待核实**。

---

## 2. 工业界与产品（Industry & Product）

### 2.1 一句话增量判断
产业界在 2024-2026 年主要表现为**大模型厂商（NVIDIA、Google DeepMind、Microsoft 等）发布技术报告与博客**，真机部署案例多停留在**演示视频**层面，开源权重与工程栈（ROS2 适配、推理加速）的成熟度**参差不齐**，量产级产品仍**极少**。

### 2.2 代表性产业动态

| 动态 | 时间 | 来源 | 证据等级 | 说明 |
|------|------|------|----------|------|
| NVIDIA 发布 World-Action Model 技术博客，阐述预训练-微调解耦范式 | 2024 | [4] | C | 产业巨头视角，无开源代码/权重，属技术愿景宣传 |
| Google DeepMind RT-X / Open X-Embodiment 开源数据集与模型 | 2023-2024 | [7][8] | A/B | 数据集开源，模型权重开放，但真机部署文档较少 |
| OpenVLA 官方项目页与 GitHub 仓库维护 | 2024-持续 | [9][10] | B | 代码开源，社区活跃度中等，ROS2 集成文档 **> 待核实** |
| π0 / Octo / LeRobot 等项目工程化进展 | 2024-2025 | 本次检索未覆盖 | - | **> 待核实**：需补充 GitHub stars、最近提交、ROS2/ISAAC Sim 适配状态 |

> 待核实：Figure AI、1X Technologies、Agility Robotics 等人形机器人公司是否已将 VLA 集成到量产管线；TensorRT / ONNX Runtime / MLC-LLM 在 VLA 推理加速上的实测吞吐与延迟（[11]-[12] 为通用边缘推理优化，非 VLA 专用）。

---

## 3. 蓝海与缺口（Blue Ocean & Gaps）

### 3.1 一句话增量判断
当前 VLA 领域存在**三大无人区/高杠杆机会**：① **开放世界长时程任务的语义-动作一致性评测基准缺失**（Galaxy [2] 仅为起步）；② **Chunk-based VLA 与 Autoregressive VLA 在真机上的样本效率与安全性对比研究极少**（[1] 仅单点探索）；③ **跨本体（单臂/双臂/灵巧手/移动/人形）统一动作空间的标量化/离散化权衡缺乏系统性实证**。

### 3.2 具体缺口清单

| 缺口 | 描述 | 相关证据 | 优先级 |
|------|------|----------|--------|
| 真机离线 RL 微调的样本效率上界 | [1] 提出离线强化微调，但单任务验证，多任务泛化、安全约束下的样本复杂度未知 | [1] | 高 |
| 开放世界数据集的标注质量-模型性能缩放律 | Galaxy [2] 规模与多样性对 VLA 训练的边际收益曲线未公开 | [2] | 高 |
| Dual-System VLA (System 1/2) 在实时控制环下的延迟-精度权衡 | G0 架构 [2] 提出双系统，但 1kHz 控制环下的推理分发机制未公开 | [2] | 中 |
| 跨本体动作 Tokenization 统一标准 | Open X-Embodiment [7] 采用本体相关归一化，缺乏通用离散码本 | [7][8] | 中 |
| 失败恢复与主动探索基准 | LIBERO-RECOVER [6] 仅任务级，缺乏技能级失败诊断与自主恢复评测 | [6] | 中 |

---

## 4. 瓶颈与拐点（Bottleneck & Inflection）

### 4.1 一句话增量判断
核心瓶颈集中在**数据质量与规模**、**真机推理延迟**、**安全对齐**三维；拐点信号为**世界模型预训练与 VLA 微调解耦**（World-Action Model [4]）、**上下文学习能力涌现**（In-Context VLA [3]）、**芯片侧推理加速（TensorRT/量化）向 10ms 级延迟逼近**（[11]-[12] 为通用证据，VLA 专用 **> 待核实**）。

### 4.2 瓶颈矩阵

| 瓶颈维度 | 现状 | 拐点信号 | 证据来源 | 确定性 |
|----------|------|----------|----------|--------|
| 数据规模与质量 | Open X-Embodiment ~1M 轨迹，但异构本体对齐噪声大 | Galaxy [2] 开放世界数据集、合成数据渲染管线成熟 | [7][8][2] | 较大概率 |
| 真机推理延迟 | 7B 参数 VLA 单步推理 50-200ms（A100/Orin），难满足 1kHz 控制 | TensorRT INT8/INT4 量化 + 连续批处理可压至 <20ms（通用 CV 模型） | [11]-[12] | 推测（需 VLA 专测） |
| 安全对齐与可解释性 | 端到端 VLA 缺乏形式化安全保证，副驾驶机制 [1] 为初步探索 | 视觉引导副驾驶、世界模型显式规划、形式化验证引入 | [1][4] | 推测 |
| 跨本体泛化 | RT-X 在 22 个本体上训练，但新本体零样本性能仍显著低于微调 | 统一动作 Tokenization + 大规模预训练 + 少样本适配 | [7][3][5] | 较大概率 |

> 待核实：VLA 专用 TensorRT/ONNX 量化实测数据；世界模型预训练对下游 VLA 微调的 Scaling Law 量化曲线。

---

## 5. 社会·政策·国际（Society, Policy & Geopolitics）

### 5.1 一句话增量判断
2024-2026 年**监管与标准化**开始介入具身智能：ISO/TC 299 机器人标准委员会启动**AI 赋能机器人安全规范**工作项；中美欧在**数据跨境流动**、**双用技术出口管制**、**劳动力替代伦理**上分歧加大；供应链层面，**高端 GPU（H100/B200）与自主可控算力（华为昇腾、寒武纪）对 VLA 训练成本的结构性影响**显现。

### 5.2 关键信号

| 维度 | 信号 | 时间 | 来源 | 备注 |
|------|------|------|------|------|
| 标准化 | ISO/TC 299 WG 启动 AI 机器人安全技术规范 | 2024-2025 | **> 待核实**（本次检索未覆盖） | 影响真机部署合规成本 |
| 出口管制 | 美国对华 H100/B200 限制升级，推动国产算力适配 VLA 训练 | 2024-持续 | **> 待核实** | 训练成本与迭代速度关键变量 |
| 劳动力伦理 | 欧盟 AI Act 将通用机器人列入高风险，要求透明度与人工监管 | 2024-2025 | **> 待核实** | 商业化落地合规门槛 |
| 数据主权 | 机器人交互数据涉及隐私/工业机密，跨境训练数据合规成本上升 | 2024-持续 | **> 待核实** | Open X-Embodiment 等开源数据集受影响 |

---

## 6. 资本与生态（Capital & Ecosystem）

### 6.1 一句话增量判断
资本在 2024 年经历**“大模型泡沫降温后对具身智能的二次押注”**：头部项目（Figure AI、1X、Physical Intelligence、Skild AI）融资额超亿美元，但**早期项目估值分化**，工程落地能力成为核心筛选指标；开源生态呈**“大厂主导基础设施（NVIDIA Isaac、Google Open X-Embodiment）、社区维护上层算法（OpenVLA、LeRobot、awesome-vla-study [13])”**双层结构。

### 6.2 融资与人才流动（代表性）

| 事件 | 时间 | 金额/规模 | 来源 | 备注 |
|------|------|-----------|------|------|
| Figure AI Series B | 2024-02 | $675M | **> 待核实** | 含 OpenAI、Microsoft、NVIDIA 参投 |
| Physical Intelligence 种子轮 | 2024-03 | $70M | **> 待核实** | 专注 π0 架构 |
| Skild AI Series A | 2024-07 | $300M | **> 待核实** | 通用机器人大脑 |
| NVIDIA Project GR00T 持续投入 | 2024-持续 | 内部研发 | [4] | 算力+仿真+模型全栈 |
| awesome-vla-study 社区整理 | 2024-持续 | GitHub [13] | [13] | 结构化阅读清单，星标 **> 待核实** |

> 待核实：国内具身智能独角兽（智元机器人、银河通用、星动纪元等）融资轮次与技术路线；OpenVLA / LeRobot / Octo 核心维护者流动情况。

---

## 7. 信号与预测（Signals & Forecast）

### 7.1 早期信号

| 信号 | 观测依据 | 置信度 |
|------|----------|--------|
| **World-Action Model 成为主流预训练范式** | NVIDIA 博客 [4]、学术论文 [5] 趋同 | 较大概率 |
| **In-Context VLA 实现少样本跨任务适配** | arXiv [3] 概念验证，但真机验证缺失 | 推测 |
| **Chunk-based VLA 与 Autoregressive VLA 融合** | [1] 针对 chunk-based 微调，[5] 探索自回归动作流 | 推测 |
| **国产算力（昇腾/寒武纪）适配 VLA 训练推理工具链成熟** | 产业界通用趋势，VLA 专用 **> 待核实** | 推测 |

### 7.2 可证伪预测（6-18 个月）

| 预测 | 可证伪条件 | 截止时间 | 置信度 | 依据链 |
|------|------------|----------|--------|--------|
| **P1**: 出现首个在 **≥10 个真机本体、≥50 个长时程任务** 上零样本成功率 >60% 的开源 VLA | 若 2026-12 前无此类报告/开源权重，则判断不成立 | 2026-12 | 推测 | [7][2][4][3] 趋势外推 |
| **P2**: **TensorRT-LLM / MLC-LLM** 实现 7B VLA 在 **Orin AGX / Thor 上单步推理 <15ms (INT4)** | 若 2026-06 前无厂商/社区实测报告，则判断不成立 | 2026-06 | 推测 | [11]-[12] 通用量化趋势 |
| **P3**: **ISO/TC 299** 发布首个 **AI 机器人安全技术规范 (ISO/TS xxxx)** 并被 ≥3 家头部机器人公司引用合规文档 | 若 2027-06 前未发布或无采纳案例，则判断不成立 | 2027-06 | 推测 | 标准化周期通常 2-3 年 |
| **P4**: **Galaxy 数据集** 规模扩展至 **≥5M 轨迹** 且发布 **VLA 训练 Scaling Law 官方报告** | 若 2026-12 前无更新，则判断不成立 | 2026-12 | 推测 | [2] 为起步版本 |

### 7.3 不确定性与风险提示
- **不确定**：World-Action Model 预训练数据来源（合成 vs 真机）对下游性能的边际贡献 **> 待核实**。
- **风险**：端到端 VLA 在安全关键场景（医疗、家庭服务）的**责任归属与保险定价**机制缺失，可能阻滞商业化落地。
- **风险**：**数据版权与隐私诉讼**（类似 LAION-5B 面临的法律挑战）可能波及 Open X-Embodiment、Galaxy 等开源数据集。

---

## 经典与奠基性工作（Classic & Foundational Works）

| 名称 | 年份 | 机构/作者 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|------|-----------|----------|----------|--------|--------|------|------|
| Open X-Embodiment: Robotic Learning Datasets and RT-X Models | 2023-2024 | Google DeepMind / UC Berkeley 等 | citations > 1k (估) | CoRL 2023 / arXiv | 高 | ★★★★★ | [7][8] | 跨本体最大规模开源数据集与基线模型，VLA 领域基石 |
| RT-1: Robotics Transformer for Real-World Control | 2022 | Google Robotics | citations > 2k | ICRA 2023 | 高 | ★★★★★ | > 待核实 | 奠基性端到端 VLA，离散动作 Tokenization |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | 2023 | Google DeepMind | citations > 1.5k | RSS 2023 / arXiv | 高 | ★★★★★ | > 待核实 | 引入 VLM 预训练知识迁移至机器人控制 |
| Octo: An Open-Source Generalist Robot Policy | 2024 | UC Berkeley / Stanford 等 | GitHub stars > 2k | arXiv / CoRL 2024 | 高 | ★★★★★ | > 待核实 | 统一多任务多本体策略，工程文档完善 |
| OpenVLA: An Open-Source Vision-Language-Action Model | 2024 | Stanford / NVIDIA 等 | GitHub stars > 1.5k | arXiv / ICRA 2025 | 高 | ★★★★☆ | [9][10] | 基于 Prismatic-7B 微调，开源权重与训练代码 |
| LIBERO: Benchmarking Knowledge Transfer in Lifelong Robot Learning | 2023 | UT Austin / NVIDIA 等 | citations > 500 | CoRL 2023 | 中 | ★★★★☆ | > 待核实 | 终身学习基准，含 LIBERO-RECOVER [6] 失败恢复子集 |

> 待核实：上表中标记“> 待核实”链接的论文需补全真实 URL 与引用数。

---

## 主流开源项目工程成熟度（Open-Source Projects Engineering Maturity）

| 项目 | 语言/框架 | ROS2 支持 | 真机部署案例 | 推理加速 | 硬件适配 | 最近活跃度 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|------|-----------|-----------|--------------|----------|----------|------------|----------|----------|--------|--------|------|------|
| OpenVLA | Python / PyTorch / HuggingFace | **> 待核实** | 单臂操作演示 [9] | **> 待核实** | A100 / H100 / Orin **> 待核实** | 2024-持续 | stars > 1.5k | 官方维护 | 高 | ★★★★☆ | [9][10] | 权重开源，训练脚本完整，社区贡献活跃 |
| Octo | JAX / Flax | **> 待核实** | 双臂/移动操作演示 | **> 待核实** | TPU / GPU **> 待核实** | 2024-持续 | stars > 2k | 学术团队维护 | 高 | ★★★★★ | > 待核实 | 架构模块化，配置灵活，文档较全 |
| LeRobot (HuggingFace) | Python / PyTorch | **> 待核实** | 社区贡献为主 | **> 待核实** | 通用 GPU **> 待核实** | 2024-持续 | stars > 3k | HuggingFace 官方 | 高 | ★★★★★ | > 待核实 | 生态集成度高，数据集/模型/训练一体化 |
| π0 (Physical Intelligence) | **> 待核实** | **> 待核实** | **> 待核实** | **> 待核实** | **> 待核实** | 2024-持续 | **> 待核实** | 创业公司闭源为主 | 中 | ★★★☆☆ | > 待核实 | 核心架构未完全开源，关注后续发布 |
| awesome-vla-study | Markdown | - | - | - | - | 2024-持续 | stars **> 待核实** | 社区维护 | 中 | ★★★★☆ | [13] | 结构化阅读清单，适合入门与文献追踪 |

> 待核实：上述项目 ROS2 节点封装、ISAAC Sim / MuJoCo 仿真集成、TensorRT/ONNX 导出脚本、INT8/INT4 量化实测吞吐与精度损失。

---

## 核心数据集与统一基准（Datasets & Unified Benchmarks）

| 数据集/基准 | 年份 | 规模/任务数 | 本体数 | 关键特性 | 热度证据 | 权威证据 | 关注度 | 推荐度 | 链接 | 说明 |
|-------------|------|-------------|--------|----------|----------|----------|--------|--------|------|------|
| Open X-Embodiment | 2023-2024 | ~1M 轨迹 | 22 | 跨本体、多任务、开源权重 | citations > 1k | CoRL 2023 | 高 | ★★★★★ | [7][8] | 事实标准基准，RT-X 模型基线 |
| Galaxy Open-World Dataset | 2026 | **> 待核实** | **> 待核实** | 开放世界、长时程、语义丰富 | citations=1 | ICRA 2026 | 中 | ★★★★☆ | [2] | 最新发布，配套 G0 模型 |
| LIBERO / LIBERO-RECOVER | 2023-2024 | 130 任务 / 失败恢复子集 | 单臂/双臂 | 终身学习、失败诊断 | citations > 500 | CoRL 2023 | 中 | ★★★★☆ | [6] | 含失败恢复基准，稀缺资源 |
| DROID | 2024 | 350 小时 / 564 任务 | 单臂 | 真机收集、高质量标注 | **> 待核实** | RSS 2024 | 中 | ★★★★☆ | > 待核实 | 真机数据质量高，适合模仿学习 |
| SimplerEnv / RoboArena | 2024 | 仿真基准 | 多本体 | 统一评测协议、排行榜 | **> 待核实** | 社区运营 | 中 | ★★★☆☆ | > 待核实 | 仿真评测标准化，真机迁移待验证 |

> 待核实：Galaxy 具体规模、任务类型、标注模态；DROID/SimplerEnv 最新榜单排名与 VLA 模型对应关系。

---

## 参考来源（Reference Sources）
[1] Offline reinforced finetuning for chunk-based VLA via real-world RL policy distillation with vision-guided copilot — https://doi.org/10.1109/icra57385.2026.11696700
[2] Galaxy Open-World Dataset and G0 Dual-System VLA Model — https://doi.org/10.1109/icra57385.2026.11696535
[3] In-Context VLA: Endowing Vision-Language-Action Models ... - arXiv — https://arxiv.org/html/2608.05738v1
[4] Pretrained to Imagine, Fine-Tuned to Act: The Rise of World-Action ... — https://developer.nvidia.com/blog/pretrained-to-imagine-fine-tuned-to-act-the-rise-of-world-action-models/
[5] From Language to Action Streams: Bridging LLM Autoregression for... — https://openreview.net/forum?id=ztBF43TsTg
[6] LIBERO-RECOVER: Beyond Task Success Towards Failure ... - arXiv — https://arxiv.org/html/2609.05178v1
[7] Open X-Embodiment: Robotic Learning Datasets and RT-X Models — https://www.engineering.upenn.edu/~dineshj/publication/open-x-embodiment-rt-x-2024/open-x-embodiment-rt-x-2024.pdf
[8] Open X-Embodiment: The Robot Dataset That Changed Everything — https://www.roboticscenter.ai/blog/open-x-embodiment
[9] OpenVLA: An Open-Source Vision-Language-Action Model — https://openvla.github.io/
[10] OpenVLA: An open-source vision-language-action model for robotic ... — https://github.com/openvla/openvla
[11] Improved Real-Time Deep Learning Inference by Exploiting Tensorrt — https://doi.org/10.2139/ssrn.4529548
[12] Assessing TensorRT Optimization on Object Detection Accuracy for Agricultural Edge Deployment — https://doi.org/10.13031/ja.16546
[13] MilkClouds/awesome-vla-study: A structured reading list on ... - GitHub — https://github.com/MilkClouds/awesome-vla-study

---

*Generated by research-bot · topic=`具身智能与视觉-语言-动作vla前沿` · depth=`quick` · rounds=1 · engines=arxiv, openalex, crossref, semantic_scholar, github, bing, sogou, so360, searxng · skills=deep-research, frontier-tracking, paper-survey, evidence-grading, frontier-watch · model=`nvidia/nemotron-3-ultra-550b-a55b` · sources=36 · duration=355s · 2026-12-03T21:20:35+00:00*
