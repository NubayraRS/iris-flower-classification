# Research Methodology: Iris Flower Classification

## 1. Refined Research Question

How effectively can K-Nearest Neighbors (KNN) and Logistic Regression classify iris flowers into different species based on their physical measurements, and which model performs better?

## 2. Dataset Description

The Iris dataset is obtained from the UCI Machine Learning Repository.

- Dataset size: 150 samples
- Number of input features: 4
- Input features:
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
- Target variable: Iris species
- Target classes: Iris Setosa, Iris Versicolor, and Iris Virginica
- Class distribution: 50 samples per species

### Dataset Limitations

The dataset is relatively small and contains only three flower species. Some measurements overlap between Iris Versicolor and Iris Virginica, making their classification more challenging. Therefore, the findings may not generalize to other flower species or larger datasets.

Source: https://archive.ics.uci.edu/dataset/53/iris

## 3. Data Cleaning Plan

- Inspect the dataset structure and data types.
- Check for missing values.
- Check for duplicate records and remove exact duplicates if found.
- Verify the consistency of numerical features and target labels.
- Check the class distribution after cleaning.

## 4. Feature Engineering Plan

- Use all four numerical features as input variables.
- Encode the target labels into numerical values.
- Split the dataset into 80% training data and 20% testing data using stratified sampling and a fixed random state of 42.
- Apply StandardScaler to standardize the numerical features.
- Fit the scaler only on the training data and use it to transform the testing data to prevent data leakage.

## 5. Model Selection Strategy

### K-Nearest Neighbors (KNN)

KNN will be used with five nearest neighbors (k=5). It is suitable for this dataset because it classifies samples based on similarities between their numerical measurements.

### Logistic Regression

Logistic Regression will be used as the second classification model because it is computationally efficient, interpretable, and suitable for multiclass classification.

Both models will be trained and evaluated using the same training and testing datasets to ensure a fair comparison.

## 6. Evaluation Metrics

The following metrics will be used to evaluate both models:

- Accuracy: Measures the proportion of correctly classified samples.
- Precision (Macro): Measures the average reliability of positive predictions across all classes.
- Recall (Macro): Measures the average ability to identify actual samples from each class.
- F1-score (Macro): Measures the balance between precision and recall across all classes.
- Confusion Matrix: Shows correct and incorrect predictions for each flower species.

Accuracy will be the primary evaluation metric because the original dataset has balanced classes. Macro-averaged precision, recall, and F1-score will provide additional insights into model performance while giving equal importance to each class.

## 7. Reproducibility

A fixed random state of 42 will be used for the dataset split. All preprocessing, model training, evaluation results, and findings will be documented in experiment.ipynb to ensure transparency and reproducibility.
