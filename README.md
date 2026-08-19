# Customer Segmentation Analysis (RFM) — Superstore Analysis

Data analytics project segmenting customers using RFM (Recency, Frequency, Monetary) analysis on the Sample Superstore dataset (Kaggle).

**Author:** Spoorthi Y Shetty
**Domain:** Data Analytics
**Tools Used:** Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## About the Project

Segmented customers by purchasing behavior — how recently, how often, and how much they spend — to identify high-value customer groups and targeting opportunities for marketing.

## Project Structure

```
├── Customer_Segmentation_RFM.ipynb
├── Business_Insights_Report.pdf
├── Superstore.csv
├── images/
├── requirements.txt
└── README.md
```

## Method

Each customer is scored 1–5 on:
- **Recency** — days since their last order (lower is better)
- **Frequency** — number of orders placed
- **Monetary** — total amount spent

Scores are combined into named segments: Champions, Loyal Customers, Potential Loyalists, New Customers, Needs Attention, At Risk, Hibernating, and Lost.

![RFM Segments](images/chart_rfm_segments.png)

## Key Insights

- **Champions and Loyal Customers** are a minority of the customer base but generate a disproportionate share of revenue ($560K and $510K respectively) — the classic 80/20 pattern.
- **At Risk / Hibernating customers** were once active high-value buyers who haven't purchased recently — high-ROI targets for re-engagement since they've already proven willingness to spend.

![RFM Landscape](images/chart_rfm_scatter.png)

## Segment Recommendations

| Segment | Action |
|---|---|
| Champions | Reward with early access & loyalty perks |
| Loyal Customers | Upsell/cross-sell; nurture toward Champion status |
| Potential Loyalists | Membership/subscription offers |
| New Customers | Onboarding campaigns, second-purchase incentives |
| Needs Attention | Personalized offers before they drift to At Risk |
| At Risk | Win-back campaigns, personalized outreach |
| Hibernating / Lost | Low-cost reactivation email only |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Customer_Segmentation_RFM.ipynb
```

## Dataset

Sample Superstore Dataset (Kaggle) — 9,994 retail transactions (2014–2017).
