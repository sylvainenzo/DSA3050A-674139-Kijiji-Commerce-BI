# Data Quality & Transformation Log (A2–A4)

Raw CSVs are never edited. Every fix is a named Power Query step (code in `powerbi/power_query/`). Rows are **flagged, not deleted**.

| # | Issue | Field | Detection evidence | Power Query step(s) | Records affected | Post-cleaning validation |
|---|---|---|---|---|---|---|
| 1 | Mixed order-date formats | orders.OrderDate | Column distribution showed text type; filter "contains /" = 292 rows `dd/mm/yyyy`. Auto type change would error or swap day/month (locale-dependent) | `Renamed Raw Order Date`, `Flagged Order Date Format`, `Parsed Mixed Order Dates` (split and build `#date`) | 292 orders | `DQ_Checks`: null OrderDate = 0. Example O000041 `26/09/2025` → 2025-09-26. Date range 2024-01-01 → 2025-12-31 |
| 2 | Ambiguous slash dates | orders.OrderDate | 118 of the 292 have day ≤ 12 | Same step, applying the `dd/mm` rule | 118 orders | Rule justified because 174 slash dates have a first part > 12 and **none** has a middle part > 12, so the file uses dd/mm. Recorded as an assumption, not silently fixed |
| 3 | Irregular channel text (spaces/case) | orders.SalesChannel | Column distribution: 8 distinct values instead of 4 | `Kept Raw Channel For Audit`, `Standardised Sales Channel` (trim, clean, lower, map), `Flagged Channel Was Irregular` | 226 orders | 4 distinct channels. Unmapped = 0 |
| 4 | Irregular category text | products.Category | 7 distinct values instead of 4 | `Kept Raw Category For Audit`, `Normalised Category Case` (trim + Proper) | 3 products / 834 order lines | 4 categories. Before the fix, "Lifestyle" showed KES 11.3 M as a separate " lifestyle " bar |
| 5 | Blank discounts | order_lines.DiscountPct | Column quality: 539 empty (1.5%) | `Flagged Blank Discount`, `Set Numeric Types`, `Replaced Blank Discount With Zero` | 539 lines (530 completed) | `DiscountWasBlank` = 539. No null DiscountPct. Rule 9 says blank = 0 |
| 6 | Wrong data types (everything loaded as text; UTF-8 BOM) | all files | Type icons `ABC`. With the wrong encoding the first header becomes `ï»¿OrderID` | `Csv.Document(..., Encoding=65001)`. Explicit `Set Numeric Types` / `Set Return Types` / `Set Target Types` with culture `en-US` | all tables | Whole number, Fixed decimal, Date icons visible. Headers read correctly |
| 7 | Returns could multiply order lines | returns.LineID | Grain differs (return vs line) | `ReturnsByLine` = `Table.Group` per LineID (sum ReturnQty, count). Left-outer merge into FactSales | 2,353 returns → 2,353 lines | FactSales rows = 36,073 = source. Lines with >1 return = 0 |
| 8 | Return-quantity validity | returns.ReturnQty | Compared with the line Quantity after the merge | `Flagged Return Validity` (orphan, ≤ 0, > line qty, before order date, non-completed) | 0 failures | ReturnQualityFlag ≠ OK = 0 |
| 9 | Cancelled orders inflating sales | orders.OrderStatus | 436 cancelled orders / 1,293 lines / KES 34.76 M gross | Kept and flagged (`IsCompleted`). Excluded inside every sales measure | 436 orders | Cancelled order O000030 contributes 0 to Gross Sales (see validation test 2) |
| 10 | Invalid quantity or discount rate | order_lines | Range check | `Flagged Invalid Quantity Or Rate` | 0 | LineQualityFlag ≠ OK = 0 |
| 11 | Returns after the reporting period | returns.ReturnDate | Max = 2026-01-29 | DimDate extended to 31-Jan-2026. Return-date timing kept on an inactive relationship | 66 returns | No blank dates on the return-date visual |

## Unresolved / documented anomalies (not deleted)
- The 118 ambiguous slash dates depend on the dd/mm assumption above.
- Targets look systematically high: total target is KES 1.59 bn against KES 0.82 bn net revenue (about 52% attainment). This is reported as a finding, not changed.
- ShippingKES is kept as a cost attribute and excluded from revenue, per rule 8.

## Before/after evidence (screenshots/PowerQuery_before_after.png)
Capture: (a) Raw_Orders vs Orders_Clean showing `OrderDate_Raw` / `OrderDate` and `SalesChannel_Raw` / `SalesChannel` side by side, with column distribution on; (b) the Applied Steps pane of FactSales; (c) column quality on DiscountPct before and after; (d) the DQ_Checks table showing all PASS.
