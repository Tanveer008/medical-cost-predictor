\# 📊 Medical Cost Analytics \& Predictive Modeling Pipeline



\[!\[Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)

\[!\[Framework](https://img.shields.io/badge/Methodology-Biostatistics%20%26%20ML-orange.svg)]()

\[!\[License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)



An end-to-end statistical inference and predictive modeling pipeline designed to evaluate the demographic, lifestyle, and geographic factors that dictate individual medical insurance costs. This repository blends classical hypothesis testing (t-tests, ANOVA) with optimized linear regression diagnostics to expose the real-world financial consequences of public health variables over 1,300+ patient observations.



\---



\## 📈 Executive Summary \& Key Results

\* \*\*Statistical Inference Output:\*\* Successfully rejected the null hypothesis for lifestyle choice impact ($p = 5.89 \\times 10^{-103}$) and geographic regional bias ($p = 0.0309$), confirming that smoking status and location introduce mathematically proven variances to premium charges.

\* \*\*Model Predictive Strength:\*\* Achieved an \*\*R-squared ($R^2$) Score of 0.7836\*\*, meaning this baseline regression setup accounts for over \*\*78.36%\*\* of the global variance in healthcare pricing.

\* \*\*Global Error Threshold:\*\* Maintained a Root Mean Squared Error (RMSE) baseline of \*\*$5,796.28\*\*.



\---



\## 📊 Comprehensive Statistical Foundations



\### 1. Two-Sample Independent t-test (Lifestyle Analysis)

\* \*\*Objective:\*\* Determine if smokers face a statistically disparate tier of insurance costs compared to non-smokers.

\* \*\*Results:\*\* $t\\text{-statistic} = 32.7519$, $p\\text{-value} = 5.8894 \\times 10^{-103}$

\* \*\*Inference:\*\* The near-zero p-value forces the rejection of the null hypothesis ($H\_0$). Smoking habits introduce an extreme, isolated structural shift to pricing distributions.



\### 2. One-Way ANOVA (Geographic Analysis)

\* \*\*Objective:\*\* Determine if geographic location clusters (`region`) introduce continuous price variations.

\* \*\*Results:\*\* $F\\text{-statistic} = 2.9696$, $p\\text{-value} = 0.0309$

\* \*\*Inference:\*\* Rejected the null hypothesis at the $\\alpha = 0.05$ threshold. Regional location acts as a statistically significant component in corporate premium scaling models.



\---



\## 🛠️ Model Performance \& Feature Impact Matrix



\### Regression Metrics

\* \*\*R-squared ($R^2$):\*\* 0.7836

\* \*\*Root Mean Squared Error (RMSE):\*\* $5,796.28



\### Feature Impact Weights Table

The coefficient weights below outline the exact dollar-amount shift in annual charges corresponding to a single-unit change in each variable:



```text

&#x20;         Feature   Coefficient

&#x20;      smoker\_yes  23,651.128856

&#x20;        children     425.278784

&#x20;             bmi     337.092552

&#x20;             age     256.975706

&#x20;        sex\_male     -18.591692

&#x20;region\_northwest    -370.677326

&#x20;region\_southeast    -657.864297

&#x20;region\_southwest    -809.799354

