# Historical Stock & Revenue Data Analysis Dashboard (TSLA & GME)

## Project Overview
This project analyzes historical stock performance and quarterly revenue trends for **Tesla (TSLA)** and **GameStop (GME)** to evaluate valuation behavior relative to top-line revenue growth. Built as part of the **IBM Data Analyst Professional Certificate**, the workflow combines financial API extraction, HTML web scraping, data cleaning, and dual-panel visualization in Python.

## Key Objectives & Workflow
1. **Stock Price Extraction (`yfinance`):** Extracted maximum-period historical daily trading data (`Date`, `Open`, `High`, `Low`, `Close`, `Volume`) for Tesla (`TSLA`) and GameStop (`GME`).
2. **Quarterly Revenue Web Scraping (`requests` & `BeautifulSoup`):** Parsed HTML financial tables to extract historical quarterly revenue records for both companies.
3. **Data Cleaning & Transformation (`pandas`):** Standardized date formats, stripped currency symbols (`$`) and thousands separators (`,`), removed null or empty records, and validated schema integrity.
4. **Comparative Dashboard Visualization (`matplotlib`):** Built synchronized two-panel time-series dashboards comparing historical share price against quarterly revenue through June 2021.

## Tech Stack
* **Language:** Python 3
* **Libraries:** `yfinance`, `pandas`, `requests`, `BeautifulSoup` (`bs4`), `matplotlib`
* **Environment:** Jupyter Notebook
