# House_pricing_regression

A machine learning project that predicts house prices based on various property features using XGBoost regression with hyperparameter tuning.

## 📊 Project Overview

This project implements a house price prediction model achieving **97% accuracy (R² score)** using XGBoost algorithm with optimized hyperparameters through Grid Search Cross-Validation.

## 🎯 Features

- **Data Preprocessing**: Conversion of categorical variables (yes/no, furnishing status) to numerical format
- **Feature Engineering**: Creation of derived features including:
  - `price_per_sqft`: Price per square foot ratio
  - `total_rooms`: Combined bedroom and bathroom count
  - `luxury_score`: Composite metric based on amenities
- **Hyperparameter Tuning**: Grid Search CV with 5-fold cross-validation
- **Model Evaluation**: Comprehensive metrics (RMSE, MAE, R²)
- **Visualization**: Actual vs Predicted price scatter plots

## 📈 Results

- **Test R² Score**: 0.97
- **Train R² Score**: 0.99
- **Overfitting Check**: Minimal (difference < 0.02)
- **MAE**: ~2-3% of mean house price

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation
  - `xgboost` - Gradient boosting model
  - `scikit-learn` - Train/test split, metrics, GridSearchCV
  - `numpy` - Numerical operations
  - `matplotlib` - Visualization

## 📊 Dataset Features

The dataset is publicly downloadable from [Kaggle](https://www.kaggle.com/datasets/harishkumardatalab/housing-price-prediction) and contains a large number of features:

- `area`: House area in square feet
- `bedrooms`: Number of bedrooms
- `bathrooms`: Number of bathrooms
- `stories`: Number of floors
- `mainroad`: Access to main road (binary)
- `guestroom`: Guest room availability (binary)
- `basement`: Basement availability (binary)
- `hotwaterheating`: Hot water heating (binary)
- `airconditioning`: Air conditioning (binary)
- `parking`: Number of parking spaces
- `prefarea`: Located in preferred area (binary)
- `furnishingstatus`: Furnished/Semi-furnished/Unfurnished

## 🔍 Key Insights

- Feature engineering significantly improved model performance (58% → 97% R²)
- Grid Search optimal parameters provided excellent generalization
