# 🚢 Titanic – Survival prediction with Machine Learning

This project aims to predict the survival of Titanic passengers using various Machine Learning models.  
It is a **Machine Learning classic**, provided on [Kaggle](https://www.kaggle.com/competitions/titanic).

---

## Project objectives

- Explore and clean the Titanic data (`train.csv`)
- Prepare features for machine learning
- Train several models (logistic regression, decision tree, random forest)
- Compare their performance and select the best model
- Evaluate the final model on the Kaggle test set

---

## Project structure

```
titanic_project/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
│
├── titanic_machine_learning.ipynb   # Main notebook
└── README.md
```

---

## ⚙️ Environment

**Main language:** Python 3  
**Libraries used:**

```bash
pandas
numpy
seaborn
matplotlib
scikit-learn
```

---

## Main steps

### Data preparation
- Removal of unnecessary columns (`Cabin`, `Name`, `Ticket`)
- Imputation of missing values :
  - `Age` -> mean  
  - `Embarked` -> mode  
- Encoding categorical variables :
  - `Sex` : male -> 0, female -> 1  
  - `Embarked` : One-Hot encoding

### Data splitting
Split the dataset into:
- 80% for training  
- 20% for testing  

### Modeling
Three models were tested:

| Model | Accuracy | Comment |
|-------|----------|---------|
| Logistic Regression | 0.78 | Good baseline model |
| Decision Tree | 0.77 | Captures interactions but somewhat unstable |
| **Random Forest** | **0.83** | Best trade-off between bias and variance |

### Final evaluation
The **Random Forest** model achieved an **overall accuracy of 0.835** on the Kaggle test set.

#### Confusion matrix
- 231 deceased passengers correctly identified  
- 118 survivors correctly predicted  
- 69 errors (35 false positives, 34 false negatives)
