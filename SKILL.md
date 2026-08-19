---
name: peercraft
description: >-
  Standardized academic peer review drafting and critique system grounded in universal
  scientific review methodology and top-tier journal standards (e.g., Nature Portfolio,
  Elsevier, ACS, RSC, IEEE). Use when the user wants to draft, polish, structure, or simulate
  peer review comments for any academic manuscript. Systematically checks explicit common issues
  (formatting, cross-matching, academic wording, SI integrity) while empowering the AI to
  dynamically discover paper-specific deep logic flaws, model-to-data discrepancies, and
  result-to-conclusion gaps. Outputs natural, professional peer reviews with line-number-first
  phrasing and NO synthetic title headers.
  Triggers on Chinese requests like 审稿意见、写审稿意见、规范化审稿、审稿维度、peer review、
  论文评审意见、审稿人意见、给论文提修改意见、审稿模板、审稿意见撰写、PeerCraft、peercraft.
---

# PeerCraft: Academic Peer Reviewer Skill (学术论文同行评审与审稿意见撰写技能)

本技能用于为学术论文撰写真实、专业、自然且具备顶级期刊专家水准的**同行评审意见（Peer Review Comments）**。

---

## 核心架构原则

审稿体系由**两大核心支柱**构成：

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                      学术审稿双轨审查体系 (Dual-Track System)                  │
├──────────────────────────────────────┬──────────────────────────────────────┤
│    【轨道 1：共性显见问题基础审查】   │    【轨道 2：个性深层问题自主发掘】   │
│         (Explicit Baseline Checks)   │     (Dynamic Logic & Claim Discovery)│
├──────────────────────────────────────┼──────────────────────────────────────┤
│ • 格式规范 (统计符号斜体/图表2D规范)  │ • 结果与结论是否真正匹配 (Claim vs Data) │
│ • 匹配与自洽 (亮点/摘要/结论/附录核对)│ • 理论模型公式与实际表格计算是否断层 │
│ • 学术措辞 (剔除情绪化词/学术用词纠偏)│ • 实验设计与时序安排是否存在混杂假象 │
│ • 出版细节 (SI缺失/文献重复/引用空格) │ • 反常离群数据是否给出合理解释       │
│                                      │ • 驱动核心结论的主导因子是否正文隐身 │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

1. **共性问题（显而易见的基础问题）标准化扫描**：按既定学术规范严查格式、图表、多节数据匹配、附录引用、学术语气与文字排版（见 [baseline-common-checks.md](file:///C:/Users/17690288008/.agents/skills/peercraft/references/baseline-common-checks.md)）。
2. **个性问题（每篇论文特有的科学逻辑）深度穿透**：由 AI 自主通读论文特有的实验、模型与数据，深挖其**“结果是否支撑结论”、“计算是否符合公式”、“逻辑是否存在漏洞”**（见 [deep-logic-discovery.md](file:///C:/Users/17690288008/.agents/skills/peercraft/references/deep-logic-discovery.md)）。
3. **输出格式彻底去除“AI模板感”**：
   - **严禁在每条意见开头加生硬的概括性标题**（如杜绝 `1. [Major: Data Visualization]` 或 `1. [Point Title: xxx]` 这种明显的 AI 痕迹）。
   - **每点具体意见直接以行号/图表位置开头（如 `lines 385-388, the manuscript ...` 或 `The use of 3D charts in Figure 2 is ...`），直奔科学实质与修改建议**。

---

## 一、 共性显见问题审查清单 (Explicit Baseline Checks)

审阅任何论文时，首先快速扫描以下确定性的规范问题：

1. **学术措辞与语气 (Academic Tone & Phrasing)**：
   - 检查并剔除主观、恐慌或情绪化词汇（如 *"particularly frightening"*, *"shocking"*, *"alarming discovery"*），要求替换为中立学术表达（如 *"of significant concern"*, *"represents a considerable threat"*, *"poses a serious risk"*）。
   - 纠正不地道或生硬的用词（如将 *"supersedes typical settings"* 改为 *"exceeds"* 或 *"surpasses"*；纠正代词误用如 *"it's"* $	o$ *"its"*）。
2. **多处陈述匹配与前后一致性 (Consistency & Cross-Matching)**：
   - **Highlights vs. Abstract vs. Conclusion**：核心数据和结论是否完全自洽（例如 Highlights 称两种物质主导风险，Abstract 却只写了一种）。
   - **正文与附录（SI）图表对应**：正文提及的图表（如 Figure S5, Table S10）在附录中是否存在、编号是否颠倒、样品点命名是否重复导致无法定位。
   - **文本段落无意重复**：检查是否存在同一段方法/背景描述在不同章节被不小心复制粘贴了多次。
3. **格式与出版规范 (Formatting & Typography)**：
   - **统计符号斜体**：全文所有的统计学符号（如 $p, t, F, n, R^2$ 等）是否按国际规范斜体书写。
   - **数据可视化规范**：严禁在二维数据中使用伪 3D 柱状图/饼图（造成透视畸变与遮挡，强制要求改 2D）；避免用笼统的总饼图掩盖不同点位/条件之间的空间或组间异质性（建议改用堆叠柱状图）。
   - **参考文献与引文核查**：查重重复 DOI、合并重复文献条目、删除文末未在正文引用的孤立文献、修正正文引用括号前缺失空格等排版问题。

---

## 二、 个性化逻辑与“结果-结论”匹配自主发掘 (Deep Logic Discovery)

对于每篇论文特有的专业内容，AI 必须自主深入分析其科学逻辑链条，重点针对以下深层逻辑进行发掘与提问：

1. **结果与结论是否真正匹配？（Do the results actually support the conclusions?）**
   - 检查论文在 Abstract / Conclusion 中声称的“重大发现/机理/风险”，是否有充分、直接的数据支撑。
   - 是否存在**“用宏观/粗粒度数据过度推断微观机理”**（例如仅测定总量就断言特定活性形态/价态的毒理机制，或宏观表征断言纳米级过程）？
   - 是否存在**“用体外/大颗粒负荷过度夸大全身吸收与系统毒性”**（混淆摄入负荷与实际跨屏障生物利用度）？
2. **理论模型与实际计算是否自洽？（Model-to-Calculation Consistency）**
   - 提取正文方法学给出的计算公式，反向代入表格中的数据进行手算验算。
   - 是否存在正文列了一套复杂的理论模型（如包含多项参数的暴露方程），表格却偷换成简单的比值算法？
   - 是否存在参数适用场景错配（例如未作时间折算直接套用基准值，导致计算结果产生非理性的膨胀）？
   - 是否存在模型底层假定被违背的情况（例如将不同作用机制、不同靶器官的指标进行简单线性相加）？
3. **关联分析是否存在实验设计带来的假象？（Artifacts vs. Real Effects）**
   - 检查多变量分析（如相关性、PCA 聚类）中的指标是否在相同时间/条件下采集。若为异步采样（不同时段分别测不同指标），指出该聚类反映的是操作排程/日变化假象，而非物理共生。
   - 检查高解释率（如 $>95\%$）是否源于输入变量本身的归一化共线性。
4. **反常离群数据与叙事完整性（Anomalies & Narrative Integrity）**
   - 数据中是否存在违背常理的反常高值/低值（如非源头点位出现源头级别的异常高浓度）？作者是否给出了合理解释？
   - 决定论文核心命运的关键变量/物质，是否在正文 Results 中被充分展开讨论？是否存在“附录里是绝对主角，正文结果中却只字不提”的叙事断层？

---

## 三、 标准审稿意见输出格式 (Standard Report Format)

审稿意见统一采用自然、地道、专家级的学术结构，**不使用生硬的概括性标题**：

```text
The manuscript titled “[Title of the Manuscript]” provides a comprehensive and [well-timed / integrated / pioneering] investigation into [core topic/system]. The study's approach, combining [Technique 1, Technique 2, and Technique 3], is [methodologically sound / impressive / valuable]. The findings regarding [Key Discovery 1] and [Key Discovery 2] are of substantial interest to the field of [Field]. The manuscript is generally well-structured and the dataset is compelling. However, there are several areas regarding [data interpretation / modeling / visualization / consistency] that require [moderate / major] revision before publication. Consideration of these points will significantly strengthen the manuscript.

1. The use of three-dimensional (3D) bar charts in Figure X is not ideal for scientific data presentation. 3D charts introduce perceptual distortions and make it difficult for readers to accurately interpret values and compare between bars, especially when some bars obscure others. It is strongly recommended that the authors reformat these graphs into standard two-dimensional (2D) plots.

2. Lines xxx-xxx, the manuscript reports that [describe specific claim or calculation]. However, [explain the discrepancy between formula and table, parameter mismatch, or logic flaw]. Please clarify which method was actually used and justify [the specific parameter or assumption].

3. Lines xxx-xxx, [Point out result-to-conclusion mismatch, overstatement, or lack of speciation/resolution nuance]. While the [measurement] indicates [phenomenon], the conclusion that [overstated claim] is not fully supported because [scientific reason]. It is suggested to [provide actionable modification, e.g., tone down the claim or provide bioavailability distinction].

4. Lines xxx-xxx, the multivariate analysis treats [Analytes A, B, and C] as a co-exposure structure. However, because these analytes were collected in different time windows (e.g., morning vs afternoon vs evening), this structure may reflect diurnal scheduling rather than true co-exposure. This limitation should be explicitly discussed, and strong co-occurrence claims restricted to co-sampled parameters.

5. Lines xxx-xxx, [Address counter-intuitive anomalies or key drivers omitted from Results text]. [Specific location] displays an anomalous concentration of [Substance], comparable to [Source location]. This unexpected observation requires a clear physical explanation. Furthermore, since [Substance] drives the overarching [risk/performance] conclusion, its distribution and sources must be thoroughly discussed in the main Results text rather than only in the SI.

6. Supplementary Material Discrepancies: There are significant discrepancies regarding the Supplementary Material. The text specifically cites Figure SX (Lines xxx) and Table SY (Lines xxx), but these appear to be missing or misnumbered in the provided SI file. In addition, Table 1 lists identical sample identifiers for distinct points. Please reconcile all call-outs and numbers.

7. Statistical Formatting: Throughout the manuscript, statistical symbols (such as p, t, F, n, R²) are presented in regular font (e.g., lines xxx, xxx). Standard scientific formatting requires that statistical symbols be italicized. Please correct this throughout the text and tables.

8. Scientific Tone and Minor Corrections:
- Line 81: The manuscript describes the risks as "particularly frightening". This wording is slightly emotional for a scientific paper; please use more neutral, objective language (such as "of significant concern" or "poses a serious risk").
- Abstract, Line 17: "aiming to characterize it’s abundance" should be "its abundance."
- Citations: There is a consistent formatting issue where in-text citations are not separated from the preceding word by a space (e.g., Lines 58-59). Please proofread carefully.
- Reference Auditing: References 9 and 29 share an identical DOI; References 22–23 do not appear to be cited. Please verify the bibliography.
```

---

## 四、 执行工作流 (Workflow)

1. **输入解析**：接收论文全文、摘要、图表、方法章节或审稿草稿。
2. **第一遍扫描：共性显见问题排查**：
   - 检查图表是否含 3D / 饼图掩盖空间异质性；
   - 检查 Highlights, Abstract, Results, Conclusion 核心数值与结论是否矛盾；
   - 检查 SI 附图附表引文是否存在、是否错乱；
   - 检查统计符号斜体、情绪化用词、引用空格与文献重合。
3. **第二遍穿透：个性逻辑与“结果-结论”深度审计**：
   - 追溯核心结论（Conclusion）是否有充分数据支撑，是否存在以宏观推断微观的断层；
   - 代入正文公式手算表格数据，检查参数与公式自洽性；
   - 检查实验采样时序是否存在混杂假象；
   - 检查反直觉异常数据是否解释，主导因子是否在正文中遗漏。
4. **生成审稿报告**：按照标准三段式输出，**每条具体问题直接先行号后内容，自然地道，杜绝生硬概括标题**。
