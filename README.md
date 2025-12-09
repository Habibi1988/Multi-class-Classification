# Multi-class Classification: Obesity Risk Prediction

[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains a **Python project on multi-class classification** using logistic regression to predict obesity levels based on eating habits and physical conditions. The project demonstrates the **One-vs-All (OvA)** and **One-vs-One (OvO)** strategies for multi-class classification.

---

## Table of Contents
- [Dataset](#dataset)
- [Objectives](#objectives)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Results](#results)
- [License](#license)
- [Author](#author)

---

## Dataset

The dataset used is the [Obesity Risk Prediction dataset](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition) from the UCI Machine Learning Repository.

- **Samples:** 2,111  
- **Features:** 17 attributes (e.g., age, gender, eating habits, physical activity)  
- **Target Variable:** `NObeyesdad` (Obesity level)  

---

## Objectives

1. Apply **one-hot encoding** to categorical variables.  
2. Implement logistic regression for multi-class classification using:  
   - **One-vs-All (OvA)**  
   - **One-vs-One (OvO)**  
3. Evaluate model performance using **accuracy** and **feature importance**.

---

## Technologies Used

- Python 3.x  
- Libraries:
  - `pandas`, `numpy` – data manipulation
  - `scikit-learn` – machine learning
  - `matplotlib`, `seaborn` – data visualization  

---

## Project Structure

