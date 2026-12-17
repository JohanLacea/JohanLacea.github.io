---
layout: single
title: "Inventory and Safety-Stock Analysis"
permalink: /inventory_safety_stock/
author_profile: true
toc: true
toc_label: "Project Contents"
---

## Executive Summary

This project uses Python to prepare inventory records and calculate safety stock estimates for finished goods made to stock. Safety stock is extra inventory that helps protect against uncertainty while waiting for replenishment. 

The analysis follows this process: inspect and prepare the data, select eligible items, summarize quantities and lead times, and calculate inventory buffers at 75%, 90%, and 95% service levels.

The final summary covers 400 identifiable SKUs. At the 95% service level, calculated safety stock ranges from approximately 31.60 to 350.37 units, with an average of 105.39 units. These differences show why inventory buffers should be evaluated by item rather than applying one common amount to every product.

## Step 1: Load and Understand the Data

Load the metadata and transaction datasets into Python. The metadata describes the available fields, while the transaction data records inventory activity.

Inspect column names, data types, missing values, and numeric summaries to understand what information is available. The original transaction dataset contains 742,817 records.

## Step 2: Prepare the Transaction Records

Standardize column names and investigate unusual lead times, negative values, repeated records, and missing categories.

Lead times of 1,400 and 2,800 days are changed to 14 and 28 days under the documented assumption that extra zeros were entered. Negative unit prices and order quantities are converted to positive values under a sign-entry-error assumption. Zeros remain unchanged.

Missing categories are labeled `Unknown` to preserve the other information in those records. Repeated rows are retained because the available fields cannot establish whether they are accidental duplicates or separate transactions.

![Numeric summary after data preparation](/assets/img/inventory_data_summary.png)

*Figure 1. Numeric summary after the documented lead-time corrections and conversion of negative prices and quantities to positive values.*

## Step 3: Select the Items for Analysis

Select records classified as finished goods (FG) and make to stock (MTS). This produces 295,343 transactions.

Review the identifiable SKUs, manufacturing sites, divisions, transaction quantities, and sales values to understand the selected data. Transaction sales value is calculated as quantity multiplied by unit price.

Exclude the 1,881 records with unknown SKU numbers from item-level calculations because their quantities and lead times cannot be assigned to a specific item. This leaves 293,462 transactions covering 400 identifiable SKUs.

## Step 4: Summarize Quantities and Lead Times

Group the selected transactions by SKU. Calculate the minimum, maximum, mean, median, variance, and standard deviation of quantity, along with average lead time.

This changes the analysis from individual transaction records to one summary row per item. Quantity standard deviation describes how widely transaction quantities vary. Average lead time describes the recorded replenishment time in days.

These two measures provide the inputs for the safety-stock formula.

## Step 5: Calculate Safety Stock

Convert the 75%, 90%, and 95% service levels into normal-distribution z-scores. Apply the assignment's formula to each SKU:

```text
Safety stock = z-score x quantity standard deviation x square root of average lead time
```

Store the estimates in separate columns so the three service levels can be compared for each item. For the same item, a higher service level produces a larger inventory buffer.

![Safety-stock estimates by SKU at three service levels](/assets/img/safety_stock_by_sku.png)

*Figure 2. Sample item-level results showing quantity statistics, average lead time, and safety-stock estimates at 75%, 90%, and 95% service levels.*

## Step 6: Compare and Interpret the Results

Compare the largest, smallest, and average safety-stock estimates at the 95% service level.

![Largest, smallest, and average safety-stock estimates](/assets/img/safety_stock_comparison.png)

*Figure 3. Comparison of calculated safety-stock estimates at the 95% service level.*

| Measure | Result |
|---|---|
| Largest estimate | 350.37 units — SKU 97C80CE7 |
| Smallest estimate | 31.60 units — SKU 3453F69E |
| Average across 400 SKUs | 105.39 units |

The estimates differ because quantity variation and average lead time differ across items. The results provide a starting point for comparing inventory needs and evaluating the effect of different service levels.

### Assumptions and Limitations

The results reflect the documented cleaning decisions, including treating negative quantities as sign-entry errors. That assumption would need confirmation before using the estimates operationally.

The calculation uses variation in individual transaction quantities and lead times measured in days. Operational use would also require confirming that the demand time basis matches the lead-time units.

## Optional Extension

The notebook also uses observed quantity percentiles to calculate alternative inventory buffers. This provides another way to examine the quantity distribution alongside the normal-distribution method.

## Project Files

| Location | Contents |
|---|---|
| safety_stock_analysis/data/ | Metadata and transaction datasets |
| safety_stock_analysis/notebooks/ | Completed analysis notebook |
| safety_stock_analysis/plots/ | Screenshots |
| README.md | Project overview and analysis steps |

[View the analysis notebook](safety_stock_analysis/notebooks/inventory_and_safety_stock_analysis.ipynb)

[Browse the supporting data](safety_stock_analysis/data/)

## Running the Analysis

Open the notebook in VS Code with Python and Jupyter support. The notebook uses pandas and SciPy.

Keep the existing folder structure so the notebook can locate its data through the relative file paths. Restart the kernel and run all cells from top to bottom to reproduce the results.

Supporting references are included in the notebook.

## Professional Portfolio

[View the project page](https://johanlacea.github.io/inventory_safety_stock/)

[Visit my professional portfolio](https://johanlacea.github.io/)