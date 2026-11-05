# Types of Learning

* **Supervised** - has an outcome for every case. Classification predicts a categorical outcome, and regression a numeric one. Most of these chapters address supervised learning

* **Semi-supervised learning** - has an outcome for some cases and uses the features of all cases.

* **Unsupervised learning** - has no outcome. Clustering groups similar cases ([Chapter 45](https://ssc.ucsf.edu/c3ds/ml-clustering.html)), often as part of exploratory analysis. Decomposition represents the cases with fewer variables ([Chapter 43](https://ssc.ucsf.edu/c3ds/ml-decomposition.html)), often as part of preprocessing.

* **Self-supervised learning** -  takes the target from the input itself, for example by hiding part of it and predicting the hidden part. (How LLMs work)
* **Reinforcement learning** - learns a policy, a rule for choosing actions, from rewards received over time.

**Clustering:** part of exploratory data analysis, first look at structure in the data

**Decomposition:** part of preprocessing, the prep of data for modeling


# Supervised learning

### maps from features to outcomes:  y = f(X)

1. features (inputs for each case: demographics, clin data, imaging) --> 
2. Learned Mapping (algo trained on cases which both are observed) --> 
3. Outcome (what is predicted for each case, such as a dx)


## Two Reasons to Train a Model

* Predict an Outcome that is not yet observed. This requires good performance on new cases
* Learn about the World. Requires an interpretable model, and describes associations in the data, not causal effects

## Loss, Parameters, & Hyperparameters

* Loss: measures cost of an error, such as squared error (observed - predicted)^2
* Parameters: includes coefficients and split points; learned from data
* Hyperparameters: penalties, or depth of tree; set before fitting

* these all affect the training process, and therefore the model produced, but don't typically appear in the model itself
* ex: in GLMNET, the penalty /lambda changes the coefficients, but the model is a regular linear model.  (y = 12 + 2.4*age + 1.5*Male)


## Training error, test error, overfitting

* Training Error: avg loss on the cases used to fit the model
* Test Error: avg loss on held-out cases, which estimates error on new cases
* Flexibility/complexity: the range of functions a model can represent
* Underfitting: too little flexibility to capture the relationship, so both errors are high
* Overfitting: the model fits noise in the training cases, so training error is low, and test error is higher

## Bias, variance and irreducible error

refit on many training resamples and predict the same fixed test cases:
* bias: avg prediction across the resamples, minus the true value; systematic error
* Variance: spread of those predictions around their average; sensitivity to the training cases
* irreducible error: noise in the outcome. Cases with identical features can have different outcomes, so no model can remove it.


Penalized Linear Models

|                |  Penalty                |   Effect       |
|----------------|-------------------------|----------------|
| Ridge          | sum of squared coefficients| shrinks all coefficients, stabilizes correlated features|
| Lasso          | sum of absolute coefficients| sets some coefficents to zero, selecting feaures|
| Elastic Net    | a mix of both           | shrinks and selects|



## Decision Trees

* splits cases repeatedly, on one feature at a time, to separate the outcome
* each final group, a leaf, gives a prediction
* depth, the number of successive splits, controls flexibility
* easy to read, and unstable: a small change in the data can change the tree

## Random Forest

The average of many deep trees, grown independently
* random forests lower variance by averaging

1/B sigma 

Gradient boosting: a weighted sum of many shallow trees grown in sequence


# Clustering

* every algorithm returns clusters, even when the data have none
* stability: do similar clusters appear in resamples of the data
* external variables: do clusters differ
* 

# Day 1 - Implementation
## Decomposition

```
dat <- read("path/to/data.csv")
x <- dat[, !"subtype"]
dat_pca <- decomp(x, config - setup_PCA(k = 3L))
pcs <- transformed(dat_pca) # transformed() returns one row per case and one column per component

#draw scatterplot
draw_scatter(
  pcs[[1]], pcs[[2]],
  group = dat[["subtype"]],
  xlab = "PC1", ylab = "PC2"
)

get_metrics(pcs)

dat_ica <- decomp

# K-Means clustering
dat_km <- cluster(x, config = setup_KMeans(k = 3L))
table(clusters(dat_km), dat[["subtype"]])

draw_scatter(
  pcs[[1]], pcs[[2]],
  group = dat[["subtype"]],
  xlab = "PC1", ylab = "PC2"
)

```

[Hugging Face](https://huggingface.co/)
[RTEMIS](https://huggingface.co/rtemis)


# [Supervised Learning](https://amlr.rtemis.org/)

### Precision-Recall Curve VS ROC curve
* use precision-recall when positives re rare, andeach flagged case has a cost
* read it against the prevalence, the share of cases with the condition: uninformative scores give a flat line at the prevalence, not 0.5
* imbalance
* ROC (Receiver Operating Characteristic): A curve plotting true positive rate vs. false positive rate across all classification thresholds. The name originates from WWII radar signal detection. 
* AUC (Area Under the Curve): A single number summarizing the ROC curve. It represents the probability that the model ranks a randomly chosen positive example higher than a negative one

## Judging accuracy of model
1. Look at confusion matrix
2. Look at balanced vs imbalanced (looking at prevalence)

Same accuracy: 2 simulated classifiers, 10k cases each, reach 0.90 accuracy

## Which Error matters?

|Example | Priority| Why|
|--------|---------|----|
| screening with a confirmatory test | Sensitivity | False positive is resolved by the next test|
| serious condition, safe treatment | sensitivity| a missed case costs more than unneeded treatment|
| treatment with serious side effects | specificity | a false positive exposes patient to harm|
| Limited or expensive treatment | Top-k PPV| Capacity fixes how many can be treated: PPV among the k highest-risk cases|
| Both errors matter, classes unequal | Balanced Accuracy | weights the two classes equally at one threshold |
| No threshold chosen, comparing models | AUC | Summarizes the rankings across all threshold |


# Resampling
1. Holdout: one split, a single variable estimate
2. k-fold cross-validation: each case is tested exactly once
3. repeated subsampling: independent splits,  case can be tested often or never
4. bootstrap: drawn with replacement. Height shows how often a case was drawn
5. Grouped: related cases stay together, such as visits of one patient
6. Temporal: train on earlier cases, test on later cases


## Resampling Terms
* Fold: one of k equal parts of the cases; each serves once as the test set
* stratified: each resample keeps the outcome proportions of the full data
* with replacement: a case can be drwn more than once, as in the bootstrap
* development sample: all the cases available to build and assess a model

### Examples
1. outer resampling
2. inner resampling
3. refit and test

## Application samples
**Site-specific vs pooled model**

ex: model trained with data from one hospital, might not work as well at another hospital bc different population, etc
* train individual/local models for each hospital 
* pool all the data together and train larger model for overall population


## Is the model ready?
* what level of performance is good enough for use?
* does it perform equally well across subpopulations? often ot, and you need to know
* data and practice chagne: how often should a model be retrained?
* how do you decide that a newer model is better than the current one?

maybe have another model that decides which of the other models is better for a subpopulation

# Supervised Workflow Overview
1. data input - read in data: read()
2. Data check - summarizes types, issues, recommendations: check_data()
3. Visualize - create interactive graphics: draw()
4. train - tune and validate the supervised model: train()
5. present - describe results and generate visual evidence: present()
6. explain - explain model predictions: explain()
7. review and write up - generate methods to explain: review(); writeup()

```
mod <- train(
  dat_train,
  dat_test = dat_test,
  hyperparameters = setup_LightGBM(max_depth = tune_over(2:4), learning_rate = tune_over(0.001, 0.005, 0.01), feature_fraction = tune_over(.5, .9) # each feature multiplies the number of models: 3 * 3 * 2 +1
# LightGBM implementation features automatic tuning of the number of the trees through early stopping. Don't set a static max-depth, give model flexibility to have shallower or deeper trees as needed per dataset.
# tune_over() triggers a grid search: 3*5+1 = 16 models using 5-fold CV tuning default
  outer_resampling_config = setup_KFold()
  outdir = "path/to/outdir"
)


```
# Resources

[An Introduction to Statistical Learning](https://www.statlearning.com/)