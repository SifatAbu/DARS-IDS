# DARS-IDS

Drift-aware, risk-calibrated sample admission for poisoning-resilient online intrusion detection.

Advanced Computer Networks course project, American International University-Bangladesh (AIUB).

**Team:** Maria Hossain Jotey, Abu Sifat, Sanzida Binta Huq  
**Supervisor:** Dr. Nahar Sultana

An online intrusion detector has to keep learning when normal traffic changes. If it learns from labels that an attacker has tampered with, the attacker can poison the model. DARS-IDS scores each new sample and then accepts it, quarantines it for review, or rejects it. A candidate model is kept only if it passes a validation check.

## What is in this repository

| Path | Contents |
| --- | --- |
| `DARS-IDS_Experiments.ipynb` | Data preparation, drift and poisoning simulation, the detector, and the evaluation |
| `results/DARS-IDS_UNSW-NB15_Results.csv` | UNSW-NB15 comparison and ablation |
| `results/DARS-IDS_CIC-IDS2017_Results.csv` | CIC-IDS2017 comparison |
| `results/DARS-IDS_Ablation_Plots.png` | Macro F1 and poisoning acceptance rate on UNSW-NB15 |
| `requirements.txt` | Python packages used for the saved run |

The raw datasets are not included.

## Results

These numbers come from running `DARS-IDS_Experiments.ipynb` from top to bottom. They are a single run with seed 42. Higher macro F1 is better. Poisoning acceptance rate is the share of poisoned samples that were admitted, so lower is better.

### UNSW-NB15

Sudden drift, with label flipping on the attack traffic.

| Method | Macro F1 | Poison accepted |
| --- | ---: | ---: |
| No defense | 0.8582 | 100.00% |
| Drift reset only | 0.8469 | 100.00% |
| DARS-IDS without SHAP | 0.8951 | 1.19% |
| DARS-IDS without rollback | 0.8707 | 0.01% |
| DARS-IDS | 0.8965 | 1.87% |

Other attacks with the full method:

| Drift | Attack | Macro F1 | Poison accepted |
| --- | --- | ---: | ---: |
| Gradual | Feature manipulation | 0.8506 | 24.18% |
| Recurring | Clean-label | 0.8157 | 0.00% |

### CIC-IDS2017

Sudden drift, with label flipping.

| Method | Macro F1 | Poison accepted |
| --- | ---: | ---: |
| No defense | 0.8712 | 100.00% |
| DARS-IDS | 0.9178 | 19.20% |

On this run, removing rollback admitted less poison than the full method, and removing SHAP was close to the full method on macro F1. The clean-label row reports 0% poison accepted. That figure should be read together with the notebook, not as proof that clean-label attacks are solved.

## Setup

1. Install Python 3.12 and the packages:

```bash
pip install -r requirements.txt
```

2. Download the datasets from their official pages and place the CSV files as follows.

UNSW-NB15, from the [UNSW Canberra dataset page](https://research.unsw.edu.au/projects/unsw-nb15-dataset):

```text
data/unsw/UNSW_NB15_training-set.csv
data/unsw/UNSW_NB15_testing-set.csv
```

CIC-IDS2017 MachineLearningCSV files, from the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html):

```text
data/cic/
```

The notebook searches `data/cic` recursively, so the CSV files may sit in a subfolder. If the folders are empty and the downloaded `.zip` files are placed in `data/`, the first cell extracts them.

3. Open the notebook and run every cell in order:

```bash
jupyter notebook DARS-IDS_Experiments.ipynb
```

The run writes the tables and the plot into `results/`. A full run takes a while, mostly because of the SHAP checks.

## Notes

- Drift and poisoning are simulated on top of the public datasets. They are not captures from a live network.
- The saved outputs were produced with the package versions in `requirements.txt`.
