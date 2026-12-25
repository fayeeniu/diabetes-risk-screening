# diabetes-risk-screening

A diabetes screening model built on 253,680 responses to the CDC's 2015 health survey (BRFSS). Its threshold is tuned for a screen-then-confirm workflow, because a missed case costs more than a follow-up blood test.

## Results

Per 1,000 people screened (held-out test set, XGBoost at threshold 0.42):

| | Flagged | Not flagged |
|---|---|---|
| Has diabetes | 131 | 22 |
| No diabetes | 324 | 523 |

Recall is 0.857, so about 6 in 7 people with diabetes are caught. The cost is about 2.5 confirmatory tests for every case found.

| Model | Threshold | Recall | Precision | Balanced accuracy | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Logistic regression | 0.40 | 0.858 | 0.284 | 0.734 | 0.812 | 0.413 |
| Random forest | 0.46 | 0.809 | 0.303 | 0.737 | 0.816 | 0.434 |
| **XGBoost** | **0.42** | **0.857** | 0.288 | **0.738** | **0.820** | **0.442** |

Each threshold maximises F₂, which weights recall twice as heavily as precision. All three models rank the same risk factors highest: BMI, general health, high blood pressure, age and difficulty walking.

Without using any labels, K-Means (k = 3, on 12 principal components) split the population into segments with 3.5%, 9.7% and 32.2% diabetes prevalence. The silhouette score is 0.23, so treat the segments as intervention bands, not natural groups.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook notebooks/diabetes_prediction_project.ipynb
```

Download the dataset into `data/` first (see [`data/README.md`](data/README.md)). On macOS, XGBoost needs OpenMP: `brew install libomp`.

## Next steps

- Validate on another survey year.
- Check recall and false-positive rates across income and education groups before any use.
- Model prediabetes as its own class instead of merging it.
- Add RFE-based feature selection.

## About

Individual coursework for the Fundamentals of AI and Data Mining module, MSc Applied AI, University of Warwick, 2026. Marked at Merit (68). Data: [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset), derived from the CDC BRFSS 2015. MIT licence.
