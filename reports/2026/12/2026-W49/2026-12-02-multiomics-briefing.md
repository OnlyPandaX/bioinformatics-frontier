# 多组学研究简报
**2026年12月2日（周三）| 近48小时精选**

> 检索窗口：2026-11-29 23:31 UTC ~ 2026-12-01 23:31 UTC | 数据源：Nature 系列、ArXiv q-bio.GN/q-bio.QM/q-bio.CB、bioRxiv、medRxiv

## 整体趋势评述

本期研究共同指向从单一模态、静态关联转向多视角与空间上下文建模：生成模型尝试从表达重建组织结构，跨模态模型则将染色质、转录组及细胞发育动力学放入统一推断框架。AI 的价值也开始从拟合既定任务扩展到适配新型实验平台和加速质谱解析；但跨队列外部验证、预测不确定性及实验因果验证，仍决定这些方法能否从基准性能走向可靠应用。

## 精选论文

### 论文 1：用多视角突变特征改进泛癌 HRD 与铂类反应预测

**标题**：Multiview learning of mutational patterns improves pancancer prediction of homologous recombination deficiency and platinum response

**作者**：Andy Jialun Wu, Aakansha Narain, Hannan Wong, Vedant Sandhu, Akila Perera, Ziwei Meng, C. Pawan K. Patro, Vaibhav Rajan, Peter Van Loo, Anand D. Jeyasekharan, Ashok R. Venkitaraman, Jason J. Pitt  
**通讯作者 / 机构**：Jason J. Pitt（Crossref 标注为通讯作者）；Nature 页面列有新加坡国立大学癌症科学研究所等多家机构。通讯作者与单位的逐一对应未从公开元数据独立确认。  
**期刊**：Nature Genetics | **在线发表日期**：2026-11-30 | **DOI**：10.1038/s41588-026-02861-y  
**链接**：[Nature 文章页](https://www.nature.com/articles/s41588-026-02861-y) | [DOI](https://doi.org/10.1038/s41588-026-02861-y)

**一句话概要**：融合多类基因组突变模式，识别传统 HRD 指标易漏掉的肿瘤。

**主要贡献**：
- 提出 HRD-Fuse，以注意力融合与对比学习联合建模单碱基替换、插入缺失、结构变异和拷贝数特征。
- 在 3,164 例泛癌队列中，报告 HRD 分类 AUROC 为 0.969，高于 CHORD 的 0.909 和 HRDetect 的 0.895；对低微同源缺失比例 HRD 病例也有更好识别能力。
- 将模型微调用于铂类治疗反应预测，在独立队列及交叉验证中显示潜力，提示仅依赖 BRCA 相关突变疤痕可能不足以覆盖泛癌情形。

**🔍 Critical 简评**：⭐⭐⭐⭐  
现有 HRD 工具多依赖特定突变疤痕或 BRCA 相关癌种训练，容易漏掉突变表现较弱、机制不同的病例。HRD-Fuse 的关键推进是联合学习四类突变视角间的关系，并以跨队列测试和治疗反应任务检验表示的可迁移性。需要注意的是，训练标签主要按 BRCA1/2 双等位失活定义，并非 HRD 的完整生物学真值；铂类反应任务的 F1 在未微调测试中仍有限，且个别外部队列样本较小。后续应在前瞻性、多中心且覆盖更多 HRR 机制的队列中校准阈值，并评估测序与变异分析流程变化对性能的影响。

---

### 论文 2：以生成式 AI 从单细胞表达重建组织空间

**标题**：Tissue reconstruction with generative AI

**作者**：Tingyang Yu, Chanakya Ekbote, Nikita Morozov, Antonio Herrera, Jiashuo Fan, Albert Dominguez Mantes, Salvatore Novello, Hilal Lashuel, Pascal Frossard, Stéphane d’Ascoli, Gioele La Manno, Maria Brbić  
**通讯作者 / 机构**：Maria Brbić（Crossref 标注为通讯作者）；文章列出的机构包括 EPFL、Meta AI 和 Swiss Institute of Bioinformatics。逐一作者机构映射未从 Crossref 元数据确认。  
**期刊**：Nature Methods | **在线发表日期**：2026-12-01 | **DOI**：10.1038/s41592-026-03332-2  
**链接**：[Nature 文章页](https://www.nature.com/articles/s41592-026-03332-2) | [DOI](https://doi.org/10.1038/s41592-026-03332-2)

**一句话概要**：从解离细胞的表达谱生成其在组织中的可能空间位置。

**主要贡献**：
- 提出 LUNA 扩散模型，从空间转录组学习组织空间先验，再仅凭单细胞表达推断细胞坐标。
- 在跨小鼠 MERFISH 脑图谱测试中重建 123 万个细胞，并将方法应用于 108 万个解离小鼠中枢神经系统细胞。
- 将模型用于补全 Slide-tags 中未成功定位的细胞核；小鼠胚胎样本中报告空间数据增补最高 95.5%，并展示生成结果的不确定性估计。

**🔍 Critical 简评**：⭐⭐⭐⭐  
解离测序保留了细胞表达，却丢失原位邻域和组织结构；传统映射方法往往依赖单一参考切片，遇到切片形态或细胞类型变化时易受影响。LUNA 将多个切片的空间先验用于生成坐标，并在跨动物脑图谱、未见细胞类别和 Slide-tags 数据上评估，推进点在于从参考映射转为带不确定性的生成式重建。预测坐标并非实验测得的真实位置，模型仍受训练组织空间先验约束；主要大规模验证集中于小鼠脑，人体黑色素瘤展示规模有限。后续需要在更多器官、物种和独立空间平台上验证，并测试高不确定性预测能否指导实验补测。

---

### 论文 3：用流匹配模型加速糖链结构解析

**标题**：GlycoGen: Glycan Structure Prediction with Crystallizing Flows

**作者**：Romain Lacombe  
**机构**：arXiv 页面未列作者机构，无法核实。  
**平台**：arXiv（q-bio.QM；另列 cs.AI、cs.LG、q-bio.BM） | **提交日期**：2026-11-30 12:02 UTC | **arXiv ID**：2611.40991  
**DOI**：10.48550/arXiv.2611.40991（arXiv 页面注明 DataCite 注册待完成）  
**链接**：[arXiv 条目](https://arxiv.org/abs/2611.40991v1) | [DOI](https://doi.org/10.48550/arXiv.2611.40991) | [代码与基准](https://github.com/rlacombe/GlycoGen)

**一句话概要**：以并行生成从串联质谱预测糖链结构，降低推理延迟。

**主要贡献**：
- 提出 5,000 万参数的 GlycoGen 离散流匹配模型，并设计无需重新训练的 Crystallizing Flows 采样器。
- 在 76,774 张 CandyCrunch v2 谱图上，摘要报告单次生成 top-1 准确率为 90.19%，17 次迭代为 92.67%。
- 相较自回归基线 GlycoBART，摘要报告准确率提升 11.7 个百分点、推理加速 14 至 61 倍；arXiv 页面注明论文已被 NeurIPS 2026 接收。

**🔍 Critical 简评**：⭐⭐⭐⭐  
糖基化广泛参与细胞信号和免疫过程，但糖链不能像核酸一样由模板直接读取，结构解析因而依赖串联质谱及计算推断。GlycoGen 以并行生成替代逐 token 解码，并用结晶式采样减少迭代次数，针对高通量质谱的处理延迟提出了直接改进。当前摘要中的准确率来自单一公开基准，无法据此判断跨仪器、实验批次和低丰度糖链的稳健性；单步速度与多步结构精度之间也仍有取舍。下一步值得关注独立实验室复现、跨平台外部测试，以及以预测置信度筛选需人工或实验复核的谱图。

---

### 论文 4：让智能体适配空间多组学新实验平台

**标题**：A self-evolving agentic AI system for spatial multi-omics analysis

**作者**：Yilong Qu, Yan Cui, Nicholas Konz, Yinuo Xu, Sheng Wang, Tianlong Chen, Yanxiang Deng, Qi Long  
**通讯作者 / 机构**：bioRxiv 页面将 Qi Long 列为通讯联系人；作者单位包括 University of Pennsylvania 与 University of North Carolina at Chapel Hill。  
**平台**：bioRxiv（预印本，v1；bioinformatics） | **首次发布日期**：2026-11-30 | **DOI**：10.64898/2026.11.28.769826  
**链接**：[bioRxiv 文章页](https://www.biorxiv.org/content/10.64898/2026.11.28.769826v1) | [DOI](https://doi.org/10.64898/2026.11.28.769826) | [bioRxiv API 记录](https://api.biorxiv.org/details/biorxiv/10.64898/2026.11.28.769826/na/json)

**一句话概要**：让分析智能体为训练时未见的空间多组学平台组合工具与流程。

**主要贡献**：
- 提出 ConTexture，通过技能演化和工具扩展，为未见过的空间多组学实验构建分析流程。
- 建立 CoAxBench，覆盖 7 种检测平台和 35 项任务；摘要报告 ConTexture 的任务全检查通过率为 81.0%，高于次优系统的 68.6%。
- 在 Slide-GoTags 和 Patho-DBiT 两种新平台上复现既有分析，并进一步提出和检验生物学假设。

**🔍 Critical 简评**：⭐⭐⭐⭐  
空间组学平台迭代迅速，手工流程和固定管线难以及时覆盖新型检测技术，通用语言模型又缺少可验证的领域工具链。ConTexture 将工具发现、流程组合与评测基准纳入同一系统，价值在于尝试把“适配新平台”作为可测量任务，而非只展示自动化演示。摘要报告的 81% 是特定基准的检查通过率，不等同于生物结论准确率；新平台展示数量为两种，智能体提出的假设仍需独立实验验证。后续应公开更细粒度失败分类、跨团队复现结果和工具调用审计，并区分代码执行正确性与科学推断有效性。

---

### 论文 5：从未配对单细胞多模态数据学习发育动力学

**标题**：scMultiSDE: Learning stochastic developmental dynamics from unpaired multimodal single-cell data

**作者**：Hanwen Xing, Christopher Yau  
**通讯作者 / 机构**：Christopher Yau（bioRxiv 页面列为通讯联系人）；Nuffield Department of Women's & Reproductive Health, University of Oxford。  
**平台**：bioRxiv（预印本，v1；bioinformatics） | **首次发布日期**：2026-11-30 | **DOI**：10.64898/2026.11.28.769723  
**链接**：[bioRxiv 文章页](https://www.biorxiv.org/content/10.64898/2026.11.28.769723v1) | [DOI](https://doi.org/10.64898/2026.11.28.769723) | [bioRxiv API 记录](https://api.biorxiv.org/details/biorxiv/10.64898/2026.11.28.769723/na/json)

**一句话概要**：联合未配对多模态单细胞数据，估计随发育时间变化的潜在状态。

**主要贡献**：
- 提出 scMultiSDE，以多模态变分自编码器对齐各模态的潜变量分布，并用神经随机微分方程描述发育动力学。
- 不要求细胞级配对，在四个公开多组学发育数据集中，摘要报告其在 27 项比较中的 23 项排名第一或第二。
- 在超过 24 万个细胞核的人类前额叶皮层图谱中整合多模态信息，并报告仅用染色质可及性也能恢复部分已知发育表达程序。

**🔍 Critical 简评**：⭐⭐⭐⭐  
多模态发育数据通常来自不同细胞和不规则时间点，依赖逐细胞配对的动态模型既难获得匹配，也可能难扩展。scMultiSDE 以分布级对齐代替细胞级对应，并通过随机微分方程表达潜在状态随时间的变化，在规模和数据条件上针对了实际难点。摘要所述排名以既有基准为主，不能证明推断出的轨迹方向具有因果性；潜空间对齐与时间采样设计也可能影响重建结果。未来应结合谱系追踪、时间序列扰动和独立供体队列，评估轨迹方向及跨组织迁移能力。

## 检索与筛选说明

- 窗口按执行时刻计算为 2026-11-29 23:31 UTC 至 2026-12-01 23:31 UTC；Nature 在线日期和 Crossref 日期用于核对日期、题名、期刊、作者及 DOI。
- ArXiv 通过官方 q-bio.GN、q-bio.QM、q-bio.CB 分类记录检索，并用条目提交历史确认 GlycoGen 的提交时间；arXiv-issued DOI 的 DataCite 注册状态按条目原文注明。
- bioRxiv 使用其独立 `details/biorxiv` API 检索并核对版本、日期、标题、作者和摘要。API 日期字段只有日级精度，不能进一步确认某条记录的具体发布时间；报告保留平台日期，不推断时分。
- medRxiv 使用其独立 `details/medrxiv` API 查询时连续返回 HTTP 500（空响应），因此无法核实该平台本窗口记录；不将接口故障解释为没有论文。
- 按本地 `sent-papers.json` 的 DOI/标题去重，排除了前一日已发送的论文。主要贡献和 Critical 简评依据期刊文章内容或预印本摘要；bioRxiv 预印本尚未经过同行评审。
- 本简报使用 AI 辅助检索、信息整理和中文撰写；所有列出的论文元数据均链接至平台原始记录或 DOI 页面。

*Generated by multi-omics-briefing v1.7.0*  
*搜索时间窗口：2026-11-29 23:31 UTC ~ 2026-12-01 23:31 UTC*
