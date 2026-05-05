# Walmart-Sales-Analysis-and-Demand-Forecasting
This project analyzes Walmart retail sales data to identify store performance, sales variability, and seasonal trends. It evaluates holiday impacts, quarterly growth, and monthly patterns, and builds a machine learning model to forecast demand, enabling data-driven retail decision-making.

🔹 Project Overview
This project focuses on analyzing Walmart retail sales data to uncover key business insights and build a predictive model for demand forecasting. The analysis includes identifying top-performing stores, understanding sales variability, evaluating seasonal trends, and examining the impact of holidays on sales.


🔹 Objectives
- Identify stores with maximum and minimum sales  
- Analyze sales variability using standard deviation  
- Calculate coefficient of variation for each store  
- Evaluate quarterly growth rate for Q3 2012  
- Compare holiday vs non-holiday sales performance  
- Provide monthly and semester-wise sales insights  
- Build a model to forecast future sales demand  


🔹 Dataset Description
The dataset contains historical sales data from Walmart stores.

**Features include:**
- `Store` – Store number  
- `Date` – Weekly sales date  
- `Weekly_Sales` – Sales amount  
- `Holiday_Flag` – Indicates holiday week (1 = Holiday, 0 = Non-Holiday)  
- `Temperature` – Temperature during the week  
- `Fuel_Price` – Fuel price  
- `CPI` – Consumer Price Index  
- `Unemployment` – Unemployment rate  


🔹 Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

 
🔹 Data Preprocessing
- Converted `Date` column to datetime format  
- Extracted new features: Month, Year, Quarter  
- Checked and handled missing values  
- Aggregated data for monthly and semester analysis  

🔹 Exploratory Data Analysis (EDA)

📌 Sales by Store
- Identified stores with highest and lowest total sales  

📌 Sales Variability
- Calculated standard deviation of sales for each store  
- Computed coefficient of variation to measure consistency  

📌 Quarterly Growth (Q3 2012)
- Analyzed growth trends across stores during Q3 2012  

📌 Holiday Impact
- Compared average sales during holiday and non-holiday periods  



🔹 Visualizations
The following visualizations were created to better understand the data:

- 📈 Monthly Sales Trends  
- 📊 Semester-wise Sales Distribution  
- 🏬 Store-wise Sales Comparison  
- 🎯 Holiday vs Non-Holiday Sales  


🔹 Key Insights
- Certain stores consistently outperform others in total sales  
- Some stores show high variability, indicating unstable performance  
- Holiday seasons generally drive higher sales compared to non-holiday periods  
- A few stores demonstrated strong growth during Q3 2012  
- Sales trends show seasonal patterns across months and semesters  



🔹 Demand Forecasting Model
A predictive model was built to forecast future sales.

Model Used: Linear Regression *(you can change this if needed)*  
Features Used: Historical sales, CPI, unemployment, temperature, fuel price  

Model Evaluation:
- Evaluated using metrics like RMSE and R² score  
- Model provides a reasonable estimate of future sales trends  



🔹 Results
- Successfully identified key sales trends and patterns  
- Built a forecasting model for future demand prediction  
- Provided actionable insights for business decision-making  

