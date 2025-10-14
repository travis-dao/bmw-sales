# BMW Worldwide Sales Classification Model (2014–2024)

## Overview
This project develops a **machine learning classification model** that predicts BMW sales performance categories for the years **2014 to 2024**, using historical worldwide sales data.  
The goal is to classify sales performance (e.g., *Low*, *High*) rather than forecast exact numbers — enabling quick insights into how BMW’s sales are performing across regions and years.

---

## Dataset

**Source:** [BMW Worldwide Sales Records (2010–2024)](https://www.kaggle.com/datasets/ahmadrazakashif/bmw-worldwide-sales-records-20102024/data) by *ahmadrazakashif* on Kaggle

---

## Features and Target

### Features (Inputs)
- `Model` - Categorical
- `Year` - Numerical
- `Region` - Categorical
- `Color` - Categorical
- `Fuel_Type` - Categorical
- `Transmission` - Categorical
- `Engine_Size_L` - Numerical
- `Mileage_KM` - Numerical
- `Price_USD` - Numerical
- `Sales_Volume` - Numerical

### Target (Output)
- `Sales_Classification` - Categorical

---

## Data Preprocessing
Steps used:
1. Filter data for years **2014–2024**
2. Handle missing values (drop or impute)
3. Encode categorical variables (one-hot for features and label encoding for target)
4. Split data into training/testing sets (80/20)

---

## Model and Evaluation
**Model:**
- Logistic Regression

**Metrics:**
- Accuracy = 99.83%