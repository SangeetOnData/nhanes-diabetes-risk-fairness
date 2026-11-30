# Fairness-Focused Non-Invasive Machine Learning for Diabetes Risk Screening

MSc AI and Data Science research project using public NHANES data to investigate non-invasive machine-learning approaches for identifying adults who may have undiagnosed type 2 diabetes. This repository is an academic research artefact, not a clinical tool.

## Research scope

The project explores a screening-oriented prediction task using demographic, anthropometric, lifestyle and blood-pressure information. Laboratory measurements are used to define the research outcome and must not be included as predictors. The analysis considers discrimination, screening sensitivity/specificity, class imbalance, subgroup sensitivity differences, calibration, explainability and robustness.

## Repository contents

- `notebooks/01_data_preparation.ipynb` — imports public NHANES XPT files, merges on `SEQN`, derives variables, constructs the analytical cohort and saves a local processed CSV.
- `notebooks/02_eda_baseline_model.ipynb` — exploratory analysis and a leakage-conscious logistic-regression baseline.
- `notebooks/archive/03_week3_exploratory_fairness_explainability.ipynb` — archived progress snapshot with hard-coded aggregate results; not a final rerunnable model pipeline.
- `notebooks/archive/04_week4_exploratory_robustness_checks.ipynb` — archived progress snapshot with hard-coded aggregate robustness summaries; not a final rerunnable model pipeline.
- `results/figures/` and `results/tables/` — locations for reviewed, aggregate-only outputs.

## Data access and setup

NHANES is a public-use survey programme maintained by the US National Center for Health Statistics (NCHS). Obtain the appropriate public-use files from the official [NHANES data portal](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx). Check the cycle and component files required by the data-preparation notebook.

Do **not** commit raw source archives, XPT files, participant-level CSV files or other row-level data. For local execution, create the following folders (they are ignored by Git):

```text
data/
├── nhanes_raw/
│   └── Data.zip
└── processed/
```

Place the downloaded source archive at `data/nhanes_raw/Data.zip`. Run the notebooks from the repository's `notebooks/` directory. The preparation notebook writes the derived cohort to `data/processed/NHANES_Cleaned_Analytical_Cohort.csv`; the EDA notebook reads that file. The data files remain local and are not uploaded.

## Environment

Create a virtual environment and install the packages in `requirements.txt`. These are initial dependencies inferred from the notebooks; pin and verify versions after a successful clean run in your own environment.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Important reproducibility note

The uploaded progress notebooks represent more than one analysis stage. The Week 3 and Week 4 archived notebooks contain pre-entered aggregate metric tables and describe an earlier cohort of 2,529 adults (156 positives). The final dissertation describes a different development cohort and different model results. These archived values must not be presented as if they were reproduced by the final pipeline. A complete final modelling/evaluation notebook and a clean rerun are still required before this repository can claim to reproduce the dissertation's headline results.

Before publication, reconcile the cohort definitions, outcome construction, model set, split strategy, threshold selection, fairness mitigation and reported metrics against the final dissertation. Label any interim results as exploratory.

## Responsible interpretation and limitations

This is research into risk screening, not diagnosis. A positive model flag is not a confirmed diabetes diagnosis and requires appropriate clinical assessment. Performance, calibration and subgroup fairness may vary across populations and survey periods. The project does not establish clinical utility, prospective validity or readiness for autonomous clinical use.

## Citation and acknowledgement

Please cite the relevant NHANES cycle documentation and NCHS data files used in the analysis. Add your own project citation and institutional acknowledgement only in accordance with your university's guidance.

## Licence

No licence is included yet. Confirm that you have the right to license your original code and that your university permits public release before adding one.
