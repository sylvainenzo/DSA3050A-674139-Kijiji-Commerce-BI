# DAX Measures Catalogue — Kijiji Commerce

All measures live in a dedicated `_Measures` table (Home > Enter data > one blank column, name it `_Measures`, then delete the column once measures are added).
Business rules come from `data/raw/DATA_DICTIONARY_AND_RULES.txt`. Data are **synthetic**.

## 0. Calendar (calculated table)

```DAX
DimDate =
VAR MinDate = DATE ( 2024, 1, 1 )
VAR MaxDate = EOMONTH ( MAX ( FactReturns[ReturnDate] ), 0 )   -- returns run to 29-Jan-2026
RETURN
ADDCOLUMNS (
    CALENDAR ( MinDate, MaxDate ),
    "Year", YEAR ( [Date] ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "Year Quarter", YEAR ( [Date] ) & " Q" & QUARTER ( [Date] ),
    "Month Number", MONTH ( [Date] ),
    "Month Name", FORMAT ( [Date], "MMM" ),
    "Year-Month", FORMAT ( [Date], "YYYY-MM" ),
    "YearMonthSort", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
    "Month Start", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 )
)
```
Then: *Mark as date table* (Date column); sort `Month Name` by `Month Number`; sort `Year-Month` by `YearMonthSort`.

## 1. Sales waterfall (C1)

| Measure | DAX | Unit / format | Rule |
|---|---|---|---|
| Gross Sales | `CALCULATE ( SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPriceKES] ), FactSales[OrderStatus] = "Completed" )` | KES, `#,0` | Completed only |
| Net Sales Before Returns | `CALCULATE ( SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPriceKES] * ( 1 - FactSales[DiscountPct] / 100 ) ), FactSales[OrderStatus] = "Completed" )` | KES | Blank discount already 0 in PQ (flagged in `DiscountWasBlank`) |
| Discount Amount | `[Gross Sales] - [Net Sales Before Returns]` | KES | Positive number |

## 2. Returns and profitability (C2)

| Measure | DAX | Unit | Rule |
|---|---|---|---|
| Returns Value | `CALCULATE ( SUMX ( FactSales, FactSales[ReturnedQty] * FactSales[UnitPriceKES] * ( 1 - FactSales[DiscountPct] / 100 ) ), FactSales[OrderStatus] = "Completed" )` | KES (positive) | ReturnedQty is pre-aggregated per LineID |
| Net Revenue | `[Net Sales Before Returns] - [Returns Value]` | KES | Returns subtracted **once**, here only. Shipping excluded |
| COGS | `CALCULATE ( SUMX ( FactSales, ( FactSales[Quantity] - FactSales[ReturnedQty] ) * RELATED ( DimProduct[UnitCostKES] ) ), FactSales[OrderStatus] = "Completed" )` | KES | Returned units carry no cost |
| Gross Profit | `[Net Revenue] - [COGS]` | KES | |
| Gross Margin % | `DIVIDE ( [Gross Profit], [Net Revenue] )` | %, 1 dp | |

## 3. Order / return efficiency (C3)

| Measure | DAX | Unit |
|---|---|---|
| Completed Orders | `CALCULATE ( DISTINCTCOUNT ( FactSales[OrderID] ), FactSales[OrderStatus] = "Completed" )` | count |
| Average Order Value | `DIVIDE ( [Net Revenue], [Completed Orders] )` | KES |
| Units Sold | `CALCULATE ( SUM ( FactSales[Quantity] ), FactSales[OrderStatus] = "Completed" )` | units |
| Units Returned | `CALCULATE ( SUM ( FactSales[ReturnedQty] ), FactSales[OrderStatus] = "Completed" )` | units |
| Return Rate % | `DIVIDE ( [Units Returned], [Units Sold] )` | % |
| Return Value Rate % *(supporting)* | `DIVIDE ( [Returns Value], [Net Sales Before Returns] )` | % |

**Return-rate definition:** units-based (returned units ÷ units sold on completed orders). Justification: `ReturnQty` is recorded in units and a line can be partially returned (e.g. 1 of 4), so a line-count rate would treat a 1-of-4 return the same as a full return. The value-based rate is reported separately and labelled — the two denominators are never mixed.

## 4. Targets (C4)

| Measure | DAX | Unit |
|---|---|---|
| Revenue Target | `SUM ( FactTargets[RevenueTargetKES] )` | KES |
| Target Attainment % | see below | % |
| Target Variance | `[Net Revenue] - [Revenue Target]` | KES (negative = shortfall) |
| Store-Months Below Target | see below | count |

```DAX
Target Attainment % =
VAR UnsupportedFilter =
    ISFILTERED ( DimChannel ) || ISFILTERED ( DimProduct ) || ISFILTERED ( DimCustomer )
RETURN
    IF ( UnsupportedFilter, BLANK (), DIVIDE ( [Net Revenue], [Revenue Target] ) )
```

```DAX
Store-Months Below Target =
COUNTROWS (
    FILTER (
        SUMMARIZE ( FactTargets, DimStore[StoreID], DimDate[Year-Month] ),
        DIVIDE ( [Net Revenue], [Revenue Target] ) < 1
    )
)
```

## 5. Supporting measures

```DAX
Returns Value (by Reason) =
CALCULATE ( SUM ( FactReturns[ReturnValueKES] ), FactReturns[OrderStatus] = "Completed" )
-- equals [Returns Value] in total; used only where ReturnReason is on an axis

Returns Value (Return Date) =
CALCULATE ( [Returns Value (by Reason)], USERELATIONSHIP ( FactReturns[ReturnDate], DimDate[Date] ) )
-- RETURN-EVENT timing; label visuals "by return date"

Cancelled Orders = CALCULATE ( DISTINCTCOUNT ( FactSales[OrderID] ), FactSales[OrderStatus] = "Cancelled" )

Cancelled Order Value =
CALCULATE ( SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPriceKES] ), FactSales[OrderStatus] = "Cancelled" )

Unadjusted Sales (All Status, No Returns) =
SUMX ( FactSales, FactSales[NetSalesBeforeReturnsLine] )   -- reproduces the flawed management figure

Revenue Overstatement = [Unadjusted Sales (All Status, No Returns)] - [Net Revenue]

Net Revenue Share % =
DIVIDE ( [Net Revenue], CALCULATE ( [Net Revenue], REMOVEFILTERS ( DimChannel ) ) )
```

## 6. Three important filter-context choices

1. **Completed-status filter inside every sales measure.** `CALCULATE(..., FactSales[OrderStatus] = "Completed")` adds the status filter on top of whatever the user selects (year, store, channel). Because it is a filter on a single column, it does not remove the user's other filters, so the measures stay correct under any slicer.
2. **Returns aggregated before they reach the fact.** `ReturnedQty` is grouped per `LineID` in Power Query, so `SUMX` over `FactSales` iterates each order line exactly once. FactReturns is *not* related to FactSales (no fact-to-fact join), which prevents both double counting and ambiguous filter paths.
3. **Targets live in their own fact at store-month grain.** `FactTargets` is filtered only by `DimStore` and `DimDate` (through `MonthStart`). Channel, product and customer slicers cannot reach it, so the target is never distorted. Because attainment would then compare a *channel's* revenue to a *whole-store* target, `Target Attainment %` returns BLANK when those unsupported filters are active.

## 7. Number formats
KES measures: Currency/Whole number with thousands separator, display prefix "KES ". Percentages: `0.0%`. Counts: `#,0`.
