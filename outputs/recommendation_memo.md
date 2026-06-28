# Recommendation Memo
## KPI Framework & Experiment Analysis — Part 2
**To:** Leadership / Product & Growth Team
**From:** Yogesh (Student ID: 2511903)
**Date:** June 2026
**Subject:** Launch Decision — New Onboarding & Activation Campaign

---

## Executive Summary

The new onboarding and activation campaign (Treatment) was tested against the existing experience (Control) across 1,408 users. The campaign produced a **statistically significant 120% improvement in paid conversion rate** (3.17% → 6.99%, Z=3.25, p=0.0006). However, a serious guardrail concern was identified: **support ticket rates increased by 10 percentage points** (14.7% → 24.8%), which is also statistically significant (p<0.001).

**Recommendation: Conditional Launch — Fix support friction first, then launch to Free and Premium segments. Redesign for Basic plan separately.**

---

## 1. Business Problem Statement

**Decision to be made:** Whether to roll out the new onboarding campaign to all new users.

**Who it impacts:** All new users entering the activation funnel; customer support team (ticket volume); revenue and finance team (conversion and revenue quality).

**Metric that must improve:** Paid Conversion Rate (North Star Metric)

**Risks that must be monitored:**
- Support ticket rate (user experience)
- Refund rate (revenue quality)
- Revenue per converted user (monetization depth)
- Segment-level conversion decline (particularly Basic plan users)

**Evidence required before recommendation:**
- Statistically significant improvement in paid conversion rate (p < 0.05)
- No statistically significant deterioration in guardrail metrics (support tickets, refund rate)
- Positive or neutral trend in revenue per user

---

## 2. North Star Metric

**Selected North Star: Paid Conversion Rate**

The Paid Conversion Rate is the most direct measure of campaign success because:
- It confirms that new users are not just engaging but committing financially
- It links directly to business revenue and subscriber growth
- It is the final outcome of the entire activation funnel (visit → trial → onboard → convert)

**Why other metrics are supporting metrics:**
- Landing page visit rate and trial start rate are upstream; a user can visit without converting
- Engagement score is a health indicator, not a revenue signal
- Revenue per user is an important complement but is not statistically significant in this test

**Risk of optimizing conversion blindly:**
- The campaign could drive low-quality conversions that refund quickly
- Support load could become unsustainable, increasing operating costs
- Conversion rate could improve for some segments (Free) while declining in others (Basic)

---

## 3. KPI Tree Summary

The KPI tree organizes metrics across four pillars:

**1. Acquisition Funnel** → Landing page visit rate → Trial start rate → Traffic source mix
**2. Onboarding Activation** → Onboarding completion rate → Engagement score → Days to convert
**3. Revenue Quality** → Avg revenue per converted user → Revenue per user → Plan type mix
**4. Guardrail Metrics** → Support ticket rate → Refund rate → Segment-level conversion decline

The North Star (Paid Conversion Rate) sits at the top and is driven by all four pillars working together. The campaign improved Acquisition and Onboarding significantly but triggered the Guardrail pillar.

---

## 4. Experiment Result Summary

| Metric | Control | Treatment | Delta | Status |
|--------|---------|-----------|-------|--------|
| User Count | 693 | 715 | — | Balanced |
| Landing Page Visit Rate | 63.6% | 72.6% | +9.0pp | Improved |
| Trial Start Rate | 25.1% | 29.1% | +4.0pp | Improved |
| Onboarding Completion Rate | 15.6% | 21.3% | +5.7pp | Improved |
| **Paid Conversion Rate** | **3.17%** | **6.99%** | **+3.82pp** | **SIGNIFICANT** |
| Avg Revenue per User | INR 51.75 | INR 53.88 | +INR 2.13 | Not significant |
| Avg Revenue per Converted User | INR 1,630 | INR 770 | -INR 860 | Monitor |
| Refund Rate | 0.00% | 0.42% | +0.42pp | Low risk |
| **Support Ticket Rate** | **14.7%** | **24.8%** | **+10.1pp** | **RISK** |
| Avg Engagement Score | 57.0 | 62.9 | +5.9 | Positive |
| Avg Days to Convert | 8.9 days | 6.4 days | -2.5 days | Positive |

---

## 5. Hypothesis Test Interpretation

**Primary Test: Paid Conversion Rate (One-tailed Z-test)**
- Z-statistic: 3.2519 (> critical value 1.6449)
- P-value: 0.000573 (< alpha 0.05)
- **Result: REJECT H0 — Treatment significantly improves conversion rate**
- Relative lift: +120.3%

**Secondary Test: Onboarding Completion Rate**
- Z = 2.74, p = 0.003 — also statistically significant

**Guardrail Test: Support Ticket Rate**
- Z = 4.72, p < 0.001 — support tickets significantly increased
- This violates the guardrail threshold and signals user confusion or UX friction in the new experience

---

## 6. Guardrail Analysis

| Guardrail | Finding | Risk Level |
|-----------|---------|------------|
| Support Ticket Rate (+10pp, p<0.001) | Highly significant increase | HIGH — must address |
| Avg Revenue per Converted User (-INR 860) | Treatment converters are lower-value | MEDIUM — investigate |
| Refund Rate (+0.42pp) | Small absolute increase; control had zero | LOW — monitor |
| Engagement Score (+5.9) | Positive | None |
| Days to Convert (-2.5 days) | Faster conversion | Positive |

**The support ticket spike is the most serious concern.** Treatment users converted more, but nearly 1 in 4 raised a support ticket (vs 1 in 7 in Control). This suggests the new onboarding is more complex, creates confusion, or raises unanswered questions.

---

## 7. Segment-Level Insights

| Segment | Control Conv% | Treatment Conv% | Lift | Signal |
|---------|--------------|----------------|------|--------|
| North region | 3.4% | 8.9% | +5.4pp | Strongest lift |
| South region | 3.3% | 7.6% | +4.3pp | Strong |
| East region | 2.5% | 6.4% | +3.9pp | Strong |
| West region | 3.4% | 5.0% | +1.6pp | Moderate |
| Free plan | 3.0% | 9.2% | +6.2pp | Highest lift |
| Basic plan | 3.6% | 3.8% | +0.2pp | Negligible |
| Premium plan | 2.8% | 6.2% | +3.5pp | Good |
| Mobile users | 2.6% | 7.3% | +4.8pp | Strong |
| Tablet users | 1.8% | 7.1% | +5.4pp | Strong |
| Referral traffic | 2.5% | 11.0% | +8.5pp | Exceptional |
| Social traffic | 7.7% | 6.0% | -1.7pp | Slight decline — investigate |

**Key insight:** The campaign works very well for Free plan users and Referral traffic, but delivers almost no benefit to Basic plan users. The West region and Social traffic channels show weaker signals.

---

## 8. Final Recommendation

### Decision: CONDITIONAL LAUNCH

**Launch to:** Free plan users and Premium plan users across all regions
**Rationale:** These segments show strong, meaningful conversion lift without disproportionate risks

**Do NOT launch yet to:** Basic plan users
**Rationale:** Negligible lift (+0.2pp) with no evidence of improvement; may need a different onboarding approach

**Pre-launch requirement:** Investigate and resolve the support ticket spike before full rollout
- Review what topics Treatment users are raising tickets for
- Identify the specific step in the onboarding flow causing confusion
- Add in-app guidance or FAQ content to reduce ticket creation
- Re-test with a reduced-friction version of the treatment

**Priority action for Social traffic:** Investigate the slight conversion decline in Social traffic channel

---

## 9. Risks and Limitations

1. **Support load risk:** Scaling to 100% of users with a 10pp higher ticket rate would significantly increase support costs
2. **Revenue quality risk:** Treatment converts more users but at lower per-user revenue — could indicate a mix shift toward Free plan upgrades
3. **Sample size for revenue tests:** Revenue per user test (p=0.92) is inconclusive; needs a larger sample or longer window
4. **Short observation window:** 30-day revenue may not capture long-term retention and lifetime value
5. **Multiple testing:** Three hypotheses tested; at least one false positive is possible. Apply Bonferroni correction for formal reporting
6. **Social traffic anomaly:** Treatment slightly under-performed Control in Social channel; root cause unknown

---

## 10. Next Steps

1. **Immediately:** Audit support ticket categories in Treatment group to identify onboarding friction points
2. **Week 1-2:** Redesign specific onboarding steps identified as sources of confusion; reduce cognitive load
3. **Week 2-4:** Soft launch to Free + Premium segments with close monitoring of support ticket rate
4. **Month 2:** Run a separate A/B test for Basic plan users with a plan-specific onboarding flow
5. **Month 3:** Full launch if support ticket rate is within 5pp of Control after redesign
6. **Ongoing:** Monitor 90-day revenue, refund rate, and churn rate for converted users from Treatment group
