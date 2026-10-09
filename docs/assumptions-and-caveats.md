# Assumptions and caveats

This repository is an educational A/B-testing analysis. Its input file records observed group labels, exposure summaries, and a binary conversion field, but the repository does not document the experiment's randomization procedure, eligibility rules, assignment timing, or business cost model.

Before treating the notebook's statistical output as a decision recommendation, verify that:

- users were assigned to `ad` and `psa` under a valid experiment design;
- each row represents the intended unit of analysis and duplicate-user handling is defined;
- conversion attribution and the measurement window match the question being asked;
- practical impact is reported alongside statistical significance;
- the data source, collection period, and preprocessing steps are recorded with the run.

The notebook's saved charts and outputs are useful examples, but they are snapshots of a particular run. Re-run the notebook against the exact dataset version used for any result you need to reproduce.
