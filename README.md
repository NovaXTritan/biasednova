# BiasedNova: Detecting Cognitive Biases in Corporate SEC Filings

**TL;DR:** Companies exhibit sunk cost fallacy in their investment decisions but almost never admit it in regulatory filings. We built an NLP pipeline to find the gap — and out of 42 major US tech companies, only Meta Platforms was honest about it.

📄 Presented at **IIT Madras IndustriAI Conference** (Feb 2026)
📄 Working paper: "They Act But Don't Admit" (under preparation for journal submission)

---

## The Research Question

If sunk cost fallacy drives 8-9% of corporate divestiture decisions ([Guenzel, Journal of Finance 2025](https://doi.org/10.1111/jofi.13396)), why does it almost never appear in SEC filings where executives discuss their decisions under oath?

## What We Found

We analyzed **818 MD&A filings** (203 10-K, 615 10-Q) from **42 US tech/media companies** (2020-2025), producing **121,920 text chunks** for analysis.

**The headline finding:** Only **Meta Platforms** showed genuine sunk cost fallacy language in its filings — tied to Reality Labs' $73B+ cumulative losses at -874% operating margin. Every other company either avoided the language entirely or used one of five substitution strategies we identified.

**Detection rate:** 0.009% of all filing content contained genuine SCF indicators.

## Methodology Evolution (The Honest Version)

This project failed twice before it worked. We document all of it because the failures are methodologically important.

| Phase | Approach | Result |
|-------|----------|--------|
| **Phase 1** | FinBERT sentiment analysis on 436 bank earnings call transcripts | ❌ Failed — 78% neutral sentiment, bias-orthogonal. Earnings calls are legally scrubbed. |
| **Phase 2** | Keyword/lexicon matching on SEC MD&A filings | ⚠️ Partial — found 11 candidates, only Meta validated |
| **Phase 3** | Llama 3.1 8B on 121,920 chunks (40+ runs, 86+ hours) | ❌ Failed — 98% false positive rate (355 candidates, only Meta correct). Discovered <10B parameter models can't do counterfactual reasoning. |
| **Phase 4** | Hybrid: Regex pre-filter → Llama 4 Scout 17B semantic analysis | ✅ Working — dramatically reduced false positives. Meta validated with external triangulation. |

**Key methodological contribution:** We established that sunk cost detection requires counterfactual reasoning ("would a rational actor without this sunk investment continue?"), which is beyond the capability threshold of models under 10B parameters.

## False Positive Taxonomy

We categorized 344 false positives into five categories — this taxonomy is itself a contribution, as it maps how companies linguistically avoid sunk cost admissions:

1. **Forward-looking reframing** — recast past losses as future investment
2. **Market narrative deflection** — attribute decisions to external conditions
3. **Synergy language** — wrap continuation in strategic integration framing
4. **Optionality framing** — present commitment as preserving future options
5. **Stakeholder commitment** — invoke obligations to employees, communities

## Tech Stack

- **Data Collection:** SEC EDGAR API, 42 companies, 2020-2025
- **Text Processing:** LangChain RecursiveCharacterTextSplitter (6,000 char chunks, 500 overlap)
- **Detection Pipeline:** Regex pre-filter → Llama 3.1 8B (LM Studio) → Llama 4 Scout 17B (Groq API)
- **Validation:** Manual coding with Cohen's Kappa >0.7, external triangulation via financial news

## Meta Case Study

Meta Platforms is the only validated case because of a unique governance structure:
- **$73B+ cumulative Reality Labs losses** with -874% operating margin
- Zuckerberg controls **58% voting power** via dual-class shares
- This governance insulation may enable candor that other executives avoid
- External validation: analyst coverage, CNBC reporting, Forrester analysis all confirm the pattern

## What This Means

For **investors/PE/VC:** If companies don't disclose sunk cost thinking in filings, you need external behavioral signals to detect it.

For **regulators:** MD&A's "known trends and uncertainties" requirement (Reg S-K Item 303) has a massive blind spot around cognitive biases.

For **researchers:** The governance-disclosure gap (founder-controlled firms may be more honest) is a testable hypothesis for larger samples.

## Limitations

- 42 companies (US tech/media only) — needs cross-industry validation
- Descriptive analysis — formal hypothesis testing planned
- Single validated case — strong but not statistically generalizable
- LLM-dependent detection — results may vary across model versions

## Repository Structure

```
├── data/           # SEC filing processing pipeline
├── detection/      # Regex + LLM detection modules
├── analysis/       # False positive taxonomy, validation
├── paper/          # Working paper drafts
└── presentation/   # IIT Madras conference materials
```

> ⚠️ **Note:** Source code for the detection pipeline is maintained in a private repository. This repo contains the research documentation, methodology, and findings.

## Citation

If referencing this work:
> Kumar, D. (2026). "They Act But Don't Admit: Detecting Sunk Cost Fallacy in SEC Filings Using Hybrid NLP Pipelines." Working Paper. Presented at IIT Madras IndustriAI Conference.

---

*Built by [Divyanshu Kumar](https://github.com/NovaXTritan) — researching the gap between what companies do and what they say.*
