# 62FIT4ATI_Group4_TopicHEALTHCARE-DIABETES-RISK-PREDICTION-
Final project for ATI – Diabetes Prediction
1. Project Title

Diabetes Risk Prediction using Multi-Layer Perceptron (MLP)

2. Project Overview

This project builds a feedforward neural network (Multi-Layer Perceptron – MLP) to predict diabetes risk based on comprehensive health indicators.

The goal is to analyze nonlinear relationships between health factors such as BMI, age, general health, and physical health, and diabetes occurrence.

Baseline machine learning models (Logistic Regression and Random Forest) are implemented only for comparison, while the MLP model is the main solution developed in this project.

3. Dataset

Number of samples: 269,131

Number of features: 21

Target variable: Diabetes_binary

0: No diabetes

1: Diabetes

Class distribution (after merging classes 1 & 2):

72.22% non-diabetes

27.78% diabetes

Missing values: None

4. Project Structure
├── data.csv                     # Dataset
├── feature_columns.csv          # Feature order for inference
├── diabetes_project.ipynb       # Main Jupyter Notebook
├── mlp_baseline.h5              # Trained MLP model
├── rf_baseline_fixed.joblib     # Random Forest baseline (optional)
├── logistic_baseline_fixed.joblib # Logistic Regression baseline (optional)
├── scaler_fixed.joblib          # StandardScaler for preprocessing
├── README.md                    # Project documentation

5. Requirements

Recommended environment:

Python ≥ 3.8

Google Colab or local Python environment

Required libraries:

numpy
pandas
scikit-learn
matplotlib
seaborn
tensorflow
joblib


Install dependencies:

pip install numpy pandas scikit-learn matplotlib seaborn tensorflow joblib

6. How to Run the Project
Step 1: Open Notebook

Open diabetes_project.ipynb using:

Google Colab (recommended), or

Jupyter Notebook (local)

Step 2: Run All Cells

Run the notebook from top to bottom to:

Load and inspect the dataset

Perform data preprocessing and EDA

Train baseline models

Train and optimize the MLP model

Evaluate performance

Perform inference on new samples

7. Trained Models

The following trained models are included:

mlp_baseline.h5: Final trained MLP model

scaler_fixed.joblib: Feature scaler required for inference

⚠️ Note:
These files are binary and cannot be opened in a text editor. They must be loaded using TensorFlow / joblib.

8. Inference Example

To perform inference on new data:

Load the scaler and MLP model

Ensure feature order matches feature_columns.csv

Apply scaling and predict probability

The model outputs a probability of diabetes risk between 0 and 1.

9. Evaluation Metrics

The model is evaluated using:

Accuracy

Precision

Recall

F1-score

ROC-AUC

Confusion Matrix

Threshold tuning is applied to adjust the precision–recall trade-off for medical relevance.

10. Notes

Random Forest and Logistic Regression are baseline models only

The main contribution of this project is the MLP classifier

This project fulfills the requirements of the final course assignment
