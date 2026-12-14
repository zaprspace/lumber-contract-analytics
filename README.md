# Commercial Lumber Supply & Contract Compliance Dashboard

A Tableau Desktop portfolio project demonstrating sales analytics, contract monitoring, cross-system data reconciliation, and executive reporting using simulated commercial lumber transactions.

## Dashboard preview

![Executive QBR dashboard](dashboard.png)

## Business objective

Help sales and contracts teams monitor purchasing commitments, prioritize renewals, compare direct and distributor sales, and investigate missing contract assignments.

## Data and methodology

- **Raw inputs:** simulated CRM contracts, ERP direct orders, and distributor sales exports.
- **Preparation:** removed one exact duplicate contract, standardized dates and account matching, and consolidated the sales channels into a common transaction-level dataset.
- **Reconciliation:** distributor contract assignments were inferred from account and applicable contract dates; the missing direct-order assignment was preserved for review.
- **Data model:** a Tableau relationship connects `Contracts_Clean.csv` (`Contract ID`) to `Sales_Combined.csv` (`Assigned Contract ID`). This preserves contract and transaction granularity without a physical join that repeats commitments.
- **Reporting:** calculated fields, per-account target reference lines, stacked bar charts, KPI cards, and interactive dashboard filter actions.

## Key findings

Reporting date: **December 14, 2026**.

| Metric | Result |
|---|---:|
| Unique contracts | 10 |
| Sales transactions | 27 |
| Direct sales | $1,260,000 |
| Distributor sales | $492,000 |
| Total YTD sales | $1,752,000 |
| Matched YTD sales | $1,714,000 |
| Annual commitments | $2,340,000 |
| Commitment progress | 73.25% |
| Remaining commitment gap | $626,000 |
| Contracts expiring within 90 days | 5 |
| Expiring annual contract value | $1,215,000 |
| Unassigned sales requiring review | $38,000 |

- Redwood Structural Group has the largest remaining commitment gap ($147,000).
- Engineered wood has the largest distributor share of sales among the three product categories (40.0%).
- Order ORD-5009 lacks a contract assignment; CNT-107 is a candidate for review, not a confirmed assignment.

## Dashboard features

- **Contract expiration:** renewal windows and annual contracted value at risk.
- **Contract gap:** matched YTD sales versus annual commitments.
- **Channel mix:** direct and distributor sales by product category.
- **Executive QBR:** four KPIs and interactive contract selection.
- **Data quality:** transaction-level contract assignment exception report.

## Files

| File | Purpose |
|---|---|
| `Lumber_Contract_Compliance.twbx` | Packaged Tableau workbook |
| `dashboard.png` | Dashboard preview |
| `CRM_Contracts.csv` | Raw contract export |
| `ERP_Direct_Orders.csv` | Raw direct-sales export |
| `Distributor_Sales.csv` | Raw distributor-sales export |
| `Contracts_Clean.csv` | Cleaned contract reference |
| `Sales_Combined.csv` | Combined, reconciled sales transactions |

## How to explore

Download the packaged workbook and open it in Tableau Desktop or a compatible Tableau Reader version. Open the Executive QBR dashboard, click a contract to filter the related views, and clear the selection to reset them. Open the Data Quality worksheet to review the unassigned transaction.

## Limitations

This is an independent practice project using simulated transactions, not actual employer or distributor records. The calendar-year sales comparison against annual commitments is a progress indicator, not a definitive contractual compliance determination. Distributor assignments are illustrative and would require eligibility verification in a production environment. Expiring contract value represents annual commitments, not a forecast of lost revenue. Data is a static snapshot.
