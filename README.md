# ZIPTTO NIGHT OWL
### Business Performance, Experiment Analysis & Night Operations

An end-to-end business analytics project evaluating the performance, operational efficiency, and financial sustainability of Zippto's Night Owl delivery programme.

---

## 1. Project Overview

Zippto introduced its Night Owl service to serve customers ordering between midnight and 4:00 AM across four cities.

The programme generated additional orders, but an increase in demand does not necessarily translate into profitability.

This project evaluates three important questions:

- Is the Night Owl programme financially sustainable after accounting for store operating costs?
- How does night-time performance compare with daytime operations?
- Does offering free delivery improve customer behaviour while maintaining contribution?

The analysis combines data preparation, business performance analysis, an experiment evaluation, and an interactive Power BI dashboard to support business decisions.

## 2. Business Objectives

The primary objectives were to:

1. Evaluate Night Owl demand and customer behaviour.
2. Compare daytime and nighttime operational performance.
3. Assess contribution before and after fixed store costs.
4. Compare performance across the four operating cities.
5. Measure the impact of free delivery using the experiment data.
6. Recommend actions to improve the programme's financial performance.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data preparation and analysis |
| Pandas & NumPy | Data cleaning and calculations |
| Jupyter Notebook | Exploratory and business analysis |
| Power BI | Interactive dashboards |
| DAX | KPI calculations and measures |
| Git & GitHub | Version control and project documentation |

## 4. Data Preparation

The raw order dataset contained 340,249 records.

Key preparation steps included:

- Removed 3,702 duplicate order records.
- Standardised inconsistent city names into four canonical cities.
- Converted legacy POS timestamps from UTC to IST.
- Removed 900 test orders.
- Linked refund records to their original orders.
- Prepared a delivered-orders dataset for the main business analysis.

**Final delivered dataset: 316,981 records.**

The prepared dataset was checked for duplicate order IDs and missing critical city, timestamp, and net GMV values.

## 5. Analysis Methodology

### Night vs Day Performance

For this analysis:

- **Night:** 12:00 AM to 3:59 AM IST.
- **Day:** All other hours.
- **Post-launch period:** September 28 to November 22, 2026.

The comparison covered:

- Order volume and order share
- Average Order Value (AOV)
- On-time delivery
- Contribution per order
- Refund rate
- Repeat customer behaviour

### Contribution Analysis

Contribution before fixed store costs was evaluated using the order-level financial components.

The Night Owl programme also included a fixed operating cost of ₹2,300 per enabled store per night, including nights with zero orders.

This distinction was important because positive contribution before fixed costs does not automatically mean the programme is profitable.

### Free Delivery Experiment

The experiment included 42,000 assigned customers divided into:

- Control group
- Free delivery group

The groups were evaluated using:

- Night orders per assigned user
- Customer conversion
- Contribution per assigned user
- Contribution per order
- Weekly changes in treatment lift

The analysis considered both customer response and financial impact.

## 6. Key Findings

### Night Owl Business Performance

| Metric | Result |
|---|---:|
| Post-launch orders | 173,726 |
| Night orders | 29,343 |
| Night order share | 16.89% |
| Day AOV | ₹575.30 |
| Night AOV | ₹475.08 |
| Night on-time delivery | 80.31% |
| Day on-time delivery | 66.58% |
| Night repeat customer rate | 85.72% |

### Night Owl Financial Performance

| Metric | Result |
|---|---:|
| Night contribution per order before fixed costs | ₹48.71 |
| Night fixed store costs | ₹20.61 lakh |
| Night final contribution after fixed costs | -₹6.32 lakh |
| Night final contribution per order | -₹21.52 |

Despite generating demand and achieving better on-time delivery than daytime operations, Night Owl remained financially negative after allocated fixed store costs.

### City-Level Performance

Night contribution per order after allocated fixed store costs:

| City | Contribution per order |
|---|---:|
| Bengaluru | -₹1.77 |
| Mumbai | -₹9.41 |
| Gurugram | -₹50.65 |
| Hyderabad | -₹52.14 |

The results highlight substantial differences in city-level economics and the need for targeted operational improvements.

### Free Delivery Experiment

| Metric | Control | Free Delivery |
|---|---:|---:|
| Night orders per assigned user | 0.6501 | 0.7467 |
| Conversion | 21.18% | 21.53% |
| Contribution per assigned user | ₹40.30 | ₹27.82 |
| Contribution per order | ₹61.99 | ₹37.26 |

**Key observations:**

- Night orders per assigned user increased by 14.85%.
- Conversion increased by 0.35 percentage points, but the difference was not statistically significant.
- Contribution per assigned user decreased by approximately 30.97%.
- The weekly order lift weakened over the experiment period and approached zero by Week 8.

The experiment indicates that higher order frequency did not translate into better contribution.

## 7. Power BI Dashboard

The interactive dashboard is organised into three pages.

**Page 1 — Executive Overview**

Provides a high-level view of post-launch performance, customer demand, order economics, and city comparisons.

**Page 2 — Free Delivery Experiment**

Examines differences between the control and free delivery groups, including order lift, conversion, contribution, and weekly trends.

**Page 3 — Night Operations**

Focuses on hourly demand, city-level performance, operational metrics, and store contribution.

### Dashboard Screenshots

![Executive Overview](assets/executive_overview.png)

![Free Delivery Experiment](assets/free_delivery_experiment.png)

![Night Operations](assets/night_operations.png)

## 8. Project Reports

- [CFO Recommendation Memo](reports/CFO_Recommendation_Memo.pdf)
- [AI Judgment Report](reports/AI_Judgment_Report.pdf)

## 9. Business Recommendations

Based on the analysis, the recommended approach is to optimise the existing Night Owl programme rather than expand it in its current form.

Key recommendations:

1. Review city-level operating costs and performance, prioritising locations with the largest losses.
2. Avoid blanket free delivery incentives because the experiment showed lower contribution per assigned customer.
3. Evaluate store-level demand and contribution before deciding which locations should continue operating overnight.
4. Monitor contribution after fixed costs alongside order volume and service performance.
5. Run further controlled experiments before scaling promotional incentives.

## 10. Project Structure

```text
zippto-night-owl-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│       └── delivered_clean.csv
│
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   └── 02_business_analysis.ipynb
│
├── reports/
│   ├── CFO_Recommendation_Memo.pdf
│   └── AI_Judgment_Report.pdf
│
├── assets/
│   ├── executive_overview.png
│   ├── free_delivery_experiment.png
│   └── night_operations.png
│
├── powerbi/
│   └── Zippto_Night_Owl_Dashboard.pbix
│
└── README.md
```


## 11. Conclusion

The Zippto Night Owl analysis demonstrates why evaluating a business initiative requires looking beyond order growth.

Although the programme generated night-time demand and showed strong repeat customer behaviour, its financial performance remained negative after fixed store costs.

The free delivery experiment also highlighted a trade-off between increasing order frequency and maintaining contribution.

The findings support a more targeted approach focused on city-level economics, operational efficiency, and financially sustainable customer incentives.

---

**Project Focus:** Business Analytics | Experiment Analysis | Financial Performance | Power BI Dashboard

**Tools:** Python | Pandas | NumPy | Jupyter Notebook | Power BI | DAX
