# Customer Segmentation Analysis
### Using K-Means Clustering on Retail Customer Data

## Overview

This project segments retail customers into distinct behavioural groups using **unsupervised machine learning (K-Means Clustering)**. By analysing demographics, spending behaviour, and purchase patterns, we identify **actionable customer personas** to guide targeted marketing and retention strategies.

---

## Dataset

The dataset contains **1,000 customer records** with the following features:

| Feature | Description |
|---|---|
| `age` | Customer age |
| `gender` | Male / Female / Other |
| `income` | Annual income (₹) |
| `spending_score` | Store-assigned score (1–100) |
| `membership_years` | Years as a member |
| `purchase_frequency` | Number of purchases per year |
| `preferred_category` | Top shopping category |
| `last_purchase_amount` | Most recent purchase value (₹) |

---

## Workflow

1. Data Loading & Exploration
2. Exploratory Data Analysis (EDA)
3. Feature Engineering & Preprocessing
4. Optimal Cluster Selection (Elbow + Silhouette)
5. K-Means Clustering (k = 4)
6. Cluster Visualisation (PCA)
7. Customer Persona Profiling
8. Business Insights & Recommendations

---

## Feature Engineering

Four new features were derived to improve clustering quality:

| Feature | Formula |
|---|---|
| `income_per_age` | `income / age` |
| `spend_to_income_ratio` | `spending_score / (income / 1000)` |
| `avg_purchase_per_visit` | `last_purchase_amount / purchase_frequency` |
| `loyalty_score` | `membership_years × purchase_frequency` |

---

## Customer Personas

| Persona | Description |
|---|---|
| **High Spenders** | High spending score; premium buyers with large purchase values |
|  **Frequent Buyers** | Visit most often; high purchase frequency throughout the year |
|  **Loyal Members** | Long-standing customers with strong retention and membership history |
|  **Low Income** | Price-sensitive segment; lower income but active in budget categories |

---

## Marketing Recommendations

**High Spenders** — VIP membership tiers, early access to launches, premium upsell campaigns.

**Frequent Buyers** — Flash sales, loyalty punch-cards, bundle offers, price-drop notifications.

**Loyal Members** — Re-engagement emails, subscription boxes, annual loyalty bonuses, express delivery perks.

**Low Income** — Welcome discounts, EMI / BNPL options, referral rewards, best-value product collections.

---

## Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Visualisation |
| `scikit-learn` | K-Means, PCA, Silhouette Score, StandardScaler |

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/your-username/customer-segmentation.git
cd customer-segmentation

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter xlrd

# 3. Launch the notebook
jupyter notebook customer_segmentation.ipynb
```

---

## Output

The notebook exports `customer_segments.csv` with the original data enriched with:
- `Cluster` — numeric cluster ID (0–3)
- `Persona` — human-readable segment label
- `est_annual_revenue` — estimated yearly spend per customer
