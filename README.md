# Online Store Sales Analysis

SQL analysis of the public TheLook eCommerce dataset in BigQuery, showing which categories and customers drive revenue after cancelled and returned items are removed.

## Business question

Which products, categories, and customers bring in the most money?

## Data source

`bigquery-public-data.thelook_ecommerce`, a fictional online clothing store in BigQuery's public datasets. The queries use four tables: `users`, `orders`, `order_items`, and `products`.

Row counts below are from `results/Q1_row_count.csv`. The script header in `online_store_sales_analysis_queries.sql` records the run date as 22 October 2026. The public dataset is regenerated periodically, so a later run can differ slightly.

| Table | Rows |
| --- | --- |
| `users` | 100,000 |
| `orders` | 125,090 |
| `order_items` | 181,596 |
| `products` | 29,120 |

**Revenue rule:** revenue is `SUM(sale_price)` on `order_items` where `status NOT IN ('Cancelled', 'Returned')`. Q2, Q3, Q5, and Q6 all use this filter.

## Approach

Everything is BigQuery SQL in `online_store_sales_analysis_queries.sql`. The queries use `JOIN`, `GROUP BY`, `HAVING`, `DATE_TRUNC`, `SUM`, `AVG`, `COUNT`, and `ROUND`. Each question was run in the BigQuery console, and the outputs are the CSV files in `results/`.

| Query | What it answers | Output |
| --- | --- | --- |
| Q1 | How many rows are in each table? Includes short previews. | `results/Q1_row_count.csv` |
| Q2 | What is monthly revenue from February 2019 through September 2026? January 2019 and October 2026 are partial months and are left out. | `results/monthly_revenue.csv` |
| Q3 | Which 10 categories bring in the most revenue? Joins `products` to `order_items` on product id. | `results/top_categories.csv` |
| Q4 | How many orders are in each status? | `results/orders_by_status.csv` |
| Q5 | Which 10 customers spent the most? Joins `users` to `order_items` on user id. | `results/top_customers.csv` |
| Q6 | Does country change average item price? Keeps countries with at least 1,000 items sold (`HAVING COUNT(*) >= 1000`). | `results/avg_price_by_country.csv` |

## Key findings

Every figure below is taken from the CSV outputs. Q2, Q3, and Q5 round money to the nearest dollar (`ROUND(..., 0)`). Q6 rounds average price to two decimal places.

1. **Monthly revenue starts at $1,750 in February 2019 and ends at $374,857 in September 2026** (`results/monthly_revenue.csv`). Those two months are also the lowest and highest values in the file.
2. **18,931 orders are Cancelled and 12,545 are Returned**, out of 125,090 orders (`results/orders_by_status.csv` and `results/Q1_row_count.csv`). The other statuses are Shipped (37,301), Complete (31,398), and Processing (24,915).
3. **Outerwear & Coats lead category revenue at $1,008,047**, followed by Jeans at $932,640 and Sweaters at $635,594 (`results/top_categories.csv`).
4. **The top 10 customers spent between $1,318 and $1,651** (`results/top_customers.csv`). The highest is Darren Allen at $1,651. The tenth is David Morgan at $1,318.
5. **Average item price across the 11 countries in `results/avg_price_by_country.csv` runs from $58.67 to $60.85.** France is lowest at $58.67 (5,924 items). Japan is highest at $60.85 (3,311 items).

## Repo structure

```text
.
├── README.md
├── online_store_sales_analysis_queries.sql
└── results/
    ├── Q1_row_count.csv
    ├── avg_price_by_country.csv
    ├── monthly_revenue.csv
    ├── orders_by_status.csv
    ├── top_categories.csv
    └── top_customers.csv
```

## How to run

1. Open [BigQuery](https://console.cloud.google.com/bigquery) and create a free sandbox project.
2. Open a new query tab.
3. Copy one statement at a time from `online_store_sales_analysis_queries.sql` and run it. Comments in that file label Q1 through Q6.
4. Compare the result with the matching CSV in `results/`.

No local install is required. The CSV files are the outputs from the 22 October 2026 run.

## Limitations

- The store is synthetic, so the patterns may not match a real retailer.
- Q6 reports the average of item `sale_price` values.
- Q3, Q5, and Q6 have no date filter, so they include the partial month of October 2026. Q2 stops before that month.
- This is exploratory analysis. No statistical tests were run.
