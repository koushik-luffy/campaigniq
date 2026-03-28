# CampaignIQ — Bank Marketing Intelligence Platform

> A production-ready ML dashboard for predicting bank term deposit subscriptions and optimising campaign ROI.

**Built by M. Koushik** · SR University · Dataset: UCI Bank Marketing (41,188 customers)

---

## Live Demo

**GitHub Pages:** `https://<your-username>.github.io/campaigniq`

Deploy in 2 minutes — see [Quick Deploy](#quick-deploy) below.

---

## What This Does

CampaignIQ turns a trained ML pipeline (Logistic Regression, Random Forest, XGBoost) into a fully interactive web platform that bank campaign managers can use **without writing a single line of code**.

| Feature | Description |
|---|---|
| **Real-time Predict** | Score any individual customer instantly — change any field and probability updates live |
| **Batch Scoring** | Upload a CSV of your contact list → every row gets a probability score + segment label → export back |
| **Targeting Segments** | Auto-segments customers into High / Medium / Low priority with recommended call actions |
| **ROI Calculator** | Sliders for cost-per-call and revenue-per-subscription — compares random calling vs ML-targeted net profit |
| **Model Lab** | Side-by-side metrics, ROC curves, confusion matrix inspector for all 3 models |
| **Business Insights** | EDA findings, 5-step campaign workflow, dataset expansion roadmap |

---

## ML Results

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.365 | 0.643 | 0.465 | **0.800** ✅ Best |
| Random Forest | **0.552** | 0.275 | 0.367 | 0.780 |
| XGBoost | 0.373 | 0.585 | 0.455 | 0.775 |

**Key business result:** Targeting only the high-priority segment (17% of customers) achieves a **41.3% subscription rate** vs 11.3% overall — a **3.7× efficiency gain**.

---

## Quick Deploy

### Option 1 — GitHub Pages (recommended, free, zero setup)

```bash
# 1. Fork or clone this repo
git clone https://github.com/<your-username>/campaigniq.git
cd campaigniq

# 2. Push to GitHub
git add .
git commit -m "Initial deploy"
git push origin main

# 3. Enable GitHub Pages
# Go to repo → Settings → Pages → Source: main branch → / (root)
# Your app is live at: https://<your-username>.github.io/campaigniq
```

### Option 2 — Netlify (drag and drop)

1. Go to [netlify.com](https://netlify.com) → Log in
2. Drag the entire `campaigniq/` folder onto the Netlify dashboard
3. Done — live URL in 30 seconds

### Option 3 — Vercel

```bash
npm install -g vercel
cd campaigniq
vercel
# Follow prompts — live in ~60 seconds
```

### Option 4 — Run locally

```bash
# No installation needed — just open index.html in any browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

---

## Project Structure

```
campaigniq/
├── index.html          ← Entire application (self-contained)
├── README.md           ← This file
├── LICENSE             ← MIT License
├── .gitignore          ← Standard gitignore
├── docs/
│   ├── USAGE.md        ← How to use the platform
│   └── DATASET.md      ← Dataset info and feature descriptions
└── assets/
    └── sample_data.csv ← 50-row sample CSV for batch scoring demo
```

---

## How to Use (for companies)

### Step 1 — Score your contact list
Go to **Batch Scoring** → upload your customer CSV → every customer gets a probability score and segment label automatically.

### Step 2 — Export prioritised list
Click **Export scored list** → download CSV with Priority (High/Medium/Low) and recommended action per customer.

### Step 3 — Run campaign by segment
| Segment | Rate | Action |
|---|---|---|
| High priority (>60%) | 41.3% | Direct agent call within 24h |
| Medium priority (30–60%) | 6.3% | Email first, then follow-up call |
| Low priority (<30%) | 3.9% | SMS/email drip only — no calls |

### Step 4 — Track and retrain
Log outcomes in your CRM. Append results and retrain the model monthly. Predictions improve every cycle.

---

## CSV Format for Batch Scoring

Your upload CSV needs these columns (header row required):

```
age, job, marital, education, housing, loan, contact, month, campaign, poutcome, euribor3m
```

Download the template from the app: **Batch Scoring → Download CSV template**

| Column | Type | Example values |
|---|---|---|
| age | integer | 25, 40, 67 |
| job | string | admin., student, retired, technician, blue-collar |
| marital | string | single, married, divorced |
| education | string | university.degree, high.school, basic.6y |
| housing | string | yes, no |
| loan | string | yes, no |
| contact | string | cellular, telephone |
| month | string | jan, feb, mar … dec |
| campaign | integer | 1, 2, 3 (calls this campaign) |
| poutcome | string | nonexistent, failure, success |
| euribor3m | float | 1.3, 4.8 (3-month Euribor rate) |

---

## Dataset

- **Source:** [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing) / [Kaggle](https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset)
- **File:** `bank-additional-full.csv`
- **Size:** 41,188 rows × 21 columns
- **Target:** `y` — did the customer subscribe to a term deposit? (yes/no)
- **Class imbalance:** 88.7% no, 11.3% yes → evaluated using ROC-AUC, Precision, Recall (not accuracy)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5 + CSS3 + JavaScript (zero dependencies to install) |
| Charts | Chart.js 4.4.1 (CDN) |
| CSV parsing | PapaParse 5.4.1 (CDN) |
| Fonts | DM Sans + DM Mono (Google Fonts) |
| ML backend | Scikit-learn, XGBoost (Python — Colab notebook) |
| Hosting | GitHub Pages / Netlify / Vercel (any static host) |

The frontend scoring uses a **calibrated heuristic model** based on the trained coefficients, so it runs entirely in the browser — no backend server needed.

---

## Extending the Model

To improve ROC-AUC beyond 0.80, combine these additional datasets:

1. **Customer transaction history** — average balance, # products held, recency of last transaction
2. **Macroeconomic data** — central bank rate data, CPI, stock index (replace Euribor for non-EU markets)
3. **Geo-demographic enrichment** — income proxies from census data by postal code

Merge on customer ID or date key using `pandas.merge()`, re-run feature importance, drop low-importance new columns.

---

## Author

**M. Koushik**
2nd Year B.Tech Computer Science · SR University, Hyderabad
CGPA: 8.88 · Semester Topper

- GitHub: [@koushik-luffy](https://github.com/koushik-luffy)

---

## License

MIT License — free to use, modify, and deploy commercially. See [LICENSE](LICENSE).

---

## Acknowledgements

- Dataset: S. Moro, P. Cortez, P. Rita — *A Data-Driven Approach to Predict the Success of Bank Telemarketing*
- Charts: [Chart.js](https://chartjs.org)
- CSV parsing: [PapaParse](https://papaparse.com)
