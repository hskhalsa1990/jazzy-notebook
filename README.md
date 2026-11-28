# 🎷 Jazzy Notebook

**An interactive Jupyter/Colab notebook that explains, analyses and visualises the [Jazzy](https://github.com/AstraZeneca/jazzy) hydration free energy model, with 40 2D charts, 30+ 3D diagrams, 8 comparison tables and a 21-language polyglot section.**

Jazzy predicts the **hydration free energy** of small molecules and the **strength of their hydrogen-bond donors/acceptors**. This project re-implements the model's formulas in plain NumPy/Pandas, so almost everything runs **without** RDKit or kallisto, and then explores the results on three public datasets.

> The notebook text is written in Punjabi (ਪੰਜਾਬੀ); code, charts and tables are universal.

---

## 📌 Quick start

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn
jupyter notebook jazzy_notebook.ipynb
```

- Works in **Google Colab** too: upload all files to the same session folder (the project is flat, no sub-folders).
- Optional: `pip install plotly` for the interactive 3D charts.
- Optional: `pip install jazzy` (needs rdkit + kallisto) for the live per-molecule calculation cells in section 6.
- Running the notebook creates two helper folders, `polyglot/` and `charts_html/`. They are git-ignored.

---

## 🧭 Notebook workflow

```mermaid
flowchart LR
    A[Formulas and parameters] --> B[Load datasets]
    B --> C[Metrics per class]
    C --> D[40 2D charts]
    C --> E[30+ 3D diagrams]
    C --> F[8 comparison tables]
    B --> G[Guthrie and HSD11B1 analysis]
    A --> H[Live jazzy cells - optional]
    A --> I[Same formula in 21 languages]
    D --> J[gallery.html]
    E --> J
    F --> J
```

## 🧮 The model in one picture

```mermaid
flowchart TD
    M[Molecule SMILES] --> AP[ΔG apolar: g0 + gs·ns + gr·ring + gpi1·nsp + gpi2·nsp2]
    M --> PO[ΔG polar: donors gd·sd·nH^expd and acceptors ga·sa·nlp^expa]
    M --> IN[ΔG interaction: gi · f]
    AP --> T[ΔG total]
    PO --> T
    IN --> T
    T --> C[Compare with experiment]
```

$$\Delta G_{tot} = \Delta G_{apolar} + \Delta G_{polar} + \Delta G_{interaction}$$

The 11 fitted parameters are stored in `best_params.json`.

---

## 📊 Results at a glance (Gerber set, 292 molecules)

| Class | n | MAE | RMSE | Bias | R² |
|---|---:|---:|---:|---:|---:|
| All molecules | 292 | 2.470 | 4.065 | -0.317 | 0.903 |
| Hydrocarbon | 84 | 0.940 | 1.220 | -0.353 | 0.978 |
| O-containing | 123 | 2.257 | 3.754 | -0.989 | 0.840 |
| N-containing | 79 | 4.260 | 5.926 | 1.089 | 0.684 |
| S/P-containing | 6 | 4.677 | 5.666 | -4.560 | 0.244 |

Pearson r (Exp vs Calc) = **0.950**, Spearman ρ = **0.960**. Hydrocarbons fit best, N-containing molecules fit worst.

![Class performance table](table_01_class_performance.png)

---

## 🧊 3D diagrams

![3D scatter](3d_01_scatter.png)
*Experimental vs calculated vs heavy atoms*

![3D surface](3d_02_surface_apolar.png)
*ΔG apolar surface (ring = 0 / 1)*

![3D wireframe](3d_03_wireframe_polar.png)
*ΔG polar wireframe with contour*

![3D bars](3d_04_bar_class_bucket.png)
*Class × error bucket 3D bars*

![3D trisurf](3d_05_trisurf_kde.png)
*Trisurf of absolute error and KDE density surface*

![3D sensitivity](3d_07_sensitivity.png)
*Parameter sensitivity*

![Contour, helix, torus, Möbius](3d_08_11_contour_helix_torus_mobius.png)
*contour3D, helix, torus, Möbius strip*

![PCA, histogram, ridgeline, quiver, stem, voxel](3d_12_17_pca_hist_ridge_quiver_stem_voxel.png)
*PCA, 3D histogram, ridgeline, quiver, stem, voxel*

![ΔG surface, bar, KDE, projection, ellipsoid, ECDF](3d_20_dG_surface_bar_kde_projection_ellipsoid_ecdf.png)
*ΔG total surface, 3D MAE bars, KDE landscape, wall projections, 2σ ellipsoid, ECDF planes*

![Orbital, knot, helix, sinc, saddle, Lissajous](3d_21_orbital_knot_helix_sinc_saddle_lissajous.png)
*Orbital lobes, trefoil knot, double helix, sinc ripple, saddle, Lissajous*

![Sensitivity, lollipop, voxel, cylindrical](3d_22_sensitivity_lollipop_voxel_cylindrical.png)
*Sensitivity surface, 3D lollipop, voxel density, cylindrical scatter*

![Polyglot languages 3D](3d_polyglot_languages.png)
*Source size of the same formula across languages*

---

## 📈 2D charts (selection)

![Parameter comparison](2d_c05.png)
*Config default vs Optuna-tuned parameters*

![Pareto, Bland-Altman, residual, Lorenz, slope, errorbar](2d_10_pareto_bland_residual_lorenz_slope_errorbar.png)

![Area, rose, funnel, step, cumulative, bump](2d_11_area_rose_funnel_step_cumulative_bump.png)

![Comparison charts from tables](2d_12_comparison_charts_from_tables.png)

All 40 charts are in `2d_*.png` and in one scrollable page, `gallery.html`.

---

## 🗂️ Comparison tables

Each table exists as `.csv`, `.html` and `.png`.

| # | Table | Files |
|---|---|---|
| 01 | Class performance | `table_01_class_performance.*` |
| 02 | Parameters: config vs Optuna | `table_02_parameters_config_vs_optuna.*` |
| 03 | By molecule size | `table_03_by_molecule_size.*` |
| 04 | By aromatic count | `table_04_by_aromatic_count.*` |
| 05 | Best vs worst predictions | `table_05_best_vs_worst_predictions.*` |
| 06 | Class by error bucket | `table_06_class_by_error_bucket.*` |
| 07 | Dataset comparison | `table_07_dataset_comparison.*` |
| 08 | Statistical tests | `table_08_statistical_tests.*` |

![Dataset comparison](table_07_dataset_comparison.png)
![Statistical tests](table_08_statistical_tests.png)

---

## 📁 Files (flat, no sub-folders)

| File | Purpose |
|---|---|
| `jazzy_notebook.ipynb` | The main notebook |
| `gallery.html` | Every chart and table on one page (opens in a phone browser) |
| `gerber_curated.txt` | Gerber hydration free energies (292 molecules) |
| `guthrie_trimmed.csv` | Guthrie solvation dataset (3,316 rows) |
| `hsd11b1_experimental.txt`, `hsd11b1_smiles.txt` | HSD11B1 inhibitor series |
| `best_params.json` | Optuna-tuned parameters |
| `2d_*.png`, `3d_*.png`, `table_*` | Generated figures and tables |

## 🔁 Re-generate everything

Run all cells of `jazzy_notebook.ipynb`. Every figure and table above is rebuilt in the current folder.

## 🙏 Credits and licence

This is an educational re-implementation and visual study of **Jazzy** by AstraZeneca (Apache-2.0): https://github.com/AstraZeneca/jazzy. The datasets come from the `data` folder of that project. Please cite the original Jazzy paper when you use the model for research. This project follows the same Apache-2.0 licence.

**Author:** Harpreet Singh
