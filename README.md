Stock & Revenue Data Analysis Dashboard (Tesla & GameStop)

Project Overview
This project extracts, processes, and visualizes historical stock prices and quarterly revenue data for Tesla (TSLA) and GameStop (GME). By comparing stock price trends against actual quarterly company revenue, the dashboard provides a visual comparison between market valuation and financial performance.

Key Features & Workflow
1. Financial Data Extraction (`yfinance`):
   Retrieved historical stock prices (Open, High, Low, Close, Volume) using the `yfinance` Python library.
2. Web Scraping (`BeautifulSoup` & `requests`):
   Scraped quarterly revenue tables from HTML web pages, cleaned raw text formatting (removing currency symbols and commas), and handled missing values.
3. Data Cleaning & Preprocessing (`pandas`):
   Standardized dates, converted numeric string fields to floats, and structured clean DataFrames for visual plotting.
4. Interactive Dashboard Visualization (`Plotly`):
   Built dual-axis interactive line graphs using Plotly subplots to compare stock close prices and quarterly revenues on shared timelines.

Tech Stack
Language: Python
Libraries: `yfinance`, `pandas`, `requests`, `beautifulsoup4`, `plotly`
Environment: Jupyter Notebook

Author : 
Lakshaya K 
III B.Sc Data Science
