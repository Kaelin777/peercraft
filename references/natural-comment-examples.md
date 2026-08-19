# Natural Reviewer Phrasing & Real-World Examples (自然地道的专家审稿意见范例)

本文件收录顶级期刊专家审稿中地道、干练、无 AI 腔调的真实表达范式。

---

## 核心风格规则：
1. **不加概括性中括号标题**：直接按编号开始，先指出行号/位置，再切入问题。
2. **事实陈述 + 机理解析 + 建设性建议**：明确指出哪里有问题、为什么科学上不严密、作者应该怎么修改。

---

## 真实范例对比

### ❌ 典型 AI 腔调（生硬、机械）：
```text
1. [Major Concern: Data Visualization in Figure 2]
The authors should improve the visualization. The 3D bar chart is not good. Please change it to 2D.

2. [Major Concern: Risk Assessment Inconsistency in Table S10]
There is an inconsistency in the formula. The authors used C/RfC instead of ADD/RfD. This is wrong.
```

### ✅ 自然地道的专家审稿表达（推荐）：
```text
1. The use of three-dimensional (3D) bar charts in Figure 2 and 4 is not ideal for scientific data presentation. 3D charts can introduce perceptual distortions and make it difficult for the reader to accurately interpret values and compare between bars, especially when some bars obscure others. It is strongly recommended that the authors reformat these graphs into standard two-dimensional (2D) plots.

2. lines 419-420, the manuscript reports that the "average weight of detected iMP was around 0.24 µg/particle." Presenting a range of calculated particle weights (e.g., minimum to maximum, or including a standard deviation) would be significantly more informative.

3. lines 572-573, the study estimates a high EDI for toddlers (38.17 MPs/kg/day) based on particles >50 µm. While this highlights a significant exposure route, the discussion on health risks (Lines 610-625) should be more nuanced regarding particle size. Particles larger than 50 µm are generally less likely to translocate across biological barriers compared to smaller microplastics (<10 µm). It is suggested that the authors explicitly discuss the difference between "ingestible load" and "bioavailable fraction" to avoid overstating the systemic toxicity risk of these specific larger particles, while still acknowledging the potential for gut inflammation.

4. The HQ calculation is internally inconsistent and inflated. The main text (Eq. 4–8) describes an ADD/RfD framework with inhalation rate, body weight, exposure frequency, etc., but Table S10 states HQ = C/RfC. The numbers follow S10: Mn = 58.1 µg·m⁻³ ÷ RfC (0.05 µg·m⁻³) = 1,162, i.e. the raw workplace concentration is compared against a residential, continuous-lifetime RfC with no occupational time adjustment. Please clarify which method was actually used, delete or reconcile the unused equations, and justify applying residential RfCs to an 8-h occupational exposure. As written, the HQ magnitudes (>10³) are not interpretable.

5. The hazard index sums HQs across unrelated target organs. Mn (neurological), fluoride (skeletal), and the metals are added into a single HI. Dose addition is only appropriate within a common target organ, so the ΣHQ overstates cumulative hazard. Please group HI by target-organ system.

6. The PCA co-exposure interpretation is confounded by sampling time. VOCs (08:00–10:00), phthalates (10:00–16:00), PFAS (08:00–14:00), and metals/anions (16:00–22:00) were collected in different windows, yet the PCA treats their joint loadings as co-emission structure. Some of that structure reflects diurnal scheduling, not co-exposure. This limitation should be stated, and strong co-occurrence claims restricted to co-sampled analytes. Please also specify the PCA input matrix and whether variables were log-transformed/autoscaled.

7. Supplementary Material Discrepancies: There are significant discrepancies regarding the Supplementary Material that must be resolved. The text specifically cites Figure S5 (Scree plot, Lines 520-521) and Figure S6 (PCA score plot, Line 530) as key evidence for the multivariate analysis. However, these figures appear to be missing from the provided Supplementary Material file. Please ensure all cited figures are included and correctly ordered.

8. Statistical Formatting: Throughout the manuscript, the statistical symbol "p" (p-value) is presented in regular font (e.g., lines 309, 319, 347, 359). Standard scientific formatting requires that statistical symbols (such as p, t, F, n) be italicized. Please correct this throughout the text and figures.

9. Minor Corrections:
- Abstract, Line 17: "aiming to characterize it’s abundance" should be "its abundance."
- Highlights: "Toddler face the highest exposure" should be "Toddlers face..."
- Line 81: Replace the emotional word "particularly frightening" with neutral terms like "of significant concern" or "poses a serious risk".
- Citations: There is a consistent formatting issue where in-text citations are not separated from the preceding word by a space (e.g., Lines 58-59, Line 153). Please proofread carefully.
- Reference Auditing: References 9 and 29 share an identical DOI (10.1021/acs.est.5b04983); references 22–23 do not appear to be cited.
```
