# A/B Test Analysis on Marketing Data

How often did people convert after seeing an ad compared with a public service announcement? This analysis compares the two groups in the marketing dataset.

---

## Project Overview

The [campaign file](Data/marketing_AB.csv) contains one row per user. Dividing conversions by everyone in each group gives the following results.

| Group | Conversions | Users | Conversion rate |
| --- | ---: | ---: | ---: |
| Ad | 14,423 | 564,577 | 2.555% |
| PSA | 420 | 23,524 | 1.785% |

The observed difference is **0.769 percentage points**, calculated before rounding. [Recompute the rates](docs/metric-interpretation.md) to see why the notebook's odds and pie chart give different numbers.

---

## Dataset

**File:** `marketing_AB.csv`  
**Size:** 588,101 users

| Feature | Description |
|---|---|
| `user id` | Unique user identifier |
| `test group` | `ad` — saw the advertisement; `psa` — saw the Public Service Announcement |
| `converted` | `True` if user purchased the product; `False` otherwise |
| `total ads` | Total number of ads seen by the user |
| `most ads day` | Day of the week the user saw the most ads |
| `most ads hour` | Hour of the day the user saw the most ads |

### Key Dataset Stats
- **Total users:** 588,101
- **Ad group:** 564,577 users
- **PSA group:** 23,524 users
- **Average ads seen per user:** ~24.8
- **Most common day for ad exposure:** Friday

---

## Analysis Workflow

1. **Data Loading & Cleaning** — Load dataset, drop unnecessary index column
2. **Exploratory Data Analysis (EDA)** — Descriptive statistics, group distributions
3. **Conversion Rate Analysis** — Compare conversion rates between `ad` and `psa` groups
4. **Visualisation** — Bar plots, conversion breakdowns by day and hour using Seaborn, Matplotlib, and Plotly
5. **Statistical Significance Testing** — Shapiro and Levene checks followed by an independent-samples t-test in the notebook

---

## Tech Stack

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly Express
- SciPy

---

## Project Structure

```
AB-testing/
│
├── Data/
│   └── marketing_AB.csv                            # Tracked source data
├── Images/
│   ├── day.png
│   └── hour.png
└── code/
    └── A_B_test_analysis_on_marketing_data.ipynb   # Full analysis notebook
```

---

## Getting Started

### Prerequisites

```bash
python -m pip install notebook pandas numpy matplotlib seaborn plotly scipy
```

### Run the Notebook

```bash
jupyter notebook code/A_B_test_analysis_on_marketing_data.ipynb
```

If your kernel starts in `code/`, change the first read to `pd.read_csv('../Data/marketing_AB.csv')`. The [setup guide](docs/run-notebook.md) covers other working directories.

### Analysis notes

- [Reproduce the notebook](docs/run-notebook.md)
- [Statistical-method notes](docs/statistical-method.md)
- [Metric interpretation](docs/metric-interpretation.md)
- [Assumptions and caveats](docs/assumptions-and-caveats.md)

---

## Key Concepts Demonstrated

- **A/B Testing Framework** — Experimental vs control group design
- **Conversion Rate Analysis** — Measuring campaign effectiveness
- **Statistical Significance Testing** — Determining if results are not due to chance
- **Data Visualisation** — Identifying patterns by day, hour, and group
- **Business Insight Generation** — Translating statistical results into actionable conclusions

---

## Business Context

> *"The idea of the dataset is to analyze the groups, find if the ads were successful, how much the company can make from the ads, and if the difference between the groups is statistically significant."*

---

## Author

**Osho Muralidaran**  
[LinkedIn](https://www.linkedin.com/in/osho-m) · [GitHub](https://github.com/osho-m)
