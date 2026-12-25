# Employee Attrition Prediction
## Project Description
This project predicts whether an employee is likely to leave an organization using Machine Learning techniques. It analyzes employee data and identifies attrition patterns.
## Dataset Information
- Dataset: IBM HR Analytics Employee Attrition
- Total Records: 1,470
- Total Features: 35
- Target Variable: Attrition
- Missing Values: 0
## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
## Exploratory Data Analysis (EDA)
- Employee Attrition Distribution
- Age Distribution
- Monthly Income Distribution
- Job Satisfaction
- Overtime Distribution
- Department-wise Attrition
- Job Role-wise Attrition
- Overtime-wise Attrition
## Data Preprocessing
- Encoded the target variable.
- Removed the constant column.
- Applied One-Hot Encoding.
- Split the dataset into training and testing data.
## Models
- Logistic Regression
- Decision Tree Classifier
## Model Performance
| Model | Accuracy |
|---|---:|
| Logistic Regression | 86.05% |
| Decision Tree | 80.27% |
## Conclusion
Both models were implemented and evaluated. Logistic Regression achieved higher accuracy, while Decision Tree achieved slightly higher recall for employees who left.
## Project Status
Completed