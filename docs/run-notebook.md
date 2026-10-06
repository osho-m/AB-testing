# Reproduce the notebook

The analysis is stored in `code/A_B_test_analysis_on_marketing_data.ipynb`. It expects a file named `marketing_AB.csv` in the kernel's current working directory.

The repository already tracks that file at `Data/marketing_AB.csv`. Start Jupyter from `Data/` so the notebook's existing relative read works without modifying the notebook:

```bash
python -m pip install pandas numpy matplotlib seaborn plotly scipy jupyter
cd Data
jupyter notebook ../code/A_B_test_analysis_on_marketing_data.ipynb
```

Run the cells in order. The notebook first removes the exported `Unnamed: 0` column, then normalizes remaining column names by replacing spaces with underscores. Later cells therefore refer to fields such as `test_group`, `user_id`, `most_ads_day`, and `most_ads_hour`.

The notebook contains saved outputs from a prior run. Re-executing it with a different input file or package version can change plots and statistical values; keep a note of the data version and environment used for any result you share.
