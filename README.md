# Skin Disease Prediction

## Project Overview
This project explores the classification of six types of skin diseases using machine learning techniques. It uses clinical and histopathological features to evaluate disease classification performance and identify important clinical indicators.

## Objectives
- Analyze clinical and histopathological features.
- Compare classification performance using clinical-only, histopathological-only, and combined features.
- Identify important clinical features using permutation feature importance.
- Evaluate multiple machine learning algorithms.
- Explore how histopathological information can improve disease classification.

## Dataset
- Total records: 366
- Number of disease classes: 6
- Clinical features: 11
- Histopathological features: 22
- Total input features: 33

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

## Key Findings
- Clinical features only: 88% accuracy and 87% Macro F1-score.
- Histopathological features only: 94% accuracy and 93% Macro F1-score.
- Combined features: 97% accuracy and 97% Macro F1-score using 10-fold Stratified Cross-Validation with SVM.
- The top three clinical features identified were Age, Polygonal Papules, and Oral Mucosal Involvement.
- Logistic Regression achieved the highest accuracy in a separate train-test model comparison.

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## Conclusion
The results indicate that combining clinical and histopathological features can improve classification performance. The project demonstrates the application of machine learning for skin disease classification and research-based clinical decision support.
