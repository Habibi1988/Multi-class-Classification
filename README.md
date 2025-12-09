# 🍎 Multi-Class Classification of Obesity Risk

## Overview

This project implements and compares two common multi-class classification strategies—**One-vs-All (OvA)** and **One-vs-One (OvO)**—using **Logistic Regression** on a real-world dataset for estimating obesity levels.

The core objectives are to understand the necessary **data preprocessing** steps, specifically **one-hot encoding** and **feature scaling**, and to evaluate the performance trade-offs of the OvA and OvO classification approaches.

## 🎯 Objectives

1.  **Understand** and apply **one-hot encoding** for categorical features.
2.  Implement and compare Logistic Regression for multi-class classification using the **One-vs-All (OvA)** and **One-vs-One (OvO)** strategies.
3.  **Evaluate** model performance using appropriate metrics (e.g., Accuracy).
4.  Visualize **feature importance** for interpretability.

---

## 💾 Dataset

The dataset used is the **"Estimation of Obesity Levels Based on Eating Habits and Physical Condition"** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition).

* **Samples:** 2,111
* **Attributes:** 17 features related to eating habits, physical condition, and demographics.
* **Target Variable:** `NObeyesdad` (Obesity level), which has **7 distinct classes**, making it a multi-class problem.

### Target Classes (Obesity Levels)

The target variable is a categorical variable with the following 7 classes (after encoding):

| Encoded Value | Original Class |
| :-----------: | :-------------------------- |
| **0** | Insufficient Weight |
| **1** | Normal Weight |
| **2** | Overweight Level I |
| **3** | Overweight Level II |
| **4** | Obesity Type I |
| **5** | Obesity Type II |
| **6** | Obesity Type III |

---

## 🛠️ Methodology

### 1. Data Preprocessing

* **Scaling:** Continuous numerical features were scaled using **StandardScaler** to standardize their ranges.
* **One-Hot Encoding:** Categorical features were converted into numerical format using **OneHotEncoder** (`drop='first'` was used).
* **Target Encoding:** The categorical target variable (`NObeyesdad`) was label-encoded into the numerical range 0-6.

### 2. Multi-Class Strategies

We employed two different methods to adapt the binary Logistic Regression algorithm to the multi-class problem:

#### One-vs-All (OvA)
* **Mechanism:** Trains **$k$** separate binary classifiers, where $k$ is the number of classes (7 in this case). Each classifier distinguishes one class from all remaining classes.
* **Prediction:** The class corresponding to the classifier with the **highest confidence score** is chosen.
* **Code:** `LogisticRegression(multi_class='ovr')`

#### One-vs-One (OvO)
* **Mechanism:** Trains a binary classifier for **every possible pair** of classes. For $k=7$ classes, this results in $7(7-1)/2 = \mathbf{21}$ classifiers. 
* **Prediction:** A **voting mechanism** is used, where the class that wins the most pairwise comparisons is selected.
* **Code:** `OneVsOneClassifier(LogisticRegression())`

---

## 📈 Results and Evaluation

The models were evaluated on an 80/20 train-test split with stratified sampling.

### Model Accuracy

| Strategy | Accuracy |
| :------: | :-------: |
| **OvA** | $\approx 96.69\%$ |
| **OvO** | $\approx 96.69\%$ |

### Feature Importance

Feature importance was calculated by taking the **mean absolute value of the coefficients** across all binary classifiers.

| Rank | Feature (OvA) | Feature (OvO) |
| :--: | :------------ | :------------ |
| 1 | `Weight` | `Weight` |
| 2 | `Height` | `Height` |
| 3 | `family_history_with_overweight_yes` | `family_history_with_overweight_yes` |

The features **Weight**, **Height**, and **family\_history\_with\_overweight\_yes** consistently appear as the most important predictors.

---

## 🚀 Future Work

* Experiment with other non-linear multi-class models (e.g., Random Forest, XGBoost).
* Implement a **Multinomial Logistic Regression** (a native multi-class algorithm) for comparison.
* Perform a more detailed error analysis using a **Confusion Matrix**.

---

## 🧑‍💻 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [your-repo-link]
    cd [your-repo-name]
    ```
2.  **Install the required libraries:**
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
3.  **Run the analysis:**
    ```bash
    python your_script_name.py
    # or open the Jupyter Notebook
    ```
