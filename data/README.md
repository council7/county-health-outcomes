# Data

`county_health_clean.xlsx` is my cleaned version of the 2025 County Health
Rankings national data file: one row per county (5-digit FIPS code), with the
outcome measures (life expectancy, poor physical health days, poor mental
health days) and the candidate drivers used in the models.

Source: County Health Rankings & Roadmaps, University of Wisconsin Population
Health Institute, 2025 release. The original national data file can be
downloaded from countyhealthrankings.org. The source data belongs to its
publisher and is credited here; my cleaning and modeling are my own.

Cleaning notes:
- Counties with missing outcome or driver values were left out of the models
  that needed them (367 counties were not clustered for this reason).
- Negative provider ratios mean a county reports zero providers; these were
  excluded from the provider-ratio measures.
