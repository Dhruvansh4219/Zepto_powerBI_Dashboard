# Zepto Inventory Dashboard (Power BI)

A one-page Power BI dashboard analysing the catalogue, pricing and stock of a Zepto inventory dataset.

![Dashboard](images/dashboard.png)

## Questions answered
- Which categories hold the most stock value?
- Which categories have the most out-of-stock listings?
- How are discounts spread across price bands and categories?

## Key figures
| Metric | Value |
|---|---|
| Product listings | 2,013 |
| Stock value on hand | ₹11.47 lakh |
| Available units | 8,030 |
| Average discount | 7.9% |
| Out of stock | 12.5% |

## Insights
- Cooking Essentials + Munchies holds the most stock value (₹3.37 lakh).
- Biscuits has the highest out-of-stock rate (28.6%).
- Curated For You (15.9%) and Fruits & Vegetables (15.5%) have the highest average discounts.

## Data preparation
- Combined 15 Excel sheets (3,778 rows) into one table.
- Merged sheets that were identical copies into combined categories.
- Removed one exact duplicate and one zero-price row (2,013 rows remain).
- Converted prices from paise to rupees (assumed from the values).
- Added discount bands, price bands and stock value.

## Tools
Power BI Desktop, DAX, Excel

## Repository contents
| Folder | Contents |
|---|---|
| `dashboard/` | Power BI report (.pbix) |
| `data/` | Cleaned dataset |
| `images/` | Dashboard screenshot |
| `assets/` | Theme and background image |

## How to open
1. Download or clone this repository.
2. Open `dashboard/Zepto_Dashboard.pbix` in Power BI Desktop.
3. To refresh, point the data source to `data/Zepto_clean.xlsx` (Transform data > Data source settings).

## Limitations
The dataset has no orders or dates, so this is not a sales analysis. Stock value is selling price × available quantity.

*Personal learning project. Not affiliated with or endorsed by Zepto.*
