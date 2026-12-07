# BPD Dashboard

A three-page Power BI report exploring police calls for service from City of Boise open data, January 1, 2017 to November 10, 2026.

[Download the Power BI file](https://github.com/AdamLumbley/BPD-Dashboard/raw/main/Boise%20Police%20Calls%20Dashboard%202017%20-%202026.pbix)

## Overview

![Boise Calls Overview](Boise%20Calls%20Overview.png)

## Officer-Initiated Traffic Calls

![Boise Officer Traffic Calls](Boise%20Officer%20Traffic%20Calls.png)

## Neighborhoods

In the Power BI file, click a neighborhood to cross-filter the incident categories.

I tried a stacked bar chart first, but there were too many incident categories to read, so I used two cross-filtering bar charts instead.

![Boise Calls Neighborhoods](Boise%20Calls%20Neighborhoods.png)

## Key Findings

- Officer-initiated calls passed public calls in 2025.
- Officer-initiated traffic calls roughly doubled from 2022 to 2025 (about 18K to 40K), making up most of the officer-initiated increase.
- 2022 was a low point. From 2017 to 2021, these calls ran about 26K to 32K per year.
- West Boise (183K), Downtown Boise (176K), and Southeast Boise (158K) had the most calls.
- Community Assistance (341K) and Traffic (329K) were the largest incident categories.

## Limitations

- The data shows what changed, not why.
- 2026 is a partial year.
- Blank bars are calls with no value recorded.
- Neighborhood counts are not adjusted for population.
- About 97% of calls belong to the Boise Police Department; the rest belong to other agencies.

## How It Was Built

- Source: CSV download from City of Boise open data
- Grain: each row in the calls table is one call for service
- Power Query (ETL): dropped mostly-null duration columns and unneeded ID columns, set data types, and converted UTC to Mountain time
- Model: one calls table related to a custom date table
- DAX: see [DAX measures](dax-measures.md) for the code and who wrote what
- Tools: Power BI Desktop, DAX Studio, Claude
