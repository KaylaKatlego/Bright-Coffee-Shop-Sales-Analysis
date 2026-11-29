![Bright Coffee Shop — Sales Analysis](assets/coffee-banner.png)

# Bright Coffee Shop | Sales Analysis

**January–June 2023 · Three New York stores · BrightLearn case study**

## About the project

Bright Coffee Shop appointed a new CEO with the objective of growing revenue and improving product performance. My role in this case study was to analyse six months of sales and identify which products, trading hours and stores should receive more attention.

I used Databricks SQL to prepare the data and built four dashboards, each with a different business focus.

## Sales at a glance

| Total revenue | Transaction records | Units sold | Products |
| :---: | :---: | :---: | :---: |
| **698,812.33** | **149,116** | **214,470** | **80** |

Revenue figures are expressed in the dataset's monetary units; the source does not explicitly establish a currency.

## Data and methodology

The dataset covers 1 January to 30 June 2023 and includes Astoria, Hell's Kitchen and Lower Manhattan. It contains transaction dates and times, quantities, prices, store information and product classifications.

```mermaid
flowchart LR
    A[Raw CSV] --> B[Databricks SQL]
    B --> C[Cleaned sales table]
    C --> D[Excel]
    C --> E[Looker Studio]
    C --> F[Databricks dashboard]
    C --> G[Power BI]
    D --> H[CEO presentation]
    E --> H
    F --> H
    G --> H
```

In SQL, I standardised unit prices, calculated revenue, extracted calendar and hour fields, classified weekdays and weekends, and grouped trading hours into three-hour intervals. I also checked for missing values and duplicate transaction IDs. Neither was found in the cleaned data.

The main revenue calculation was:

```sql
CAST(REPLACE(unit_price, ',', '.') AS DECIMAL(10,2))
    * transaction_qty AS total_amount
```

## Dashboard 01 | Executive overview

**Microsoft Excel**

The executive dashboard provides a consolidated view of revenue, transaction volume, units sold and average transaction value. PivotTables support comparisons across months, stores and product categories.

## Dashboard 02 | Sales timing

**Looker Studio**

![Sales timing dashboard](assets/looker-studio.png)

Late morning was the strongest trading period, accounting for 31.5% of revenue. The 09:00–11:59 interval generated 220,162.06, with the busiest revenue hour between 10:00 and 11:00. Monday led sales by day of the week, although the difference between Monday and Friday was small.

## Dashboard 03 | Product performance

**Databricks**

![Product performance dashboard](assets/databricks.png)

| Measure | Result |
| --- | --- |
| Highest-revenue product | Sustainably Grown Organic Lg — 21,151.75 |
| Highest-volume product | Earl Grey Rg — approximately 4,710 units |
| Leading category | Coffee — approximately 269,952 revenue |
| Leading product type by revenue | Barista Espresso — 91,406.20 |

The highest-volume product was not the highest-revenue product. I therefore compared quantities and revenue together, using a scatter plot and a product performance table rather than relying on revenue rankings alone.

## Dashboard 04 | Store performance

**Power BI**

![Store performance dashboard](assets/power-bi.png)

| Store | Revenue |
| --- | ---: |
| Hell's Kitchen | 236,511.17 |
| Astoria | 232,243.91 |
| Lower Manhattan | 230,057.25 |

Hell's Kitchen led the three stores, but the gap between the highest- and lowest-revenue locations was only about 2.8% of the lowest store's revenue. Coffee was the leading category at the top store. The category matrix and scatter chart provide a more detailed comparison of the product mix across locations.

## Recommendations

| Finding | Proposed action |
| --- | --- |
| Late morning generates the most revenue | Schedule sufficient staff and prepare stock before 09:00. |
| Evening contributes only 9.4% of revenue | Test targeted off-peak offers and measure the response. |
| Coffee is the leading category | Prioritise availability of popular coffee products. |
| Product rankings differ by revenue and quantity | Review low-volume products and test bundles or promotions before reducing stock. |
| Store revenue is relatively balanced | Compare category demand before making location-specific inventory changes. |

## Limitations and next steps

The analysis covers six months only. The dataset does not include product costs, customer identifiers, stock levels or staffing costs, so profitability, repeat purchasing and the causes of sales differences cannot be established. A transaction ID is treated as a transaction record, not necessarily a unique customer visit.

Further work could include automated monthly reporting, demand forecasting and evaluating promotions against actual sales and margins.

## Project tools

| Tool | Application |
| --- | --- |
| Databricks / SQL | Data preparation, aggregation and product analysis |
| Excel | PivotTables and executive reporting |
| Looker Studio | Trading-hour and day-of-week analysis |
| Power BI | Store and category comparisons |
| PowerPoint | Presentation of findings to management |

## Author

**Katlego Leroala**  
BrightLearn — Data Analytics
