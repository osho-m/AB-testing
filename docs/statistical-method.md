# Statistical-method notes

The notebook compares the binary `converted` field between the `ad` and `psa` groups. After cleaning column names, it separates the rows with `test_group == 'ad'` and `test_group == 'psa'`.

Its significance section currently performs these steps:

1. Runs `scipy.stats.shapiro` on each group's `converted` values.
2. Runs `scipy.stats.levene` to inspect variance homogeneity.
3. Runs `scipy.stats.ttest_ind(psa.converted, ad.converted)` and reports the resulting statistic and p-value.

Because `converted` is a binary outcome, the test operates on values interpreted as 0/1. The notebook's result should be read as evidence about a difference in observed group means under its assumptions, not as standalone proof that the ad caused the difference.

For a production experiment analysis, document assignment and exposure rules, predeclare the primary metric, report an effect size and interval, and choose an inference method appropriate for binary outcomes. The notebook imports `mannwhitneyu` but does not call it in the current workflow.
