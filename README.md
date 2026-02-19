# Sakila BI & ETL Pipeline

Business Intelligence analysis and ETL pipeline built on the Sakila movie rental database using DuckDB, Pandas and Evidence.

## Tech Stack

- **DuckDB** – Analytical SQL engine
- **Pandas** – Data manipulation & analysis
- **Matplotlib** – Data visualization
- **Evidence** – BI dashboard framework
- **Jupyter Notebook** – Interactive analysis

## Project Structure

```
├── dashboard/
│   ├── pages/
│   │   ├── index.md          # Evidence dashboard home
│   │   └── sakila.md         # Sakila dashboard page
│   ├── sources/              # Evidence data sources
│   └── evidence.config.yaml  # Evidence configuration
├── data/
│   └── sakila.db             # DuckDB database
├── sql/
│   └── load_sakila.sql       # Database ingestion script
└── sakila-bi-etl-pipeline.ipynb  # Main analysis notebook
```

## Analysis Overview

### Task 1 – SQL Queries & Exploration

- Movies longer than 3 hours
- Title search with ILIKE
- Descriptive statistics (min, avg, median, max)
- Top 10 most expensive movies per rental day
- Top 10 actors by number of movies
- Genre breakdown per actor
- Customer distribution by country
- Revenue by movie rating
- Employee of the Month by total sales
- Average rental duration per movie

### Task 2 – Visualizations

- Top 5 customers by total spend (bar chart)
- Total revenue per film category (bar chart)

### Dashboard

Interactive BI dashboard built with Evidence, featuring filterable sales data by category and year.

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/rickardgarnau-byte/automated-etl-pipeline-python/tree/main
cd automated-etl-pipeline-python

# 2. Install dependencies
pip install duckdb pandas matplotlib jupyter

# 3. Run the notebook
jupyter notebook sakila-bi-etl-pipeline.ipynb

# 4. Run the dashboard
cd dashboard
npm install
npm run dev
```
