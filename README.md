# BMSP-EEG-Seizure-Detection
# BMSP Course Project: Epileptic Seizure Detection

## Project Overview
This project implements a complete biomedical signal processing and machine learning pipeline using EEG data from the Epileptic Seizure Recognition dataset. The objective is to classify EEG segments into seizure and non-seizure states using time-domain statistical features.

## Requirements
* Python 3.8+
* Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn

## How to Run
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/harunshimanto/epileptic-seizure-recognition).
2. Place the dataset file in the same directory as the notebook/code.
3. Open Jupyter Notebook and run all cells sequentially.

## Results
* **Random Forest**: Accuracy = 97.57%, F1-score = 93.83%
* **SVM**: Accuracy = 97.09%, F1-score = 92.49%

![Confusion Matrix](confusion_matrix.png)
![Feature Importance](feature_importance.png)
