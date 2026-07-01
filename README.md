# Titanic Feature Engineering Project

## 📌 Project Overview
This project demonstrates a complete feature engineering pipeline using the Titanic dataset. It includes data cleaning, encoding, feature creation, scaling, and visualization.

---

## 📂 Dataset Source
- Kaggle Titanic Dataset

---

## ⚙️ Workflow Steps

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value Handling
4. Outlier Detection
5. Categorical Encoding
6. Feature Engineering
7. Feature Scaling
8. Train-Test Split
9. Saving Processed Dataset

---

## 📊 Techniques Used

- Label Encoding
- One-Hot Encoding
- StandardScaler
- MinMaxScaler
- Feature Engineering (FamilySize, IsAlone)

---

## 📈 Visualizations

- Age distribution before and after scaling
- Fare distribution before and after scaling
- Boxplots for outlier detection

---

## 📁 Output

- Cleaned dataset saved in `/data/final_cleaned_dataset.csv`

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook



---

# 📓 2. JUPYTER NOTEBOOK (feature_engineering.ipynb)

### Must include:
✔ All your pipeline code  
✔ Section headers (like your script)  
✔ Markdown explanations between steps  
✔ Plots (before/after scaling)  
✔ Clean outputs  

### IMPORTANT RULE:
👉 Do NOT dump code only  
👉 Add explanations like:

```md
### Step: Handling Missing Values
We replace missing values using mean and mode to maintain data consistency.