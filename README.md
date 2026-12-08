# Readmission Risk

Predicting whether a diabetic patient will be **readmitted to the hospital**, using about 100,000 real US hospital encounters.

> Work in progress: exploratory analysis is done, and feature engineering and modeling are next.

## The data

The [Diabetes 130-US Hospitals](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008) dataset from the UCI Machine Learning Repository:

- **101,766 encounters** across **50 columns**
- Demographics, admission details, lab tests, diagnoses, and diabetes medications
- Target: `readmitted` (`<30` days, `>30` days, or `NO`)

The dataset description is in `data/description.pdf`.

## What's done

`notebooks/eda.ipynb` covers:

1. **Data check:** shape, types, summary statistics, and duplicates (there are none)
2. **Missing values:** `max_glu_serum` and `A1Cresult` are the only columns with nulls
3. **Distributions:** histograms of every numeric and categorical feature
4. **Outliers:** boxplots for every numeric feature
5. **Target:** how readmission status is distributed across the three classes

## Next steps

- [ ] Keep more of the data when handling missing values. `max_glu_serum` is missing for most rows, so dropping every row with a null throws away about 95% of the dataset. Treating "not measured" as its own category keeps those rows.
- [ ] Encode the categorical columns (race, gender, age bands, medications, diagnoses) so a correlation matrix and models can run on them
- [ ] Group the ICD-9 diagnosis codes into broader categories
- [ ] Decide on the target: predict `<30` day readmission (the clinically important case) as a yes/no problem
- [ ] Train a baseline and a Random Forest, then compare them with recall and ROC-AUC
- [ ] Use feature importance to explain what drives readmission risk

## Stack

Python, pandas, NumPy, matplotlib, scikit-learn

## Repo layout

```
data/
  diabetic_data.csv
  description.pdf
notebooks/
  eda.ipynb
  feature-engineering.ipynb   (coming next)
```
