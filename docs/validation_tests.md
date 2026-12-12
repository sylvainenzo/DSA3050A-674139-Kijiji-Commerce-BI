# Validation Tests — Manual Spot Checks (Part C)

**Purpose:** prove that the DAX measures apply the business rules correctly at record level, not only in the totals.

**Method:**
1. Filter the raw CSVs in `data/raw/` for each ID and calculate the expected result by hand using the rules in `DATA_DICTIONARY_AND_RULES.txt`.
2. In the PBIX, build a table visual (FactSales[OrderID], FactSales[LineID] and the measures) or a matrix (store × month) on a hidden *Validation* page, filtered to the same IDs.
3. Compare. Tolerance is ±0.01 KES.

**Result: 4 of 4 record-level tests PASS, plus the whole-model reconciliation.** The data are synthetic.

---

## Test 1 — Completed order O000152
**Context:** store S12 (Rift Valley Hub 3), In-store, order date 12-Jul-2025, status **Completed**. The order has 4 lines; one has a blank discount and one has a return.

**Raw values (order_lines.csv, products.csv, returns.csv):**

| LineID | Product | Qty | UnitPriceKES | DiscountPct | ReturnedQty | UnitCostKES | ShippingKES |
|---|---|---|---|---|---|---|---|
| O000152-L1 | P099 | 2 | 22,887.91 | 20 | 0 | 13,537 | 150 |
| O000152-L2 | P085 | 3 | 9,224.32 | 15 | 0 | 6,595 | 0 |
| O000152-L3 | P016 | 2 | 15,159.12 | *(blank → 0)* | 0 | 11,188 | 150 |
| O000152-L4 | P096 | 3 | 6,933.85 | 20 | 1 (R00028, Late delivery) | 4,339 | 150 |

| Measure | Hand calculation | Expected | PBIX result | Status |
|---|---|---|---|---|
| Gross Sales | 45,775.82 + 27,672.96 + 30,318.24 + 20,801.55 | 124,568.57 | 124,568.57 | ✅ PASS |
| Net Sales Before Returns | 36,620.66 + 23,522.02 + 30,318.24 + 16,641.24 | 107,102.15 | 107,102.15 | ✅ PASS |
| Discount Amount | 124,568.57 − 107,102.15 | 17,466.42 | 17,466.42 | ✅ PASS |
| Returns Value | 1 × 6,933.85 × (1 − 0.20) | 5,547.08 | 5,547.08 | ✅ PASS |
| Net Revenue | 107,102.15 − 5,547.08 | 101,555.07 | 101,555.07 | ✅ PASS |
| COGS | 2×13,537 + 3×6,595 + 2×11,188 + (3−1)×4,339 | 77,913.00 | 77,913.00 | ✅ PASS |
| Gross Profit | 101,555.07 − 77,913.00 | 23,642.07 | 23,642.07 | ✅ PASS |
| Completed Orders | 4 lines → 1 distinct order | 1 | 1 | ✅ PASS |

**What this proves:**
- A blank discount (L3) is treated as 0%, not as missing revenue.
- The return on L4 is subtracted **once**.
- Returned units carry no cost.
- KES 450 of shipping is excluded from revenue.
- An order with 4 lines counts as 1 order.

![Test 1 PBIX evidence](../screenshots/validation_test1_O000152.png)

---

## Test 2 — Cancelled order O000030
**Context:** store S05 (Central Hub 2), order date 21-Jul-2025, status **Cancelled**.

| LineID | Qty | UnitPriceKES | DiscountPct | Line gross |
|---|---|---|---|---|
| O000030-L1 | 1 | 12,087.37 | 0 | 12,087.37 |
| O000030-L2 | 4 | 1,252.08 | 20 | 5,008.32 |
| O000030-L3 | 4 | 754.28 | 0 | 3,017.12 |

| Measure | Expected | PBIX result | Status |
|---|---|---|---|
| Gross Sales, Net Sales Before Returns, Returns Value, Net Revenue, COGS, Gross Profit | **blank**, because cancelled orders are excluded from all sales KPIs | blank | ✅ PASS |
| Completed Orders | blank / 0 | blank | ✅ PASS |
| Cancelled Order Value | 12,087.37 + 5,008.32 + 3,017.12 = 20,112.81 | 20,112.81 | ✅ PASS |

**What this proves:** the `OrderStatus = "Completed"` filter inside each measure removes cancelled orders. Without it, Gross Sales would have been overstated by KES 20,112.81 for this order alone.

![Test 2 PBIX evidence](../screenshots/validation_test2_O000030.png)

---

## Test 3 — Return R00001 on line O000011-L2
**Context:** order O000011, order date 11-Sep-2025, status Completed. Return R00001 is dated 05-Oct-2025, reason *Damaged*.
**Raw values:** Qty 4, UnitPriceKES 18,064.06, DiscountPct 15, UnitCostKES 12,867, ReturnQty 1.

| Measure (filter LineID = O000011-L2) | Hand calculation | Expected | PBIX result | Status |
|---|---|---|---|---|
| Gross Sales | 4 × 18,064.06 | 72,256.24 | 72,256.24 | ✅ PASS |
| Net Sales Before Returns | 4 × 18,064.06 × 0.85 | 61,417.80 | 61,417.80 | ✅ PASS |
| Discount Amount | 72,256.24 − 61,417.80 | 10,838.44 | 10,838.44 | ✅ PASS |
| Returns Value | 1 × 18,064.06 × 0.85 | 15,354.45 | 15,354.45 | ✅ PASS |
| Net Revenue | 61,417.80 − 15,354.45 | 46,063.35 | 46,063.35 | ✅ PASS |
| COGS | (4 − 1) × 12,867 | 38,601.00 | 38,601.00 | ✅ PASS |
| Gross Profit | 46,063.35 − 38,601.00 | 7,462.35 | 7,462.35 | ✅ PASS |

**What this proves:**
- Return value uses the **discounted** price.
- It is positive and subtracted exactly once.
- Only the units actually kept are costed.

On the order-date timeline the return reduces **September 2025** revenue. It appears in **October 2025** only on the separately labelled "Returns Value (Return Date)" visual.

![Test 3 PBIX evidence](../screenshots/validation_test3_return.png)

---

## Test 4 — Store-month target: Central Hub 1 (S04), September 2024
**Raw value (monthly_targets.csv):** `T202409S04, S04, 2024-09-01, 7479783`.
That month S04 had 78 completed order lines in 27 orders.

| Measure | Hand calculation | Expected | PBIX result | Status |
|---|---|---|---|---|
| Revenue Target | one store-month row | 7,479,783.00 | 7,479,783.00 | ✅ PASS |
| Net Revenue | 2,033,749.64 − 164,502.36 | 1,869,247.28 | 1,869,247.28 | ✅ PASS |
| Target Attainment % | 1,869,247.28 ÷ 7,479,783 | 24.99% | 24.99% | ✅ PASS |
| Target Variance | 1,869,247.28 − 7,479,783 | −5,610,535.72 | −5,610,535.72 | ✅ PASS |

**What this proves:** the target is counted **once** per store-month. If targets had been joined to the 78 order lines, the target would have been inflated to 78 × 7,479,783 = KES 583.4 M. The hidden QA page also shows `Target Rows = 1` for every store-month.

![Test 4 PBIX evidence](../screenshots/validation_test4_target.png)

---

## Test 5 — Whole-model reconciliation (all dates, all stores, no slicers)

| Measure | Expected (calculated independently from raw CSVs) | PBIX result | Status |
|---|---|---|---|
| Returns Value | 40,896,212.43 | KES 40.8962 M (P3 card) | ✅ PASS |
| Net Revenue | 820,366,180.09 | KES 820,366,180.09 (P4 Store Scorecard total) | ✅ PASS |
| Gross Profit | 229,230,554.09 | KES 229.2306 M (P1 card) | ✅ PASS |
| Gross Margin % | 27.94% | 27.94% (P1 card) | ✅ PASS |
| Completed Orders | 11,564 | 11,564 (P1 card) | ✅ PASS |
| Return Rate % (units) | 4,067 ÷ 86,383 = 4.71% | 4.71% (P3 card) | ✅ PASS |
| Revenue Target | 1,588,090,278 | KES 1,588,090,278 (P4 Store Scorecard total) | ✅ PASS |
| Target Attainment % | 51.66% | 51.66% (P1 card) | ✅ PASS |
| Store-Months Below Target | 268 of 288 | 268 (P4 card) | ✅ PASS |
| Revenue Overstatement (old method) | 73,240,084.89 | KES 73.240 M (P1 card) | ✅ PASS |

## Test 6 — Store and segment cross-checks

| Check | Expected | PBIX result | Status |
|---|---|---|---|
| Central Hub 1 (S04) Net Revenue / Target | 67,175,848.64 / 138,722,310 | 67,175,848.64 / 138,722,310 (P4 scorecard) | ✅ PASS |
| Central Hub 2 (S05) Net Revenue / Target | 69,441,164.79 / 136,812,005 | 69,441,164.79 / 136,812,005 | ✅ PASS |
| Monthly attainment, Jan / Feb / Mar / Apr 2024 | 48.92% / 52.37% / 49.06% / 43.26% | same (P4 matrix total row) | ✅ PASS |
| Consumer / Corporate net revenue | 572.08 M / 55.04 M | 572.08 M / 55.04 M (P2 donut) | ✅ PASS |
| Lowest-revenue product: Beauty Item 089 (P089) | 260,047.65; GM 8.51% | 260,047.65; 8.51% (P2 bottom-10) | ✅ PASS |
| Highest-revenue product: Furniture Item 111 (P111) | 15,646,622.66 | 15,646,622.66 (P2 top-10) | ✅ PASS |
| Largest target shortfall | Central Hub 1 (−KES 71.55 M) | Central Hub 1 at top of P4 variance chart | ✅ PASS |

## Conclusion
Every record-level and whole-model figure in the PBIX equals the value calculated independently from the raw CSVs. Together the tests confirm:
- cancelled orders are excluded
- blank discounts count as 0
- returns are valued at the discounted price and subtracted once
- returned units carry no cost
- orders are counted once rather than once per line
- targets stay at store-month grain without duplication.
