# Human-Activity-Recognition-Using-Smartphone-Sensor-Data-ML-project-

This project predicts human physical activities from smartphone sensor data using machine learning models.

## Project Overview
The goal of this project is to classify daily human activities such as walking, walking upstairs, walking downstairs, sitting, standing, and laying using sensor measurements collected from smartphones.

The dataset contains 561 engineered features extracted from accelerometer and gyroscope signals.

## Problem Statement
Given sensor data from a smartphone worn by a person, the model should predict the activity being performed.

## Dataset
- Training set: 7352 samples
- Test set: 2947 samples
- Features: 561
- Classes:
  - WALKING
  - WALKING_UPSTAIRS
  - WALKING_DOWNSTAIRS
  - SITTING
  - STANDING
  - LAYING

## Workflow
1. Imported required libraries.
2. Loaded train and test datasets.
3. Checked data shape, null values, and class distribution.
4. Encoded activity labels using LabelEncoder.
5. Scaled features using StandardScaler.
6. Trained multiple machine learning models.
7. Evaluated models using accuracy, classification report, and confusion matrix.
8. Performed hyperparameter tuning using GridSearchCV on Random Forest.

## Models Used
- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)
- Random Forest with GridSearchCV tuning

## Results
The models were compared using test accuracy.

Example results from this project:
- Logistic Regression: 0.9532
- Random Forest: 0.9267
- SVM: 0.9525
- MLP: 0.9464
- Tuned Random Forest: 0.9400

## Key Findings
- Logistic Regression and SVM performed strongly on this dataset.
- Random Forest improved after hyperparameter tuning.
- Feature scaling was important for models like SVM, Logistic Regression, and MLP.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Future Improvements
- Try deep learning models such as LSTM or CNN.
- Add dimensionality reduction using PCA.
- Build a real-time activity prediction app.
- Perform more hyperparameter tuning on all models.

## Conclusion
This project demonstrates a complete machine learning workflow for human activity recognition using smartphone sensor data.

## Authors
- Mohammed Feroz Shaik
- Veeranjaneyulu Veginati
- Veerendranath Addagada
