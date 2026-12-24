# Statistics for Data Analysts

## Purpose
Statistics helps describe data, quantify variation and reason under uncertainty. It does not automatically prove why an outcome happened.

## Data types
- Categorical: nominal (region) and ordinal (satisfaction rating).
- Numerical: discrete counts and continuous measurements.
- Identify the unit of observation and population before calculating summaries.

## Descriptive statistics
- Mean: arithmetic average; sensitive to extreme values.
- Median: middle ordered value; often useful for skewed income or transaction values.
- Mode: most frequent value/category.
- Range: maximum − minimum.
- Variance and standard deviation: measures of spread around the mean.
- Quartiles and percentiles: position within a distribution.
- IQR = Q3 − Q1; a common exploratory flag for potential outliers is below Q1 − 1.5×IQR or above Q3 + 1.5×IQR. Investigate rather than automatically delete.

## Probability and distributions
Understand events, conditional probability, independence, expected value and common distributions (Bernoulli, binomial, normal and Poisson). A normal model is an assumption to assess, not a default truth.

## Sampling and inference
A sample is used to learn about a population. Watch for selection bias, non-response, survivorship bias, small samples and non-independent observations. A confidence interval describes uncertainty in an estimate under the method's assumptions.

Hypothesis testing: define null and alternative hypotheses, choose a suitable test, check assumptions, select a significance level before analysis, calculate the statistic/p-value and interpret effect size and practical importance. A p-value is not the probability that the null hypothesis is true.

## Relationships and prediction
- Correlation measures association, not causation.
- Confounding variables can create misleading relationships.
- Regression estimates relationships under assumptions; inspect residuals and avoid extrapolating blindly.
- Separate training and test data when evaluating predictive models.

## Example interpretation
If average order value rises, investigate whether the number of orders, product mix, discounts, customer mix or a few unusually large orders changed. Do not claim a successful pricing strategy caused the increase without an appropriate design.

## Practice
For a retail dataset, calculate mean, median, quartiles and standard deviation for order values; plot the distribution; investigate outliers; compare groups with sample sizes; write conclusions with uncertainty and limitations.
