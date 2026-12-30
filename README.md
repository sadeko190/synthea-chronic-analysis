# Chronic condition analysis on synthetic patient records

Exploratory analysis, classification and clustering on 1,163 **synthetic** patients from Synthea. No real patient data is used.

**Question:** can routine details (age, vital signs, costs, visit and medication counts) identify patients who have obesity, hypertension or diabetes?

## Results (decision tree, test set of 233 patients)

| Measure | Model | Baseline (predict "yes" for all) |
|---|---|---|
| F1 | 0.81 | 0.70 |
| Accuracy | 0.80 | 0.54 |
| ROC-AUC | 0.86 | 0.50 |

K-means clustering is exploratory only: the best silhouette score was 0.21, so groups overlap.

## What I corrected after the course version
- Removed the condition count from the inputs, because it contained the answer (data leakage).
- Stopped counting prediabetes as diabetes (diabetes cases fell from 364 to 73).
- Updated the written findings to match the outputs.

Together these changed test F1 from 0.88 to 0.81.

## Limitations
- Synthetic data only.
- BMI is used to diagnose obesity, so part of the prediction is circular.
- Medication and visit counts may reflect treatment of the condition.
- Not for clinical use.

## How to run
1. Download `synthea_sample_data_csv_nov2021.zip` from [synthea-sample-data](https://github.com/synthetichealth/synthea-sample-data/tree/master/downloads) and put it in this folder.
2. `pip install -r requirements.txt`
3. Run `01_exploratory_analysis.ipynb`, then `02_modelling.ipynb`.

**Tools:** Python, pandas, scikit-learn, Matplotlib, seaborn, Jupyter.
