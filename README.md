# 📊 Statistics & Analytics Testing Cheat Sheet

![Statistics](https://img.shields.io/badge/Statistics-Analytics-blue)
![Data Science](https://img.shields.io/badge/Data%20Science-Testing-green)
![Machine Learning](https://img.shields.io/badge/ML-Hypothesis%20Testing-orange)

> A complete quick-reference guide for Data Analytics, Data Science, Machine Learning, Business Intelligence, Product Analytics, and A/B Testing.

---

# 📑 Table of Contents

* 🧠 Hypothesis Testing Basics
* 📈 Z-Test
* 📊 One Sample T-Test
* ⚖️ Independent T-Test
* 🔄 Paired T-Test
* 📉 ANOVA
* 🗂️ Chi-Square Test
* 🔗 Correlation Analysis
* 📈 Regression Analysis
* 🧪 A/B Testing
* 📋 Mann-Whitney U Test
* 📋 Wilcoxon Signed-Rank Test
* 📋 Kruskal-Wallis Test
* 📐 Shapiro-Wilk Test
* 📏 Levene's Test
* 📊 Kolmogorov-Smirnov Test
* 🎯 Test Selection Guide

---

# 🧠 Hypothesis Testing Basics

## What is Hypothesis Testing?

A statistical method used to determine whether a claim about data is likely true.

### Null Hypothesis (H₀)

No effect, difference, or relationship exists.

### Alternative Hypothesis (H₁)

An effect, difference, or relationship exists.

### Example

H₀: New website design does not increase sales.

H₁: New website design increases sales.

### Decision Rule

| p-value | Decision          |
| ------- | ----------------- |
| < 0.05  | Reject H₀         |
| ≥ 0.05  | Fail to Reject H₀ |

---

# 📈 1. Z-Test

## 🎯 Purpose

Compare sample mean with population mean.

## 🤔 Why Use It?

When population standard deviation is known and sample size is large.

## ✅ When to Use

* Sample Size > 30
* Population σ known
* Data approximately normal

## 🧮 Formula

```text
Z = (x̄ - μ) / (σ / √n)
```

## 📌 Parameters

| Symbol | Meaning            |
| ------ | ------------------ |
| x̄     | Sample Mean        |
| μ      | Population Mean    |
| σ      | Population Std Dev |
| n      | Sample Size        |

## 💼 Business Example

A delivery company claims average delivery time is 30 minutes.

You collect 100 deliveries and find average = 28 minutes.

Use Z-Test to verify the claim.

---

# 📊 2. One Sample T-Test

## 🎯 Purpose

Compare a sample mean against a known value.

## 🤔 Why Use It?

Population standard deviation is unknown.

## ✅ When to Use

* Small sample size
* Unknown population variance
* Continuous numerical data

## 🧮 Formula

```text
t = (x̄ - μ) / (s / √n)
```

## 💼 Example

Compare average employee salary with industry average salary.

---

# ⚖️ 3. Independent T-Test

## 🎯 Purpose

Compare means of two independent groups.

## 🤔 Why Use It?

Determine whether two groups are statistically different.

## ✅ When to Use

* Two separate groups
* Numerical outcome variable

## 💼 Examples

* Male vs Female Salary
* Product A vs Product B Sales
* Online vs Offline Revenue

## 📌 Hypothesis

```text
H₀: Mean₁ = Mean₂
H₁: Mean₁ ≠ Mean₂
```

---

# 🔄 4. Paired T-Test

## 🎯 Purpose

Compare the same group before and after an event.

## 🤔 Why Use It?

Measures improvement or change.

## ✅ When to Use

* Same participants measured twice
* Before vs After scenarios

## 💼 Examples

* Before Training vs After Training
* Weight Before Diet vs After Diet
* Sales Before Campaign vs After Campaign

---

# 📉 5. ANOVA (Analysis of Variance)

## 🎯 Purpose

Compare means of 3 or more groups.

## 🤔 Why Use It?

Running multiple T-Tests increases error rates.

ANOVA handles all groups simultaneously.

## ✅ When to Use

Three or more groups.

## 🧮 Formula

```text
F = MS(Between) / MS(Within)
```

## 💼 Examples

Compare sales among:

* Pune
* Mumbai
* Delhi
* Bangalore

## 📌 Hypothesis

```text
H₀: All Means Equal

H₁: At Least One Mean Differs
```

---

# 🗂️ 6. Chi-Square Test

## 🎯 Purpose

Check relationship between categorical variables.

## 🤔 Why Use It?

Determine if categories are related.

## ✅ When to Use

Both variables are categorical.

## 🧮 Formula

```text
χ² = Σ((O - E)² / E)
```

## 💼 Examples

* Gender vs Product Choice
* Education vs Employment
* Device Type vs Purchase

## 📌 Output

If p-value < 0.05

→ Variables are associated.

---

# 🔗 7. Correlation Analysis

## 🎯 Purpose

Measure relationship strength.

## 🤔 Why Use It?

Understand how variables move together.

## ✅ When to Use

Two numerical variables.

## 🧮 Formula

```text
r = Cov(X,Y) / (σx × σy)
```

## 📌 Interpretation

| r Value | Meaning          |
| ------- | ---------------- |
| +1      | Perfect Positive |
| +0.8    | Strong Positive  |
| 0       | No Relationship  |
| -0.8    | Strong Negative  |
| -1      | Perfect Negative |

## 💼 Examples

* Ad Spend vs Revenue
* Study Hours vs Score
* Temperature vs Electricity Usage

---

# 📈 8. Linear Regression

## 🎯 Purpose

Predict future values.

## 🤔 Why Use It?

Find impact of one variable on another.

## ✅ When to Use

Prediction problems.

## 🧮 Formula

```text
Y = β₀ + β₁X + ε
```

## 💼 Examples

Predict:

* House Price
* Sales Revenue
* Customer Churn
* Demand Forecasting

## 📌 Key Metrics

* R² Score
* RMSE
* MAE
* Adjusted R²

---

# 🧪 9. A/B Testing

## 🎯 Purpose

Compare two versions.

## 🤔 Why Use It?

Identify which version performs better.

## ✅ When to Use

Product or marketing experiments.

## 💼 Examples

Version A:

Old Landing Page

Version B:

New Landing Page

Measure:

* Conversion Rate
* CTR
* Revenue
* Sign-Ups

## 📌 Decision

```text
p-value < 0.05

Winner Found
```

---

# 📋 10. Mann-Whitney U Test

## 🎯 Purpose

Non-parametric Independent T-Test.

## 🤔 Why Use It?

Data is not normally distributed.

## ✅ When to Use

Two independent groups with skewed data.

## 💼 Example

Compare customer ratings between two products.

---

# 📋 11. Wilcoxon Signed-Rank Test

## 🎯 Purpose

Non-parametric Paired T-Test.

## 🤔 Why Use It?

Before/after data without normal distribution.

## 💼 Example

Customer satisfaction before and after service improvement.

---

# 📋 12. Kruskal-Wallis Test

## 🎯 Purpose

Non-parametric ANOVA.

## 🤔 Why Use It?

Compare 3+ groups when normality assumption fails.

## 💼 Example

Compare ratings across 4 products.

---

# 📐 13. Shapiro-Wilk Test

## 🎯 Purpose

Check normality of data.

## 🤔 Why Use It?

Many tests require normal distribution.

## 📌 Hypothesis

```text
H₀: Data is Normal

H₁: Data is Not Normal
```

## 💼 Example

Before running T-Test or ANOVA.

---

# 📏 14. Levene's Test

## 🎯 Purpose

Check equal variance.

## 🤔 Why Use It?

T-Test and ANOVA assume equal variance.

## 📌 Hypothesis

```text
H₀: Variances Equal

H₁: Variances Different
```

## 💼 Example

Verify assumptions before ANOVA.

---

# 📊 15. Kolmogorov-Smirnov (K-S) Test

## 🎯 Purpose

Compare sample distribution with reference distribution.

## 🤔 Why Use It?

Determine whether data follows a specific distribution.

## 💼 Example

Check if customer transactions follow normal distribution.

---

# 🎯 Which Test Should I Use?

| Situation                       | Test               |
| ------------------------------- | ------------------ |
| Compare Mean vs Population Mean | One Sample T-Test  |
| Compare 2 Independent Groups    | Independent T-Test |
| Compare Before vs After         | Paired T-Test      |
| Compare 3+ Groups               | ANOVA              |
| Category vs Category            | Chi-Square         |
| Relationship Strength           | Correlation        |
| Prediction                      | Regression         |
| Website Experiment              | A/B Testing        |
| Non-Normal 2 Groups             | Mann-Whitney U     |
| Non-Normal Before/After         | Wilcoxon           |
| Non-Normal 3+ Groups            | Kruskal-Wallis     |
| Check Normality                 | Shapiro-Wilk       |
| Check Equal Variance            | Levene's           |

---

# 🚀 Interview Memory Trick

```text
1 Group  → One Sample T-Test

2 Groups → Independent T-Test

3+ Groups → ANOVA

Category vs Category → Chi-Square

Relationship → Correlation

Prediction → Regression

Experiment → A/B Testing

Normality → Shapiro-Wilk

Variance → Levene's
```

---

# ⭐ Most Important Tests for Data Analysts

✅ T-Test

✅ ANOVA

✅ Chi-Square

✅ Correlation

✅ Regression

✅ A/B Testing

✅ Shapiro-Wilk

✅ Mann-Whitney U

These cover approximately 90% of real-world analytics projects, dashboards, business reporting, experimentation, and data science workflows.
