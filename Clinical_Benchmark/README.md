# Clinical benchmark: quantum kernel and hybrid classifiers

Code and results for the paper *Quantum Kernel and Hybrid Classifiers for Clinical Disease Detection Compared with Classical Models*.

| File | Content |
|---|---|
| `QMed_Clinical_Benchmark.ipynb` | Full run on Kaggle: submitted setup (Part A) and revision runs R0–R4 (Part B) |
| `results/fold_indices.csv` | Train/test patient indices of all 25 outer folds (5 seeds × 5 folds) per dataset |
| `results/benchmark_folds_v3.csv` | Fold-level scores of the submitted models |
| `results/rev_quantum_kernel_folds.csv` | Quantum kernels re-tuned on the extended bandwidth grid (π/64 to π/2) |
| `results/rev_selected_bandwidth.csv` | Bandwidth chosen by nested CV in each fold |
| `results/rev_variational_folds.csv` | Tuned VQC and hybrid QNN (Cleveland) |
| `results/rev_ablation_folds.csv` | Hybrid QNN against its circuit-free classical twin (Cleveland) |
| `results/rev_table2.csv`, `rev_table2_folds.csv` | Table II of the paper and its fold-level values |
| `results/rev_stats_*.csv` | Corrected paired t-tests, TOST equivalence tests and Holm-adjusted p-values |
| `results/pca_loadings.csv` | PCA loadings of the four components |
| `figures/` | Feature-map circuits and paired-difference plot |

**Reproduce:** open the notebook on Kaggle (Internet on), then *Save Version → Save & Run All*. Seeds 0–4 with `StratifiedKFold(5, shuffle=True, random_state=seed)`; seed 0 reproduces the submitted fold scores exactly.
