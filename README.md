# Titanic Survival Prediction

## Overview
This project predicts whether a passenger survived the Titanic disaster using Machine Learning. The dataset was cleaned, preprocessed, and enhanced with feature engineering before training multiple classification models.

## Features
- Data Cleaning & Missing Value Handling
- Feature Engineering (Title, FamilySize, CabinPresent)
- Categorical Encoding
- Logistic Regression, Decision Tree & Random Forest
- Model Evaluation
- Feature Importance
- Model Saving & Inference

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | **81.01%** |
| Decision Tree | 74.30% |
| Random Forest | 80.45% |

**Best Model:** Logistic Regression

## Inference Example

```python
prediction = model.predict(new_passenger_scaled)
print(prediction)
```

Output:

```
[1]  # Survived
```

## Conclusion

Logistic Regression achieved the best performance with an accuracy of **81.01%**. Feature engineering and proper preprocessing improved the model's ability to predict passenger survival.