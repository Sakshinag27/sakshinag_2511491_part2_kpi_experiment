# Onboarding & Activation Campaign — A/B Experiment Analysis

## Business Context

A subscription-based digital product company ran an A/B experiment to evaluate a new onboarding and activation campaign. Users were randomly split into:
- **Control** (n = 690): Existing onboarding experience
- **Treatment** (n = 710): New campaign experience

Leadership must decide whether to launch the new campaign to all users.

---

## Dataset Description

**File:** `campaign_experiment_data.xlsx`  
**Sheet:** `experiment_data`  
**Raw records:** 1,408 | **After deduplication:** 1,400

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| signup_date | Date user signed up |
| experiment_group | Control or Treatment |
| region | North / South / East / West |
| device_type | Mobile / Desktop / Tablet |
| traffic_source | Organic / Paid Search / Social / Referral / Email |
| plan_type | Free / Basic / Premium |
| visited_landing_page | Binary (0/1) |
| started_trial | Binary (0/1) |
| completed_onboarding | Binary (0/1) |
| converted_to_paid | Binary (0/1) — **North Star outcome** |
| revenue_30d | Revenue in first 30 days ($) |
| support_tickets_30d | Count of support tickets in 30 days |
| refund_requested | Binary (0/1) |
| days_to_convert | Days between signup and paid conversion (null if not converted) |
| engagement_score | Continuous score (0–100) |

---

## Data Quality Checks

| Check | Finding | Handling |
|---|---|---|
| Duplicate user_ids | 8 duplicates found | Kept first occurrence; removed 8 rows |
| Missing: device_type | 18 records | Included; treated as own segment in cleaning |
| Missing: traffic_source | 24 records | Included; treated as unknown |
| Missing: engagement_score | 14 records | Imputed with median in cleaned file |
| Missing: days_to_convert | 1,336 records | Expected — only converters have a value |
| Invalid binary values | 0 found | No action needed |
| Revenue outliers (>$1,496 / 99th pct) | 14 records | Retained; flagged for monitoring |

---

## North Star Metric

**Paid Conversion Rate** — share of users who convert to a paid plan within 30 days.

Selected because:
- It is the most direct measure of business success
- Conversion drives revenue, retention, and LTV
- All funnel steps (landing page, trial, onboarding) are inputs to this single output
- It is binary, measurable within 30 days, and statistically testable

**Risk if optimized blindly:** The campaign could inflate conversion by converting low-revenue plan tiers (Free → Basic instead of Free → Premium), degrading revenue per customer even as conversion volume rises — which is exactly the pattern observed in this experiment.

---

## KPI Tree Summary

```
North Star: Paid Conversion Rate
├── Acquisition Quality
│   ├── Landing Page Visit Rate → Traffic Source Mix
│   └── Trial Start Rate → Segment Fit (Plan / Device)
├── Activation Experience
│   ├── Onboarding Completion Rate → UI Flow Clarity
│   └── Days to Convert → In-app Guidance
└── Revenue Quality
    ├── Avg Revenue per Converted User → Revenue per User (All)
    └── Engagement Score → Feature Adoption

Guardrails: Refund Rate | Support Ticket Rate | Revenue per Converted User | Segment Decline
```

Full image: `outputs/kpi_tree.png`

---

## Experiment Analysis Approach

1. Loaded raw data, removed 8 duplicate user_ids (kept first occurrence)
2. Computed all 11 required funnel and outcome metrics by group
3. Segmented conversion, revenue, and support metrics by Region, Device, Traffic Source, and Plan Type
4. Identified guardrail risks in support ticket rate and revenue per converted user
5. Exported to `outputs/experiment_summary.xlsx` (3 sheets: Overall Summary, Segment Analysis, Data Quality)

---

## Hypothesis Test Summary

| Parameter | Value |
|---|---|
| Test | Chi-Square (χ²) Test of Independence |
| Metric | Paid Conversion Rate (binary) |
| H₀ | No difference between groups |
| H₁ | Treatment > Control (one-tailed) |
| Significance Level | α = 0.05 |
| Control Conversion | 3.19% (22/690) |
| Treatment Conversion | 7.04% (50/710) |
| χ² Statistic | 9.878 |
| p-value | **0.0017** |
| Decision | **Reject H₀ — statistically significant** |

Full notes: `analysis/hypothesis_test_notes.md`

---

## Guardrail Metrics

| Guardrail | Control | Treatment | Status |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Monitor |
| Support Ticket Rate | 14.8% | 24.8% | RED FLAG (+67.7%) |
| Avg Revenue / Converted User | $1,630 | $770 | YELLOW FLAG (-52.7%) |
| Segment Decline | — | Social traffic slight decline | Investigate |

---

## Final Recommendation

**Conditional Launch — Phase 1 Phased Rollout**

The campaign significantly improves paid conversion, but the 67.7% jump in support ticket rate and 52.7% drop in revenue per converted user require investigation before full launch. Recommended approach: immediate rollout to Mobile + Organic/Referral/Paid Search users only, with support ticket investigation and 60-day LTV validation before full launch.

Full rationale: `outputs/recommendation_memo.md`

---

## Assumptions and Limitations

- 30-day observation window may not capture full churn or LTV impact
- Revenue per converted user drop may partially reflect plan mix shift, not value destruction — LTV modeling required
- Social traffic anomaly (conversion *decline*) requires further investigation
- Segment cells with <30 users should be treated as directional only

---

## File Structure

```
.
├── README.md
├── campaign_experiment_data.xlsx       # Raw data
├── analysis/
│   ├── experiment_analysis.xlsx        # Cleaned dataset
│   └── hypothesis_test_notes.md        # Hypothesis framing & test output
├── outputs/
│   ├── kpi_tree.png                    # KPI tree visualization
│   ├── experiment_summary.xlsx         # Summary metrics & segment analysis
│   └── recommendation_memo.md          # Full decision memo
└── screenshots/
    ├── kpi_tree_preview.png
    ├── summary_metrics.png
    └── hypothesis_test_output.png
```

## Screenshots

| File | Shows |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment on all key metrics with lift annotations |
| `screenshots/hypothesis_test_output.png` | Chi-square distribution, test statistic, p-value, and decision |
| `screenshots/kpi_tree_preview.png` | Full KPI tree with North Star, drivers, sub-drivers, and guardrails |
