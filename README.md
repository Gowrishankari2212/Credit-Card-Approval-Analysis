# 💳 Credit Card Approval Analysis

## 📌 Project Overview

The **Credit Card Approval Analysis** project focuses on analyzing credit card applications using Python, Machine Learning, and Power BI.

The project uses applicant demographic, financial, educational, and employment information to analyze application patterns and classify applications as Approved or Rejected.

The main objective is to understand applicant profiles, automate rule-based credit card screening, and present meaningful insights through an interactive Power BI dashboard.

## 🎯 Project Objectives

- Analyze credit card applicant information.
- Perform data cleaning and preprocessing using Python.
- Explore applicant income, education, gender, and family details.
- Apply Machine Learning classification algorithms.
- Analyze approval and rejection patterns.
- Develop an interactive Power BI dashboard.

## 📂 Dataset Information

- **Dataset Source:** Kaggle
- **Dataset Name:** Credit Card Application Dataset
- **File Name:** `application_record.csv`
- **Total Records:** 438,557
- **Total Columns:** 18

### Dataset Features

| Column | Description |
|---|---|
| ID | Unique applicant ID |
| CODE_GENDER | Gender |
| FLAG_OWN_CAR | Car ownership |
| FLAG_OWN_REALTY | Property ownership |
| CNT_CHILDREN | Number of children |
| AMT_INCOME_TOTAL | Annual income |
| NAME_INCOME_TYPE | Income category |
| NAME_EDUCATION_TYPE | Education level |
| NAME_FAMILY_STATUS | Family status |
| NAME_HOUSING_TYPE | Housing type |
| DAYS_BIRTH | Age in days |
| DAYS_EMPLOYED | Employment duration |
| OCCUPATION_TYPE | Applicant occupation |
| CNT_FAM_MEMBERS | Family size |

Other columns include contact availability indicators.

## 🛠️ Technologies Used

- **Python** – Data analysis and preprocessing
- **Pandas & NumPy** – Data manipulation
- **Matplotlib & Seaborn** – Exploratory data visualization
- **Scikit-learn** – Machine Learning
- **Power BI** – Interactive dashboard development
- **Jupyter Notebook / Google Colab** – Model development

## ⚙️ Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing
6. Categorical Encoding
7. Machine Learning Model Building
8. Model Evaluation
9. Power BI Dashboard Development

## 🧹 Data Preprocessing

The following preprocessing activities were performed:

- Converted categorical values into numerical values.
- Identified and handled missing values.
- Removed the `OCCUPATION_TYPE` column due to approximately 30.6% missing values.
- Removed unwanted columns, including `DAYS_BIRTH`, `DAYS_EMPLOYED`, and contact availability indicators.
- Checked and removed duplicate records.
- Prepared the cleaned dataset for Machine Learning and Power BI.

**Final Dataset:**
- Records: 438,557
- Columns: 12

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented:

1. Logistic Regression
2. Support Vector Classifier (SVC)
3. Decision Tree
4. Random Forest

### Approval Status Creation

A rule-based target variable called `Approval_Status` was created because the original dataset did not contain an approval status column.

An application was classified as Approved when it satisfied all the following conditions:

- Annual income of ₹30,000 or more.
- Family members of 5 or fewer.
- Number of children of 3 or fewer.
- Applicant owns both a car and property.
- Education level belongs to the specified eligible categories.

Otherwise, the application was classified as Rejected.

**Note:** The generated approval status represents the project's predefined eligibility rules, not actual bank approval decisions.

## 📊 Power BI Dashboard

An interactive Credit Card Approval Analysis dashboard was developed using Power BI.

### Dashboard Features

- Total Applications
- Approved Applications
- Rejected Applications
- Approval Rate
- Rejection Rate
- Average Annual Income
- Applications by Education
- Approval by Gender
- Applications by Income Type
- Income vs Family Size

### Interactive Filters

- Gender
- Approval Status
- Education Level
- Income Type

<img width="1314" height="636" alt="image" src="https://github.com/user-attachments/assets/0879273a-2a4a-4788-99af-82e8842adb1c" />

The dashboard helps users understand application trends and compare approval and rejection patterns across different applicant categories.

## 🔍 Key Findings

- Total applications: 438,557.
- Approved applications: 108K (24.56%).
- Rejected applications: 331K (75.44%).
- Average annual income: ₹187.52K.
- Female applicants account for approximately 67% of applications.
- Higher education and academic degree holders show higher approval shares.
- Working and commercial associate applicants show higher approval shares.
- Students have no approved applications under the defined eligibility rules.

## 🏆 Project Outcome

The project demonstrates how Python and Machine Learning can be used to classify credit card applications based on predefined eligibility conditions.

The Power BI dashboard provides interactive visual insights into applicant demographics, income, education, and approval status.

It helps understand applicant profiles and supports the analysis of credit card screening processes.

## 🚀 Future Enhancements

- Develop a real-time credit card approval prediction application.
- Improve model evaluation using precision, recall, F1-score, and ROC-AUC.
- Explore additional financial and credit-related features.
- Build an interactive web application for credit card screening.
- Evaluate models using independently defined real approval outcomes.

## 👩‍💻 Author

**Gowri Shankari Sakthivel**

MBA – Business Analytics & HR

**Areas of Interest:** Data Analytics | Business Analytics | Machine Learning | Power BI

---

⭐ If you find this project useful, feel free to explore and contribute!
