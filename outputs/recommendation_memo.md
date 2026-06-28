# Recommendation Memo
## Onboarding & Activation Campaign — A/B Experiment Decision

**Date:** June 2026  
**Prepared by:** Business Analytics Team  
**Decision Owner:** Product & Growth Leadership

---

## Business Problem Statement

The company has deployed a new onboarding and activation campaign with the objective of improving user conversion and early engagement. Users (n = 1,400 after deduplication) were randomized into two groups:

- **Control** (n = 690): Existing onboarding experience
- **Treatment** (n = 710): New campaign experience

**Decision to be made:** Should the new campaign experience be launched to all new users?

**Who it impacts:** All new users entering the acquisition funnel, the customer success team (support volume), and finance (revenue quality).

**Metric to improve:** Paid Conversion Rate (North Star Metric)

**Risks to monitor:** Support ticket rate, refund rate, revenue per converted user, segment-level conversion drops

**Evidence required:** Statistically significant improvement in the North Star metric; no material degradation in guardrail metrics.

---

## Executive Summary

The Treatment campaign produces a **+120.7% relative improvement in paid conversion rate** (3.19% → 7.04%), which is statistically significant (χ² = 9.88, p = 0.0017). Trial starts, onboarding completion, and engagement scores all moved in the right direction. However, the support ticket rate increased by 67.7%, and average revenue per converted user dropped sharply from $1,630 to $770 — signaling that the campaign is converting more users but at lower revenue quality. A segmented view reveals that Free-plan users and Referral traffic account for the largest relative gains.

**Recommendation: Conditional Launch — proceed to phased rollout with guardrails.**

---

## North Star Metric

**Paid Conversion Rate** — the share of users who convert from the trial/free experience to a paying subscription within 30 days.

**Why this is the North Star:**
- It is the most direct proxy for business revenue growth
- It measures the complete journey (awareness → activation → payment), not a step within it
- Improving conversion compounds over time through cohort-level LTV gains
- All other funnel metrics (landing page visits, trial starts, onboarding completion) are inputs to conversion, not the output

**What could go wrong if optimized blindly:**  
A campaign could inflate conversion by targeting the cheapest-to-convert users (low-revenue Free plans) while degrading revenue per customer and increasing churn and support burden. This is precisely what this experiment shows early signs of.

---

## KPI Tree Summary

```
North Star: Paid Conversion Rate
├── Acquisition Quality
│   ├── Landing Page Visit Rate
│   │   └── Traffic Source Mix
│   └── Trial Start Rate
│       └── Segment Fit (Plan / Device)
├── Activation Experience
│   ├── Onboarding Completion Rate
│   │   └── UI Flow Clarity
│   └── Days to Convert
│       └── In-app Guidance
└── Revenue Quality
    ├── Avg Revenue per Converted User
    │   └── Revenue per User (All)
    └── Engagement Score
        └── Feature Adoption

Guardrail Metrics:
  - Refund Rate (< 1%)
  - Support Ticket Rate (< 20%)
  - Avg Revenue per Converted User
  - Segment-Level Conversion Decline
```

---

## Experiment Result Summary

| Metric | Control | Treatment | Lift | Significant? |
|---|---|---|---|---|
| Users | 690 | 710 | — | — |
| Landing Page Visit Rate | 63.6% | 72.4% | +13.8% | Yes |
| Trial Start Rate | 25.1% | 29.0% | +15.6% | Yes |
| Onboarding Completion Rate | 15.7% | 21.1% | +35.1% | Yes |
| **Paid Conversion Rate** | **3.19%** | **7.04%** | **+120.7%** | **Yes (p=0.0017)** |
| Avg Revenue per User | $51.97 | $54.25 | +4.4% | No |
| Avg Revenue per Converted User | $1,630 | $770 | -52.7% | ⚠ |
| Refund Rate | 0.00% | 0.42% | — | Monitor |
| Support Ticket Rate | 14.8% | 24.8% | +67.7% | ⚠ |
| Avg Engagement Score | 57.0 | 62.9 | +10.4% | Yes |
| Avg Days to Convert | 8.9 | 6.4 | -27.9% | Positive |

---

## Hypothesis Test Interpretation

- **Test:** Chi-Square Test of Independence on binary conversion outcome
- **H₀:** Conversion rates are equal across groups
- **H₁:** Treatment conversion rate > Control
- **Result:** χ² = 9.878, df = 1, **p = 0.0017**

The result is statistically significant at α = 0.05. The probability that this difference arose by chance is 0.17%. We reject the null hypothesis: the campaign significantly improves paid conversion.

---

## Guardrail Analysis

### 1. Support Ticket Rate — ⚠ RED FLAG
- Control: 14.8% | Treatment: 24.8% — a 67.7% increase
- This is the most concerning guardrail signal. It suggests the new onboarding experience may be creating friction or confusion for users post-sign-up, or it is converting users who are less product-fit and require more hand-holding.
- **Risk:** Unchecked, this would significantly increase customer success costs and degrade the user experience at scale.
- **Action needed:** Investigate which steps in the onboarding flow trigger the most tickets. A short qualitative session (5–10 user interviews) and support ticket tagging would isolate the issue.

### 2. Avg Revenue per Converted User — ⚠ YELLOW FLAG
- Control: $1,630 | Treatment: $770 — a 52.7% drop
- The campaign is converting more users, but they appear to be lower-revenue users (likely more Free-to-Basic converts vs Free-to-Premium).
- **Segment evidence:** Free plan users show the largest conversion lift (+203% relative), while Basic plan shows minimal gain (+7%). Premium plan shows a moderate lift (+127%). This confirms the mix shift toward lower-revenue tiers.
- **Risk:** If Treatment converts more Free users to Basic ($X/mo) rather than Premium ($Y/mo), aggregate revenue per cohort may be flat or negative despite higher conversion volume.
- **Action needed:** Model 6-month LTV by plan tier for converted Treatment vs Control users. Confirm total revenue impact before full launch.

### 3. Refund Rate — GREEN (Monitor)
- Control: 0% | Treatment: 0.42% (3 refunds out of 710 users)
- This is a small absolute number but signals users may be converting without fully understanding the value proposition.
- **Action:** Monitor at 90 days post-launch if rolled out.

### 4. Days to Convert — POSITIVE
- Control: 8.9 days | Treatment: 6.4 days
- Faster conversion is generally positive — users reach the "aha moment" sooner. This supports the activation quality story.

---

## Segment-Level Insight

### By Region
- Treatment outperforms Control in all four regions (North: +156%, East: +154%, South: +135%, West: +50%)
- **West region shows the smallest lift** — worth investigating whether the campaign creative resonates less with West Coast users or that segment has different traffic composition.

### By Device Type
- Mobile: +187% lift (highest — and the largest volume segment at 62% of users)
- Tablet: +292% lift (small sample, interpret with caution)
- Desktop: +46% lift (meaningful but more modest)
- **Implication:** The campaign performs especially well on mobile, suggesting the redesigned onboarding experience is mobile-optimized.

### By Traffic Source
- Referral: +345% lift (strongest signal — referral users respond dramatically)
- Organic: +212% lift
- Paid Search: +384% lift (but note Social *declines* slightly from 7.75% → 6.06%)
- **Social traffic may be negatively affected** by the new experience — flag for further investigation.

### By Plan Type
- Free: +203% lift (most impactful; largest group)
- Premium: +127% lift
- Basic: +7% lift (nearly no change — campaign adds little value for Basic intent users)

---

## Final Recommendation

### Decision: **Conditional Launch — Phase 1 Rollout with Guardrails**

**Do not do a full immediate launch.** Instead, proceed as follows:

**Phase 1 (Immediate — 30 days):**
- Roll out the Treatment campaign to **Mobile users on Organic, Paid Search, and Referral traffic** — the highest-lift segments with minimal support risk
- Instrument support ticket tagging to classify ticket types triggered by onboarding steps
- Exclude Social traffic users until the conversion dip is investigated

**Phase 2 (30–60 days):**
- After ticket analysis, fix the top 2–3 support-ticket-generating friction points in the onboarding flow
- Re-run or extend the experiment with the patched flow
- Evaluate LTV at 60 days for Treatment converters to validate revenue quality

**Phase 3 (60–90 days):**
- If support ticket rate drops to below 18% and revenue per converted user trends toward Control level, approve full launch to all segments

---

## Risks and Limitations

1. **Revenue mix shift:** Conversion lift may not translate to proportional revenue lift if Treatment disproportionately converts Free→Basic users rather than Free→Premium.
2. **Support cost:** A 67.7% increase in support ticket rate at scale could significantly impact customer success capacity and unit economics.
3. **Short observation window:** 30-day revenue and refund data may not capture full churn impact. Users who convert quickly may also churn quickly.
4. **Social segment:** Treatment shows a slight conversion *decline* for Social traffic, which was not investigated in this experiment.
5. **Sample size per segment:** Some cells (e.g., Tablet, specific region × plan combinations) have small samples. Segment-level insights should be interpreted with caution.
6. **Missing data:** 18 records missing device type, 24 missing traffic source, 14 missing engagement score. Impact is minimal given 1.3–1.7% missing rates but may introduce minor bias.

---

## Next Steps

| Action | Owner | Timeline |
|---|---|---|
| Tag support tickets by onboarding step | Customer Success | Week 1 |
| Model 6-month LTV by plan tier (Treatment vs Control) | Analytics | Week 2 |
| Investigate Social traffic conversion decline | Product | Week 2 |
| Phase 1 rollout to Mobile / Organic / Referral users | Engineering | Week 2 |
| Re-evaluate guardrail metrics at 60 days | Analytics | Day 60 |
| Full launch decision | Product Leadership | Day 75 |
