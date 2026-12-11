# ✈️ SkyPulse — Flight Price Prediction & Real-Time Fare Estimator

An end-to-end Machine Learning project (`PRCP-1025-FlightPricePrediction`) that analyzes historical domestic airline data, trains and evaluates multiple regression models, and deploys an interactive **Streamlit** web application for real-time flight ticket price estimation and multi-carrier comparison.

---

## 📌 Project Overview

Airline ticket prices fluctuate heavily based on carrier tier, route demand, number of layovers, departure/arrival windows, and travel dates. This project covers the complete data science lifecycle:

1. **Exploratory Data Analysis (EDA):** Uncovered pricing trends across airlines, routes, layover counts, and seasonal travel dates, identifying a right-skewed price distribution driven by premium Business Class fares.
2. **Data Cleaning & Preprocessing:** Handled missing values and duplicate records, standardized city names (`New Delhi` → `Delhi`), filtered impossible duration anomalies (e.g., `5m`), and preserved valid high-fare Business Class outliers.
3. **Feature Engineering:** Decomposed dates into day, month, and weekday; extracted departure/arrival hours and minutes; parsed text durations into numeric hours, minutes, and total duration in minutes; mapped ordinal stop counts; and eliminated multicollinear/sparse columns (`Route`, `Additional_Info`).
4. **Model Training & Bundling:** Trained and compared regression models, bundling the winning **Random Forest Regressor** along with exact feature column alignment via **Joblib**.
5. **Real-Time Web App Deployment:** Built an interactive, dark-mode **Streamlit** dashboard featuring instant fare recalculation, an e-ticket boarding pass summary card, and a live price comparison chart across all airlines.

---

## 🛠️ Tech Stack

* **Language:** Python 3.11+
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn, Streamlit Charts
* **Machine Learning & Serialization:** Scikit-Learn, Joblib
* **Web Application Framework:** Streamlit

---

## 📂 Repository Structure

```text
├── PRCP-1025-FlightPricePrediction.ipynb   # Complete EDA, preprocessing, feature engineering & modeling notebook
├── app.py                                  # Real-time Streamlit web application
├── flight_price_bundle.joblib              # Serialized Random Forest model + feature column metadata
├── requirements.txt                        # Python dependencies for local setup & cloud deployment
└── README.md                               # Project documentation
