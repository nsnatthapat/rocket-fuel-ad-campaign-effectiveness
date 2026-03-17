# Rocket Fuel Campaign Effectiveness Analysis

## Problem
TaskaBella and Rocket Fuel ran a randomized ad experiment to measure whether showing the campaign creative (treatment) drives more conversions than showing a PSA (control). The business decision is whether campaign spend creates incremental value, where and when it works best, and how to optimize future budget allocation.

- Cost Per Thousand Impressions (CPM): $9
- Converting a User is Worth: $40

Caveat: As with any study treatment v control can be imperfect in ways we cannot track. There may be some leakage, with users in control getting exposed to treatment through other means, for instance a friend sharing the ad.

## Key Findings
- The experiment included 564,577 treatment users and 23,524 control users. This is roughly a ratio of 96%/4%. Its on the aggresive side of trying to forgo opportunty cost from a control group.
- Average impressions per user were nearly identical across groups (24.82 treatment vs 24.76 control), supporting a clean randomization check.
- Conversion rate was 2.55% in treatment vs 1.79% in control, a statistically significant uplift.
- Estimated lift was +0.77 percentage points absolute and +43.1% relative (unadjusted benchmark).
- After imbalance adjustment, relative lift remained strong: ~42.17% with adjusted regression and ~41.01% with IPW.
- Incremental campaign revenue (vs control baseline) was about $173.7K, with an estimated campaign ROI of 32.2%.
- Treatment-only ROI was 37.7%, which is the most relevant operational ROI for paid treatment traffic.
- The control holdout carried an estimated opportunity cost of about $7.24K in forgone revenue.
- Performance varied by timing: strongest statistically significant effects appeared on Monday, Tuesday, Wednesday, Friday, and Saturday, and during 9am-2pm, 8pm, and 12am windows.
- Frequency effects were strongest in mid-range exposure bands, with evidence of highest lift around 81-120 impressions and practical effectiveness in the 41-160 range.

![Conversion Rate by Treatment](outputs/conversion_rate_treatment_vs_control.png)
![Lift by Impression Bin](outputs/lift_by_impression_bin.png)
![Campaign Financials](outputs/channel_roi.png)

## Dataset
The analysis uses the Rocket Fuel user-level experiment dataset ([data/rocketfuel.csv](data/rocketfuel.csv)). Key fields include:
- user id: unique customer identifier
- test: assignment indicator (1 = campaign ad, 0 = PSA control)
- converted: conversion outcome (1/0)
- tot_impr: total impressions seen by the user
- mode_impr_day: day of week with highest impression volume
- mode_impr_hour: hour of day with highest impression volume

## Methodology
The analysis follows a causal experiment framework:
- Validate assignment quality by checking impression balance between treatment and control.
- Estimate treatment effect on conversion using unadjusted tests and adjusted methods (covariate-adjusted regression and inverse probability weighting).
- Include a Double Machine Learning setup to support robust nuisance-model-based adjustment of confounders.
- Translate lift into business value using conversion value assumptions and CPM-based media cost.
- Segment effectiveness by dominant impression day, hour, and impression-frequency bands to identify optimization opportunities.

All hypothesis testing uses a 5% significance threshold.

### Addressing Imbalance
- Overall traffic was intentionally imbalanced: 564,577 treatment users vs 23,524 control users (about 96%/4%, or ~24:1). Therefore, inference focused on rates and lift rather than raw conversion counts.
- Randomization quality was checked using average impressions per user; no statistically meaningful difference was detected between treatment and control, reducing concern that exposure volume biased the main lift estimate.
- The notebook includes an explicit imbalance-correction section using three approaches: adjusted regression, IPW, and a DML setup.
- Corrected uplift estimates remained close to the unadjusted benchmark: ~42.17% (adjusted regression) and ~41.01% (IPW) versus ~43.09% unadjusted. This is a reduction of only ~0.9 to ~2.1 percentage points, supporting robustness of the core treatment effect.
- Covariate imbalance checks (day/hour assignment patterns) were addressed by including those covariates in adjustment models rather than relying on naive subgroup comparisons alone.
- For day/hour/frequency sub-analyses, some buckets had much smaller control samples. These cuts were treated as directional unless statistically significant and supported by sufficient sample size.
- Frequency-bucket comparisons were treated as non-causal diagnostics because users were not randomized into fixed exposure bins.

## Results
The campaign produced meaningful incremental impact:
- Baseline-adjusted incremental revenue: about $173,719.
- Estimated campaign cost (including treatment and control impression delivery): about $131,375.
- Experiment-level ROI: 32.2%.
- Treatment-only ROI: 37.7% (primary business ROI for in-market decision-making).

Why two ROI views are reported:
- Experiment-level ROI uses full experiment cost (treatment + control impressions), which is appropriate for evaluating test economics.
- Treatment-only ROI isolates the return on actual campaign delivery to treated users and is the better guide for forward budget decisions after testing.

Interpretation for decisions:
- Continue investment in this campaign strategy, since treatment delivered statistically significant and financially positive lift.
- Prioritize delivery windows with demonstrated effect (key weekdays and daytime/evening peaks).
- Use frequency caps and target mid-range exposure where lift appears strongest, while validating high-frequency behavior with tighter experimental design.
- Reduce long-term opportunity cost from large holdouts once evidence is stable, while preserving enough control exposure for ongoing measurement.

## Conclusion
The experiment indicates that Rocket Fuel's campaign generated statistically reliable conversion lift and positive financial return. Results also suggest clear levers for optimization (timing and exposure frequency). Main limitations are imbalance in subgroup sample sizes at some hours/frequency bands and non-random assignment across post hoc frequency groups, so frequency-specific conclusions should be treated as directional until validated with a dedicated design.

If marketing asks, the analysis supports continued investment in this campaign! Great work by the team on this experiment and analysis.

## Future Analysis Opportunities
- Explore interaction effects between timing and frequency to identify optimal delivery patterns.
- The current day and hour is just the ones a certain user saw most of their impressions. It tells nothing about the distribution of impressions across days and hours. A user could have seen 50% of their impressions on Monday and 50% on Tuesday, but they would be categorized as a Monday user. A more granular analysis that looks at the distribution of impressions across days and hours for each user could provide deeper insights into when the campaign is most effective. After all, people are probably swayed by multiple touchpoints, not just the one they see most.
- Randomize the unrandomized mode_impr_day and mode_impr_hour variables in a future experiment to enable causal inference on timing effects. Understandably, these are hard to randomize as when someone sees an impression is more up to them (and how algorithms work) than to the advertiser.
- We've established that the campaign has a positive ROI overall, but we haven't yet determined the optimal budget allocation across different timing and frequency segments. A next step could be to use the estimated lift by day/hour/frequency to model how reallocating spend towards higher-performing segments would impact overall ROI. Our current IPW helps with this by providing scores that can be used to predict lift for different user profiles, but a more explicit optimization model could be developed to recommend specific budget shifts.
- We can use scoring and the law of limited supply (which we have ignored thus far), to see if we can predict which users are most likely to convert and target them more aggressively, while reducing spend on users who are less likely to convert. The worst case is there is no clear ranking of users by predicted conversion likelihood, but if there is a strong signal, this could be a powerful way to further optimize ROI.


## Repository Structure
- [Rocket_Fuel_Case.ipynb](Rocket_Fuel_Case.ipynb): full analysis notebook
- [data/rocketfuel.csv](data/rocketfuel.csv): experiment dataset
- [outputs/](outputs/): exported figures for presentation
- [README.md](README.md): project summary and business interpretation

## How to Run
1. Open [Rocket_Fuel_Case.ipynb](Rocket_Fuel_Case.ipynb).
2. Update the data path if needed so the notebook points to [data/rocketfuel.csv](data/rocketfuel.csv).
3. Run all cells from top to bottom.
4. Run the visualization block below to export charts into [outputs/](outputs/).

## Visualization Code
```python
# Run this after computing the core metrics/tables in the notebook.
# The code uses values/structures already produced in the analysis.

import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

os.makedirs("outputs", exist_ok=True)

# 1) Treatment vs control conversion rates
conv_df = pd.DataFrame({
    "Group": ["Control", "Treatment"],
    "Conversion Rate (%)": [control_conversion * 100, test_conversion * 100],
})

fig, ax = plt.subplots(figsize=(6, 4))
bars = ax.bar(conv_df["Group"], conv_df["Conversion Rate (%)"], color=["#6c757d", "#1f77b4"])
ax.set_title("Conversion Rate: Treatment vs Control")
ax.set_ylabel("Conversion Rate (%)")
for b in bars:
    ax.text(b.get_x() + b.get_width() / 2, b.get_height() + 0.02, f"{b.get_height():.2f}%", ha="center")
plt.tight_layout()
plt.savefig("outputs/conversion_rate_treatment_vs_control.png", dpi=300)
plt.close()

# 2) Lift by impression bin
# If `results_df` currently holds a frequency table with a `Group` column, use it directly.
# Otherwise, this fallback rebuilds the same grouped metric from the already-used data fields.
if "results_df" in globals() and isinstance(results_df, pd.DataFrame) and "Group" in results_df.columns:
    freq_df = results_df[["Group", "Relative Lift (%)"]].copy()
else:
    bins = [0, 40, 80, 120, 160, 200, df["tot_impr"].max()]
    labels = ["0-40", "41-80", "81-120", "121-160", "161-200", "200+"]
    temp = df.copy()
    temp["impression_group"] = pd.cut(temp["tot_impr"], bins=bins, labels=labels)

    rows = []
    for grp in labels:
        g = temp[temp["impression_group"] == grp]
        t_rate = g.loc[g["test"] == 1, "converted"].mean() * 100
        c_rate = g.loc[g["test"] == 0, "converted"].mean() * 100
        rel_lift = np.nan if c_rate == 0 else ((t_rate - c_rate) / c_rate) * 100
        rows.append({"Group": grp, "Relative Lift (%)": rel_lift})
    freq_df = pd.DataFrame(rows)

fig, ax = plt.subplots(figsize=(8, 4))
ax.bar(freq_df["Group"], freq_df["Relative Lift (%)"], color="#2a9d8f")
ax.axhline(0, color="black", linewidth=0.8)
ax.set_title("Relative Lift by Impression Bin")
ax.set_ylabel("Relative Lift (%)")
plt.xticks(rotation=0)
plt.tight_layout()
plt.savefig("outputs/lift_by_impression_bin.png", dpi=300)
plt.close()

# 3) Campaign financial summary
financial_df = pd.DataFrame({
    "Metric": [
        "Actual Test Revenue",
        "Predicted Test Revenue (No Campaign)",
        "Campaign Cost",
        "Incremental Revenue",
        "Opportunity Cost of Control",
    ],
    "USD": [
        actual_revenue_with_campaign,
        pred_revenue_no_campaign,
        cost_of_campaign,
        revenue,
        opportunity_cost,
    ],
})

fig, ax = plt.subplots(figsize=(9, 4.5))
ax.bar(financial_df["Metric"], financial_df["USD"], color="#264653")
ax.set_title("Campaign Financials")
ax.set_ylabel("USD")
plt.xticks(rotation=20, ha="right")
plt.tight_layout()
plt.savefig("outputs/channel_roi.png", dpi=300)
plt.close()
```
