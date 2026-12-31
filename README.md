# ai4ic — IC design × AI agents · 芯片设计 × AI 智能体

**[English](#english) · [中文](#中文)** — click a language below to expand · 点击下方语言展开

🌐 **[ai4icer.github.io](https://ai4icer.github.io/)** — bilingual portal, auto-switches by IP · 双语门户站，按 IP 自动切换语言

<details open>
<summary><b>English</b></summary>

# ai4ic — IC design × AI agents

**Open infrastructure for phase-locked loops, analog design, and evidence-first AI agents.**

I build public datasets, behavioral models, and agent skills for integrated-circuit design — every number traceable, every claim checked against its source.

🌐 **[Explore PLL Atlas / 探索 PLL 图谱](https://ai4icer.github.io/phase-locked-loop-survey/)** · 📝 **[IC & AI notes](https://ai4icerblog.ai.studio/)** · 📄 **[PLL survey paper](https://ai4icer.github.io/phase-locked-loop-survey/paper/pll-survey.pdf)**

---

## Research directions

- **Phase-locked loops** — CPPLL, ADPLL, sub-sampling and injection-locked architectures; jitter, spurs, and FoM with stated integration bands
- **Analog / RF design with AI agents** — sizing, layout signoff, Virtuoso workflows, and deterministic checkers that keep agents honest
- **Evidence-first engineering** — silicon vs. simulation vs. estimate never mixed; missing data stays NR, never zero-filled

## Flagship projects

### 🗺️ [PLL Atlas](https://ai4icer.github.io/phase-locked-loop-survey/) — every silicon PLL, on one map
**1,205 silicon PLLs + 90 VCOs (2003–2026, 13 IEEE venues)**, explored interactively: power–jitter scatter with FoM diagonals, architecture families, spur analysis, and a *compare your design* percentile tool. Uniformly recomputed FoM, verified dataset, 11-page review paper, **updated weekly**.
→ [Live explorer](https://ai4icer.github.io/phase-locked-loop-survey/) · [Dataset & code](https://github.com/ai4icer/phase-locked-loop-survey) · [Survey figures](https://ai4icer.github.io/phase-locked-loop-survey/survey.html)

### 🔬 [ADPLL Lab](https://github.com/ai4icer/adpll-modeling) — fractional-N ADPLL, modeled openly
Pure-Python behavioral models with TDC/DCO non-idealities and Monte Carlo; **208 fs default operating point (model, not silicon)**; SystemVerilog / Verilog-AMS equivalents included.
→ [Repository](https://github.com/ai4icer/adpll-modeling) · [DOI](https://doi.org/10.5281/zenodo.25221871)

### 🔬 [CPPLL Lab](https://github.com/ai4icer/cppll-modeling) — integer-N & fractional-N charge-pump PLL, modeled openly
Pure-Python dual-mode behavioral models (fractional-N via MASH 1-1-1), aligned with ADPLL Lab in conventions and test discipline; **241.9 fs integer-N / 330.6 fs fractional-N at optimal bandwidth (model, not silicon)** — 100 Hz–20 MHz integration, 3.6 GHz output, 40 MHz reference (good tier), 66/66 tests.
→ [Repository](https://github.com/ai4icer/cppll-modeling)

### 🧰 [IC Skill Shelf](https://github.com/ai4icer/ic-agent-skills) — agent skills for chip design
**19 evidence-first skills** for Claude Code / Codex: RTL & verification, analog/RF sizing, layout signoff, Virtuoso workflows, paper research. Companion **[analog-checker-mcp](https://github.com/ai4icer/analog-checker-mcp)** ships deterministic PLL/analog checkers (phase-noise→jitter, spur mask, FoM, ADC/LDO/op-amp/EM/CDAC/thermal, claim verification) as CLI + MCP with 34 offline tests.
→ [IC skills](https://github.com/ai4icer/ic-agent-skills) · [Analog checkers](https://github.com/ai4icer/analog-checker-mcp)

## More open tools

| Project | What it does |
|---|---|
| [arxiv-paper-digest](https://github.com/ai4icer/arxiv-paper-digest) | Turns the daily arXiv firehose into a ranked reading list — TF-IDF centrality, keywords, optional searchable PDF archive |
| [ic-agent-skills / deepseek-search](https://github.com/ai4icer/ic-agent-skills/tree/main/skills/deepseek-search) | Zero-dependency DeepSeek search client + agent skill (merged from former `deepseek-search-skill`) — spend gate, no prompt leakage, one auditable Python file |
| [blog](https://ai4icerblog.ai.studio/) | IC & AI notes: PLL/ADPLL, analog design, AI tooling |

## Start here

- **Designing a PLL?** → [PLL Atlas](https://ai4icer.github.io/phase-locked-loop-survey/) to benchmark against 1,295 published designs, then [ADPLL Lab](https://github.com/ai4icer/adpll-modeling) / [CPPLL Lab](https://github.com/ai4icer/cppll-modeling) to model your loop.
- **Building design agents?** → [IC Skill Shelf](https://github.com/ai4icer/ic-agent-skills) for playbooks, [analog checkers](https://github.com/ai4icer/analog-checker-mcp) for ground truth.
- **Just reading?** → [IC & AI notes](https://ai4icerblog.ai.studio/).

## Principles

1. **Numbers carry their conditions** — integration band, reference tier, and exclusions stated next to every jitter/FoM figure.
2. **NR is not zero** — unreported stays unreported; nothing is imputed to make a plot prettier.
3. **Checks before claims** — a legal netlist, a clean DRC, or exit code 0 never counts as meeting spec.

<sub>Data CC-BY 4.0 (ETH-EECIS subset MIT, Davami &amp; Jang) · Code MIT · Updated continuously, PLL Atlas weekly</sub>

</details>

<details>
<summary><b>中文</b></summary>

# 中文版 · ai4ic — 芯片设计 × AI 智能体

**面向锁相环（PLL）、模拟电路设计与证据优先 AI 智能体的开源基础设施。** 所有数字可追溯、所有宣称可核查。

🌐 **[探索 PLL Atlas](https://ai4icer.github.io/phase-locked-loop-survey/)** · 📝 **[IC 与 AI 笔记](https://ai4icerblog.ai.studio/)** · 📄 **[PLL 调研论文](https://ai4icer.github.io/phase-locked-loop-survey/paper/pll-survey.pdf)**

## 研究方向

- **锁相环 PLL** — 电荷泵 PLL、全数字 ADPLL、亚采样与注入锁定架构；抖动、杂散与 FoM 均标注积分带宽
- **模拟 / 射频电路 + AI 智能体** — 尺寸设计、版图签核、Virtuoso 工作流，以及让智能体保持诚实的确定性检查器
- **证据优先工程** — 流片、仿真、估计三类口径绝不混排；未报告的数据保持 NR，绝不填零

## 旗舰项目

### 🗺️ [PLL Atlas 锁相环图谱](https://ai4icer.github.io/phase-locked-loop-survey/)
**1,205 颗流片 PLL + 90 个 VCO（2003–2026，13 个 IEEE 会议/期刊）**交互式探索：功耗–抖动散点与 FoM 等值线、架构族对比、杂散分析、「与你的设计对比」百分位工具。FoM 统一重算、数据集逐条核实、11 页综述论文、**每周更新**。

### 🔬 [ADPLL Lab](https://github.com/ai4icer/adpll-modeling)
分数分频全数字锁相环开源行为级模型：TDC/DCO 非理想性、蒙特卡洛，**208 fs 默认工作点（模型值，非流片）**，附 SystemVerilog / Verilog-AMS 等效模型。

### 🔬 [CPPLL Lab](https://github.com/ai4icer/cppll-modeling)
双模电荷泵锁相环开源行为级模型：纯 Python，整数分频 + 分数分频（MASH 1-1-1），与 ADPLL Lab 口径与测试纪律对齐；**241.9 fs 整数 / 330.6 fs 分数（最优带宽，模型值，非流片）**，积分带 100 Hz–20 MHz、3.6 GHz 输出、40 MHz 参考（good 档），66/66 测试通过。

### 🧰 [IC Skill Shelf 芯片设计智能体技能库](https://github.com/ai4icer/ic-agent-skills)
**19 个证据优先的智能体技能**（Claude Code / Codex）：RTL 与验证、模拟/射频设计、版图签核、Virtuoso 工作流、论文调研。配套 [analog-checker-mcp](https://github.com/ai4icer/analog-checker-mcp) 提供确定性 PLL/模拟检查器（相位噪声→抖动、杂散掩模、FoM、ADC/LDO/运放/EM/CDAC/热与宣称核查），CLI + MCP，34 个离线测试。

## 更多开源工具

- [arxiv-paper-digest](https://github.com/ai4icer/arxiv-paper-digest) — 把每日 arXiv 洪流变成排序阅读清单
- [ic-agent-skills / deepseek-search](https://github.com/ai4icer/ic-agent-skills/tree/main/skills/deepseek-search) — 零依赖 DeepSeek 中文检索技能（原 `deepseek-search-skill` 已并入 `ic-agent-skills`），带花费门禁与隐私护栏
- [IC 与 AI 笔记](https://ai4icerblog.ai.studio/) — PLL/ADPLL、模拟设计与 AI 工具

**关键词**：锁相环、PLL、ADPLL、全数字锁相环、CPPLL、电荷泵锁相环、模拟集成电路、射频芯片、芯片设计智能体、EDA、Virtuoso、抖动、相位噪声、FoM、开源数据集

</details>

## Star History / Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=ai4icer/phase-locked-loop-survey,ai4icer/adpll-modeling,ai4icer/cppll-modeling,ai4icer/ic-agent-skills,ai4icer/analog-checker-mcp&type=Date)](https://star-history.com/#ai4icer/phase-locked-loop-survey&ai4icer/adpll-modeling&ai4icer/cppll-modeling&ai4icer/ic-agent-skills&ai4icer/analog-checker-mcp&Date)

