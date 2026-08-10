# Iris Clustering Analysis

## Overview

This project applies unsupervised machine learning techniques to the Iris dataset using K-Means and Hierarchical Clustering.

The objective is to identify natural groups within the Iris dataset without using the species labels during clustering.

## Dataset

The Iris dataset is obtained from Scikit-learn.

- Number of samples: 150
- Number of features: 4
- Features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width

## Preprocessing

The following preprocessing steps were performed:

- Loaded the Iris dataset from Scikit-learn
- Removed the species column
- Standardized the features using StandardScaler

## Algorithms Used

### K-Means Clustering

K-Means divides the data into a predefined number of clusters by assigning observations to the nearest cluster centroid.

### Hierarchical Clustering

Hierarchical clustering groups similar observations by progressively combining clusters based on their distances.

## Visualization

The clusters were visualized using scatter plots based on the scaled Iris features.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Conclusion

K-Means and Hierarchical Clustering were applied to identify natural groupings in the Iris dataset. Both methods successfully separated the observations into meaningful clusters based on their feature similarities.
