# Customer Shopping Behavior Analysis

An end-to-end analytics project exploring customer purchase patterns, product preferences, discounts, shipping, and subscription behavior. The work uses Python for data preparation, PostgreSQL for business queries, and Power BI for interactive reporting.

## Overview

The project examines 3,900 purchase records to understand how customer and shopping characteristics relate to purchase amounts and product choices. The business question is: **How can shopping data help identify customer trends, improve engagement, and inform marketing and product decisions?**

The analysis covers customer segments, product categories, discounts, review ratings, shipping types, payment methods, purchase frequency, and subscription status. The supplied brief also asks about sales channels and trends over time; the dataset has no sales-channel or transaction-date field, so those questions cannot be answered directly from these records.

## Dataset

The source file, `customer_shopping_behavior.csv`, contains **3,900 rows and 18 columns**. Fields include:

- **Customer profile:** ID, age, gender, location
- **Purchase details:** item, category, purchase amount, size, color, season
- **Shopping behavior:** review rating, subscription status, shipping type, discount and promo-code use, previous purchase count, payment method, purchase frequency

The source data has 37 missing values in `Review Rating`. The notebook fills them with the median rating for the corresponding product category.

## Tools

- **Python and pandas** in Jupyter Notebook for exploration, cleaning, and feature engineering
- **PostgreSQL** for the included SQL analysis; the notebook also contains optional MySQL and SQL Server connection examples
- **SQLAlchemy and database drivers** to load the prepared data into a database
- **Power BI** for the interactive dashboard
- **Gamma** for the presentation deck, with a PowerPoint export for sharing

The SQL query file uses PostgreSQL syntax, including `::numeric` and `LIMIT`.

## Workflow

1. Load the CSV and inspect its structure, missing values, and summary statistics in the notebook.
2. Impute missing review ratings with each category's median and standardize column names to snake case.
3. Create `age_group` and `purchase_frequency_days` features. Check the discount and promo-code fields for redundancy, then remove `promo_code_used` because the notebook finds it duplicates `discount_applied`.
4. Load the prepared DataFrame into the PostgreSQL `customer` table in the `customer_behavior` database.
5. Run the SQL queries to compare purchase amounts, discount use, product ratings, shipping, subscriptions, customer segments, repeat purchasing, and age groups.
6. Explore the results in the Power BI dashboard and review the accompanying report and presentation.

## Dashboard

Open [`customer_behavior_dashboard.pbix`](customer_behavior_dashboard.pbix) in Power BI Desktop. Configure its database connection for your local environment, then refresh the data as needed.

## Results

Selected descriptive results from the supplied CSV:

- The recorded purchase amounts sum to **$233,081**, with a mean of **$59.76** per record.
- **Clothing** has the largest category total: **$104,264**, or about **44.7%** of the recorded purchase amount.
- Mean purchase amount is **$60.48** for Express shipping and **$58.46** for Standard shipping.
- Subscribers average **$59.49** per record versus **$59.87** for non-subscribers. This sample does not show higher average purchase amounts among subscribers.
- **Hats** have the highest discount-use rate among products at **50.0%**.

These are descriptive comparisons for this dataset; they do not show that shipping, discounts, or subscription status caused a change in spending. The accompanying report recommends evaluating subscription benefits, loyalty rewards, discount policy, product positioning, and targeted marketing. Those recommendations should be tested against business outcomes, including margin data where relevant.

## How to Run

### Requirements

- Python 3
- PostgreSQL and a local database named `customer_behavior`
- Jupyter Notebook
- Power BI Desktop to open the dashboard

### Setup and analysis

From the project directory, create and activate a virtual environment, then install the Python packages:

```bash
python -m venv .venv
```

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS or Linux
source .venv/bin/activate
```

```bash
python -m pip install pandas sqlalchemy psycopg2-binary jupyter
jupyter notebook
```

1. Open `Customer_Shopping_Behavior_Analysis.ipynb` and run its cells in order.
2. Update the PostgreSQL connection settings in the notebook for your local database before running the database-loading cells. The notebook replaces the `customer` table when it loads data, so use a project database where replacing that table is acceptable.
3. Open `customer_behavior_sql_queries.sql` in a PostgreSQL client and run the queries against the loaded table.
4. Open `customer_behavior_dashboard.pbix` in Power BI Desktop, configure the connection, and refresh the report.

**Credential hygiene:** The notebook's PostgreSQL example includes an inline password value. Replace it with a local-secret or environment-variable pattern before publishing, and never commit real credentials.

## Project Files

```text
customer-shopping-behavior-analysis/
├── customer_shopping_behavior.csv
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── Business Problem  Document.pdf
├── Customer Shopping Behavior Analysis.pdf
├── Customer-Shopping-Behavior-Analysis.pptx
└── LICENSE
```

- [Business problem brief](<Business Problem  Document.pdf>)
- [Analysis report](<Customer Shopping Behavior Analysis.pdf>)
- [Presentation](Customer-Shopping-Behavior-Analysis.pptx)

## Limitations

The dataset includes a season label but no transaction dates or explicit sales-channel field. It supports comparisons across the recorded categories, but not a chronological trend analysis or an online-versus-offline comparison. It also has no cost or margin fields, so discount profitability cannot be calculated.

## License

See [LICENSE](LICENSE) for the MIT License and original copyright notice.

