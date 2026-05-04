# 🚢 Titanic Survival Analysis

## 📌 Project Overview

This project analyzes the Titanic dataset to understand the factors that influenced passenger survival.
Using data analysis and visualization techniques, we explore how variables like gender, passenger class, and age affected survival outcomes.

---

## 🎯 Objectives

* Determine overall survival rate
* Analyze survival based on gender and passenger class
* Identify patterns and relationships in the dataset
* Perform data cleaning and preprocessing
* Visualize key insights using graphs

---

## 🛠️ Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📂 Dataset

* Dataset: *Titanic-Dataset.csv*
* Key Features:

  * Survived (0 = No, 1 = Yes)
  * Pclass (Passenger class)
  * Sex
  * Age
  * Fare
  * Embarked
  * Cabin

---

## 🧹 Data Cleaning

* Filled missing values in:

  * Age → using mean
  * Embarked → using mode
* Handled Cabin column:

  * Replaced missing values with "Unknown"
  * Created new feature: `Has_Cabin`

---

## 🔍 Analysis Performed

* Calculated overall survival rate
* Grouped analysis by:

  * Gender
  * Passenger class
* Feature engineering (new columns like Has_Cabin)
* Correlation analysis

---

## 📊 Visualizations

* Bar Chart → Survival rate by gender
* Bar Chart → Survival rate by passenger class
* Histogram → Age distribution
* Heatmap → Correlation between numerical features

---

## 📈 Results

* Overall survival rate is approximately **38%**
* Female passengers had significantly higher survival (~74%) than males (~19%)
* First-class passengers had the highest survival rate (~63%)
* Third-class passengers had the lowest survival rate (~24%)

---

## 🧠 Insights

* Gender had a strong impact on survival (females more likely to survive)
* Passenger class significantly influenced survival chances
* Higher-class passengers had better access to safety measures
* Overall survival was low, indicating limited rescue capacity

---

## 📌 Conclusion

* Survival was strongly influenced by gender and socio-economic status (class)
* Priority evacuation likely favored women and higher-class passengers
* Data highlights inequality in survival during disasters

---

## 📁 Project Structure

```
Titanic-Survival-Analysis/
│
├── data/
│   └── Titanic-Dataset.csv
│
├── notebook/
│   └── analysis.ipynb

│
└── README.md
```

---

## 🙌 Author

* Your Name

---
