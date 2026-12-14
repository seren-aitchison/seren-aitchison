<div align="center">

# Seren Aitchison

**Computational biology · Cheminformatics · Evaluation-first machine learning**

*Medicinal chemistry BSc, now building reproducible pipelines that test whether a model's reported performance holds up.*

[Evidence ledger](EVIDENCE.md) · [Repository standard & integrity policy](STANDARDS.md) · [Research roadmap](ROADMAP.md)

</div>

---

### Research focus

Most models in drug discovery and biology are not let down by the algorithm. They are let down by **the evaluation**: analogs leaking across folds, features screened before cross-validation, probabilities nobody calibrated, p-values never compared with a null distribution.

Each repository here is a runnable pipeline (`run_all.R` / `run_all.py`). Each takes a scientific question from data to figures, and its results are committed so they can be checked. The common thread is **measuring how much of a result is real**.

**New here? Start with the [portfolio index](PORTFOLIO.md)** — all 16 flagship repositories grouped by theme, each in one line.

> **How to read this profile.** Every number below links to the CSV it came from, and each flagship repository re-runs its pipeline and tests these claims on every push. Each repository says whether its data is **real public data** or **simulated** for a controlled benchmark. Nothing here is a wet-lab or clinical claim.

> **📘 Featured case study — [How reliable is a hERG model on new chemistry?](HERG-CASE-STUDY.md)** Three connected studies on 9,778 real ChEMBL molecules show the same bias three ways: point predictions, model choice, and even prediction-interval coverage all look better on random splits than on genuinely new chemistry.

---

### Headline findings

| Question | Result | Evidence |
| :--- | :--- | :--- |
| How much does selecting features *before* CV inflate performance? | Leaky pipeline reports **R² = 0.09**. With selection done inside each fold, the true R² is **−0.25**: the leaky "signal" was entirely an artefact. | [`screening_leakage_optimism.csv`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark/blob/main/results/screening_leakage_optimism.csv) |
| What does multiple-testing correction cost in power? | Unadjusted testing gives **37% false discoveries**. BH holds FDR at **4.5%** and keeps **85% power**. Bonferroni falls to **55% power**. | [`multiple_testing_benchmark.csv`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark/blob/main/results/multiple_testing_benchmark.csv) |
| Can expression profiles classify tumour lineage across the **NCI-60** cell lines? | Nested, stratified CV multinomial ridge: **75% accuracy across 7 lineages**, against a 15% majority baseline. | [`nci60_cv_model_benchmark.csv`](https://github.com/seren-aitchison/bioinformatics-curve-model/blob/main/results/nci60_cv_model_benchmark.csv) |
| How confident is an IC₅₀ estimate? | Bootstrap Hill fits (n≈250) separate wild-type IC₅₀ **11.4 [10.4–12.7]** from resistant **150.5 [141.9–159.1]**. | [`dose_response_bootstrap_ci.csv`](https://github.com/seren-aitchison/bioinformatics-curve-model/blob/main/results/dose_response_bootstrap_ci.csv) |
| Does SAR potency prediction generalise to an **unseen chemical series**? | Series-held-out lasso: RMSE **0.74** against a 1.16 baseline. Active-hit F1 **0.80** against 0.71 for a majority classifier. | [`sar_group_cv_metrics.csv`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/results/sar_group_cv_metrics.csv) · [`sar_active_hit_classification.csv`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/results/sar_active_hit_classification.csv) |
| Does a hERG safety model survive **new chemistry**, not just new compounds? | On **9,778 real ChEMBL inhibitors**, a random split reports R² **0.58**; holding out whole scaffolds gives the honest **0.46** (Spearman 0.70 → 0.61). The random split flatters the model. | [`scaffold_vs_random_performance.csv`](https://github.com/seren-aitchison/herg-qsar-scaffold-split/blob/main/results/scaffold_vs_random_performance.csv) |
| Does a **graph neural network** beat fingerprints at predicting hERG potency? | Not here. A fairly-trained GIN trails a Morgan-fingerprint random forest on the same molecules under both splits (scaffold R² **0.37 vs 0.46**). The simpler model is measured to be the better one. | [`model_comparison.csv`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints/blob/main/results/model_comparison.csv) |
| Can you trust a model's uncertainty on **new chemistry**? | A conformal 90% prediction interval covers 90% of random test compounds but only **87.5%** of a held-out series; an 80% interval covers just **74%**. Even the error bars are optimistic on new chemistry — unless calibration matches the shift. | [`conformal_coverage.csv`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift/blob/main/results/conformal_coverage.csv) |
| Do protein language-model embeddings capture **function**, even in unseen families? | Yes. ESM-2 embeddings classify enzyme vs non-enzyme at **0.95 AUC** vs 0.73 for amino-acid composition, and hold at **0.91 AUC on held-out protein families**. Here the pretrained model wins — the opposite of the hERG GNN result, decided by measuring. | [`classification_metrics.csv`](https://github.com/seren-aitchison/protein-function-esm-vs-composition/blob/main/results/classification_metrics.csv) |
| Which ADMET properties can a structure-based model actually predict? | Across **17 endpoints** (all five ADMET categories) under scaffold splits, one fingerprint model predicts absorption, metabolism and toxicity endpoints well (AUROC up to 0.97) but the **pharmacokinetic endpoints — clearance, half-life, protein binding — stay hard** (Spearman ~0.4). An honest map of what structure can and cannot reach. | [`admet_benchmark.csv`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark/blob/main/results/admet_benchmark.csv) |
| Does integrating omics layers help? | RNA + protein concatenation: R² **0.50**, against 0.43 (RNA only) and 0.39 (protein only). | [`single_vs_concatenated_cv.csv`](https://github.com/seren-aitchison/multi-omics-integration-and-biomarker-qc/blob/main/results/single_vs_concatenated_cv.csv) |
| Does ECOG performance status stratify survival in the **NCCTG lung** cohort? | Log-rank χ² = 16.0, **p = 6.5 × 10⁻⁵**. Out-of-fold Cox C-index **0.61** (multivariable). | [`km_ecog_logrank_test.csv`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml/blob/main/results/km_ecog_logrank_test.csv) · [`cv_survival_concordance.csv`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml/blob/main/results/cv_survival_concordance.csv) |
| Is a clinical risk model better than chance *and* better than prevalence? | It beats a permutation null (p = 0.02) but only **just** clears the prevalence baseline (74.1% vs 72.4%). The repository reports this plainly rather than presenting the raw accuracy alone. | [`permutation_null_summary.csv`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml/blob/main/results/permutation_null_summary.csv) |

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Feature-screening leakage: reported vs true error</strong><br>
      <img src="https://raw.githubusercontent.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark/main/results/screening_leakage_rmse.png" alt="Leaky versus nested feature screening RMSE" width="100%"/>
    </td>
    <td align="center" width="50%">
      <strong>Chemical-series group CV vs random CV</strong><br>
      <img src="https://raw.githubusercontent.com/seren-aitchison/cheminformatics-sar-and-potency-ml/main/results/sar_group_vs_random_cv.png" alt="Group versus random cross-validation" width="100%"/>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>NCI-60 lineage classification (real data)</strong><br>
      <img src="https://raw.githubusercontent.com/seren-aitchison/bioinformatics-curve-model/main/results/nci60_ridge_confusion_matrix.png" alt="NCI-60 out-of-fold confusion matrix" width="100%"/>
    </td>
    <td align="center" width="50%">
      <strong>Bootstrap IC₅₀ uncertainty</strong><br>
      <img src="https://raw.githubusercontent.com/seren-aitchison/bioinformatics-curve-model/main/results/dose_response_bootstrap_ic50.png" alt="Bootstrap IC50 confidence intervals" width="100%"/>
    </td>
  </tr>
</table>

---

### Explore by field

<table>
<tr>
<td valign="top" width="33%">

**💊 Drug discovery & cheminformatics**
- [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split): **real ChEMBL hERG data** — scaffold vs random generalisation on a cardiotoxicity anti-target
- [`admet-multi-endpoint-benchmark`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark): 17 ADMET endpoints (absorption to toxicity) benchmarked under scaffold splits, with the hard cases called out
- [`herg-gnn-vs-fingerprints`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints): graph neural network vs fingerprint baseline, fairly compared on the same hERG data
- [`herg-conformal-prediction-under-shift`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift): conformal prediction intervals, and how their coverage guarantee breaks on new chemistry
- [`cheminformatics-sar-and-potency-ml`](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml): series-grouped CV, applicability domain, activity cliffs
- [`py-sar-group-cv-applicability-domain`](https://github.com/seren-aitchison/py-sar-group-cv-applicability-domain): the same ideas in Python
- [`target-prioritization-and-pathway-scoring`](https://github.com/seren-aitchison/target-prioritization-and-pathway-scoring): multi-evidence target ranking with weight-sensitivity analysis
- [`sql-screening-assay-and-potency-qc`](https://github.com/seren-aitchison/sql-screening-assay-and-potency-qc)

</td>
<td valign="top" width="33%">

**🧬 Genomics & transcriptomics**
- [`protein-function-esm-vs-composition`](https://github.com/seren-aitchison/protein-function-esm-vs-composition): ESM-2 protein embeddings vs a composition baseline, tested on held-out protein families
- [`bioinformatics-curve-model`](https://github.com/seren-aitchison/bioinformatics-curve-model): NCI-60 PCA, differential expression, nested-CV classifiers, Hill fits
- [`single-cell-expression-qc-and-clustering`](https://github.com/seren-aitchison/single-cell-expression-qc-and-clustering): QC → HVG → PCA → clusters → markers → ORA
- [`multi-omics-integration-and-biomarker-qc`](https://github.com/seren-aitchison/multi-omics-integration-and-biomarker-qc)
- [`gwas-real-gene-annotation`](https://github.com/seren-aitchison/gwas-real-gene-annotation): variant → gene mapping through Ensembl REST
- Bioconductor set: [`SummarizedExperiment`](https://github.com/seren-aitchison/bioc-summarized-experiment-qc) · [`DE + FDR`](https://github.com/seren-aitchison/bioc-differential-expression-fdr) · [`SCE`](https://github.com/seren-aitchison/bioc-single-cell-sce-workflow) · [`GenomicRanges`](https://github.com/seren-aitchison/bioc-genomic-ranges-and-intervals) · [`pathways`](https://github.com/seren-aitchison/bioc-pathway-enrichment-benchmark)

</td>
<td valign="top" width="33%">

**🏥 Clinical & biomarker statistics**
- [`pharmacogenomics-drug-response-ml`](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml): NCCTG lung cohort, Kaplan–Meier, Cox, calibration, permutation nulls
- [`biomarker-evaluation-and-decision-auditing`](https://github.com/seren-aitchison/biomarker-evaluation-and-decision-auditing): ROC/PR, calibration, decision-curve net benefit
- [`sql-clinical-cohort-and-censoring`](https://github.com/seren-aitchison/sql-clinical-cohort-and-censoring)
- [`sql-biomarker-threshold-decision-tables`](https://github.com/seren-aitchison/sql-biomarker-threshold-decision-tables)

</td>
</tr>
<tr>
<td valign="top">

**📐 Statistical methodology**
- [`statistical-methods-and-cv-bias-benchmark`](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark): leakage, FDR vs power, learning curves, fold-count variance
- [`py-multiple-testing-and-cv-bias-sim`](https://github.com/seren-aitchison/py-multiple-testing-and-cv-bias-sim)
- [`py-pharmacogenomics-calibration-nulls`](https://github.com/seren-aitchison/py-pharmacogenomics-calibration-nulls)

</td>
<td valign="top">

**🗄️ Data engineering & SQL**
- [`sql-cv-fold-and-group-split-audit`](https://github.com/seren-aitchison/sql-cv-fold-and-group-split-audit): leakage checks written in SQL
- [`sql-window-functions-and-ranking`](https://github.com/seren-aitchison/sql-window-functions-and-ranking)
- [`sql-multi-omics-sample-joins`](https://github.com/seren-aitchison/sql-multi-omics-sample-joins)
- [`sql-pipeline-run-telemetry-warehouse`](https://github.com/seren-aitchison/sql-pipeline-run-telemetry-warehouse)

</td>
<td valign="top">

**⚙️ Polyglot pipelines & reproducibility**
- [`polyglot-sar-sql-py-r-pipeline`](https://github.com/seren-aitchison/polyglot-sar-sql-py-r-pipeline): SQL → Python → R in one run
- [`polyglot-omics-sql-bioc-ml`](https://github.com/seren-aitchison/polyglot-omics-sql-bioc-ml)
- [`polyglot-reproducible-benchmark-hub`](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub): audits **every repository** through the GitHub API against the [repository standard](STANDARDS.md), on every push and weekly
- [`py-reproducible-pipeline-runner`](https://github.com/seren-aitchison/py-reproducible-pipeline-runner) · [`bioc-reproducible-workflow-audit`](https://github.com/seren-aitchison/bioc-reproducible-workflow-audit)

</td>
</tr>
</table>

The complete catalogue, with data provenance and an evidence level for every repository, is in **[EVIDENCE.md](EVIDENCE.md)**.

---

### Methods I use deliberately

| Practice | Where you can see it |
| :--- | :--- |
| **Group-aware splitting** by chemical series, patient or batch | [SAR group CV](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/scripts/04_group_vs_random_cv_leakage.R) · [SQL split audit](https://github.com/seren-aitchison/sql-cv-fold-and-group-split-audit) |
| **Preprocessing fit inside folds** (imputation, scaling, feature selection) | [Leakage benchmark](https://github.com/seren-aitchison/statistical-methods-and-cv-bias-benchmark/blob/main/scripts/02_leakage_screening_optimism.R) |
| **Baselines in every table**: majority class, training mean, prevalence | Every `*_metrics.csv` file |
| **Empirical null distributions** from label permutation | [Permutation null](https://github.com/seren-aitchison/pharmacogenomics-drug-response-ml/blob/main/scripts/06_permutation_null_benchmark.R) |
| **Calibration and decision analysis**, not just AUC | [Calibration & net benefit](https://github.com/seren-aitchison/biomarker-evaluation-and-decision-auditing) |
| **Uncertainty reported as intervals**, from the bootstrap | [IC₅₀ bootstrap](https://github.com/seren-aitchison/bioinformatics-curve-model/blob/main/scripts/10_dose_response_bootstrap_ic50.R) · [Lasso stability](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/scripts/05_bootstrap_descriptor_stability.R) |
| **Applicability domain**: the model says when a molecule is out of scope | [AD audit](https://github.com/seren-aitchison/cheminformatics-sar-and-potency-ml/blob/main/scripts/08_ad_error_and_series_generalization_audit.R) |

---

### Toolkit, with the evidence behind it

| | Used in |
| :--- | :--- |
| **R**: `glmnet`, `survival`, `nls`, base stats | 8 flagship pipelines ([list](EVIDENCE.md#r-pipelines)) |
| **Bioconductor**: `SummarizedExperiment`, `SingleCellExperiment`, `GenomicRanges` | 7 repositories ([list](EVIDENCE.md#bioconductor)) |
| **Python**: pipeline ports, runners, Ensembl REST client | 7 ports plus the polyglot runners ([list](EVIDENCE.md#python)) |
| **SQL**: joins, window functions, cohort logic | 7 repositories ([list](EVIDENCE.md#sql)) |
| **Public data and APIs**: NCI-60, NCCTG lung, Ensembl REST | [Data provenance](EVIDENCE.md#data-provenance) |

---

### Currently building

The first real-chemistry study is now live: [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split) uses real ChEMBL hERG bioactivity with RDKit fingerprints and scaffold-based validation, showing how a random split overstates generalisation. A graph neural network has now been benchmarked head-to-head against that fingerprint baseline ([`herg-gnn-vs-fingerprints`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints)) — and, measured fairly, the fingerprint model wins, which the repository reports rather than hides. Prediction intervals have now been added and stress-tested: [`herg-conformal-prediction-under-shift`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift) shows that a conformal coverage guarantee holds under a random split but silently breaks on a new chemical series — the uncertainty-quantification version of the same lesson. That sequence stage has now begun: [`protein-function-esm-vs-composition`](https://github.com/seren-aitchison/protein-function-esm-vs-composition) shows ESM-2 protein language-model embeddings decisively beating a composition baseline for enzyme classification and transferring to protein families held out of training — the mirror image of the hERG GNN result, where the sophisticated model lost. The lesson across both: the right model is the one the data chooses. Breadth has now been added alongside that depth: [`admet-multi-endpoint-benchmark`](https://github.com/seren-aitchison/admet-multi-endpoint-benchmark) benchmarks one consistent model across 17 ADMET endpoints spanning all five categories, mapping which properties structure can predict and which (the pharmacokinetic ones) it cannot. Work continues on larger datasets and sequence-based property prediction, each under the same evaluation standard. Progress and order are tracked openly in **[ROADMAP.md](ROADMAP.md)**. Nothing there is listed as done until a repository exists.

---

<div align="center">

**Background:** BSc Medicinal Chemistry

<sub>This profile follows its own [integrity policy](STANDARDS.md#research-integrity-policy): claims link to evidence, simulated data is labelled, and limitations are stated.</sub>

</div>
