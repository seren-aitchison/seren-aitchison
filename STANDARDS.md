# Repository standard & research integrity policy

[← Back to profile](README.md)

## Repository standard

Every analysis repository must meet this standard before it is linked from the profile.

**Required**
- `README.md` with: the question, the data and its provenance (real or simulated), the method, key results with figures, limitations, and a one-line reproduction command
- A single runner (`scripts/run_all.R` or `scripts/run_all.py`) that regenerates every result and fails loudly with a non-zero exit code
- Committed `results/` (CSVs and figures) so a reader can inspect outputs without running anything
- At least one **baseline** in every metrics table
- Fixed random seeds
- A `LICENSE`

**Expected for L3 and above**
- Pinned environment (`renv.lock`, or `requirements.txt` / `pyproject.toml`)
- GitHub Actions workflow that runs the pipeline (or a fast subset) on every push
- Tests for non-trivial functions (`testthat` / `pytest`)
- `CITATION.cff`

**Expected for L4 and above**
- A controlled comparison that measures a failure mode (leakage, miscalibration, multiplicity, distribution shift)
- Uncertainty: bootstrap intervals, permutation nulls, or repeated CV

**Layout**
repo/
├── README.md
├── LICENSE
├── CITATION.cff
├── renv.lock | pyproject.toml
├── scripts/ # numbered modules + run_all
├── sql/ # where relevant
├── results/ # committed outputs
├── tests/
└── .github/workflows/ci.yml
## Research integrity policy

1. **Every claim links to evidence.** A number on the profile links to the file it came from.
2. **Provenance is labelled.** Real public data is named; simulated data is called simulated, and it is never presented as a biological or clinical finding.
3. **Baselines and nulls are reported**, including when a model barely beats them.
4. **Preprocessing is fit inside folds.** Splits respect groups (chemical series, patients, batches).
5. **Multiple testing is controlled** and the method is stated.
6. **Limitations are written down** in every README.
7. **Computational predictions are not experimental results.** No wet-lab or clinical efficacy is implied.
8. **Attribution.** External code, datasets and methods are cited, and dataset licences are respected.
9. **Errors are corrected in public.** Known issues are listed in [EVIDENCE.md](EVIDENCE.md#known-issues-being-fixed) until fixed.

## Current compliance

Audited automatically by [`polyglot-reproducible-benchmark-hub`](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub), which checks every repository through the GitHub API on every push and every Monday. See the [latest audit](https://github.com/seren-aitchison/polyglot-reproducible-benchmark-hub/blob/main/results/portfolio_compliance.md).

| Requirement | Status |
| :--- | :--- |
| README with question, method, results | ✅ all analysis repositories |
| Runner script | ✅ all except `computational-biology-ml-portfolio` |
| Committed results | ✅ |
| Baselines in metrics tables | ✅ flagship R pipelines |
| Fixed seeds | ✅ every repository that simulates data |
| Licence | ✅ MIT, all 32 active repositories |
| Pinned environment | 🟡 dependency manifests (`DESCRIPTION`) in flagship repositories; exact lockfiles planned |
| CI workflow | ✅ flagship repositories re-run the full pipeline on every push |
| Tests | ✅ claim tests run in CI against regenerated results (flagship repositories) |
| `CITATION.cff` | ✅ all 32 active repositories |
