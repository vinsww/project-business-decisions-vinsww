# Titanic Survival Prediction

This project builds a machine learning model to predict passenger survival on the Titanic using the Kaggle *Titanic: Machine Learning from Disaster* dataset.

## Objective
The goal is to develop a predictive model that estimates whether a passenger survived based on features such as gender, age, ticket class, and family relationships. In addition to prediction, this project aims to understand which factors were most associated with survival.

---

## Dataset
- Source: Kaggle Titanic Competition  
- Training data includes passenger features and survival labels  
- Test data is used to generate predictions for submission  

Key variables:
- **Demographics:** Age, Sex  
- **Socioeconomic:** Pclass, Fare  
- **Family:** SibSp, Parch  
- **Categorical:** Embarked  

---

## Methodology

### 1. Data Preprocessing
- Handled missing values (Age, Fare, Embarked)
- Dropped high-missing features (Cabin)
- Encoded categorical variables (Sex, Embarked)

### 2. Feature Engineering
- **FamilySize** = SibSp + Parch + 1  
- **IsAlone** = indicator for solo travelers  
- **AgeGroup** = binned age categories  
- **LogFare** = transformed fare for skewness  

### 3. Model Selection
Multiple models were trained and compared:
- Logistic Regression  
- Decision Tree  
- Random Forest  
- AdaBoost  
- K-Nearest Neighbors (KNN)  
- Gradient Boosting  
- Neural Networks  

The final model was selected based on validation performance and overall consideration.

---

## Results
- **Kaggle Score:** 0.78229  
- The model captures key survival patterns such as the strong influence of gender and passenger class.

---

## Limitations
- Small dataset with missing values may introduce bias  
- Some useful features (e.g., titles from names) were not fully utilized  
- Model focuses on prediction rather than causal inference  

---

## Future Improvements
- Extract additional features (e.g., titles, cabin deck)  
- Perform hyperparameter tuning with cross-validation  
- Use ensemble methods (stacking/blending)  
- Improve interpretability using feature importance tools  

---

##  Tools & Libraries
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  
