# Superstore-Data-Visualization
Interactive sales dashboard and executive profitability storyboard built in Power BI Desktop using the sample Superstore dataset (2014–2017) from Kaggle

# Task 2: Data Visualization and Storytelling — Superstore Sales Analysis

## Overview
This repository contains the visual analytics report and business storyboard for **Task 2** Using **Power BI Desktop** and the **Sample Superstore** retail dataset (2014–2017), this project uncovers key profitability drivers, regional performance gaps, and the financial impact of heavy discounting.

## Repository Contents
- `Superstore.csv` — Retail sales dataset (9,994 records across 21 columns, 2014–2017).
- `Superstore.pbix` — Interactive Power BI Desktop report file with Power Query transformations and DAX measures.
- `Superstore_Visual_Report.pdf` — Exported 2-page PDF visual report (Interactive Dashboard + Executive Summary Storyboard).
- `Sales_Dashboard.png` — High-resolution screenshot of Page 1 (`Sales Dashboard`).
- `Executive_Summary.png` — High-resolution screenshot of Page 2 (`Executive Summary`).

## Data Preparation & DAX Measures
1. **Power Query Cleaning:** Imported `Superstore.csv` using `Windows-1252` encoding and parsed `Order Date` and `Ship Date` with `English (United States)` locale (`MM/DD/YYYY`) to ensure accurate time-series hierarchies.
2. **Core DAX Measures:**
   - `Total Sales = SUM(Superstore[Sales])` → **$2,297,200.86**
   - `Total Profit = SUM(Superstore[Profit])` → **$286,397.02**
   - `Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)` → **12.47%**
   - `Total Orders = DISTINCTCOUNT(Superstore[Order ID])` → **5,009**

## Report Structure & Visual Design
- **Page 1 — `Sales Dashboard`:** Features dynamic `Region` and `Segment` slicers, 4 headline KPI cards, and a 2×2 visual grid:
  1. *Monthly Sales & Profit Trend (Line Chart):* Tracks seasonal Q4 revenue surges and margin lag across 2014–2017.
  2. *Profitability by Sub-Category (Clustered Bar Chart):* Uses conditional color rules (blue for profit, red for net loss) to highlight top and bottom product lines.
  3. *Discount vs. Profit Impact (Scatter Chart):* Plots average discount rate against total profit across all 17 sub-categories.
  4. *Regional Revenue & Profit (Clustered Column Chart):* Compares top-line sales and bottom-line profit across West, East, Central, and South.
- **Page 2 — `Executive Summary`:** Structured 3-panel narrative storyboard translating visual patterns into root causes and business actions.

## Key Business Insights & Recommendations
1. **Category Margin Imbalance:** Technology (**17.40%** margin; **$145.5K** profit) and Office Supplies (**17.04%** margin; **$122.5K** profit) generate 93.6% of total earnings, whereas Furniture generates **$742.0K** in revenue at only a **2.49%** margin (**$18.5K** profit).
2. **Sub-Category Loss Drivers:** **Copiers** (**+$55.6K**) and **Phones** (**+$44.5K**) lead profitability, while **Tables** (**-$17.7K**), **Bookcases** (**-$3.5K**), and **Supplies** (**-$1.2K**) post net losses.
3. **The 20% Discount Threshold:** Orders discounted at or below 20% generate **+$421.8K** in total profit, whereas orders discounted above 20% result in **-$135.4K** in net losses.
4. **Regional Performance Gap:** **West** leads in both sales (**$725.5K**) and profit margin (**14.94%**), while **Central** lags every region in margin (**7.92%**) due to aggressive discounting.
5. **Actionable Recommendations:** Enforce a **20% maximum discount cap** without manager approval, reprice or bundle Tables and Bookcases with higher-margin items, and shift Central region sales incentives toward gross-margin targets.

## Tools Used
- **Power BI Desktop** (Power Query, DAX, Interactive Visuals, PDF Reporting)
