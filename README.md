# Agent Reliability Engineering (ARE) in AI Agentics
### Continuous Canonical Governance from Dev-Time to Runtime Verification (The Velocis Protocol / D-DSKA)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24860313.svg)](https://doi.org/10.5281/zenodo.24860313)
[![All Versions DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24860312.svg)](https://doi.org/10.5281/zenodo.24860312)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--9101--792X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0008-9101-792X)

**Author:** Hiury Lúcio Silva — Federal University of Goiás (UFG)  
**Published:** December 5, 2026 | **Version:** `1.0.0-phase1` (Architectural Working Paper / Technical Report)  
**Full Text (Open Access):** [Read on Zenodo](https://doi.org/10.5281/zenodo.24860313) | [Download PDF](./paper/HIURY_L_S_Agent_Reliability_Engineering_in_AI_Agentics.pdf)

---

## Abstract

The integration of Large Language Models (LLMs) into software engineering has transformed code synthesis, yet introduced a critical vulnerability: the inherently stochastic nature of probabilistic generators in adhering to structural contracts and design specifications. Current practices attempt to mitigate these failures through prompt engineering or recursive stochastic review (*LLM-as-a-judge*), triggering costly rework cycles and excessive token consumption.

This paper formalizes **Agent Reliability Engineering (ARE)** applied to agentic AI systems (**AI Agentics**) through **Continuous Canonical Governance** (the *Velocis Protocol / D-DSKA*), an architecture that operates primarily at development time (*dev-time*) and extends principles of Runtime Verification (RV) and *models@run.time* across the full lifecycle. We propose that deterministic verifiers anchored in a synchronized canonical model bound probabilistic uncertainty from *dev-time* to *runtime*.

---

## Key Empirical Highlights (Phase 1 — Exploratory Benchtop Demonstration, $n = 1$)

* **Shift-Left & Defect Metrics:** Retrospective *shift-left* ratio of **44:1** (44 corrective commits retained pre-merge versus 1 post-merge across 182 exclusively authored work packages, of which 120 introduced new features), with an escaped defect rate of **1/120 (~0.83%)** and **1/182 (~0.55%)** post-merge rework.
* **Canonical Grounding (B22 Repo-RAG):** Aggregate context traffic reduction of **−93.72%** (15.93× factor; per-query median of 14.77×, $n = 76$).
* **Deterministic Verification (B12):** Linear-time $\mathcal{O}(|\Delta|)$ existential citation and path verification at the repository boundary.
* **AI FinOps ($n = 65$):** Session cost correlated nearly linearly with request volume ($r = 0.9542$; Spearman $\rho = 0.9772$).

Finally, we formalize a multi-arm controlled experimental design ($A_0\text{–}A_5$) for causal validation in Phase 2.

---

## How to Cite

If you reference this work in your research or engineering architecture, please cite the official Zenodo record:

**APA:**
> Silva, H. L. (2026). *Agent Reliability Engineering (ARE) in AI Agentics - HIURY L.S.* (Version 1.0.0-phase1) [Working paper]. Zenodo. https://doi.org/10.5281/zenodo.24860313

**BibTeX:**
```bibtex
@misc{silva2026are_velocis,
  author       = {Silva, Hiury Lucio},
  title        = {Agent Reliability Engineering (ARE) in AI Agentics - HIURY L.S.},
  year         = {2026},
  month        = dec,
  version      = {1.0.0-phase1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24860313},
  url          = {https://doi.org/10.5281/zenodo.24860313}
}
```

---

## CITATION.cff

```yaml
cff-version: 1.2.0
message: "If you use or reference this working paper, please cite the Zenodo DOI below."
type: report
title: "Agent Reliability Engineering (ARE) in AI Agentics - HIURY L.S."
authors:
  - family-names: "Silva"
    given-names: "Hiury Lúcio"
    orcid: "https://orcid.org/0009-0008-9101-792X"
    affiliation: "Federal University of Goiás (UFG)"
version: "1.0.0-phase1"
date-released: 2026-12-05
doi: "10.5281/zenodo.24860313"
url: "https://doi.org/10.5281/zenodo.24860313"
license: "CC-BY-4.0"
keywords:
  - "Agent Reliability Engineering"
  - "AI Agentics"
  - "Velocis Protocol"
  - "Runtime Verification"
  - "Deterministic Governance"
```
