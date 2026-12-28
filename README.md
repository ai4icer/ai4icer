# ai4ic — IC design × AI agents

**Open infrastructure for phase-locked loops, analog design, and evidence-first AI agents.**

I build public datasets, behavioral models, and agent skills for integrated-circuit design — every number traceable, every claim checked against its source.

🌐 **[Explore PLL Atlas](https://ai4icer.github.io/phase-locked-loop-survey/)** · 📝 **[IC & AI notes](https://ai4icer.github.io/blog/)** · 📄 **[PLL survey paper](https://ai4icer.github.io/phase-locked-loop-survey/paper/pll-survey.pdf)**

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

### 🧰 [IC Skill Shelf](https://github.com/ai4icer/ic-design-agent-skills) — agent skills for chip design
**11 evidence-first skills** for Claude Code / Codex: RTL & verification, analog/RF sizing, layout signoff, Virtuoso workflows, paper research. Companion **[analog-agent-skills](https://github.com/ai4icer/analog-agent-skills)** ships deterministic PLL/analog checkers (phase-noise→jitter, spur mask, FoM, claim verification) as CLI + MCP with 22 offline tests.
→ [IC skills](https://github.com/ai4icer/ic-design-agent-skills) · [Analog checkers](https://github.com/ai4icer/analog-agent-skills)

## More open tools

| Project | What it does |
|---|---|
| [arxiv-paper-digest](https://github.com/ai4icer/arxiv-paper-digest) | Turns the daily arXiv firehose into a ranked reading list — TF-IDF centrality, keywords, optional searchable PDF archive |
| [deepseek-search-skill](https://github.com/ai4icer/deepseek-search-skill) | Zero-dependency DeepSeek search client + agent skill — spend gate, no prompt leakage, one auditable Python file |
| [blog](https://ai4icer.github.io/blog/) | IC & AI notes: PLL/ADPLL, analog design, AI tooling |

## Start here

- **Designing a PLL?** → [PLL Atlas](https://ai4icer.github.io/phase-locked-loop-survey/) to benchmark against 1,295 published designs, then [ADPLL Lab](https://github.com/ai4icer/adpll-modeling) to model your loop.
- **Building design agents?** → [IC Skill Shelf](https://github.com/ai4icer/ic-design-agent-skills) for playbooks, [analog checkers](https://github.com/ai4icer/analog-agent-skills) for ground truth.
- **Just reading?** → [IC & AI notes](https://ai4icer.github.io/blog/).

## Principles

1. **Numbers carry their conditions** — integration band, reference tier, and exclusions stated next to every jitter/FoM figure.
2. **NR is not zero** — unreported stays unreported; nothing is imputed to make a plot prettier.
3. **Checks before claims** — a legal netlist, a clean DRC, or exit code 0 never counts as meeting spec.

<sub>Data CC-BY 4.0 (ETH-EECIS subset MIT, Davami &amp; Jang) · Code MIT · Updated continuously, PLL Atlas weekly</sub>
