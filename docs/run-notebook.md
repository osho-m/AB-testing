# Reproduce the notebook

The analysis is stored in `code/A_B_test_analysis_on_marketing_data.ipynb`. It expects a file named `marketing_AB.csv` in the kernel's current working directory.

Launch Jupyter from the repository root.

```bash
python -m pip install pandas numpy matplotlib seaborn plotly scipy notebook
jupyter notebook code/A_B_test_analysis_on_marketing_data.ipynb
```

The kernel may start in a different directory from the shell. Run `from pathlib import Path` and `print(Path.cwd())` in a cell and choose the corresponding path for the first `pd.read_csv` call.

| Kernel directory | CSV argument |
| --- | --- |
| Repository root | `'Data/marketing_AB.csv'` |
| `code/` | `'../Data/marketing_AB.csv'` |
| `Data/` | `'marketing_AB.csv'` |

The raw frame should contain 588,101 rows and seven columns. The next cells drop the exported `Unnamed: 0` column and replace spaces in the remaining names with underscores. If the drop fails on a second run, reload the CSV first.

The notebook contains saved outputs from a prior run. Re-executing it with a different input file or package version can change plots and statistical values; keep a note of the data version and environment used for any result you share.
