# Wind Turbine Gearbox Condition Monitoring Using ANN

## Project Overview
This project focuses on detecting wind turbine gearbox conditions (Healthy and Damaged) using vibration signal analysis and an Artificial Neural Network (ANN).

The model is trained using vibration data from 10 Healthy and 10 Damaged MAT files.

## Dataset
- 10 Healthy files (H1.mat–H10.mat)
- 10 Damaged files (D1.mat–D10.mat)
- 8 vibration sensors (AN3–AN10)
- Window size: 2048 samples

## Feature Extraction
The following statistical features are extracted from vibration signals:
- Mean
- Standard Deviation
- Variance
- RMS
- Minimum and Maximum
- Peak-to-Peak
- Skewness
- Kurtosis
- Crest Factor

## Methodology
1. Load all 20 MAT files.
2. Extract vibration features from all 8 sensors.
3. Clean and preprocess the extracted data.
4. Split data file-wise into training, validation, and testing sets.
5. Apply StandardScaler using training data only.
6. Train an ANN model with Batch Normalization, Dropout, and L2 regularization.
7. Evaluate model performance on held-out test files.

## Model Performance

| Metric | Score |
|---|---:|
| Test Accuracy | 96.22% |
| Precision | 93.94% |
| Recall | 98.82% |
| AUC | 99.26% |

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project File
`Wind_Turbine_Gearbox_Condition_Monitoring_ANN.ipynb`

## Note
The evaluation uses file-wise held-out test data. Further validation on an independent dataset is recommended before real-world deployment.

## Author
Nagalakshmi Golla
