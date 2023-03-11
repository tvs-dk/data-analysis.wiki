# Background
PCA (Principal Component Analysis) is a statistical method used to explain data with many variables
* If a dataset has only 2 variables, we can plot it on a x-y plot
* If it has 3 variables, we can plot it in a x-y-z plot.
* However, if there are 4 or more variables, we cannot plot it (unless we use PCA: [explained well in this YouTube video from StatsQuest](https://www.youtube.com/watch?v=FgakZw6K1QQ&ab_channel=StatQuestwithJoshStarmer))

Therefore PCA is used to transform a dataset with a large number of variables into a dataset with fewer variables while preserving the majority of the original information. The transformed variables, called principal components, are linear combinations of the original variables.

Check this out too: 
* https://www.youtube.com/watch?v=awr2QG2u0u8&ab_channel=JMPStatisticalDiscovery
* https://www.youtube.com/watch?v=AusomG4VO5M&ab_channel=AlisonStyring

# Steps of PCA
## 1. Data preprocessing: 
Standardize the data so that all variables have a mean of 0 and a standard deviation of 1. This step is important to ensure that variables with larger values do not dominate the analysis.

## 2. Compute the covariance matrix: 
Calculate the covariance matrix of the standardized data. The covariance matrix shows the relationship between all pairs of variables in the dataset.

## 3. Calculate the eigenvectors and eigenvalues of the covariance matrix: 
Eigenvectors are the directions in which the data varies the most, while eigenvalues represent the amount of variance explained by each eigenvector. The eigenvectors and eigenvalues are calculated using a matrix decomposition technique called Singular Value Decomposition (SVD).

## 4. Choose the number of principal components: 
Select the number of principal components to retain based on the amount of variance explained by each principal component. Generally, a cumulative variance of 70-80% is considered sufficient.

## 5. Project the data onto the new feature space: 
Multiply the standardized data by the selected eigenvectors to obtain the transformed data in the new feature space. This new dataset will have fewer variables than the original dataset.

## 6. Interpret the results: 
Analyze the principal components to understand the underlying patterns in the data. Each principal component represents a different combination of the original variables. The first principal component explains the most variance in the data and subsequent components explain decreasing amounts of variance.
