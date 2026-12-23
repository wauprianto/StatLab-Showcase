# Case study: Comparing two independent groups

This is a manually calculated, synthetic educational example rather than a screenshot or live product result.

## Research question
Do the population means of two independent groups differ?

- A: 4, 5, 6, 7, 8
- B: 5, 6, 7, 8, 9
- Significance level: 0.05

## Method
Use a two-sided Welch t-test for independent groups. The null hypothesis is equal population means. Check independence, measurement meaning, sample distributions, and notable outliers; with only five observations per group, assumptions cannot be established convincingly from plots alone.

## Illustrative calculation

| Quantity | Value |
| --- | ---: |
| Mean of A | 6 |
| Mean of B | 7 |
| Mean difference (A - B) | -1 |
| Standard error of difference | 1 |
| t statistic | -1.00 |
| Degrees of freedom | 8 |
| Two-sided p value | 0.347 |
| Approximate 95% confidence interval | [-3.31, 1.31] |

The result does not reject the null hypothesis at 0.05. The interval contains zero and a range of potentially important differences; failure to reject is not proof of equivalence.

[Return to StatLab showcase](README.md)
