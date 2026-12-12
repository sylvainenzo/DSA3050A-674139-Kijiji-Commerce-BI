# Data Profile — Source Inventory (A1)

Source folder: `data/raw/` (untouched). All files are UTF-8 **with a byte-order mark (BOM)**, comma-delimited, header row. Period: order dates 01-Jan-2024 → 31-Dec-2025. Currency KES. Data are **synthetic teaching data**, not real customer transactions.

Profiling done in Power Query with *Column quality*, *Column distribution* and *Column profile* set to **"Column profiling based on entire data set"** (status bar), not the default top 1,000 rows.

| File | Rows | Columns | Grain | Primary key | Foreign keys | Date fields | Numeric fields |
|---|---|---|---|---|---|---|---|
| orders.csv | 12,000 | OrderID, OrderDate, CustomerID, StoreID, SalesChannel, PaymentMethod, OrderStatus | one order | OrderID | CustomerID → customers, StoreID → stores | OrderDate (**mixed formats**) | — |
| order_lines.csv | 36,073 | LineID, OrderID, ProductID, Quantity, UnitPriceKES, DiscountPct, ShippingKES | one order line | LineID | OrderID → orders, ProductID → products | — | Quantity (int), UnitPriceKES (dec), DiscountPct (dec, blanks), ShippingKES (int) |
| products.csv | 120 | ProductID, ProductName, Category, Subcategory, UnitCostKES, ListPriceKES, Brand | one product | ProductID | — | — | UnitCostKES, ListPriceKES |
| customers.csv | 2,200 | CustomerID, CustomerSegment, County, JoinDate, AcquisitionChannel | one customer | CustomerID | — | JoinDate (ISO) | — |
| stores.csv | 12 | StoreID, StoreName, Region, StoreType | one store | StoreID | — | — | — |
| returns.csv | 2,353 | ReturnID, LineID, ReturnDate, ReturnQty, ReturnReason | one return event | ReturnID | LineID → order_lines | ReturnDate (ISO) | ReturnQty (int) |
| monthly_targets.csv | 288 | TargetID, StoreID, MonthStart, RevenueTargetKES | one store-month | TargetID (also StoreID+MonthStart) | StoreID → stores | MonthStart (ISO, 1st of month) | RevenueTargetKES (int) |
| DATA_DICTIONARY_AND_RULES.txt | — | — | rules | — | — | — | — |

## Field-level observations

| Table.Field | Distinct | Blanks | Observation |
|---|---|---|---|
| orders.OrderDate | 973 | 0 | 11,708 `yyyy-mm-dd`, **292 `dd/mm/yyyy`** |
| orders.SalesChannel | 8 raw → 4 | 0 | **226** values with padding/lower case (e.g. `" mobile app "`) |
| orders.OrderStatus | 2 | 0 | Completed 11,564; **Cancelled 436** |
| orders.PaymentMethod | 4 | 0 | Bank Transfer, Card, Cash, M-Pesa — clean |
| order_lines.DiscountPct | 6 | **539** | values 0/5/10/15/20; 530 blanks on completed orders |
| order_lines.Quantity | 4 | 0 | 1–4, no zero/negative |
| order_lines.ShippingKES | 4 | 0 | 0/150/250/400 — cost only, not revenue |
| order_lines.UnitPriceKES | 120 | 0 | equals product ListPriceKES on every line; never below unit cost |
| products.Category | 7 raw → 4 | 0 | **3 products** with `" home "`, `" lifestyle "`, `" office "` (834 order lines) |
| returns.LineID | 2,353 | 0 | all match order_lines; no LineID returned twice |
| returns.ReturnQty | 4 | 0 | 1–4; never above the line quantity |
| returns.ReturnDate | 716 | 0 | up to 29-Jan-2026 (66 returns in 2026) |
| monthly_targets | 288 | 0 | complete 12 stores × 24 months; no duplicates |

## Duplicate and key checks
- No duplicate primary keys in any file.
- No orphan foreign keys (orders→customers/stores, lines→orders/products, returns→lines).
- Every order has at least one line (12,000 of 12,000).
- Returns: none on cancelled orders, none dated before the order date.
