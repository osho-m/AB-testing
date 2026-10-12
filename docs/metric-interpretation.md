# Metric interpretation

The notebook counts converted and non-converted users separately for the `ad` and `psa` groups. In its cells labelled “conversion rates,” it divides converted counts by non-converted counts:

```text
converted / not_converted
```

This gives the **odds** of conversion within one group. An odds ratio would divide the ad group's odds by the PSA group's odds. The conversion rate instead uses everyone in the group as its denominator.

```text
converted / (converted + not_converted)
```

The same converted-to-not-converted calculation is used for the day-of-week and hour-of-day charts. Those charts are useful as exploratory summaries of the ad group, but their values should not be compared to conventional percentage conversion rates without converting the denominator.

## Recompute the rates

Run this after the column-cleaning cell. The mean of the Boolean `converted` column is the fraction of users who converted.

```python
assert df["user_id"].is_unique
assert df["converted"].notna().all()
groups = df.groupby("test_group")["converted"].agg(["sum", "size", "mean"])
print(groups)
gap = groups.loc["ad", "mean"] - groups.loc["psa", "mean"]
print(f"Ad minus PSA: {100 * gap:.3f} percentage points")
```

The pie chart answers a different question. It divides the 14,423 ad conversions by all 14,843 conversions. That large slice partly reflects how many more users saw ads. To find the chance of conversion among ad recipients, divide by the 564,577 users in the ad group.
