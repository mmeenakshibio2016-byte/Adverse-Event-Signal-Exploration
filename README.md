# Adverse Event Signal Exploration

Training-only exploration of synthetic adverse-event reports. The analysis is descriptive: a reporting pattern is not proof of causation, and no risk or incidence can be estimated from these records.

**Live project page:** [Adverse Event Signal Exploration](https://mmeenakshibio2016-byte.github.io/Adverse-Event-Signal-Exploration/)

## Deliverables

- [Live project page](https://mmeenakshibio2016-byte.github.io/Adverse-Event-Signal-Exploration/)
- [Reproducible notebook](./adverse_event_signal_exploration.ipynb)
- [Safety-signal exploration report](./safety_signal_exploration_report.md)
- [Supplied synthetic dataset](./data/adverse_drug_reactions_sample.csv)
- [Generated drug–reaction chart](./outputs/high_frequency_drug_event_combinations.png)

## Run

From the repository root, install the packages listed in `requirements.txt`, open `adverse_event_signal_exploration.ipynb` in Jupyter, and run all cells. The notebook reads the included CSV and writes the chart to `outputs/`.

All records are retained. The notebook reports data-quality checks, cleans drug/reaction/severity/age/outcome fields, calculates report frequencies and a clearly defined seriousness screening proportion, and visualizes drug–reaction counts. The seriousness screening rule is not a substitute for expert case review.
