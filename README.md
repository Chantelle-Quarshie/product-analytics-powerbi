# Retail Product Performance Analysis — Power BI

Portfolio project by **Chantelle Quarshie**.

## Overview

Analysis of retail sales, profitability, customer segments, discounting and order fulfilment using Power BI, Power Query and DAX. The report explores 12 business questions across products, regions, channels, payments and customer behaviour.

## Files

- [Power BI report](<Product Performance.pbix>) — download and open in Power BI Desktop.
- [Source dataset](retail_product_sales_dax_training_dataset.csv)
- [Project workflow and findings](Product_Analytics_Project_Workflow_PowerBI.docx)

## Metrics checked against the CSV

- 300 source rows and 300 distinct orders
- Net sales: 76,474.90 dataset currency units
- Profit: 31,144.90 dataset currency units
- Profit margin: 40.73%

Gross Sales = UnitPrice × Quantity; Net Sales = Gross Sales × (1 − DiscountPct); Profit = Net Sales − UnitCost × Quantity. These totals include all source order statuses; report filters may produce different totals.

## Analytical focus

- Compare net sales, profit and margins by category, region and sales channel.
- Examine customer segments, repeat purchases and product performance.
- Explore discount levels against profit margins.
- Monitor order status, returns, shipping time and payment methods.

## Findings and recommendations

The supplied workflow identifies Office Supplies as the leading category, Consumer as the largest net-sales segment, and USSD as the most common payment method. It reports a negative association between discount percentage and line profit margin; this does not establish causation. Recommended actions include reviewing discount guardrails, investigating regional margin differences and monitoring fulfilment and retention.

## Tools and skills

Power BI · Power Query · DAX · Excel/CSV data preparation · data modelling · KPI monitoring · performance analysis · visual storytelling.

## Using the report

Download the PBIX and CSV. Open the PBIX in Power BI Desktop. If refresh requests the original file location, update the CSV source path in **Transform data → Data source settings**, then refresh. This repository provides the report file; an embedded Power BI Service report is not included.

The dataset is supplied for training. Findings describe this dataset and should be validated with further business context. The PBIX was supplied by the project author; interactive report behaviour has not been tested on this Mac.

[Portfolio](https://chantelle-quarshie.github.io/) · [GitHub profile](https://github.com/Chantelle-Quarshie)
