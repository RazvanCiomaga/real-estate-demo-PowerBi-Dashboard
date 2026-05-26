# Real Estate Agency Performance Dashboard

An interactive Power BI dashboard engineered for real estate executives and stakeholders to track operational sales volume, analyze agent productivity, and evaluate net agency profitability.

## Project Overview & Business Problem

Managing real estate operations requires clear visibility into market trends, geographic demand, and sales force efficiency. This project transforms raw transactional data into actionable insights, helping agency owners monitor key performance indicators (KPIs), optimize tier-based agent commissions, and identify high-performing property segments.

## Data Preparation & Power Query

The initial phase focused on standardizing, cleaning and normalizing the raw dataset. Data hygiene operations including trim, replace and delete were applied to resolve formatting inconsistencies.

Power Query was utilized to consolidate the data model by extracting essential columns from auxiliary dimension tables. The commission rates were merged directly into the `DimAgents` table, and the geographic zone data was integrated into the `DimProperties` table. This step eliminated the need for redundant dimension tables in the final reporting environment and simplified the analytical schema.

## Data Model Architecture

The analytics solution is built upon a relational Star Schema design optimized for Power BI performance and cross-filtering accuracy:

* **FactTransactions:** Records transaction IDs, exact sale dates (`Transaction_Date`), and gross sale values (`Sale_Value`).
* **DimProperties:** Contains property metadata, including property type (Apartment, House, Studio, Commercial) and geographic location (`Zone_Name`).
* **DimAgents:** Stores agent profiles and experience levels (Junior, Medior, Senior) linked with their specific commission rates.

## Key DAX Measures

The analytical calculations are consolidated within a dedicated measure folder (`KPI_Measures`) to ensure scalability and governance:

```dax
// 1. Total Sales Volume
Total Sales = SUM(FactTransactions[Sale_Value])

// 2. Total Number of Transactions
Transaction Count = COUNTROWS(FactTransactions)

// 3. Gross Agency Revenue (3% standard fee from total sales)
Agency Revenue = SUMX(FactTransactions, FactTransactions[Sale_Value] * 0.03)

// 4. Total Agent Payout (Based on individual contract commission rates)
Agent Commission = SUMX(FactTransactions, FactTransactions[Agency Revenue] * RELATED(DimAgents[Commission_Rate]))

// 5. Net Agency Profit
Agency Net Revenue = [Agency Revenue] - [Agent Commission]

// 6. Dynamic Date Range Label
Period Label = 
"Analysis Interval: " & 
FORMAT(MIN(FactTransactions[Transaction_Date]), "dd.MM.yyyy") & 
" - " & 
FORMAT(MAX(FactTransactions[Transaction_Date]), "dd.MM.yyyy") ```

## Dashboard Structure & Features
The user interface implements a cohesive visual language with structured grid layouts and clear typographic hierarchy using tailored gray palettes (#F3F4F6 canvas with #E5E7EB header accents).

Page 1: Sales Overview (Executive Summary)
- High-Level KPI Cards: Immediate tracking of transactional totals, gross volumes, and aggregate revenue.

- Dynamic Timeframe Slicer: Restricts or expands metrics according to specified dates, utilizing a synchronized time series.

- Clustered Column Chart: Compares total sales across geographic zones, segmented by property types.

- Granular Transaction Table: Displays historical records sorted chronologically, showing sale values, property types, and agent tiers while omitting individual names for executive anonymity.

![alt text](image-1.png)

Page 2: Agent Performance
- Financial Breakdown Cards: Focuses on the split between payouts to agents and remaining net agency profits.

- Interactive Sidebar Navigation: Built with embedded page navigators for fluid transition across analytical views.

- Donut Visualizations: Illustrates the share of net profit generated across experience tiers (Junior, Medior, Senior).

- Productivity Metrics: Ranks individual agent output against revenue metrics to assess corporate training return on investment.

Page 3: Financial Analysis
- Financial Breakdown Cards: Focuses on the split between payouts to agents and remaining net agency profits.

- Interactive Sidebar Navigation: Built with embedded page navigators for fluid transition across analytical views.

- Donut Visualizations: Illustrates the share of net profit generated across experience tiers (Junior, Medior, Senior).

Productivity Metrics: Ranks individual agent output against revenue metrics to assess corporate training return on investment.

![alt text](image-2.png)

## Core Insights Discovered
- Geographic Performance: The Copou sector represents the primary growth engine, delivering approximately 40% of corporate volume driven by premium apartment listings.

- Operational Value: While Junior agents process a higher quantity of individual entry-level contracts (Studios), Senior agents generate the majority of net profit due to their management of higher-tier commercial and house listings.

- Seasonality: Historical trends display consistent transaction volume spikes during spring and early autumn quarters.

## How to Interact with the Project
- Clone this repository to your local machine.

- Open the .pbix file using Power BI Desktop.

- Use the left-hand slicers to filter data dynamically by transaction date, neighborhood zone, property classification, or agent experience level.

- Hold Ctrl + Click on the custom right-hand page navigator buttons to switch between the Executive Summary and Agent Performance screens within the Desktop environment.
