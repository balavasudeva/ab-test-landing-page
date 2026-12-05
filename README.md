# Landing Page A/B Test Analysis (Python / statsmodels)

Should an e-commerce company launch its new landing page? This project cleans the raw A/B test data, compares conversion between the old and new page, and tests whether the difference is real, with a confidence interval and a sample-size check.

> Portfolio project on a public practice dataset, built in Google Colab with pandas, statsmodels and matplotlib.

![Conversion rate: old page vs new page](ab_conversion.png)

## Recommendation

**Don't launch the new page on the basis of this test.** It converted slightly *worse* than the old page (11.88% vs 12.04%), the difference is not statistically significant (p = 0.19), and the 95% confidence interval caps any possible gain at about +0.08 percentage points, which is too small to justify the switch. If the team still believes in the redesign, test a bolder change rather than running this one longer.

## Results

| Group | Page | Users | Conversions | Conversion rate |
|---|---|---:|---:|---:|
| Control | old_page | 145,274 | 17,489 | **12.04%** |
| Treatment | new_page | 145,310 | 17,264 | **11.88%** |

| Measure (new − old) | Value |
|---|---|
| Absolute difference | −0.16 percentage points |
| Relative difference | −1.3% |
| Two-proportion z-test | z = −1.31, **p = 0.19** (not significant at 0.05) |
| 95% confidence interval for the difference | **−0.39 to +0.08** percentage points |

**Reading the interval:** it includes 0, so the new page could be slightly worse, slightly better or about the same. But it's very unlikely to be better by more than about 0.08 points.

### Was the test big enough? (power check, α = 0.05, power = 80%)

| Smallest lift worth detecting | Users needed per group | Users in the test | Enough? |
|---|---:|---:|---|
| +0.5 points (12.04% → 12.54%) | 67,679 | ~145,000 (2.1×) | Yes |
| +0.2 points (12.04% → 12.24%) | 418,581 | ~145,000 (0.35×) | No |

The test had more than twice the traffic needed to detect a +0.5-point improvement and found none. A very small lift (around 0.2 points) can't be ruled out with this sample, but the confidence interval already shows any gain would be under 0.08 points.

## Data

- **Source:** the `ab_data.csv` dataset used in Udacity's Data Analyst Nanodegree "Analyze A/B Test Results" project (public copies on GitHub). It describes an e-commerce landing-page test in January 2017.
- One row = one page view: `user_id`, `timestamp`, `group` (control / treatment), `landing_page` (old_page / new_page), `converted` (1 = converted).
- 294,478 rows, 290,584 unique users.

### Cleaning log

| Step | Rows removed | Rows left |
|---|---:|---:|
| Raw data | — | 294,478 |
| Group and page don't match (control saw new_page: 1,928; treatment saw old_page: 1,965) | 3,893 (1.3%) | 290,585 |
| Duplicate user (773192, two rows in treatment) | 1 | **290,584** |

After cleaning, every row is one user who saw the page their group was assigned to.

## Method

1. Checked row count vs unique users, and cross-tabulated `group` × `landing_page` to find mismatched assignments.
2. Removed mismatched rows and the duplicate user.
3. Calculated conversions, users and conversion rate per group (`groupby` + `agg`).
4. Ran a two-sided two-proportion z-test (`statsmodels.stats.proportion.proportions_ztest`) and a 95% confidence interval for the difference (`confint_proportions_2indep`), with every figure expressed as new − old.
5. Checked statistical power with `proportion_effectsize` and `NormalIndPower` to see which lifts the test could reliably detect.

## Limitations

- **Mismatched rows:** 1.3% of rows had a group/page mismatch, which points to a tracking or assignment problem. They were excluded, but the root cause should be fixed before the next test.
- **Short test:** about three weeks of data. Novelty effects (users reacting to anything new) or seasonality could affect results.
- **One metric:** only conversion was measured. Revenue per user, bounce rate or downstream retention could tell a different story.
- **No segments:** results aren't broken down by device, country or new vs returning users.
- **Practice data:** the dataset comes from a training course, and its business context (prices, traffic, costs) isn't available, so the recommendation is about conversion only.

## Files

| File | What it is |
|---|---|
| `ab_test_landing_page.ipynb` | Full Colab notebook: loading, cleaning, rates, z-test, confidence interval, power check, chart |
| `ab_conversion.png` | Chart: conversion rate by group (y-axis starts at 0) |

## Tools

Python · pandas · statsmodels · matplotlib · Google Colab
