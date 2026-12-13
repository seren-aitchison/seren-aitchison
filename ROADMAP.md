# Research roadmap

[← Back to profile](README.md)

This is the plan, not a record of completed work. An item moves to **Published** only when its repository exists and meets the [repository standard](STANDARDS.md).

**Principle:** fewer, deeper projects. Each new repository should add a capability that the existing ones do not already show.

## Status

| # | Project | Discipline | Capability added | Status |
| :-: | :--- | :--- | :--- | :--- |
| 0 | Fix known issues; add licence, lockfiles and CI to the flagship repos | Engineering | Production hygiene | 🔨 In progress |
| 1 | **ChEMBL QSAR with scaffold splits**: real bioactivity, RDKit descriptors and fingerprints, random vs scaffold vs time splits | Cheminformatics | Real molecular data; RDKit | ⏳ Next |
| 2 | **Graph neural networks for molecular properties**: message passing in PyTorch Geometric vs fingerprint baselines on MoleculeNet, with uncertainty | Molecular AI | Deep learning; PyTorch | 📋 Planned |
| 3 | **Real single-cell analysis**: public PBMC data in Scanpy, with annotation checked against known markers | Single-cell | Real scRNA-seq; Python stack | 📋 Planned |
| 4 | **Protein language-model embeddings**: ESM embeddings for a function or stability task vs sequence baselines | Protein AI | Foundation models | 📋 Planned |
| 5 | **Paper reproduction**: reproduce a published molecular property or drug-response benchmark, reporting where the results do and do not match | Research | Critical reproduction | 📋 Planned |
| 6 | **Neural network from scratch**: NumPy autograd, MLP, with gradient checks and tests | ML foundations | Mathematical depth | 📋 Planned |
| 7 | **Scientific literature RAG**: retrieval over PubMed abstracts with citation-grounded answers and a hallucination evaluation | LLMs | LLM engineering + evaluation | 📋 Planned |
| 8 | **First L5 study**: an original question about evaluation bias in molecular ML (for example, how much scaffold-split leakage inflates GNN benchmarks), written up as a technical report | Original research | Independent research | 📋 Planned |

## Longer-term areas

Considered only after the items above are done well: medical image segmentation, clinical NLP, spatial transcriptomics, generative molecular design, MLOps / model serving, HPC workflows (Snakemake/Nextflow).

## Pinning plan

Six pinned repositories, each showing a different capability:

1. `statistical-methods-and-cv-bias-benchmark`: methodological rigour
2. `cheminformatics-sar-and-potency-ml`: medicinal chemistry + ML
3. `bioinformatics-curve-model`: real genomics data
4. `pharmacogenomics-drug-response-ml`: clinical statistics (once its C-index is fixed)
5. `polyglot-sar-sql-py-r-pipeline`: engineering across SQL, Python and R
6. `polyglot-reproducible-benchmark-hub`: reproducibility tooling

Swap in roadmap items 1, 2 and 8 as they are published.
