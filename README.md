# Capstone_3

# Capstone 3 — EmporiUm East Region Sales

Samuel Balcha · Year Up United Data Analytics Training Academy

## Project overview

This Power BI report helps EmporiUm's East sales team review sales trends, state performance, leading product categories, and general-audience books from January 2022 through December 2025.

East is defined by sales geography. The report includes store sales in New York and Connecticut and online orders shipped to those states. The Channel slicer can show in-store or online sales separately.

## Data and tools

- [Course sales workbook](Capstone3_Sample_Sales.xlsx)
- [Book titles and authors](book%20list.txt)
- Power BI Desktop, Power Query, DAX, Excel, and GitHub

## Data preparation and model

1. Standardized state names and matched in-store transactions to store locations by Store ID.
2. Built the online transaction date from year, month, and day, then appended in-store and online sales to one fact table.
3. Connected the sales table to date, product, and state dimensions. Matched general-audience book titles to the supplied author list.
4. Created revenue and row-count measures and verified the East total against the source workbook.

## Report pages

| Page | What it shows |
|---|---|
| East Sales Overview | Monthly sales, revenue share by state, and year and channel filters |
| Product & Book Performance | Revenue by category and the top 10 general-audience books by revenue, with authors |

## Key findings

- East generated **$10,732,402.78** across **54,101 sales records**. In-store sales contributed **$6,723,039.53** and online orders contributed **$4,009,363.25**.
- New York represented **70.07%** of East revenue. Regional sales increased **71.73%** from 2024 to 2025.
- **Technology & Accessories** led categories with **$7,888,461.52**. *Meditations* by Marcus Aurelius led the general-audience book ranking with **$4,273.28**.

## Recommendation

Review Connecticut's 2025 increase by channel before making inventory decisions. Connecticut accounted for **62.42%** of the East region's dollar increase, and the workbook contains no recorded Connecticut online sales in 2023 or 2024. Verify the online sales history, then compare store-level growth, product availability, and margins.

## Report and walkthrough

- [Download the Power BI report](Balcha_capstone3.pbix)
- [Watch the 10-minute walkthrough](PASTE_RECORDING_URL_HERE)
- Power BI Service publication is pending class workspace access.
