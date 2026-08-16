# Google Play Store Data Analytics & Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Logistic%20Regression-orange)

**Google Play Store Data Analytics & Machine Learning** is an end-to-end data analysis project built using **Python, SQL, Power BI, and Scikit-learn**. It analyzes Google Play Store apps, identifies important business insights, visualizes app performance through an interactive dashboard, and uses Machine Learning to predict whether an app is likely to receive a high rating.

---

## # Features

- Data cleaning and preprocessing using Python and Pandas
- Exploratory Data Analysis (EDA)
- Analysis of app ratings, reviews, installs, categories, and pricing
- Free vs Paid app analysis
- SQL analysis using SQLite
- Interactive Power BI dashboard
- Category, Content Rating, and App Type filters
- Machine Learning classification using Logistic Regression
- App success probability prediction
- Model evaluation using Accuracy, Precision, Recall, and F1-score
- Confusion Matrix visualization
- Exported Machine Learning prediction results

---

## # Tech Stack

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Database:** SQLite
- **Query Language:** SQL
- **Business Intelligence:** Power BI
- **Machine Learning:** Scikit-learn
- **ML Model:** Logistic Regression
- **Development Environment:** Jupyter Notebook

---

## # Project Workflow

```text
Raw Google Play Store Dataset
            ↓
Data Cleaning & Preprocessing
            ↓
Exploratory Data Analysis (EDA)
            ↓
Business Questions & Key Insights
            ↓
SQL Analysis with SQLite
            ↓
Power BI Dashboard
            ↓
Machine Learning Preprocessing
            ↓
Logistic Regression Model
            ↓
Model Evaluation
            ↓
Success Probability Prediction
            ↓
Business Insights
```

---

## # Power BI Dashboard

The interactive Power BI dashboard provides a visual overview of Google Play Store app performance.

### Key Metrics

- **Total Apps:** 10.357K
- **Average Rating:** 4.19
- **Total Reviews:** ~4 Billion
- **Total Installs:** ~147 Billion

### Dashboard Visuals

- Number of Apps by Category
- Free vs Paid Apps
- Average Rating by Category
- Total Installs by Category

### Interactive Filters

- Category
- Content Rating
- App Type

---

## # Machine Learning

The Machine Learning section solves the following business problem:

> **Can we predict whether a Google Play Store app is likely to receive a high rating based on its characteristics?**

An app is classified as highly rated when:

```text
High Rated = Rating >= 4.0
```

The model uses the following features:

```text
Category
Type
Reviews
Installs
Size_MB
Price
```

The classification model used is:

```text
Logistic Regression
```

---

## # Model Performance

The Logistic Regression model achieved:

```text
Accuracy: 67.13%
```

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

The model also generates a probability representing how likely an app is to be classified as highly rated.

---

## # Prediction Output

The Machine Learning model generates the following prediction fields:

```text
Actual_High_Rated
Predicted_High_Rated
High_Rated_Probability
Success_Probability_%
```

The prediction results are exported to:

```text
google_play_store_ml_predictions.csv
```

---

## # Business Insights

- Free apps represent the majority of apps in the dataset
- The number of available apps varies significantly across categories
- Some categories generate substantially more installs than others
- Reviews and installs provide useful indicators of app engagement
- Several high-potential predictions appeared in categories such as Productivity, Communication, Personalization, Photography, Shopping, Family, and Books & Reference
- Machine Learning can provide additional support when evaluating potential app performance
- Predicted probabilities are model estimates and should not be interpreted as guaranteed outcomes

---

## # Project Structure

```text
Google-Play-Store-Analytics/
├── Google Play Store Analysis.ipynb
├── google_play_store_dataset.csv
├── google_play_store_cleaned.csv
├── google_play_store.db
├── Google_Play_Store_Dashboard.pbix
├── google_play_store_ml_predictions.csv
└── README.md
```

---

## # Skills Demonstrated

- Python Programming
- NumPy
- Pandas
- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Data Visualization
- SQL
- SQLite
- Power BI
- Dashboard Development
- Machine Learning
- Logistic Regression
- Model Evaluation
- Business Intelligence
- Data Storytelling

---

## # Author

**Dinesh Singh Dhami**

- Website: https://dineshsinghdhami.com.np
- GitHub: https://github.com/dineshsinghdhami1
- LinkedIn: https://www.linkedin.com/in/dineshsinghdhami1
- Email: dineshsinghdhamidsd@gmail.com
