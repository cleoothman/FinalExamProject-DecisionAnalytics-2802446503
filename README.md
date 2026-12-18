# Supply Chain & Revenue Optimization
### Pricing, Demand Forecasting, and Profit Optimization in Supermarket Vegetable Sales

## 1. Project Overview
This project applies Decision Analytics techniques to support data-driven decisions in supermarket operations. Using historical vegetable sales data, the project analyzes price-demand relationships, forecasts future demand, and determines optimal production quantities to maximize gross profit.

## 2. Business Objectives
The project addresses three key business questions:
- **Descriptive:** How does product price influence sales volume?
- **Predictive:** How can future vegetable demand be forecasted for the next 12 weeks?
- **Prescriptive:** What is the optimal production quantity to maximize profit under resource constraints?

## 3. Dataset
- **Source:** Kaggle – Supermarket Sales Dataset
- **Link Dataset:** https://www.kaggle.com/datasets/yapwh1208/supermarket-sales-data
- **Data Period:** July 2020 – June 2023
- **Data Focus:** Vegetable prices, sales volume, and demand.

## 4. Analytical Methods & Key Findings

**Descriptive Analytics – Simple Linear Regression (SLR)**
- Analyzed the relationship between Broccoli prices and sales volume.
- Estimated price elasticity: **-0.79**.

**Predictive Analytics – SARIMA**
- Forecasted vegetable demand for the next 12 weeks.
- Model evaluation (MAE): **616.41 kg**.

**Prescriptive Analytics – Linear Programming**
- Optimized production quantities under raw material, labor, and production constraints.
- Total optimal production: **2,221.06 kg**.
- Maximum gross profit: **RMB 5,989.07**.

## 5. Tools & Technologies
- **Programming:** Python
- **Environment:** Google Colab
- **Data Processing:** Pandas, NumPy
- **Statistical Analysis:** Scikit-learn
- **Forecasting:** Statsmodels
- **Optimization:** SciPy
- **Visualization:** Matplotlib, Seaborn

## 6. Project Deliverables
- Python Notebook (`.ipynb`)
- Final Project Report (`.pdf`)
- Presentation Slides (`.pdf`)

## 7. Project Information
**Course:** Decision Analytics  
**Institution:** BINUS University  
**Project Type:** Academic Final Project
