# Explicit Baseline Checks (显而易见的共性审查清单)

本清单汇总了学术论文中最常见、最容易被审稿人直接挑出毛病的显性规范与一致性问题。

---

## 1. 学术措辞与语气 (Academic Tone & Phrasing)

- **去情绪化修辞 (De-sensationalization)**：
  - 严禁在严肃科研论文中使用耸人听闻、恐慌性或主观情绪化词汇：
    - `frightening` / `terrifying` $	o$ *of significant concern* / *poses a serious risk*
    - `shocking discovery` / `astonishing` $	o$ *notable finding* / *unexpected observation*
    - `terrible pollution` $	o$ *severe contamination* / *elevated pollutant levels*
- **学术用词规范度**：
  - 纠正不规范或口语化用词：
    - `supersedes typical indoor settings` $	o$ *exceeds* / *surpasses*
    - `it's` (it is) 误用为物主代词 $	o$ *its*
    - `Toddler face` 单复数矛盾 $	o$ *Toddlers face*

---

## 2. 跨章节多处陈述匹配与前后一致性 (Cross-Section Consistency)

- **Highlights vs. Abstract vs. Conclusion 一致性**：
  - 检查三个核心位置列出的主要贡献者、关键数值、主要风险因子是否一致。
  - *常见漏洞*：Highlights 中写了 "A and B drove risk"，Abstract 中却只写了 "A"；或者摘要中的百分比与结论中的数值存在微小偏差。
- **正文与附录（SI）交叉引用完整性**：
  - 正文 call-out 的所有图表（Figure S1, S2... Table S1, S2...）必须在 SI 文件中实际存在。
  - 附录目录（SI Table of Contents）中的标题、序号必须与 SI 正文完全对应。
  - 表格中的采样点编号、工段编号必须唯一，严禁出现重复名称导致数据无法唯一定位。
- **无意文本重复 (Duplicated Paragraphs)**：
  - 检查是否存在同一段工况介绍、采样方法或分析描述被不小心粘贴了多次（如在方法部分出现 2 次，结果部分又出现 1 次）。

---

## 3. 格式、可视化与出版规范 (Formatting & Quality Control)

- **统计学符号斜体规范**：
  - 所有统计学参数符号在正文、图表和表格中必须为**斜体**：
    - $p$ (p-value), $t$ (t-test), $F$ (F-statistic), $n$ (sample size), $R^2$ (coefficient of determination), $r$ (correlation coefficient), $df$ (degrees of freedom), $z$ (z-score).
- **图表科学性与保真度**：
  - **拒斥伪 3D 图表**：二维科研数据（如普通柱状图、直方图）严禁使用 3D 渲染，避免透视变形与前后柱体相互遮挡。
  - **堆叠柱状图优于粗糙总饼图**：若研究核心包含空间/微环境/时间分异，严禁仅用一张全样品汇总的简单饼图应付，应要求作者改为按点位/时段展开的堆叠柱状图（Stacked Bar Charts）。
- **参考文献与引文规范 (Reference Auditing)**：
  - **重复 DOI**：检查文末参考文献列表中是否有不同条目共享了完全相同的 DOI。
  - **近重复文献**：检查同一作者、同一年份、同一题目的文献是否被分成了两个不同编号。
  - **孤立未引文献**：检查文末列表中是否存在正文从未 call-out 的文献（Uncited references）。
  - **引用空格**：检查正文引用括号前是否遗漏了空格（如 `contamination[12]` $	o$ `contamination [12]`）。
