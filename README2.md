# Prediction of Product Sales

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hjarrar14/Prediction-of-Product-Sales/blob/main/Prediction_of_Product_Sales.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-regression-orange)

Machine learning project that predicts the sales of food items in different stores, and shows which product and store features matter most for sales.

**Author:** Hisham Jarrar

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Data Cleaning](#data-cleaning)
4. [Exploratory Data Analysis](#exploratory-data-analysis)
5. [Preprocessing](#preprocessing)
6. [Modeling and Results](#modeling-and-results)
7. [Feature Importance](#feature-importance)
8. [Recommendation](#recommendation)
9. [Tools](#tools)
10. [Limitations](#limitations)

---

<a id="project-overview"></a>

## Project Overview

A retailer wants to understand which properties of **products** and **stores (outlets)** play an important role in increasing sales.

**Goal:** build a regression model that predicts `Item_Outlet_Sales` (the sales of one product in one store).

**Approach:**
1. Clean the data.
2. Explore it with charts and statistics.
3. Build a preprocessing pipeline.
4. Train and compare three models.
5. Explain the results for stakeholders.

---

<a id="dataset"></a>

## Dataset

- **Source:** [Google Drive file](https://drive.google.com/file/d/1syH81TVrbBsdymLT_jl2JIf6IjPXtSQw/view?usp=drive_link) (`sales_predictions_2023.csv`)
- **Size:** 8,523 rows and 12 columns
- **Content:** 1,559 different products, 16 item types, and 10 outlets
- **Target:** `Item_Outlet_Sales`

### Data Dictionary

<img width="786" alt="Data Dictionary" src="https://github.com/user-attachments/assets/b8c7a379-8192-48df-9f03-87048781c6be" />

---

<a id="data-cleaning"></a>

## Data Cleaning

| Problem found | What was done |
|---|---|
| Duplicate rows | None found (0 duplicates) |
| `Item_Fat_Content` had 5 labels (`Low Fat`, `LF`, `low fat`, `Regular`, `reg`) | Standardized to 2 labels: `low fat` and `regular` |
| `Item_Weight` missing in 1,463 rows (17.2%) | Imputed with the **median** inside the pipeline |
| `Outlet_Size` missing in 2,410 rows (28.3%) | Filled with a separate category `NA` inside the pipeline |

---

<a id="exploratory-data-analysis"></a>

## Exploratory Data Analysis

Four types of plots were used:

- **Histograms** to see the distribution of numeric features
- **Boxplots** to see statistical summaries and outliers
- **Countplots** to see how often each category appears
- **Heatmap** to see correlations between numeric features

### Histograms

![Product Sales Prediction Image](https://github.com/user-attachments/assets/de325cdd-bf90-4e79-86f6-cce087ee4ee5)

### Boxplots

![Statistical Analysis](https://github.com/user-attachments/assets/1ce13a45-e2a5-4b51-b85e-3e2ba82c332f)

Most `Item_Visibility` values are below 0.20, and the median is about 0.05. A few high values are outliers and should be explored more.

### Countplots

![Frequency](https://github.com/user-attachments/assets/37f21f17-d94a-4dad-ab8b-e65bedb97695)

- `Tier 3` is the most common outlet location type (39.3% of rows).
- `Supermarket Type1` is the most common outlet type (65.4% of rows).
- 64.7% of the products are `low fat`.

### Correlation Heatmap

![Product Sales Heatmap](https://github.com/user-attachments/assets/ddd93a7f-3318-45bb-b587-2ccb629e7807)

Correlation with the target (`Item_Outlet_Sales`):

| Feature | Correlation | Meaning |
|---|---|---|
| `Item_MRP` | **0.57** | Moderate positive. The strongest numeric predictor |
| `Item_Visibility` | -0.13 | Weak negative |
| `Item_Weight` | -0.06 | Very weak |
| `Outlet_Establishment_Year` | -0.05 | Very weak |

> **Note:** The heatmap also shows a 0.54 correlation between `Item_Weight` and `Outlet_Establishment_Year`. This comes from the missing weights being temporarily filled with `-1` before the heatmap was made. It is not a real relationship, so it is not used in the conclusions.

---

<a id="preprocessing"></a>

## Preprocessing

The data was split into train and test sets (`random_state=42`, default 75% / 25%).
A `ColumnTransformer` was fitted on the **training data only**, to avoid data leakage.

| Pipeline | Columns | Steps |
|---|---|---|
| Numeric | `Item_Weight`, `Item_Visibility`, `Item_MRP` | Median imputer → StandardScaler |
| Ordinal | `Item_Fat_Content`, `Outlet_Size`, `Outlet_Location_Type`, `Outlet_Type` | Constant imputer → OrdinalEncoder (with a fixed order) → StandardScaler |
| One-hot | `Item_Type`, `Outlet_Identifier`, `Outlet_Establishment_Year` | Constant imputer → OneHotEncoder |

`Item_Identifier` was dropped because it has very high cardinality (1,559 values).

---

<a id="modeling-and-results"></a>

## Modeling and Results

Three models were trained and compared:

1. Linear Regression
2. Random Forest (default settings)
3. Random Forest tuned with `GridSearchCV` (3-fold CV, 2,940 parameter combinations, 8,820 fits)

**Best parameters:** `max_depth=5`, `n_estimators=20`, `min_samples_leaf=2`, `max_features=None`, `oob_score=True`

### Test Data Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 804.12 | 1,092.86 | 0.567 |
| Random Forest (default) | 767.10 | 1,102.49 | 0.559 |
| **Tuned Random Forest** | **730.40** | **1,050.46** | **0.600** |

### Train vs. Test (checking overfitting)

| Model | Train R² | Test R² | Comment |
|---|---:|---:|---|
| Linear Regression | 0.562 | 0.567 | Balanced, but limited performance |
| Random Forest (default) | 0.938 | 0.559 | **Overfitting** |
| Tuned Random Forest | 0.610 | 0.600 | Balanced, best test score |

<details>
<summary>Full metrics (click to open)</summary>

**Linear Regression**
- Train: MAE = 847.129, MSE = 1,297,558.136, RMSE = 1,139.104, R² = 0.562
- Test: MAE = 804.120, MSE = 1,194,349.715, RMSE = 1,092.863, R² = 0.567

**Random Forest (default)**
- Train: MAE = 296.383, MSE = 182,992.934, RMSE = 427.777, R² = 0.938
- Test: MAE = 767.103, MSE = 1,215,476.625, RMSE = 1,102.487, R² = 0.559

**Tuned Random Forest**
- Train: MAE = 756.226, MSE = 1,154,413.205, RMSE = 1,074.436, R² = 0.610
- Test: MAE = 730.396, MSE = 1,103,475.652, RMSE = 1,050.464, R² = 0.600

</details>

---

<a id="feature-importance"></a>

## Feature Importance

**Linear Regression** (coefficients on scaled data, so the value is the change in sales for +1 standard deviation):

| Feature | Coefficient |
|---|---:|
| `Item_MRP` | +984.51 |
| `Outlet_Type` | +763.78 |
| `Outlet_Identifier_OUT019` | -459.00 |

**Tuned Random Forest:**

| Feature | Built-in importance | Permutation importance |
|---|---:|---:|
| `Item_MRP` | 0.55 | 0.71 |
| `Outlet_Type` | 0.37 | 0.49 |
| `Outlet_Establishment_Year_1985` | 0.04 | 0.01 |
| `Outlet_Identifier_OUT027` | 0.03 | 0.01 |

**Main insight:** Both models agree that the **item price (`Item_MRP`)** and the **outlet type (`Outlet_Type`)** are the two most important factors for predicting sales.

---

<a id="recommendation"></a>

## Recommendation

I recommend the **Tuned Random Forest** model:

- It has the best test performance (R² = 0.600, RMSE = 1,050.46, MAE = 730.40).
- Its train and test scores are close, so it does not overfit.

How to read the metrics:

- **R² = 0.60:** the model explains about 60% of the changes in sales.
- **RMSE = 1,050.46:** the typical prediction error is about 1,050 in sales units. RMSE is easy to interpret and it penalizes large errors more.

---
<a id="tools"></a>

## Tools

- **Language:** Python
- **Data:** pandas, NumPy
- **Visualization:** matplotlib, seaborn, missingno
- **Machine learning:** scikit-learn (Pipeline, ColumnTransformer, LinearRegression, RandomForestRegressor, GridSearchCV, permutation importance)
- **Saving the model:** joblib

---

<a id="limitations"></a>

## Limitations

- R² = 0.60 means about 40% of the changes in sales are not explained yet.
- The dataset has only 10 outlets, so `Outlet_Identifier` and `Outlet_Establishment_Year` carry the same information.

---

## Repository Files

| File | Description |
|---|---|
| `Prediction_of_Product_Sales.ipynb` | Full project: cleaning, EDA, preprocessing, modeling, insights |
| `README.md` | Project documentation |

