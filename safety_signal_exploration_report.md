# Safety-Signal Exploration Report

## Question

What descriptive reporting patterns appear in the supplied synthetic adverse-event reports, and do any warrant expert review?

## Dataset and method

The [supplied training CSV](https://edvyro.in/datasets/adverse_drug_reactions_sample.csv) contains **8 reports**. It is synthetic and is used here for practice only. Drug, reaction, severity, and outcome text was trimmed, whitespace-normalized, and standardized; age was converted to numeric and grouped as `<18`, `18–44`, `45–64`, and `65+`. No records were removed. The data-quality checks found **0 duplicate report IDs**, **0 reports missing a required analysis field**, and **0 missing age groups**.

Report counts and shares use the 8 supplied reports as the denominator. A report was flagged serious when its outcome explicitly indicated hospitalization, death, life threat, disability, congenital anomaly, or another medically important condition, or when the supplied severity label was `Life-Threatening`. Symptom severity and seriousness are distinct; `Severe` alone is not the seriousness rule. This screening definition is transparent but does not replace case adjudication.

## Verified findings

1. **Drug and reaction frequencies:** 8 distinct suspected drugs and 8 distinct reactions were reported. Each appeared once (**1/8; 12.5%**).
2. **Serious-report proportion:** **3/8 (37.5%)** were flagged by the stated rule. All three had a `Hospitalized` outcome; one of these also carried the `Life-Threatening` severity label.
3. **Age and outcomes:** 4 reports were ages 45–64 (50%), 2 were 18–44 (25%), and 2 were 65+ (25%); none were under 18. Outcomes were recovered 3 (37.5%), hospitalized 3 (37.5%), recovering 1 (12.5%), and not recovered 1 (12.5%).
4. **Drug–reaction combinations:** all 8 combinations occurred once; **none repeated** in this sample. The chart therefore shows ties rather than a recurring combination.

## Interpretation and caveats

These are counts among a tiny synthetic sample, not population rates. There is no exposure denominator or comparison group, so the data cannot estimate incidence or relative risk. A report does not establish that the suspected drug caused the event. Small counts, under-reporting, stimulated reporting, duplicate submissions in larger datasets, missing clinical detail, and reporter or selection differences can distort reporting patterns. The serious proportion is sensitive to the screening definition and is not an expert determination.

## Next step

Treat any pattern from this exercise only as a prompt for qualified pharmacovigilance and clinical review. For a meaningful follow-up, use a larger quality-checked dataset with duplicate review, relevant exposure denominators, and appropriate comparator data; have experts review individual case details before drawing safety conclusions.

## Reproducibility

Run all cells in [the notebook](./adverse_event_signal_exploration.ipynb) from the repository root. It reads [the included CSV](./data/adverse_drug_reactions_sample.csv) and generates the [drug–reaction count chart](./outputs/high_frequency_drug_event_combinations.png).
