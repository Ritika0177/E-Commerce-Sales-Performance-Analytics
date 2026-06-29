# E-Commerce Operations & Sales Performance Pipeline

## Project Overview
An end-to-end data analytics pipeline designed to ingest, process, and audit operational transactional streams for a high-volume retail application (e.g., Flipkart format). The architecture validates raw billing variables, handles discrepancies, isolates operational defects, and dynamically tracks key metrics via visual data dashboards.

## Architecture & Data Pipeline Stack
* **Data Layer (Backend):** Structured transactional CSV matrix (40 unique order entities simulating real corporate checkout logs).
* **Processing Engine (Logic):** Python Script (Pandas & NumPy ecosystem) running inside a production-ready Jupyter workspace.
* **Presentation Layer (Interface):** Dynamic Executive Spreadsheet featuring automated search validations (VLOOKUP arrays), pivot aggregations, and visual management distribution charts.

## Key Technical Features Implemented
1. **Data Sanitization & Integrity Checks:** Implemented automated python string manipulation constraints that filtered out missing textual fields (filling empty `Return_Reason` vectors with 'N/A') and automatically isolated/dropped erratic numerical records.
2. **Dynamic Cross-Reference Layout:** Formulated active lookups within the operational layer to cross-verify categorical variables during manual quality audits.
3. **Executive Dashboard Formulation:** Structured complex Pivot summary views integrated with trend charts to track performance metrics across active geographic zones (North, South, East, West).

## Repository Structure
* `Flipkart_Sales_Operations_Dashboard.xlsx` - Cleaned corporate workbook featuring dynamic formulas, regional pivots, and interactive performance charts.
* `Untitled0.ipynb` - Production Python execution script validating structural aggregations and cleaning raw metrics.
