# Newton’s Rings — Project Report Analysis

## Source

These notes analyze the structure of the report credited below. Example measurements and page counts describe that report only.
"基于图像识别的牛顿环智能测量系统" — 第十一届全国大学生物理实验竞赛（创新）
- Category: 命题类 题目6：AI+物理实验
- Team: Ring King
- Date: 2025年11月

## Chapter-by-Chapter Reference

### 封面
- Title format: "第十一届全国大学生物理实验竞赛（创新）" → "研究报告"
- Contains: 参赛题目, 参赛类别, 参赛编号, 小队名称, 日期
- Orange circular logo above "研究报告"

### 摘要 (Page 1)
- 4-sentence structure covering goal → method → key innovation → results
- Keywords: 5 terms covering experiment name, core techniques, measurement target
- Key claim: 曲率半径测量误差控制在0.001m以内

### 目录 (Page 2)
- 9 chapters, with subsection numbering (1.1, 1.2, etc.)
- Page numbers right-aligned with leader dots

### 第一章 (Pages 1-5): Problem Analysis
- 1.1 Restates competition requirements verbatim
- 1.2 Deep interpretation: connects requirements to their solution approach
- 1.3 Background: cites 3 references [1][2][3], industrial applications (microelectronics, LIGO), traditional method pain points
- 1.4 Five named goals: 装置体系化, 分析智能化, 数据可溯化, 观测自动化, 识别精确化, 位移线性化
- 1.5 AI roles: 5 categories each with specific technology mapping

### 第二章 (Pages 6-7): Design Principles
- Derivation from interference condition to final formula
- Key formula: R = (D_m² - D_n²) / (4(m-n)λ)
- States assumption: R >> d_k
- Justifies ring selection: rings 6-35 to avoid contact point deformation effects

### 第三章 (Pages 8-10): Experimental Apparatus
- 3.1 System overview with full flow description (voice → Arduino → motor → optics → camera → Python)
- 3.2 Observation apparatus: 3 component photos labeled (a)(b)(c)
- 3.4 Drive apparatus: 5 component photos + circuit diagram

### 第四章 (Pages 11-24): Design Methods
- 4.1 Block diagram: hardware → software → data flow
- 4.2 Software table: icon, name, purpose (5 tools)
- 4.3 GeoGebra simulation with interactive sliders
- 4.4 Construction: aluminum frame + coaxial alignment
- 4.5 Motor control: full Arduino code (71 lines), parameter table (200 steps/rev, 16 microsteps, 18°/s)
- 4.6 Ring recognition: pipeline (grayscale → threshold → binary → detection), code for update_stripe_count function
- 4.7 Voice interaction: hardware assembly (6 steps with photos), ESP32 configuration, WiFi setup

### 第五章 (Page 25): Experimental Procedure
- 7 numbered steps
- Each step is specific and actionable
- Includes software interface screenshot

### 第六章 (Pages 26-29): Data Processing
- **6.1**: Raw data table (80+ rows), calculation formulas (9)-(15), intermediate results tables, final result: R = 1016.2 ± 1.6 mm
- **6.2**: Error analysis in 3 categories with specific mechanisms

### 第七章 (Pages 30-31): Summary
- 5 innovations, each following "从X到Y的转变" pattern
- 3 future application scenarios (teaching, research, industry)

### 第八章 (Page 32): Member Contributions
- 5 members, each with 1-2 lines of specific contributions

### 第九章 (Page 33): References
- 12 references, numbered [1]-[12]
- Mix of measurement techniques, Arduino/OpenCV applications, Newton's rings papers
- Publication years range from 2011 to 2025

## 审阅时需要核实的地方

摘要中的误差上限和第六章的测量结果应对照同一参考值复核。如果参考值是 1.000 m，1016.2 mm 与它相差 16.2 mm。结果中的 ±1.6 mm 不能单独证明误差小于 1 mm。撰写自己的报告时，应标明参考值的来源、测量条件及不确定度的含义。

## Writing Patterns to Emulate

### The "From-To" Innovation Pattern
Each innovation is framed as a transformation:
> 从"人眼辨识"到"机器视觉"的转变
> From "human eye identification" to "machine vision"

This immediately communicates the value proposition.

### Quantitative Claims
Every claim is backed by numbers:
- "电机持续转动20秒可精确驱动目镜横向移动1mm"
- "曲率半径测量误差控制在0.001m以内"
- Not "高精度" but "微米级精确控制"

### Physical Justification for Design Choices
- Why rings 6-35? Because ring 0-5 are affected by contact point deformation
- Why symmetric measurement? Because it cancels motor acceleration errors
- Every design choice has a physical reason stated

### Table/Figure Rigor
- Every table: 表N + descriptive title
- Every figure: 图N + descriptive title
- Total: ~30 figures, ~6 tables
- Pages with only text are rare; most pages have at least one visual element

## Key Takeaways for Writing

1. **Check the abstract against Chapter 6.** Write these twice as carefully.
2. **Photos are not optional.** Every hardware component needs a clear photo.
3. **Explain uncertainty** and state which measurements contribute to it.
4. **The "from-to" pattern** is the most effective way to communicate innovation.
5. **Quantify everything.** Replace all adjectives with numbers.
6. **Physical reasoning** behind every design choice separates top projects from average ones.
