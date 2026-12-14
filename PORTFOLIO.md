# Portfolio index

A map of the whole portfolio, grouped by theme. Every repository below is a **flagship**: a runnable pipeline with committed results, pinned dependencies, claim tests, and a CI workflow that regenerates the figures and re-checks the claims on every push. Compliance across all repositories is audited automatically by the [benchmark hub](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub).

Data is labelled **Real** (public dataset used directly), **Simulated** (generated with known ground truth, to measure a method exactly), or **Mixed**. Simulated data is a deliberate choice for methodology benchmarks and is never presented as a biological finding. Full provenance and evidence levels are in the [evidence ledger](EVIDENCE.md); the standards every repository meets are in [STANDARDS.md](STANDARDS.md).

> **📘 Featured case study — [How reliable is a hERG model on new chemistry?](HERG-CASE-STUDY.md)** Three connected studies showing the same bias in point predictions, model choice, and uncertainty.

---

## 1. Statistical methodology & evaluation integrity

The foundation: how much of a reported result is real, and how evaluation choices inflate it.

| Repository | What it demonstrates | Data |
| :--- | :--- | :--- |
| [`statistical-methods-and-cv-bias-benchmark`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark) | Feature-selection leakage (leaky R² 0.09 vs true −0.25), BH vs Bonferroni power, learning curves, fold-count variance | Simulated |
| [`biomarker-evaluation-and-decision-auditing`](https://github.com/seren-aitchison/biomarker-evaluation-and-decision-auditing) | Two equal-AUC models that differ in calibration and clinical net benefit; decision-curve analysis | Simulated |

## 2. Clinical & pharmacology

| Repository | What it demonstrates | Data |
| :--- | :--- | :--- |
| [`pharmacogenomics-drug-response-ml`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml) | NCCTG lung survival (log-rank p = 6.5×10⁻⁵, Cox C-index 0.61), fold-isolated risk models, calibration, permutation nulls | Mixed |

## 3. Drug discovery & cheminformatics

The deepest theme — a four-study arc on real hERG data, plus structure–activity and ADMET breadth.

| Repository | What it demonstrates | Data |
| :--- | :--- | :--- |
| [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split) | hERG potency QSAR; a random split (R² 0.58) flatters the model, a scaffold split (0.46) is honest | Real |
| [`herg-gnn-vs-fingerprints`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints) | A fairly-trained graph neural network **loses** to a fingerprint random forest on the same data (scaffold R² 0.37 vs 0.46) | Real |
| [`herg-conformal-prediction-under-shift`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift) | Conformal prediction intervals; a 90% guarantee holds at random but covers only 87.5% on a new chemical series | Real |
| [`herg-active-learning`](https://github.com/seren-aitchison/herg-active-learning) | Active learning on real hERG: the acquisition policies that find the most actives produce the **worst-generalising** models; uncertainty sampling is the compromise | Real |
| [`admet-multi-endpoint-benchmark`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark) | 17 ADMET endpoints (all five categories) under scaffold splits; absorption/tox learnable (AUROC ≤ 0.97), PK endpoints hard (Spearman ~0.4) | Real |
| [`cheminformatics-sar-and-potency-ml`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml) | Chemical-series group CV, applicability domain, activity cliffs, bootstrap descriptor stability | Simulated |
| [`target-prioritization-and-pathway-scoring`](https://github.com/seren-aitchison/target-prioritization-and-pathway-scoring) | Multi-criteria target scoring with weight-scheme rank sensitivity and pathway enrichment | Simulated |

## 4. Genomics, transcriptomics & proteins

| Repository | What it demonstrates | Data |
| :--- | :--- | :--- |
| [`protein-function-esm-vs-composition`](https://github.com/seren-aitchison/protein-function-esm-vs-composition) | ESM-2 protein embeddings **beat** a composition baseline (0.95 vs 0.73 AUC) and transfer to held-out families (0.91) | Real |
| [`bioinformatics-curve-model`](https://github.com/seren-aitchison/bioinformatics-curve-model) | NCI-60 PCA, differential expression + BH, nested-CV lineage classification (75%), Hill fits with bootstrap IC₅₀ | Mixed |
| [`single-cell-expression-qc-and-clustering`](https://github.com/seren-aitchison/single-cell-expression-qc-and-clustering) | Full single-cell pipeline: QC → HVG → PCA → clustering → markers → enrichment | Simulated |
| [`multi-omics-integration-and-biomarker-qc`](https://github.com/seren-aitchison/multi-omics-integration-and-biomarker-qc) | Paired-layer QC and whether concatenating omics helps (R² 0.50 vs 0.43 / 0.39) | Simulated |

## 5. Reproducibility engineering

Polyglot pipelines (SQL → Python/Bioconductor → R) and the hub that audits everything.

| Repository | What it demonstrates | Data |
| :--- | :--- | :--- |
| [`polyglot-reproducible-benchmark-hub`](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub) | Audits every repository in the portfolio against the standard via the GitHub API, weekly and on every push | — |
| [`polyglot-omics-sql-bioc-ml`](https://github.com/seren-aitchison/polyglot-omics-sql-bioc-ml) | SQL joins → Bioconductor `SummarizedExperiment` → R model with LOO + permutation null, one runner | Mixed |
| [`polyglot-sar-sql-py-r-pipeline`](https://github.com/seren-aitchison/polyglot-sar-sql-py-r-pipeline) | SQL extraction → Python applicability domain → R group CV, one runner | Simulated |

---

## The through-line

Two "sophisticated model" results sit side by side and point in opposite directions, each decided by measurement rather than fashion:

* On a small, noisy hERG dataset, a **graph neural network loses** to a fingerprint baseline.
* On proteins, a **language model pre-trained on hundreds of millions of sequences wins** and generalises to new families.

And across 17 ADMET endpoints, a structure-only model is shown to predict some properties well and others barely at all — stated plainly rather than hidden behind a flattering average. The consistent commitment is the same throughout: measure honestly, report the unflattering result, and let the data choose the method.

## Beyond the flagships

Alongside these, the portfolio includes **21 supporting repositories** — compact, single-language versions of these methods in Python, Bioconductor and SQL — all licensed, cited, and tracked in the [hub audit](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub/blob/main/results/portfolio_compliance.md). What is planned next, and in what order, is in [ROADMAP.md](ROADMAP.md).
