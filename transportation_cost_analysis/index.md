---
layout: single
title: "Transportation Cost Analysis"
permalink: /transportation_cost_analysis/
author_profile: true
toc: true
toc_label: "Project Contents"
---

## Executive Summary
Transportation costs can be difficult to track when invoices arrive after shipments have already occurred. This project examines transportation activity, recorded costs, and the time between shipping and invoicing to help explain that gap.

The work brings together three assignments. A three-minute story and storyboard identifies the business problem and establishes how best to communicate it. A Python notebook explores shipment activity, invoice delays, and cost trends. A Power BI report presents the analysis through interactive chart, filters, and a forecast view.

The sections below connect the original story with the analysis and report demonstrations. Supporting data, code, charts, and Power BI report file are included in this repository. Monthly recorded costs show repeated rises and drops across several shipping methods. These patterns provide starting points for investigation, while invoice delay analysis helps assess the timing of cost visibility.

## Step 1: Define the Business Problem
The starting question was how to give decision-makers a clearer picture of transportation costs when invoices arrive after shipping. The three-minute story explains why this matters, while the storyboard organizes the message into a sequence that guides the analysis and presentation.

### Three-Minute Story
ResMed moves products and materials through a large transportation network, but transportation cost is not always visible right away. A shipment may leave a facility today, while the final invoice from the carrier may not arrive for several weeks.

This creates a gap between what has already happened and what the company can currently see in its transportation spending. For example, a monthly report may show $4 million in transportation costs, even though additional shipments have already taken place and simply have not been invoiced yet.

The good news is that ResMed already knows a lot about those shipments before the invoice arrives. Information such as origin, destination, carrier, transportation, mode, weight, service level, and past shipment costs can be used to estimate what the shipment is likely to cost.

Instead of showing only invoices that have already arrived, the Director of Supply could see three things together: actual invoiced costs, estimated costs for shipments that have already happened but have not been invoiced, and expected costs for shipments that are still planned.

This visibility would give ResMed a more complete view of transportation spending earlier and help the company identify potential budget issues before the final invoices arrive. 

### Storyboard
![Storyboard outlining the transportation-cost story](/assets/img/storyboard.png)
*Figure 1. The storyboard developed for Assignment 1 to organize the business problem and planned presentation.*

## Step 2: Prepare the Data for Analysis

The Python and Power BI analyses use separate transportation datasets. Each dataset is stored in its assignment folder to keep the analysis connected to the correct source files.

### Prepare the Python Data

Inspect the transportation records for missing categories and confirm that numeric fields can be used in calculations. Label missing categories as `None Recorded` so those records remain visible in the analysis.

Convert shipping and invoice dates into date values, then calculate invoice delay as the number of days between them. Check for negative delays that could indicate inconsistent dates. This prepares the records for comparisons across sites, regions, and shipping methods.

### Prepare the Power BI Data

Use Power Query to prepare the transportation, site, and division tables. Set the appropriate column types, replace missing category labels with `Not Recorded`, and make shipping-method names easier to understand. Connect the tables using their matching identifiers so supporting information can be used to filter and group transportation records.

These preparation steps establish the data used by the report's charts and filters.

![Power BI data model connecting transportation records and supporting tables](/assets/img/model_view.png)
*Figure 2. The Power BI data model shows the relationships used to connect transportation records with supporting information.*

## Step 3: Examine Invoice Delays and Cost Trends
The Python notebook examines transportation activity across sites, regions, and shipping methods. It also calculates the time between shipping and invoicing and explores how recorded costs change over time.

### Invoice Delay
![Python chart examining distribution of delays by region](/assets/img/histogram_delay_region.png)
*Figure 3. Invoice delay measures the number of days between the shipping date and invoice date. This plots the distribution grouped by region.*

### Transportation Cost Trends
Monthly recorded costs show repeating rises and drops across several shipping methods. Each panel uses its own dollar scale, so the chart is best used to compare patterns over time rather than the apparent heights of the lines.
![Monthly transportation costs by shipping method](/assets/img/monthly_invoice_mode.png)
*Figure 4. Recorded invoice amounts totaled by shipping month and shipping method. Each panel uses a separate dollar scale.*

The Python analysis establishes how invoice delays and recorded costs vary across the data. The Power BI report extends this exploration through interactive views that let users filter the records and investigate particular years and shipping methods.

## Step 4: Build and Interactive Report
The Power BI report turns the analysis into a set of interactive views. Users can start with the overall picture, investigate invoice delays, and explore cost forecasts by shipping method. Filters help narrow the analysis without changing the underlying source data.

### Overview
![Transportation report overview](/assets/img/powerbi_overview.png)
*Figure 5. The overview page brings the main transportation measures together and allows users to filter the report by year.*

The Overview page provides a starting point for exploring transportation spending and activity. It brings the main measures and comparisons together so users can identify areas to investigate more closely.

The year filter allows users to focus on a particular period. Comparisons across regions and shipping methods help show how transportation costs are distributed. Differences in total spending provide context, but do not establish efficiency on their own; shipment volume and service requirements also matter.

### Invoice Delay Analysis
![Invoice delay analysis page](/assets/img/powerbi_delay_analysis.png)
*Figure 6. The delay analysis groups records by the number of days between shipping and invoicing.*

This page examines the time between shipping and invoicing. The grouped columns show how frequently records fall within different delay ranges, helping users distinguish common delays from longer waits.

Understanding invoice timing helps explain why recent transportation spending may not yet be fully visible. Here, delay refers to when cost information arrives not how long a shipment took to travel or whether it arrived late.

### Forecast by Shipping Method
![Transportation cost forecast by shipping method](/assets/img/powerbi_forecast.png)
*Figure 7. The forecast page displays historical costs and projected values for the selected shipping method. Forecasts are estimates based on historical patterns.*

This page displays historical transportation costs alongside forecasted values for the selected shipping method. It supports planning by showing how recorded spending may develop if the historical patterns continue.

Read the forecast as an estimate rather than a guaranteed outcome. Changes in shipment volume, carrier rates, or operating conditions could produce different results. It also does not automatically estimate the cost of individual uninvoiced shipments.

### Exploring a Selection
![Power BI report with a filter applied](/assets/img/powerbi_filtered.png)
*Figure 8. A filtered view demonstrates how users can narrow the report to investigate a particular selection.*

The filtered example demonstrates how users can move from the overall report to a narrower question. Selecting a year or shipping method updates the visuals connected to that filter, making it easier to examine the relevant records.

Users can then clear the selection to return to the broader view. The screenshot above shows one example; the interactive controls are available when the report is opened in Power BI.

## Step 5: Interpret the Results and Next Steps

The analysis connects invoice timing with the visibility of transportation spending. Costs grouped by shipping month describe when the related activity occurred, while invoice delays explain how long it took for those costs to become available.

The report supports exploring historical spending and forecasts by shipping method. The broader proposal described in the story combining invoiced costs, estimates for uninvoiced shipments, and planned shipment costs would require additional development and validation.

## Project Files
The repository contains the source data, Python notebooks, exported charts, and Power BI report. 

The transportation datasets for Assignments 2 and 3 share the name `tr_data_22_24.csv`, but contain different data. They are stored in separate folders to keep each analysis connected to its correct source files.

[Browse the Python notebook](https://github.com/JohanLacea/transportation_cost_analysis/blob/main/notebook/transportation_cost_analysis.ipynb)

[Browse the Power BI report files](https://github.com/JohanLacea/transportation_cost_analysis/blob/main/pbi/transportation_cost_dashboard.pbix)

[Browse the supporting datasets](https://github.com/JohanLacea/transportation_cost_analysis/tree/main/data)

## Explore My Portfolio

[Professional Portfolio](https://johanlacea.github.io/)

[How I Built My E-Portfolio](https://johanlacea.github.io/building-my-eportfolio/)

[Inventory and Safety Stock Analysis](https://johanlacea.github.io/inventory_safety_stock/)
