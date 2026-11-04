# Types of Learning

* **Supervised** - has an outcome for every case. Classification predicts a categorical outcome, and regression a numeric one. Most of these chapters address supervised learning

* **Semi-supervised learning** - has an outcome for some cases and uses the features of all cases.

* **Unsupervised learning** - has no outcome. Clustering groups similar cases ([Chapter 45](https://ssc.ucsf.edu/c3ds/ml-clustering.html)), often as part of exploratory analysis. Decomposition represents the cases with fewer variables ([Chapter 43](https://ssc.ucsf.edu/c3ds/ml-decomposition.html)), often as part of preprocessing.

* **Self-supervised learning** -  takes the target from the input itself, for example by hiding part of it and predicting the hidden part.
* **Reinforcement learning** - learns a policy, a rule for choosing actions, from rewards received over time.

**Clustering:** part of exploratory data analysis, first look at structure in the data

**Decomposition:** part of preprocessing, the prep of data for modeling


# Supervised learning

### maps from features to outcomes:  y = f(X)

1. features (inputs for each case: demographics, clin data, imaging) --> 
2. Learned Mapping (algo trained on cases which both are observed) --> 
3. Outcome (what is predicted for each case, such as a dx)
