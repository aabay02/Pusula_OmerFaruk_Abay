# Pusula_Omer_Faruk_Abay

**Name:** Ömer Faruk Abay  
**Email:** oabayy@hotmail.com  
**Date:** September 2025

## 🏥 Physical Medicine & Rehabilitation Data Analysis

This repository contains a comprehensive data science case study for predicting treatment duration (`TedaviSuresi`) in physical medicine and rehabilitation using advanced machine learning techniques.

## 📊 Project Overview

The goal of this project is to analyze medical rehabilitation data and build a predictive model for treatment duration. The analysis includes:

- **Comprehensive EDA** with medical domain expertise
- **Advanced feature engineering** including medical complexity scoring
- **Multiple encoding strategies** (target, ordinal, frequency, one-hot)
- **Ensemble feature selection** using 3 different methods
- **Model-ready dataset** with 8 optimized features

## 🗂️ Repository Structure

```
Pusula_Omer_Faruk_Abay/
├── data/
│   ├── Talent_Academy_Case_DT_2025.xlsx    # Original dataset
│   └── model_ready_data_20250905_1404.csv  # Processed dataset for modeling
├── notebooks/
│   └── Pusula_Case_Study_Omer_Faruk_Abay.ipynb     # Main analysis notebook
├── analysis_summary.md                      # Summary of findings
├── Case_study.md                           # Original case study requirements
└── README.md                               # This file
```

## 🚀 How to Run the Code

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### Running the Analysis
1. Clone this repository
2. Install required packages
3. Open `notebooks/Pusula_Case_Study_Omer_Faruk_Abay.ipynb` in Jupyter
4. Run all cells sequentially

### Using the Model-Ready Data
```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestRegressor

# Load processed data
df = pd.read_csv('data/model_ready_data_20250905_1404.csv')
X = df.drop('target_numeric', axis=1)
y = df['target_numeric']

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train model
model = RandomForestRegressor(random_state=42)
model.fit(X_train, y_train)
```

## 📈 Key Results

- **Dataset:** 2,235 treatment records from 404 unique patients
- **Final Features:** 8 high-quality features selected using ensemble methods
- **Data Quality:** Zero missing values, all features properly encoded
- **Target Range:** 1-37 treatment sessions (mean: 14.6)

### Selected Features:
1. `Tanilar_target_encoded` - Diagnosis information with target encoding
2. `Yas` - Patient age
3. `treatment_intensity_category_ordinal` - Treatment intensity level
4. `gender_dept_combo_frequency` - Gender-department combination frequency
5. `Bolum_target_encoded` - Department with target encoding
6. `TedaviAdi_target_encoded` - Treatment type with target encoding
7. `treatment_intensity` - Continuous treatment intensity score
8. `dept_tier_ordinal` - Department tier (complexity level)

## 🏥 Medical Domain Insights

- **Medical Complexity Scoring:** Created composite scores based on chronic diseases and allergies
- **Patient Journey Analysis:** Identified treatment patterns across multiple episodes
- **Domain-Specific Processing:** Handled medical terminology and multi-value fields appropriately
- **Missing Data Interpretation:** Applied medical context to understand missing values

## 🔍 Technical Highlights

- **Advanced Feature Engineering:** 11 new features created from domain knowledge
- **Multiple Encoding Strategies:** Applied 4 different encoding methods based on feature characteristics
- **Ensemble Feature Selection:** Combined correlation, mutual information, and random forest importance
- **Medical Data Preprocessing:** Specialized handling of allergies, chronic diseases, and treatment codes

## 📋 Analysis Summary

The analysis demonstrates advanced data science techniques applied to medical data, resulting in a clean, model-ready dataset with strong predictive features. The approach balances statistical rigor with medical domain expertise to create meaningful features for treatment duration prediction.

## 🎯 Business Impact

This analysis provides insights for:
- **Treatment Planning:** Predicting optimal session counts
- **Resource Allocation:** Understanding department and treatment complexity
- **Patient Management:** Identifying high-complexity cases requiring specialized attention

---

*This project was completed as part of the Pusula Data Science Case Study.*
