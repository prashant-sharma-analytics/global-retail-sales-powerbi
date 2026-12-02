# Global Retail Sales Dashboard (Power BI)

A 3-page Power BI report that shows how a global fashion retailer's sales, profit and units sold changed from 2023 to 2024, by country, category, customer segment and payment method.

![Sales page](Screenshots/01-sales.png)

## Business question

Where is the business growing, which customer segments bring in the most revenue and profit, and how does 2024 compare with 2023?

## Dataset

- Source: public global fashion retail dataset from Kaggle (2 years of data, 2023–2024, 6 CSV files)
- Tables: transactions, customers, products, stores, employees, discounts
- Size: 6,416,827 transaction rows (about 6.4 million)
- The raw data is not in this repo because the files are too large for GitHub.

## Report pages

| Page | What it shows |
|---|---|
| Sales | Net revenue, sales quantity and net profit margin, with revenue share for Masculine, Feminine and Children |
| Profit | Net profit and margin, segment profit share, and Profit 2024 vs previous year |
| Units Sold | Quantity sold by segment, category and country |

Every page can be filtered by calendar year, country, category and payment method.

## What I built

- **Data model:** star schema with one fact table (Fact Sales, 6.4M rows) linked to Calendar, Products, Stores, Employees, Customers (with a Country branch), Currencies, Payment Methods and Transaction Type
- **DAX measures (35+):** gross revenue converted to USD, returns, net revenue, COGS, net profit and margin, discount %, YTD and last-year revenue, YoY growth, average order value, new / repeat / churned customers and customer lifetime value
- **Time granularity switch:** a field parameter so one chart can show year, quarter or month
- **Navigation:** page navigator buttons, consistent layout on all 3 pages

## Key insights

1. **The business grew in 2024:** sales up 13% ($124M to $140M), profit up 17% ($60M to $70M), units up 12% (2.93M to 3.28M).
2. **Feminine products lead:** 49% of sales and 49% of profit; Children are under 10% of both.
3. **China is now the biggest market,** ahead of the United States, and grew fastest among the top 7 countries.
4. **Portugal was the only market where sales and units fell;** UK profit also dipped.
5. **December is the peak month** for sales, profit and units, with a smaller peak in March and September.
6. **Returns cost $8.31M in 2024, about 5.6% of gross sales.** Net revenue is gross sales minus returns, and net profit margin is calculated on net revenue (about 50%).

## Screenshots

| Sales | Profit | Units Sold |
|---|---|---|
| ![Sales](Screenshots/01-sales.png) | ![Profit](Screenshots/02-profit.png) | ![Units](Screenshots/03-units.png) |


## How to open this project

1. Install Power BI Desktop (free, from the Microsoft Store).
2. Download this repo and open `Global Retail Sales.pbip`.
3. In Power Query, change the CSV file paths to your own copy of the dataset, then click Refresh.

## Tools

Power BI Desktop, Power Query, DAX

## Author

Prashant Sharma — [LinkedIn](https://linkedin.com/in/prashantsharma2503)
