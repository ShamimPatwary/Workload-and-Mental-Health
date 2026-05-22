# Modeling the Relationship Between Workload and Mental Health in University Students

A data science and statistical analysis project exploring how academic workload, sleep patterns, stress, and exhaustion affect the mental health of university students using regression modeling techniques.

---

## 📌 Project Overview

Mental health challenges among university students are becoming increasingly significant due to academic pressure, deadlines, workload, poor sleep habits, and lifestyle imbalance.

This project analyzes survey data collected from university students to model the relationship between:

- Academic workload
- Stress & anxiety
- Sleep quality
- Mental exhaustion
- Deadline pressure
- Study habits

Using statistical analysis and regression modeling, the project identifies the major predictors of student stress and anxiety.

---

## 🎯 Objectives

- Analyze how workload affects student mental health
- Identify the strongest predictors of stress and anxiety
- Explore relationships between sleep, study habits, and exhaustion
- Apply Simple and Multiple Linear Regression models
- Validate statistical assumptions using diagnostic analysis

---

## 🧠 Key Findings

### Major Discoveries

- **Academic overload** strongly increases stress levels
- **Deadline pressure** is a major contributor to stress
- **Mental exhaustion** is the strongest predictor of anxiety
- Better sleep duration reduces stress significantly
- Students with poor sleep quality experience higher anxiety and tiredness

### Important Insight

While workload appears to be the visible stressor, the research found that:

> **Physical exhaustion and deadline pressure are the true invisible drivers of student anxiety.**

---

## 📊 Dataset Information

- **Total Responses:** 251
- **Cleaned Dataset:** 244 rows
- **Duplicate Rows Removed:** 7
- **Survey Questions:** 21
- **Data Type:** Mixed (Ordinal, Binary, Numeric, Nominal)

### Survey Categories

- Academic workload
- Mental health indicators
- Sleep patterns
- Stress sources
- Work & extracurricular activities

---

## 🛠 Data Preprocessing

### Cleaning Steps

- Removed duplicate responses
- Handled conditional missing values
- Clamped out-of-range values
- Encoded categorical variables
- Applied Min-Max normalization

### Missing Value Strategy

Conditional fields such as:
- Work Hours
- Extracurricular Hours

were filled using domain logic instead of statistical imputation.

---

## 📈 Exploratory Data Analysis (EDA)

The project includes:

- Frequency distribution analysis
- Correlation heatmaps
- Boxplots
- Mental health indicator visualization
- Sleep pattern analysis

### Observations

- Most students reported moderate to high stress
- Academic overload was the most common stress source
- Sleep deprivation strongly correlated with anxiety and exhaustion

---

## 📉 Regression Modeling

### Simple Linear Regression

Used to analyze individual variable relationships:

- Stress vs Academic Overload
- Anxiety vs Sleep Quality
- Exhaustion vs Study Hours

### Multiple Linear Regression

Built multiple predictive models:

| Model | Purpose |
|---|---|
| M1 | Stress prediction using study, sleep & credits |
| M2 | Stress prediction using overload & deadlines |
| M3 | Anxiety prediction using stress & exhaustion |
| M4 | Stress prediction using sleep variables |
| M5 | Stress prediction using work & credits |

---

## 🔬 Statistical Validation

Diagnostic checks performed:

- Residual Analysis
- Q-Q Plots
- Linearity Checks
- Actual vs Predicted Plots

The models satisfied the assumptions of linear regression reasonably well.

---

## 🧰 Technologies & Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Forms
- Excel

---
