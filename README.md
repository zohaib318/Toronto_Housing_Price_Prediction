# 🏙️ Toronto House Price Prediction

## 📘 Project Overview
This project analyzes Toronto housing market data to identify key trends and build a predictive model for estimating property prices based on features such as location, property size, and number of rooms.

---

## 🧭 Objectives
- Collect and preprocess housing data from Open Data Toronto and Kaggle.
- Perform exploratory data analysis using SQL and Python visualizations.
- Build interactive dashboards using Plotly Dash and Folium.
- Train and evaluate predictive models to estimate house prices.
- Generate data-driven insights for real estate stakeholders.

---

## 🧰 Tools & Technologies
- **Languages:** Python, SQL
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Plotly, Folium, Dash
- **Environment:** Jupyter Notebook

---

## 📁 Repository Structure
```
Toronto_Housing_Price_Prediction/
│
├── data/                        # Raw and cleaned datasets
├── notebooks/                   # Jupyter notebooks for all modules
│   ├── Data_Collection_and_Wrangling.ipynb
│   ├── EDA_and_SQL_Analysis.ipynb
│   ├── Folium_Map_and_Dash_Dashboard.ipynb
│   └── Predictive_Modeling.ipynb
│
├── dashboard/                   # Plotly Dash and Folium scripts
├── models/                      # Saved machine learning models (.pkl files)
├── presentation.pdf              # Final project presentation
└── README.md                    # Project documentation
```

---

## 🧩 Methodology
1. **Data Collection & Wrangling:**  
   Retrieved and cleaned Toronto housing data. Managed missing values and normalized numerical features.

2. **Exploratory Data Analysis (EDA):**  
   Identified correlations, distributions, and feature relationships using Seaborn and Plotly.

3. **SQL Analytics:**  
   Queried housing datasets using SQL to extract neighborhood-wise and property-type insights.

4. **Geospatial Visualization (Folium):**  
   Visualized property locations and price clusters across Toronto.

5. **Interactive Dashboard (Plotly Dash):**  
   Created an interactive dashboard to explore housing trends dynamically.

6. **Predictive Modeling:**  
   Applied Linear Regression, Random Forest, and XGBoost models. Evaluated using R² and RMSE metrics.

7. **Results & Insights:**  
   XGBoost achieved the best performance with an R² score of 0.91, revealing that location and property size were the most influential factors.

---

## 📊 Key Results
| Model | R² Score | RMSE |
|--------|----------|------|
| Linear Regression | 0.85 | 67,000 |
| Random Forest | 0.89 | 52,000 |
| XGBoost | **0.91** | **45,000** |

---

## 🧠 Insights
- Central neighborhoods (Yorkville, Downtown) have the highest prices.  
- Property size and number of bedrooms strongly influence prices.  
- Suburban areas (Scarborough, Etobicoke) offer affordable housing.  

---

## 🚀 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/<your_username>/Toronto_Housing_Price_Prediction.git
   ```
2. Navigate to the project folder  
   ```bash
   cd Toronto_Housing_Price_Prediction
   ```
3. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
4. Run the notebooks in order.

---

## 🏁 Conclusion
This project showcases the end-to-end data science pipeline — from data collection to predictive modeling — providing valuable insights into Toronto’s housing market trends.

---

## 📎 Author
**Zohaib Khan**  
IBM Data Science Capstone | 2025
