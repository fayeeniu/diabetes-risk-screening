# Data

The dataset is not redistributed in this repository.

1. Download **Diabetes Health Indicators Dataset** (Alex Teboul, Kaggle), which is derived from the CDC's BRFSS 2015 survey:
   https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset
2. Put `diabetes_012_health_indicators_BRFSS2015.csv` (253,680 rows, 21 features plus the `Diabetes_012` target) in this folder.

Target: `Diabetes_012`, where 0 = no diabetes (or only during pregnancy), 1 = prediabetes, 2 = diabetes. The notebook turns this into a binary screening target (diabetes vs not).
