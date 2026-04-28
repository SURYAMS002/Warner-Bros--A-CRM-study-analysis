# Warner-Bros--A-CRM-study-analysis

## CRM Analytics & Churn Prediction in Streaming Industry

### Warner Bros vs Netflix – Customer Relationship Management Study

## Project Overview

This project analyzes Customer Relationship Management (CRM) strategies in the streaming industry by comparing Warner Bros Discovery and Netflix.

Despite owning strong franchises like DC Universe, Harry Potter, HBO, and Game of Thrones, Warner Bros faces higher subscriber churn (6–7%) compared to Netflix (2–3%).

The study combines franchise analysis, machine learning churn prediction, survey insights, and CRM gap analysis to understand why Netflix achieves better customer retention.

The Random Forest model achieved 94% accuracy and ROC-AUC of 0.99, identifying watch hours and last login recency as major churn predictors.

---

## Objectives

- Analyze Warner Bros franchise strength
- Identify customer churn drivers
- Compare Warner Bros and Netflix CRM systems
- Study customer perception through surveys
- Build an interactive Streamlit dashboard

---

## Data Sources

### Warner Bros Movie Dataset (TMDB)

Used for franchise and movie performance analysis.

Features:

- Revenue
- Budget
- Popularity
- Ratings
- Release Year

### Netflix Customer Churn Dataset

Used for churn prediction.

Features:

- Watch Time
- Subscription Type
- Payment Method
- Last Login
- Engagement Level
- Churn Status

### Survey Dataset

Used to study customer perception.

Topics:

- Brand familiarity
- Personalization
- Loyalty
- Recommendation quality

---

## Methods Used

### Data Analysis

- Descriptive Statistics
- Correlation Analysis
- Cross-tabulation
- Data Visualization

### Machine Learning Models

- Logistic Regression
- Random Forest
- XGBoost

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- ROC-AUC
- Feature Importance

---

## Key Outputs

### Best Model Performance

Random Forest performed best:

- Accuracy: 94%
- ROC-AUC: 0.99

### Major Churn Drivers

- Last login recency
- Total watch hours
- Daily watch time
- Payment behavior
- Subscription type

### CRM Gap Found

Netflix performs better in:

- Personalization
- Churn Prediction
- Recommendation Systems
- Customer Data Integration
- Engagement Tracking

### Survey Result

Users strongly prefer Netflix for:

- Better recommendations
- Stronger personalization
- Higher long-term loyalty

---

## What We Reached

The project proved that strong content alone does not guarantee customer retention.

Warner Bros has strong franchises but weak CRM implementation.

Netflix succeeds because of:

- AI-driven personalization
- Predictive churn systems
- Unified customer data
- Proactive retention strategies

CRM maturity is the real competitive advantage.

---

## Research Gaps Filled

This project filled gaps by combining:

- CRM theory
- Churn prediction
- Survey validation
- Competitive benchmarking

instead of studying them separately.

It also provided practical business recommendations instead of only theoretical conclusions.

---

## Recommendations

- AI-driven churn prediction
- Unified customer data platform
- Hyper-personalized recommendations
- Warner Pass loyalty program
- Proactive customer engagement

These can help Warner Bros reduce churn and improve long-term customer loyalty.

---

## Tech Stack

### Programming

- Python
- Pandas
- NumPy

### ML

- Scikit-learn
- XGBoost
- Random Forest

### Visualization

- Matplotlib
- Seaborn
- Plotly

### Dashboard

- Streamlit

---

## Run the Project

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost streamlit plotly
