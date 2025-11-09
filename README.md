## 🛣️ Traffic Volume Prediction using Random Forest Regressor

📘 **Project 4 — Internship at Supreme Softs**

---

### 📄 Project Overview

This project predicts **road traffic volume** using machine learning based on **weather, time, and environmental conditions**.
By analyzing historical data such as temperature, humidity, rainfall, and pollution index, the model forecasts expected traffic levels at a given time and location.
This helps **transport departments** and **urban planners** optimize road management and reduce congestion.

---

### 🚀 Technologies Used

* **Python**
* **Pandas** – data cleaning and preprocessing
* **NumPy** – numerical computations
* **Matplotlib & Seaborn** – data visualization
* **Scikit-learn** – Random Forest Regressor, data scaling, and evaluation

---

### 🔍 Key Steps

#### **Data Loading & Preparation**

* Used `Train.csv` from the Kaggle Traffic Volume Prediction dataset.
* Cleaned missing values and encoded categorical columns such as *weather_type*, *is_holiday*, and *weather_description*.
* Extracted temporal features: `hour`, `dayofweek`, and `month`.

#### **Feature Scaling**

* Standardized all numerical features using **StandardScaler** for balanced model learning.

#### **Model Training (Random Forest Regressor)**

* Split data into 80% train and 20% test sets.
* Trained a **Random Forest Regressor** to learn patterns between traffic volume and influencing factors.
* Achieved high performance with **R² = 0.94** and **MSE ≈ 2.29 × 10⁵**.

#### **Feature Importance Analysis**

* Identified key drivers of traffic:

  * `hour` → Most influential
  * `dayofweek`, `temperature`, `month`, and `rain_p_h`
* Visualized feature importance using bar and lollipop charts.

#### **Model Evaluation**

* Compared **actual vs predicted** traffic volumes using a two-line plot:

  * 🔵 Blue – Actual values
  * 🟠 Orange – Predicted values
* Blue overlay confirmed strong prediction accuracy.

#### **Visualization**

* Histogram & boxplots for numerical features
* Feature importance chart
* Actual vs Predicted Traffic Volume graph

---

### 📁 Files Included

* `RoadTraffic_Prediction_Model.ipynb` — Google Colab notebook with complete implementation
* `Train.csv` — Training dataset
* `Test.csv` — Testing dataset
* Dataset Link: [Traffic Volume Prediction Dataset (Kaggle)](https://www.kaggle.com/competitions/traffic-volume-prediction)

---

### 🎯 Outcome

* Built a reliable **traffic volume prediction system** using Random Forest Regressor.
* Discovered **hour and day of week** as major determinants of traffic.
* Created visual tools to interpret and explain model behavior effectively.
* Model can be adapted for **real-time traffic monitoring and congestion prediction** in smart-city projects.
