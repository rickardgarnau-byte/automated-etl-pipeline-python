# Sakila BI & ETL Pipeline

Business Intelligence analysis and ETL pipeline built on the Sakila movie rental database using DuckDB, Pandas, and Evidence.

---

## Tech Stack

- **DuckDB** – Analytical SQL engine
- **Pandas** – Data manipulation & analysis
- **Matplotlib** – Data visualization
- **Evidence** – BI dashboard framework
- **Jupyter Notebook** – Interactive analysis

---

## Project Structure

```
├── dashboard/
│   ├── pages/
│   │   ├── index.md              # Evidence dashboard home
│   │   └── sakila.md             # Sakila dashboard page
│   ├── sources/                  # Evidence data sources
│   └── evidence.config.yaml      # Evidence configuration
├── data/
│   └── sakila.db                 # DuckDB database
├── sql/
│   └── load_sakila.sql           # Database ingestion script
└── sakila-bi-etl-pipeline.ipynb  # Main analysis notebook
```

---

## Analysis Overview

### Task 1 – SQL Queries & Exploration

| Query | Description |
|-------|-------------|
| a | Movies longer than 3 hours |
| b | Title search using `ILIKE '%love%'` |
| c | Descriptive statistics on film length (min, avg, median, max) |
| d | Top 10 most expensive movies per rental day |
| e | Top 10 actors by number of movies |
| f1 | Actor with most appearances per genre |
| f2 | Top 5 countries by number of registered customers |
| f3 | Revenue breakdown by movie rating |
| f4 | Employee of the Month by total processed payments |
| f5 | Movies customers keep the longest on average before returning |

### Task 2 – Visualizations

- **Top 5 customers by total spend** — horizontal bar chart
- **Total revenue per film category** — horizontal bar chart

---

## Dashboard

Interactive BI dashboard built with Evidence, featuring filterable sales data by category and year.

---

## Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/rickardgarnau-byte/automated-etl-pipeline-python
cd automated-etl-pipeline-python

# 2. Install Python dependencies
pip install duckdb pandas matplotlib jupyter

# 3. Run the notebook
jupyter notebook sakila-bi-etl-pipeline.ipynb

# 4. Run the dashboard
cd dashboard
npm install
npm run dev
```

---

## Author

Rickard Garnau
