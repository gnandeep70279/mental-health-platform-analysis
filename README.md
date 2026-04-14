# Mental Health Platform Analysis — Amaha

> **DA Intern Task** | End-to-end data analysis on a mental health therapy platform using Python, SQL, and Looker Studio.

📊 [View Interactive Looker Studio Dashboard](https://lookerstudio.google.com/reporting/d7b8dd52-f736-4637-b50b-e6093fdce063)

---

## 📌 Project Overview

Performed a comprehensive analysis of a mental health platform's user, session, and feedback data to uncover retention patterns, therapist performance, revenue trends, and user acquisition insights.

---

## 📂 Dataset Overview

| Table | Records | Description |
|---|---|---|
| Users | 500 | User ID, signup date, acquisition source |
| Sessions | 1,095 | Session ID, user ID, date, therapist ID, fee |
| Feedback | 898 | Session ID, rating (1–5), review text |

**Date Range:** January 2025 – August 2025

> ⚠️ Dataset not included due to confidentiality. Structure described above for reproducibility.

---

## 🔍 Key Analysis Sections

### 1. Data Cleaning & Validation
- Handled missing values in feedback review text
- Removed duplicates across all three tables
- Validated session number sequences per user

### 2. Python Analysis
- **Therapist Ratings** — Average rating and session count per therapist
- **Retention vs Rating Correlation** — Pearson correlation between rating and user retention
- **Feature Engineering** — Derived features for cohort and funnel analysis

### 3. SQL Analysis (SQLite)
- **Cohort Retention** — Sessions 2, 3, 4 retention % by signup cohort
- **Conversion Funnel** — Session 1 → Session 4 drop-off at each stage
- **Revenue Analysis** — Total revenue, avg fee per therapist, monthly trends
- **Drop-off Distribution** — Where users stop engaging

### 4. Key Insights
- **43.8%** of users attend only 1 session — largest drop-off point
- Session 1 → Session 2 conversion rate: **56.2%**
- Rating vs retention correlation: **r = 0.009** (near zero — satisfaction alone doesn't drive retention)
- Revenue and acquisition source breakdowns inform targeted retention strategies

---

## 📊 Looker Studio Dashboard
Built an interactive dashboard covering:
- KPI cards: Total users, sessions, avg rating, total revenue
- Therapist performance table
- Monthly session & revenue trends
- User acquisition source breakdown
- Cohort retention heatmap

---

## 🛠️ Tools & Libraries

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data Analysis | Pandas, NumPy |
| SQL | SQLite3 |
| Visualization | Matplotlib, Seaborn, Looker Studio |
| Environment | Jupyter Notebook / Google Colab |

---

## 🚀 How to Run

1. Clone the repo:
```bash
git clone https://github.com/gnandeep70279/mental-health-platform-analysis.git
```
2. Open the notebook:
```bash
jupyter notebook Mental_Health_Platform_Analysis.ipynb
```
3. Upload your dataset (`DA_Intern_Task.xlsx`) when prompted in Google Colab, or place it in the same directory locally.

---

## 👤 Author
**Madasu Venkata Gnandeep**  
[LinkedIn](https://www.linkedin.com/in/venkata-gnandeep-madasu-45002935b/) | [GitHub](https://github.com/gnandeep70279)
