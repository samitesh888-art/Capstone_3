# Capstone_3

# EmporiUm East sales performance

**Analyst** Samuel Balcha  
**Capstone** Year Up United Data Analytics Training Academy, Capstone 3  
**Reporting period** January 2022 through December 2025

## Project

This Power BI report helps East regional leadership track monthly sales, compare New York and Connecticut, identify leading product categories, and review the highest-revenue general-audience books and their authors.

- **Report file** `Balcha_capstone3.pbix`
- **Class workspace report** [Open the published report](REPLACE_WITH_CLASS_WORKSPACE_REPORT_URL)
- **10-minute walkthrough** [Watch the project recording](REPLACE_WITH_RECORDING_URL)

## Scope and method

East is New York and Connecticut. In-store sales use store location and online sales use ship-to state. The Channel slicer supports a store-only view. The model combines sales rows from both channels and uses Date, Product, and State lookup tables. Power Query standardizes state labels, attaches store geography by Store ID, and merges author names from the supplied book list. The book ranking uses sales revenue and includes titles in the general-audience author list. Sales row counts reflect the grain of the supplied dataset.

## Results

| Metric | Result |
|---|---:|
| East sales, both channels | $10,732,402.78 |
| East sales, in-store | $6,723,039.53 |
| East sales, online | $4,009,363.25 |
| East sales records | 54,101 |
| New York share | 70.07% |
| 2025 sales growth versus 2024 | 71.73% |
| Technology & Accessories sales | $7,888,461.52 |

Connecticut accounted for 62.42% of the East region's 2025 dollar increase. Its online history has no records for 2023 or 2024 in the provided workbook. Review channel coverage before using that change to set stock targets.

## Source files

Course inputs are `Capstone3_Sample_Sales.xlsx` and `book list.txt`.
