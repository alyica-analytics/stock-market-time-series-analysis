# Stock Market Growth and Stability Analysis
A Python time series analysis project that examines five years of historical stock data to identify companies with the strongest balance of growth and stability. 
## Project Overview
This project analyzes five years of historical stock market data for large publicly traded companies to identify which companies showed the strongest growth while maintaining price stability. The analysis compares company performance using daily return volatility, stock price appreciation, and an overall ranking that balances growth and stability, implemented in Python with financial performance metrics. 
## Interactive Dashboard
An interactive dashboard that visualizes stock market data to examine price trends, compare stock performance, and explore changes over time.

[View the Stock Market Time Series Analysis Dashboard on Tableau Public](https://public.tableau.com/views/StockMarketAnalysisGrowthStability/StockMarketAnalysisGrowthStability?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
## Business Question
**Which companies experienced the most growth and stability over the past five years?**
## Dataset
**Source:** Kaggle - Massive Yahoo Finance Dataset
**Time Period:** November 2018 - November 2023
**Original Dataset Size:** 602,962 rows x 9 columns
**Companies Included:** 491

To ensure fair and accurate comparisons, the companies without a complete five year trading history were removed from the analysis, resulting in a final dataset of **458 companies**. 
## Tools Used
- Python
- Jupyter Notebook
- Visual Studio Code
- Pandas
- Seaborn
- Matplotlib
## Data Preparation
The dataset was prepared by:
- Importing and exploring the dataset.
- Converting the Date column to a datetime format.
- Checking for missing values.
- Checking for duplicate data.
- Identifying companies with incomplete trading histories.
- Filtering the dataset to include only companies with complete five year data.
## Data Analysis Performed
This project includes:
- Historical stock performance analysis.
- Growth percentage calculations.
- Daily return calculations.
- Volatility (stability) analysis for identifying companies with the most price stability.
- Overall company ranking based on growth and stability.
- Data visualizations that illustrate the relationship between growth and stability for the companies.
## Key Findings
- NVDA recorded the highest stock growth performance over the five year period.
- CHT recorded the lowest volatility rate over the five year period.
- Most companies experienced moderate growth performance and relatively low volatility, while a few exceptions exhibited strong and weak growth performance and volatility as outliers. 
- Overall TRI, AJG, COST, NVO, MMC, RSG, LIN, PGR, PCAR, and BRO showed the most growth performance while maintaining price stability over the five year period. 
## Visualizations
This notebook includes 4 visualizations demonstrating:
- Top 10 Companies by Stock Percentage
- Top 10 Most Stable Companies by Volatility
- Stock Growth vs Stability 
- Top 10 Companies by Overall Performance
## Conclusion
This project demonstrates a complete time series analysis workflow, including data cleaning and preparation, exploratory data analysis (EDA), visualization, and business insights. The findings identify the companies with the strongest long-term growth performance while maintaining the most stability, providing the most insight into overall performance across the five year period. 
