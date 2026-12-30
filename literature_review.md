# Literature Review: Iris Flower Classification

## 1. Fisher (1936) – The Use of Multiple Measurements in Taxonomic Problems

Fisher applied discriminant analysis to distinguish iris species using physical flower measurements. His research demonstrated that combining multiple measurements could help differentiate plant species. This study provides the historical foundation for our iris classification experiment.

Source: https://doi.org/10.1111/j.1469-1809.1936.tb02137.x

## 2. UCI Machine Learning Repository – Iris Dataset

The Iris dataset contains 150 samples from three flower species, with four numerical features representing sepal and petal measurements. The dataset has balanced classes and no missing values, although two of the species are more difficult to distinguish from each other. These characteristics make it suitable for comparing classification models.

Source: https://archive.ics.uci.edu/dataset/53/iris

## 3. Scikit-learn – Nearest Neighbors Classification

This example demonstrates how the K-Nearest Neighbors algorithm can classify iris flowers based on similarities between their measurements. It also illustrates the use of feature scaling when applying distance-based classification. This approach supports the selection of KNN as one of the models in our experiment.

Source: https://scikit-learn.org/stable/auto_examples/neighbors/plot_classification.html

## 4. Scikit-learn – Multinomial Logistic Regression

This example illustrates how Logistic Regression can be applied to multiclass classification using the Iris dataset. It compares multinomial and one-vs-rest approaches through their decision boundaries. This source supports the selection of Logistic Regression as a second model for comparison with KNN.

Source: https://scikit-learn.org/stable/auto_examples/linear_model/plot_logistic_multinomial.html
