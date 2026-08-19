<div align="center">

# 📝 PeerCraft

**Dual-Track Academic Peer Review & Pre-Submission Critique Framework**
**顶刊标准的学术论文双轨审稿与投稿前自审框架**

*Crafting authentic, zero-AI-template peer reviews grounded in top-tier scientific journal standards.*
*打造真实、严谨、零 AI 模板痕迹的顶级期刊专家级同行评审与自审体系。*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/)
[![Standard: Nature/Elsevier/ACS/IEEE](https://img.shields.io/badge/Standard-Top--Tier%20Journals-purple.svg)](#)
[![AI-Style: Zero-Template](https://img.shields.io/badge/AI--Aesthetics-Zero--Template-orange.svg)](#)

[English](#-english) • [中文说明](#-中文说明)

</div>

---

# 🇬🇧 English

## 🌟 What is PeerCraft?

**PeerCraft** is an agentic framework and skill designed to draft, simulate, and refine **authentic, publication-grade peer review comments** for academic manuscripts across disciplines (e.g., Nature Portfolio, Elsevier, ACS, RSC, IEEE, Springer).

Unlike conventional AI tools that produce generic, mechanical summaries loaded with canned headers (such as `1. [Major Concern: Data Visualization]`), **PeerCraft** operates on a **Dual-Track Review System** and produces **line-number-first, natural, and scientifically rigorous critique reports**.

---

## 🏗️ Core Architecture: Dual-Track System

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PeerCraft Dual-Track Review System                     │
├──────────────────────────────────────┬──────────────────────────────────────┤
│    【 Track 1: Explicit Baseline 】   │    【 Track 2: Deep Logic Discovery 】 │
│         (Automated Compliance)       │     (Forensic Claim & Math Audit)    │
├──────────────────────────────────────┼──────────────────────────────────────┤
│ • Statistical formatting (p, t, F)   │ • Claim vs. Data Support Boundaries  │
│ • De-sensationalized academic tone   │ • Model Equations vs. Table Hand-Calc│
│ • Cross-matching (Highlights/SI)     │ • Temporal / Experimental Confounding│
│ • 2D vs. Pseudo-3D chart auditing    │ • Physical explanations of anomalies │
│ • Reference deduplication & DOIs     │ • Narrative consistency of drivers   │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### 1. 🔍 Track 1: Explicit Baseline Checks
- **Academic Tone & Phrasing**: Strips emotional, hyperbolic, or sensational vocabulary (`"particularly frightening"` $\rightarrow$ `"of significant concern"`). Corrects informal phrasing and grammar mismatches.
- **Cross-Section Consistency**: Cross-checks Highlights, Abstract, Results, and Supplementary Information (SI) to ensure claims, numbers, and sample identifiers match seamlessly.
- **Publishing Standards & Typography**: Enforces italicized statistical symbols (*p*, *t*, *F*, *n*, *R*²), rejects misleading pseudo-3D bar/pie charts, and resolves citation spacing and duplicate DOIs.

### 2. 🔬 Track 2: Dynamic Deep Logic Discovery
- **Claim-to-Result Discrepancies**: Verifies whether macroscopic/bulk measurements are improperly extrapolated to assert microscopic mechanisms, specific valence states, or systemic toxicity.
- **Model vs. Calculation Verification**: Extracts theoretical equations from the Methods section and performs hand-calculation checks against table values (e.g., catching unadjusted workplace vs. lifetime residential parameters).
- **Artifacts vs. Real Effects**: Audits multivariable analyses (PCA, clustering) for temporal confounding (e.g., asynchronous diurnal sampling masquerading as physical co-exposure).
- **Narrative Closure & Anomalies**: Identifies unexplained extreme values and ensures that dominant risk/performance drivers are thoroughly discussed in the main text rather than buried in the SI.

---

## 🚫 Zero AI-Template Output

PeerCraft strictly eliminates synthetic AI formatting:

| Traditional Generic AI Output (❌ AI-Flavored) | PeerCraft Output (✅ Expert & Authentic) |
| :--- | :--- |
| `1. [Major Concern: Data Visualization]`<br>The authors should improve Figure 2. The 3D bar chart is not good. Please change it to 2D. | `1. The use of three-dimensional (3D) bar charts in Figure 2 is not ideal for scientific data presentation. 3D charts introduce perceptual distortions and make it difficult for readers to accurately compare values... It is strongly recommended to reformat into standard 2D plots.` |
| `2. [Major Flaw: Formula Discrepancy]`<br>There is an inconsistency in Table S10. You used C/RfC instead of ADD/RfD. | `2. Lines 419-425, the HQ calculation is internally inconsistent. Main text Eq. 4-8 outlines an ADD/RfD framework, but Table S10 computes HQ = C/RfC without occupational time adjustments, leading to an artificial inflation...` |

---

## 🔄 Execution Workflow

```mermaid
flowchart LR
    A[Manuscript Input] --> B[Track 1: Baseline Scan]
    A --> C[Track 2: Deep Logic Penetration]
    B --> D[Synthesize Findings]
    C --> D
    D --> E[Expert-Grade Peer Review Report]
```

1. **Input Parsing**: Ingests manuscript text, tables, formulas, figure legends, or supplementary files.
2. **Track 1 Scan**: Verifies typographical rules, statistical italics, SI call-outs, tone, and cross-section harmony.
3. **Track 2 Audit**: Interrogates claims vs. data limits, re-checks formulas, checks sample timings, and flags narrative gaps.
4. **Report Formulation**: Generates a standard three-part report (Summary of Strengths $\rightarrow$ Numbered Specific Critiques with Line Numbers $\rightarrow$ Minor Corrections).

---

## 📂 Repository Structure

```tree
peercraft/
├── SKILL.md                          # Skill definition & system prompt
├── README.md                         # Bilingual documentation
├── LICENSE                           # MIT License
└── references/
    ├── baseline-common-checks.md     # Checklists for tone, SI, formatting
    ├── deep-logic-discovery.md       # Guide for claim-to-data logic penetration
    └── natural-comment-examples.md   # Real-world expert phrasing & benchmarks
```

---

## 🚀 Quick Start & Installation

### Option 1: AI Agent Skill (Antigravity / Claude Code / Cursor / Windsurf)
Clone or copy into your local skills directory:

```bash
git clone https://github.com/your-username/peercraft.git ~/.agents/skills/peercraft
```

### Option 2: Direct System Prompt for Any LLM
Load [`SKILL.md`](./SKILL.md) and [`references/`](./references/) directly into Claude 3.7 Sonnet, GPT-4o, Gemini 1.5/2.0 Pro, or DeepSeek-R1.

---

# 🇨🇳 中文说明

## 🌟 什么是 PeerCraft？

**PeerCraft** 是一个面向国际顶级期刊标准（如 Nature Portfolio、Elsevier、ACS、RSC、IEEE、Springer 等）的**双轨学术审稿与投稿前自审 AI 框架与技能系统**。

传统大模型在审稿时往往存在两大通病：
1. **浮于表面**：只会挑错别字或复述摘要，无法发现“正文公式与表格计算脱节”、“总量数据过度推断微观机理”等深层逻辑漏洞；
2. **AI 痕迹浓重**：机械堆砌概括性方括号标题（如 `1. [Major: xxx]`），语言生硬，缺乏真实期刊审稿人的专业语调。

**PeerCraft** 通过独创的**“双轨审查体系”**与**“彻底去 AI 模板化规范”**，既能地毯式排查显性规范，又能深度穿透科学逻辑，产出专业、自然、以行号为起点的专家级评审意见。

---

## 🏗️ 核心架构：学术审稿双轨体系 (Dual-Track System)

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                      学术审稿双轨审查体系 (Dual-Track System)                  │
├──────────────────────────────────────┬──────────────────────────────────────┤
│    【 轨道 1：共性显见问题基础审查 】  │    【 轨道 2：个性深层问题自主发掘 】 │
│         (Explicit Baseline Checks)   │     (Dynamic Logic & Claim Discovery)│
├──────────────────────────────────────┼──────────────────────────────────────┤
│ • 格式规范 (统计符号斜体/图表2D规范)  │ • 结果与结论是否真正匹配 (Claim vs Data) │
│ • 匹配与自洽 (亮点/摘要/结论/附录核对)│ • 理论模型公式与实际表格计算是否断层 │
│ • 学术措辞 (剔除情绪化词/学术用词纠偏)│ • 实验设计与时序安排是否存在混杂假象 │
│ • 出版细节 (SI缺失/文献重复/引用空格) │ • 反常离群数据是否给出合理解释       │
│                                      │ • 驱动核心结论的主导因子是否正文隐身 │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### 1. 🔍 轨道一：显性共性规范标准化扫描 (Explicit Baseline Checks)
- **学术语气去情绪化**：剔除恐慌、夸张或主观情绪词汇（如将 `"particularly frightening"` 改为 `"of significant concern"`），修正口语化与代词误用。
- **跨章节陈述自洽性**：严格比对 Highlights、Abstract、Results 与 Conclusion 核心数值与结论；核对正文引用的附录图表（如 Figure S5、Table S10）在 SI 中是否存在且编号一致。
- **格式与出版规范**：强制统计学符号斜体（*p*, *t*, *F*, *n*, *R*²）；坚决拒斥二维数据中使用伪 3D 图表；核查重复 DOI、未引文献与引用空格。

### 2. 🔬 轨道二：个性深层逻辑自主穿透 (Dynamic Deep Logic Discovery)
- **“结果-结论”匹配与边界审计**：审查是否存在“用宏观总量粗粒度数据过度推断微观价态机理”，或“用大颗粒体外负荷过度夸大全身吸收与系统毒性”。
- **理论模型与表格计算验算**：提取方法学公式，代入表格数据进行手算验算，排查“公式虚设、实际偷换为简易比值算法”或“未作时间/环境折算导致数值虚高”。
- **实验设计与时序混杂排查**：分析多变量降维（PCA/聚类）指标是否采自不同时间窗口（异步采样造成的排程假象，而非真实物理共暴露）。
- **反常离群值与叙事闭环**：指出未合理解释的反常极端数据；确保主导核心结论的关键变量在正文 Results 中有充分讨论，杜绝“附录是主角、正文只字不提”的叙事断层。

---

## 🚫 彻底去除 AI 模板痕迹

PeerCraft 杜绝一切机械式 AI 表达，采用国际期刊审稿人原生的行号优先表达：

| 传统 AI 审稿输出（❌ 模板感强、生硬） | PeerCraft 专家级审稿输出（✅ 自然地道、切中要害） |
| :--- | :--- |
| `1. [Major Concern: Data Visualization]`<br>The authors should improve Figure 2. The 3D bar chart is not good. Please change it to 2D. | `1. The use of three-dimensional (3D) bar charts in Figure 2 is not ideal for scientific data presentation. 3D charts introduce perceptual distortions and make it difficult for readers to accurately compare values... It is strongly recommended to reformat into standard 2D plots.` |
| `2. [Major Flaw: Formula Discrepancy]`<br>There is an inconsistency in Table S10. You used C/RfC instead of ADD/RfD. | `2. Lines 419-425, the HQ calculation is internally inconsistent. Main text Eq. 4-8 outlines an ADD/RfD framework, but Table S10 computes HQ = C/RfC without occupational time adjustments, leading to an artificial inflation...` |

---

## 💡 典型应用场景

1. **期刊审稿人（Peer Reviewers）**：快速生成逻辑严谨、措辞专业、建设性强的结构化同行评审报告；
2. **论文作者投稿前自审（Pre-submission Self-Audit）**：在正式投递顶刊前进行全方位“压力测试与排雷”，提前修复可能导致拒稿的硬伤；
3. **课题组文献汇报（Journal Club）**：辅助师生深度挑刺与批判性研读顶刊论文，培养严谨的科研思维。

---

## 🤝 Contributing / 参与贡献

欢迎提交 Issue 或 Pull Request 来丰富共性检查规则与深层逻辑案例！
Contributions, issues, and feature requests are welcome!

## 📄 License / 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。
