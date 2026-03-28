# Dataset Documentation

## UCI Bank Marketing Dataset

### Source
- **Original paper:** S. Moro, P. Cortez and P. Rita. *A Data-Driven Approach to Predict the Success of Bank Telemarketing.* Decision Support Systems, Elsevier, 62:22-31, June 2014.
- **UCI Repository:** https://archive.ics.uci.edu/ml/datasets/Bank+Marketing
- **Kaggle:** https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset
- **File used:** `bank-additional-full.csv` (full dataset, semicolon-separated)

### Size
- **Rows:** 41,188
- **Columns:** 21 (20 features + 1 target)
- **Missing values:** None (unknowns encoded as "unknown" string)

### Feature Descriptions

#### Client attributes
| Feature | Type | Description |
|---|---|---|
| age | integer | Customer age |
| job | categorical | Type of job (12 categories) |
| marital | categorical | Marital status (married, divorced, single) |
| education | categorical | Education level (8 categories) |
| default | categorical | Has credit in default? |
| housing | categorical | Has housing loan? |
| loan | categorical | Has personal loan? |

#### Campaign attributes
| Feature | Type | Description |
|---|---|---|
| contact | categorical | Contact communication type (cellular, telephone) |
| month | categorical | Last contact month of year |
| day_of_week | categorical | Last contact day of week |
| duration | integer | Last contact duration in seconds (**excluded — data leakage**) |
| campaign | integer | Number of contacts during this campaign |
| pdays | integer | Days since last contact from previous campaign (999 = not contacted) |
| previous | integer | Number of contacts before this campaign |
| poutcome | categorical | Outcome of previous marketing campaign |

#### Economic indicators (social context)
| Feature | Type | Description |
|---|---|---|
| emp.var.rate | float | Employment variation rate (quarterly) |
| cons.price.idx | float | Consumer price index (monthly) |
| cons.conf.idx | float | Consumer confidence index (monthly) |
| euribor3m | float | Euribor 3-month rate (daily) |
| nr.employed | float | Number of employees (quarterly) |

#### Target
| Feature | Values | Description |
|---|---|---|
| y | yes / no | Has the client subscribed to a term deposit? |

### Preprocessing Applied

1. **Dropped `duration`** — data leakage (only known after the call ends, cannot be used pre-call)
2. **Replaced "unknown" with mode** — for all categorical columns with unknowns
3. **One-hot encoded** all categorical features with `drop_first=True`
4. **Scaled numeric features** using `StandardScaler`
5. **Stratified train/test split** — 80% train (32,950) / 20% test (8,238)

### Class Imbalance
- **No (did not subscribe):** 36,548 (88.7%)
- **Yes (subscribed):** 4,640 (11.3%)

Due to severe class imbalance, models were evaluated on **ROC-AUC, Precision, and Recall** — not accuracy. Class weights were balanced in Logistic Regression and Random Forest; `scale_pos_weight=8` was set in XGBoost.

### Unknown Values (before imputation)
| Column | Unknowns | % |
|---|---|---|
| default | 8,597 | 20.9% |
| education | 1,731 | 4.2% |
| housing | 990 | 2.4% |
| loan | 990 | 2.4% |
| job | 330 | 0.8% |
| marital | 80 | 0.2% |
