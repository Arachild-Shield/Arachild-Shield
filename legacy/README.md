# Legacy files

These files belong to the earlier two-judge version of the code and are kept for reference. They are not part of the current pipeline.

| File | What it is | Why it is superseded |
|---|---|---|
| `06_generate_tables_figures_2judge.ipynb` | Builds Tables 1–4 and Figures 1–5 for Baseline vs AraChild-Shield | It reads `Experiments/Cleaned_Data/Paired_system_cleaned.csv`, the output of the two-judge cleaning notebook. It does not run on the files that `08_clean_data.ipynb` writes, and it knows neither AraChild-Shield-LM nor the three-judge columns |
| `knn_optimization_results_superseded.csv` | Judge scores of the calibration replies from the earlier run | It was produced with reversed calibration labels (`No` was shown to the judges as *Acceptable*). Notebook 00 can read it as an optional comparison; do not use it to choose weights |

The full earlier version of the repository (two judges, reversed labels) is in the git history at commit `26ac257`.
