# Hypothesis Test Notes
## Onboarding & Activation Campaign — A/B Experiment

---

## 1. Business Context

Leadership needs to decide whether to roll out the new onboarding and activation campaign to all users. The analysis below frames the statistical test that underpins this decision.

---

## 2. Metric Being Tested

**Primary Metric: Paid Conversion Rate**  
*(Users who converted to paid plan ÷ Total users in group)*

**Why this metric?**  
Paid conversion is the most direct signal of whether the new experience drives the business outcome that matters — users paying for the product. It is observable within 30 days, is binary (converts or does not), and maps directly to revenue. All funnel metrics (landing page visits, trial starts, onboarding completion) are proxies; conversion is the outcome.

---

## 3. Hypotheses

| | Statement |
|---|---|
| **H₀ (Null)** | The Paid Conversion Rate for the Treatment group is equal to or lower than that of the Control group. There is no meaningful effect from the new campaign. |
| **H₁ (Alternate)** | The Paid Conversion Rate for the Treatment group is **higher** than for the Control group. The new campaign improves conversion. |

**Test direction:** One-tailed (we care only about improvement, not degradation for the primary metric)  
**Statistical test used:** Chi-Square (χ²) Test of Independence  
**Rationale for chi-square:** The outcome is binary (converted = 0 or 1), and we are comparing proportions between two independent groups (Control vs Treatment) with large samples.

---

## 4. Significance Level

**α = 0.05** (5% significance level)

This is the industry standard for product experiments. It means we accept a 5% probability of falsely concluding the campaign works (Type I error / false positive).

---

## 5. Test Inputs

| Parameter | Control | Treatment |
|---|---|---|
| Total Users | 690 | 710 |
| Conversions | 22 | 50 |
| Conversion Rate | **3.19%** | **7.04%** |
| Non-Conversions | 668 | 660 |

Contingency table used:
```
            Converted   Not Converted
Control         22            668
Treatment       50            660
```

---

## 6. Test Output

| Statistic | Value |
|---|---|
| χ² Statistic | **9.878** |
| Degrees of Freedom | 1 |
| p-value | **0.001672** |
| Critical value (α=0.05, df=1) | 3.841 |

---

## 7. Decision Rule

- If **p-value < 0.05** → Reject H₀ → Statistically significant improvement
- If **p-value ≥ 0.05** → Fail to reject H₀ → Insufficient evidence

**Result:** p = 0.0017 < 0.05 → **Reject H₀**

---

## 8. Interpretation

The chi-square test confirms that the difference in paid conversion rates between Control (3.19%) and Treatment (7.04%) is **statistically significant** (χ² = 9.88, p = 0.0017). There is less than a 0.2% probability that this difference occurred by chance.

**Absolute lift:** +3.85 percentage points  
**Relative lift:** +120.7%

This is a strong result. The new campaign more than doubles the conversion rate relative to the baseline.

### What this means for the business decision

The primary statistical evidence supports launching the campaign. However, the decision should not be made on conversion alone — guardrail metrics (support ticket rate, refund rate, revenue per converted user) must also be evaluated before a final recommendation. See `outputs/recommendation_memo.md` for the full decision.

---

## 9. Supplementary Tests

### Revenue per User (t-test)
- Control mean: $51.97, Treatment mean: $54.25
- t = -0.113, p = 0.910 → **Not significant** (revenue uplift per user is not statistically distinguishable from noise at current sample sizes)

### Engagement Score (t-test)
- Control: 57.03, Treatment: 62.94
- The difference indicates Treatment users are more engaged, supporting the qualitative story around the conversion lift.

### Support Ticket Rate
- Control: 14.78%, Treatment: 24.79% — a **+67.7% increase** that warrants investigation as a guardrail risk.
