# Case study: how reliable is a hERG model on new chemistry?

Three connected studies on the same real dataset, asking one question from three angles: **when a model looks good, how much of that holds up on chemistry it has never seen?** hERG — the cardiac potassium channel whose blockade causes fatal arrhythmia — is the ideal test bed: it is the anti-target every medicinal chemist screens against, and a hERG model is only useful if it works on the *next* series, not just the last one.

Every number here links to the CSV it came from, and all three repositories re-run their pipeline and re-check these claims in CI on every push.

## The data

All three studies use one extract: **9,778 molecules with 4,921 distinct Bemis–Murcko scaffolds**, pulled from ChEMBL (target `CHEMBL240`, IC50 measurements in nM, converted to pIC50 and deduplicated to the median per molecule). The same committed CSV drives every pipeline, so the three studies are strictly comparable.

The recurring tool is the **scaffold split**: instead of splitting molecules at random, whole chemical scaffolds are held out, so the test set is made of series the model never trained on. A random split leaks close analogues of test compounds into training; a scaffold split does not. The gap between the two is the subject of this case study.

---

## Act 1 — Point predictions are optimistic on new chemistry

**Repository:** [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split)

A Morgan-fingerprint random forest predicts pIC50. Evaluated two ways on the identical molecules:

| Split | R² | RMSE | Spearman |
| :--- | :--- | :--- | :--- |
| Random | 0.58 | 0.59 | 0.70 |
| Scaffold (held-out series) | **0.46** | 0.66 | 0.61 |

![QSAR predictions](https://raw.githubusercontent.com/seren-aitchison/herg-qsar-scaffold-split/main/results/scaffold_vs_random_predictions.png)

The model is real — it beats a mean-prediction baseline comfortably under both splits. But the random-split R² of 0.58 overstates what it can do on genuinely new chemistry, where the honest figure is 0.46. **The first lesson: report the scaffold-split number, because that is the one deployment will see.**

---

## Act 2 — The more sophisticated model does not win

**Repository:** [`herg-gnn-vs-fingerprints`](https://github.com/seren-aitchison/herg-gnn-vs-fingerprints)

The obvious next move is a graph neural network that learns its own representation from atoms and bonds, instead of fixed fingerprints. A graph isomorphism network (GIN) was trained fairly — BatchNorm, a learning-rate schedule, and early stopping on a **scaffold-disjoint validation set** — and compared to the random forest on the same splits:

| Model | Random R² | Scaffold R² |
| :--- | :--- | :--- |
| Fingerprint random forest | **0.58** | **0.46** |
| Graph GIN | 0.45 | 0.37 |

![GNN vs fingerprints](https://raw.githubusercontent.com/seren-aitchison/herg-gnn-vs-fingerprints/main/results/model_comparison_r2.png)

The fingerprint model wins on both splits. This matches the literature: on noisy, assay-heterogeneous datasets of ~10⁴ points, learned graph representations rarely beat well-tuned fixed descriptors. The GIN is a genuine model, not noise — it just is not the better one here. **The second lesson: choose the method by measuring it, not by novelty — and be willing to report that the simpler model won.**

---

## Act 3 — Even the uncertainty is optimistic

**Repository:** [`herg-conformal-prediction-under-shift`](https://github.com/seren-aitchison/herg-conformal-prediction-under-shift)

A point prediction is not enough for a safety decision; you need to know when to trust it. **Conformal prediction** turns the model into prediction intervals with a coverage guarantee — a 90% interval should contain the truth 90% of the time — but only when calibration and test data are *exchangeable*. In practice you calibrate on compounds you have already made, then predict a new series, which breaks that assumption. Measured over five seeds:

| Scenario | 80% interval covers | 90% interval covers |
| :--- | :--- | :--- |
| Exchangeable (random) | 79.8% ✓ | 90.0% ✓ |
| **Known calibration, new scaffolds** | **74.0%** | **87.5%** |
| Scaffold calibration (mitigation) | 80.4% ✓ | 90.3% ✓ |

![Conformal coverage](https://raw.githubusercontent.com/seren-aitchison/herg-conformal-prediction-under-shift/main/results/conformal_coverage.png)

Under exchangeability the guarantee is exact. On a new series it silently fails: the intervals are too narrow, which is the dangerous direction for a safety endpoint. Calibrating on held-out scaffolds restores coverage — but only by making the intervals ~15% wider. Honest uncertainty on new chemistry is simply wider uncertainty. **The third lesson: a guarantee is only as good as the exchangeability behind it, and new chemistry is exactly where it breaks.**

---

## The through-line

| | Looks like (random split) | Really is (new chemistry) |
| :--- | :--- | :--- |
| Accuracy (R²) | 0.58 | 0.46 |
| Best model | "use a GNN" | fingerprints win |
| 90% interval coverage | 90% | 87.5% |

The same bias appears three times, in three different guises — in the point estimate, in the model-selection decision, and in the error bars. Each study measures it rather than assuming it away, and each reports the less flattering result. For a drug-discovery setting, that is the whole point: a model you can deploy is one whose limits you have measured honestly.

## Reproducibility

Each repository is a runnable pipeline with pinned dependencies, committed results, and a CI workflow that regenerates every figure and re-checks every claim in this document on each push. The shared ChEMBL extract and its provenance live in [`herg-qsar-scaffold-split`](https://github.com/seren-aitchison/herg-qsar-scaffold-split). Compliance across the whole portfolio is audited automatically by the [benchmark hub](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub).

*ChEMBL data is © EMBL-EBI, released under CC BY-SA 3.0.*
