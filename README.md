# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

**Student:** Yogesh | **Student ID:** 2511903
**Course:** Business Analytics Capstone | **Part:** 2 of 4

---

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign to improve user conversion. Users were split into:
- **Control group (n=693):** Existing onboarding experience
- **Treatment group (n=715):** New campaign experience

Leadership needs a data-driven recommendation: **Should the treatment be launched to all users?**

---

## Business Problem Statement

| Dimension | Detail |
|-----------|--------|
| Decision | Whether to launch the new onboarding campaign to all users |
| Who it impacts | New users entering the funnel; support team; revenue team |
| Metric to improve | Paid Conversion Rate (North Star) |
| Risks to monitor | Support ticket rate, refund rate, revenue per converted user, segment-level decline |
| Evidence required | p < 0.05 on conversion improvement; no significant guardrail deterioration |

---

## Dataset Description

- **File:** `campaign_experiment_data.xlsx` (sheet: `experiment_data`)
- **Rows:** 1,408 users
- **Columns:** 16 (user_id, signup_date, experiment_group, region, device_type, traffic_source, plan_type, visited_landing_page, started_trial, completed_onboarding, converted_to_paid, revenue_30d, support_tickets_30d, refund_requested, days_to_convert, engagement_score)

### Data Quality Checks Performed
| Check | Finding | Action |
|-------|---------|--------|
| Duplicate user_ids | 8 duplicates found | Removed; kept first occurrence |
| Missing device_type | 18 rows | Filled with 'Unknown' |
| Missing traffic_source | 24 rows | Filled with 'Unknown' |
| Missing engagement_score | 14 rows | Filled with column median |
| Missing days_to_convert | 1,336 rows | Expected (only converters have values) |
| Invalid binary values | None found | No action needed |
| Revenue outliers | Max = INR 8,610 | Retained (valid high-value conversion) |
| Group balance | 693 vs 715 | Acceptable (~49%/51% split) |

---

## North Star Metric Selected

**Paid Conversion Rate**

Paid Conversion Rate is the North Star because:
1. It directly measures whether the campaign converts users to revenue-generating subscribers
2. It is the final and most important outcome in the activation funnel
3. It is clearly attributable to campaign quality (upstream metrics like visits are also influenced by channel mix)
4. It directly drives business growth and unit economics

**Risk of blind optimization:** Optimizing only conversion rate could mask declining revenue per user, rising support costs, or refund spikes — all of which would harm long-term profitability.

---

## KPI Tree Summary

```
[NORTH STAR] Paid Conversion Rate
    |
    |-- Acquisition Funnel
    |       |-- Landing Page Visit Rate
    |       |       |-- Email CTR / Paid Search ROI
    |       |-- Trial Start Rate
    |       |       |-- Referral & Organic Growth
    |       |-- Traffic Source Mix
    |               |-- Device & Region Split
    |
    |-- Onboarding Activation
    |       |-- Onboarding Completion Rate
    |       |       |-- Tutorial Completion Rate
    |       |-- Avg Engagement Score
    |       |       |-- Feature Adoption Rate
    |       |-- Days to Convert
    |               |-- Time in App Day 1-7
    |
    |-- Revenue Quality
    |       |-- Avg Rev per Converted User
    |       |       |-- Premium vs Basic Plan Split
    |       |-- Revenue per User
    |       |       |-- Upsell & Upgrade Rate
    |       |-- Plan Type Mix
    |               |-- Free Tier Conversion Rate
    |
    |-- Guardrail Metrics [Risk]
            |-- Support Ticket Rate
            |       |-- Ticket Resolution Time
            |-- Refund Rate
            |       |-- Refunds within 7 Days
            |-- Segment-level Decline
                    |-- Mobile vs Desktop Conv Delta
```

KPI tree image: `outputs/kpi_tree.png`

---

## Experiment Analysis Approach

1. **Load and clean dataset** — remove duplicates, fill missing values
2. **Compute all 11 required metrics** for Control and Treatment
3. **Segment analysis** — break down conversion rate by region, device type, traffic source, and plan type
4. **Guardrail evaluation** — assess support ticket rate, refund rate, revenue per convert, engagement, days to convert

All analysis documented in: `analysis/experiment_analysis.xlsx`

---

## Hypothesis Test Summary

| Test | Metric | Z-stat | P-value | Decision |
|------|--------|--------|---------|----------|
| Primary | Paid Conversion Rate | 3.2519 | 0.000573 | REJECT H0 — Significant |
| Secondary | Onboarding Completion Rate | 2.7433 | 0.003041 | REJECT H0 — Significant |
| Guardrail | Support Ticket Rate | 4.7235 | < 0.001 | SIGNIFICANT INCREASE — Risk |

- Test type: Two-proportion Z-test, one-tailed (right tail)
- Significance level: alpha = 0.05
- Critical Z: 1.6449

Full notes: `analysis/hypothesis_test_notes.md`

---

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Change | Risk Level |
|-----------|---------|-----------|--------|------------|
| Support Ticket Rate | 14.7% | 24.8% | +10.1pp | HIGH |
| Avg Revenue per Converted User | INR 1,630 | INR 770 | -INR 860 | MEDIUM |
| Refund Rate | 0.00% | 0.42% | +0.42pp | LOW |
| Avg Engagement Score | 57.0 | 62.9 | +5.9 | POSITIVE |
| Avg Days to Convert | 8.9 days | 6.4 days | -2.5 days | POSITIVE |

---

## Final Recommendation

**CONDITIONAL LAUNCH**

- Launch to **Free plan and Premium plan users** immediately — strong conversion lift, acceptable risk
- **Do not launch to Basic plan users** — negligible lift (+0.2pp); needs redesign
- **Pre-launch requirement:** Investigate and fix the support ticket spike (+10pp, p<0.001)
- Monitor 90-day revenue, refund rate, and churn for converted Treatment users

Full memo: `outputs/recommendation_memo.md`

---

## Assumptions and Limitations

1. Random assignment assumed — no selection bias
2. 30-day revenue window may not capture long-term LTV
3. Days-to-convert only populated for 72 converters — limited statistical power
4. Multiple hypotheses tested — Bonferroni correction (p<0.0167) recommended for formal reporting
5. Refund rate (3 events in Treatment) too small for a proportions Z-test
6. Social traffic channel shows slight conversion decline — root cause not identified

---

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/summary_metrics.png` | Control vs Treatment across all key metrics (4 panels) |
| `screenshots/hypothesis_test_output.png` | Z-distribution chart + full test results table |
| `screenshots/kpi_tree_preview.png` | KPI tree visual |

---

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx    <- 5 sheets: Data Prep, Summary, Hypothesis, Segments, Guardrails
│   └── hypothesis_test_notes.md   <- Full hypothesis documentation
├── outputs/
│   ├── kpi_tree.png               <- KPI tree visualization
│   ├── experiment_summary.xlsx    <- 6 sheets: Summary + 4 segments + guardrails
│   └── recommendation_memo.md     <- Full business recommendation
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```
