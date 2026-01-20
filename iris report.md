# Iris Dataset – Exploratory Data Analysis (EDA) Report

## Dataset Overview
The Iris dataset is a classic machine learning dataset containing measurements of iris flowers.
It consists of **150 samples** with **4 numerical features** and **1 categorical target variable** (species).

### Features
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Species (Target)

---

## Data Cleaning
- Column names were standardized (lowercase, underscores).
- No missing values were found.
- Dataset was ready for analysis without imputation.

---

## Exploratory Analysis

### 1. Distribution of Numerical Features
- Histograms show that petal-related features have clearer separations.
- Sepal features show overlap between species.

### 2. Species Count (Categorical Analysis)
- Each species has an equal number of samples.
- Dataset is perfectly balanced.

### 3. Boxplots (Outlier Detection)
- Minor outliers are present in sepal width.
- Petal features show clean separation with fewer outliers.

### 4. Pair Plot
- Setosa species is clearly separable from others.
- Versicolor and Virginica show some overlap.

### 5. Correlation Heatmap
- Strong positive correlation between:
  - Petal Length & Petal Width
- Sepal features show weaker correlations.

---

## Important Features for Prediction
- **Petal Length**
- **Petal Width**

These features provide the strongest separation between species.

---

## Key Insights
- Petal features are the most informative.
- Dataset is clean and balanced.
- Ideal dataset for classification algorithms like Logistic Regression, KNN, and SVM.

---

## Conclusion
The Iris dataset is well-structured and highly suitable for supervised learning tasks.  
Petal measurements play a crucial role in species classification.
