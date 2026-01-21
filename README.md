🧠 Breast Cancer Diagnosis – Classification & Generalization Analysis

This project implements a complete supervised machine learning pipeline to classify breast tumors as Malignant (M) or Benign (B) using the Breast Cancer Wisconsin (Diagnostic) dataset from the UCI Machine Learning Repository.

The notebook demonstrates end-to-end ML workflow, including:

Problem framing

Data preprocessing

Model training

Evaluation

Generalization error analysis

Overfitting detection

📌 Problem Statement

Given a set of 30 real-valued tumor features, build a machine learning model that predicts whether a tumor is:

Malignant (M)

Benign (B)

The project compares:

A linear model (Logistic Regression)

A non-linear model (Decision Tree)

and analyzes their training vs testing performance to understand bias–variance trade-offs.

📊 Dataset

Source:
UCI Machine Learning Repository – Breast Cancer Wisconsin (Diagnostic)
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

Files Used
wdbc.data   → actual dataset (used in code)
wdbc.names  → dataset description (for reference)

Dataset Details

Samples: 569

Features: 30 numeric features

Target:

M → Malignant

B → Benign

📁 Project Structure
📦 breast-cancer-classification
 ┣ 📜 Breast_Cancer_Classification.ipynb
 ┣ 📄 wdbc.data
 ┣ 📄 wdbc.names
 ┗ 📄 README.md

⚙️ Technologies Used

Python

Pandas

NumPy

Scikit-learn

Google Colab / Jupyter Notebook

🔁 Machine Learning Workflow

Load raw dataset (wdbc.data)

Assign column names manually

Drop non-informative ID column

Encode target labels

Train-test split (stratified)

Feature scaling (StandardScaler)

Train models:

Logistic Regression (baseline)

Decision Tree (non-linear)

Evaluate models using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

Compare training vs testing error

Analyze generalization gap

📈 Models & Evaluation
1️⃣ Logistic Regression

Scaled features

Low training error

Low test error

Minimal generalization gap
✅ Good generalization

2️⃣ Decision Tree

No feature scaling required

Near-zero training error

Higher test error
❌ Overfitting observed

📉 Metrics Reported

Train Error

Test Error

Generalization Gap

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

🧪 Key ML Concepts Demonstrated

Bias vs Variance trade-off

Overfitting vs Underfitting

Feature scaling importance

Class imbalance handling

Data leakage prevention

Model comparison

📝 Conclusion

Logistic Regression generalizes well on this dataset due to its linear decision boundary and regularization.
Decision Tree, without constraints, overfits the training data, resulting in poor generalization.

For medical diagnosis tasks where interpretability and reliability are critical, Logistic Regression proves to be a strong baseline.

🚀 How to Run
Option 1: Google Colab

Open the notebook in Google Colab

Upload wdbc.data

Run all cells top-to-bottom

Option 2: Local Jupyter
pip install pandas numpy scikit-learn
jupyter notebook

📌 Future Improvements

Cross-validation

ROC-AUC analysis

Regularized Logistic Regression (L1/L2)

Pruned Decision Trees

Ensemble methods (Random Forest, XGBoost)

👤 Author

Sahil Gawade
B.Tech Computer Science
Machine Learning & Data Science Enthusiast

📜 License

This project is intended for educational and academic use.