# DataCo Smart Supply Chain for Big Data Analysis

- Kaggle page: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis
- Original source: Mendeley Data (DOI 10.17632/8gx2fvg2k6)
- Licence: CC BY 4.0 (Mendeley); CC0 on Kaggle
- Rows: 180,519
- Used in CALIE 2026 labs: 9, 10, 15, 16, 18

## Cite as

Constante, F., Silva, F., & Pereira, A. (2019). DataCo smart supply chain for big data analysis [Dataset]. Mendeley Data. https://doi.org/10.17632/8gx2fvg2k6

## Files in this folder

- `dataco_supply_chain.csv.zip`: the full dataset, 180,519 order lines, with 7 personal or empty columns removed: Customer Email, Customer Password, Customer Fname, Customer Lname, Customer Street, Product Description, Product Image
- `dataco_africa.csv`: DERIVED: the 11,614 order lines of the Africa market, for classroom Excel
- `dataco.sqlite`: DERIVED: the full dataset split into 6 tables (departments 11, categories 51, products 118, customers 20,652, orders 65,752, order_items 180,519) for the SQL labs
- `star/fact_sales.csv`: DERIVED: fact table for Power BI and Tableau, one row per order line with order attributes and measures
- `star/dim_product.csv`: DERIVED: products with category and department (trailing space removed from 'Health and Beauty')
- `star/dim_customer.csv`: DERIVED: customers
- `star/dim_date.csv`: DERIVED: one row per calendar day from 2015-01-01 to 2018-01-31, no gaps, for DAX time intelligence
- `ripdeck_daily_2016.csv`: DERIVED: units of the Perfect Fitness Perfect Rip Deck ordered on each day of 2016 (366 rows), for the Monte Carlo lab
- `DescriptionDataCoSupplyChain.csv`: the authors' column dictionary

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| Order Id / Order Item Id | order and order line |  |
| order date (DateOrders) | order timestamp | m/d/yyyy hh:mm |
| Days for shipping (real) | actual days to ship | days |
| Days for shipment (scheduled) | promised days | days |
| Delivery Status | Late delivery, Advance shipping, Shipping on time, Shipping canceled |  |
| Late_delivery_risk | 1 if delivered late | 0/1 |
| Shipping Mode | Standard Class, Second Class, First Class, Same Day |  |
| Sales | line sales before discount | USD |
| Order Item Total | line sales after discount | USD |
| Order Profit Per Order | profit on the line (despite the name) | USD |
| Market / Order Region | geography of the order |  |

## Known issues (read before you start)

- The original file is Latin-1 encoded; the pinned copy is UTF-8.
- 'Order Profit Per Order' and 'Benefit per order' hold identical values on every line, and both are per line, not per order.
- From October 2017 order lines halve (about 5,200 to 2,200 a month) and the products sold fall from 53 to between 8 and 20. Treat the last four months as a different regime.
- 54.8% of lines are delivered late: a high base rate, so compare any group against it.
- Market coverage changes from year to year: LATAM has no orders in 2016, USCA and Africa have orders almost only in 2016, and Europe is small in 2016. Year-over-year comparisons by market or region are not meaningful.

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
