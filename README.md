# Part 2 – KPI Experiment Analysis

## Business Problem

A subscription-based product conducted an A/B experiment to compare the existing onboarding experience (Control) with a new onboarding and activation campaign (Treatment). The objective was to determine whether the new experience significantly improves business performance while monitoring important guardrail metrics.

---

## Dataset Description

The dataset contains user-level experiment data including:

- Control and Treatment groups
- Landing page visits
- Trial starts
- Onboarding completion
- Paid conversions
- Revenue within 30 days
- Support tickets
- Refund requests
- Engagement score
- Days to convert

---

## Files Included

### analysis/

- experiment_analysis.xlsx

Contains:
- KPI Analysis
- Hypothesis Test
- Guardrail Analysis
- Business Context

---

### data/

- campaign_experiment_data.xlsx

Original experiment dataset.

---

### outputs/

- business_recommendation.md

Contains the final recommendation based on the experiment.

---

### screenshots/

Contains screenshots of:

- Business Context
- KPI Tree
- KPI Analysis
- Hypothesis Test
- Guardrail Analysis

---

## KPI Summary

| KPI | Control | Treatment |
|------|---------|-----------|
| Landing Page Visit Rate | 63.64% | 72.59% |
| Trial Start Rate | 25.11% | 29.09% |
| Onboarding Completion Rate | 15.58% | 21.26% |
| Paid Conversion Rate | 3.17% | 6.99% |
| Average Revenue | 51.75 | 53.88 |
| Refund Rate | 0.00% | 0.42% |
| Support Ticket Average | 0.22 | 0.37 |
| Engagement Score | 57.03 | 62.93 |
| Average Days to Convert | 8.86 | 6.40 |

---

## Hypothesis Test

- Test Used: Chi-Square Test of Independence
- Test Statistic: 10.5747
- p-value: 0.0011
- Significance Level: 0.05

Decision:

Reject the Null Hypothesis.

The Treatment group significantly improved Paid Conversion Rate.

---

## Business Recommendation

Launch the Treatment experience.

Continue monitoring:

- Refund Rate
- Support Ticket Average

to ensure improved conversion does not reduce customer satisfaction.

---

## Repository Structure

```
analysis/
data/
outputs/
screenshots/
README.md
```