# Metric interpretation

The notebook counts converted and non-converted users separately for the `ad` and `psa` groups. In its cells labelled “conversion rates,” it divides converted counts by non-converted counts:

```text
converted / not_converted
```

That quantity is a conversion **odds** ratio within a group, rather than the conventional conversion rate:

```text
converted / (converted + not_converted)
```

The same converted-to-not-converted calculation is used for the day-of-week and hour-of-day charts. Those charts are useful as exploratory summaries of the ad group, but their values should not be compared to conventional percentage conversion rates without converting the denominator.

The dataset is also heavily imbalanced between its `ad` and `psa` groups. Report both group sizes alongside a percentage or an absolute rate difference when communicating results, and avoid deriving revenue claims from the notebook alone because it contains no price, cost, or attribution fields.
