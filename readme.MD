🍽️ Zomato Restaurant Data Analysis – EDA & Feature Engineering

📌 Overview

This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering on the Zomato restaurant dataset.
The dataset contains details about restaurants from multiple countries, including ratings, cuisines, cost, and more.

The main objectives are:

Understanding restaurant trends across different countries

Identifying factors influencing ratings and pricing

Preparing a clean dataset for further machine learning tasks


📂 Dataset

zomato.csv – Restaurant details dataset

Country-Code.xlsx – Mapping of country codes to country names

Key Columns:

Restaurant Name – Name of the restaurant

Country Code – Numerical code representing the country

City – City where the restaurant is located

Cuisines – Types of cuisines served

Average Cost for two – Average price for two people

Currency – Local currency

Has Table booking – Yes/No

Has Online delivery – Yes/No

Aggregate rating – Restaurant rating score

🔍 Steps Performed
1. Data Loading & Merging

Loaded Zomato dataset and Country code dataset

Merged them using the Country Code column

2. Exploratory Data Analysis (EDA)

Checked data types, null values, and duplicates

Visualized distribution of ratings, cost, and cuisines

Analyzed top cuisines, cities, and countries by restaurant count

Studied correlation between features like Aggregate rating and Average Cost

3. Data Cleaning

Filled missing values in Cuisines and other columns

Removed irrelevant or duplicate records

Standardized column names for better readability

4. Feature Engineering

Added Price_Category based on Average Cost for two

Converted Has Table booking and Has Online delivery to binary values

Extracted number of cuisines from the Cuisines column


📊 Tools & Libraries Used

Python

Pandas – Data manipulation

NumPy – Numerical computations

Matplotlib & Seaborn – Visualization

Jupyter Notebook – Code execution & analysis

📈 Insights

Most restaurants are concentrated in India

North Indian is the most common cuisine

High-rated restaurants often have online delivery available

Average cost and ratings vary significantly by country and city

🚀 Future Scope

Build a restaurant recommendation system

Use ML models to predict restaurant ratings

Perform sentiment analysis on customer reviews
