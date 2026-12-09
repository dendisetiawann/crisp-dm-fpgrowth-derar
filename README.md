# Dynamic Association Rule Mining for Sparse Retail Baskets: Comparing FP-Growth and DERAR

Reproducible experimental code and Google Colab notebook accompanying the CRISP-DM study comparing static **FP-Growth** baselines against sparse-calibrated **DERAR** (*Dynamic Extracting of Relevant Association Rules*, Essalmi & El Affar, 2025) on the real-world *Groceries* market basket dataset (9,835 receipts, 169 product categories).

## Authors (Group 1)
- **Apri Supandi Pasaribu**
- **Dendi Setiawan**
- **M. Wildan Alif**

Department of Informatics Engineering, Faculty of Science and Technology, Universitas Islam Negeri Sultan Syarif Kasim Riau, Pekanbaru, Indonesia.

## Repository Contents
| File | Description |
|---|---|
| `Association_Rules_DERAR_CRISP_DM_Kelompok_1.ipynb` | Self-contained 42-cell CRISP-DM notebook (Colab-ready) covering SHA-256 data verification, 6-check quality audit, FP-Growth sensitivity analysis, 5-stage DERAR with adaptive median stability calibration, 8-dimensional evaluation, checkout recommendation simulation, and automatic CSV/JSON export. |
| `README.md` | Project overview, verified summary results, and reproduction instructions. |
| `LICENSE` | MIT open-source license. |
| `CITATION.cff` | Citation metadata automatically parsed by GitHub and Zenodo. |

## Summary of Verified Results (`min_support = 0.005`)
| Model Configuration | Rules | Reduction | Confidence | Lift | MI (bits) | TCM | `whole milk` | Targets |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| FP-Growth loose (`conf >= 0.30`) | 487 | 0.0% | 42.5% | 2.169 | 0.00407 | 0.405 | 43.5% | 9 |
| FP-Growth strict (`conf >= 0.50`) | 120 | 75.4% | 55.4% | 2.379 | 0.00451 | 0.642 | 70.0% | 3 |
| DERAR (`lambda = 0.5`) | 124 | 74.5% | 51.5% | 2.540 | 0.00445 | 0.626 | 45.2% | 6 |
| **DERAR selected (`lambda = 1.0`)** | **101** | **79.3%** | **52.5%** | **2.551** | **0.00437** | **0.684** | **45.5%** | **5** |
| DERAR strict (`lambda = 1.5`) | 44 | 91.0% | 55.5% | 2.510 | 0.00422 | 0.925 | 61.4% | 5 |

- **Sparse-data calibration finding:** Applying DERAR's illustrative static stability cutoff (`>= 0.80`) retains **0 rules** on *Groceries* (maximum observed stability `0.700`). Calibrating Stage 1 adaptively via dataset median stability (`>= 0.246`) with `Lift > 1` yields 101 high-lift rules with controlled `whole milk` dominance (`45.5%`).

## Reproduction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dendisetiawann/crisp-dm-fpgrowth-derar/blob/main/Association_Rules_DERAR_CRISP_DM_Kelompok_1.ipynb)

1. Click the **Open in Colab** badge above to launch `Association_Rules_DERAR_CRISP_DM_Kelompok_1.ipynb` directly from this repository.
2. Select **Runtime → Run all** to execute the full CRISP-DM pipeline end-to-end.

The notebook is fully self-contained: it installs `mlxtend` if needed, downloads and verifies the *Groceries* dataset via SHA-256 checksum, reproduces every table and figure deterministically, and saves all CSV/JSON outputs into `hasil_presentasi_derar/`.

<details>
<summary>Dataset checksum &amp; exported output files</summary>

- **Dataset SHA-256:** `647a3682b3056ba11285e539b13146eecf7a27063491d4b09b4c531736d0a980`
- **Exported files (`hasil_presentasi_derar/`):** `aturan_derar_final.csv`, `aturan_fpgrowth_baseline.csv`, `evaluasi_model.csv`, `rekomendasi_bundling_prioritas.csv`, `ringkasan.json`

</details>

## Dataset & Primary References
- **Dataset:** Hahsler, M., Hornik, K., & Reutterer, T. (2006). *Implications of probabilistic data modeling for mining association rules*. Springer. https://doi.org/10.1007/3-540-31314-1_73
- **DERAR (2025):** Essalmi, H., & El Affar, A. (2025). *Dynamic algorithm for mining relevant association rules via meta-patterns and refinement-based measures*. Information, 16(6), 438. https://doi.org/10.3390/info16060438
- **FP-Growth:** Han, J., Pei, J., & Yin, Y. (2000). *Mining frequent patterns without candidate generation*. ACM SIGMOD Record, 29(2), 1–12. https://doi.org/10.1145/335191.335372
- **Baseline Benchmark:** North, M. (2016). *Data Mining for the Masses* (2nd ed., Ch. 5). CreateSpace Independent Publishing Platform.

## License
Released under the [MIT License](LICENSE).
