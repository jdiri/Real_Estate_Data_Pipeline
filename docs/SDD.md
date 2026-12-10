# System Design Document (SDD)

## Project 14 — Connecticut Property Sales and Tax Values

|               |                                                                    |
| ------------- | ------------------------------------------------------------------ |
| Client        | Mortgage lender — property valuation team                         |
| Version       | 0.2                                                                |
| Last updated  | December 10, 2026                                                  |
| Current stage | Silver and Gold ERD design; Bronze-to-Silver ingestion in progress |
| Architecture  | Bronze, Silver, Gold                                               |

## 1. Project overview

I am building a data pipeline to analyze Connecticut property sales, assessed values and municipal property taxes. The goal is to provide the client with reliable data for comparing home prices, identifying market trends and estimating yearly property taxes across towns.

My target scope is the latest six available sales list years and all available mill-rate history. I will also use the client's business calendar for fiscal-period reporting.

## 2. Data sources

| Source                        | API / purpose                                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Connecticut Real Estate Sales | [Socrata API](https://data.ct.gov/resource/5mzw-sjtu.json) — transactions, prices, assessments and classifications |
| Connecticut Mill Rates        | [Socrata API](https://data.ct.gov/resource/emyx-j53e.json) — historical municipal and district tax rates           |
| Client Business Calendar      | Calendar dates, fiscal years, fiscal periods and holidays                                                          |

The Connecticut APIs return JSON and support pagination using `$limit`, `$offset` and `$order`. The client calendar's exact API contract still needs to be confirmed in this document.

## 3. Pipeline architecture

```mermaid
flowchart LR
    A[Property Sales API] --> D[Bronze]
    B[Mill Rates API] --> D
    C[Business Calendar API] --> D
    D --> E[Silver]
    E --> F[Gold]
    F --> G[Reporting]
```

I am using a medallion architecture to separate raw ingestion, data cleaning and business analytics.

- **Bronze:** Preserve raw API responses and extraction metadata for traceability and reprocessing.
- **Silver:** Validate, standardize and normalize records into relational tables.
- **Gold:** Load facts and dimensions, calculate business metrics and expose reporting views.

## 4. Silver layer

I have designed a normalized Silver schema with 13 tables.

![1796932022459](image/assets/1796932022459.png)

| Domain            | Tables                                                                        |
| ----------------- | ----------------------------------------------------------------------------- |
| Property sales    | `SALE`, `TOWN`, `PROPERTY_TYPE`, `RESIDENTIAL_TYPE`, `NON_USE_CODE` |
| Taxation          | `TAXING_JURISDICTION`, `JURISDICTION_SOURCE_MAPPING`, `MILL_RATE`       |
| Business calendar | `FISCAL_YEAR`, `FISCAL_PERIOD`, `CALENDAR_DATE`, `HOLIDAY`            |
| Data quality      | `REJECTED_RECORD`                                                           |

I separated towns from taxing jurisdictions because one town can contain multiple tax districts. The source mapping table allows historical source identifiers to resolve to the correct jurisdiction. I also separated residential subtypes and non-use codes to standardize classifications across reporting years.

### Bronze-to-Silver rules

- Convert source strings into appropriate date, integer and decimal types.
- Standardize town names, property types and residential subtypes; split non-use codes from their descriptions.
- Validate required fields, sale amounts, assessments and recorded dates; investigate conflicting duplicates.
- Recalculate the sales ratio from cleaned values for analysis.
- Retain valid foreclosures and family transfers, but exclude them from normal market-price analysis.
- Preserve historical mill rates and identify town-wide jurisdictions.
- Record rejected records with their source dataset, identifier, year, reason, source file and run ID.

I will load independent reference tables first, followed by their dependent tables and transactions. Calendar dates must be available before loading sales that reference them.

## 5. Gold layer

I have designed a fact constellation schema with three fact tables and six dimensions. I flattened the Silver calendar and property classification tables to reduce joins during reporting.

![1796932008287](image/assets/1796932008287.png)

| Gold table                  | Grain                                           |
| --------------------------- | ----------------------------------------------- |
| `FACT_SALE`               | One accepted sale                               |
| `FACT_MILL_RATE`          | One town-wide rate per town and tax fiscal year |
| `FACT_REJECTED_RECORD`    | One rejection occurrence                        |
| `DIM_TOWN`                | One town                                        |
| `DIM_DATE`                | One calendar date                               |
| `DIM_PROPERTY_TYPE`       | One property type/subtype combination           |
| `DIM_SALE_CLASSIFICATION` | One sale classification                         |
| `DIM_REJECTION_REASON`    | One standardized rejection reason               |
| `DIM_SOURCE`              | One source dataset                              |

### Business calculations

| Metric                 | Calculation                                                  |
| ---------------------- | ------------------------------------------------------------ |
| Sales ratio            | Assessed value / sale amount                                 |
| Ratio deviation        | Sales ratio − 0.70                                          |
| Estimated annual tax   | Assessed value × town-wide real property mill rate / 1,000  |
| Sales per business day | Residential sale count / client fiscal-quarter business days |

I plan to match town-wide rates using `town_code` and the sale's `list_year` against `grand_list_year`, subject to verification of the assessment-year policy and uniqueness of applicable rates. Missing rates will leave estimated tax null rather than remove the sale. The estimate does not represent an actual tax bill or include special district charges.

I will keep calendar year, sales list year, municipal tax fiscal year and client fiscal year separate. `DIM_DATE` contains the client's fiscal-period and business-day attributes; business days must be counted independently of sale transactions.

## 6. Reporting requirements

| Client question            | Planned analysis                                         |
| -------------------------- | -------------------------------------------------------- |
| 1. Home prices and growth  | Median eligible sale price and yearly growth by town     |
| 2. Seasonality             | Sales count by recorded calendar month                   |
| 3. Assessment accuracy     | Median eligible sales ratio and deviation from 70%       |
| 4. Property taxes          | Median eligible estimated annual town-wide tax           |
| 5. Non-market sales        | Foreclosure and family transfer shares of accepted sales |
| 6. Home-type comparison    | Median condo vs. single-family prices                    |
| 7. Five-year affordability | Median price growth with coverage and low-sample flags   |
| 8. Data quality            | Rejection counts by source year and reason               |
| 9. Fiscal-quarter activity | Home sales per client fiscal-quarter business day        |

Price growth is a proxy for affordability; income and financing costs are outside the current scope.

## 7. Current progress and next steps

The Silver and Gold logical ERDs are designed. My current focus is completing Bronze-to-Silver ingestion before implementing the Gold loading and reporting logic.

- Validate the candidate sale business key (`town_code`, `list_year`, `serial_number`) and classification mappings against source records.
- Confirm the client calendar contract and coverage, and verify the town-wide mill-rate selection policy.
- Complete Silver transformations, rejection logging and repeatable loading; reconcile input and output record counts.
- Define price outlier and minimum sample-size rules, then implement Gold dimension and fact loading.
- Test foreign keys, duplicate handling, tax-join cardinality, calendar coverage and all nine reporting requirements.

I will update this SDD as implementation decisions and test results are confirmed.

## 8. Change history

| Version | Date       | Changes                                                                             |
| ------- | ---------- | ----------------------------------------------------------------------------------- |
| 0.1     | 2026-12-03 | Initial architecture and requirements documentation                                 |
| 0.2     | 2026-12-10 | Condensed SDD; incorporated current Silver and Gold ERDs and updated project status |
