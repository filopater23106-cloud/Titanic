# Titanic: Machine Learning from Disaster 🚢

## Overview
This project applies Machine Learning techniques to the famous Titanic dataset to predict passenger survival based on different features such as age, gender, passenger class, and fare.

The project covers the full machine learning workflow including:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature scaling
- Model training
- Model evaluation

---

## Project Objectives
- Analyze passenger data from the Titanic disaster
- Discover patterns affecting survival rates
- Build predictive machine learning models
- Compare model performance and accuracy

---

## Dataset
The dataset used is the Titanic dataset from Kaggle:

- Passenger information
- Ticket class
- Age
- Gender
- Fare
- Survival status

---

# Data Preprocessing

### Removed Features
The following columns were dropped:
- Cabin
- PassengerId
- Name
- Ticket
- Embarked

### Handling Missing Values
- Missing values in `Age` were filled using the median age grouped by gender.

### Encoding
- `Sex` column was converted into numerical values:
  - Male → 1
  - Female → 0

### Feature Scaling
- `Age` and `Fare` were scaled using `StandardScaler`.

---

# Train-Test Split
The dataset was divided into:
- 70% Training Data
- 30% Testing Data

---

# Exploratory Data Analysis (EDA)

Several visualizations were created to understand the data better, including:
- Survival rate by passenger class
- Survival rate by gender
- Age distribution
- Fare distribution
- Correlation heatmap

### Key Insights
- Female passengers had higher survival rates.
- First-class passengers were more likely to survive.
- Passengers with higher ticket fares showed better survival chances.

---

# Machine Learning Models

| Model | Accuracy |
|---|---|
| Logistic Regression | 81.3% |
| Decision Tree | 82.0% |
| KNN | 82.0% |
| SVM | 82.8% |

### Best Model
✅ Support Vector Machine (SVM) achieved the highest accuracy.

---

# Model Evaluation

The models were evaluated using:
- Accuracy Score
- Confusion Matrix
- ROC Curve

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Conclusion

This project demonstrates how machine learning can be applied to real-world datasets to extract insights and make predictions.

The analysis revealed important survival patterns related to:
- Gender
- Passenger class
- Socio-economic status

The project also provided practical experience in:
- Data preprocessing
- Data visualization
- Machine learning workflows
- Model evaluation

---

# Team Members

- Peter Ihab Farouk
- Beshoy Shohdy Aziz
- Helana Asaad Abd El Shaheed
- Filopater Shehata Israel
- Karen Emeel Fawaz
- Viola Ibrahim Marzouki
- Kerolos Ashraf Solayman

---

# Future Improvements
- Hyperparameter tuning
- Feature engineering
- Testing additional ML algorithms
- Deploying the model as a web application

---

# Author
Developed as a Machine Learning academic project.
