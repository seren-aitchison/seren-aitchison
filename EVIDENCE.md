# Evidence ledger

[← Back to profile](README.md)

This file lists every public analysis repository with what it shows, where its data comes from, and an **evidence level** assigned under the rubric below. Levels describe **what the repository shows**. They are not a self-rating of skill.

## Evidence levels

| Level | Meaning | What must exist in the repository |
| :--- | :--- | :--- |
| **L1 Knowledge** | The concept is understood | Explanation, worked example |
| **L2 Implementation** | The method is implemented independently | Working code that produces output |
| **L3 Applied** | A substantive analysis has been run end to end | Runner script, committed results, baselines, a stated question |
| **L4 Critical evaluation** | The method itself is evaluated: failure modes, bias, uncertainty | Controlled comparison (e.g. leaky vs. nested), nulls, calibration, sensitivity analysis |
| **L5 Original research** | A new question or method, with a write-up | Pre-stated hypothesis, report, limitations, comparison with the literature |

No repository is at L5 yet. That is the purpose of the [roadmap](ROADMAP.md).

## Data provenance

| Label | Meaning |
| :--- | :--- |
| **Real** | Public dataset or API used directly (dataset named) |
| **Simulated** | Generated with known ground truth, so a method's behaviour can be measured exactly |
| **Mixed** | Real data for some modules, simulated for others (each module says which) |

Simulated data is a deliberate choice for methodology benchmarks: you can only measure leakage-induced optimism if you know the true signal. It is never presented as a biological finding.

---

## R pipelines

| Repository | What it demonstrates | Data | Level | Key artefact |
| :--- | :--- | :--- | :---: | :--- |
| [`statistical-methods-and-cv-bias-benchmark`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark) | Leaky vs. nested feature screening, BH vs. Bonferroni power, learning curves, fold-count variance | Simulated | **L4** | [`screening_leakage_optimism.csv`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark/blob/main/results/screening_leakage_optimism.csv) |
| [`cheminformatics-sar-and-potency-ml`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml) | Chemical-series group CV, applicability domain, activity cliffs, bootstrap descriptor stability, hit classification | Simulated (12 series, 180 compounds) | **L4** | [`sar_group_vs_random_cv.csv`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/results/sar_group_vs_random_cv.csv) |
| [`bioinformatics-curve-model`](https://github.com/seren-aitchison/bioinformatics-curve-model) | NCI-60 PCA, Welch DE + BH, nested multinomial CV, ORA, co-expression, Hill fits + bootstrap IC₅₀ | Mixed (NCI-60 real, dose-response simulated) | **L3** | [`nci60_cv_model_benchmark.csv`](https://github.com/seren-aitchison/bioinformatics-curve-model/blob/main/results/nci60_cv_model_benchmark.csv) |
| [`pharmacogenomics-drug-response-ml`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml) | KM + log-rank, Cox, fold-isolated logistic models, calibration, permutation null, threshold audit | Mixed (NCCTG lung real, pIC₅₀ simulated) | **L3** | [`km_ecog_logrank_test.csv`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml/blob/main/results/km_ecog_logrank_test.csv) |
| [`biomarker-evaluation-and-decision-auditing`](https://github.com/seren-aitchison/biomarker-evaluation-and-decision-auditing) | Equal-AUC models that differ in calibration; decision-curve net benefit | Simulated | **L4** | [`biomarker_discrimination_and_calibration.csv`](https://github.com/seren-aitchison/biomarker-evaluation-and-decision-auditing/blob/main/results/biomarker_discrimination_and_calibration.csv) |
| [`multi-omics-integration-and-biomarker-qc`](https://github.com/seren-aitchison/multi-omics-integration-and-biomarker-qc) | Paired-layer QC, cross-layer correlation, single vs. concatenated CV, bootstrap stability | Simulated | **L3** | [`single_vs_concatenated_cv.csv`](https://github.com/seren-aitchison/multi-omics-integration-and-biomarker-qc/blob/main/results/single_vs_concatenated_cv.csv) |
| [`single-cell-expression-qc-and-clustering`](https://github.com/seren-aitchison/single-cell-expression-qc-and-clustering) | Cell QC, CP10k, HVG, PCA, Ward clustering, markers + BH, WSS sweep, purity, ORA | Simulated (600 cells) | **L3** | [`sc_qc_summary.csv`](https://github.com/seren-aitchison/single-cell-expression-qc-and-clustering/blob/main/results/sc_qc_summary.csv) |
| [`target-prioritization-and-pathway-scoring`](https://github.com/seren-aitchison/target-prioritization-and-pathway-scoring) | Multi-criteria target scoring, weight-scheme rank sensitivity, pathway ORA | Simulated | **L3** | [`target_weight_sensitivity.csv`](https://github.com/seren-aitchison/target-prioritization-and-pathway-scoring/blob/main/results/target_weight_sensitivity.csv) |

## Cheminformatics (real data)

| Repository | What it demonstrates | Data | Level | Key artefact |
| :--- | :--- | :--- | :---: | :--- |
| [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split) | hERG (CHEMBL240) pIC₅₀ QSAR with Morgan fingerprints; random split vs. Bemis–Murcko scaffold split; the honest generalisation gap on held-out chemistry | Real (ChEMBL, 9,778 molecules) | **L4** | [`scaffold_vs_random_performance.csv`](https://github.com/seren-aitchison/herg-qsar-scaffold-split/blob/main/results/scaffold_vs_random_performance.csv) |
| [`herg-gnn-vs-fingerprints`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints) | Graph isomorphism network vs Morgan-fingerprint random forest on the same hERG molecules and splits; fair training with scaffold-disjoint early stopping | Real (ChEMBL, 9,778 molecules) | **L4** | [`model_comparison.csv`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints/blob/main/results/model_comparison.csv) |
| [`herg-conformal-prediction-under-shift`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift) | Split-conformal prediction intervals for hERG pIC₅₀; empirical coverage under exchangeable, distribution-shifted, and shift-matched calibration, averaged over five seeds | Real (ChEMBL, 9,778 molecules) | **L4** | [`conformal_coverage.csv`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift/blob/main/results/conformal_coverage.csv) |
| [`admet-multi-endpoint-benchmark`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark) | One fingerprint + random-forest recipe across 17 ADMET endpoints (absorption, distribution, metabolism, excretion, toxicity) under Therapeutics Data Commons scaffold splits; maps learnable vs hard properties | Real (TDC, 17 datasets) | **L4** | [`admet_benchmark.csv`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark/blob/main/results/admet_benchmark.csv) |

## Protein machine learning (real data)

| Repository | What it demonstrates | Data | Level | Key artefact |
| :--- | :--- | :--- | :---: | :--- |
| [`protein-function-esm-vs-composition`](https://github.com/seren-aitchison/protein-function-esm-vs-composition) | ESM-2 protein language-model embeddings vs an amino-acid-composition baseline for enzyme classification; random split vs Pfam-family-held-out split; five seeds | Real (UniProt/Swiss-Prot, 6,000 proteins) | **L4** | [`classification_metrics.csv`](https://github.com/seren-aitchison/protein-function-esm-vs-composition/blob/main/results/classification_metrics.csv) |

## Bioconductor

| Repository | Focus | Level |
| :--- | :--- | :---: |
| [`bioc-summarized-experiment-qc`](https://github.com/seren-aitchison/bioc-summarized-experiment-qc) | `SummarizedExperiment` containers and QC | L2 |
| [`bioc-differential-expression-fdr`](https://github.com/seren-aitchison/bioc-differential-expression-fdr) | Differential expression with FDR control | L2 |
| [`bioc-single-cell-sce-workflow`](https://github.com/seren-aitchison/bioc-single-cell-sce-workflow) | `SingleCellExperiment` workflow | L2 |
| [`bioc-pathway-enrichment-benchmark`](https://github.com/seren-aitchison/bioc-pathway-enrichment-benchmark) | Pathway enrichment | L2 |
| [`bioc-multi-assay-integration-se`](https://github.com/seren-aitchison/bioc-multi-assay-integration-se) | Multi-assay integration | L2 |
| [`bioc-genomic-ranges-and-intervals`](https://github.com/seren-aitchison/bioc-genomic-ranges-and-intervals) | `GenomicRanges` interval operations | L2 |
| [`bioc-reproducible-workflow-audit`](https://github.com/seren-aitchison/bioc-reproducible-workflow-audit) | Workflow reproducibility audit | L2 |

## Python

| Repository | Focus | Level |
| :--- | :--- | :---: |
| [`py-sar-group-cv-applicability-domain`](https://github.com/seren-aitchison/py-sar-group-cv-applicability-domain) | SAR group CV + applicability domain | L2 |
| [`py-pharmacogenomics-calibration-nulls`](https://github.com/seren-aitchison/py-pharmacogenomics-calibration-nulls) | Calibration and permutation nulls | L2 |
| [`py-single-cell-qc-and-clustering`](https://github.com/seren-aitchison/py-single-cell-qc-and-clustering) | Single-cell QC and clustering | L2 |
| [`py-multi-omics-integration-qc`](https://github.com/seren-aitchison/py-multi-omics-integration-qc) | Multi-omics QC | L2 |
| [`py-multiple-testing-and-cv-bias-sim`](https://github.com/seren-aitchison/py-multiple-testing-and-cv-bias-sim) | Multiple testing and CV bias simulation | L2 |
| [`py-target-prioritization-sensitivity`](https://github.com/seren-aitchison/py-target-prioritization-sensitivity) | Target-score sensitivity | L2 |
| [`py-reproducible-pipeline-runner`](https://github.com/seren-aitchison/py-reproducible-pipeline-runner) | Generic pipeline runner | L2 |
| [`gwas-real-gene-annotation`](https://github.com/seren-aitchison/gwas-real-gene-annotation) | Variant → gene mapping via Ensembl REST (GRCh38); p-values illustrative | L2 |

## SQL

| Repository | Focus | Level |
| :--- | :--- | :---: |
| [`sql-cv-fold-and-group-split-audit`](https://github.com/seren-aitchison/sql-cv-fold-and-group-split-audit) | Detects group leakage across CV folds in SQL | L3 |
| [`sql-clinical-cohort-and-censoring`](https://github.com/seren-aitchison/sql-clinical-cohort-and-censoring) | Cohort definition and censoring logic | L2 |
| [`sql-screening-assay-and-potency-qc`](https://github.com/seren-aitchison/sql-screening-assay-and-potency-qc) | Assay plate and potency QC | L2 |
| [`sql-multi-omics-sample-joins`](https://github.com/seren-aitchison/sql-multi-omics-sample-joins) | Sample matching across omics layers | L2 |
| [`sql-window-functions-and-ranking`](https://github.com/seren-aitchison/sql-window-functions-and-ranking) | Partitioned window ranking | L2 |
| [`sql-pipeline-run-telemetry-warehouse`](https://github.com/seren-aitchison/sql-pipeline-run-telemetry-warehouse) | Pipeline run telemetry schema | L2 |
| [`sql-biomarker-threshold-decision-tables`](https://github.com/seren-aitchison/sql-biomarker-threshold-decision-tables) | Threshold decision tables | L2 |

## Polyglot

| Repository | Focus | Level |
| :--- | :--- | :---: |
| [`polyglot-sar-sql-py-r-pipeline`](https://github.com/seren-aitchison/polyglot-sar-sql-py-r-pipeline) | SQL extraction → Python AD → R group CV, one runner | L3 |
| [`polyglot-omics-sql-bioc-ml`](https://github.com/seren-aitchison/polyglot-omics-sql-bioc-ml) | SQL joins → Bioconductor `SummarizedExperiment` → R model with LOO + permutation null | L3 |
| [`polyglot-reproducible-benchmark-hub`](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub) | Audits all 33 repositories through the GitHub API against the repository standard; CI fails if a flagship repository falls below it | L3 |

---

## Known issues being fixed

Openly listed, because an evidence ledger that hides its weak spots is not one.

- **`computational-biology-ml-portfolio`** has no runner and is superseded by this profile.
- Repository-wide gaps (CI, lockfiles, licences) are tracked in [STANDARDS.md](STANDARDS.md#current-compliance) and audited automatically by the [hub](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub/blob/main/results/portfolio_compliance.md).
