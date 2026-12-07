# BPD Dashboard

A two-page Power BI report exploring police calls for service from City of Boise open data, January 1, 2017 to November 10, 2026.

## Overview

![Boise Calls Overview](Boise%20Calls%20Overview.png)

## Officer-Initiated Traffic Calls

![Boise Officer Traffic Calls](Boise%20Officer%20Traffic%20Calls.png)

## Key Findings

- Officer-initiated calls passed public calls in 2025.
- Officer-initiated traffic calls roughly doubled from 2022 to 2025 (about 18K to 40K), making up most of the officer-initiated increase.
- 2022 was a low point. From 2017 to 2021, these calls ran about 26K to 32K per year.

## Limitations

- The data shows what changed, not why.
- 2026 is a partial year.
- About 97% of calls belong to the Boise Police Department; the rest belong to other agencies.

## How It Was Built

- Source: CSV download from City of Boise open data
- Power Query (ETL): dropped mostly-null duration columns and unneeded ID columns, set data types, and converted UTC to Mountain time
- Model: one calls table related to a custom date table
- DAX: a call count measure and a dynamic title banner
- Tool: Power BI Desktop
