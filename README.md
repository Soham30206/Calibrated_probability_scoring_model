Calibrated Probability Scoring Model

Project Overview

This project focuses on building machine learning classification models that generate calibrated probability scores instead of relying only on hard classification labels.

The project compares Logistic Regression and Random Forest models and applies Platt Scaling and Isotonic Regression to improve probability calibration.

Objectives

* Build at least two classification models.
* Generate probability predictions.
* Apply Platt Scaling and Isotonic Regression.
* Evaluate model calibration using Expected Calibration Error (ECE).
* Generate reliability diagrams.
* Compare calibrated and uncalibrated probabilities.

Technologies Used

* Python
* Google Colab
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

Machine Learning Models

1. Logistic Regression
2. Random Forest Classifier

Calibration Techniques

1. Platt Scaling (Sigmoid Calibration)
2. Isotonic Regression

Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC
* Brier Score
* Log Loss
* Expected Calibration Error (ECE)

Visualizations

The project includes:

* Customer churn distribution.
* Uncalibrated probability distribution.
* Reliability diagrams.
* Calibrated vs uncalibrated probability comparison.
* ECE comparison chart.

Dataset

A synthetic binary classification dataset was generated using Scikit-learn’s make_classification function.

The dataset contains:

* 5,000 samples.
* 15 input features.
* 1 target variable.

Target classes:

* 0: Customer stays.
* 1: Customer churns.

Project Files

* calibrated_probability_scoring_model.ipynb – Complete Python implementation.
* calibration_model_results.csv – Model evaluation results.
* calibrated_probability_predictions.csv – Predicted probability scores.

How to Run

1. Download the project notebook.
2. Open Google Colab.
3. Upload the .ipynb notebook.
4. Run all cells sequentially.

Conclusion

This project demonstrates how probability calibration can improve the reliability of machine learning predictions.

It compares multiple classification and calibration techniques using evaluation metrics and reliability diagrams.

Calibrated probability scores can support better decision-making in healthcare, finance, marketing, and fraud detection.

Author

Machine Learning Project
