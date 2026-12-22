# Zippto Night Owl: Product Analytics & Unit Economics

## Project Overview

Zippto, a 10-minute grocery delivery platform, launched midnight-to-4 AM delivery across four cities. To evaluate the impact of this initiative, a randomised experiment offered free delivery to half of the assigned users while the remaining users formed the control group.

This project investigates whether late-night delivery creates sustainable business value through customer engagement, repeat purchases and incremental revenue, or whether its operating costs outweigh the benefits.

## Business Objectives

- Evaluate the demand and profitability of night-time grocery delivery.
- Compare night and daytime order performance.
- Measure the impact of free delivery on customer behaviour.
- Identify city-level and hourly contribution margin patterns.
- Provide data-backed recommendations for business expansion.

## Key Business Questions

The analysis addresses 12 business questions covering:

1. Data cleaning and delivered order volume.
2. Net GMV by city.
3. Night order share.
4. Average order value.
5. On-time delivery performance.
6. Contribution margin per order.
7. City-level night profitability.
8. Night customer repeat rate.
9. Refund rates.
10. Duplicate order detection.
11. UTC and IST timestamp identification.
12. Free-delivery experiment performance.

## Technology Stack

| Tool | Application |
|---|---|
| Python | Data cleaning and statistical analysis |
| Pandas & NumPy | Data manipulation |
| SQL | Business analysis and KPI calculations |
| SciPy & Statsmodels | Statistical testing |
| Power BI | Interactive business dashboard |
| Git & GitHub | Version control and project documentation |

## Analytical Approach

1. **Data Quality:** Identify and resolve duplicate records, inconsistent city names, mixed timestamp formats, test orders and refund records.
2. **Exploratory Analysis:** Examine order trends, customer behaviour, city performance and hourly demand.
3. **Unit Economics:** Calculate net revenue and contribution margin after discounts, rider costs, packaging and night store expenses.
4. **Experiment Analysis:** Compare free-delivery and control groups using statistical significance, confidence intervals and weekly trends.
5. **Dashboard Development:** Build an interactive dashboard with city, hour band, week and experiment-group filters.
6. **Business Recommendations:** Translate analytical findings into actionable recommendations for management.

## Repository Structure

```text
zippto-night-owl-analysis/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── sql/
├── dashboard/
├── reports/
├── documentation/
├── README.md
├── requirements.txt
└── .gitignore
```

## Deliverables

- Reproducible Python data-cleaning and analysis notebooks.
- SQL queries answering all 12 business questions.
- Experiment analysis and unit economics evaluation.
- Interactive Power BI dashboard.
- Final analytical report and one-page CFO decision memo.

## Project Status

Work in progress.

Final findings, dashboard and business recommendations will be added after completing the analysis and validation.
