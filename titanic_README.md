# Titanic Survival Prediction

A machine learning project that predicts whether a passenger survived the Titanic disaster based on features like age, gender, class, and fare.

## Overview

This project applies classification algorithms to the famous Titanic dataset. The goal is to build and compare multiple ML models and identify which features played the biggest role in determining survival.

## Dataset

- **Source:** [Kaggle - Titanic Dataset](https://www.kaggle.com/c/titanic/data)
- **Rows:** 891 passengers
- **Target column:** `Survived` (0 = No, 1 = Yes)

## Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Structure

```
titanic-survival-prediction/
│
├── titanic_survival_prediction.ipynb   # Main notebook
├── README.md                           # Project documentation
├── survival_analysis.png               # Output visualization
├── age_distribution.png                # Output visualization
├── model_comparison.png                # Output visualization
└── feature_importance.png              # Output visualization
```

## What This Project Does

1. **Loads and explores** the Titanic dataset
2. **Visualizes** survival rates by gender, class and age
3. **Cleans data** — handles missing values, encodes categorical variables
4. **Trains 3 models** — Logistic Regression, Decision Tree, Random Forest
5. **Compares accuracy** across all three models
6. **Evaluates the best model** using classification report and confusion matrix
7. **Analyzes feature importance** to understand what influenced survival most

## How to Run

1. Clone this repository
```bash
git clone https://github.com/bibash007/titanic-survival-prediction.git
cd titanic-survival-prediction
```

2. Install required libraries
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. Open the notebook
```bash
jupyter notebook titanic_survival_prediction.ipynb
```

## Key Findings

- Female passengers had a much higher survival rate than males
- 1st class passengers survived more compared to 2nd and 3rd class
- Random Forest achieved the best accuracy (~82%) among the three models
- Gender (Sex) and Fare were the most important features for prediction

## Author

**Bibash Pandey**  
BSc (Hons) Computing Student — Itahari International College (London Metropolitan University)  
[LinkedIn](https://www.linkedin.com/in/bibash-pandey-b53888258/)
