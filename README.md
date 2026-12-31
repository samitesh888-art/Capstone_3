# Capstone_3

# EmporiUm East Sales Performance

**Samuel Balcha** · Year Up United Data Analytics Training Academy · Capstone 3  
**Territories** New York and Connecticut  
**Period** January 2022–December 2025

[Download the Power BI report](https://github.com/samitesh888-art/Capstone_3/raw/refs/heads/main/Balcha_capstone3.pbix) · [Watch the 10-minute walkthrough](https://drive.google.com/file/d/1081k6IUeAyb4hx08CfZ2T5RDh3WgLCkl/view?usp=sharing)

## Executive Summary

I built a two-page Power BI report to help EmporiUm's East sales team review sales trends, compare states and channels, and see which categories and books generated the most revenue. East recorded **$10,732,402.78** across **54,101 sales records**. Annual sales increased **71.73%** from 2024 to 2025.

## Key Findings

| Measure | Result |
| --- | --- |
| In-store sales | $6,723,039.53 across 48,417 records |
| Online sales shipped to the East | $4,009,363.25 across 5,684 records |
| New York share of East sales | 70.07% |
| Highest monthly sales | August 2025, $607,798.15 |
| Highest-revenue category | Technology & Accessories, $7,888,461.52 |
| Highest-revenue general-audience book | *Meditations* by Marcus Aurelius, $4,273.28 |

## Recommendation

Verify Connecticut's online sales history before changing inventory targets. Connecticut accounted for **62.42%** of the East region's dollar increase from 2024 to 2025, and the workbook has no Connecticut online sales records for 2023 or 2024. Ask Online Operations to confirm which months were captured. Then have Connecticut store managers compare their strongest months and categories against stock levels before adjusting orders.

## Report Pages

| Power BI page | What it shows |
| --- | --- |
| **East Sales Overview** | Total sales and sales records, a monthly sales line chart, and a donut chart showing each state's share of East sales. |
| **Product & Book Performance** | Sales by product category and the top 10 general-audience books by sales, with author names. |

Use **Year** and **Channel** to narrow either report page. The product page also has a **State** slicer.

## Data and Method

I assigned in-store sales to the state of each store using **Store ID** and assigned online sales to the ship-to state. In Power Query, I standardized state names, built dates for online sales, and appended both channels into `FactSales`. I related the sales table to date, product, and state tables and matched cleaned book titles to the course author list. I used DAX for the report measures and checked both channel counts against the Excel workbook. Sales records are rows in the supplied data.

## Project Files

| File | Purpose |
| --- | --- |
| [Balcha_capstone3.pbix](./Balcha_capstone3.pbix) | Power BI report and data model |
| [Capstone3_Sample_Sales.xlsx](./Capstone3_Sample_Sales.xlsx) | Course data for sales, products, and store locations |
| [book list.txt](./book%20list.txt) | General-audience book titles and authors |

## How to Open the Report

1. Download the report and open the `.pbix` file in **Power BI Desktop** on Windows.
2. To refresh the data, download the workbook, then go to **Home → Transform data ▼ → Edit parameters**. Enter the workbook's full local path in **WorkbookPath** with the surrounding quotation marks removed. Select **OK**, then **Refresh**.
3. On **East Sales Overview**, set **Year** and **Channel** to **All** for the figures above. Select **In-store** to view store sales only.

## Project Progress

- **December 30, 2026** Uploaded the finished Power BI report to GitHub.
- **December 31, 2026** Updated the walkthrough link in the README.
