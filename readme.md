# Product UI/UX A/B Experiment — Checkout Experience Optimization

## 📚Table of Contents:
|**No.**  |**Section**|
|:-: | :------------ | 
|1.   |  [Business Overview](#1-business-overview)                              |
|2.   |  [Experiment Objective](#2-experiment-objective)                              |
|3.   |  [Hypothesis Definition](#3-hypothesis-definition)                              |
|4.   |  [Experiment Design](#4-experiment-design)                              |
|5.   |  [Primary Metric](#5-primary-metric)                              |
|6.   |  [Guardrail Metric](#6-guardrail-metrics)                              |
|7.   |  [Assumptions](#7-assumptions--realism-constraints)                              |
|8.   |  [Sample Size](#8-sample-size--duration-planning)                              |
|9.   |  [Evaluation Methodology](#9-evaluation-methodology)                              |
|10.   |  [Evaluating the Results](#10-evaluating-the-results)                              |
|11.   |  [Limitations](#11-scope--limitations)                              |

## 1. Business Overview

A consumer-facing digital product observed a stagnation in checkout completion despite steady traffic growth. Internal qualitative research by Data Analysts suggested that friction in the checkout UI (layout complexity, visual hierarchy, and call-to-action clarity) may be discouraging users from completing purchases.

To address this, the product team designed a **new checkout UI variant** aimed at:
- Reducing cognitive load
- Improving CTA visibility
- Streamlining the checkout flow

Before rolling out the change globally, the team decided to run a **controlled A/B experiment** to evaluate whether the new UI leads to measurable improvements in user behavior and business outcomes.

*Due to the lack of publicly available realistic product experiment datasets, this project simulates a **production-style A/B experiment** using carefully defined assumptions that reflect real-world UI experimentation constraints.*

---

## 2. Experiment Objective

Assess whether the new checkout UI leads to higher checkout completion and improved supporting metrics relative to the existing UI.


---

## 3. Hypothesis Definition

### Working Hypothesis

Users who experience the redesigned checkout UI are more likely to complete a purchase than users who experience the existing checkout flow.

### Decision Rule

If the observed increase in checkout completion rate is both statistically significant and supported by healthy guardrail metrics, the new UI will be recommended for rollout.

---

## 4. Experiment Design

- **Experiment Type:** Randomized controlled A/B test  
- **Unit of Randomization:** User  
- **Variants:**
  - **Control (A):** Existing checkout UI
  - **Treatment (B):** New checkout UI
- **Traffic Split:** 50% Control / 50% Treatment
- **Assignment:** Persistent (users always see the same variant)

---

## 5. Primary Metric

### Checkout Conversion Rate (CTR)

**Definition:**  
The proportion of users who successfully complete a purchase after entering the checkout flow.


**Why this metric?**
- Directly aligned with business value
- Binary and unambiguous
- Standard primary KPI for checkout UX experiments
- Enables clear statistical testing using proportion-based methods

Only **one primary metric** is used to avoid metric dilution and false positives.

---

## 6. Guardrail Metrics

Guardrail metrics ensure that improvements in the primary metric do not come at the expense of user experience or revenue quality.

### 6.1 Revenue per User (RPU)

**Purpose:**  
Ensure that any increase in conversions does not result in lower-quality purchases or reduced monetization.

**Risk Prevented:**  
- Dark patterns increasing low-value or accidental purchases

---

### 6.2 Time Spent in Checkout

**Purpose:**  
Monitor whether users are completing purchases faster or slower.

**Risk Prevented:**  
- Artificial conversion increases caused by confusing or manipulative UI
- Increased friction masked by higher completion rates

---

### 6.3 Abort / Drop-off Rate (Implicit)

While not modeled as a standalone metric, time spent and conversion together act as a proxy for detecting abnormal drop-off behavior.

---

## 7. Assumptions & Realism Constraints

To ensure realism, the experiment simulation adheres to the following constraints:

- Baseline checkout conversion rate is **low to moderate** (single-digit to low double-digit percentage)
- Expected lift is **small but meaningful**
  - Absolute lift: 0.5% – 2%
  - Relative lift: 5% – 15%
- Outcome distributions **overlap significantly**
- No deterministic relationship between variant and outcome
- Guardrail metrics contain noise and variance
- Statistical significance is **not guaranteed**

These constraints reflect real-world product experimentation conditions.

---

## 8. Sample Size & Duration Planning

The experiment is designed using standard power analysis assumptions:

![sampling](images/samplesize.png)
- **Significance level (α):** 0.05  
- **Statistical power (1 − β):** 0.80  
- **Minimum Detectable Effect (MDE):** Defined based on business tolerance for change
  - The determined sample size is ~10,000. 

Sample size is calculated **before** running the experiment to avoid underpowered or misleading results.


The experiment runs for a **fixed duration**, not stopped early based on interim results.

---

## 9. Evaluation Methodology

The analysis follows a production-style evaluation pipeline:

1. Sample Ratio Mismatch (SRM) check  
2. Primary metric comparison (conversion rate)  
3. Confidence interval estimation  
4. Statistical hypothesis testing (z-test for proportions)  
5. Guardrail metric comparison  
6. Decision recommendation based on evidence strength

Statistical significance is treated as **one input**, not the sole decision criterion.

---

## 10. Evaluating the Results

## Traffic Allocation Check (SRM)

```
--- SRM CHECK ---
Observed Counts:  {'control': np.int64(4953), 'treatment': np.int64(5047)}
Expected Ratio:  (0.5, 0.5)
Chisquare: 0.884, P-value: 0.34722
✅ No Sample Ratio Mismatch detected. Experiment Good to go!
```

Traffic allocation between control and treatment groups is balanced.

- Control: 4,953 users
- Treatment: 5,047 users
- Chi-square p-value: 0.347


**No sample ratio mismatch was detected. The experiment setup is valid for analysis.**

---
### Primary Metric: Checkout Conversion Rate
```
--- Z-Test Results ( 95% Confidence) for converted---
Control Rate : 8.12%
Variant Rate : 9.85%
Lift : 21%
Z-Statistic : -3.026
P-Value : 0.00248
95% Confidence Interval of Control : (7.36%, 8.88%)
95% Confidence Interval of Variant : (9.03%, 10.67%)

 The Results are statistically significant.
🫴 Variant B is better. Ship it.
```
![con_rate](images/conversion_rate.png)

**The treatment shows a statistically significant increase in checkout completion compared to control.**

---
## Guardrail Metric: Revenue per User
```
--- Welch’s t-test Results (95% Confidence) for revenue---
Control Mean: 9.74
Variant Mean: 12.00
Lift: 23.18%
T-Statistic: -3.094
P-Value: 0.00198
95% CI Control: (8.78, 10.71)
95% CI Variant: (10.94, 13.06)

 The Results are statistically significant.
🫴 Variant B is better. Ship it.
```
![rev_comparison](images/revenue_comparison.png)

**Revenue per user increased alongside conversion, indicating no degradation in purchase quality.**

---  
## Guardrail Metric: Time Spent in Checkout
```
--- Welch’s t-test Results (95% Confidence) for time_spent_sec---
Control Mean: 94.83
Variant Mean: 88.15
Lift: -7.04%
T-Statistic: 13.572
P-Value: 0.00000
95% CI Control: (94.14, 95.53)
95% CI Variant: (87.48, 88.83)

 The Results are statistically significant.
🫴 Variant B is better. Ship it.
```
![time_spent](images/avg_time_spent.png)
**Users complete checkout faster in the treatment group, consistent with reduced friction in the checkout flow.**

## UX Friction Metric: Error Events
```
--- Welch’s t-test Results (95% Confidence) for error_events---
Control Mean: 1.41
Variant Mean: 1.08
Lift: -23.00%
T-Statistic: 14.442
P-Value: 0.00000
95% CI Control: (1.37, 1.44)
95% CI Variant: (1.05, 1.11)

 The Results are statistically significant.
🫴 Variant B is better. Ship it.
```
![error](images/avg_error_rate.png)
**The treatment group experiences fewer checkout errors, indicating improved usability.**

## Summary:
The treatment outperforms the control on the primary metric and all evaluated guardrail metrics. Improvements in conversion and revenue are accompanied by reductions in checkout time and user-facing errors.

Based on these results, the new checkout UI is recommended for rollout.

## 11. Scope & Limitations

- Data is **synthetically generated** to reflect realistic user behavior
- Results demonstrate **experiment design and evaluation**, not actual product performance
- No personalization or segmentation optimization is applied
- External factors (seasonality, marketing campaigns) are not modeled

These limitations are intentional to keep the experiment focused and interpretable.

---

## 12. Why This Project Matters

This project demonstrates:
- Correct experiment framing
- Metric discipline
- Realistic expectation setting
- Robust statistical evaluation
- Business-oriented decision-making

It prioritizes **thinking like an experimentation owner**, not chasing artificially large effects.


---

**Author’s Note:**  
This project intentionally avoids unrealistic public A/B datasets and instead focuses on demonstrating how real product experiments are designed, evaluated, and communicated in practice.

## Check out some of my other works: 
- 🐍 **[GA4 E-commerce EDA project (BigQuery → Python)](https://github.com/GH-AkshyM/BigQuery-Python-EDA)** –  A deep EDA into GA4 dataset using exclusively Python and BigQuery.
- 📦 **[Revenue Health Dashboard](https://github.com/GH-AkshyM/Revenue-Health-Dashboard/tree/main)** – Executive Revenue Dashboard for Higher-Ups, Simplyfy monthly reports.  
- 🧠 **[HR Attrition Analytics with Dataflow Gen2](https://github.com/GH-AkshyM/Hr-Attrition-Analytics-Dashboard)** – A Clean Minimalistic look into Attrition Analytics with Insights Hard-coded.  
- 📈 **[Sentiment Analysis Using BERT](https://github.com/GH-AkshyM/Sentiment-Analysis-using-BERT)** – Using SQL and Python pre-trained models for analysing customer reviews.
- 🔄 **[E-commerce Cohort Analytics Dashboard with Lakehouse on MS Fabric](https://github.com/GH-AkshyM/Cohort-Analytics-Dashboard-with-Lakehouse-on-MS-Fabric/tree/main)** – Cohort-based retention and revenue analytics using DirectQuery.
