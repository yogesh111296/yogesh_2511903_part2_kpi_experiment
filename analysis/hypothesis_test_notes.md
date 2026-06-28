# Hypothesis Test Notes
## Part 2 — KPI Framework, Business Experiment Analysis & Decision Recommendation
**Student:** Yogesh | **Student ID:** 2511903

---

## 1. Business Context

The company launched a new onboarding and activation campaign (Treatment) against its existing experience (Control). The core business question is:

> **Does the new onboarding campaign meaningfully increase the rate at which new users convert to paid subscriptions?**

---

## 2. Primary Hypothesis — Paid Conversion Rate

### Metric Being Tested
**Paid Conversion Rate** = Users who converted to paid / Total users in group

This is the North Star metric because it directly measures whether the campaign achieves its business goal: turning free/trial users into paying customers.

### Hypotheses
| | Statement |
|---|---|
| **H0 (Null)** | Treatment conversion rate ≤ Control conversion rate |
| **H1 (Alternate)** | Treatment conversion rate > Control conversion rate |

### Test Setup
| Parameter | Value |
|-----------|-------|
| Test Type | Two-proportion Z-test (one-tailed, right tail) |
| Direction | One-tailed — testing specifically for improvement, not just difference |
| Significance Level (alpha) | 0.05 |
| Reason for one-tailed test | Business decision is directional: we only launch if Treatment is better |

### Why This Metric Was Chosen
- Conversion rate directly links to business revenue and growth
- It is the clearest signal of campaign success
- Other funnel metrics (landing page visits, trial starts) are intermediate steps; conversion is the final outcome
- It connects to the North Star: a company's long-term health depends on conversion velocity

### Test Inputs
| Input | Value |
|-------|-------|
| Control users (n1) | 693 |
| Treatment users (n2) | 715 |
| Control conversions | 22 |
| Treatment conversions | 50 |
| Control conversion rate (p1) | 3.17% |
| Treatment conversion rate (p2) | 6.99% |
| Pooled proportion | 0.05114 |
| Standard Error | 0.01176 |

### Test Calculation
```
Z = (p2 - p1) / SE
Z = (0.0699 - 0.0317) / 0.01176
Z = 0.0382 / 0.01176
Z = 3.2519

P-value (one-tailed, right tail) = 1 - Φ(3.2519) = 0.000573
Critical Z at alpha=0.05 (one-tailed) = 1.6449
```

### Decision Rule
- If Z > 1.6449 AND p-value < 0.05 → Reject H0
- If Z ≤ 1.6449 OR p-value ≥ 0.05 → Fail to reject H0

### Test Output
| Metric | Value | Threshold | Decision |
|--------|-------|-----------|----------|
| Z-statistic | 3.2519 | 1.6449 | EXCEEDS — Reject H0 |
| P-value | 0.000573 | 0.05 | BELOW — Reject H0 |
| Absolute Lift | +3.82pp | — | |
| Relative Lift | +120.3% | — | |

### Interpretation
**Reject H0.** The Treatment group shows a statistically significant improvement in paid conversion rate (3.17% → 6.99%, Z=3.25, p=0.0006). The result is significant at the 0.05 level. The campaign nearly doubles the conversion rate.

---

## 3. Secondary Hypothesis — Onboarding Completion Rate

### Hypotheses
- **H0:** Onboarding completion rate of Treatment ≤ Control
- **H1:** Onboarding completion rate of Treatment > Control

### Test Output
| Parameter | Value |
|-----------|-------|
| Control onboarding rate | 15.58% |
| Treatment onboarding rate | 21.26% |
| Z-statistic | 2.7433 |
| P-value (one-tailed) | 0.0030 |
| Decision | REJECT H0 — Significant |

**Interpretation:** The campaign also significantly improves onboarding completion (p=0.003), which is consistent with the conversion improvement. Users who complete onboarding are more likely to convert.

---

## 4. Guardrail Hypothesis — Support Ticket Rate

### Business Concern
A higher conversion rate is valuable only if it does not come at the cost of user confusion or poor experience. Support tickets are a proxy for friction and dissatisfaction.

### Hypotheses
- **H0:** Support ticket rate of Treatment ≤ Control
- **H1:** Support ticket rate of Treatment > Control (this is a risk test — we want H0 to hold)

### Test Output
| Parameter | Value |
|-----------|-------|
| Control ticket rate | 14.72% |
| Treatment ticket rate | 24.76% |
| Z-statistic | 4.7235 |
| P-value (one-tailed, testing for increase) | < 0.001 |
| Decision | SIGNIFICANT INCREASE — Guardrail violated |

**Interpretation:** Support ticket rate increased by 10 percentage points and the increase is highly statistically significant. This is a serious guardrail concern that must be addressed before full launch.

---

## 5. Overall Interpretation Logic

| Hypothesis | Result | Business Meaning |
|------------|--------|-----------------|
| Conversion rate improved (H1) | CONFIRMED (p=0.0006) | Campaign works — drives more paid users |
| Onboarding completion improved (H1) | CONFIRMED (p=0.003) | Campaign delivers better activation experience |
| Support tickets increased (guardrail) | CONFIRMED (risk, p<0.001) | Campaign creates confusion or support load |

### How results inform the decision
1. Conversion improvement is real and large (+120% relative lift)
2. However, the support ticket increase is also real and significant
3. The recommendation is a **conditional launch** — fix the support friction before full rollout
4. The Basic plan segment showed almost no lift (+0.2pp) — may need a separate test for that cohort

---

## 6. Assumptions and Limitations

1. Users were randomly assigned; no selection bias is assumed
2. Test duration and sample size are treated as sufficient (n=693/715 with 72 total converters is on the lower end for precise revenue estimates)
3. Days-to-convert metric is only populated for converters (72/1408 users), limiting its statistical power
4. Refund rate has only 3 Treatment refunds — too small for a meaningful proportions test
5. Multiple testing (3 hypotheses) increases false positive risk; Bonferroni correction would raise the bar to p<0.0167 per test — conversion result still passes, but should be noted
