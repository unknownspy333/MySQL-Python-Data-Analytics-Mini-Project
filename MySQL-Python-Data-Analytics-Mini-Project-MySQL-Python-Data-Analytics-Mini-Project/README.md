# MySQL + Python Data Analytics Mini-Project

A end-to-end data analytics project that takes a flat retail sales dataset, normalizes it into a relational MySQL database, and analyzes it with Python to produce business-focused visualizations.

## Overview

This project works with the classic Superstore-style sales dataset (~10,000 order line items) and walks through the full pipeline:

1. **Load** raw CSV data into a single staging table in MySQL
2. **Normalize** the flat table into a proper relational schema (3NF)
3. **Verify** the migration for data integrity and measure storage efficiency gains
4. **Query & visualize** the normalized data using Python (`pymysql`, `pandas`, `matplotlib`, `seaborn`) to surface business insights

## Dataset

`mini_project_store.csv` — retail order data with ~9,994 rows and 21 columns, including order/ship dates, customer info, location, product details, sales, quantity, discount, and profit.

## Database Design

The raw data is normalized into 5 relational tables:

| Table | Description |
|---|---|
| `raw_store_data` | Staging table holding the original flat CSV data |
| `customers` | Unique customers and their segment |
| `locations` | Unique country/state/city/postal code/region combinations |
| `products` | Unique products with category and sub-category |
| `orders` | One row per order, linked to a customer and a location |
| `order_items` | Line-item detail (junction table) linking orders to products, with sales/quantity/discount/profit |

An entity-relationship diagram and write-up of the design are included in `Mini Porject-ER and Visualizations.docx`.

The full schema, data migration, and integrity/storage-efficiency verification queries live in [`miniproject.sql`](./miniproject.sql).

## Analysis & Visualizations

All analysis is done in [`Miniproject.ipynb`](./Miniproject.ipynb), which connects to the MySQL database and produces the following:

1. **Sales & Profit by Category** — compares revenue and profitability across product categories
2. **Regional Performance** — sales/profit distribution and top-performing states by region
3. **Customer Segmentation** — customer count, sales contribution, and average order value by segment
4. **Time Series Analysis** — monthly sales/profit trends, order volume, and sales-profit correlation
5. **Region × Segment Analysis** — heatmaps combining regional and customer-segment performance

Key findings (details in the accompanying write-up):
- Technology leads in sales but Office Supplies shows more stable profit margins
- The West region is the strongest market, contributing over 30% of total sales at a ~15% profit margin
- Consumer is the largest customer segment by volume, while Home Office has the highest average order value
- Sales and profit show a strong positive correlation (~0.72), with clear year-end seasonal peaks

## Tech Stack

- **Database:** MySQL
- **Python libraries:** `pymysql`, `pandas`, `matplotlib`, `seaborn`, `numpy`, `python-dotenv`

## Setup & Usage

1. **Set up the database**
   - Create a MySQL instance and run [`miniproject.sql`](./miniproject.sql) to create the schema and tables.
   - Load `mini_project_store.csv` into the `raw_store_data` staging table (e.g. via `LOAD DATA INFILE` or MySQL Workbench's import wizard), then run the remaining `INSERT ... SELECT` statements in the script to populate the normalized tables.

2. **Configure credentials**
   - Create a `.env` file in the project root with:
     ```
     MYSQL_PASSWORD=your_mysql_password
     ```
   - Update the connection variables in the notebook (`endpoint`, `username`, `port`, `database`) if your setup differs from the defaults (`127.0.0.1`, `root`, `3306`, `mini_project`).

3. **Install dependencies**
   ```bash
   pip install pymysql pandas matplotlib seaborn numpy python-dotenv
   ```

4. **Run the analysis**
   - Open and run [`Miniproject.ipynb`](./Miniproject.ipynb) in Jupyter to reproduce the queries and visualizations.

## Repository Structure

```
.
├── miniproject.sql                          # Schema creation, data migration, verification queries
├── Miniproject.ipynb                         # Python analysis & visualizations
├── mini_project_store.csv                    # Source dataset
├── Mini Porject-ER and Visualizations.docx   # ER diagram and insights write-up
└── README.md
```

## Author

Shuhan Yang — ECON 443 Python Data Analytics Mini-Project
