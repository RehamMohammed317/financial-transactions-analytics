# Financial Transactions Analytics

**SSIS → SQL Server Data Warehouse → SSAS Tabular → Power BI**

An end-to-end Business Intelligence project built on 13.3M card transactions (2010–2019). Five raw Kaggle files are cleaned and loaded into a star-schema warehouse with SSIS, modeled in an SSAS Tabular semantic layer, and explored through a 7-page Power BI dashboard covering spend, trends, merchants, customers, geography, fraud and transaction errors.

> Built during training at **GBG Academy** under the guidance of **Eng. Mustafa Gamal**.

---

## The Problem

Raw data cannot answer business questions:

- Five disconnected files with no shared model
- Amounts and dates stored as text; states and countries mixed
- About one third of transactions have no fraud label

**The solution:** an automated SSIS pipeline into a star-schema warehouse, an SSAS Tabular model, and a Power BI dashboard connected live to the model.

## Dataset

Source: [Kaggle: Transactions Fraud Datasets](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets)

| File | Format | Rows | What it holds |
|---|---|---|---|
| transactions_data | CSV | 13,305,915 | Every card purchase or refund: amount, date, merchant, errors |
| users_data | CSV | 2,000 | Customer age, income, debt and credit score |
| cards_data | CSV | 6,146 | Card brand, type, credit limit, chip and expiry |
| mcc_codes | JSON | 109 | Merchant category code and its description |
| train_fraud_labels | JSON | 8,914,963 | Fraud yes/no flag per transaction |

The raw data is not included in this repository because of its size. Download it from Kaggle.

## Architecture

Source files (3 CSV + 2 JSON) → **ODS** (raw copy) → **STG** (clean and enrich) → **DWH** (star schema) → **SSAS Tabular** → **Power BI** (live connection)

![SSIS Overview](images/SSIS%20Overview.png)

### ETL with SSIS

| Layer | What it does |
|---|---|
| **ODS** | Loads all five files as raw text |
| **STG** | Fixes data types, strips `$` signs, handles `N/A`, joins fraud labels, and adds Country, IsOnline, TransactionType, fraud status and error flags |
| **DWH** | Loads the dimensions (including a Junk dimension for flags), then the fact table through lookups. Unmatched rows go to `FactTransactions_Error` |

Result: **13,305,915 rows** in the fact table.

| ODS layer | STG layer |
|---|---|
| ![ODS layer](images/ODS%20layer.png) | ![STG layer](images/STG%20layer.png) |

## Data Model

A star schema with one fact table and six dimensions: `DimDate`, `DimUser`, `DimCard`, `DimMCC`, `DimMerchant` and `DimJunk` (a junk dimension that groups low-cardinality attributes such as payment method, transaction type, fraud status and error type).

| Logical model | Physical model |
|---|---|
| ![Logical Model](images/Logical%20Model.png) | ![Physical Model](images/Physical%20Model.png) |

![Fact table](images/fact%20.png)

## Semantic Model (SSAS Tabular)

- One fact table and six dimensions with one-to-many, single-direction relationships
- `DimDate` marked as the date table; months sorted by number
- Technical keys hidden
- DAX measures for net spend, transaction count, fraud rate, error rate and time intelligence
- Power BI connects live, with no data copy

![Semantic Model](images/SEMANTIC%20MODEL.png)

## Dashboard (7 pages)

| Executive Overview | Trends & Seasonality |
|---|---|
| ![Executive Overview](images/Executive%20Overview.png) | ![Trends & Seasonality](images/Trends%20%26%20Seasonality.png) |

| Merchants & Channels | Customers & Cards |
|---|---|
| ![Merchants & Channels](images/Merchants%20%26%20Channels.png) | ![Customers & Cards](images/Customers%20%26%20Cards.png) |

| Geography | Fraud & Risk |
|---|---|
| ![Geography](images/Geography.png) | ![Fraud & Risk](images/Fraud%20%26%20Risk.png) |

| Transaction Error |
|---|
| ![Transaction Error](images/Transaction%20Error.png) |

## Key Results

- **13.3M** transactions across **2,000** customers and **6,146** cards
- **$571.84M** net spend
- **0.15%** fraud rate (labeled transactions only)
- **1.59%** transaction error rate

## Business Questions Answered

| # | Question | Page |
|---|---|---|
| 1 | Total net spend and average purchase value across 2010–2019? | Executive Overview |
| 2 | Which payment method carries the largest share of net spend? | Executive Overview |
| 3 | Which month peaks in net spend, and how wide is the monthly range? | Trends & Seasonality |
| 4 | Which five merchant categories drive the most net spend? | Merchants & Channels |
| 5 | Which age groups contribute the most net spend? | Customers & Cards |
| 6 | Which credit-score band generates the highest net spend? | Customers & Cards |
| 7 | Which US state leads in net spend? | Geography |
| 8 | What share of fraud happens online, and how do rates differ by channel? | Fraud & Risk |
| 9 | Which transaction-amount bands show the highest fraud rate? | Fraud & Risk |
| 10 | What is the overall error rate, and which error type is most common? | Transaction Error |

## Data Quality Notes

- About 33% of transactions have no fraud label, so fraud rates are calculated on labeled transactions only.
- Refunds are stored as negative amounts, so net spend is the sum of all amounts.
- Online merchants have no physical state (`N/A`), so the geography page maps US merchant states only.

## Repository Structure

```
├── SSIS/      # SSIS project: ODS → STG → DWH packages
├── SSAS/      # Tabular model project
├── PowerBI/   # Power BI report (.pbix)
└── images/    # Diagrams and dashboard screenshots
```

## How to Run

1. Download the dataset from Kaggle.
2. On SQL Server, create a `Finance` database with the schemas `ODS`, `STG` and `DWH`.
3. Open the SSIS project, update the file paths and connection managers, and run the packages in order.
4. Open the SSAS project, point it to the DWH, then deploy and process the model.
5. Open the `.pbix` file and update the server name in **Data source settings**.

## Tech Stack

SQL Server · SSIS · SSAS Tabular · DAX · Power BI

## Acknowledgements

Thanks to **GBG Academy** and **Eng. Mustafa Gamal** for the training, guidance and feedback throughout this project.

## Author

**Reham Mohammed**
[LinkedIn](https://www.linkedin.com/in/reham-darwish/) · [GitHub](https://github.com/RehamMohammed317)
