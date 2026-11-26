# Customer Churn Analysis & Prediction

## Project Overview

Customer churn is one of the major challenges faced by companies, particularly in the telecommunications industry. Losing existing customers can negatively impact revenue and long-term business growth.

This project aims to analyze customer behavior, identify factors associated with customer churn, and develop machine learning models to predict customers who are likely to leave the company.

By leveraging data analysis and predictive modeling, this project provides insights that can help businesses develop more effective customer retention strategies and reduce potential revenue losses.

## Business Objectives

The main objectives of this project are:

- Understand customer characteristics and behavior associated with churn.
- Identify key features that distinguish churned customers from retained customers.
- Explore relationships between customer attributes and churn.
- Develop and compare multiple machine learning models for churn prediction.
- Identify high-risk customers for targeted retention campaigns.
- Estimate the potential financial impact of customer retention initiatives.

## Dataset

The analysis uses two datasets:

- **Client.csv** – Contains customer-related information.
- **Record.csv** – Contains customer records and behavioral information.

Both datasets are merged using `Customer_ID` as the common key.

The merged dataset contains 100,000 customer records.

The target variable is:

| Variable | Description |
|---|---|
| `churn` | Customer churn status |
| `0` | Customer stayed |
| `1` | Customer churned |

## Project Workflow

### 1. Data Preparation
- Import the required Python libraries.
- Load the Client and Record datasets.
- Merge datasets using `Customer_ID`.
- Examine data structures and data types.
- Identify and investigate missing values.
- Handle missing values using median imputation for numerical features and an `Unknown` category for categorical features.

### 2. Exploratory Data Analysis (EDA)

Explore customer characteristics and compare churned and retained customers through:

- Churn distribution analysis.
- Missing value analysis.
- Correlation analysis.
- Feature distribution comparisons.
- Mean and median comparisons.
- Mann-Whitney U statistical tests.

### 3. Feature Analysis

Five selected features are investigated to understand their relationship with customer churn:

- `eqpdays`
- `rev_Mean`
- `mou_Mean`
- `change_rev`
- `months`

The analysis compares customer behavior between churned and retained groups to identify potentially useful churn indicators.

### 4. Data Preprocessing

Prepare the dataset for machine learning:

- Remove `Customer_ID` from the predictive features.
- Split the data into training and testing sets (80:20).
- Handle missing values without data leakage.
- Apply One-Hot Encoding to categorical variables.
- Standardize numerical features.

### 5. Machine Learning Modeling

Six model configurations are evaluated:

1. Logistic Regression
2. Decision Tree
3. XGBoost
4. CatBoost
5. LightGBM
6. Tuned XGBoost

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### 6. Model Evaluation and Selection

Decision Tree is selected as the primary model for the initial churn-risk screening use case because it achieves the highest Recall among the evaluated models.

Recall is prioritized because identifying as many actual churn customers as possible is important for retention initiatives.

However, other models are also considered based on their performance in balancing precision, recall, and overall classification ability.

### 7. Customer Churn Risk Identification

The selected Decision Tree model is used to:

- Predict customer churn.
- Calculate churn probabilities.
- Rank customers based on predicted churn risk.
- Generate a list of high-risk customers for potential retention campaigns.

### 8. Business Impact Simulation

A financial simulation is conducted to estimate the potential impact of customer retention campaigns.

The simulation considers three retention success scenarios:

- 10% retention success rate.
- 20% retention success rate.
- 30% retention success rate.

The estimated financial impact is calculated based on retained customers, average monthly revenue, a three-month retention period, and campaign costs.

## Model Performance

The following table summarizes the performance of the evaluated models.

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.5972 | 0.5936 | 0.5941 | 0.5939 | 0.6321 |
| Decision Tree | 0.5981 | 0.5796 | **0.6884** | 0.6293 | 0.6395 |
| XGBoost | 0.6347 | 0.6276 | 0.6466 | 0.6370 | 0.6897 |
| CatBoost | 0.6382 | 0.6303 | 0.6529 | **0.6414** | 0.6936 |
| LightGBM | 0.6348 | 0.6265 | 0.6518 | 0.6389 | **0.6940** |
| Tuned XGBoost | 0.6357 | 0.6279 | 0.6499 | 0.6387 | 0.6908 |

**Model Selection: Decision Tree**

Decision Tree achieves the highest Recall of 68.84%, making it the selected model for the initial churn-risk screening strategy.

Although LightGBM achieves the highest ROC-AUC and CatBoost achieves the highest F1-Score, Decision Tree is prioritized because the business objective emphasizes identifying actual churn customers.

## Key Business Insights

The analysis highlights several differences between churned and retained customers:

- **Equipment Days (`eqpdays`):** Churned customers have a higher average equipment-days value (421.09) compared to retained customers (363.28).
- **Monthly Usage (`mou_Mean`):** Churned customers have lower average monthly usage (483.31) compared to retained customers (543.21).
- **Monthly Revenue (`rev_Mean`):** Churned customers show slightly lower average revenue.
- **Customer Tenure (`months`):** The average tenure is relatively similar between churned and retained customers.

The Decision Tree feature importance analysis also identifies `eqpdays`, `months`, and `mou_Mean` as some of the most influential features in its predictions.

These findings represent predictive associations rather than confirmed causal relationships.

## Financial Impact Simulation

The retention campaign simulation uses the following assumptions:

| Parameter | Assumption |
|---|---:|
| Retention period | 3 months |
| Campaign cost per customer | 10 |
| Target customers | 11,772 |
| Average monthly revenue | 43.01 |

Estimated financial outcomes:

| Retention Success Rate | Estimated Retained Customers | Estimated Net Benefit |
|---|---:|---:|
| 10% | 1,177 | 34,187.56 |
| 20% | 2,354 | 186,095.12 |
| 30% | 3,532 | 338,002.67 |

These figures represent scenario-based estimates rather than actual campaign results. The currency and units of the revenue and campaign cost variables should be confirmed before interpreting the financial outcomes.

## Tools & Technologies

- **Python** – Data analysis and machine learning.
- **Pandas & NumPy** – Data manipulation and processing.
- **Matplotlib & Seaborn** – Data visualization.
- **Scikit-learn** – Data preprocessing, model training, and evaluation.
- **XGBoost** – Gradient boosting model.
- **CatBoost** – Gradient boosting model.
- **LightGBM** – Gradient boosting model.
- **Google Colab / Jupyter Notebook** – Development environment.

## Business Recommendations

Based on the analysis, the company can consider the following actions:

1. Identify and prioritize customers with high predicted churn probabilities.
2. Develop targeted retention campaigns based on customer characteristics.
3. Provide personalized offers and promotions to high-risk customers.
4. Investigate potential equipment-related issues and declining usage patterns.
5. Conduct controlled retention experiments to measure campaign effectiveness.
6. Continuously monitor model performance and update the prediction system using new customer data.

## Conclusion

This project demonstrates how data analytics and machine learning can support customer retention strategies.

By analyzing customer behavior and evaluating multiple predictive models, the project identifies Decision Tree as the initial model for churn-risk screening, achieving a Recall of 68.84%.

The predicted churn-risk segments can help businesses prioritize retention efforts, while the financial simulation illustrates the potential economic benefits of successful retention campaigns.

Ultimately, the goal is to transform customer data into actionable business insights, helping companies make more informed decisions, improve customer retention, and protect recurring revenue.

---

**Project Focus:** Customer Churn Analysis | Exploratory Data Analysis | Machine Learning | Predictive Analytics | Business Impact Simulation
