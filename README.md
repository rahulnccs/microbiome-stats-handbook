# Interactive Microbiome & Metagenomics Statistics Handbook

[![Live Handbook](https://img.shields.io/badge/Live%20Handbook-GitHub%20Pages-2563eb?style=for-the-badge)](https://rahulnccs.github.io/microbiome-stats-handbook/)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge)](LICENSE)

An open, living field guide to statistical methods for **16S rRNA, shotgun metagenomics, and MAG abundance analysis**—combining plain-English intuition, **interactive browser visualizations**, and ready-to-run **R code**.

👉 **Read & interact online:** **[https://rahulnccs.github.io/microbiome-stats-handbook/](https://rahulnccs.github.io/microbiome-stats-handbook/)**

---

## Chapters

| # | Chapter | Status | Topics Covered |
| :-: | :--- | :-: | :--- |
| **01** | [Compositional Data, Longitudinal Mixed Models & Microbial Networks](https://rahulnccs.github.io/microbiome-stats-handbook/01-compositionality-lmm-networks.html) | ✅ Live | TSS vs. `CLR` interactive bloom demo, `LMM` vs. `GLMM`, `MaAsLin 3`, Sparse Inverse Covariance (`SPIEC-EASI`) interactive network, Residuals & R cheatsheet |
| **02** | Multi-Cohort Harmonization & Batch Correction | 🔜 Planned | `MMUPHin`, batch diagnostics, study-level random effects, meta-analysis |
| **03** | Ordination & Community Ecology | 🔜 Planned | Aitchison distance, `PERMANOVA` (`adonis2`), repeated-measures permutation blocks |
| **04** | Shotgun Metagenomics & MAG Normalization | 🔜 Planned | `RPKG` (`MicrobeCensus`), `CoverM`, `TPM`/`RPKM` vs. `CLR` |

---

## How to Run Locally
Every chapter is a **100% self-contained HTML file** with zero external dependencies—it works offline in any modern browser:

```bash
git clone https://github.com/rahulnccs/microbiome-stats-handbook.git
cd microbiome-stats-handbook
open docs/index.html   # macOS (or double-click docs/index.html)
```

---

## Author & Contributions
Maintained by **Rahul Bodkhe, Ph.D.**  
Feedback, topic requests, and pull requests are welcome—open an Issue if there is a microbiome statistics concept you'd like to see turned into an interactive chapter!
