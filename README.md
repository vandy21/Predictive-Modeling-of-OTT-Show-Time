# 📊 Content Viewership Prediction using Linear Regression

## 🚀 Project Overview
This project focuses on building a predictive model to estimate **first-day content viewership** based on multiple influencing factors such as visitors, trailer views, seasonality, and release timing.

The goal is to identify **key drivers of content success** and provide **actionable business insights**.

---

## 👨‍💻 Author
**Vandana Kumari**

This project is part of my practical data science work, focused on applying predictive modeling to real-world business problems.

---

## 📁 Dataset Description
The dataset contains **1000 rows and 8 features** including:

- `visitors` – Weekly platform visitors (in millions)
- `ad_impressions` – Total ad impressions (in millions)
- `major_sports_event` – Binary indicator (0/1)
- `genre` – Content genre
- `dayofweek` – Release day
- `season` – Release season
- `views_trailer` – Trailer views (in millions)
- `views_content` – First-day content views (target variable)

---

## 🔍 Exploratory Data Analysis (EDA)

Key findings:

- 📈 Strong positive correlation between **trailer views and content views (0.75)**
- 📅 Higher engagement observed on **weekends and mid-week releases**
- ☀️ **Summer season** shows highest average viewership
- 📊 Ad impressions show **weak correlation** with actual views  

---

## ⚙️ Data Preprocessing

- No missing values found
- Outliers handled using **log transformation**
- Categorical variables encoded using **one-hot encoding**
- Train-test split: **70% training / 30% testing**

---

## 📉 Model Used

### Linear Regression (OLS)

- Applied on log-transformed target variable
- Checked assumptions:
  - Linearity ✅
  - Normality ✅
  - Homoscedasticity ✅
  - No multicollinearity ✅

---

## 📊 Model Performance

### Training Performance
- R²: **0.773**
- RMSE: **0.033**
- MAE: **0.026**
- MAPE: **~7.1%**

### Test Performance
- R²: **0.753**
- RMSE: **0.034**
- MAE: **0.028**
- MAPE: **~7.5%**

👉 The model explains ~75–77% variance, indicating a strong predictive capability.

---

## 📌 Key Insights

- 🎬 **Trailer views** are the strongest predictor of content success  
- 👥 More **visitors = more content views**  
- 📅 Best release days: **Saturday, Sunday, Wednesday**  
- ⚠️ **Major sports events reduce content engagement**  
- 🌤️ Seasonal trends impact performance significantly  

---

## 💡 Business Recommendations

- Invest in **high-quality trailers & promotion**
- Schedule releases on **high-performing days**
- Avoid launching content during **major sports events**
- Focus marketing efforts during **summer & high-engagement periods**
- Increase platform traffic through campaigns & partnerships

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Statsmodels / Scikit-learn

---

## 📈 Future Improvements

- Try advanced models (Random Forest, XGBoost)
- Add user-level behavioral data
- Deploy as a web-based prediction tool
- Real-time analytics integration

---

## 🤝 Contributing
Feel free to fork the repo and improve the model or add new features.

---

## 📬 Contact
For collaboration or business inquiries, connect via GitHub or reach out to RudraX HealthTech.
