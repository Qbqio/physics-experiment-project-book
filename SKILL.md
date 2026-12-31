---
name: physics-experiment-project-book
description: Use when the user needs to write, review, or improve a project book (研究报告) for physics experiment competitions — especially the National College Physics Experiment Competition (全国大学生物理实验竞赛). Also use when the user mentions "项目书", "竞赛报告", "研究报告", "参赛材料", or asks about competition document structure, writing standards, judging criteria, or how to present experimental data and innovations. This skill provides the standard structure, chapter-by-chapter writing guides, formatting norms, and common pitfalls based on a Newton’s rings case study.
---

# Physics Experiment Competition Project Book Writing Guide

## Overview

Use the current competition rules and template first. Treat the chapter structure, page counts and formatting below as suggestions. Do not invent readings, references, team contributions or awards. Mark missing evidence explicitly. It guides the writing process from structure planning through final polish.

The reference example is "基于图像识别的牛顿环智能测量系统" (2025, Innovation category, Topic 6: AI+Physics Experiment).

Read `references/example_analysis.md` for the full breakdown of the example.

## Standard Project Book Structure

A competition project book (研究报告) follows this 9-chapter structure:

```
封面 (Cover)
摘要 (Abstract) + 关键词 (Keywords)
目录 (Table of Contents)
第一章 问题剖析与AI/技术方案构建
第二章 设计原理
第三章 实验装置
第四章 设计方法
第五章 实验步骤
第六章 数据处理
第七章 实验总结与展望
第八章 成员分工
第九章 参考文献
```

### Page count target
- The example fits within 30-36 pages
- Each major chapter: 3-8 pages
- Data chapter is often the longest (raw data tables)

---

## Chapter-by-Chapter Writing Guide

### 封面 (Cover Page)

Must include:
- Competition full name and session number
- Document type: 研究报告
- Topic title and category (命题类/自选类)
- Topic number (if applicable)
- Team name
- Date (YYYY年MM月)

Keep it clean — no decorative elements beyond the competition logo.

### 摘要 (Abstract)

**Purpose**: A self-contained summary. A judge should understand the entire project from this alone.

**Structure** (4-sentence formula):
1. **Goal**: What problem does this project solve?
2. **Method**: What technical approach was used? Name specific tools (OpenCV, Arduino, Python, etc.)
3. **Key innovation**: What's the clever idea? (e.g., symmetric measurement to cancel errors)
4. **Results**: Quantitative outcome with precision claims

**Example pattern**:
> 本项目以[目标]为目标，设计并开发了[系统名称]。系统以[硬件基础]，通过[核心技术路径]，实现了[关键功能]。在[某方面]，采用[创新策略]，[解释为什么有效]。实验结果表明，[量化结果]，误差控制在[数值]以内。

**Keywords**: 5-7 terms, separated by Chinese commas (、). Cover: experiment name, core technologies, measurement targets.

### 目录 (Table of Contents)

Auto-generated. Ensure chapter/section numbering is consistent. Use leading dots (………) between title and page number.

### 第一章: Problem Analysis & Solution Design

**Purpose**: Convince the judge that (a) the problem is real and important, (b) your approach is the right one.

**Subsections**:
1. **题目解读** (Topic interpretation) — Restate the competition requirements in your own words. Show you understand what's being asked.
2. **题意理解** (Deeper analysis) — Explain WHY the topic matters. Connect to real-world limitations of traditional methods.
3. **选题背景** (Background) — Cite literature. Show industrial/scientific applications. Demonstrate the gap between current teaching apparatus and modern needs.
4. **目标** (Goals) — 4-6 specific, named goals (e.g., 装置体系化, 分析智能化, 数据可溯化). Each goal gets a paragraph explaining the approach and benefit.
5. **AI/技术的作用与优势** (Role of your technology) — Map each technology choice to a specific benefit. For AI projects: image recognition, intelligent control, voice interaction, data analysis, extensibility.

**Key writing principle**: Every claim must be traceable to either a cited reference or your own experimental data.

### 第二章: Design Principles

**Purpose**: Derive the core formulas. Show physical understanding.

**Must include**:
- Physical mechanism (e.g., thin film interference)
- Derivation from first principles to working formula
- Key assumptions stated explicitly (e.g., R >> d_k, so d_k² term is negligible)
- Final working equation in a prominent display

**Formula formatting**:
- Use `$$...$$` for display equations
- Number equations with `\tag{1}`, `\tag{2}`, etc.
- Define all variables immediately after first use
- Explain WHY each simplification is valid

### 第三章: Experimental Apparatus

**Purpose**: Show the physical reality of your project. Photos are mandatory here.

**Subsections**:
1. **装置总览** (System overview) — One photo of the complete setup + a flow diagram describing the signal/control chain
2. **观测装置** (Observation apparatus) — Individual component photos with labels (a)(b)(c). For each: what it is, why it was chosen, any modifications made
3. **驱动装置** (Drive/control apparatus) — Same pattern: photos + rationale

**Photo requirements**:
- Clear, well-lit, in-focus
- Label each component with (a)(b)(c) matching the text
- Show connections between components
- The complete assembled system must appear

**Circuit diagrams**: If using any electronic control, include the wiring diagram with pin labels.

### 第四章: Design Methods

**Purpose**: This is the "how it works" chapter — the longest and most technically dense.

**Subsections** (order by the signal/control flow):

1. **总体实验方案** (Overall scheme) — A block diagram showing hardware → software → data flow. Label every arrow.
2. **主要软件** (Software tools) — Table: icon/logo | name | purpose. List every tool used.
3. **仿真** (Simulation, if applicable) — Show simulation screenshots. Explain how physical formulas become interactive models.
4. **装置搭建** (Construction) — Photos of the build process. Emphasize tricky alignment steps (e.g., coaxial alignment of motor and microscope).
5. **运动控制/驱动** (Motion control) — Include key code snippets (with line numbers). Explain control parameters: step angle, microsteps, speed calibration.
6. **图像识别/核心算法** (Core algorithm) — This is the heart. Include:
   - Processing pipeline diagram
   - Preprocessing steps with justification
   - The key algorithm with code
   - How errors are handled/mitigated
   - Screenshots of the algorithm in action
7. **交互设计** (Interaction, if applicable) — Voice UI, GUI screenshots, hardware assembly steps.

**Code display rules**:
- Use monospace with line numbers
- Show only the critical function, not boilerplate
- Add brief Chinese annotations for key lines
- Reference the figure number in the caption below

### 第五章: Experimental Procedure

**Purpose**: Step-by-step instructions another person could follow to reproduce your results.

**Format**: Numbered list (1-7 steps typical). Each step should be actionable and specific:
- "钠光灯预热3-5分钟" not "预热光源"
- "将十字叉丝向左对至第35条暗条纹中央处" not "调整位置"

**Include**: Screenshots of the software interface at key steps. Show what the user should see.

### 第六章: Data Processing

**Purpose**: Prove your measurements are accurate and your analysis is rigorous. This is the chapter judges scrutinize most.

**Required subsections**:

1. **原始数据** (Raw data) — Full data table. Every measurement point. Row numbers, measured values, derived values.
2. **计算方法** (Calculation method) — Restate the working formula. Explain the data selection rationale (e.g., why rings 6-35, why not rings 1-5).
3. **不确定度分析** (Uncertainty analysis) — Explain the measurement model and assumptions. Include:
   - Type A uncertainty: u_A formula and calculation
   - Type B uncertainty: u_B formula with instrument error Δ
   - Combined uncertainty: u_C formula and result
   - Final result: R = value ± uncertainty (with proper significant figures)
4. **中间结果** (Intermediate results) — Summary tables showing computed values at each step.
5. **最终结果** (Final result) — Prominently displayed. Compare with known standard value if available.

**Table formatting**:
- Every table must have a numbered caption (表1, 表2...)
- Column headers must include units
- Align decimal points
- Use consistent significant figures

**Uncertainty propagation**: Derive sensitivity coefficients from the actual measurement model. For independent inputs, combine the standard uncertainties after multiplying each by its sensitivity coefficient. Include covariance terms for correlated inputs. State units and distinguish standard from expanded uncertainty.

**Validation**: Compare the result with an independent reference when available. Report the difference and its units. Separate the deviation from the uncertainty.

2. **误差分析** (Error analysis) — Categorize errors:

| Category | Examples |
|----------|----------|
| 仪器误差 (Instrument) | Image resolution, calibration accuracy, pixel-level uncertainty |
| 环境误差 (Environment) | Temperature drift, vibration, light source stability |
| 系统误差 (Systematic) | Lens pressure deformation, residual effects at small radii |

For each error source: name it → explain mechanism → estimate magnitude (if possible) → suggest mitigation.

### 第七章: Summary & Outlook

**Purpose**: Sell your project's value and vision.

**创新点 (Innovations)**: 4-5 points, each following this pattern:
> **从"A"到"B"的转变** (From X to Y transformation)
> Explanation of what changed, how it was achieved, and why it matters.

Each innovation should map to a specific pain point identified in Chapter 1.

**未来前景 (Future prospects)**: 2-3 concrete application scenarios beyond the current experiment. Be specific — name the industry or teaching context.

### 第八章: Member Contributions

List every team member with their specific, verifiable contributions. Avoid vague terms like "assisted with experiments." Use action verbs: designed, built, programmed, tested, wrote.

### 第九章: References

Use relevant, verified references. Format: numbered list [1], [2], ... with full author list, title, journal, year, volume(issue):pages. Mix of:
- Core technique references (e.g., OpenCV, Arduino applications)
- Domain-specific papers (e.g., Newton's rings measurement methods)
- Recent publications (last 3-5 years preferred)

---

## Judging Criteria Awareness

Use these points for self-review:

| Criterion | Weight signal | How to address |
|-----------|--------------|----------------|
| **Innovation** | High | Show a clear "before → after" transformation for each innovation |
| **Physical insight** | High | Derive formulas, explain assumptions, show you understand the physics |
| **Technical depth** | Medium-High | Code snippets, circuit diagrams, algorithm flowcharts |
| **Measurement rigor** | High | Complete uncertainty analysis (A+B+combined), error categorization |
| **Completeness** | Medium | All 9 chapters present, every figure/table has a numbered caption |
| **Presentation** | Medium | Clear photos, consistent formatting, readable font sizes in figures |
| **Reproducibility** | Medium | Detailed procedure, raw data included, standard values cited for validation |

---

## Common Mistakes to Avoid

| Mistake | Why it hurts | Fix |
|---------|-------------|-----|
| No uncertainty analysis | Judges see this as scientifically incomplete | Always include A+B+combined uncertainty |
| Vague innovation claims ("提高了精度") | Sounds like padding | State: "精度从 X 提升到 Y，相对误差 Z%" |
| Missing raw data | Can't verify your claims | Include full data tables in Chapter 6 |
| Formulas without derivation | Looks like you copy-pasted without understanding | Show the derivation from first principles |
| Blurry or dark photos | Suggests sloppy work | Retake with good lighting, label components |
| No comparison to standard values | Can't judge if your result is correct | Always compare to a known reference value |
| Overclaiming ("彻底解决") | Sounds unserious to experienced judges | Use measured language: "显著改善", "有效降低" |
| AI mentioned but not explained | "AI" is a buzzword if not grounded | Explain specifically WHICH AI technique, HOW it works, WHY it was chosen |
| Software screenshots too small to read | Can't verify your UI claims | Crop to the relevant portion, ensure text is legible |
| Member contributions too vague | Suggests uneven or unclear division of labor | Each member: 1-2 sentences with specific deliverables |

---

## Writing Workflow

When asked to write or improve a project book:

1. **Audit existing content**: Map what exists to the 9-chapter structure. Identify gaps.
2. **Prioritize gaps**: Uncertainty analysis > raw data > innovation narrative > photos > references
3. **Write chapter by chapter**: Start from Chapter 1 (sets the narrative), then Chapter 6 (the evidence), then fill in the rest.
4. **Polish**: Check all figure/table numbers are sequential. Verify all formulas are correctly typeset. Ensure consistency between abstract claims and conclusion results.

For a project at early stage (code complete, no data yet):
- Write Chapters 1-5 and 7-9 first
- Leave Chapter 6 as a template with formulas ready
- Fill in Chapter 6 after collecting experimental data
