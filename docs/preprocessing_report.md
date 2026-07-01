# Data Preprocessing and Feature Engineering Report

## Project Title
Data Preprocessing and Feature Engineering using the Titanic Dataset

## Objective
The objective of this task is to preprocess the Titanic dataset by handling missing values, encoding categorical variables, scaling numerical features, engineering new features, splitting the dataset into training and testing sets, and exporting the cleaned dataset for further machine learning tasks.

---

# Step 1: Dataset Loading and Exploratory Data Analysis (EDA)

The Titanic dataset (`train.csv`) was loaded using the Pandas library. An initial Exploratory Data Analysis (EDA) was performed to understand the structure and quality of the dataset.

The following analyses were carried out:

- Displayed the first few rows of the dataset.
- Checked the dataset dimensions.
- Examined data types of all columns.
- Identified missing values.
- Generated descriptive statistics.
- Detected outliers using box plots for numerical features such as Age and Fare.

---

# Step 2: Missing Value Handling

Missing values were handled using suitable imputation techniques.

- **Age:** Missing values were replaced using **Mean Imputation** because Age is a numerical feature.
- **Embarked:** Missing values were replaced using **Mode Imputation** because it is a categorical feature.
- **Cabin:** The Cabin column contained a large number of missing values and was removed from the dataset since it contributes little useful information.

This preprocessing step ensured that the dataset contained no significant missing values before model training.

---

# Step 3: Categorical Encoding

Categorical variables were transformed into numerical values suitable for machine learning algorithms.

### One-Hot Encoding

The following nominal categorical columns were encoded using One-Hot Encoding:

- Sex
- Embarked

The parameter `drop_first=True` was used to remove one dummy variable from each encoded feature, preventing the **Dummy Variable Trap**.

### Label Encoding

The Titanic dataset does not contain any naturally ordinal categorical columns. Therefore, Label Encoding was demonstrated only for educational purposes. One-Hot Encoding remains the preferred technique for nominal features in this dataset.

---

# Step 4: Feature Scaling and Normalization

Two scaling techniques were implemented on the numerical features:

- Age
- Fare

### StandardScaler

StandardScaler transforms the data by converting each feature to have:

- Mean = 0
- Standard Deviation = 1

This scaler is effective when features contain different ranges and outliers.

### MinMaxScaler

MinMaxScaler transforms numerical values into a range between 0 and 1.

Although useful for neural networks and distance-based algorithms, it is more sensitive to outliers.

### Comparison

Distribution plots were generated before and after applying both scaling methods.

After comparison, **StandardScaler** was selected as the more appropriate scaler because the Fare feature contains several outliers.

---

# Step 5: Feature Engineering

Two new features were created to improve the predictive capability of the dataset.

### FamilySize

A new feature named **FamilySize** was created as:

FamilySize = SibSp + Parch + 1

This feature represents the total number of family members traveling together.

### IsAlone

Another feature named **IsAlone** was created.

- Value = 1 if the passenger was traveling alone.
- Value = 0 otherwise.

These engineered features provide additional information that may improve machine learning model performance.

---

# Step 6: Train-Test Split

The dataset was divided into:

- Training Set (80%)
- Testing Set (20%)

using Scikit-learn's `train_test_split()` function.

To prevent **data leakage**, scaling parameters were learned only from the training data using `fit_transform()`, while the testing data was transformed using `transform()`.

---

# Step 7: Exporting the Cleaned Dataset

After completing preprocessing and feature engineering, the final cleaned dataset was exported as:

```
Data/final_cleaned_dataset.csv
```

The exported dataset is ready for machine learning model development and evaluation.

---

# Libraries Used

The following Python libraries were used:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Conclusion

The Titanic dataset was successfully preprocessed by handling missing values, encoding categorical variables, scaling numerical features, engineering additional features, and splitting the dataset into training and testing sets.

Among the two scaling techniques, **StandardScaler** was determined to be more suitable because it handles features with varying ranges and outliers more effectively than MinMaxScaler.

The final cleaned dataset was exported successfully and is ready for further machine learning tasks such as classification and predictive modeling.