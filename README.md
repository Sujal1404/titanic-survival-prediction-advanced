# titanic-survival-prediction-advanced
📌 Project Overview

The Titanic Survival Prediction project analyzes passenger data from the Titanic disaster to predict whether a passenger survived or not. Using advanced data analysis and machine learning techniques, this project identifies key factors that influenced survival chances.

The project demonstrates the complete data analytics and machine learning workflow, including data cleaning, exploratory data analysis (EDA), feature engineering, model building, and performance evaluation.

🎯 Project Objectives

Analyze passenger data to identify survival patterns

Perform data cleaning and preprocessing

Conduct exploratory data analysis (EDA)

Apply feature engineering techniques

Build classification models to predict survival

Evaluate model performance using appropriate metrics

📂 Dataset

The dataset used in this project comes from the famous Titanic dataset used in many data science competitions.

Features included:

Feature	Description
PassengerId	Unique passenger ID
Pclass	Passenger class (1st, 2nd, 3rd)
Name	Passenger name
Sex	Gender
Age	Passenger age
SibSp	Number of siblings/spouses aboard
Parch	Number of parents/children aboard
Ticket	Ticket number
Fare	Passenger fare
Cabin	Cabin number
Embarked	Port of embarkation
Survived	Target variable (0 = Did not survive, 1 = Survived)

Dataset Source: Kaggle Titanic Dataset

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

📊 Exploratory Data Analysis (EDA)

EDA was conducted to understand the relationship between passenger features and survival.

Key analysis includes:

Survival rate by gender

Survival rate by passenger class

Age distribution of passengers

Fare distribution

Correlation heatmap

Key insights:

Female passengers had a significantly higher survival rate than males.

First-class passengers had better survival chances compared to lower classes.

⚙️ Data Preprocessing

Data preprocessing steps included:

Handling missing values

Encoding categorical variables

Feature scaling

Feature selection

🤖 Machine Learning Models

The following classification algorithms were implemented:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

These models were trained to predict passenger survival based on available features.

📈 Model Evaluation

Model performance was evaluated using:

Accuracy Score

Precision

Recall

F1 Score

Confusion Matrix

The trained model successfully predicts passenger survival with strong performance.

📊 Example Prediction

Example Passenger Data:

Passenger Class: 1
Gender: Female
Age: 28
Fare: 80

Predicted Result:

Survived (1)

📁 Project Structure
titanic-survival-prediction-advanced-data-analyt
│
├── dataset
│   └── titanic.csv
│
├── notebooks
│   └── titanic_analysis.ipynb
│
├── images
│   └── visualizations.png
│
├── requirements.txt
│
└── README.md
