# Predicting Restaurant Tips Using Regression Analysis in Excel

## 📌 Project Overview
This project predicts restaurant tip amounts using Multiple Linear Regression in Microsoft Excel. It analyzes customer demographics and dining characteristics to estimate tip values and identify the key factors influencing tipping behavior. The project demonstrates the complete data analysis workflow, including data preprocessing, exploratory data analysis (EDA), correlation analysis, and regression modeling to generate meaningful business insights.

---

## 📂 Dataset
The dataset contains restaurant transaction records with the following features:

| Feature | Description |
|---------|-------------|
| **sex** | Customer gender |
| **smoker** | Smoking status |
| **day** | Day of the restaurant visit |
| **time** | Meal time (Lunch/Dinner) |
| **size** | Number of people dining |
| **total_bill** | Total bill amount (USD) |
| **tip** | Tip amount (USD) |

The dataset also includes encoded categorical variables and a **Predicted Tip** column generated using the regression model.

---

## 🎯 Project Objectives
- Predict restaurant tip amounts using Multiple Linear Regression.
- Identify the factors that influence customer tipping behavior.
- Analyze relationships between customer characteristics and tip values.
- Generate business insights through statistical analysis.

---

## 🧹 Data Preprocessing
The dataset was prepared using the following steps:

- Verified that no missing values existed.
- Removed unnecessary empty columns (e.g., *Unnamed: 7*, *Unnamed: 8*).
- Encoded categorical variables into numerical values.
- Checked for duplicate records.
- Prepared the dataset for regression analysis.

---

## 📊 Exploratory Data Analysis (EDA)
EDA was performed using Microsoft Excel to understand customer tipping patterns.

- Created Pivot Tables to summarize the data.
- Developed a Pie Chart to compare total tips by gender.
- Created a Bar Chart to analyze tips by gender and meal time.
- Identified trends across different customer groups.

---

## 📈 Correlation Analysis
Correlation coefficients were calculated to evaluate the relationship between the dependent variable (**tip**) and the independent variables.

### Key Finding
- **Total Bill** showed the strongest positive correlation with the tip amount, making it the most influential predictor.

---

## 📉 Regression Model
A **Multiple Linear Regression** model was developed using **Microsoft Excel Data Analysis Toolpak**.

### Model Information
- **Dependent Variable:** Tip
- **Independent Variables:** Sex, Smoker, Day, Time, Size, Total Bill
- **R² Score:** 0.469

### Regression Equation

Predicted Tip = Intercept + β₁(Sex) + β₂(Smoker) + β₃(Day) + β₄(Time) + β₅(Size) + β₆(Total Bill)

The predicted values were calculated and stored in a new **Predictive Value** column.

---

## 📌 Key Findings
- Total bill amount is the strongest predictor of restaurant tip amount.
- Group size and meal timing also influence tipping behavior.
- The regression model explains approximately **46.9%** of the variation in tip values.
- Excel can effectively perform predictive analytics using built-in statistical tools.

---

## 🛠️ Tools & Techniques
- Microsoft Excel
- Excel Data Analysis Toolpak
- Data Cleaning
- Data Encoding
- Pivot Tables
- Pie Chart & Bar Chart
- Correlation Analysis
- Multiple Linear Regression

---

## ✅ Conclusion
This project demonstrates how Microsoft Excel can be used for end-to-end data analysis and predictive modeling. By applying Multiple Linear Regression, the model estimates restaurant tip amounts based on customer and dining characteristics. The insights generated from this analysis can help restaurant managers better understand tipping behavior, optimize service strategies, and support data-driven decision-making.
