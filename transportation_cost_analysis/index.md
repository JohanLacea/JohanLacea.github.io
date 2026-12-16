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

The sections below connect the original story with the analysis and report demonstrations. Supporting data, code, charts, and Power BI report file are included in this repository. 

## The Business Story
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

## Python Analysis
The Python notebook examines transportation activity across sites, regions, and shipping methods. It also calculates the time between shipping and invoicing and explores how recorded costs change over time.

### Invoice Delay
![Python chart examining distribution of delays by region](/assets/img/histogram_delay_region.png)
*Figure 2. Invoice delay measures the number of days between the shipping date and invoice date. This plots the distribution grouped by region.*

### Transportation Cost Trends
Monthly recorded costs show repeating rises and drops across several shipping methods. Each panel uses its own dollar scale, so the chart is best used to compare patterns over time rather than the apparent heights of the lines.
![Monthly transportation costs by shipping method](/assets/img/monthly_invoice_mode.png)
*Figure 3. Recorded invoice amounts totaled by shipping month and shipping method. Each panel uses a separate dollar scale.*

## Power BI Report Demonstration
The Power BI report lets users explore transportation costs and invoice delays through interactive charts and filters. Its pages provide an overview, examine invoice delays, and display cost forecasts by shipping method.

### Overview
![Transportation report overview](/assets/img/powerbi_overview.png)
*Figure 4. The overview page brings the main transportation measures together and allows users to filter the report by year.*

### Invoice Delay Analysis
![Invoice delay analysis page](/assets/img/powerbi_delay_analysis.png)
*Figure 5. The delay analysis groups records by the number of days between shipping and invoicing.*

### Forecast by Shipping Method
![Transportation cost forecast by shipping method](/assets/img/powerbi_forecast.png)
*Figure 6. The forecast page displays historical costs and projected values for the selected shipping method. Forecasts are estimates based on historical patterns.*

### Exploring a Selection
![Power BI report with a filter applied](/assets/img/powerbi_filtered.png)
*Figure 7. A filtered view demonstrates how users can narrow the report to investigate a particular selection.*

## Project Files
The repository contains the source data, Python notebooks, exported charts, and Power BI report. 

The transportation datasets for Assignments 2 and 3 share the name `tr_data_22_24.csv`, but contain different data. They are stored in separate folders to keep each analysis connected to its correct source files.

[Browse the Python notebook](https://github.com/JohanLacea/transportation_cost_analysis/tree/main/notebook/)

[Browse the Power BI report files](https://github.com/JohanLacea/transportation_cost_analysis/tree/main/pbi/)

[Browse the supporting datasets](https://github.com/JohanLacea/transportation_cost_analysis/tree/main/data/)

