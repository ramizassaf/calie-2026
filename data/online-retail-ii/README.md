# Online Retail II (UK gift retailer, Dec 2009 to Dec 2011)

- Kaggle page: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci
- Original source: UCI Machine Learning Repository, dataset 502 (DOI 10.24432/C5CG6D)
- Licence: CC BY 4.0 (UCI); CC0 on Kaggle
- Rows: 1,067,371
- Used in CALIE 2026 labs: 8

## Cite as

Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D

## Files in this folder

- `online_retail_II.csv.zip`: the full dataset as one CSV, zipped (identical to the Kaggle file)
- `online_retail_2010-11.csv`: DERIVED: every row from November 2010, 78,015 rows, unchanged, for classroom Excel
- `online_retail_2011-11.csv`: DERIVED: every row from November 2011, 84,711 rows, unchanged, for the Append exercise
- `country_region.csv`: COURSE FILE: a lookup of country to world region made for the Merge exercise; 'Unspecified' is deliberately missing

## Columns

| Column | Meaning | Unit |
| --- | --- | --- |
| Invoice | invoice number; starts with C for a cancellation |  |
| StockCode | product code |  |
| Description | product name |  |
| Quantity | units per line; negative on cancellations and adjustments | units |
| InvoiceDate | date and time of the invoice | yyyy-mm-dd hh:mm:ss |
| Price | unit price | GBP |
| Customer ID | customer number; blank for some lines |  |
| Country | customer country |  |

## Known issues (read before you start)

- The full file has 1,067,371 rows, more than the 1,048,576 rows an Excel sheet holds. Load it with Power Query to the Data Model, or use the November 2010 file.
- 19,494 lines are cancellations (Invoice starts with C).
- 243,007 lines have no Customer ID.
- 34,335 lines are exact duplicates of another line.
- Some lines have Price 0 or are adjustments (StockCode such as POST, M, D, BANK CHARGES).

The copy here is pinned so that the lab answer keys stay valid. It is byte-identical to the Kaggle file unless the file list says it is derived.
