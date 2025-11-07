Predictive Maintenance for Manufacturing Machines

Project Overview

This project aims to predict machine failures before they occur using sensor data from manufacturing machines.
Unplanned machine breakdowns cause major production losses and high repair costs.
By applying machine learning, this project helps schedule maintenance in advance, reduce downtime, and improve efficiency.

Business Problem

A manufacturing company is losing money because of unexpected machine failures that stop production.
The company wants to use collected sensor data such as temperature, torque, and rotational speed to predict failures early so that maintenance can be done before a breakdown happens.

Objective

Predict when a machine is likely to fail.

Identify key features responsible for failures.

Suggest a simple maintenance checklist for technicians.

Dataset

Source: Kaggle – Machine Predictive Maintenance Classification Dataset

Main Columns:

Type – Machine type (L, M, H)

Air temperature [K]

Process temperature [K]

Rotational speed [rpm]

Torque [Nm]

Tool wear [min]

Target – 1 for Failure, 0 for No Failure

Failure Type – Type of failure

Data Preprocessing

Checked for missing and duplicate values.

Removed irrelevant columns (UDI, Product ID).

Encoded categorical variables (Type, Failure Type) using One-Hot Encoding.

Scaled numeric columns using StandardScaler.

Exploratory Data Analysis (EDA)

Visualized patterns and relationships to understand machine behavior:

Target distribution

Correlation heatmap

Temperature and torque vs failure

Failure count by machine type

Rotational speed by machine type

Key Insight:
Machines with high torque, high speed, and more tool wear are more likely to fail.

Feature Engineering

Created rolling averages and lag features for important variables like temperature, torque, and tool wear.

Applied one-hot encoding for categorical columns.

Scaled numeric features for uniformity.

Model Building

Used Random Forest Classifier for prediction.

Steps:

Split data into 80% training and 20% testing.

Trained model using key sensor features.

Evaluated using accuracy, confusion matrix, and classification report.

Model Evaluation

Accuracy: High

Key Metrics: Precision, Recall, F1-score

The model successfully identified failure patterns and predicted upcoming failures.

Feature Importance

Most influential features:

Torque [Nm]

Rotational speed [rpm]

Tool wear [min]

Process temperature [K]

Maintenance Recommendations

Based on analysis, the following proactive actions are suggested:

Monitor torque and speed regularly.

Replace tools before maximum wear.

Maintain safe temperature ranges.

Use real-time alerts for abnormal sensor readings.

Maintenance Checklist

Technicians can use this daily:

Check temperature sensors.

Look for vibration or overheating.

Replace worn-out tools.

Monitor torque and speed.

Ensure proper lubrication and alignment.

Tech Stack

Language: Python

Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn

Environment: Google Colab

Conclusion

This project shows how machine learning can help industries predict machine failures early and plan maintenance efficiently.
The Random Forest model achieved high accuracy, and the insights can reduce downtime, costs, and improve productivity.
