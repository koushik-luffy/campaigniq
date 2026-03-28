# CampaignIQ — Usage Guide

## For Campaign Managers (No Code Required)

### Scoring your contact list

1. Open the app at your deployment URL
2. Click **Batch Scoring** in the left sidebar
3. Prepare your CSV with the required columns (see below)
4. Drag and drop the CSV onto the upload zone — or click to browse
5. Every customer is scored automatically in seconds
6. Click **Export scored list** to download the prioritised CSV
7. Import the exported CSV into your CRM or call centre dialler

### Required CSV columns

| Column | What it means |
|---|---|
| `age` | Customer age in years |
| `job` | Occupation (admin., student, retired, technician, etc.) |
| `marital` | Marital status (single, married, divorced) |
| `education` | Highest qualification |
| `housing` | Has housing loan? (yes/no) |
| `loan` | Has personal loan? (yes/no) |
| `contact` | Contact type (cellular, telephone) |
| `month` | Month of last contact (jan–dec) |
| `campaign` | Number of contacts in this campaign |
| `poutcome` | Outcome of previous campaign (nonexistent, failure, success) |
| `euribor3m` | 3-month Euribor rate at time of contact |

### Reading the output

The exported file adds three columns to your original data:
- `Probability` — estimated subscription probability (e.g. 43%)
- `Segment` — High / Medium / Low
- `Action` — recommended next step per customer

### Segment actions

| Segment | Probability | Subscription rate | Recommended action |
|---|---|---|---|
| **High** | > 60% | 41.3% | Direct call by best agents within 24h |
| **Medium** | 30–60% | 6.3% | Send email, then call if no response in 3 days |
| **Low** | < 30% | 3.9% | SMS/email drip only — do not assign agents |

---

## For Data Scientists

### How the scoring works

The frontend uses a calibrated heuristic model derived from the trained coefficients:

- **Base rate** — set from job-type subscription rates observed in the training data
- **Campaign timing adjustment** — month-specific coefficient (September, October, March, December score higher)
- **Previous outcome boost** — `success` adds the largest positive weight; `failure` applies a small penalty
- **Contact method** — cellular adds a positive weight vs telephone
- **Economic environment** — low Euribor (< 2%) adds a positive adjustment
- **Call count penalty** — more than 5 calls in the current campaign applies a diminishing-returns penalty

This is **not** the actual trained sklearn/XGBoost model — it is a JavaScript approximation that runs in-browser without a server. For production accuracy, replace the `scoreRow()` function with a call to your deployed model API.

### Deploying the actual trained model

To use the real scikit-learn model instead of the heuristic:

1. Export the trained model:
```python
import joblib
joblib.dump(best_model, 'model.pkl')
joblib.dump(scaler, 'scaler.pkl')
```

2. Create a simple Flask/FastAPI endpoint:
```python
from flask import Flask, request, jsonify
import joblib, numpy as np

app = Flask(__name__)
model = joblib.load('model.pkl')
scaler = joblib.load('scaler.pkl')

@app.route('/predict', methods=['POST'])
def predict():
    data = request.json  # list of feature dicts
    X = preprocess(data)  # your preprocessing function
    X_scaled = scaler.transform(X)
    proba = model.predict_proba(X_scaled)[:, 1]
    return jsonify({'probabilities': proba.tolist()})
```

3. In `index.html`, replace the `scoreRow()` function with a `fetch()` call to your API.

4. Deploy the API on Render, Railway, or AWS Lambda (free tiers available).

### Retraining

```python
# After each campaign cycle, append new results
new_data = pd.read_csv('new_campaign_results.csv')
df_combined = pd.concat([df_original, new_data], ignore_index=True)

# Re-run Phase 4 → Phase 5 from the Colab notebook
# Re-export the model
joblib.dump(retrained_model, 'model_v2.pkl')
```

Retrain monthly. As your dataset grows, the model learns your specific customer base rather than the generic UCI patterns.

---

## Frequently Asked Questions

**Q: Can I use this without the UCI dataset?**
A: Yes. Replace the sample data with your own customer records. The batch scoring will work with any CSV that has the required columns.

**Q: The probability seems off for a specific customer. Why?**
A: The in-browser model is a heuristic approximation. For full accuracy, deploy the actual trained sklearn model as an API (see above).

**Q: How many customers can I batch-score at once?**
A: The browser handles up to ~10,000 rows comfortably. For larger lists, run the Python notebook directly and import results.

**Q: Can I change the segment thresholds (30% / 60%)?**
A: Yes. In `index.html`, search for `_prob>=60` and `_prob>=30` and adjust to your preference.

**Q: Is customer data sent anywhere?**
A: No. All processing happens in your browser. No data leaves your machine. This is a fully client-side application.
