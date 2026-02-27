# 🩺 Breast Cancer Classification using Logistic Regression

This project implements a Machine Learning model to predict whether a breast tumor is **Benign (2)** or **Malignant (4)** based on cellular characteristics. 

## 📊 Project Overview
The dataset contains clinical features of breast cancer tumors. We used **Logistic Regression** because it is a powerful and efficient algorithm for binary classification tasks like this.

### Key Preprocessing Steps:
* **Feature Selection**: Extracted relevant cellular features (clump thickness, cell size, etc.).
* **Data Splitting**: 80% Training and 20% Testing sets.
* **Model**: Trained a Logistic Regression classifier with `random_state=0` for reproducibility.

---

## 📈 Model Evaluation & Visualizations

### 1. Accuracy Analysis (k-Fold Cross Validation)
To ensure the model's reliability, we used **10-Fold Cross Validation**. 
* **Mean Accuracy**: 96.70%
* **Standard Deviation**: 1.97%

![Accuracy Graph](kfold_accuracy_plot.png)
> *The "peaks and valleys" in the graph show minor performance variations across different data folds, but the low standard deviation confirms the model is highly stable.*

---

### 2. Confusion Matrix
The Confusion Matrix reveals how many patients were correctly diagnosed:
* **True Negatives**: 84
* **True Positives**: 47
* **Total Errors**: Only 6 misclassifications out of 137 test samples.

![Confusion Matrix](confusion_matrix.png)

---

### 3. Feature Importance
This chart illustrates which cellular features have the most significant impact on determining if a tumor is malignant.

![Feature Importance](feature_importance.png)

---

## 🛠️ Tech Stack
* **Python**
* **Scikit-Learn**: For model training and k-fold validation.
* **Pandas & NumPy**: For data manipulation.
* **Seaborn/Matplotlib**: For data visualization.

## 🚀 How to Run
1. Clone the repository.
2. Ensure you have `breast_cancer.csv` in the directory.
3. Run the notebook `logistic_regression.ipynb`.

---
