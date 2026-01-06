# customer-churn-segmentation-dashboard
End-to-end churn analytics: cohorts, retention curves, and segmentation using SQL, Python, and Power BI

## Overview
End-to-end churn analytics solution that identifies at-risk customers and visualizes retention by cohort and segment.

## Tech Stack
- SQL
- Python (Pandas)
- Power BI, DAX

## Data & Model
- Subscription data (start/end dates, plan)
- Usage events
- Payments
- Support tickets

## Key Logic
- Defined churn event and active/inactive rules.
- Built monthly cohorts by signup date.
- Computed retention percentages over time.
- Segmented customers by usage, tenure, plan, and support history.

## Dashboard Views
- Overall churn % and trends
- Cohort retention matrix
- Segment-level churn (e.g., by plan, region)
- LTV/CAC and payback logic

## Impact
- Clear visibility into when and why customers churn.
- Identified high-risk cohorts (e.g., low early usage).
- Enabled marketing and CX teams to run targeted retention campaigns.

## Notes
This repo focuses on logic and documentation. Sample/obfuscated data and example SQL scripts can be added later.
