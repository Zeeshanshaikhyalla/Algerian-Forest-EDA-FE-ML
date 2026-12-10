# Algerian Forest Fires | EDA, Feature Engineering & Regression

This project explores forest fire records from two regions of Algeria and compares seven regression models for estimating the **Fire Weather Index (FWI)**.

**Linear Regression performed best** on the held-out test set, achieving an **R² of 0.9848** and a **mean absolute error of 0.5468 FWI points**.

## Dataset

The data covers Béjaïa and Sidi Bel Abbès from June to September 2012. The cleaned dataset contains **243 observations**, including weather measurements, fire-weather components, a region indicator, and a fire/no-fire label.

## Workflow

1. **Data cleaning** — Remove incomplete rows and a repeated header, standardize column names, convert numerical fields, and add a region indicator.
2. **Exploratory data analysis** — Visualize feature distributions, class balance, correlations, and monthly fire counts. The monthly plots use pooled data from both regions.
3. **Feature engineering** — Drop date columns, encode the fire/no-fire label, and split the data into 75% training and 25% testing with `random_state=42`. Use the training data for correlation-based feature selection with a threshold of `0.85` and fit `StandardScaler` on the selected training features.
4. **Model evaluation** — Compare test MAE and R² across seven regression models and plot actual versus predicted FWI.

## Model Results

| Model | Test MAE ↓ | Test R² ↑ |
| --- | ---: | ---: |
| **Linear Regression** | **0.5468** | **0.9848** |
| RidgeCV | 0.5642 | 0.9843 |
| LassoCV | 0.6359 | 0.9814 |
| ElasticNetCV | 0.6576 | 0.9814 |
| Ridge (`alpha=13`) | 0.8249 | 0.9740 |
| Lasso | 1.1332 | 0.9492 |
| ElasticNet | 1.8822 | 0.8753 |

## Project Files

| File | Description |
| --- | --- |
| [EDA & FE.ipynb](EDA%20%26%20FE.ipynb) | Data cleaning, feature engineering, and exploratory plots |
| [ML Model_trainning.ipynb](ML%20Model_trainning.ipynb) | Feature selection, scaling, model training, and evaluation |
| [Algerian_forest_fires_dataset_UPDATE.csv](Algerian_forest_fires_dataset_UPDATE.csv) | Raw dataset |
| [Algerian_forest_fires_cleaned_dataset.csv](Algerian_forest_fires_cleaned_dataset.csv) | Cleaned dataset used for training |
| [scaler.pkl](scaler.pkl) | Serialized standard scaler |
| [ridge.pkl](ridge.pkl) | The current notebook export cell saves the scaler to this file as well |

## Run Locally

From the project folder, install the dependencies and start JupyterLab:

```bash
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
python -m jupyterlab
```

1. Run **EDA & FE.ipynb** to inspect the data and regenerate the cleaned CSV.
2. Run **ML Model_trainning.ipynb** to train and evaluate the models.

## Evaluation Scope

The models estimate FWI from recorded inputs, including fire-weather components and the observed fire/no-fire label. The reported scores come from a random holdout within the 2012 dataset. To evaluate future fire risk, a follow-up experiment would use only predictors available at forecast time and test on a later period.
