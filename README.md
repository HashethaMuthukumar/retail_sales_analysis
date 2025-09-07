# Retail Sales Analytics & Forecasting

## Project Overview
This project analyzes and forecasts retail sales data using **Python, Pandas, Scikit-learn, and Power BI**.  
The goal is to clean raw sales data, engineer time-series features, train a machine learning model, and visualize **actual vs predicted sales** in an interactive dashboard.

---

##  Project Structure
retail_sales_analytics/
│── data/raw/ # Original datasets
│── data/processed/ # Cleaned & processed datasets
│── notebooks/ # Jupyter notebooks (ETL + ML)
│── reports/ # Power BI screenshots
│── README.md # Project documentation
│── requirements.txt # Dependencies


---

## Workflow
1. **Data Cleaning & Preprocessing**  
   - Renamed inconsistent column names (`venda → sale`, `estoque → stock`, `preco → cost`)  
   - Removed duplicates & negative sales values  
   - Standardized date formats  

2. **Feature Engineering**  
   - Created lag features (`lag_1, lag_2, lag_3`)  
   - Rolling averages (`roll_3, roll_6`)  
   - Train-validation split (80-20)  

3. **Machine Learning Model**  
   - Model: **Random Forest Regressor** and **mean_squared_error**
   - Evaluation metric: **RMSE**  

4. **Visualization**  
   - Built **Power BI dashboard** to visualize:  
     - Actual vs Predicted Sales  
     - RMSE card (model performance)  
     - Total sales KPI  
     - Sales trends  

---

## Power BI Dashboard
![Dashboard Screenshot](reports/powerbi_dashboard_screenshot.png)

---

## Results
- Model RMSE: ~ 1647.2919333510176   
- Dashboard enables business users to track **real vs forecasted performance**  

---

## Tech Stack
- **Python** (Pandas, NumPy, Scikit-learn)  
- **Power BI** (dashboard visualization)  
- **Jupyter Notebook** (data exploration & modeling)  

---

## Future Improvements
- Try advanced forecasting models (XGBoost, Prophet, LSTM)  
- Deploy as a web app using **Streamlit/Flask**  
- Automate data pipeline with **Airflow**  

---

## Author
**Hashetha Muthukumar**  
Master’s in Computer Science @ University of Illinois Springfield

## Acknowledgments
- Dataset sourced from [Kaggle Retail Sales Forecasting](https://www.kaggle.com/)  
- Developed with guidance and brainstorming support using AI (ChatGPT)  


