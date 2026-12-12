# Model Design — Kijiji Commerce

![Model view](../screenshots/model_view.png)

## Facts and dimensions

| Table | Type | Grain | Rows | Source |
|---|---|---|---|---|
| FactSales | Fact | one order line | 36,073 | order_lines + order header (orders) + returns grouped by line |
| FactReturns | Fact | one return event | 2,353 | returns + line attributes |
| FactTargets | Fact | one store-month | 288 | monthly_targets |
| DimDate | Dimension (DAX) | one day, 01-Jan-2024 → 31-Jan-2026 | 762 | calculated |
| DimStore | Dimension | one store | 12 | stores |
| DimProduct | Dimension | one product | 120 | products |
| DimCustomer | Dimension | one customer | 2,200 | customers |
| DimChannel | Dimension | one sales channel | 4 | distinct cleaned SalesChannel |
| DQ_Checks | Utility (disconnected) | one validation test | 16 | Power Query |

Staging queries `Raw_*`, `Orders_Clean`, `Returns_Clean` and `ReturnsByLine` are **not loaded** to the model (Enable load off). `ReturnsByLine` is used only inside Power Query to merge `ReturnedQty` into FactSales.

The order header (`orders.csv`) is merged into FactSales so that each line carries `OrderDate`, `StoreID`, `CustomerID`, `SalesChannel` and `OrderStatus`. `OrderID` stays as a degenerate dimension and is counted with `DISTINCTCOUNT`.

## Relationships (all single direction, dimension → fact)

| # | From (one side) | To (many side) | Cardinality | Active | Purpose |
|---|---|---|---|---|---|
| R1 | DimDate[Date] | FactSales[OrderDate] | 1:* | Yes | **Order date drives all revenue** |
| R2 | DimStore[StoreID] | FactSales[StoreID] | 1:* | Yes | store/region slicing |
| R3 | DimProduct[ProductID] | FactSales[ProductID] | 1:* | Yes | category/brand/product, unit cost |
| R4 | DimCustomer[CustomerID] | FactSales[CustomerID] | 1:* | Yes | segment/county/acquisition |
| R5 | DimChannel[SalesChannel] | FactSales[SalesChannel] | 1:* | Yes | channel slicer |
| R6 | DimDate[Date] | FactReturns[OrderDate] | 1:* | Yes | returns on the same order-date timeline |
| R7 | DimDate[Date] | FactReturns[ReturnDate] | 1:* | **No (inactive)** | return-event timing via `USERELATIONSHIP` |
| R8 | DimStore[StoreID] | FactReturns[StoreID] | 1:* | Yes | |
| R9 | DimProduct[ProductID] | FactReturns[ProductID] | 1:* | Yes | |
| R10 | DimChannel[SalesChannel] | FactReturns[SalesChannel] | 1:* | Yes | |
| R11 | DimCustomer[CustomerID] | FactReturns[CustomerID] | 1:* | Yes | |
| R12 | DimStore[StoreID] | FactTargets[StoreID] | 1:* | Yes | target by store |
| R13 | DimDate[Date] | FactTargets[MonthStart] | 1:* | Yes | target by month (first-of-month date) |

No bidirectional filters and no fact-to-fact relationships, so there are no circular paths. Turn off *Auto date/time* (File > Options > Current file > Data load).

## Date handling
Revenue, profit, orders and targets all use **order date** (R1, R13). Returns use the order date by default (R6), so a return reduces revenue in the month the sale happened. Return-event timing (when goods came back) is available only through `Returns Value (Return Date)`, and visuals that use it are labelled "by return date". 66 returns dated January 2026 are why DimDate extends to 31-Jan-2026.

## Granularity safety (B3)
1. **Multiple returns per LineID** — `ReturnsByLine` groups returns to one row per LineID *before* the merge, so FactSales keeps exactly 36,073 rows (checked in `DQ_Checks`). Currently no line has more than one return, but the design stays safe if the data change.
2. **Counting orders, not lines** — `Completed Orders` uses `DISTINCTCOUNT(FactSales[OrderID])`: 11,564 completed orders, against 34,780 completed lines.
3. **Targets at store-month grain** — targets are never merged into FactSales. `SUM(FactTargets[RevenueTargetKES])` over all data = **KES 1,588,090,278**, which equals the raw CSV total. If it had been merged into the 78 completed lines of S04 in Sep-2024, that month's target would have been inflated 78× (7,479,783 × 78).
   *Proof visual:* table with Year-Month, StoreName, Revenue Target, COUNTROWS(FactTargets) — each store-month shows 1 row.
