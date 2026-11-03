Welcome to the c3d3-2026 wiki!

This is where I will put in all my notes from week 2 of the C3D3 Bootcamp


# Distributions

## Discrete Distributions

1. Bernoulli
2. binomial
3. Poisson
4. Negative binomial

### Central Limit Theorem 

# Plotting in Base R

### Boxplots

```
#Multiple vectors

alpha <- rnorm(10)
beta <- rnorm(100)
gamma <- rnorm(200, mean = 1, sd = 2)
boxplot(alpha, beta, gamma)

```

### Histograms


### Heatmaps

### Scatterplots


# Confidence Intervals

# Statistical Testing

## Parametric (Gaussian Distribution)

## Nonparametric


# Wilcoxon rank sum test
* compare test results between two groups, rank merged data, compare sum of ranks between groups
* sums are approx normal by CLT
* use wilcox.test (similar to t.test)


##Testing advice
- for large groups >50, t-test or wilcoxon test should be similar
- for intermediate groups between 10 -49, try both and compare
- for small groups <10, use wilcoxon test

# Generalized Linear Models


# Survival Analysis
### 
### Log Rank Test
### Cox Proportional Hazards model

